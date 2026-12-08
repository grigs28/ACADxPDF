# ACADxPDF API 说明文档

## 概述

ACADxPDF 是批量 DWG↔PDF↔DWG 转换服务，提供 Web UI 和 REST API 两种使用方式。

- **DWG→PDF**：上传 DWG 文件，自动检测图框，输出分页 PDF（支持多线程并发）
- **PDF→DWG**：上传 PDF 文件，通过 AutoCAD PDFIMPORT 反向转换为 DWG
- **XLSX→DWG**：上传 xlsx 文件，按专业（建筑/结构/给排水/暖通/电气）批量转换为 A1 图框 DWG

三种转换共用统一的拉取式 Worker 调度系统，支持多机分布式。

> 当前版本号由 `acad2pdf/_version.py` 根据 git tag 与提交自动计算，可通过 `GET /health` 或页面页头查看。

## 启动

```bash
# 推荐：注册全部 Blueprint（DWG→PDF / PDF→DWG / 调度端点）+ 本地 Worker
python run.py

# 或仅启动 Flask 主 API（不含 dispatch 蓝本与本地 Worker）
python -m acad2pdf.api
```

默认监听 `0.0.0.0:5557`，通过 `.env` 中 `API_HOST` / `API_PORT` 修改。

## 认证

系统支持两种认证方式，**二选一**即可：

| 方式 | 适用场景 | 说明 |
|------|----------|------|
| SSO 登录 | 本机浏览器使用 Web UI | 通过统一登录平台登录，浏览器自动跳转 |
| API Key | 其他电脑 / 脚本 / 程序调用 | 请求头 `X-API-Key`，或参数 `?apikey=xxx` |

> - Web UI（`/`）必须通过 SSO 登录访问；未登录时 `302` 跳转到 SSO 登录页。
> - 转换、任务查询、下载、配置等 API 端点**同时接受** SSO session 或 API Key（任选一种）。
> - **调度端点**（`/dispatch/*`）只接受 API Key，不接受 SSO session。
> - 少数只读端点无需认证（见各接口说明）。

### API Key

首次启动自动生成，格式 `axp-{32位hex}`，存储在 `.env` 的 `API_KEY` 字段。

```bash
# 查看当前 API Key
cat .env | grep API_KEY
```

### 其他电脑调用

其他机器只需能网络访问主 API 即可，不需要 SSO，不需要浏览器。所有转换、查询、下载接口均通过 API Key 认证：

```bash
# 上传转换（DWG→PDF）
curl -X POST http://192.168.0.5:5557/convert \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@图纸1.dwg" \
  -F "files=@图纸2.dwg"

# 查询任务状态
curl -H "X-API-Key: axp-xxxxxxxx" http://192.168.0.5:5557/task/a1b2c3d4e5f6

# 下载结果
curl -H "X-API-Key: axp-xxxxxxxx" -o result.zip http://192.168.0.5:5557/download/a1b2c3d4e5f6

# PDF→DWG 转换
curl -X POST http://192.168.0.5:5557/convert-pdf \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@文件1.pdf"

# 也可以用 URL 参数传 API Key
curl http://192.168.0.5:5557/task/a1b2c3d4e5f6?apikey=axp-xxxxxxxx
```

> `192.168.0.5` 替换为主 API 机器的实际 IP。

### 错误响应

所有接口失败时返回 `{"error": "..."}`，HTTP 状态码含义：

| 状态码 | 含义 | 典型场景 |
|--------|------|----------|
| 400 | 参数错误 | 未上传文件、无支持的扩展名、`sheets` 全部无效 |
| 401 | 未认证 | 缺少或错误的 API Key，且未登录 |
| 403 | 无权限 | 非管理员访问 `/admin/*` |
| 404 | 资源不存在 | `task_id` 不存在、结果已清理、`file_id` 不存在 |

---

## 接口列表

### 快速索引

| 分类 | 接口 | 方法 | 认证 |
|------|------|------|------|
| DWG→PDF | `/convert` | POST | Key/SSO |
| | `/task/<id>` | GET | Key/SSO |
| | `/tasks` | GET | 无 |
| | `/download/<id>` | GET | Key/SSO |
| PDF→DWG | `/convert-pdf` | POST | Key/SSO |
| | `/convert-pdf/add/<id>` | POST | Key/SSO |
| | `/pdf-task/<id>` | GET | Key/SSO |
| | `/pdf-tasks` | GET | Key/SSO |
| | `/download-pdf-zip/<id>` | GET | Key/SSO |
| | `/index2.html` | GET | 页面无 |
| XLSX→DWG | `/convert-xlsx` | POST | Key/SSO |
| 打印样式 | `/plot-styles` | GET | 无 |
| | `/plot-styles/upload` | POST | Key/SSO |
| | `/plot-styles/<name>` | DELETE | Key/SSO |
| 实时进度 | `/stream` | GET | 无 |
| 配置 | `/config` | GET/POST | 无 / SSO |
| | `/admin/config` | GET/POST | 管理员 |
| | `/admin/clean` | POST | 管理员 |
| | `/admin/workers` | GET | Key/SSO |
| 调度 | `/dispatch/*` | — | Key |
| 其他 | `/`、`/health`、`/changelog`、`/auth/check`、`/login`、`/logout`、`/callback`、`/logs` | GET | 见下文 |

### DWG→PDF 转换

#### 上传转换

```
POST /convert
Content-Type: multipart/form-data
认证：API Key 或 SSO 登录
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| files | file[] | 是 | DWG 文件，支持多个同时上传 |
| plot_style | string | 否 | 打印样式表（如 `monochrome.ctb`），默认使用配置值 |
| border_keywords | string | 否 | 图框块名关键词（逗号分隔），默认使用配置值 |

**响应（立即返回）**

```json
{
  "task_id": "a1b2c3d4e5f6",
  "status": "running",
  "total": 3
}
```

**示例**

```bash
# 单文件
curl -X POST http://localhost:5557/convert \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@图纸1.dwg"

# 多文件 + 指定打印样式
curl -X POST http://localhost:5557/convert \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@图纸1.dwg" \
  -F "files=@图纸2.dwg" \
  -F "plot_style=monochrome.ctb"
```

#### 查询任务状态

```
GET /task/<task_id>
认证：API Key 或 SSO 登录
```

```json
{
  "id": "a1b2c3d4e5f6",
  "type": "dwg2pdf",
  "status": "done",
  "total": 3,
  "ok_count": 3,
  "done_count": 3,
  "total_time": 52.1,
  "zip_size_kb": 1024.5,
  "files": [
    {
      "id": "f1_aba7",
      "name": "图纸1.dwg",
      "status": "done",
      "assigned_to": "local",
      "error": null,
      "attempts": 0
    },
    {
      "id": "f2_fe7c",
      "name": "图纸2.dwg",
      "status": "done",
      "assigned_to": "local",
      "error": null,
      "attempts": 0
    }
  ]
}
```

状态取值：`pending`（待分配）、`assigned`（已分配）、`done`（成功）、`failed`（失败，重试 3 次后）。
`status` 取值：`pending`、`running`、`done`。

#### 列出所有任务

```
GET /tasks
认证：无
```

返回当前内存中的**全部类型**任务（DWG→PDF、PDF→DWG、XLSX→DWG），结构同 `/task` 列表。

#### 下载结果 ZIP

```
GET /download/<task_id>
认证：API Key 或 SSO 登录
```

ZIP 包内容（按原始文件名分组）：

```
result.zip
├── 图纸1/
│   ├── 图纸1.dwg              ← 原始 DWG
│   ├── 图纸1_001_A3.pdf
│   ├── 图纸1_002_A3.pdf
│   └── _input_xxxxx.dxf       ← DXF 中间文件
└── 图纸2/
    ├── 图纸2.dwg
    └── 图纸2_001_A1.pdf
```

> 响应发送完成后，服务端会**立即删除**该任务的临时目录并将任务从列表中移除；未下载的任务由后台维护循环在完成后 1 小时清理。

---

### PDF→DWG 转换

#### 批量转换

```
POST /convert-pdf
Content-Type: multipart/form-data
认证：API Key 或 SSO 登录
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| files | file[] | 是 | PDF 文件，支持多个 |

```bash
curl -X POST http://localhost:5557/convert-pdf \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@test1.pdf" \
  -F "files=@test2.pdf"
```

响应格式同 DWG→PDF（返回 `task_id`，后台调度执行）。单文件超时由 `PDF_TIMEOUT` 环境变量控制，默认 `300` 秒。

**响应**

```json
{"task_id": "f6e5d4c3b2a1", "status": "running", "total": 2}
```

#### 追加文件到运行中的任务

```
POST /convert-pdf/add/<task_id>
Content-Type: multipart/form-data
认证：API Key 或 SSO 登录
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| files | file[] | 是 | 要追加的 PDF 文件，支持多个 |

```bash
curl -X POST http://localhost:5557/convert-pdf/add/f6e5d4c3b2a1 \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@补充图纸.pdf"
```

**响应**

```json
{"task_id": "f6e5d4c3b2a1", "added": 1, "total": 3}
```

#### PDF 任务状态

```
GET /pdf-task/<task_id>
认证：API Key 或 SSO 登录
```

响应结构同 `GET /task/<task_id>`。

#### 列出 PDF 任务

```
GET /pdf-tasks
认证：API Key 或 SSO 登录
```

> 注意：该端点目前返回内存中的**全部任务**（不按类型筛选），与 `/tasks` 相同。

#### 下载 PDF→DWG 结果

```
GET /download-pdf-zip/<task_id>
认证：API Key 或 SSO 登录
```

```bash
curl -O http://localhost:5557/download-pdf-zip/f6e5d4c3b2a1 -H "X-API-Key: axp-xxxxxxxx"
```

> 下载完成后同样立即清理任务目录并移除任务。

#### PDF→DWG 前端页面

```
GET /index2.html
认证：页面本身无（页面内调用的 API 需要认证）
```

PDF→DWG 专用 Web UI 页面（上传、进度、下载）。

---

### 打印样式管理

#### 列出打印样式

```
GET /plot-styles
认证：无
```

```json
{"files": ["monochrome.ctb", "custom.ctb"], "default": "monochrome.ctb"}
```

#### 上传打印样式

```
POST /plot-styles/upload
Content-Type: multipart/form-data
认证：API Key 或 SSO 登录
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | file | 是 | .ctb 文件 |

**响应**：`{"status": "ok", "name": "custom.ctb"}`

#### 删除打印样式

```
DELETE /plot-styles/<name>
认证：API Key 或 SSO 登录
```

**响应**：`{"status": "ok"}`

至少保留一个 CTB 文件，不允许全部删除（否则返回 `400`）。

---

### 实时进度（SSE）

```
GET /stream
认证：无
```

Server-Sent Events 流，事件类型：

| 事件 | 说明 |
|------|------|
| `connected` | 连接建立 |
| `heartbeat` | 心跳（30 秒间隔） |
| `task_start` | DWG→PDF / XLSX→DWG 任务开始 |
| `file_start` | 某个文件开始处理 |
| `file_done` | 单文件转换完成 |
| `task_done` | DWG→PDF 任务全部完成 |
| `pdf_task_start` | PDF→DWG 任务开始 |
| `pdf_task_done` | PDF→DWG 任务全部完成 |
| `pdf_task_add` | PDF→DWG 任务追加文件 |
| `xlsx_task_done` | XLSX→DWG 任务全部完成 |

**示例**

```javascript
const es = new EventSource('/stream');
es.addEventListener('file_done', (e) => {
  const data = JSON.parse(e.data);
  console.log(data.file, data.success, data.elapsed);
});
```

---

### 配置管理

#### 获取运行配置

```
GET /config
认证：无
```

```json
{
  "printer": "DWG To PDF.pc3",
  "plot_style": "monochrome.ctb",
  "timeout": 600,
  "border_keywords": "TK,A0,A1,A2,A3,A0+*,A1+*,A2+*,A3+*",
  "merge_borders": false,
  "auto_paper_size": true,
  "split_borders": true,
  "max_workers": 4,
  "drawing_scale": 1.0,
  "drawing_scales": [1, 2, 5, 10, 20, 25, 50, 75, 100, 150, 200, 300, 500, 1000],
  "xlsx2dwg_dll": "",
  "xlsx2dwg_template": "C:\\opt\\ACADxPDF\\Template\\A1.dwt"
}
```

> `timeout` / `border_keywords` / `max_workers` 等实际值来自 `.env`，示例为当前生产部署值。

#### 修改运行配置

```
POST /config
Content-Type: application/json
认证：需 SSO 登录
```

| 可修改字段 | 类型 | 说明 |
|------------|------|------|
| printer | string | 打印机名称 |
| plot_style | string | 打印样式表 |
| timeout | int | 单文件超时（秒） |
| border_keywords | string | 图框块名关键字（逗号分隔） |
| merge_borders | bool | 合并相邻图框 |
| auto_paper_size | bool | 自动匹配纸幅 |
| split_borders | bool | 分割图框 |
| max_workers | int | 最大线程数（最小 1） |
| drawing_scales | int[] | 图纸比例候选列表 |

**响应**：`{"status": "ok", "updated": {...}}`

> 该配置仅保存在运行时内存；需要持久化请使用管理员接口 `/admin/config`。

#### 系统管理配置（仅管理员）

```
GET  /admin/config    # 查看系统配置
POST /admin/config    # 修改系统配置（写入 .env）
认证：需 SSO 登录且 is_admin=1
```

| 字段 | 持久化位置 | 说明 |
|------|-----------|------|
| api_key | `.env` | API 密钥 |
| acad_path | `.env` | accoreconsole.exe 路径 |
| acad_exe | `.env` / `workers.json` | acad.exe 路径 |
| tarch_arx | `.env` | 天正 ARX 插件路径 |
| acad_template | `.env` | 模板 DWG 路径 |
| work_dir | `.env` | 工作目录 |
| workers | `workers.json` | 远程 Worker 列表 |
| pdf_timeout | `workers.json` | PDF→DWG 超时（秒） |
| printer | `.env` | 打印机名称 |
| plot_style | `.env` | 打印样式表 |
| timeout | `.env` | 单文件超时（秒） |
| border_keywords | `.env` | 图框块名关键字 |
| max_workers | `.env` | 最大线程数 |

#### 清理临时文件（仅管理员）

```
POST /admin/clean
认证：需 SSO 登录且 is_admin=1
```

清理 `_work/` 和 `output/` 目录。

#### Worker 状态

```
GET /admin/workers
认证：SSO 登录 或 API Key
```

```json
{
  "workers": [
    {
      "worker_id": "local",
      "status": "online",
      "capacity": 4,
      "active_slots": 2,
      "done_count": 10,
      "avg_time": 45.2,
      "last_seen": 1714905600.0
    }
  ]
}
```

---

### 调度端点（Worker 使用）

Worker 通过以下端点与主 API 通信：

| 端点 | 方法 | 说明 |
|------|------|------|
| `/dispatch/register` | POST | Worker 注册 |
| `/dispatch/unregister` | POST | Worker 注销 |
| `/dispatch/heartbeat` | POST | 心跳（30秒间隔） |
| `/dispatch/pull` | POST | 拉取待处理文件 |
| `/dispatch/result` | POST | 回传转换结果（multipart） |
| `/dispatch/file/<file_id>` | GET | 下载源文件 |

所有调度端点需要 API Key 认证。

---

### 其他接口

| 接口 | 方法 | 认证 | 说明 |
|------|------|------|------|
| `/` | GET | SSO | Web UI 首页；未登录时 `302` 跳转 SSO |
| `/login` | GET | 无 | 跳转到 SSO 登录页 |
| `/health` | GET | 无 | 健康检查，含版本号与本地并发容量（`max_workers`） |
| `/changelog` | GET | 无 | 返回 `CHANGELOG.md` 原始文本 |
| `/auth/check` | GET | 无 | 检查登录状态 |
| `/logout` | GET | 无 | 清除 session 并跳转 SSO 登出 |
| `/callback` | GET | 无 | SSO ticket 回调（自动处理） |
| `/logs?lines=200` | GET | 无 | 获取最近日志 |

**`/health` 响应示例**

```json
{"status": "ok", "version": "0.7.0", "workers": 4}
```

**`/auth/check` 响应示例**

```json
{"ok": true, "id": 10, "username": "grigs", "is_admin": 1}
```

未登录时：`{"ok": false}`

**`/logs` 响应示例**

```json
{"logs": ["2026-12-08 11:00:00 [INFO] ...", "..."]}
```

---

## SSE 事件数据格式

### task_start
```json
{"task_id": "xxx", "total": 3, "workers": 4, "type": "dwg2pdf"}
```

`type` 取值：`dwg2pdf`（DWG→PDF）、`xlsx2dwg`（XLSX→DWG）。前端据此区分任务，避免不同转换的事件互相干扰。

### file_start
```json
{
  "task_id": "xxx", "file_id": "f1_aba7",
  "file": "图纸1.dwg", "worker": "local", "type": "dwg2pdf"
}
```

### file_done
```json
{
  "task_id": "xxx", "file_id": "f1_aba7", "file": "图纸1.dwg",
  "success": true, "elapsed": 45.2,
  "done_count": 1, "total": 3,
  "metadata": {"pdf_count": 2},
  "type": "dwg2pdf"
}
```

### task_done（DWG→PDF）
```json
{
  "task_id": "xxx", "total_time": 52.1,
  "ok_count": 3, "total": 3, "total_pdfs": 5,
  "zip_size_kb": 1024.5
}
```

### pdf_task_done（PDF→DWG）
```json
{
  "task_id": "xxx", "total_time": 120.3,
  "ok_count": 5, "total": 5, "zip_size_kb": 2048.0
}
```

---

## 多机部署

### 主 API 机器

正常启动 `python run.py`，本地 Worker 自动作为后台线程运行。

主 API 通过仓库根目录的 `workers.json` 记录各远程节点：

```json
{
  "workers": [
    {"name": "local",  "url": "http://localhost:5557",     "max_slots": 4},
    {"name": "nod-01", "url": "http://192.168.93.201:5557", "max_slots": 4},
    {"name": "nod-02", "url": "http://192.168.93.202:5557", "max_slots": 4}
  ],
  "acad_exe": "C:\\opt\\AutoCAD 2026\\acad.exe",
  "timeout": 500
}
```

也可通过管理接口 `GET/POST /admin/config` 读写该文件。

### 远程 Worker 机器

> 注意区分：主节点用 `workers.json`（复数），远程 Worker 节点用 `worker.json`（单数）。

1. 安装 Python 依赖和 AutoCAD
2. 在 Worker 仓库根目录创建 `worker.json`：

```json
{
  "master_url": "http://192.168.0.5:5557",
  "worker_id": "node-A",
  "capacity": 4,
  "api_key": "axp-xxxxxxxx",
  "acad_exe": "C:\\opt\\AutoCAD 2026\\acad.exe",
  "timeout": 300
}
```

3. 启动 Worker：

```bash
python -m acad2pdf.worker
```

### Worker 生命周期

1. 注册 → `POST /dispatch/register`
2. 拉取任务 → `POST /dispatch/pull`（每次拉取 capacity 个文件）
3. 下载源文件 → `GET /dispatch/file/<id>`
4. 本地转换（调用 AutoCAD）
5. 上传结果 → `POST /dispatch/result`（multipart，含所有输出文件）
6. 心跳 → `POST /dispatch/heartbeat`（30 秒间隔）

- Worker 90 秒无心跳自动标记离线，其已分配文件回收到队列重新分配
- 转换失败的文件自动重试（最多 3 次）
- 管理后台可查看所有 Worker 在线状态

---

## 配置文件

### .env

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| ACAD_PATH | `C:\Autodesk\AutoCAD 2020\accoreconsole.exe` | accoreconsole 路径（当前部署为 2026 版） |
| ACAD_EXE | `C:\opt\AutoCAD 2026\acad.exe` | acad.exe 路径 |
| TARCH_ARX | `C:\opt\T30-PlugInV1.0\sys25x64\tch_kernal.arx` | 天正 ARX 插件路径 |
| ACAD_TEMPLATE | `C:\opt\ACADxPDF\Template\mt.dwg` | 模板 DWG 路径 |
| WORK_DIR | 空（使用 `_work/`） | 工作目录 |
| PRINTER | `DWG To PDF.pc3` | 打印机配置 |
| PLOT_STYLE | `monochrome.ctb` | 打印样式 |
| TIMEOUT | `180` | 单文件超时（秒；当前部署为 `600`） |
| BORDER_KEYWORDS | `TK,TUKUANG,BORDER,FRAME,TITLE` | 图框块名关键字（当前部署为 `TK,A0,A1,A2,A3,A0+*,A1+*,A2+*,A3+*`） |
| MAX_WORKERS | `4` | 本地 Worker 线程数 |
| API_HOST | `0.0.0.0` | 监听地址 |
| API_PORT | `5557` | 监听端口 |
| API_KEY | 自动生成 `axp-{32位hex}` | API 密钥 |
| SSO_URL | `http://192.168.0.8:80` | SSO 登录平台地址 |
| SSO_APP_ID | `10` | SSO 应用 ID（`from=id:<ID>`） |
| PDF_TIMEOUT | `300` | PDF→DWG 单文件超时（秒） |
| LOG_MAX_BYTES | `20971520` | 单个日志文件上限（20MB） |
| LOG_BACKUP_COUNT | `5` | 日志轮转保留份数 |
| XLSX2DWG_DLL | 空（自动编译） | XlsxToDwg.dll 预编译路径 |
| XLSX2DWG_TEMPLATE | `C:\opt\ACADxPDF\Template\A1.dwt` | XLSX→DWG 的 A1 图框模板 |

### worker.json（远程 Worker）

详见上方「多机部署」章节。

---

## 权限说明

| 角色 | 权限 |
|------|------|
| 未登录 | 仅可访问 `/health`、`/stream`、`/auth/check`、`/callback`、`/login`、`/logout`、`/logs`、`/changelog`、`/tasks`、`/config`(GET)、`/plot-styles` |
| SSO 登录用户 | 使用 Web UI（`/`、`/index2.html`）、调用所有转换接口、修改运行时打印参数、查看配置和任务 |
| 管理员 (`is_admin=1`) | 额外可修改系统配置（API Key、CAD 路径、Worker 列表等） |
| API Key | 可调用所有转换、下载、任务查询和调度接口（不含管理员接口与 Web UI） |

---

## 图框检测

1. **块名匹配**（优先）— 查找 INSERT 块名称含 `BORDER_KEYWORDS` 中关键字的块参照；LSP 路径还会检查动态块的 `EffectiveName` 并扫描图纸空间
2. **矩形检测**（兜底）— 扫描封闭 LWPOLYLINE 矩形和 LINE 围合矩形，按标准纸张尺寸过滤，并移除被包含的矩形

多个相邻图框可通过 `merge_borders` 配置合并（union-find 分组）。

## 天正（TArch）支持

- 自动通过 `acad.exe /ld <TARCH_ARX>` 加载天正 ARX 插件
- 使用 `acad.exe` 启动，通过模板 DWG 避免弹窗
- 仅 LSP 转换路径支持天正；`accoreconsole` 旧路径不支持

## 注意事项

- 任务完成后保留 1 小时，超时自动清理（含上传文件和输出结果）
- **下载响应完成后立即清理**该任务目录，并从任务列表移除；请及时保存 ZIP
- 任务列表存储在内存中，服务重启后清空
- 转换完成后自动清理 `_work` 临时目录
- 中文文件名完全支持（内部自动转换为 ASCII 安全名称处理）
- 日志输出到 `logs/api.log`，按 20MB 轮转，保留 5 份
- 版本号由 git tag + 提交信息自动计算，工作区有未提交改动时带 `+dirty` 后缀

---

## XLSX→DWG 转换（全专业）

上传 xlsx 文件，按专业（sheet）批量转换为 A1 图框 DWG。复用 dwg2pdf 的 Task/Worker/调度架构，支持多线程多机协同。

### 上传转换

```
POST /convert-xlsx
Content-Type: multipart/form-data
认证：API Key 或 SSO 登录
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| files | file[] | 是 | `.xlsx` 文件（推荐）；`.xls` 虽在扩展名过滤内，但 openpyxl 实际不支持旧格式 |
| sheets | string | 否 | 专业序号（1-based，逗号分隔），不传则转换全部 sheet |

> - `sheets` 中的非数字项会被忽略；若解析结果为空，则转换全部 sheet。
> - 多 sheet 时，每个 `(文件, sheet)` 会拆分成一个独立 FileItem 并行转换，因此响应中的 `total` 可能**大于**上传文件数。
> - 若只上传单个文件且只指定一个 sheet，则 `total = 1`。

**专业序号对照表**

| 序号 | 目录名（ZIP 内） | 输出文件名 |
|------|------------------|-----------|
| 1 | `建筑` | `绿色建筑设计专篇（建筑）.dwg` |
| 2 | `结构` | `绿色建筑设计专篇（结构）.dwg` |
| 3 | `给排水` | `绿色建筑设计专篇（给排水）.dwg` |
| 4 | `暖通` | `绿色建筑设计专篇（暖通）.dwg` |
| 5 | `电气` | `绿色建筑设计专篇（电气）.dwg` |
| >5 | `sN` | `绿色建筑设计专篇（sN）.dwg` |

> 目录名由 **sheet 序号**决定，与 sheet 实际名称无关。

**响应（立即返回）**

```json
{
  "task_id": "8596a10163d6",
  "status": "running",
  "total": 1
}
```

**示例**

```bash
# 转换建筑专业（sheet 1）
curl -X POST http://192.168.0.5:5557/convert-xlsx \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@设计文件.xlsx" \
  -F "sheets=1"

# 转换全部专业（5个sheet）
curl -X POST http://192.168.0.5:5557/convert-xlsx \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@设计文件.xlsx" \
  -F "sheets=1,2,3,4,5"

# 不传 sheets 参数则转换所有 sheet
curl -X POST http://192.168.0.5:5557/convert-xlsx \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@设计文件.xlsx"

# 多文件同时转换
curl -X POST http://192.168.0.5:5557/convert-xlsx \
  -H "X-API-Key: axp-xxxxxxxx" \
  -F "files=@项目A.xlsx" \
  -F "files=@项目B.xlsx" \
  -F "sheets=1,2,3,4,5"
```

### 查询任务状态

与 DWG→PDF 共用同一接口：

```
GET /task/<task_id>
认证：API Key 或 SSO 登录
```

```json
{
  "id": "8596a10163d6",
  "type": "xlsx2dwg",
  "status": "done",
  "total": 1,
  "ok_count": 1,
  "done_count": 1,
  "total_time": 84.1,
  "zip_size_kb": 1934.5,
  "files": [
    {
      "id": "f1_22c8",
      "name": "设计文件.xlsx",
      "status": "done",
      "assigned_to": "node-01",
      "error": null
    }
  ]
}
```

### 下载结果 ZIP

与 DWG→PDF 共用同一接口：

```
GET /download/<task_id>
认证：API Key 或 SSO 登录
```

ZIP 包内容按专业分目录：

```
result.zip
└── 设计文件/
    ├── 建筑/绿色建筑设计专篇（建筑）.dwg
    ├── 结构/绿色建筑设计专篇（结构）.dwg
    ├── 给排水/绿色建筑设计专篇（给排水）.dwg
    ├── 暖通/绿色建筑设计专篇（暖通）.dwg
    └── 电气/绿色建筑设计专篇（电气）.dwg
```

> 下载后自动清理临时文件。

**示例**

```bash
# 下载结果
curl -o result.zip http://192.168.0.5:5557/download/8596a10163d6 \
  -H "X-API-Key: axp-xxxxxxxx"
```

### SSE 事件

| 事件 | 说明 |
|------|------|
| `task_start` | 任务开始（同 dwg2pdf） |
| `file_done` | 单文件转换完成，metadata 含 `sheets` 列表 |
| `xlsx_task_done` | XLSX 任务全部完成 |

**xlsx_task_done 数据**

```json
{
  "task_id": "xxx",
  "total_time": 84.1,
  "ok_count": 1,
  "total": 1,
  "total_pdfs": 0,
  "zip_size_kb": 1934.5
}
```

### 完整调用流程

```python
import requests, time

API = "http://192.168.0.5:5557"
KEY = "axp-xxxxxxxx"
HEADERS = {"X-API-Key": KEY}

# 1. 上传转换
r = requests.post(f"{API}/convert-xlsx", headers=HEADERS,
    files={"files": open("设计文件.xlsx", "rb")},
    data={"sheets": "1,2,3,4,5"})
task_id = r.json()["task_id"]
print(f"Task: {task_id}")

# 2. 轮询状态
while True:
    r = requests.get(f"{API}/task/{task_id}", headers=HEADERS)
    data = r.json()
    if data["status"] == "done":
        break
    time.sleep(5)

print(f"OK: {data['ok_count']}/{data['total']}, {data['total_time']}s")

# 3. 下载 ZIP
if data["ok_count"] > 0:
    r = requests.get(f"{API}/download/{task_id}", headers=HEADERS)
    with open("result.zip", "wb") as f:
        f.write(r.content)
    print(f"ZIP: {len(r.content):,} bytes")
```

### Worker 部署

远程 Worker 需要 xlsx2dwg 工具文件，使用部署脚本：

```bash
# 在主 API 机器上执行，自动推送到所有 Worker（paramiko）
python deploy_xlsx2dwg.py
```

Windows 端也可使用批处理脚本 `deploy_xlsx2dwg.bat`。

部署内容包括：
- `tools/xlsx2dwg_net/xlsx2json.py` — xlsx 解析器
- `tools/xlsx2dwg_net/run_xlsx2dwg.py` — 转换编排器
- `tools/xlsx2dwg_net/XlsxToDwg/bin/Release/XlsxToDwg.dll` — C# AutoCAD 插件
- `acad2pdf/xlsx2dwg_worker.py` — Worker 转换逻辑

远程 Worker 依赖：

```bash
pip install openpyxl
# .NET 8 SDK（自动编译 DLL 时需要）
dotnet --version
```

> `convert_one_xlsx()` 的 DLL 解析顺序：
> 1. 使用请求参数 / `.env` 的 `XLSX2DWG_DLL`；
> 2. 未配置时调用 `_build_dll()`：若 DLL 存在且修改时间在 1 小时内则直接复用，否则执行 `dotnet build -c Release`（超时 60 秒）。
>
> 生产环境建议显式配置 `XLSX2DWG_DLL`，避免每次转换触发编译。

### .env 新增配置

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| XLSX2DWG_DLL | 空（自动编译） | XlsxToDwg.dll 预编译路径 |
| XLSX2DWG_TEMPLATE | `C:\opt\ACADxPDF\Template\A1.dwt` | A1 图框 DWT 模板 |
