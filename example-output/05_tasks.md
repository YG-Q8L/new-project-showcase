---
agent: pjm
version: 1
status: complete
inputs: [01_prd.md, 02_architecture.md, 03_tech_design.md, 04_impl_plan.md]
---

# 任务拆分: progress-dashboard

## Top P0 任务（Dev 最优先处理，MVP 第一阶段必达）

这 7 个任务构成"最小可验证切片 + F1 项目列表"核心路径，dev 本轮会话应至少完成 T1~T7：

1. **T1**：依赖与目录骨架（venv + requirements.txt + __init__.py + .gitignore）
2. **T2**：`app/config.py` 常量与环境变量覆盖
3. **T3**：`app/main.py` 最小版（FastAPI + StaticFiles + hello 响应）  **← 切片起服务关键**
4. **T4**：基础模板 base.html / _empty.html / index.html 占位版
5. **T5**：style.css + scripts/fetch_vendor.sh + README 最小版  **← 切片完成**
6. **T6**：`app/models.py` 五个 dataclass
7. **T7**：`app/parser.py` 三个纯函数 + 完整单测（parser 是业务核心）

T8~T11 在有余力时继续（F1 通路 + F2/F3/F4 详情页）。T12~T15 为 post-MVP-dev 补齐与收尾，可交由下一会话续跑。

---

## Milestones

- **M0 - 最小可验证切片**: T1..T5，估时 ~2-3h。完成后 `uvicorn app.main:app --reload --port 8765` 起服务、`/` 返回 base 布局 + "暂无项目"文案、静态资源挂载正常。对应 dev-planner 第 1~5 步。
- **M1 - 解析内核 + F1 项目列表**: T6..T9，估时 ~3-4h。完成后首页能真实枚举 `project_progress/*.md`，显示项目名 + 最近日期 + 最近评分；parser 单测全绿。对应 dev-planner 第 6~9 步。
- **M2 - 项目详情 + 图表 (F2/F3/F4)**: T10..T11，估时 ~2-3h。完成后 `/projects/{name}` 渲染每日条目倒序 + Chart.js 折线图；F3 评分抽取在真实数据上打通。对应 dev-planner 第 10~11 步。
- **M3 - P0 收尾 + 验收 + README 终稿 (F7/F8/F9)**: T12..T15，估时 ~1.5-2h。完成后 PRD 验收标准 F1~F7 逐条通过，README 含完整启动与限制说明。对应 dev-planner 第 12 步。

---

## Task List

| ID | 任务 | 依赖 | 估时 | Milestone | 优先级 | 对应 US/F | MVP 边界 |
|---|---|---|---|---|---|---|---|
| T1 | 创建 `requirements.txt`（fastapi / uvicorn[standard] / jinja2 / markdown-it-py 四个包，附 pytest 到 requirements-dev.txt）、`.gitignore`（`static/vendor/chart.umd.js`, `__pycache__`, `.venv`, `*.pyc`）、空 `app/__init__.py` 与 `tests/__init__.py`；建 venv 并 `pip install -r requirements.txt` 无错 | - | 0.5h | M0 | P0 | F5 | dev |
| T2 | 实现 `app/config.py`：`DATA_ROOT`（默认 `/Users/liuhaolin/code/Personal/claude_summary`）、`PROJECT_PROGRESS_DIR`、`DAILY_REPORT_DIR`、`PORT=8765`、`CACHE_TTL_SEC=10`；全部走 `os.getenv("...", default)`；`python -c "from app.config import PROJECT_PROGRESS_DIR; print(PROJECT_PROGRESS_DIR)"` 打印绝对路径 | T1 | 0.5h | M0 | P0 | F5 | dev |
| T3 | 实现 `app/main.py` 最小版：创建 `FastAPI()` 实例、挂 `StaticFiles(directory="static")` 到 `/static`、初始化 `Jinja2Templates(directory="app/templates")`、inline `@app.get("/")` 返回 `PlainTextResponse("hello")`；顶部 `logging.basicConfig(level=logging.INFO)`；**验收**: `uvicorn app.main:app --port 8765` 起来、`curl localhost:8765/` 返回 `hello` | T2 | 0.5h | M0 | P0 | F5 | dev |
| T4 | 创建 `app/templates/base.html`（含 `<!doctype>`、`<head>` 带样式链接、`{% block content %}`）+ `_empty.html`（接 `status_code` / `message` 变量）+ `index.html` 占位版（extends base，硬编码调 `_empty.html` 显示"暂无项目"）；修改 `main.py` 的 `/` 用 `templates.TemplateResponse("index.html", {"request": request})`；**验收**: 浏览器访问 `/` 看到 base 布局 + "暂无项目"文案 | T3 | 1h | M0 | P0 | F7 | dev |
| T5 | 创建 `static/css/style.css`（极简 reset + 容器 + 列表 + section，<200 行）；实现 `scripts/fetch_vendor.sh`（按 techlead 流程 7 伪代码，set -euo pipefail、下载 chart.js@4.4.1、幂等跳过已存在文件，`chmod +x`）；写 `README.md` 最小版（venv + pip install + fetch_vendor.sh + uvicorn 四条命令）；**验收**: `./scripts/fetch_vendor.sh` 成功下载 `static/vendor/chart.umd.js`；切片页面有样式 | T4 | 0.75h | M0 | P0 | F4, F5 | dev |
| T6 | 实现 `app/models.py`：`DailyEntry` / `Project` / `ProjectSummary` / `DailyReport` / `DailyReportSummary` 五个 `@dataclass(frozen=True, slots=True)`；`Project.entries` 类型必须是 `tuple[DailyEntry, ...]`（不是 list，R-dev-6）；`Project.have_score` 和 `Project.total` 做成 `@property`；**验收**: `python -c "from app.models import Project, DailyEntry; print('ok')"` | T1 | 0.75h | M1 | P0 | F2, F11 | dev |
| T7 | 实现 `app/parser.py` 三个纯函数（`split_dates` / `extract_score` / `render_section_html`，按 techlead 流程 1/2/3）；`extract_score` 正则严格整行、越界返 None + warning、含"加权总分"字样但匹配失败也 warning（R-dev-4）；`split_dates` 正则 `^##\s+(\d{4}-\d{2}-\d{2})\s*$` + `re.MULTILINE`（R-dev-3）；`MarkdownIt` 必须 `html=False`（R-dev-2）；**同步**写 `tests/test_parser.py` 覆盖 techlead 给的 5 正例 5 反例 + `split_dates` 5 个场景（空 / 单 / 多 / 嵌套标题 / 重复日期）；**验收**: `pytest tests/ -v` 全绿（至少 15 个测试用例） | T1 | 2h | M1 | P0 | F2, F3 | dev |
| T8 | 实现 `app/repo.py` 骨架 + `list_projects`：`_LIST_CACHE` / `_FILE_CACHE` 两个 module-level dict；`_quick_summary(path)` 按 techlead 流程 5（只解析首块、不跑 render_section_html）；`list_projects()` 按 techlead 流程 4 TTL + dir_signature 缓存 key；排序 `last_update` desc，`None` 排最后（F9）；**stub** `load_project` 返 None、`list_daily_reports` 返 []、`load_daily_report` 返 None；顶部 docstring 标注 OQ-1 迁移路径；`if not PROJECT_PROGRESS_DIR.exists(): return []` 防御（F7）；**验收**: `python -c "from app.repo import list_projects; print(list_projects())"` 对现有 `liuhaolin.md` 打印 1 个 `ProjectSummary` | T2, T6, T7 | 2h | M1 | P0 | F1, F6, F9, F11 | dev |
| T9 | 新建 `app/routes.py`：`APIRouter` + `@router.get("/")` 调 `repo.list_projects` 渲染 `index.html` 传 `projects`；重写 `index.html`：`{% if projects %}<ul>` 每行显示项目名（链接 `/projects/{{p.name}}`）、最近更新日期、最近评分（`X.XX / 5` 或 `—`）；`{% else %}` 走 `_empty.html` 片段；修改 `app/main.py` 移除 inline `/`、`app.include_router(router)`；加全局 `@app.exception_handler(Exception)` 渲染 `_empty.html` 500 变体 + `logging.exception`；**验收**: 浏览器访问 `/` 看到 `liuhaolin` 项目行，含最近日期 + 最近评分；清空 `project_progress/` 访问 `/` 不 500、显示空态 | T5, T8 | 1.5h | M1 | P0 | F1, F7 | dev |
| T10 | 实现 `repo.load_project(name)` 真实版：`name` 校验用 `re.fullmatch(r'[A-Za-z0-9_\-.]+', name)`，不合法返 None（R-dev-5）；读文件 → `parser.split_dates` → 对每块跑 `extract_score` + `render_section_html` 构造 `DailyEntry`；`entries=tuple(sorted(..., key=lambda e: e.date, reverse=True))`；mtime-based `_FILE_CACHE` 失效判据只看 mtime 不看 TTL（R-dev-7）；`PermissionError` / `UnicodeDecodeError` 抛出（由路由层转 500）；**验收**: `python -c "from app.repo import load_project; p = load_project('liuhaolin'); print(p.name, p.total, p.have_score)"` 打印合理值；`load_project('../etc/passwd')` 返回 None | T6, T7, T8 | 1.5h | M2 | P0 | F2, F3 | post-MVP-dev |
| T11 | 路由 `/projects/{name}` + `project.html` 完整版：`@router.get("/projects/{name}")` 调 `load_project`，None → 返回 404（渲染 `_empty.html` status_code=404 message="项目不存在"），否则构造 `scores_data = [{"date": e.date, "score": e.score} for e in project.entries if e.score is not None]` 传模板；`project.html`：`<h1>{{ project.name }}</h1>` + 状态栏 `{{ project.have_score }} / {{ project.total }} 天有评分` + `<canvas id="scoreChart">` + `<script id="scoreData" type="application/json">{{ scores_data | tojson }}</script>`（**必须用 tojson，R-dev-1**）+ `{% for entry in project.entries %}<section id="{{ entry.date }}"><h2>{{ entry.date }}</h2>{{ entry.html | safe }}</section>{% endfor %}`；空 entries / 0 评分点分支按 techlead 契约（图表区域显示"暂无评分数据"）；`static/js/chart_init.js`：`JSON.parse(document.getElementById('scoreData').textContent)` → Chart.js line chart（Y 轴固定 0-5，tooltip 默认即 F10）；底部 `<script src="/static/vendor/chart.umd.js">` + `<script src="/static/js/chart_init.js">`；**验收**: 访问 `/projects/liuhaolin` 看到折线图 + 每日条目倒序；访问 `/projects/不存在` 返 404 页；markdown 内写 `<script>alert(1)</script>` 渲染为字面量不弹窗 | T10 | 2h | M2 | P0 | F2, F4, F7, F8, F10 | post-MVP-dev |
| T12 | F7/F8/F9 兜底与手动验收：在 `repo.list_projects` 内补 `if not PROJECT_PROGRESS_DIR.exists(): logging.warning(...); return []`（T8 若漏做此处补）；手动验证 `/projects/liuhaolin#2026-04-28` 锚点跳转（F8）；验证首页按 `last_update` desc（F9）；手动走 PRD 验收表 F1~F7 逐条 checklist；**验收**: PRD 验收标准 F1~F7 全部通过 | T9, T11 | 1h | M3 | P0 | F7, F8, F9 | post-MVP-dev |
| T13 | 手动安全验收专项：XSS（markdown 内 `<script>`、项目名伪造含 `</script>` 的文件名）渲染后源码检查；路径穿越（`/projects/../../etc/passwd`、`/projects/..`）返 404 不 500；离线启动（vendor 已下载）首页能开，vendor 缺失时 `logging.warning` 能看到提示；**验收**: 三项全部通过无安全漏洞 | T11 | 0.5h | M3 | P0 | - | post-MVP-dev |
| T14 | README 终稿：完整 7 条启动与使用说明（venv、pip install、fetch_vendor.sh、uvicorn 启动、浏览器访问 `http://localhost:8765/`、可选 pytest、已知限制：10s 缓存 / vendor 需在线首次下载 / 单 worker / 不支持并发写）；标注端口 8765；补"未完成交接"块说明若 dev 未做完到第几步 | T12 | 0.75h | M3 | P0 | F5 | post-MVP-dev |
| T15 | 性能/回归回查：启动后新增一个 `project_progress/test.md`，等 ≤10s 刷新首页确认新项目出现（F6 实时读验收）；首页冷启动 < 100ms、缓存命中 < 5ms（uvicorn access log 读时间）；`/projects/liuhaolin` 冷启动 < 200ms；**验收**: 三项指标达成或在 tolerable 范围；如超标，排查 parser/缓存路径 | T14 | 0.5h | M3 | P1 | F6 | post-MVP-dev |

---

## 依赖图

```
T1 (deps & skeleton)
 ├──▶ T2 (config.py)
 │     └──▶ T3 (main.py min)
 │           └──▶ T4 (base/index/_empty templates)
 │                 └──▶ T5 (css + fetch_vendor + README min)  ═══ M0 完成（切片可跑） ═══
 │                       │
 │                       └──▶ T9 (routes + F1 wiring)
 │                             │
 ├──▶ T6 (models.py) ────────┐ │
 │                           │ │
 └──▶ T7 (parser.py + tests) │ │
                             ▼ ▼
                         T8 (repo skeleton + list_projects)
                             │                    ═══ M1 完成（F1 通路） ═══
                             ▼
                         T10 (load_project real)
                             │
                             ▼
                         T11 (project route + template + chart)
                             │                    ═══ M2 完成（F2/F3/F4） ═══
                             ├──────────┬──────────┐
                             ▼          ▼          ▼
                         T12 (F7/F8/F9 + 手动验收)  T13 (安全验收)
                             │                      │
                             └──────────┬───────────┘
                                        ▼
                                     T14 (README 终稿)
                                        │
                                        ▼
                                     T15 (性能回查)
                                                    ═══ M3 完成（P0 全部验收） ═══
```

**关键链**:
- **主链**: T1 → T2 → T3 → T4 → T5（M0） → T9（F1 上线需要路由）
- **解析链**: T1 → T6 / T7 并行 → T8（T8 依赖 T6+T7）→ T10 → T11
- **M0 切片关键点**: T5 之后 = 切片跑通，dev 此时可暂停交接也可继续推进
- **F1 完成点**: T9 完成（需 T5 和 T8 都到位）= 项目列表页真实可用
- **F2+F4 完成点**: T11 完成（需 T10）= 详情页 + 折线图真实可用

**可并行分支**:
- T6（models）和 T7（parser）可并行（都只依赖 T1）
- T10 和 T11 是严格串行（T11 的模板需要 `project` 对象）
- T12 和 T13 可并行（都只依赖 T11）

---

## 给 Dev 的执行建议

### 推荐起手顺序（M0 切片 - 本轮会话 MVP 硬目标）

1. **T1 → T2 → T3**：依赖 + config + 最小 main。每步都 `uvicorn` 起一下 `/` 看返回，保证 known-good 状态。
2. **T4 → T5**：模板 + 静态资源 + fetch_vendor。**到这里就完成切片**，dev 可判断时间够不够继续。
3. 切片完成后强烈建议 `git commit` 一次（或记录文件清单），作为回退锚点。

### M1 推进（本轮会话有余力时做）

4. **T6 和 T7 并行**：T6 简单（dataclass），T7 复杂（正则 + 单测），但两个任务互不依赖。建议先起 T6（~0.75h）热身，再集中攻 T7（~2h）。**T7 的单测务必和实现同时写**，不要攒到最后。
5. **T8 → T9**：T8 依赖 T6+T7 都完成；T9 让 F1 上线（首页真实可用）。T9 完成后可再次 commit 并交接。

### M2/M3 延后到下一会话

- T10/T11 是 P0 关键链（F2/F3/F4），但工作量集中（各 ~1.5-2h），建议留给新会话专心做，避免在上下文疲劳时动摇核心路径。
- T12~T15 是验收/收尾，机械性高，下一会话推进快。

### 高风险 / 高不确定性（Dev 务必警惕）

- **T7 的正则** 是整个项目最容易返工的点。建议写完每个正则 case 立刻跑 test，别等写完 3 个函数再测。
- **T11 的 `| tojson`** 不能写成 `| safe` 或手拼 `json.dumps`——这是 XSS 关键防线（R-dev-1）。dev 在写 `project.html` 时回读一遍 tech_design 流程 6。
- **T10 的 name 校验** 要在路径拼接之前用 `re.fullmatch` 白名单（R-dev-5），不要在拼路径后靠 `Path.resolve()` 检查（已 resolve 的穿越路径是合法文件，防不住）。
- **T8 的 `_FILE_CACHE` mtime 判据**（R-dev-7）和 `_LIST_CACHE` 的 TTL 判据是两套，不要混。进缓存前再读一遍流程 4。

### 模块行数量级参考（dev-planner 给的"越写越歪"警报线）

- `config.py` ~20 行；`models.py` ~60 行；`parser.py` ~80 行
- `repo.py` ~150 行（缓存占一半）；`routes.py` ~60 行；`main.py` ~50 行
- 每个模板 20~80 行；`test_parser.py` ~100 行
- **总代码量 < 800 行 Python + 模板**。超过 1500 行大概率过度设计。

### 交接格式（若本轮未完成全部任务）

- 在 `README.md` 顶部或新建 `.agents_workspace/06_dev_handoff.md` 记录："已完成到 T<N>；未完成任务: T<N+1>..T15；已知待修 issue: [...]"
- 下一会话 orchestrator 读此文件可直接从 T<N+1> 继续。

---

## 开放问题

- `[TBD]` dev-planner OQ-plan-1（`project_progress/` 子目录结构）继承自 architect OQ-1：本任务拆分按"纯文件"实现，T8 的 docstring 注明迁移路径，不预实现。
- `[TBD]` dev-planner OQ-plan-2（`UnicodeDecodeError` 处理）：T10 按抛 500 实现；若实际数据有编码混杂可改 `errors='replace'` + warning，不视为 scope creep。
- `[TBD]` dev-planner OQ-plan-3（pytest 是否入 `requirements.txt`）：T1 推荐加 `pytest>=7.0,<9.0` 到 `requirements-dev.txt`，dev 自决。
- `[TBD]` 若 dev 未能在本轮完成到 T9（F1 通路），将导致首页只能显示占位空态，不具备展示价值。orchestrator 在 checkpoint 时判断是否需要开新会话专攻 M1。
