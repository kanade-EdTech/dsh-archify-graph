# DeepSeek Harness 架构图审查记录

[系统总览](dsh-architecture.html) · [应用接入](dsh-access.html) · [单轮执行](dsh-turn.html) · [工具与审批](dsh-tools.html) · [会话存储](dsh-storage.html) · [原图](original/dsh-architecture.html)

审查范围是原图覆盖的应用入口、Cordis 插件装配、Agent 执行、工具调用和会话数据。总览以基础配置为例，详图注明应用覆盖项和可选实现。节点与箭头的引用固定在各图 JSON 的 `meta.repository.revision`。下表链接指向工作区中的对应实现。

## 影响运行行为判断的修订

| 原图容易造成的误解 | 核实后的行为 | 直接依据 |
| --- | --- | --- |
| 模型可见就已写入磁盘 | 先提交内存事件，再通知观察者。活动写入器批量保存，后台失败保留批次。需要确认写入的调用方等待刷新成功。 | [提交与刷新](../../packages/core/session-store/src/index.ts)、[写入队列](../../packages/session/session-persistence-jsonl/src/storage.ts) |
| 每次工具调用都经历人工审批、执行和后处理 | 预检返回 `ask` 时才进入通用审批服务。策略拒绝跳过工具体，参数无效等最终结果还会跳过后处理。具体工具可以另行申请权限。 | [工具管道](../../packages/core/tools/src/pipeline.ts)、[Bash 权限申请](../../packages/shell/tool-bash/src/index.ts) |
| 请求失败会回滚整个步骤，取消一律写入尝试记录 | 准备期间取消不提交本步候选输入。流中断时可以保留标记为 `interrupted` 的助手消息。已完成的失败尝试可留在日志中，不进入模型历史。 | [步骤与请求](../../packages/core/agent-loop/src/agent.ts)、[流结算](../../packages/core/agent-loop/src/assistant-stream.ts) |
| Desktop 使用 Node IPC 调用业务控制器 | IPC 负责启动凭证、就绪与退出等信号。桌面主进程加载本地页面并为访问专属 Host 的 HTTP 与 WebSocket 请求附加凭证。 | [桌面进程与凭证](../../apps/desktop/README.md)、[浏览器连接](../../packages/client/connection/README.md) |
| 所有入口都经 Web 网关或 sdk 配置 | SDK 默认使用 sdk，ACP 使用独立配置，Headless 直接驱动 Agent。可选 Webhook 和 IM 插件分别创建或恢复会话。 | [模板](../../packages/util/official-bundles/src/bundles.ts)、[Headless](../../packages/bundle/headless/src/index.ts)、[Webhook](../../packages/experimental/webhook/src/session.ts)、[IM](../../packages/experimental/im/src/hosting.ts) |
| 网关统一完成所有认证 | WebServer 与 Connection 先检查来源和身份。Typert 验证参数，并在解析目标服务前对非 owner 执行资源授权。 | [连接准入](../../packages/client/connection/README.md)、[网关分派](../../packages/api/gateway/src/index.ts) |
| 切换文件和进程服务就能迁移所有执行场景 | POSIX SSH 需要配套的文件、进程、沙箱服务和远端辅助程序。Web 工作区视图需要单独适配。Bash 绑定独立执行主机时走另一条路径，不提供 PTY。 | [SSH 部署范围](../../docs/subsystems/ssh.md)、[执行主机](../../packages/shell/tool-bash/README.md) |

## 补齐的读取与返回路径

| 读图问题 | 核实后的行为 | 直接依据 |
| --- | --- | --- |
| 哪层配置生效？ | 按 Bundle、Profile、主目录、命令行补丁的顺序应用。后层替换目标行的完整配置。服务就绪情况决定插件激活时机。 | [启动参数](../../apps/cli/reference/README.md)、[基础配置](../../packages/bundle/base/cordis.patch.yml) |
| 输入已接收，为什么还没看到回复？ | 提交确认与输出订阅分开。会话订阅先绑定监听器，再发送快照和增量。客户端显式请求实时助手帧。 | [提示接收](../../packages/api/session-controller/src/commands.ts)、[订阅端](../../packages/api/session-controller/src/web/controller.ts)、[客户端](../../packages/api/session-controller/src/client/transport.ts) |
| 下一次模型调用是重试还是新步骤？ | 同步骤重试保留模型与工具快照。工具批次未结束本轮或出现新输入时，下一步重新认领和装配。首步被拒绝或输入为空时可以零步结束。 | [主循环](../../packages/core/agent-loop/src/agent.ts)、[批次提交](../../packages/core/tools/src/batch.ts) |
| 并行工具按什么顺序进入上下文？ | 调度器允许部分工具重叠执行，按模型调用顺序提交结果。失败步骤会尝试补齐缺失的结果。 | [批次调度器](../../packages/core/tools/src/batch.ts)、[步骤异常处理](../../packages/core/agent-loop/src/agent.ts) |
| SQLite 与 JSONL 各保存什么？ | 基础配置以 JSONL 保存会话，独立 SQLite 搜索库可以重建。Web 开启搜索预热，精确查询组件的自带索引仍关闭。附件字节另存。 | [基础配置](../../packages/bundle/base/cordis.patch.yml)、[Web 覆盖项](../../packages/bundle/web-app/cordis.patch.yml)、[搜索数据源](../../packages/session-search/session-search-sqlite/src/source-persistence.ts) |
| 查看旧会话会改动文件吗？ | 选择最高规范代。只读打开在内存转换，写打开才验证并发布最终新代，保留旧代。遇到过新版本拒绝打开。分叉先排空父写入器。 | [代选择与发布](../../packages/session/session-persistence-jsonl/src/index.ts)、[打开与补齐](../../packages/session/session-data-persisted/src/index.ts)、[格式版本](../../docs/session-format-status.md) |

## 使用范围

总览保留原有四列布局，独立详图展开有条件的调用和返回。箭头表示标注的装配、调用或数据传递，不能据此推断每个组件都是独立进程。技能、LSP、网页检索、浏览器与计算机操作等扩展按服务归类，完整目录见[工作区包分组](../../packages/README.md)。

原始 HTML 和 JSON 位于 `original/`。分发交互图时请将顶层五个 HTML 保存在同一目录。审查依据是源码和配置，浏览器检查覆盖图表展示，不代表在每种运行环境执行过端到端测试。
