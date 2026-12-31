# Agent 轮次生命周期核对记录

[单轮主图](dsh-lifecycle.html) · [驱动与换轮](dsh-driver.html) · [恢复与分叉](dsh-tail.html) · [原图备份](original/dsh-lifecycle.html)

依据版本 `a27af8b2726eccfcbdbffc1c79b5100248bb81bc`。主图的双框对应当前执行循环写入 `turn/end` 的五种原因。轮次之外的驱动状态和历史日志处理分别见两张分图。图中阶段按执行行为划分，公开的 Agent 状态只有 `idle` 和 `running`。点击主图的「开启一轮」和「确认轮次结果」可进入分图。

## 关键修正

| 场景 | 实际行为 | 依据 |
| --- | --- | --- |
| 唤醒与取件 | `inject` 只入队。取消后新发的唤醒输入改排下一轮。每步先取全部步队列，首步再取至多一条轮队列。 | [发送与唤醒](../../packages/core/agent-loop/src/agent.ts#L168-L204) · [认领顺序](../../packages/core/agent-loop/src/inbox.ts#L195-L207) |
| 不开步 | 拒绝优先，任一步均可记 `blocked`。空首步记 `completed` 并退出。空续步若已有停轮原因就保留它，否则仍能发请求。 | [裁决顺序](../../packages/core/agent-loop/src/agent.ts#L335-L355) · [拒绝后保留其他排队消息](../../packages/core/agent-loop/tests/interception.spec.ts#L503-L540) |
| 步内重试 | 重新准备请求并刷新运行上下文，普通输入只写一次。失败结尾先记尝试，再询问钩子。重发准备抛错或取消均不重发。 | [请求准备](../../packages/core/agent-loop/src/agent.ts#L434-L474) · [尝试结算](../../packages/core/agent-loop/src/agent.ts#L489-L569) · [回调用例](../../packages/core/agent-loop/tests/request-finish.spec.ts#L296-L340) |
| 审批或批次取消 | 获准后仍检查守卫。拒绝或审批不可用可产生单项错误。整批取消时等待在途调用并补记跳过项。只有步骤执行抛错才进入步骤异常补记。 | [审批](../../packages/core/tools/src/pipeline.ts#L305-L347) · [调度](../../packages/core/tools/src/batch.ts#L181-L225) · [步骤清理](../../packages/core/agent-loop/src/agent.ts#L355-L381) |
| 续步与停轮 | 有结束原因且步队列为空才调用停轮钩子，之后复查。采纳的 `max-tokens` 先于工具派发，后续正常步骤保留该原因。 | [判断次序](../../packages/core/agent-loop/src/agent.ts#L578-L607) · [复查队列](../../packages/core/agent-loop/src/agent.ts#L359-L388) · [上限后续步](../../packages/core/agent-loop/tests/loop.spec.ts#L1478-L1505) |
| 取消与失败 | 以本轮信号区分 `aborted` 和 `error`。模型报告 aborted 且未重试、本地信号未取消时仍是 error。取消时保存的助手消息可带 interrupted 标志，与补记的轮次原因分开。 | [异常分类](../../packages/core/agent-loop/src/agent.ts#L390-L418) · [流结算](../../packages/core/agent-loop/src/agent.ts#L512-L568) · [可保留内容](../../packages/llm/llm/src/assembler.ts#L162-L179) |
| 认领归还 | 仅异常退出时归还尚未开步且未被清除的认领。开步后即使请求准备失败，输入也不会再次入队。 | [归还](../../packages/core/agent-loop/src/inbox.ts#L158-L180) · [开步前后用例](../../packages/core/agent-loop/tests/inbox-settlement.spec.ts#L111-L140) |
| 换轮 | 只有正常走到关轮后的待办检查，才可能在同一驱动内重置步号并换轮。提前退出与延迟唤醒分别处理。边界写入失败时报告错误，不能假定结束事件已存入。 | [驱动退出](../../packages/core/agent-loop/src/agent.ts#L276-L288) · [换轮](../../packages/core/agent-loop/src/agent.ts#L412-L425) · [结束事件失败用例](../../packages/core/agent-loop/tests/coverage-edges.spec.ts#L416-L440) |
| 未闭合日志 | 依次补齐未答工具结果、仍开放的步骤和轮次。可写恢复保存 interrupted，冷读仅合成。分叉在子会话补记 forked，父会话保持不变。 | [补记顺序](../../packages/core/session/src/repair.ts#L53-L97) · [读写区别](../../packages/session/session-data-persisted/src/index.ts#L69-L119) · [分叉种子](../../packages/core/session/src/fork.ts#L21-L30) · [恢复用例](../../packages/core/agent-loop/tests/resume.spec.ts#L636-L674) |

## 检查范围

[主图](review-20261230/dsh-lifecycle.finalize-summary.json)、[驱动图](review-20261230/dsh-driver.finalize-summary.json)和[日志图](review-20261230/dsh-tail.finalize-summary.json)的检查记录与截图保存在 `review-20261230`。验证覆盖源码引用、HTML、浏览器布局、图中节点可达性、终态和分图链接。行为依据来自源码和测试用例的静态审阅，未运行项目测试或调用实际模型。
