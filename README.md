# /new-project — 多 Agent 流水线项目启动器

基于 Claude Code Agent 工具构建的 6 阶段顺序多 Agent 流水线。输入一句话想法，自动生成完整的项目脚手架：从 PRD 到架构设计到代码骨架。

## 工作原理

```
用户输入（一句话想法）
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│                   Orchestrator (SKILL.md)                │
│                                                         │
│   ┌──────┐   ┌───────────┐   ┌──────────┐             │
│   │  PM  │──▶│ Architect │──▶│ TechLead │             │
│   └──────┘   └───────────┘   └──────────┘             │
│       │                                   │             │
│       ▼ checkpoint                        ▼             │
│   ┌─────────────┐   ┌─────┐   ┌─────┐                 │
│   │ Dev-Planner │──▶│ PjM │──▶│ Dev │                 │
│   └─────────────┘   └─────┘   └─────┘                 │
│                          │                              │
│                          ▼ checkpoint                   │
└─────────────────────────────────────────────────────────┘
        │
        ▼
项目脚手架（PRD + 架构 + 代码骨架）
```

## 流水线阶段

| 阶段 | Agent | 输入 | 产出 |
|------|-------|------|------|
| 1 | PM（产品经理） | 用户意图 | PRD：用户画像、用户故事、功能列表、验收标准 |
| 2 | Architect（架构师） | 意图 + PRD | 技术选型、模块边界、数据流、外部依赖 |
| 3 | TechLead（技术负责人） | PRD + 架构 | API 契约、数据模型、关键算法、错误处理 |
| 4 | Dev-Planner（开发规划师） | PRD + 架构 + 技术设计 | 实施计划、改动顺序、风险点、测试策略 |
| 5 | PjM（项目经理） | 以上全部 | 任务拆分：里程碑、依赖关系、优先级、估时 |
| 6 | Dev（开发者） | 任务拆分 | 代码骨架、目录结构、关键入口 stub 实现 |

## 核心设计

- **Subagent 无状态**：每个 Agent 从文件读输入，不依赖内存传参，支持无副作用重试
- **Checkpoint 机制**：阶段 1（PRD）和阶段 5（任务拆分）完成后暂停，等待用户审阅确认
- **Fail-safe**：出错立即停下等待用户输入，绝不静默猜测继续
- **状态即真相**：`_meta.json` 是权威状态机，每次阶段切换后必须更新
- **失败重试**：最多 3 次重试，每次附加失败反馈给 subagent

## 目录结构

```
.
├── skill/
│   └── SKILL.md              # Orchestrator 编排逻辑（主控制器）
├── agents/
│   ├── pm.md                 # 产品经理 Agent
│   ├── architect.md          # 系统架构师 Agent
│   ├── techlead.md           # 技术负责人 Agent
│   ├── dev-planner.md        # 开发规划师 Agent
│   ├── pjm.md               # 项目经理 Agent
│   └── dev.md               # 开发者 Agent
└── example-output/           # 一次完整运行的真实产出
    ├── 00_intent.md          # 捕获的用户意图与约束
    ├── 01_prd.md             # 生成的 PRD
    ├── 02_architecture.md    # 系统架构设计
    ├── 03_tech_design.md     # 详细技术设计
    ├── 04_impl_plan.md       # 实施计划
    ├── 05_tasks.md           # 带依赖关系的任务拆分
    └── _meta.json            # 流水线状态机
```

## 示例运行

`example-output/` 目录包含一次完整运行的产出，项目为 "Progress Dashboard"——一个本地 Web 应用，可视化展示每日工作总结，按项目分类并呈现评分趋势。

输入：
> "做一个本地 Web 应用，读取 daily_report/ 和 project_progress/ 下的内容，按项目分类展示每日总结、评分趋势。"

流水线在约 40 分钟内自动完成全部 6 个阶段的产出。

## 使用方式

需要 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI 环境。

1. 将 `skill/SKILL.md` 放到 `~/.claude/skills/new-project/SKILL.md`
2. 将 `agents/` 下的文件放到 `~/.claude/agents/`
3. 在任意目录运行：`/new-project "你的一句话想法"`
