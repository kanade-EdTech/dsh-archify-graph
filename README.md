# DeepSeek Harness Archify 交互式全景图谱 (`dsh-archify-graph`)

> A source-verified, interactive Archify diagram atlas for [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness).

本仓库是基于官方 **[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)**（提交 `a27af8b2726eccfcbdbffc1c79b5100248bb81bc`）的 Fork，将经 Codex 源码审查与补充完整的 **全套 Archify 交互式架构图谱** 集中整理在根目录 [`archify-graphs/`](archify-graphs/) 中，便于在线查阅、离线浏览与源码学习。

上游项目原始中文说明见 [`README.zh.md`](README.zh.md)。

## 快速浏览

### 方式一：本地直接打开（推荐）

所有交互式图表均为独立 HTML 单页（零外部 CDN 依赖），克隆仓库后直接用浏览器打开总览门户即可：

```sh
git clone https://github.com/kanade-EdTech/dsh-archify-graph.git
cd dsh-archify-graph
```

然后打开 [`archify-graphs/index.html`](archify-graphs/index.html)。

### 方式二：启动本地静态服务

```sh
python -m http.server -d archify-graphs 8080
# 或
npx serve archify-graphs
```

浏览器访问 `http://127.0.0.1:8080/`。

### 方式三：GitHub Pages 在线浏览

若在仓库 Settings → Pages 中启用 `master` 分支根目录部署，可通过：

`https://kanade-EdTech.github.io/dsh-archify-graph/archify-graphs/`

直接在线浏览全部交互图谱。

## 图谱总览

共收录 **10 类 Archify 图表、13 个专题目录、62 个交互图与索引 HTML 页面**（另保留 9 个 `original/` 修订前对照 HTML）：

| 编号 | 图表类型 | 主入口 | 页面数 | 覆盖范围与要点 | 审查文档 |
| --- | --- | --- | ---: | --- | --- |
| 01 | 系统架构图 (Architecture) | [`dsh-architecture.html`](archify-graphs/architecture-dsh-20261229-165800/dsh-architecture.html) | 5 | 应用入口、Cordis 装配、Agent 单轮对话、工具审批与会话存储 | [`REVIEW.md`](archify-graphs/architecture-dsh-20261229-165800/REVIEW.md) |
| 02 | Agent 执行工作流 (Workflow) | [`dsh-workflow.html`](archify-graphs/workflow-dsh-20261229-171906/dsh-workflow.html) | 4 | 输入准入、模型请求重试与落盘、工具批次执行与恢复 | — |
| 03 | 核心交互时序图 (Sequence) | [`dsh-sequence.html`](archify-graphs/sequence-dsh-20261229-172500/dsh-sequence.html) | 5 | 收件箱唤醒换轮、流结算、并发审批提交、取消与恢复 | [`REVIEW.md`](archify-graphs/sequence-dsh-20261229-172500/REVIEW.md) |
| 04 | 端到端数据流图 (Dataflow) | [`dsh-dataflow.html`](archify-graphs/dataflow-dsh-20261229-172500/dsh-dataflow.html) | 15 | 180 节点 / 225 条流：输入、请求、传输、溢出、子代理、落盘与多端消费 | [`REVIEW.md`](archify-graphs/dataflow-dsh-20261229-172500/REVIEW.md) |
| 05 | 轮次生命周期 (Lifecycle) | [`dsh-lifecycle.html`](archify-graphs/lifecycle-dsh-20261229-172500/dsh-lifecycle.html) | 3 | 五种 `turn/end` 终态、驱动退出/换轮、未闭合轮次冷读与分叉 | [`REVIEW.md`](archify-graphs/lifecycle-dsh-20261229-172500/REVIEW.md) |
| 06 | 实体关系图 (ERD) | [`dsh-core-schema.html`](archify-graphs/erd-dsh-core-schema-20261230-151800/dsh-core-schema.html) / [`dsh-session-sqlite-schema.html`](archify-graphs/erd-dsh-session-sqlite-20261229-172500/dsh-session-sqlite-schema.html) | 2 | 核心数据模型 + 会话分段存储 SQLite Schema（v3，含冷归档与派生表） | — |
| 07 | 项目演进时间线 (Timeline) | [`dsh-timeline.html`](archify-graphs/timeline-dsh-20261230-151500/dsh-timeline.html) | 1 | 2026-06-10 至 12-26 的 56 个里程碑、157 个关联提交与 66 条预发布记录 | [`timeline-audit.md`](archify-graphs/timeline-dsh-20261230-151500/timeline-audit.md) |
| 08 | 类图与源码索引 (Class) | [`class-index.html`](archify-graphs/class-index.html) | 21 | 3 组 17 张类图（89 核心类型）+ 完整 TS/Python 声明可检索索引 | [`class-review.md`](archify-graphs/class-review.md) |
| 09 | 项目结构与文件树 (Tree) | [`dsh-repo-tree.html`](archify-graphs/tree-dsh-repo-20261230-151500/dsh-repo-tree.html) | 2 | 608 节点仓库结构树 + 30,330 条目完整文件树（支持中文职责搜索） | [`REVIEW.md`](archify-graphs/tree-dsh-repo-20261230-151500/REVIEW.md) |
| 10 | 回合瀑布图 (Waterfall) | [`index.html`](archify-graphs/waterfall-dsh-turn-20261230-151500/index.html) | 4 | 溢出恢复与工具调用、回答中取消、工具调度失败三种结局 | — |

## 各专题详细导航

- **01 · 系统架构图**：[总览](archify-graphs/architecture-dsh-20261229-165800/dsh-architecture.html) · [应用接入](archify-graphs/architecture-dsh-20261229-165800/dsh-access.html) · [单轮对话](archify-graphs/architecture-dsh-20261229-165800/dsh-turn.html) · [工具与审批](archify-graphs/architecture-dsh-20261229-165800/dsh-tools.html) · [会话存储](archify-graphs/architecture-dsh-20261229-165800/dsh-storage.html)
- **02 · Agent 执行工作流**：[总图](archify-graphs/workflow-dsh-20261229-171906/dsh-workflow.html) · [输入与换轮](archify-graphs/workflow-dsh-20261229-171906/dsh-turn.html) · [请求重试与落盘](archify-graphs/workflow-dsh-20261229-171906/dsh-request.html) · [工具批次](archify-graphs/workflow-dsh-20261229-171906/dsh-tools.html)
- **03 · 核心交互时序图**：[总图](archify-graphs/sequence-dsh-20261229-172500/dsh-sequence.html) · [收件箱与换轮](archify-graphs/sequence-dsh-20261229-172500/dsh-turn.html) · [请求与流结算](archify-graphs/sequence-dsh-20261229-172500/dsh-attempt.html) · [工具审批与并发](archify-graphs/sequence-dsh-20261229-172500/dsh-batch.html) · [取消与恢复](archify-graphs/sequence-dsh-20261229-172500/dsh-recovery.html)
- **04 · 端到端数据流图**：[总览](archify-graphs/dataflow-dsh-20261229-172500/dsh-dataflow.html) · [入口](archify-graphs/dataflow-dsh-20261229-172500/entry.html) · [队列](archify-graphs/dataflow-dsh-20261229-172500/inbox.html) · [请求](archify-graphs/dataflow-dsh-20261229-172500/request.html) · [历史](archify-graphs/dataflow-dsh-20261229-172500/history.html) · [流式尝试](archify-graphs/dataflow-dsh-20261229-172500/attempt.html) · [传输](archify-graphs/dataflow-dsh-20261229-172500/transport.html) · [日志上传](archify-graphs/dataflow-dsh-20261229-172500/upload.html) · [工具](archify-graphs/dataflow-dsh-20261229-172500/tools.html) · [溢出](archify-graphs/dataflow-dsh-20261229-172500/spill.html) · [子代理](archify-graphs/dataflow-dsh-20261229-172500/delegation.html) · [磁盘写入](archify-graphs/dataflow-dsh-20261229-172500/storage.html) · [恢复派生](archify-graphs/dataflow-dsh-20261229-172500/recovery.html) · [多端重建](archify-graphs/dataflow-dsh-20261229-172500/follow.html) · [CLI/SDK 返回](archify-graphs/dataflow-dsh-20261229-172500/results.html)
- **05 · Agent 轮次生命周期**：[主图](archify-graphs/lifecycle-dsh-20261229-172500/dsh-lifecycle.html) · [驱动与换轮](archify-graphs/lifecycle-dsh-20261229-172500/dsh-driver.html) · [未闭合轮次恢复](archify-graphs/lifecycle-dsh-20261229-172500/dsh-tail.html)
- **06 · 实体关系图 (ERD)**：[核心数据模型](archify-graphs/erd-dsh-core-schema-20261230-151800/dsh-core-schema.html) · [会话分段存储 SQLite Schema（v3）](archify-graphs/erd-dsh-session-sqlite-20261229-172500/dsh-session-sqlite-schema.html)
- **07 · 项目演进时间线**：[交互时间线](archify-graphs/timeline-dsh-20261230-151500/dsh-timeline.html) · [核对表](archify-graphs/timeline-dsh-20261230-151500/timeline-audit.md)
- **08 · 核心类图与源码索引**：[总索引](archify-graphs/class-index.html) · [Agent 与工具](archify-graphs/class-dsh-core-20261229-173000/index.html) · [会话与存储](archify-graphs/class-dsh-session-20261229-173000/index.html) · [模型与执行环境](archify-graphs/class-dsh-capabilities-20261229-173000/index.html)
- **09 · 项目结构树与文件树**：[项目结构树](archify-graphs/tree-dsh-repo-20261230-151500/dsh-repo-tree.html) · [完整文件树](archify-graphs/tree-dsh-repo-20261230-151500/files.html)
- **10 · 回合瀑布图**：[导览页](archify-graphs/waterfall-dsh-turn-20261230-151500/index.html) · [溢出恢复与工具调用](archify-graphs/waterfall-dsh-turn-20261230-151500/dsh-turn-waterfall.html) · [回答过程中取消](archify-graphs/waterfall-dsh-turn-20261230-151500/stream-cancel.html) · [工具调度失败](archify-graphs/waterfall-dsh-turn-20261230-151500/tool-failure.html)

## 目录结构

```text
archify-graphs/
├── index.html                                # 全部图谱的总览导航入口（支持关键词筛选与深浅色主题）
├── README.md                                 # 图谱目录说明与保留/裁剪规则
├── class-index.html                          # 项目类图与源码总索引（17 张类图 + 全量声明检索）
├── class-review.md                           # 类图审查记录
├── class-checks.json                         # 类图校验清单
├── architecture-dsh-20261229-165800/         # 01 系统架构图（含 REVIEW.md 与 original/）
├── workflow-dsh-20261229-171906/             # 02 Agent 执行工作流（含 original/）
├── sequence-dsh-20261229-172500/             # 03 核心交互时序图（含 REVIEW.md 与 original/）
├── dataflow-dsh-20261229-172500/             # 04 端到端数据流图（15 页，含 REVIEW.md）
├── lifecycle-dsh-20261229-172500/            # 05 Agent 轮次生命周期（含 REVIEW.md 与 original/）
├── erd-dsh-core-schema-20261230-151800/      # 06 核心数据模型 ERD
├── erd-dsh-session-sqlite-20261229-172500/   # 06 会话分段存储 SQLite Schema v3 ERD
├── timeline-dsh-20261230-151500/             # 07 项目演进时间线（含 timeline-audit.md 与原图）
├── class-dsh-core-20261229-173000/           # 08 类图 · Agent 与工具
├── class-dsh-session-20261229-173000/        # 08 类图 · 会话与存储
├── class-dsh-capabilities-20261229-173000/   # 08 类图 · 模型与执行环境
├── tree-dsh-repo-20261230-151500/            # 09 项目结构树与完整文件树（含 REVIEW.md）
└── waterfall-dsh-turn-20261230-151500/       # 10 回合瀑布图三种结局（含导览页与 original/）
```

每个专题目录中：
- `*.html` 为可直接打开的交互式图表；
- `candidate.json` 与专题 `*.json` 为图表源数据；
- `REVIEW.md` / `timeline-audit.md` 记录核对结论与源码依据；
- `original/` 保存修订前的对照版本。

## 核验基准与说明

- **源码基准**：所有图谱与引用均固定在提交 [`a27af8b2726eccfcbdbffc1c79b5100248bb81bc`](https://github.com/deepseek-ai/deepseek-harness/tree/a27af8b2726eccfcbdbffc1c79b5100248bb81bc)。
- **验证性质**：图表结论与修正均来自固定提交的源码、配置与测试用例静态审阅，以及本地浏览器可视化检查；未运行真实模型请求或全量端到端测试。
- **体积优化**：仓库仅提交干净的交付产物（HTML、图源 JSON、核对文档与修订前原图对照），本地 `.archify/` 中的中间截图（`.png`）与重复检查过程目录已通过 `.gitignore` 排除。

## 上游项目与许可证

- 上游项目：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)（DeepSeek AI 开源的 *everything-is-a-plugin* agent harness）
- 上游中文文档：[`README.zh.md`](README.zh.md) · 架构文档：[`docs/architecture.zh.md`](docs/architecture.zh.md) · 开发指南：[`docs/development.zh.md`](docs/development.zh.md)
- 许可证：沿用上游 [MIT License](LICENSE)，第三方声明见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
