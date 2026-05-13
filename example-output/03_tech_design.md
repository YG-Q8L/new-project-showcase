---
agent: techlead
version: 1
status: complete
inputs: [01_prd.md, 02_architecture.md]
---

# 详细技术设计: progress-dashboard

本文档把架构落实到"dev 直接照抄就能写代码"的粒度。只写非平凡内容；明显的（如 `__init__.py` 空文件、`app/main.py` 起 FastAPI 实例）不赘述。

---

## API 契约 / 接口签名

### 路由 1: `GET /` — 项目列表

- **Request**
  - Method: `GET`
  - Path: `/`
  - Query / Body: 无
  - Headers: 无特殊要求
- **Response (200 OK)**
  - `Content-Type: text/html; charset=utf-8`
  - Body: Jinja2 渲染后的 `index.html`，包含：
    - 若 `projects` 非空：`<ul>` 列表，每行含项目名（链接 `/projects/<name>`）、最近更新日期（`YYYY-MM-DD`）、最近评分（`X.XX / 5` 或 `—` 占位）
    - 若为空：渲染 `_empty.html` 片段，文案 `暂无项目`
- **Response (500 Internal Server Error)**
  - `Content-Type: text/html; charset=utf-8`
  - Body: `_empty.html` 的 500 变体，文案 `读取数据目录失败: <短消息>`。栈不暴露，用 `logging.exception` 写日志。
- **幂等性 / 副作用**
  - 幂等 GET。除 `repo.py` 内的 TTL 缓存写入外，无副作用，不写磁盘。
- **缓存**
  - Server-side TTL 10s（见 `repo.list_projects`）。HTTP 层不设 `Cache-Control`（让浏览器刷新即生效）。

### 路由 2: `GET /projects/{name}` — 项目详情

- **Request**
  - Method: `GET`
  - Path: `/projects/{name}`
  - `name`: URL path parameter。类型 `str`。合法字符集：`[A-Za-z0-9_\-.]+`（FastAPI 路由正则约束 `{name:path}` 不用，用简单 `{name}`，额外在 handler 内 reject `..` / `/` / 绝对路径，防止目录穿越）。
- **Response (200 OK)**
  - `Content-Type: text/html; charset=utf-8`
  - Body: 渲染后的 `project.html`，结构：
    - `<h1>{name}</h1>`
    - 状态栏：`{have_score} / {total} 天有评分`
    - `<canvas id="scoreChart">` + `<script id="scoreData" type="application/json">{{ scores_json }}</script>`
    - `{% for entry in project.entries %}` 每块 `<section id="{entry.date}">` + 渲染的 HTML
    - 若 `entries` 为空：渲染 `_empty.html`，文案 `该项目暂无每日记录`
    - 若所有 entries 无评分：图表区域显示 `暂无评分数据`（替代 `<canvas>`）
- **Response (404 Not Found)**
  - 当 `name` 对应文件不存在 或 `name` 含非法字符
  - `Content-Type: text/html; charset=utf-8`
  - Body: `_empty.html` 的 404 变体，文案 `项目不存在`
- **Response (500 Internal Server Error)**
  - 文件存在但 `PermissionError` / 解码失败 / 未知异常
  - 处理同路由 1
- **幂等性**
  - 幂等 GET。

### 错误响应体统一约定

MVP 只有 HTML 响应，不暴露 JSON 错误结构。所有非 200 响应走统一 Jinja2 模板 `_empty.html`（根据传入的 `status_code` + `message` 变量渲染）。dev 可用 FastAPI `exception_handler` 全局挂载：

```
@app.exception_handler(HTTPException)
@app.exception_handler(Exception)
```

---

## 数据模型

### 模块: `app/models.py`

所有 domain object 用 `@dataclass(frozen=True)` 或 `@dataclass(frozen=True, slots=True)`（3.11+ 支持）。**不引 pydantic BaseModel**（架构已决定）。

```python
from dataclasses import dataclass, field

@dataclass(frozen=True, slots=True)
class DailyEntry:
    date: str              # "YYYY-MM-DD" ISO 字符串，必填。不变量: 长度 == 10，正则匹配 \d{4}-\d{2}-\d{2}
    score: float | None    # 0.0 <= score <= 5.0 或 None。解析不到时 None，不抛
    html: str              # markdown-it-py 渲染后的 HTML 片段（不含 <html><body>），必填
    raw_markdown: str      # 原始 markdown 段（不含首行的 ## 标题本身），供调试/日志；不往模板传

@dataclass(frozen=True, slots=True)
class Project:
    name: str                       # 文件名去 .md 后缀，必填
    entries: tuple[DailyEntry, ...] # 不变量: 按 date 字符串 desc 排序（ISO 字典序 == 日期序）
    path: str                       # 源文件绝对路径，供调试

    @property
    def have_score(self) -> int:
        return sum(1 for e in self.entries if e.score is not None)

    @property
    def total(self) -> int:
        return len(self.entries)

@dataclass(frozen=True, slots=True)
class ProjectSummary:
    name: str                  # 同上
    last_update: str | None    # 最新一个 ## YYYY-MM-DD，空文件 / 无日期块则 None
    last_score: float | None   # 最新日期块的评分；无则 None
    path: str                  # 绝对路径，用于缓存 key 与链接构造

# v2 占位，MVP 返回空
@dataclass(frozen=True, slots=True)
class DailyReportSummary:
    date: str
    path: str

@dataclass(frozen=True, slots=True)
class DailyReport:
    date: str
    html: str
```

**字段说明补充**:
- `DailyEntry.score` 若存在必在 `[0.0, 5.0]`。解析得到的值 `> 5.0` 应视作异常，`parser.extract_score` 返回 `None` 并 `logging.warning`。
- `Project.entries` 用 `tuple` 而非 `list`，配合 `frozen=True` 真正不可变，方便缓存。
- 所有字符串 `date` 保持字符串；不转 `datetime`，避免时区歧义；ISO 字典序排序就是日期序。

### 不变量（由 repo / parser 保证）

1. `Project.entries` 永远按 `date` 降序（最新在前）。
2. `DailyEntry.html` 永远是 markdown-it-py 输出的 HTML，且 `html=False` 已禁用内联 HTML（防 XSS）。
3. `ProjectSummary.last_update == Project.entries[0].date`（当 entries 非空时）。

---

## 关键算法 / 流程

### 流程 1: `parser.split_dates(markdown_text: str) -> list[DailyEntry]`

- **签名**: 输入整个文件的 markdown 文本，输出按日期块切分的 `DailyEntry` 列表（未渲染 HTML 前的中间态可先返回 `(date, raw_md)` tuple 列表，由调用方再调 render）。
- **分隔规则**: 正则 `^##\s+(\d{4}-\d{2}-\d{2})\s*$`，**必须** `re.MULTILINE` 且整行匹配。实现建议用 `re.finditer` 拿到每个分隔符的 `start()` / `end()` 位置，相邻两个分隔符之间的切片就是该日的正文。
- **首块丢弃**: 文件首行 `# <project>` 到第一个 `## YYYY-MM-DD` 之间的内容是项目元信息（标题、引言），**丢弃**，不进 `DailyEntry`。
- **输出顺序**: `split_dates` **按文件内出现顺序**返回（通常是 desc，因为 `/daily-summary` 追加新日期在顶部；但不要依赖这点）。排序由 `repo.load_project` 统一做 `sorted(..., key=lambda e: e.date, reverse=True)`。
- **伪代码**:
  ```python
  DATE_HEADER_RE = re.compile(r'^##\s+(\d{4}-\d{2}-\d{2})\s*$', re.MULTILINE)

  def split_dates(text: str) -> list[tuple[str, str]]:
      matches = list(DATE_HEADER_RE.finditer(text))
      out = []
      for i, m in enumerate(matches):
          date = m.group(1)
          body_start = m.end()
          body_end = matches[i+1].start() if i + 1 < len(matches) else len(text)
          body = text[body_start:body_end].strip('\n')
          out.append((date, body))
      return out
  ```
- **边界条件**:
  - 文件不含任何 `## YYYY-MM-DD` → 返回 `[]`。
  - 文件结尾无换行 → 最后一块的 `body_end = len(text)` 已经覆盖。
  - 同一日期出现两次（用户手写可能）→ 都保留；`repo.load_project` 不去重，显示为两个相同日期的 section（UX 可接受）。
  - 日期为不合法字符串如 `2026-13-99` → 正则已限 `\d{4}-\d{2}-\d{2}` 不做语义校验，通过；列表仍返回。

### 流程 2: `parser.extract_score(section_markdown: str) -> float | None`

- **正则（架构校准版，采纳）**:
  ```python
  SCORE_RE = re.compile(
      r'^\s*\*{0,2}\s*加权总分\s*[:：]?\s*([0-9]+\.?[0-9]*)\s*/\s*5\s*\*{0,2}\s*$',
      re.MULTILINE
  )
  ```
- **算法**:
  1. `m = SCORE_RE.search(section_markdown)`
  2. 若 `m is None`：
     - 若 `'加权总分' in section_markdown`：`logging.warning("score line detected but regex missed: %s", first_line_containing)` （R1 风险缓解）
     - 返回 `None`
  3. 否则 `val = float(m.group(1))`
  4. 若 `0.0 <= val <= 5.0`：返回 `val`；否则 `logging.warning` 后返回 `None`
- **测试样例**（dev 务必覆盖这些字符串，单测/doctest 皆可）:

  **正例（应返回对应 float）**:
  ```
  "**加权总分: 4.00 / 5**"            → 4.00   # 校准样本原样
  "加权总分：3.75/5"                  → 3.75   # 中文冒号 + 无空格
  "加权总分 4 / 5"                    → 4.0    # 整数、无冒号、英文空格
  "  **加权总分:4.5/5**  "            → 4.5    # 前后空白 + 粗体包围 + 贴近写法
  "加权总分: 5 / 5"                   → 5.0    # 边界值
  ```

  **反例（应返回 None）**:
  ```
  "分数: 4.0 / 5"                     → None   # 不含"加权总分"关键字
  "加权总分: 7.5 / 5"                 → None   # 越界，且触发 warning
  "加权总分"                          → None   # 残缺，且因包含关键字触发 warning（R1 监控）
  "加权总分 4.0 / 10"                 → None   # 分母不是 5
  "本句 加权总分 4.0 / 5 嵌在正文中"   → None   # 非独立行（正则要求整行）
  ```

- **设计取舍**: 正则要求"整行匹配"（`re.MULTILINE` + `^...$`），避免 R2 式误伤（正文里提到分数不应被抓）。

### 流程 3: `parser.render_section_html(section_markdown: str) -> str`

- **签名**: 纯函数，调 `markdown-it-py`。
- **关键配置**:
  ```python
  from markdown_it import MarkdownIt
  _md = MarkdownIt("commonmark", {"html": False, "linkify": True, "typographer": False}).enable("table")
  ```
  - `html=False`：**关键安全设置**，禁止用户 markdown 里的 `<script>` / `<iframe>` 直通 HTML（R3 风险核心缓解）。markdown-it-py 会把 `<` 转义成 `&lt;`。
  - `.enable("table")`：架构说明样本里 `### 工作评价` 常有表格。
- **调用方如何把结果写入模板**: `{{ entry.html | safe }}`。`| safe` 是必要的（否则 Jinja 会把 HTML 再转义一次）；因为 markdown-it-py 已保证无未 escape 的尖括号，`| safe` 在本场景不放大风险。

### 流程 4: `repo.list_projects` 的 TTL 缓存 key 设计

- **缓存结构**（模块级全局 dict）:
  ```python
  # key = 数据目录的 abs path 字符串 (通常就是 PROJECT_PROGRESS_DIR)
  # value = (computed_at_monotonic: float, dir_signature: tuple, payload: list[ProjectSummary])
  _LIST_CACHE: dict[str, tuple[float, tuple, list[ProjectSummary]]] = {}

  # key = 单个文件的 abs path 字符串
  # value = (mtime: float, payload: Project)
  _FILE_CACHE: dict[str, tuple[float, Project]] = {}
  ```
- **`list_projects` 的 key**:
  - Key 本身就是 `str(PROJECT_PROGRESS_DIR)`（目录路径）。
  - 失效判据（OR 关系）:
    1. `monotonic() - computed_at > CACHE_TTL_SEC` (10s)
    2. `dir_signature` 变化 —— 定义为 `tuple(sorted((p.name, p.stat().st_mtime) for p in dir.glob('*.md')))`。即所有文件的 (name, mtime) 组成的排序 tuple。
    3. 若任一现存文件在 `_FILE_CACHE` 中的 mtime 与磁盘 mtime 不一致，也触发 `list_projects` 重算（但实现上用 signature 已覆盖）。
  - 为什么不用单一 mtime：目录的 `stat().st_mtime` 只在文件增删时变，不在文件内容修改时变。必须扫一遍文件列表。
  - scan 成本：单次 `dir.glob('*.md') + stat()` 对 N 个文件是 N 次 stat 系统调用，50 文件 < 1ms。
- **`load_project(name)` 的 key**:
  - Key = `str(PROJECT_PROGRESS_DIR / f"{name}.md")`（abs path）。
  - 失效判据: 磁盘 `mtime != 缓存中的 mtime`。mtime 一致就直接返回，不管 TTL。mtime 不一致就重读重解析。
  - 理由: 文件不变则解析结果永远不变，mtime-based 判定比 TTL 更精确。

### 流程 5: 首页只解析第一个 `##` 块的优化路径

**目的**: `list_projects` 不要对每个文件做 `markdown-it-py` 全量渲染（R4），只要拿到 `last_update` + `last_score` 即可。

- **伪代码**:
  ```python
  def _quick_summary(path: Path) -> ProjectSummary:
      # 1. 读整文件（Python 对 <50KB 文件 open+read 快到可忽略，不必逐行流式）
      text = path.read_text(encoding='utf-8')

      # 2. 用 finditer 找第一个和第二个 date header，切出首块
      it = DATE_HEADER_RE.finditer(text)
      first = next(it, None)
      if first is None:
          return ProjectSummary(name=path.stem, last_update=None, last_score=None, path=str(path))
      second = next(it, None)
      body_start = first.end()
      body_end = second.start() if second else len(text)
      first_block = text[body_start:body_end]

      # 3. 只对首块跑 extract_score，不跑 render_section_html
      score = extract_score(first_block)
      return ProjectSummary(
          name=path.stem,
          last_update=first.group(1),
          last_score=score,
          path=str(path),
      )
  ```
- **关键点**: 绝对不要在这个路径里调用 `render_section_html` 或把全文放进 Project 对象。
- **性能**: 对 50 个 10KB 文件，整个 list_projects 无缓存首次 < 20ms；有缓存命中 < 0.1ms。

### 流程 6: Chart.js 注入 JSON 的安全逃逸（R3）

**问题**: 模板里 `<script id="scoreData" type="application/json">{{ scores_json }}</script>`，如果 `scores_json` 直接塞字符串，内容若含 `</script>` 会截断脚本块，造成 XSS。

- **决策: 使用 Jinja2 的 `tojson` filter，不手写 escape。**
- **模板写法**:
  ```jinja
  <script id="scoreData" type="application/json">{{ scores_data | tojson }}</script>
  ```
  其中 `scores_data` 是 Python 侧传入的 `list[dict]`，例如 `[{"date": "2026-04-28", "score": 4.0}, ...]`，**不是预先 `json.dumps` 过的字符串**。
- **为什么 `tojson` 够**:
  - Jinja2 的 `tojson` filter（FastAPI 用的 Jinja2 环境默认启用）会调用 `flask.json` 或等价的 JSON encoder，并额外转义 `<`、`>`、`&`、`'` 为 `<` / `>` / `&` / `'`。关键的 `</` 序列会被打断，`</script>` 无法形成。
  - `tojson` 输出不需要 `| safe`（filter 自身返回 `Markup`，Jinja 不会再 escape）。
- **dev 验证**: 在 section markdown 里手写 `</script>` 或 `<!--` 放进正文，评分数组里塞一个项目名含 `</script>`，模板渲染后源码检查 `</script>` 不应出现在 `<script id="scoreData">` 块内部。
- **chart_init.js 消费侧**:
  ```javascript
  const node = document.getElementById('scoreData');
  const data = JSON.parse(node.textContent);
  // 用 data 构造 Chart.js datasets
  ```
  **不要**用 `innerHTML` 或 `eval`。
- **不做**: 不自己写 `escape_js` 函数。`tojson` 是 Jinja2 官方且已审计的方案。

### 流程 7: OQ-2 的 Chart.js vendor 获取方案（本设计需落地）

架构留了 OQ-2 未决。这里给可执行方案：

- **决策**: vendor 文件 **不进 VCS**（避免仓库膨胀 + 版本混淆），但提供一键脚本 + app 启动兜底。
- **文件 `scripts/fetch_vendor.sh`**（shell 脚本形状）:
  ```bash
  #!/usr/bin/env bash
  set -euo pipefail
  VENDOR_DIR="$(dirname "$0")/../static/vendor"
  mkdir -p "$VENDOR_DIR"
  TARGET="$VENDOR_DIR/chart.umd.js"
  if [ -f "$TARGET" ]; then
      echo "chart.umd.js already present, skipping"
      exit 0
  fi
  # 固定版本 4.4.1，来自 jsDelivr CDN（稳定、有 SRI）
  URL="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.js"
  echo "downloading $URL"
  if command -v curl >/dev/null 2>&1; then
      curl -fsSL "$URL" -o "$TARGET"
  elif command -v wget >/dev/null 2>&1; then
      wget -q "$URL" -O "$TARGET"
  else
      echo "need curl or wget" >&2; exit 1
  fi
  echo "saved to $TARGET"
  ```
- **启动兜底 (in `app/main.py`)**:
  ```python
  from pathlib import Path
  import logging

  VENDOR_PATH = Path(__file__).parent.parent / "static" / "vendor" / "chart.umd.js"

  def _check_vendor_on_startup():
      if not VENDOR_PATH.exists():
          logging.warning(
              "Chart.js vendor not found at %s. "
              "Run scripts/fetch_vendor.sh or charts will 404. "
              "App will still start.",
              VENDOR_PATH,
          )

  @app.on_event("startup")
  async def startup():
      _check_vendor_on_startup()
  ```
- **模板兜底**（可选增强）: `project.html` 的 `<script src>` 后加 `onerror` 显示"图表库加载失败，请运行 scripts/fetch_vendor.sh"的 fallback 文字。MVP 可不做，只保留启动日志。
- **README 落地条目**: dev 在 README 需加一行 `./scripts/fetch_vendor.sh` 到"首次启动步骤"。
- **.gitignore 条目**: `static/vendor/chart.umd.js`。

---

## 错误处理策略

### 错误分类

| 场景 | 类型 | 用户可见 | 返回 | 日志 |
|---|---|---|---|---|
| 数据目录 `project_progress/` 不存在 | 环境错误 | 是 | `GET /` 返回 500 页，文案"数据目录不存在: <path>" | `logging.error` |
| 数据目录存在但无 .md 文件 | 预期空态 | 是 | `GET /` 返回 200 + "暂无项目" | 无 |
| `GET /projects/foo` 但 `foo.md` 不存在 | 预期 404 | 是 | 404 + "项目不存在" | 无（正常用户行为） |
| `name` 含 `..` / `/` / 空字符 | 攻击/输入错误 | 是 | 404（不暴露"路径非法"细节） | `logging.warning("rejected suspicious name: %r", name)` |
| `.md` 文件存在但 `PermissionError` | 环境错误 | 是 | 500 + "读取文件失败" | `logging.exception` |
| `.md` 文件编码非 UTF-8 导致 `UnicodeDecodeError` | 数据错误 | 是 | 500 + "文件编码异常"；可考虑 fallback 到 `errors='replace'` | `logging.exception` |
| `parser.split_dates` 返回 `[]`（文件无日期块） | 预期空态 | 是 | 200 + "该项目暂无每日记录" | 无 |
| `parser.extract_score` 返回 None 但含"加权总分"关键字 | 数据漂移 | 否（不打断渲染） | 该 entry 的 `score=None`，图表点缺失 | `logging.warning`（R1 监控） |
| `markdown-it-py` 渲染抛异常（理论上不会） | 意外错误 | 是 | 整个项目详情页 500 | `logging.exception` |
| 未捕获异常冒泡到 FastAPI | 意外错误 | 是 | 500 + "服务器内部错误" | FastAPI 默认 + 自定义 handler |

### 重试策略

**无**。所有错误都是确定性的（文件系统错误或解析错误），重试不会改变结果。用户手动刷新即可再试。

### 用户可见错误信息规范

- 不暴露: 绝对路径（除了故意显示给用户的 `DATA_ROOT` 提示）、异常类名、Python traceback、行号。
- 可暴露: 一句中文说明 + 建议动作（如"请检查 `project_progress/` 目录是否存在"）。
- 日志侧: 完整 traceback 走 `logging.exception`，开发者查日志。

### `load_project` 的 None 语义

`repo.load_project(name)` 在下列情况返回 `None`（路由层转 404）:
- 文件不存在
- `name` 含非法字符（防目录穿越）

在下列情况抛异常（路由层转 500）:
- `PermissionError`
- `UnicodeDecodeError`（可以不抛，改返回含一个 error DailyEntry 的 Project；MVP 选择抛 500，简单）

---

## 性能 / 可扩展性考虑

### 容量预期（MVP）

- 项目数: 1 ~ 10（当前 1，近期 <10）
- 每项目 `.md` 文件大小: 5 ~ 50 KB
- 每文件日期条目: 5 ~ 100
- 并发用户: 1（作者本地单人）
- QPS: < 0.1（人类浏览节奏）

### 延迟目标

- `GET /` 冷启动（无缓存）: < 100ms（10 文件全 stat + 每文件读首块 + extract_score）
- `GET /` 缓存命中: < 5ms
- `GET /projects/{name}` 冷: < 200ms（含 markdown-it-py 全文渲染）
- `GET /projects/{name}` 缓存命中（mtime 未变）: < 10ms

### I/O 上限

- 首页单次请求最多 open 文件数 = 项目数 N。N = 10 时 10 次 open + read，全量 < 500KB。
- 详情页单次请求 = 1 个文件 open + read。
- **硬上限**: 若项目数超过 100，考虑把 `list_projects` 的"只读首块"进一步优化为"只 read 前 8KB"（用 `path.open().read(8192)`），避免整文件 load。MVP 不做。

### 瓶颈假设（哪里最可能先挂）

1. `markdown-it-py` 渲染: 对单个 50KB markdown 文件耗时 ~30-50ms（CPU）。若某项目积累 200 个日期条目（~500KB 总 markdown），详情页可能达到 300ms。**触发阈值**: 单文件 > 200KB 时考虑分页或按年分块。MVP 不做。
2. `extract_score` 正则: O(N) 对每段跑一次，可忽略。
3. 磁盘 I/O: 不是瓶颈（SSD + 小文件）。

### 何时考虑失效缓存

**自动失效**: mtime 变化 + TTL 超时（两个条件任一触发）。

**手动失效场景** (MVP 不实现，v2 可加):
- 提供 `POST /admin/cache/clear` 或信号 `SIGUSR1` 清缓存。MVP 直接重启 uvicorn 即可。

### 监控指标（建议，MVP 只落日志）

- 请求延迟（uvicorn access log 已有）
- 缓存命中率: `list_cache_hit / list_cache_total`，可选在 `repo.py` 加模块级计数器，暴露 `/debug/stats`（OQ-3，MVP 不做）。
- 解析漂移告警: `logging.warning` 走 stderr，作者可 `grep WARNING` 日志。

### 扩展方向（v2 参考，不在 MVP）

- 数据源换 SQLite: 只替换 `repo.py` 实现，`list_projects` / `load_project` 签名不变。
- 多用户: 在 `config.py` 加 `USER_ROOT` 概念，`repo.py` 按用户隔离根目录，路由加 `/u/{user}/...`。
- 按日报: 实现 `list_daily_reports` / `load_daily_report`，加路由 `/daily/{date}`。

---

## 开放问题

- **[TBD-dev-1]** 架构 OQ-1（`project_progress/<project>/<date>.md` 子目录结构）仍未定：本设计按"纯文件"实现，`repo.list_projects` 只 glob `*.md`。若未来生成器改成子目录，需在 `list_projects` 加 `+ glob('*/')` 分支，并让 `load_project(name)` 能区分"name 对应文件"和"name 对应目录"两种模式。**MVP 不提前实现，只在 `repo.py` 顶部 docstring 标注迁移路径**。
- **[TBD-dev-2]** Chart.js 选用 4.4.1（截至 2026/04 稳定版）。若 dev 实施时发现 4.5+ 已发布，可升级但需同步更新 `fetch_vendor.sh` 的 URL。升级前手动验证 tooltip / 折线样式未破坏。
- **[TBD-dev-3]** `_empty.html` 是否需要区分 404 / 500 / 空态的视觉差异？MVP 建议同一模板 + 不同 `message` 变量，不做独立样式。若 user 反馈"500 要更醒目"，v2 再加。
- **[TBD-dev-4]** 架构 OQ-3（`/debug/stats` 监控端点）：MVP 不做。dev 阶段若调试需要可临时加，但不暴露到默认路由表。
- **[TBD-dev-5]** `UnicodeDecodeError` 是否 fallback 到 `errors='replace'` 而非 500？本设计选择 500（简单），若实际数据常有编码混杂可改。
