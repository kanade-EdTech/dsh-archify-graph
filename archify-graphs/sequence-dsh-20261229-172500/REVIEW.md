# Agent 工作流与时序图核对记录

[工作流总图](../workflow-dsh-20261229-171906/dsh-workflow.html) · [时序总图](dsh-sequence.html) · [原始时序图](original/dsh-sequence.html)

核对版本为 `a27af8b2726eccfcbdbffc1c79b5100248bb81bc`。范围从单个 Agent 接收输入到驱动退出，包括异常恢复。箭头纵向位置表示先后顺序，互斥路径按条件选读。主图把收件箱操作归入驱动，插件内部的网络请求和存储后端的物理写盘时刻不在图中。

## 分图对应关系

| 要核对的问题 | 工作流 | 时序图 | 主图入口 |
| --- | --- | --- | --- |
| 什么情况下开步、换轮或回到空闲？ | [回合](../workflow-dsh-20261229-171906/dsh-turn.html) | [收件箱与换轮](dsh-turn.html) | 调用方与订阅者 |
| 哪一次输出会进入后续模型请求？ | [请求](../workflow-dsh-20261229-171906/dsh-request.html) | [请求与流结算](dsh-attempt.html) | 模型服务 |
| 拒绝、并发与提交分别发生在何时？ | [工具](../workflow-dsh-20261229-171906/dsh-tools.html) | [审批与调度](dsh-batch.html) | 工具批次 |
| 哪些消息能归还，哪些结果要补记？ | [回合](../workflow-dsh-20261229-171906/dsh-turn.html)和[工具](../workflow-dsh-20261229-171906/dsh-tools.html)的异常分支 | [取消与恢复](dsh-recovery.html) | 回合驱动 |

## 关键判定

| 场景 | 核对结论 | 源码位置 |
| --- | --- | --- |
| 空闲时注入消息 | `inject` 只入队。`steer` 和 `followup` 请求唤醒。活动已取消时，带唤醒的新消息改排下一轮。 | [agent.ts 168–192](../../packages/core/agent-loop/src/agent.ts#L168-L192) |
| 认领输入 | 每步取全部 `next-step`，首步再取至多一条 `next-turn`。队列没有实际变化时不追加变更事件。 | [inbox.ts 201–206](../../packages/core/agent-loop/src/inbox.ts#L201-L206)、[299–315](../../packages/core/agent-loop/src/inbox.ts#L299-L315) |
| 拒绝或空输入 | 拒绝记 `blocked`，空首步记 `completed`，两者都退出驱动。续步已有结束原因且审查后为空时直接正常关轮。仍需模型答复时，空输入也可开步。 | [agent.ts 335–354](../../packages/core/agent-loop/src/agent.ts#L335-L354) |
| 同一步重试 | 重新解析配置并刷新运行上下文，复用模型选择、提示词组装结果和工具快照。普通输入只在首试写入，请求头按需记录。 | [agent.ts 434–466](../../packages/core/agent-loop/src/agent.ts#L434-L466)、[675–727](../../packages/core/agent-loop/src/agent.ts#L675-L727) |
| 流报告失败 | `error` 或 `aborted` 先写 `assistant/attempt` 再询问监听器。默认动作是 `undefined`。其他终态要求重试时先补记尝试，再等待可选的 `beforeResend`。 | [agent.ts 488–511](../../packages/core/agent-loop/src/agent.ts#L488-L511)、[554–588](../../packages/core/agent-loop/src/agent.ts#L554-L588) |
| 本地取消或迭代抛错 | 未启动或已结算的流不补写。已启动且未结算时，取消可保留非空白文本与推理，剔除工具块。没有可保留内容或非取消异常则记尝试。 | [agent.ts 512–552](../../packages/core/agent-loop/src/agent.ts#L512-L552)、[assembler.ts 162–178](../../packages/llm/llm/src/assembler.ts#L162-L178) |
| 实时结束帧 | 日志追加成功后才发送带事件序号的 `committed` 结束帧。追加失败时发送 `abandoned`。 | [assistant-stream.ts 74–109](../../packages/core/agent-loop/src/assistant-stream.ts#L74-L109) |
| 调用被拒绝 | `tool/call` 先于策略。只有 `ask` 需要审批，获准后仍须通过守卫。拒绝可产生待复核的单项错误，直接生成的 `final-result` 跳过复核。 | [batch.ts 149–174](../../packages/core/tools/src/batch.ts#L149-L174)、[pipeline.ts 305–347](../../packages/core/tools/src/pipeline.ts#L305-L347) |
| 工具返回顺序 | 允许重叠的是并发安全的执行阶段。调度器按模型顺序提交连续就绪的结果。先通知 `tools/result` 观察者，再写 `tool/result`。 | [batch.ts 133–144](../../packages/core/tools/src/batch.ts#L133-L144)、[pipeline.ts 504–549](../../packages/core/tools/src/pipeline.ts#L504-L549) |
| 批次取消或调度失败 | 取消时等待在途调用并给未启动项补记调用和结果。调度失败保留已提交的上下文，由步骤尝试补齐未答结果，再关闭步骤。 | [batch.ts 198–225](../../packages/core/tools/src/batch.ts#L198-L225)、[agent.ts 594–608](../../packages/core/agent-loop/src/agent.ts#L594-L608)、[366–380](../../packages/core/agent-loop/src/agent.ts#L366-L380) |
| 归还认领 | 仅归还尚未开步且未被清除的认领，去重后放回下一轮队首。`step/start` 已结清的消息不会因请求准备失败而重排。 | [inbox.ts 103–118](../../packages/core/agent-loop/src/inbox.ts#L103-L118)、[158–180](../../packages/core/agent-loop/src/inbox.ts#L158-L180) |
| 步末与轮末 | 有结束原因且步队列为空才串行通知停止监听器，之后复查。已有 `max-tokens` 不会被后续正常完成覆盖。正常关轮后仍有待办则保持运行，直接开新轮。 | [agent.ts 359–388](../../packages/core/agent-loop/src/agent.ts#L359-L388)、[412–425](../../packages/core/agent-loop/src/agent.ts#L412-L425) |

## 验证范围

五张时序图的源码引用、生成文件和浏览器布局均已检查。[主图](sequence-review-5/dsh-sequence.finalize-summary.json)、[工具](sequence-review-5/dsh-batch.finalize-summary.json)、[回合](sequence-review-4/dsh-turn.finalize-summary.json)、[请求](sequence-review-4/dsh-attempt.finalize-summary.json)和[恢复](sequence-review-4/dsh-recovery.finalize-summary.json)各有验证记录。明暗主题各检查 1440×900 和 2048×1320 两种视口。行为结论来自固定版本的源码与测试用例审阅，未执行仓库测试或调用真实模型。
