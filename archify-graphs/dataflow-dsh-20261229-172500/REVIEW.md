# DeepSeek Harness 数据流核对记录

[打开数据流总览](dsh-dataflow.html) · [编辑总图](candidate.json) · [检查清单](checks.json)

核对版本为 `a27af8b2726eccfcbdbffc1c79b5100248bb81bc`。本组图沿一次 Agent 任务追踪输入、请求、模型回复、工具、会话存储和客户端消费。箭头表示数据传递，读写同一会话时会形成回路。执行先后可对照[时序图](../sequence-dsh-20261229-172500/dsh-sequence.html)。

## 如何阅读

从总图点击节点进入专题。要看子代理，打开[工具执行](tools.html)中的“执行工具”。要看可选日志上传，打开[DeepSeek 接口](transport.html)中的“请求扩展”。专题页可返回总图。总图三处交叉均无数据合并，灰线把工具附加上下文送回收件箱，绿色回线把调用与结果送回会话日志。

| 图与阅读问题 | 节点 | 数据流 | 依据 | 图源 | 当前检查 | 截图 |
| --- | ---: | ---: | ---: | --- | --- | --- |
| [DeepSeek Harness 数据流总览](dsh-dataflow.html) | 15 | 23 | 93 | [JSON](candidate.json) | [记录](review-04/dsh-dataflow.finalize-summary.json) | [预览](visual-04/dsh-dataflow.visual-check.html) |
| [用户输入如何进入 Agent](entry.html) | 14 | 13 | 58 | [JSON](entry.json) | [记录](review-02/entry.finalize-summary.json) | [预览](visual-02/entry.visual-check.html) |
| [输入队列与步前决策](inbox.html) | 10 | 11 | 39 | [JSON](inbox.json) | [记录](review-02/inbox.finalize-summary.json) | [预览](visual-02/inbox.visual-check.html) |
| [每次请求如何从会话生成](request.html) | 12 | 17 | 49 | [JSON](request.json) | [记录](review-02/request.finalize-summary.json) | [预览](visual-02/request.visual-check.html) |
| [从事件日志到模型可见历史](history.html) | 12 | 15 | 52 | [JSON](history.json) | [记录](review-02/history.finalize-summary.json) | [预览](visual-02/history.visual-check.html) |
| [流式回复、取消与重试](attempt.html) | 11 | 14 | 50 | [JSON](attempt.json) | [记录](review-02/attempt.finalize-summary.json) | [预览](visual-02/attempt.visual-check.html) |
| [DeepSeek 请求与响应数据流](transport.html) | 13 | 17 | 60 | [JSON](transport.json) | [记录](review-02/transport.finalize-summary.json) | [预览](visual-02/transport.visual-check.html) |
| [可选会话日志如何随请求发送](upload.html) | 12 | 15 | 49 | [JSON](upload.json) | [记录](review-02/upload.finalize-summary.json) | [预览](visual-02/upload.visual-check.html) |
| [工具调用、审批与结果补齐](tools.html) | 11 | 17 | 58 | [JSON](tools.json) | [记录](review-03/tools.finalize-summary.json) | [预览](visual-03/tools.visual-check.html) |
| [工具结果的溢出、回退与回读](spill.html) | 12 | 15 | 59 | [JSON](spill.json) | [记录](review-02/spill.finalize-summary.json) | [预览](visual-02/spill.visual-check.html) |
| [子代理从接收任务到回传结果](delegation.html) | 12 | 14 | 55 | [JSON](delegation.json) | [记录](review-03/delegation.finalize-summary.json) | [预览](visual-03/delegation.visual-check.html) |
| [Session 事件怎样写入磁盘](storage.html) | 11 | 13 | 59 | [JSON](storage.json) | [记录](review-02/storage.finalize-summary.json) | [预览](visual-02/storage.visual-check.html) |
| [Session 打开、恢复与派生](recovery.html) | 10 | 14 | 58 | [JSON](recovery.json) | [记录](review-02/recovery.finalize-summary.json) | [预览](visual-02/recovery.visual-check.html) |
| [Web 与桌面端如何重建会话](follow.html) | 12 | 13 | 67 | [JSON](follow.json) | [记录](review-02/follow.finalize-summary.json) | [预览](visual-02/follow.visual-check.html) |
| [命令行与 SDK 怎样返回结果](results.html) | 13 | 14 | 59 | [JSON](results.json) | [记录](review-03/results.finalize-summary.json) | [预览](visual-03/results.visual-check.html) |

## 原图修正与补充

| 核对项 | 结论 | 源码 |
| --- | --- | --- |
| 入口调用 | 旧图将用户活动通知当作消息入口。Web 通过附件校验、去重和实例核对后调用 `steer` 或 `followup`。SDK 普通提示返回消息编号。 | [commands.ts 381–408](../../packages/api/session-controller/src/commands.ts#L381-L408) · [server.ts 371–382](../../packages/sdk/server/src/server.ts#L371-L382) |
| 入队与认领 | 队列由 `agent/inbox/spliced` 事件投影而来。先取全部 `next-step`，轮首再取至多一条 `next-turn`。`inject` 只排队。 | [inbox.ts 201–206](../../packages/core/agent-loop/src/inbox.ts#L201-L206) · [agent.ts 168–192](../../packages/core/agent-loop/src/agent.ts#L168-L192) |
| 步前决策 | 领取输入后先确定模型、工具快照并组装提示，再交给 `agent/pre-step`。拒绝记 `blocked`，首步放行后为空记 `completed`。回合通过 `turn/end` 收尾。 | [agent.ts 295–316](../../packages/core/agent-loop/src/agent.ts#L295-L316) · [agent.ts 337–353](../../packages/core/agent-loop/src/agent.ts#L337-L353) |
| 历史回流 | 提交系统与用户消息，按需记录请求头、工具变更和请求上下文，然后读取当前消息序列与工具历史。重试沿用步内快照，重新派生历史。 | [agent.ts 437–466](../../packages/core/agent-loop/src/agent.ts#L437-L466) · [agent.ts 669–747](../../packages/core/agent-loop/src/agent.ts#L669-L747) |
| 历史与回放 | 有效消息序列支持追加、替换和插件投影。压缩记录与替换消息分别写入。历史派生可复用缓存，分叉另走会话数据服务。 | [index.ts 583–608](../../packages/core/session-store/src/index.ts#L583-L608) · [region.ts 749–769](../../packages/compaction/compaction-basic/src/region.ts#L749-L769) |
| 中断与重试 | 流返回 `error` 或 `aborted` 时先记尝试。流已启动且尚未结算时，本地取消可将非空白文本或推理写入中断消息，工具调用块会被排除。 | [agent.ts 489–544](../../packages/core/agent-loop/src/agent.ts#L489-L544) · [assembler.ts 169–179](../../packages/llm/llm/src/assembler.ts#L169-L179) |
| 工具结果 | `tool/call` 先于策略检查。常规 `tool/result` 由批次按序提交，步骤异常时循环只补缺项。额外上下文进入下一步队列。 | [batch.ts 238–264](../../packages/core/tools/src/batch.ts#L238-L264) · [agent.ts 590–607](../../packages/core/agent-loop/src/agent.ts#L590-L607) |
| 工具溢出 | 普通顶层工具在符合条件时保存格式化全文，模型可收到取回提示与可选预览。计价或保存失败时保留原内容。后续回读仍需工具检查。 | [index.ts 92–142](../../packages/spill/spill-policy/src/index.ts#L92-L142) · [index.ts 142–154](../../packages/spill/spill-local/src/index.ts#L142-L154) |
| 委托与反馈 | 委托工具启动成功先返回名称。完成通知另行检查父代理与投递模式，空闲时排下一轮，运行中请求引导，收尾时仅注入。 | [index.ts 332–350](../../packages/subagent/tool-subagent/src/index.ts#L332-L350) · [manager.ts 1346–1367](../../packages/subagent/subagent/src/manager.ts#L1346-L1367) |
| 实时帧与事件 | 实时帧带尝试编号和修订号。只有追加成功才发带事件序号的提交结束帧。Web 订阅先监听再取快照，分别切分历史事件和实时帧。 | [assistant-stream.ts 79–109](../../packages/core/agent-loop/src/assistant-stream.ts#L79-L109) · [controller.ts 32–76](../../packages/api/session-controller/src/web/controller.ts#L32-L76) |
| 写入与确认 | 会话追加先更新内存并通知监听器。有活动写句柄时，后端接收事件。启用检查点策略后，步前、相关模型流和顶层工具执行会等待刷新。 | [index.ts 481–494](../../packages/core/session-store/src/index.ts#L481-L494) · [index.ts 63–82](../../packages/session/session-checkpoint-policy/src/index.ts#L63-L82) |
| 恢复与导入 | JSONL 和 SQLite 各自处理旧数据。SQLite 初次只读打开旧 JSONL 也可能执行导入。中断尾部的补齐事件在写恢复时才追加至原会话。 | [migration.ts 65–80](../../packages/session/session-persistence-sqlite/src/migration.ts#L65-L80) · [index.ts 69–123](../../packages/session/session-data-persisted/src/index.ts#L69-L123) |
| 远端日志 | 扩展启用且通过目标域名、会话及排除规则检查时，可随请求发送预算内的连续事件前缀。响应成功后先尝试记录确认位置，再解析回复流。 | [index.ts 237–307](../../packages/session/session-log-deepseek/src/index.ts#L237-L307) · [adapter.ts 178–196](../../packages/llm/llm-deepseek/src/adapter.ts#L178-L196) |
| 最终文本 | headless 取本次任务最近一次非空文本。SDK 普通提示取最后一条助手消息中的文本块，可能返回空串。命令查询另核对完成通知。 | [index.ts 90–103](../../packages/bundle/headless/src/index.ts#L90-L103) · [api.ts 377–387](../../packages/sdk/client/src/api.ts#L377-L387) |

## 覆盖范围与验证

合计 15 张图、180 个节点、225 条数据流。跨图重复出现的角色分别计数。节点与箭头共引用 75 个源文件，865 次引用对应 622 个不同的文件行区间。检查覆盖源文件与行号、各图内部连通性、总图可达性、生成页面中的专题链接、检查记录和截图与当前文件的一致性。

这里展示 headless、Web、桌面端和两套 SDK 的主路径。网络传输以 DeepSeek Messages 适配器为例，溢出以普通顶层工具和本地存储为例。子代理展开本地启动和外部提供方的共同接口。其他模型适配器、外部提供方内部协议、PTC 子调用及每种可选插件的独立流程未逐一展开。图中可选分支取决于实际装载的服务和配置。

浏览器自动检查覆盖两种主题及 1440×900、2048×1320 两档视口。人工查看了总图的明暗截图和专题图的浅色截图。以上为静态源码与可视化产物核对，未运行真实模型请求或应用端到端测试。

表中的记录与对应 HTML 和图源摘要一致。目录根部原有的检查记录和 `visual-check/` 属于旧图，其他轮次的检查目录也保留供追溯。当前版本请按上表或检查清单查阅。
