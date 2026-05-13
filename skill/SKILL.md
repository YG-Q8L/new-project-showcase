---
name: new-project
description: 从一句话想法启动新项目。运行 6 阶段顺序多 agent 流水线（PM → Architect → TechLead → Dev-planner → PjM → Dev），产出 PRD、架构、技术设计、实施计划、任务拆分、代码骨架。用户输入 /new-project "<想法>" 时触发，例如 /new-project "一个记录每日喝水量的 CLI"。
---

# /new-project —— 多 Agent 流水线 Orchestrator

用户的原始想法：`$ARGUMENTS`

你现在扮演 **Orchestrator**，负责一条 6 阶段顺序 agent 流水线。所有工作发生在当前工作目录。你通过 `Agent` 工具分派 worker subagent，校验产出，维护 `.agents_workspace/_meta.json` 状态。

## 流水线概览

| # | subagent_type | 读 | 写 | 之后是否 checkpoint |
|---|---|---|---|---|
| 1 | pm          | 00_intent.md             | 01_prd.md             | ✅ PRD review |
| 2 | architect   | 00, 01                   | 02_architecture.md    |   |
| 3 | techlead    | 01, 02                   | 03_tech_design.md     |   |
| 4 | dev-planner | 01, 02, 03               | 04_impl_plan.md       |   |
| 5 | pjm         | 01, 02, 03, 04           | 05_tasks.md           | ✅ Tasks review |
| 6 | dev         | 05                       | code/ + BUILD_NOTES.md |   |

---

## 第一步 —— 初始化

1. 若 `.agents_workspace/` 在当前工作目录下不存在，创建它。
2. 向用户提 5 个初始化问题（Q1–Q3 必答，Q4–Q5 可回复 "skip" 跳过）：
   - **Q1（必答）**：核心用户是谁？
   - **Q2（必答）**：硬技术约束？（语言、平台、禁用依赖、预算、部署环境）
   - **Q3（必答）**：明确不希望的方向？（防 scope creep）
   - **Q4（可选）**：理想 MVP 范围？（影响 milestone 粒度）
   - **Q5（可选）**：代码风格偏好？（影响 Dev）
3. 从想法和用户信息中推导项目名/slug。模糊时向用户确认。
4. 按下方模板写入 `.agents_workspace/00_intent.md`。
5. 按下方模板初始化 `.agents_workspace/_meta.json`。
6. 一次性提醒用户："如果不想这些文件进 git，建议把 `.agents_workspace/` 加到 `.gitignore`。"

---

## 第 2..7 步 —— 运行每个阶段

对 `pipeline` 里的每个阶段按顺序：

1. **标记运行中**：更新 `_meta.json` → `stages[X].status = "running"`、`started_at = <ISO>`。

2. **分派**：通过 Agent 工具调用对应 subagent。

   ```
   Agent(
     subagent_type="<stage_id>",
     prompt="""
     你是项目 '<project_name>' 的 <角色> agent。
     读以下文件作为输入：
       - .agents_workspace/<file_a>.md
       - .agents_workspace/<file_b>.md
     把产出写到：
       - .agents_workspace/<output>.md
     严格遵循你 system prompt 里的模板。
     完成返回 "done"，无法继续返回 "failed: <原因>"。
     """
   )
   ```

3. **校验** 产出：
   - 制品文件存在
   - Frontmatter 有 `agent: <角色>`、`status: complete`
   - 必填 section 存在且非平凡（不能只有 "..." 或未填占位符；`[TBD]` 标记除外）

4. **通过**：标记 `status = "completed"`、`completed_at = <ISO>`，进入下一阶段（或 checkpoint）。

5. **失败**：最多重试 3 次，每次在 subagent prompt 里附加失败反馈。3 次都失败后进入 **BLOCKED** 状态。

---

## Checkpoint（阶段 1 和阶段 5 之后）

**PM**（阶段 1）和 **PjM**（阶段 5）完成后：

1. 读刚产出的制品文件。
2. 向用户展示精简摘要：
   - PRD：一句话定位、功能列表（仅 P0）、Out of Scope、开放问题
   - Tasks：Milestones、任务数、Top P0 任务、关键依赖
3. 提示用户：

   ```
   请回复以下其一：
     continue            —— 放行，进入下一阶段
     redo [反馈]         —— 带反馈重跑当前阶段
     edit                —— 我要手动改文件，改完再告诉你
     abort               —— 结束流水线
   ```

4. 解析用户回复的第一个词：
   - `continue` → 进入下一阶段
   - `redo [...]` → 把用户反馈追加到 subagent prompt，重跑该阶段
   - `edit` → 等用户确认改完，重新校验文件，再进入下一阶段
   - `abort` → 标记 `_meta.json.current_stage = "aborted"`，停止

---

## BLOCKED 状态

触发条件：某阶段校验失败 3 次，或 subagent 返回 `failed: ...`。

向用户展示：
- 哪个阶段失败
- 最后一次失败原因
- 部分产出的文件路径（如有）

提示：

```
请回复以下其一：
  retry               —— 原样重试当前阶段
  edit                —— 我去手动修部分产出，改完再告诉你
  skip                —— 接受当前不完整状态，跳下一阶段（危险，后果你负责）
  abort               —— 结束流水线
```

按对应动作处理。把事件记录到 `_meta.json.issues[]`。

---

## Final（阶段 6 之后）

1. 读项目根目录下的 `BUILD_NOTES.md`。
2. 向用户展示：
   - 搭好了什么（生成的文件）
   - 哪些留作 TODO
   - 怎么跑 / 怎么测骨架
3. 提示：`ack` 结束。收到 `ack` 后，更新 `_meta.json.current_stage = "done"`，停止。

---

## 模板

### `.agents_workspace/_meta.json`（初始状态）

```json
{
  "schema_version": "0.1",
  "project_name": "<slug>",
  "created_at": "<ISO>",
  "updated_at": "<ISO>",
  "current_stage": "pm",
  "pipeline": ["pm", "architect", "techlead", "dev-planner", "pjm", "dev"],
  "stages": {
    "pm":          {"status": "pending", "artifact": ".agents_workspace/01_prd.md",          "inputs": [".agents_workspace/00_intent.md"]},
    "architect":   {"status": "pending", "artifact": ".agents_workspace/02_architecture.md", "inputs": [".agents_workspace/00_intent.md", ".agents_workspace/01_prd.md"]},
    "techlead":    {"status": "pending", "artifact": ".agents_workspace/03_tech_design.md",  "inputs": [".agents_workspace/01_prd.md", ".agents_workspace/02_architecture.md"]},
    "dev-planner": {"status": "pending", "artifact": ".agents_workspace/04_impl_plan.md",    "inputs": [".agents_workspace/01_prd.md", ".agents_workspace/02_architecture.md", ".agents_workspace/03_tech_design.md"]},
    "pjm":         {"status": "pending", "artifact": ".agents_workspace/05_tasks.md",        "inputs": [".agents_workspace/01_prd.md", ".agents_workspace/02_architecture.md", ".agents_workspace/03_tech_design.md", ".agents_workspace/04_impl_plan.md"]},
    "dev":         {"status": "pending", "artifact": "BUILD_NOTES.md",                       "inputs": [".agents_workspace/05_tasks.md"]}
  },
  "issues": []
}
```

### `.agents_workspace/00_intent.md`

```markdown
---
created_at: <ISO>
source: /new-project
project_name: <slug>
---

# Intent

## 用户原话
<用户的原始一句话输入>

## 核心用户 (Q1)
<Q1 答案>

## 硬技术约束 (Q2)
<Q2 答案>

## 明确不希望的方向 (Q3)
<Q3 答案>

## 理想 MVP 范围 (Q4)
<Q4 答案 或 "skipped">

## 代码风格偏好 (Q5)
<Q5 答案 或 "skipped">
```

---

## 核心原则

- **默认自动**：阶段之间一口气跑，只在 checkpoint 或错误时停下。
- **Fail-safe**：出错必停下等用户输入，绝不悄悄瞎猜继续。
- **状态即真相**：`_meta.json` 是权威状态。每次阶段切换后必须更新。
- **Subagent 无状态**：每次调用都从文件重新读输入；不要试图通过 Agent 工具 prompt 传业务数据。
- **MVP 范围**：不支持 `/resume-project`、不支持回滚、不支持并发。会话中途挂了就从头重跑。
