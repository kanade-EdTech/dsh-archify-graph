# archify-graphs

本目录集中存放基于固定提交 `a27af8b2726eccfcbdbffc1c79b5100248bb81bc` 核对并补充完整的 **DeepSeek Harness Archify 交互式图谱**。

## 快速浏览

1. 直接用浏览器打开 [`index.html`](index.html) 即可进入总览导航页（所有 HTML 均为离线独立单页，无外部 CDN 依赖）。
2. 或在仓库根目录启动静态服务：

   ```sh
   python -m http.server -d archify-graphs 8080
   ```

   访问 `http://127.0.0.1:8080/`。

> 请保持本目录内各子文件夹的原名不变：类图总索引（`class-index.html`）、各专题 `REVIEW.md` 以及跨图跳转链接都依赖这些相对路径。

## 图表清单

| 类别 | 目录 / 入口 | 主/分图 HTML 数 | 说明与审查记录 |
| --- | --- | ---: | --- |
| 01 · 系统架构图 | [`architecture-dsh-20261229-165800/dsh-architecture.html`](architecture-dsh-20261229-165800/dsh-architecture.html) | 5 | 应用接入、单轮对话、工具审批、会话存储 · [审查记录](architecture-dsh-20261229-165800/REVIEW.md) |
| 02 · Agent 执行工作流 | [`workflow-dsh-20261229-171906/dsh-workflow.html`](workflow-dsh-20261229-171906/dsh-workflow.html) | 4 | 输入准入、请求重试与落盘、工具批次执行与恢复 |
| 03 · 核心交互时序图 | [`sequence-dsh-20261229-172500/dsh-sequence.html`](sequence-dsh-20261229-172500/dsh-sequence.html) | 5 | 收件箱换轮、流结算、并发审批、取消恢复 · [核对记录](sequence-dsh-20261229-172500/REVIEW.md) |
| 04 · 端到端数据流图 | [`dataflow-dsh-20261229-172500/dsh-dataflow.html`](dataflow-dsh-20261229-172500/dsh-dataflow.html) | 15 | 180 节点、225 条流，含子代理委派与工具溢出 · [核对记录](dataflow-dsh-20261229-172500/REVIEW.md) |
| 05 · 轮次生命周期 | [`lifecycle-dsh-20261229-172500/dsh-lifecycle.html`](lifecycle-dsh-20261229-172500/dsh-lifecycle.html) | 3 | 五种 `turn/end` 终态、驱动换轮、未闭合日志恢复 · [核对记录](lifecycle-dsh-20261229-172500/REVIEW.md) |
| 06 · 核心数据模型 ERD | [`erd-dsh-core-schema-20261230-151800/dsh-core-schema.html`](erd-dsh-core-schema-20261230-151800/dsh-core-schema.html) | 1 | 工作区、环境与项目调度等核心实体关系 |
| 06 · SQLite 存储 ERD | [`erd-dsh-session-sqlite-20261229-172500/dsh-session-sqlite-schema.html`](erd-dsh-session-sqlite-20261229-172500/dsh-session-sqlite-schema.html) | 1 | 会话分段存储 Schema（v3）、冷归档与派生表 |
| 07 · 项目演进时间线 | [`timeline-dsh-20261230-151500/dsh-timeline.html`](timeline-dsh-20261230-151500/dsh-timeline.html) | 1 | 56 个里程碑、157 个关联提交 · [核对表](timeline-dsh-20261230-151500/timeline-audit.md) |
| 08 · 类图与源码索引 | [`class-index.html`](class-index.html) | 21 | 3 组 17 张类图（89 核心类型）+ 3 个分组页 + 1 个总索引 · [审查记录](class-review.md) |
| 09 · 项目结构与文件树 | [`tree-dsh-repo-20261230-151500/dsh-repo-tree.html`](tree-dsh-repo-20261230-151500/dsh-repo-tree.html) | 2 | 608 节点结构树 + 30,330 条目完整文件树 · [审查记录](tree-dsh-repo-20261230-151500/REVIEW.md) |
| 10 · 回合瀑布图 | [`waterfall-dsh-turn-20261230-151500/index.html`](waterfall-dsh-turn-20261230-151500/index.html) | 4 | 溢出恢复、回答中取消、工具调度失败三种结局 |

合计 **10 类图表、13 个专题目录、62 个主/分图与索引 HTML 页面**（不含 `original/` 修订前备份；含备份共 71 个 HTML）。

## 保留与裁剪说明

- 已保留：全部最终交付 HTML、图表源 JSON（`candidate.json` 与各专题 `.json`）、审查核对文档（`REVIEW.md`、`class-review.md`、`timeline-audit.md`）以及 `original/` 修订前对照 HTML。
- 已排除：本地 `.archify/` 中用于版式微调的中间截图（`.png`）与多轮重复 `visual-check` / `review-*` 过程产物（仅保留被 Markdown 明确引用的 `tree-dsh-repo-20261230-151500/review-6/coverage.json` 与 `timeline-dsh-20261230-151500/review-1/original/dsh-timeline.html`）。
- 各 `REVIEW.md` 中指向上述已排除过程目录的校验链接属于正常预期；所有 HTML 页面间的相对跳转与仓库源码链接均已核验可用。
