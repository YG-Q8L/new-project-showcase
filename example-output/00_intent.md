---
created_at: 2026-04-30T00:00:00Z
source: /new-project
project_name: progress-dashboard
---

# Intent

## 用户原话
我想做一个本地Web应用，可以读取 daily_report/ 和 project_progress/ 下的内容（由 /daily-summary 每天 19:30 自动生成），并主要以项目进行分类，对于每个项目按日期进度展示每日总结、评分趋势等。

## 核心用户 (Q1)
- 当前：作者本人（单人本地使用）
- 未来可能：开源到 GitHub / 拓展到更多人使用
- 含义：MVP 不强制做账号系统，但架构不要写死成"单用户永久"——将来要能平滑加上多用户/部署能力

## 硬技术约束 (Q2)
- 用户表态：**无偏好，由 orchestrator 代为决策**
- Orchestrator 初步推荐栈（供 architect 参考，可调整）：
  - 后端：Python + FastAPI（轻量、与作者已有的 /daily-summary Python 脚本生态一致）
  - 前端：服务端渲染 HTML（Jinja2）+ vanilla JS + Chart.js（评分趋势折线图）
  - 数据层：直接读 markdown 文件，不引入数据库（目录结构即数据源）
  - 运行方式：一条命令 `uvicorn app:app --reload` 起本地服务
- 数据源位置（绝对路径，只读）：
  - `/Users/liuhaolin/code/Personal/claude_summary/daily_report/`
  - `/Users/liuhaolin/code/Personal/claude_summary/project_progress/`
- 部署环境：localhost only
- 预算：无

## 明确不希望的方向 (Q3)
- **不做在线部署**（只跑 localhost，不上 Vercel/云）
- 其余方向用户未禁止（账号登录、编辑功能、跨项目对比都未来可加，但 MVP 暂不做）

## 理想 MVP 范围 (Q4)
**中等版**：
- 项目列表页（枚举 `project_progress/` 下的 markdown 文件，每项目一行）
- 项目详情页：按日期倒序展示每日总结（技术决策 / 待办 / 反馈 / 评分）
- 评分趋势折线图（该项目历史每日加权总分 1-5）
- 打通 `daily_report/` 数据源（即使当前目录为空，也要能读当生成后的内容）

**暂不做（留 v2+）**：
- 跨项目聚合/对比视图
- 全文搜索
- TODO 聚合
- 账号/登录/多用户
- 编辑

## 代码风格偏好 (Q5)
skipped（由 dev-planner / dev 在合理默认下自决：类型注解、基础 README、不强制测试覆盖）
