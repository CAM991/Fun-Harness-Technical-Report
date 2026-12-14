# Glossary

This glossary provides consistent English and Chinese terms for the documentation. Chinese labels are included when they appear on the public interface or help reviewers discuss the product.

| English term | Chinese term | Definition | Status |
| --- | --- | --- | --- |
| Fun Harness | — | A workspace-oriented agent that receives requests, creates isolated tickets, and returns results to the original source. | Verified |
| Workspace | 工作空间 | The project context in which requests are received and organized. | Inferred |
| Source | 来源 | A request entry point: GitHub, Feishu, or local conversation. | Verified |
| Request | 请求 | A requirement submitted through an allowed source. | Inferred |
| Ticket | 工单 | The isolated unit of work with its own session, directory, context, and inputs. | Verified |
| Session | 会话 | The conversational and execution context associated with a ticket. | Verified |
| Directory | 目录 | The isolated filesystem working area associated with a ticket. | Verified |
| Policy | 策略 | Rules that determine who may initiate work and what actions are allowed. | Verified |
| Proactive work | 主动工作 | Work proposed without a direct request; recorded by default and executed only after review. | Verified |
| Attention model | 注意力模型 | The communication pattern of confirming once, staying quiet during work, and reporting results, decisions, or blockers. | Verified |
| Acknowledgment | 已接单 | The initial confirmation that Fun Harness has accepted a request and indicates what it will do. | Verified label |
| Report | 汇报 | The result returned after work reaches a reviewable state. | Verified label |
| Delivery | 交付 | Returning a result to the original request location. | Verified |
| Causal line | 因果线 | A visual connection between related messages. | Verified |
| Embedded session card | 嵌入式会话卡片 | An expandable card exposing session details inside the current conversation. | Inferred English label |
| Execution view | 执行 | The session-card view that shows inspectable execution steps. | Verified label |
| Trace view | 轨迹 | A session-card view for inspecting the work trajectory. | Verified label |
| Context view | 上下文 | A session-card view for inspecting the ticket's context. | Verified label |
| Formation/team view | 编队 | A session-card view named on the public site; detailed behavior is not documented. | To validate |
| Running | 运行中 | The session is executing. | Verified |
| Unread report | 未读报告 | A result is available and has not been opened. | Verified |
| Waiting for user | 等待你 / 等待用户 | The session needs a decision or input. | Verified |
| Idle | 空闲 | No active work is indicated. | Verified |
| Local-first | 本地优先 | The public site's positioning that data stays on the device; technical scope requires validation. | Verified phrase; meaning to validate |
| Reviewable | 可评审 | Complete enough for a human to inspect and decide. | Inferred |

## Usage rules

1. Use **ticket** for the unit of work and **task** only when referring to the user's intended outcome.
2. Use **session** for conversation and execution context; use **directory** for filesystem location.
3. Use **proactive work** rather than **automatic work** when approval is still required.
4. Use **report** for the returned result in the interface; use **deliverable** when discussing what a task must produce.
5. Preserve the public label **编队** until its official English name is confirmed.
6. Do not translate “local-first” into “offline” or “no network access.”

## Related pages

- [Core concepts](02-core-concepts.md)
- [Interface guide](05-interface-guide.md)
- [Sources and version notes](10-sources-and-version-notes.md)
