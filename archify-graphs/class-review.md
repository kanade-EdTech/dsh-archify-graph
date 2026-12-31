# DeepSeek Harness 类图审查

[项目类图与源码索引](class-index.html) · [Agent 与工具](class-dsh-core-20261229-173000/index.html) · [会话与存储](class-dsh-session-20261229-173000/index.html) · [模型与执行环境](class-dsh-capabilities-20261229-173000/index.html)

对照提交 `a27af8b2726eccfcbdbffc1c79b5100248bb81bc`。原有三张图保留原来的文件名，各目录的 `original/` 保存修订前的 HTML、JSON 和检查记录。三个总览各配有专题图。图中的类型可重复出现，点击节点或连线可查看引用。

## 会影响实现判断的修订

| 主题 | 源码行为 | 依据 |
| --- | --- | --- |
| 工厂与所有权 | 注册表把三种启动请求交给工厂。默认工厂是 AgentLoop 提供的对象。启动调用方取得 AgentHandle，查询活跃实例只得到 Agent。会话持有写数据引用，默认驱动负责关闭。 | [注册表](../packages/core/agent/src/index.ts#L338) · [启动与释放](../packages/core/agent-loop/src/index.ts#L248) |
| 实例与输入 | ReactLoopAgent 在第 111 行声明实现 Agent。followup 和 steer 会请求唤醒，inject 只入队。远程输入接收确认与 Web 增量订阅分开。 | [驱动](../packages/core/agent-loop/src/agent.ts#L111) · [命令](../packages/api/session-controller/src/commands.ts#L395) · [订阅](../packages/api/session-controller/src/web/controller.ts#L35) |
| 步骤与请求 | 同一步保留工具声明与模型选择，每次请求重新准备并刷新上下文。已准备的调用只能分派一次。准备报告 NO_ADAPTER 时可改走运行时流入口。 | [请求循环](../packages/core/agent-loop/src/agent.ts#L434) · [适配器绑定](../packages/llm/llm/src/index.ts#L963) |
| 工具 | 根注册表决定当前可见定义。带 ToolStep 时再次比较定义对象身份。只有预检返回 ask 才申请通用审批。达到输出令牌上限时，驱动跳过工具批次。 | [身份检查](../packages/core/tools/src/index.ts#L553) · [预检](../packages/core/tools/src/pipeline.ts#L305) · [退出条件](../packages/core/agent-loop/src/agent.ts#L588) |
| 会话接口 | Session 和 SessionStore 各有同名接口与实现。单条 append 的额外参数取决于事件类型，批量重载接收输入数组。SessionStore.flush 等待监听器，成功值表示是否有监听器。 | [追加重载](../packages/core/session/src/session.ts#L131) · [存储服务](../packages/core/session-store/src/index.ts#L767) |
| 投影 | 数据层先按事件推进状态，单个键折叠失败只影响该会话的该键。投影服务在批次末检查视图变化。 | [状态推进](../packages/core/session-data/src/state.ts#L218) · [视图发布](../packages/session/session-projection/src/index.ts#L653) |
| 打开和修复 | 只读数据在内存补齐中断回合，写打开还会将补齐事件交给句柄。JSONL 写打开记录残尾信息，非空追加时执行截断与必要的重写。 | [数据加载](../packages/session/session-data-persisted/src/index.ts#L69) · [实际写入](../packages/session/session-persistence-jsonl/src/storage.ts#L324) |
| 两种存储 | 基础配置装配 JSONL。其读打开不发布新代。可选的 SQLite 会话后端首次读取旧会话时也可能导入 JSONL，独立于搜索索引。 | [基础配置](../packages/bundle/base/cordis.patch.yml#L154) · [代际选择](../packages/session/session-persistence-jsonl/src/index.ts#L566) · [旧会话导入](../packages/session/session-persistence-sqlite/src/migration.ts#L39) |
| 文件与进程 | writeText 与 editText 分别返回 FsWriteOutcome 与 FsEditOutcome 的 Promise。resolveExecutable 返回 `Promise<string>`。本地、SSH 进程和沙箱分别实现对应抽象，文件服务不能替代另外两项。 | [文件接口](../packages/fs/fs/src/index.ts#L294) · [进程接口](../packages/subprocess/subprocess/src/index.ts#L140) · [SSH 进程](../packages/ssh/subprocess-ssh/src/index.ts#L229) |
| 平台选择 | 基础配置在 Windows 启用 PowerShell 沙箱实现，在其他平台启用 Bash 沙箱实现。完全访问模式跳过命令包装。 | [平台配置](../packages/bundle/base/cordis.patch.yml#L289) · [PowerShell](../packages/shell/pwsh-sandbox/src/index.ts#L89) · [Bash](../packages/shell/bash-sandbox/src/index.ts#L89) |

## 覆盖范围与读法

17 张图合计覆盖 89 个不同的类、抽象类或接口。图中选取与协作相关的成员，跨图保留旧图各类型及其原有成员名。实线空心三角指向基类或父接口，虚线空心三角指向实现的接口。实心菱形位于组合的整体一端，空心菱形表示聚合。依赖线表示调用或使用，不能据此判断执行顺序。

索引单独列出 1,283 处 TypeScript 类声明、6,870 处接口声明和 36 处 Python 类声明。同一接口的模块扩充按文件计数。索引范围是 Git 跟踪的 `packages/<组>/<包>/src` 和 `apps/<应用>/src` 中的 TypeScript 源文件，以及 `python/<包>/src` 中的 Python 文件。它保留直接声明的成员与显式继承信息，不展开推断类型、动态注册、匿名类或继承所得成员。图外声明没有逐项人工审查调用关系。

源码引用与交互页面均在本地检查。浏览器检查覆盖图表展示，未运行应用端到端测试。总图的编辑文件为各目录下的 `candidate.json`，专题图使用主题名命名的 JSON。[检查清单](class-checks.json)列出每张图对应的源文件、成功记录和截图索引，`review-*` 目录保留布局调整和浏览器检查过程。
