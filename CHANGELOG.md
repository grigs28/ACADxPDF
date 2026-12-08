# Changelog

本文件记录 ACADxPDF 的版本变更。版本号规则见下文「版本管理」。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.7.1] - 2026-12-08

### Changed
- 版本号唯一来源改为 `CHANGELOG.md` 顶部的最新版本条目；`_version.py` 仅在缺失时回退 `.env` 或 git 推导。

## [0.7.0] - 2026-12-08

### Added
- Web UI 新增第三个 Tab「XLSX → DWG」：拖拽上传 `.xlsx`、专业多选（建筑/结构/给排水/暖通/电气）、按专业实时进度与独立下载。
- 绿建专篇 XLSX 样本说明与下载：`docs/绿建专篇样本说明.md`、Web UI「格式说明」弹窗、`static/samples/绿建专篇（样本）.xlsx`。
- 页头显示在线节点 IP 末段（如 201、202），每 30 秒刷新。
- 版本号规则：有提交即升级，每段 0-99，满 100 进位（`0.0.99 → 0.1.0`，`0.99.99 → 1.0.0`）。
- 部署环境可通过 `.env` 的 `ACADXPDF_VERSION` 固定版本号。

### Changed
- 三个 Tab 改为独立胶囊卡片，未选中也带类型色淡底，选中态增强。
- Tab 内提示与辅助文字统一加大、提亮为白色。
- 刷新页面保持当前 Tab。
- XLSX→DWG 进度以 `file_id` 为键，避免多专业同名文件互相覆盖。
- DWG→PDF 转换携带当前选中的 CTB 与图框关键词。
- CTB 上传禁止覆盖同名文件，提示改名。

### Fixed
- SSE `task_start` / `file_start` / `file_done` 增加 `type` 字段，避免不同转换任务事件串台。
- XLSX 进度中的 `metadata.sheets` 进行转义，并按 `task_id` 隔离事件。
- `/admin/workers` 只暴露 IP 末段（`ip_hint`），不再返回完整内网地址。
- IP 脱敏对 IPv6/主机名不再回退原始值。
- CTB 上传与删除端点增加认证。

## [0.6.0] - 2026-09-10

### Added
- 自动版本管理模块 `acad2pdf/_version.py`：从 git tag + conventional commit 推导版本号并固化，作为全局唯一版本来源。
- API 返回版本号：`/health` 与 `/` 响应新增 `version` 字段。
- Web UI 页头显示当前版本号（从 `/health` 动态读取）。
- xlsx→DWG：全专业（建筑/结构/水/暖/电）批量转换 API，按专业拆分并行。
- xlsx→DWG：DWG 输出文件名改为 `绿色建筑设计专篇（{专业}）.dwg`。
- xlsx→DWG：页标题按专业区分（建筑→`绿色建筑设计专篇（一）`，其他→`{专业}专业绿色建筑设计专篇（一）`）。
- 统一调度架构：拉取式 Worker + 统一任务模型；远程 Worker 入口与状态展示。

### Changed
- xlsx→DWG：隐藏行不再转换到 DWG（所有专业）。
- 补充 `.gitignore`，纳入 A1/mt 模板与部署脚本。

### Fixed
- xlsx→DWG：中文支持、边框修复、跨列补框；空单元格隐藏边框。
- PDF→DWG 卡死、结果丢失 PDF、目录名错误。
- 版本 dirty 判断排除 `_version.py` 自身，避免自我指涉。

## [0.5.0] - 2026-04-27

### Added
- DWG → PDF 批量转换核心引擎（图框检测 + 自动纸张匹配）。
- PDF → DWG 反向转换（AutoCAD PDFIMPORT）。
- AutoLISP 模块化图框识别/纸张匹配/打印输出。
- Flask Web UI + SSE 实时进度。
- 支持天正/TArch 插件，Windows 原生与 WSL2。

---

## 版本管理

版本号**唯一来源**是 `CHANGELOG.md` 顶部的最新 `## [X.Y.Z]` 条目（自动跳过 Unreleased）。
`_version.py` 读取该条目并固化到文件顶部，供代码与 `/health` 使用。

- 每次 push 前在 `CHANGELOG.md` 顶部新增版本条目，按以下规则递增：
  - `feat` → **MINOR** 进位，PATCH 归 0
  - `BREAKING CHANGE` 或 `xxx!:` → **MAJOR** 进位，MINOR/PATCH 归 0
  - 其余提交（`fix` / `chore` / `docs` 等）→ **PATCH** 进位
- 每段取值 **0-99**，满 100 自动进位：
  - `0.0.99 → 0.1.0`
  - `0.99.99 → 1.0.0`
- 无 `CHANGELOG.md` 时，依次回退到 `.env` 的 `ACADXPDF_VERSION`，再回退到 git tag 推导。
- 工作区有未提交改动时追加 `+dirty`（仅 git 推导路径）。

每次 push 前的发布流程：

```bash
# 1. 编辑 CHANGELOG.md，在顶部加入新版本条目
# 2. 固化版本
python -m acad2pdf._version
git add acad2pdf/_version.py CHANGELOG.md
git commit -m "chore: 版本 X.Y.Z"
git tag -a vX.Y.Z -m "vX.Y.Z"
git push 分支 + tag
```

生产环境部署时复制 `CHANGELOG.md` 与 `_version.py` 即可；也可在 `.env` 中备用：

```ini
ACADXPDF_VERSION=X.Y.Z
```
