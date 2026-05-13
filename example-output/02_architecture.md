---
agent: architect
version: 1
status: complete
inputs: [00_intent.md, 01_prd.md]
---

# 系统架构: progress-dashboard

## 数据源校准（写架构前先对齐真实数据）

在定稿架构前读了 `/Users/liuhaolin/code/Personal/claude_summary/project_progress/liuhaolin.md`，确认：

- **文件组织形式**：一个 `.md` 文件 = 一个项目；文件名（去 `.md`）= 项目名；文件首行是 `# <project> (~/)` 形式的 H1 标题（可选，不强依赖）。
- **日期分节**：文件内用 `## YYYY-MM-DD`（二级标题 + ISO 日期）作为每日条目分隔。`project_progress/liuhaolin.md` 样例里能看到 `## 2026-04-28` 与 `## 2026-04-27`。
- **每日条目子节**：固定四个三级标题 —— `### 技术决策与取舍` / `### 待办 / 后续` / `### 用户给我的偏好 / 反馈` / `### 工作评价`。部分日期还会出现可选的 `### Bug 根因与修复`。架构不要求子节齐全。
- **评分行格式**：真实样本里是 `**加权总分: 4.00 / 5**`（粗体包围 + 中文冒号 + 空格 + `/ 5`）。PRD 默认写的 `加权总分 X.XX / 5`（无冒号）与实际有出入。**正则需兼容**：`^\s*\*{0,2}\s*加权总分\s*[:：]?\s*([0-9]+\.?[0-9]*)\s*/\s*5\s*\*{0,2}\s*$`。允许：有/无粗体、中英文冒号、冒号可缺省、分数整数或一位/两位小数。
- **分数位置**：在每日条目 `### 工作评价` 子节内、表格之后，独占一行。

**基于校准，消除 PRD 开放问题前 3 个**：
- TBD-1（文件结构）：采纳 PRD 默认假设——一个文件一个项目、`## 日期` 分节。确认。
- TBD-2（daily_report 是否入 MVP）：**不入 MVP**。`daily_report/` 当前为空，由 `/daily-summary` 未来生成，在 MVP 里不读。架构预留 `repo.py` 的 `list_daily_reports()` / `load_daily_report(date)` 接口签名，但实现留 stub（返回 `[]`）；v2 加按日视图时替换实现即可，不改路由外部契约。
- TBD-3（评分正则）：按上面校准后的兼容正则实现，不用 PRD 原文的严格格式。

## 技术选型

采纳 orchestrator 推荐栈，**未否决**。理由：Python 生态与作者已有的 `/daily-summary` 脚本一致，FastAPI + Jinja2 是读文件渲染型小应用的最小可行组合，引入前端框架（React/Vue）对 4 个页面的 MVP 是过度工程。

| 层面 | 选择 | 理由 | 备选 |
|---|---|---|---|
| 语言 | Python 3.11+ | 与 `/daily-summary` 同生态；标准库已含 `pathlib` / `re` 足够解析 markdown | Node.js（换生态成本高，收益=0） |
| Web 框架 | FastAPI 0.110+ | 起服务一条命令、async 原生、路由声明简洁；比 Flask 更现代但学习成本相当 | Flask（够用，但 FastAPI 的类型依赖注入让 repo 层更干净）；Starlette（更底层，模板糖少） |
| 模板引擎 | Jinja2 3.x | 服务端渲染最轻方案，FastAPI 官方文档推荐；支持 `{% extends %}` 做基础布局复用 | 纯字符串拼 HTML（不可维护） |
| Markdown 渲染 | `markdown-it-py` | 纯 Python、CommonMark 合规、插件机制成熟、性能优于 `python-markdown`；渲染每日条目正文到 HTML | `python-markdown`（老牌但插件体系杂）；`mistune`（快但 API 稳定性历史较差） |
| 评分解析 | 标准库 `re` | 一个正则就够，引 parser 是杀鸡用牛刀 | 无 |
| 前端 JS | Vanilla JS（无构建） | 没有打包步骤 = 没有 `npm install` / `node_modules`，符合"一条命令启动"；Chart.js 通过 `<script src>` 引入 | Alpine.js / htmx（都可接受但 MVP 交互量 ~= 0，不需要） |
| 图表库 | Chart.js 4.x（CDN 或本地 vendor） | 折线图、tooltip、零配置；体积 ~60KB gzip；PRD F4/F10 需要的全部功能开箱即用 | Plotly（太重）；D3（自己画折线是过度劳动） |
| 静态资源 | FastAPI `StaticFiles` 挂 `/static` | Chart.js 本地 vendor 一份到 `static/vendor/chart.umd.js`，避免 localhost 启动后无网时图表不渲染 | CDN only（离线失败） |
| 数据访问 | 直接读文件系统 + 内存短 TTL 缓存（10s） | PRD F6 要"刷新即见"但每请求 re-read 对磁盘不友好；10s TTL 对人类用户"几乎实时"，对磁盘友好 | 纯每请求读（简单但浪费）；watchdog 文件监听（过度工程） |
| 部署 | `uvicorn app.main:app --reload --port 8765` | 一条命令，自带热重载；端口定 **8765**（避开 8000/3000/5000 常见冲突，消除 TBD-5） | `hypercorn`（无实际差异）；Docker（违反"localhost only, 零部署成本"） |
| 依赖管理 | `requirements.txt` + `venv` | 最低门槛，所有 Python 开发者都会；不引 poetry/uv 因为项目规模太小 | `pyproject.toml` + uv（更现代但对单文件项目是包袱） |

**消除 TBD-4（项目名来源）**：用文件名去后缀。理由：文件首行 `# liuhaolin (~/)` 含非语义后缀 `(~/)`，不如文件名干净且稳定。

**消除 TBD-5（端口号）**：**8765**。理由：非常见端口、易记（相邻递降）、不与常见开发服务冲突。

## 模块划分

### 目录结构

```
/Users/liuhaolin/code/Personal/claude_summary/
├── app/                          # Python 后端主包
│   ├── __init__.py
│   ├── main.py                   # FastAPI app 实例 + 路由注册入口
│   ├── config.py                 # 配置（数据目录绝对路径、端口、缓存 TTL）
│   ├── routes.py                 # HTTP 路由（/、/projects/{name}）
│   ├── repo.py                   # ★ 数据访问层（F11 扩展点）
│   ├── parser.py                 # markdown 解析（分日期块、抽评分、正文 → HTML）
│   ├── models.py                 # dataclass/pydantic: Project / DailyEntry / Score
│   └── templates/                # Jinja2 模板
│       ├── base.html             # 公共布局（<head>、导航、footer）
│       ├── index.html            # 项目列表页
│       ├── project.html          # 项目详情页（图表 + 日期条目列表）
│       └── _empty.html           # 空态组件
├── static/                       # 静态资源（FastAPI StaticFiles 挂载）
│   ├── css/style.css             # 全局样式（极简，<200 行）
│   ├── js/chart_init.js          # 初始化 Chart.js 的小脚本
│   └── vendor/chart.umd.js       # Chart.js 离线副本
├── project_progress/             # 【数据源，只读】已存在
├── daily_report/                 # 【数据源，只读】MVP 暂不读，留接口
├── requirements.txt
├── README.md                     # dev 阶段生成
└── .agents_workspace/            # agent 协作产物（不进运行路径）
```

### 模块职责与对外接口

- **`app/main.py`**：创建 `FastAPI` 实例、挂 `StaticFiles`、注册 `routes.py` 的 router、装配 Jinja2 `Templates` 对象。**不含业务**。

- **`app/config.py`**：暴露 `DATA_ROOT`（= `/Users/liuhaolin/code/Personal/claude_summary`）、`PROJECT_PROGRESS_DIR`、`DAILY_REPORT_DIR`、`PORT=8765`、`CACHE_TTL_SEC=10`。通过环境变量可覆盖（为未来部署留口）。

- **`app/routes.py`**：仅 2 条路由。
  - `GET /` → 调 `repo.list_projects()` → 渲染 `index.html`
  - `GET /projects/{name}` → 调 `repo.load_project(name)` → 若 None 返回 404（渲染 `_empty.html` 404 变体）→ 否则渲染 `project.html`，把评分序列 JSON 注入到页面给 `chart_init.js` 消费。
  - 错误处理：捕获 `FileNotFoundError` / `PermissionError` 转 500 友好页（非抛栈）。

- **`app/repo.py` ★ F11 核心扩展点**：封装所有"从哪里拿数据"的逻辑。对外签名：
  ```python
  def list_projects() -> list[ProjectSummary]: ...
  def load_project(name: str) -> Project | None: ...
  def list_daily_reports() -> list[DailyReportSummary]: ...   # v2 用，MVP 返回 []
  def load_daily_report(date: str) -> DailyReport | None: ... # v2 用，MVP 返回 None
  ```
  实现用 `pathlib.Path` 扫 `project_progress/*.md`，调 `parser.py` 拆分并返回 domain object。**路由层永远不直接 open 文件**。v2 换 DB 或加多用户时，只替换此文件实现。内含 10s TTL 的简单 dict 缓存，key = 文件路径 + mtime。

- **`app/parser.py`**：纯函数。
  ```python
  def split_dates(markdown_text: str) -> list[DailyEntry]: ...   # 按 ## YYYY-MM-DD 切块
  def extract_score(section_markdown: str) -> float | None: ...  # 正则抽加权总分
  def render_section_html(section_markdown: str) -> str: ...     # markdown-it-py 渲染
  ```
  无状态、无 I/O、易单测。

- **`app/models.py`**：`@dataclass(frozen=True)`
  ```python
  class DailyEntry: date: str; score: float | None; html: str
  class Project: name: str; entries: list[DailyEntry]  # 按日期 desc
  class ProjectSummary: name: str; last_update: str; last_score: float | None
  ```

- **模板 `project.html`**：顶部 `<canvas id="scoreChart">` + `<script id="scoreData" type="application/json">{{ scores_json }}</script>`，下方 `{% for entry in project.entries %}` 渲染每日 HTML。`chart_init.js` 读 `scoreData` JSON 并调用 Chart.js。若 `entries` 空或全无评分，用 `_empty.html` 片段替代。

### 模块到 PRD 功能的映射

| PRD F# | 主要模块 |
|---|---|
| F1 列表 | `repo.list_projects` + `routes./` + `index.html` |
| F2 详情 | `repo.load_project` + `parser.split_dates` + `parser.render_section_html` + `project.html` |
| F3 评分抽取 | `parser.extract_score` |
| F4 折线图 | `project.html` + `static/js/chart_init.js` + `static/vendor/chart.umd.js` |
| F5 启动命令 | `app/main.py` + `uvicorn` CLI（README 写明） |
| F6 实时读 | `repo.py` 的 10s TTL 缓存 + 不开 uvicorn 工作进程多副本（单 worker） |
| F7 空态 | `_empty.html` + `routes.py` 的 `None` 分支 |
| F8 锚点 | `project.html` 给每日块 `id="{{ entry.date }}"` |
| F9 倒序 | `repo.list_projects` 按文件最新 `##` 日期倒序，`load_project` 按日期 desc |
| F10 tooltip | Chart.js 默认 tooltip 即满足 |
| F11 扩展点 | `repo.py` 独立模块 + 对外函数签名稳定 |

## 数据流

主流程（项目详情页请求）：

```
Browser GET /projects/liuhaolin
        │
        ▼
FastAPI routes.py  ─────────► repo.load_project("liuhaolin")
        │                           │
        │                           ├── 查 TTL 缓存 (key=path+mtime)
        │                           │       │
        │                           │       └── miss ──► pathlib 读 project_progress/liuhaolin.md
        │                           │                         │
        │                           │                         ▼
        │                           │                   parser.split_dates(text)
        │                           │                         │   ├─► parser.extract_score(section) ─► float | None
        │                           │                         │   └─► parser.render_section_html(section) ─► HTML (markdown-it-py)
        │                           │                         ▼
        │                           │                   Project(name, [DailyEntry...])
        │                           ▼
        │                     返回 Project domain object
        ▼
Jinja2 渲染 project.html（注入 scores_json）
        │
        ▼
HTML + <script src="/static/vendor/chart.umd.js"> + /static/js/chart_init.js
        │
        ▼
Browser 渲染折线图（Chart.js 读 <script id="scoreData"> 的 JSON）
```

首页请求：`GET /` → `repo.list_projects()` 扫 `project_progress/*.md` → 对每个文件只解析第一个 `##` 块拿 last_update/last_score（而非全量渲染）→ 按 last_update desc 排序 → 渲染 `index.html`。

**I/O 热路径**：在一次请求内，同一文件最多读一次（缓存 or 本次读完）；parser 是纯 CPU，不重复解析同文本。

## 外部依赖

### Python 包（`requirements.txt`）

```
fastapi>=0.110,<1.0
uvicorn[standard]>=0.27,<1.0
jinja2>=3.1,<4.0
markdown-it-py>=3.0,<4.0
```

仅 4 个直接依赖。**不引入**：
- 数据库驱动（PRD 明禁）
- pydantic 显式（FastAPI 自带 v2，模型层用 dataclass 即可，不强依赖）
- 文件监听库 watchdog（TTL 缓存已够）
- 测试框架（intent Q5 跳过，dev 可自行加 pytest）

### Node 包

**无**。vanilla JS + Chart.js 本地 vendor（下载 `chart.umd.js` 一份放 `static/vendor/`，不走 npm）。

### 系统依赖

- Python 3.11+（为 `str | None` union 语法；3.10 也可，但 3.11 是当前主流）
- 无需 Node / npm / Docker / DB

## 关键技术风险

| 风险 | 影响 | 缓解方案 |
|---|---|---|
| **R1：评分正则与未来生成器格式漂移** —— `/daily-summary` 当前产出 `**加权总分: X.XX / 5**`，但 SKILL.md 迭代可能改成 `加权总分：X.XX/5`、`Weighted: X/5` 等变体，正则一旦漏匹配会导致图表数据点缺失而无任何报错。 | 中：图表断点用户难以察觉，可能误判项目"无评分" | ① parser.extract_score 写宽松正则（校准段已给）并加 `logging.warning` 打印解析不到分数但含"加权总分"关键字的行，便于发现漂移；② 在 `repo.load_project` 返回时顺便统计 `score_coverage = 有分日期数 / 总日期数`，详情页顶部状态栏显示（例如 "12/15 天有评分"），让用户一眼发现异常。 |
| **R2：`##` 日期分节符与正文冲突** —— 用户可能在 `### 技术决策` 里写 `## 某个提案` 这种 markdown 标题，被 split_dates 误判成日期分隔。样例文件里 `/daily-summary` 已经用 `> ` 前缀规避了，但项目进度文件未来可能手动编辑。 | 中：一个误判会让整篇从某行开始错位 | `parser.split_dates` 不只匹配 `^## `，而是匹配 `^##\s+(\d{4}-\d{2}-\d{2})\s*$` —— 必须整行是"`##` + 空格 + ISO 日期 + 行尾"才算分隔符。普通 `## 某标题` 不会触发。 |
| **R3：markdown-it-py 渲染 `{% ... %}` Jinja 语法导致模板注入** —— 正文里如果写了 Jinja 语法或脚本标签，在 `{{ entry.html \| safe }}` 时会被执行/注入。 | 高（XSS/模板越权）但 localhost only 场景下实际影响低 | ① Jinja 模板里用 `{{ entry.html \| safe }}` 渲染 markdown-it-py 的输出（markdown-it-py 默认已 HTML escape 不受信标签；开启 `html=False` 禁用内联 HTML）；② 不在 markdown 渲染结果中二次求值 Jinja。 |
| **R4：I/O 热路径 —— 每次请求扫目录 + 读所有文件** —— 随项目数量增长，首页每次请求都 open 所有 `.md`。当前 1 个文件无感，50 个文件 + 每个 10KB 时首页请求 ~50ms（可接受），但要提前设计。 | 低：当前规模无感 | ① `repo.py` 加 mtime-based TTL 缓存（key=path, value=(mtime, Project)），缓存命中直接返回；② 首页只解析每个文件的 `## YYYY-MM-DD` 首行 + 其所在块抽评分，不渲染全文 HTML。 |
| **R5：Chart.js 离线可用性** —— 如果只用 CDN，用户第一次启动在离线环境或内网隔离会看不到图。 | 低但体验损害明显 | 本地 vendor：下载 `chart.umd.js` 一份到 `static/vendor/`，模板写死 `<script src="/static/vendor/chart.umd.js">`。增加 ~80KB 但换来离线可用。README 说明"首次需在线下载一次"或提供 curl 命令。 |

## 回答 PRD 的开放问题

逐条处理（并见上面"数据源校准"一节，结论在此汇总）：

- **TBD-1 文件结构**：**一个文件一个项目，文件内 `## YYYY-MM-DD` 分节**。已由样本校准，采纳 PRD 默认。
- **TBD-2 daily_report/ MVP 是否读**：**不读**。`repo.py` 暴露 stub 接口签名，实现返回空；v2 加按日视图时只换 repo 实现，路由与模板加新页面即可。
- **TBD-3 评分正则**：见校准段。用宽松正则 `^\s*\*{0,2}\s*加权总分\s*[:：]?\s*([0-9]+\.?[0-9]*)\s*/\s*5\s*\*{0,2}\s*$`。解析不到但含"加权总分"字样时 `logging.warning`，便于发现生成器格式漂移。
- **TBD-4 项目名来源**：**文件名去 `.md` 后缀**。理由已述。
- **TBD-5 端口号**：**8765**。理由已述。

## 开放问题

- **OQ-1（遗留给 dev 阶段）**：`/daily-summary` 未来是否会在 `project_progress/` 写子目录（比如 `project_progress/<project>/<date>.md` 拆分单日一文件）？若会，`repo.list_projects` 要能识别"目录也算一个项目"。建议 dev 先假定纯文件、但在 README 标注"未来若拆目录需在 repo.py 增加目录扫描分支"，不提前实现。
- **OQ-2（非紧急）**：Chart.js vendor 文件不纳入仓库 VCS 还是纳入？纳入=即下即用，体积 +80KB；不纳入=首次启动需在线。建议 dev 阶段加一个 `scripts/fetch_vendor.sh`，首次启动如 vendor 缺失自动下载，README 提示。
- **OQ-3（监控）**：是否需要一个 `/health` 或 `/debug/stats` 端点显示当前缓存命中率、解析失败行数？MVP 不做，但在 `repo.py` 的 logging.warning 已经能从 uvicorn 日志看到。
