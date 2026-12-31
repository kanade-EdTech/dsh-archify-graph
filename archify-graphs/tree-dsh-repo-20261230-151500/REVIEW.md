# DeepSeek Harness 项目结构树审查

[浏览项目结构图](dsh-repo-tree.html) · [检索完整文件树](files.html) · [查看逐组计数和原图漏项](review-6/coverage.json)

审查基于 Git 提交 `a27af8b2726eccfcbdbffc1c79b5100248bb81bc`。主图保留原有 43 个节点的标识与路径，新增 565 个节点，共 608 个。连线只表示目录包含关系。

## 原图缺口

| 范围 | 原图实际列出 | 补齐后 | 核对结果 |
| --- | ---: | ---: | --- |
| 顶层目录 | 11 | 14 | 补入 `.claude/`、`.github/`、`patches/` |
| `packages/` 分组 | 10 | 56 | 原图说明写作 55，按目录及中英文分组表核实为 56 |
| `packages/` 包节点 | 12 | 448 | 补齐 436 个包，按各组 README 和包清单标注职责与 npm 名称 |
| `apps/` 子项目 | 4 | 6 | 补入 `desktop-publisher/` 和 `plugin-market-generator/`，两者均为工具 |
| `vendor/` 工作区包 | 5 | 18 | 13 个直属目录由 12 个包和 `im/` 组成，后者另含 6 个包 |

主图覆盖仓库根、全部一级和二级目录以及所有 pnpm 子项目。按 [pnpm 工作区配置](../../pnpm-workspace.yaml) 选择包清单，与 [锁文件](../../pnpm-lock.yaml) 的子项目路径逐项一致。482 个子项目包括 `packages/` 的 448 个、`vendor/` 的 18 个、`apps/` 和 `native/` 各 6 个，以及 `benchmarks/`、`website/`、`scripts/review-workbench/` 和 `python/sdk-runtime/` 各 1 个。根项目单独计算。夹具和模板内的包清单仍可在文件树中检索。

## 查找文件和分支

[完整文件树](files.html) 收录 3,768 个目录和 26,562 个文件条目，其中 13 个为符号链接。链接保留目标，不递归展开。30,330 个路径及其类型与 Git 树逐项一致，无重复。未跟踪和被忽略的本地文件不在此快照内。

可按相对路径、包名或中文职责搜索。选择结果后，用“树中定位”展开上级目录。主图覆盖的节点还可用“跳到结构图”打开对应位置。主图默认展开，折叠分支会保留原有空白。需要紧凑浏览时请使用文件树。两个 HTML 请放在同一目录。

## 核验记录

最新主图通过 [Archify 验证](review-6/dsh-repo-tree.finalize-summary.json)，共核验 1,680 项仓库引用。检查了 608 个图节点与文件树的映射，并在 Chrome 实测包筛选、中文和 Windows 路径搜索、符号链接、树中定位、主图折叠与跨页跳转。抽查了 [主图首屏](review-6/main.png)、[SQLite 包跳转](review-6/jump.png) 和 [手机窄屏文件树](review-6/mobile.png)。

当前图源为 [candidate.json](candidate.json)。本次核验以 [review-6](review-6/coverage.json) 为准。根目录旧版的检查记录和早期截图保留供对照，修改前的 [原图](review-2/dsh-repo-tree.html) 与 [图源](review-2/candidate.json) 已备份。
