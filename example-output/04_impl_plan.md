---
agent: dev-planner
version: 1
status: complete
inputs: [01_prd.md, 02_architecture.md, 03_tech_design.md]
---

# 实施计划: progress-dashboard

本计划把 architecture + tech design 落实到"dev 照着 1..N 走、每步都能跑"的顺序。**MVP Dev 阶段的硬目标**：完成"最小可验证切片"——让 `uvicorn app.main:app --reload --port 8765` 起服务、浏览器访问 `http://localhost:8765/` 不报错（显示真实首页或空态，不要求完整 P0 功能）。完整 P0（F1~F7）的实现路径本计划全部覆盖，dev 第一轮做到切片跑通即可返回，剩余切片由后续会话或用户续跑。

## 代码组织

```
/Users/liuhaolin/code/Personal/claude_summary/
├── app/
│   ├── __init__.py              # 空文件
│   ├── main.py                  # FastAPI app 实例 + StaticFiles 挂载 + router 注册 + vendor 启动检查
│   ├── config.py                # DATA_ROOT / PROJECT_PROGRESS_DIR / DAILY_REPORT_DIR / PORT=8765 / CACHE_TTL_SEC=10
│   ├── models.py                # DailyEntry / Project / ProjectSummary / DailyReport(Summary) dataclass
│   ├── parser.py                # split_dates / extract_score / render_section_html（纯函数）
│   ├── repo.py                  # list_projects / load_project + TTL + mtime 缓存（F11 扩展点）
│   ├── routes.py                # GET / 与 GET /projects/{name} + HTTPException handler
│   └── templates/
│       ├── base.html            # <head> + <body> 骨架，含 {% block content %}
│       ├── index.html           # 项目列表
│       ├── project.html         # 详情页：状态栏 + <canvas> + scoreData <script> + entries 循环
│       └── _empty.html          # 空态 / 404 / 500 统一模板，接 message 变量
├── static/
│   ├── css/style.css            # 极简样式 <200 行
│   ├── js/chart_init.js         # 从 <script id="scoreData"> 读 JSON，调 Chart.js 初始化
│   └── vendor/chart.umd.js      # 不入 VCS，scripts/fetch_vendor.sh 下载
├── scripts/
│   └── fetch_vendor.sh          # 下载 chart.umd.js@4.4.1 到 static/vendor/
├── tests/
│   ├── __init__.py              # 空文件
│   └── test_parser.py           # extract_score + split_dates 的单测（techlead 给的样例）
├── project_progress/            # 【已存在，只读】
├── daily_report/                # 【已存在，只读，MVP 不读】
├── requirements.txt             # fastapi / uvicorn[standard] / jinja2 / markdown-it-py
├── .gitignore                   # 至少含 static/vendor/chart.umd.js, __pycache__, .venv
└── README.md                    # 启动步骤 + vendor 下载 + 已知限制
```

**顶层目录说明**：
- `app/`：Python 后端主包。业务全部在这里。
- `app/templates/`：Jinja2 模板，FastAPI Templates 对象加载。
- `static/`：走 FastAPI StaticFiles 挂到 `/static`，浏览器直接请求。
- `scripts/`：非运行期辅助脚本（目前只有 vendor 下载）。
- `tests/`：pytest 单测，只覆盖 parser 两个函数（techlead 给了固定样例）。
- `project_progress/` / `daily_report/`：只读数据源，app 不写。

## 改动顺序 (Golden Path)

按"依赖 + 能验证"排序。**第 1~5 步 = 最小可验证切片**；走完 5 步后 `uvicorn app.main:app --reload --port 8765` 起服务、访问 `/` 能看到首页（即便是空态 / hello 文案）。6 之后是逐步补齐 P0。

1. **依赖与目录骨架**：创建 `requirements.txt`（4 个包）、`.gitignore`、空的 `app/__init__.py` / `tests/__init__.py`。建 venv 装依赖。为什么第一步：没有依赖后面啥都跑不了。**验证**：`pip install -r requirements.txt` 无错。

2. **`app/config.py`**：写常量（`DATA_ROOT` = 项目根绝对路径，`PROJECT_PROGRESS_DIR` = `DATA_ROOT / "project_progress"`，`PORT = 8765`，`CACHE_TTL_SEC = 10`），支持 `os.getenv` 覆盖。为什么第二步：所有模块都 import 它，零依赖。**验证**：`python -c "from app.config import PROJECT_PROGRESS_DIR; print(PROJECT_PROGRESS_DIR)"` 打印出绝对路径。

3. **`app/main.py` 最小版**（**切片关键步**）：创建 `FastAPI()` 实例、挂 `StaticFiles(directory="static")` 到 `/static`、装 `Jinja2Templates(directory="app/templates")`。先不注册 routes.py；直接在 main.py 里写一个 inline 的 `@app.get("/")` 返回 `PlainTextResponse("hello")`。**此时 `uvicorn app.main:app --port 8765` 起得来、`curl localhost:8765/` 打印 `hello`**。为什么第三步：这是"能跑起来"的验证点。如果后面哪步挂了，先回到这个 known-good 状态。**验证**：浏览器访问 `http://localhost:8765/` 看到 "hello"。

4. **`app/templates/base.html` + `_empty.html` + `index.html`（占位版）**：base 含 `<!doctype html>` / `<head>` / `{% block content %}`；`_empty.html` 接 `{status_code, message}` 变量渲染；`index.html` extends base、硬编码"暂无项目"调 `_empty.html`（不接真实数据）。改 `main.py` 的 `/` 改为 `templates.TemplateResponse("index.html", {"request": request})`。**验证**：浏览器访问 `/` 看到 base 布局 + "暂无项目" 文案。切片完成。

5. **`static/css/style.css` + `scripts/fetch_vendor.sh` + README 最小版**：样式极简（reset + 容器 + 列表 + section），README 写清楚三条命令（`python -m venv .venv`、`pip install -r requirements.txt`、`./scripts/fetch_vendor.sh`、`uvicorn app.main:app --port 8765`）。`fetch_vendor.sh` 按 techlead 流程 7 的脚本形状写。此时切片完整：起服务、有样式、首页渲染、vendor 脚本就绪（即便 vendor 未下载也不影响首页）。

---

**以下 6..12 步是补齐 P0，每步结束都仍能起服务。dev 按顺序做到哪步就交到哪步，都是可运行状态。**

6. **`app/models.py`**：按 techlead 数据模型章节写 5 个 `@dataclass(frozen=True, slots=True)`。`Project.have_score` / `Project.total` 做成 `@property`。此步不需要改路由，只是把类型定义好供后续导入。**验证**：`python -c "from app.models import Project, DailyEntry; print('ok')"`。

7. **`app/parser.py`（含单测同步写）**：
   - `extract_score(text)`：按 techlead 流程 2 的正则 + 越界检查 + warning 日志。
   - `split_dates(text)`：按 techlead 流程 1 的 `re.finditer` 伪代码。
   - `render_section_html(text)`：按 techlead 流程 3 的 MarkdownIt 配置（`html=False` 必开）。
   - **同时写 `tests/test_parser.py`**：把 techlead 给的 5 个正例 + 5 个反例全覆盖到 `test_extract_score_*`；`test_split_dates_*` 至少覆盖：空文件、单日期块、多日期块、日期穿插正文 `## 某标题`（R2 回归用例）。
   **验证**：`pytest tests/ -v` 全绿。

8. **`app/repo.py`（骨架 + list_projects）**：
   - 加两个模块级 dict：`_LIST_CACHE`、`_FILE_CACHE`。
   - 写 `_quick_summary(path)`（techlead 流程 5 的伪代码），返回 `ProjectSummary`。
   - 写 `list_projects() -> list[ProjectSummary]`：按 techlead 流程 4 的 key 设计（TTL + dir signature）。排序按 `last_update` desc，`None` 排最后。
   - **stub 写 `load_project(name) -> Project | None` = return None；`list_daily_reports() -> []`；`load_daily_report(date) -> None`**。Docstring 注明"MVP stub，v2 扩展点"。
   - 在 `repo.py` 顶部 docstring 标注 OQ-1 的目录扫描迁移路径。
   **验证**：`python -c "from app.repo import list_projects; print(list_projects())"` 在有 `project_progress/liuhaolin.md` 时打印 1 个 `ProjectSummary`。

9. **`app/routes.py` + 接入 main.py（完成 F1）**：
   - 新建 `APIRouter`，`@router.get("/")` 调 `repo.list_projects()`，渲染 `index.html`，传 `projects=[...]`。
   - 改 `index.html`：`{% if projects %}` 走 `<ul>`（每行项目名 + 最近更新 + 最近评分），`{% else %}` 走 `_empty.html` 片段。
   - `main.py` 移除 inline `/`，改成 `app.include_router(router)`。
   - 加全局 `@app.exception_handler(Exception)` 走 techlead 错误处理表（500 渲染 `_empty.html`）。
   **验证**：浏览器访问 `/` 看到 `liuhaolin` 一行，显示最近日期 + 最近评分。F1 完成。

10. **`repo.load_project` 真实实现 + F3 打通**：
    - 读单文件 → `parser.split_dates` → 每块 `extract_score` + `render_section_html` → 构造 `DailyEntry` → `sorted(entries, key=lambda e: e.date, reverse=True)` → 返回 `Project(entries=tuple(...))`。
    - mtime-based 缓存（techlead 流程 4 中 `_FILE_CACHE` 设计）。
    - `name` 校验：reject `..`、`/`、空串（返回 None）。文件不存在也返回 None。
    - `PermissionError` / `UnicodeDecodeError` 抛出（由路由层转 500）。
    **验证**：`python -c "from app.repo import load_project; p = load_project('liuhaolin'); print(p.name, p.total, p.have_score)"`。

11. **路由 `/projects/{name}` + `project.html`（完成 F2 + F4）**：
    - `@router.get("/projects/{name}")`：调 `load_project`，None → 返回 404（渲染 `_empty.html` with status_code=404, message="项目不存在"）；否则构造 `scores_data = [{"date": e.date, "score": e.score} for e in project.entries if e.score is not None]` 传给模板。
    - `project.html`：顶部 `<h1>`、状态栏 `{{ project.have_score }} / {{ project.total }} 天有评分`，`<canvas id="scoreChart">`，`<script id="scoreData" type="application/json">{{ scores_data | tojson }}</script>`（**必须用 tojson，不要手拼 json.dumps**），下方 `{% for entry in project.entries %}<section id="{{ entry.date }}"><h2>{{ entry.date }}</h2>{{ entry.html | safe }}</section>{% endfor %}`。空 entries / 0 评分点分支按 techlead 契约。
    - `static/js/chart_init.js`：`JSON.parse(document.getElementById('scoreData').textContent)` → 构造 Chart.js line dataset（Y 轴 0-5 范围固定，tooltip 默认）。
    - `project.html` 底部 `<script src="/static/vendor/chart.umd.js"></script><script src="/static/js/chart_init.js"></script>`。
    **验证**：浏览器访问 `/projects/liuhaolin`，看到折线图 + 每日条目。F2 / F4 完成。

12. **F7 / F8 / F9 细节 + README 终稿**：
    - F7 空态兜底：确认清空 `project_progress/` 后 `/` 不报 500（已在第 9 步实现）；访问 `/projects/不存在` 返回 404 页（已在第 11 步实现）。加一个 `project_progress/` 不存在的防御分支（`repo.list_projects` 内 `if not dir.exists(): return []` + `logging.warning`）。
    - F8 锚点：第 11 步 `<section id="{{ entry.date }}">` 已支持，手动验证 `/projects/liuhaolin#2026-04-28` 能跳。
    - F9 倒序：第 8 步 sort 已做，手动验证。
    - README 补：端口、数据源目录、vendor 脚本、已知限制（离线首次需跑 fetch_vendor.sh）、测试命令 `pytest tests/`。
    **验证**：完整走一遍 PRD 验收标准 F1~F7。全绿则 P0 全部完成。

## 技术风险点 / 已知坑

**这些是 dev 写代码时真会踩的坑，不是架构层的风险。**

- **[R-dev-1] `tojson` filter 必须用、不能手拼 `json.dumps`**（techlead 流程 6）：`project.html` 里写 `{{ scores_data | tojson }}`，传进去的是 **Python list/dict 对象**，不是 `json.dumps(obj)` 之后的字符串。如果手拼，项目名含 `</script>` 时会 XSS 或 HTML 结构破坏。dev 请手动验证：改一个 markdown 项目名为 `</script><h1>pwn</h1>.md`（或 `entry.score` 传一个诡异值），渲染源码搜 `</script>` 应只出现在 chart 脚本结尾、不在 scoreData 块内。

- **[R-dev-2] `markdown-it-py` 必须 `html=False`**（techlead 流程 3）：`MarkdownIt("commonmark", {"html": False, ...})`。这是 XSS 防线之一。默认是 True。dev 写完后人工验证：在某日 markdown 里写一行 `<script>alert(1)</script>`，渲染后应显示为字面量文字而非弹窗。

- **[R-dev-3] `split_dates` 正则必须严格整行 + ISO 日期**（techlead 流程 1，R2 缓解）：`^##\s+(\d{4}-\d{2}-\d{2})\s*$` + `re.MULTILINE`。不要贪心写成 `^##`，会把 `### 技术决策` 里用户手写的 `## 提案 A` 当成日期分隔符。test_parser.py 必须有对应回归用例。

- **[R-dev-4] `extract_score` 越界返回 None + warning**（techlead 流程 2，R1 缓解）：正则匹配到但 `val > 5.0` 或 `val < 0` 时不要返回 `val`，返回 `None` 并 `logging.warning`。还有一条：**匹配失败但 markdown 内含 `"加权总分"` 字符串**时也 `logging.warning`（格式漂移告警）。单测 `test_extract_score_out_of_range` 和 `test_extract_score_no_match_but_keyword` 必须覆盖。

- **[R-dev-5] `name` 路径穿越校验**（techlead 错误处理表）：`load_project(name)` 进门第一件事是 reject `"/"`、`".."`、空串、绝对路径。建议直接 `if not re.fullmatch(r'[A-Za-z0-9_\-.]+', name): return None`。**不要**在拼路径后再检查（`PROJECT_PROGRESS_DIR / name` 如果 `name = "../etc/passwd"` 会逃出目录）。

- **[R-dev-6] `Project.entries` 必须是 `tuple` 不是 `list`**（techlead 数据模型）：`@dataclass(frozen=True)` 配合 `tuple` 才真正不可变，才能安全放进缓存。`repo.load_project` 最后一步 `entries=tuple(sorted(...))`。`list` 会让 frozen 形同虚设。

- **[R-dev-7] `_FILE_CACHE` 的 mtime 失效不能用缓存时间 + TTL**（techlead 流程 4）：`load_project` 的缓存 key 是文件 abs path，失效判据 **只看 mtime**，不看 TTL。每次进来都 `path.stat().st_mtime` 比一下。TTL 是 `list_projects` 目录扫描用的，两处机制不同别混。

- **[R-dev-8] Chart.js vendor 缺失不应让 app 挂**（techlead 流程 7）：`_check_vendor_on_startup` 只 `logging.warning`，不 raise。app 必须能在 vendor 缺失时启动，只是详情页图表加载不出来（浏览器 404 一次 script）。这对 dev 调试很关键——安装 vendor 前也能跑切片。

- **[R-dev-9] `scripts/fetch_vendor.sh` 要可重入**（techlead 流程 7 伪代码已给）：如果 vendor 文件已存在就 `echo skipping; exit 0`，不要覆盖。避免 dev 反复调试时每次都重下。

- **[R-dev-10] FastAPI 的 `Request` 参数是 Jinja2 模板响应必需的**：`templates.TemplateResponse("x.html", {"request": request, ...})` 必须传 `request`，否则 FastAPI 报错。路由函数签名要 `async def index(request: Request)`。

- **模块行数量级参考**（帮 dev 判断是不是越写越歪）：
  - `config.py` ~20 行
  - `models.py` ~60 行
  - `parser.py` ~80 行
  - `repo.py` ~150 行（缓存逻辑占一半）
  - `routes.py` ~60 行
  - `main.py` ~50 行
  - 每个模板 20~80 行
  - `test_parser.py` ~100 行（覆盖 techlead 给的 10 个样例 + 边界）
  - **总代码量预估 < 800 行 Python + 模板**。超过 1500 行大概率过度设计了。

## 测试策略

**原则**：P0 的正则解析是业务核心，必须单测（techlead 已给固定样例）；其他模块靠手动端到端验证，不强求覆盖率。

- **单元测试（必须）**：
  - `tests/test_parser.py`：
    - `test_extract_score_*`：techlead 流程 2 给的 5 个正例 + 5 个反例，一对一对应一个 test case（10 个测试函数或 pytest.mark.parametrize）。**这些是硬门槛，全部必须绿**。
    - `test_split_dates_empty`：空字符串 → `[]`
    - `test_split_dates_single`：单个 `## 2026-04-30` 块 → 长度 1、body 正确
    - `test_split_dates_multiple`：3 个日期块 → 长度 3、body 不串
    - `test_split_dates_nested_heading`：正文含 `## 某提案`（非 ISO 日期） → 不被当分隔符（R2 回归）
    - `test_split_dates_duplicate_date`：同日期出现两次 → 保留两份（不去重）
  - 跑法：`pytest tests/ -v`
  - 覆盖率目标：parser.py 两个函数 ~90%+；其他模块不设目标。

- **集成测试（不做自动化，手动走）**：
  - **PRD 验收标准 F1~F7 逐条手动跑一遍**（dev 在第 12 步交付前做）。具体场景：
    - F1：`project_progress/` 放 2 个 md，首页看到 2 行 + 最近日期 + 最近评分，点击跳转。
    - F2：详情页 3 个日期块倒序渲染，子节标题可见。
    - F3：给一段含分数的 markdown，控制台调 `extract_score` 返回对应浮点；缺分数行返回 None 不崩。
    - F4：详情页顶部有折线图，Y 轴 0-5；1 评分点能渲染；0 评分点显示占位。
    - F5：`uvicorn app.main:app --port 8765` 启动后 3 秒内首页可见。
    - F6：启动后新增一个 md 文件，等 10s（TTL）或重启，刷新首页新项目出现。
    - F7：清空 `project_progress/`（或改名），首页 200 + "暂无项目"，不 500。访问 `/projects/不存在` 返回 404 页。

- **手动验收专项（自动化不经济）**：
  - **XSS/注入**：按 R-dev-1 / R-dev-2 描述验证（markdown 内写 `<script>`、项目名含 `</script>`）。
  - **路径穿越**：访问 `/projects/../../etc/passwd`、`/projects/..`、`/projects/` 应返回 404 不 500 不泄漏。
  - **视觉**：折线图 tooltip 显示日期 + 分数（F10 P1，有余力做）；样式不错乱（宽屏 + 窄屏各看一眼）。
  - **离线**：断网启动，首页能开（vendor 已下载过的情况下）；若未下过 vendor，`logging.warning` 能看到提示。

- **不做**：
  - FastAPI 路由的 `TestClient` 集成测试（MVP 规模不值得）
  - 性能/压力测试（PRD 明确单用户本地用）
  - 前端 JS 单测（chart_init.js <30 行）

## 对 Dev 的提示

- **MVP Dev 阶段只做"最小可验证切片"（改动顺序第 1~5 步）**：完成到 `uvicorn` 能起、`/` 不报错即可返回 done。第 6~12 步是完整 P0 路径，本轮做多少看时间；没做完的部分在交接时列清楚"已完成到第 N 步"，下一会话继续。**不要硬抢一次性做完所有 P0**（上下文风险大）。
- **第一件事不是写 app/main.py，而是把 venv 和 requirements.txt 搞定**。没有依赖写啥都白写。
- **写完 parser.py 立刻写 test_parser.py**，不要等到最后。extract_score 的正则 edge case 很多，不单测会反复返工。
- **模板 debug 神器**：`uvicorn --reload` + 浏览器"查看网页源代码"。500 页的真实栈在 uvicorn 控制台 stderr，别只看浏览器。
- **`{{ ... | safe }}` 用在哪**：仅 `{{ entry.html | safe }}`（markdown-it-py 已保证安全）。scoreData 用 `| tojson`，**不要** `| safe`。其他任何地方有 `| safe` 都要警惕。
- **调试缓存别抓狂**：改了代码如果刷新页面还是旧数据，想想 `_FILE_CACHE` / `_LIST_CACHE`。最简单的清法：重启 uvicorn（`--reload` 会自动重启，但触发条件是代码改动不是数据改动）；或者临时在 `repo.py` 顶部把两个 dict 清空并重启。
- **ISO 字典序 == 日期序**：`sorted(entries, key=lambda e: e.date, reverse=True)` 直接对 `"YYYY-MM-DD"` 字符串排就对了，不要 `datetime.strptime`。
- **`logging` 初始化**：`main.py` 顶部一行 `logging.basicConfig(level=logging.INFO)` 就够，不引 loguru/structlog。warning 会走 stderr，`uvicorn` 会一起打印。
- **README 必须包含**（dev 最后一步别忘）：
  1. `python -m venv .venv && source .venv/bin/activate`
  2. `pip install -r requirements.txt`
  3. `./scripts/fetch_vendor.sh`（说明这是一次性的 + 需要网络）
  4. `uvicorn app.main:app --reload --port 8765`
  5. 打开 `http://localhost:8765/`
  6. 可选：`pytest tests/` 跑单测
  7. 已知限制：vendor 需在线首次下载；10s 缓存故新增 md 最多等 10s 才显示；不支持并发写。
- **`scripts/fetch_vendor.sh` 要 `chmod +x`**，否则 `./scripts/fetch_vendor.sh` 跑不动。README 里也说一声或在脚本加文档。
- **本项目特有约定**：
  - `config.DATA_ROOT` 写死为 `/Users/liuhaolin/code/Personal/claude_summary`（orchestrator 指定的作者本地路径），但用 `os.getenv("DATA_ROOT", ...)` 留口。
  - 端口 **8765**，别改成 8000。
  - `static/vendor/` 进 `.gitignore`，但 `static/vendor/.gitkeep` 可选（让空目录进仓库）。

## 开放问题

- **[OQ-plan-1]** techlead 的 TBD-dev-1（`project_progress/` 子目录结构）继承：本计划按"纯文件"实现，`repo.list_projects` 只 `glob('*.md')`。**不预实现目录分支**。若 `/daily-summary` 未来拆子目录需在 repo.py 加分支 + 更新测试。在 `repo.py` 顶部 docstring 标注。
- **[OQ-plan-2]** techlead 的 TBD-dev-5（`UnicodeDecodeError` 处理）继承：本计划按 techlead 决定抛 500。若实际跑起来发现有文件编码混杂，dev 可临时 fallback 到 `errors='replace'` + `logging.warning`，不视为 scope creep。
- **[OQ-plan-3]** 测试框架 pytest 未在 `requirements.txt`：架构说"dev 可自行加 pytest"，本计划建议加 `pytest>=7.0,<9.0` 到 requirements.txt（或单独 `requirements-dev.txt`）。dev 自决。
- **[OQ-plan-4]** `fetch_vendor.sh` 下载失败时的用户体验：目前脚本 `set -euo pipefail` 会直接退出码非 0。app 启动时 vendor 缺失只 warning。两处均不致命。若用户反馈"看不到图且不知为何"，v2 可加模板内 fallback `onerror` 文案。MVP 不做。
- **[OQ-plan-5]** dev 未完成全部 12 步时的交接格式：建议在 `.agents_workspace/` 下或 README 顶部记录"已完成到第 X 步，未完成：[...]"，下一会话 orchestrator 能快速接手。
