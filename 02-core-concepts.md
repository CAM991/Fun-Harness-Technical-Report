# Core concepts

This page defines the terms used throughout the documentation. Where the public site does not provide a formal definition, the entry is marked as an operational explanation.

## Concept map

| Term | Meaning in this documentation | Status |
| --- | --- | --- |
| Workspace | The project context in which Fun Harness receives and organizes requests. | Inferred |
| Source | A place where a request can originate: GitHub, Feishu, or local conversation. | Verified |
| Request | A user-initiated requirement delivered through an allowed source. | Inferred |
| Ticket | The unit of work created from a request, with its own session, directory, context, and inputs. | Verified |
| Session | The conversation and execution context associated with a ticket. | Verified |
| Directory | The isolated working location associated with a ticket. | Verified |
| Policy | Team-written rules that determine who may initiate work and what actions are allowed. | Verified |
| Proactive work | Work that Fun Harness proposes without a direct request; by default it is recorded but not executed until reviewed. | Verified |
| Attention model | The communication rule that Fun Harness confirms once, stays quiet during work, and appears for results, decisions, or blockers. | Verified |
| Delivery | Returning a result to the request's original location, such as a pull request, comment, or message. | Verified |
| Causal line | A visual connection between related messages in a conversation. | Verified |
| Embedded session card | An expandable card that exposes a session's conversation, trace, context, execution, and other views without leaving the current conversation. | Verified |

## Workspace

A workspace is the boundary around a body of work. The public site says that Fun Harness works for a workspace and that multiple projects can proceed within it.

For task writing, treat the workspace as the first piece of context a reader needs. A useful request identifies:

- the repository, project, or local working area;
- the desired outcome;
- the constraints that must not be violated;
- the evidence that will show the task is complete.

The public site does not define whether a workspace maps one-to-one to a repository, folder, or organization. **To validate.**

## Source

A source is where a request enters the system. The public site lists three sources:

- GitHub issue;
- GitHub pull request comment;
- Feishu message;
- local conversation.

GitHub issue and pull request comment are grouped under GitHub in the site's source label.

A source matters because it also determines where the result is returned. Documentation should tell the reader where to look after the work finishes.

## Ticket

A ticket is the main unit of isolation and traceability. The public site states that each ticket has:

- an independent session;
- an independent directory;
- its own context;
- its own inputs.

Do not describe tickets as sharing one long conversation. The documented model is the opposite: each ticket can run for a long time without interrupting other work.

## Session and directory

These are related but not interchangeable:

- **Session** refers to the conversational and execution context.
- **Directory** refers to the filesystem working area.

A task can require both. For example, a code change needs a directory, while a question or decision may need only a session.

The public site does not document how directories are named, where they are stored, or how they are cleaned up. **To validate.**

## Policy

Policy is the permission layer. It answers two questions:

1. Who is allowed to initiate work?
2. What is the agent allowed to do?

The public site states that Fun Harness accepts only requests directly addressed to it from allowed people. It also states that proactive work is recorded by default and executed only after review.

A policy should therefore distinguish:

- allowed initiators;
- allowed sources;
- read-only actions;
- editable files or systems;
- actions that require explicit approval;
- actions that are forbidden;
- stop conditions.

See [Policy and approval](06-policy-and-approval.md) for an illustrative policy template.

## Proactive work

Proactive work is a proposal generated without a direct user request.

The documented default is:

1. Fun Harness records what it would do.
2. A human reviews the proposal.
3. Execution is enabled only after approval.

This is not the same as unrestricted autonomous execution. Documentation should not describe proactive work as “always on” unless the current product and policy have been validated.

## Attention model

Fun Harness uses an attention-aware communication pattern:

- confirm once and explain what will be done;
- remain quiet during execution;
- appear when there is a result;
- appear when a decision is needed;
- appear when work is blocked.

This model affects documentation style. A task guide should not promise a continuous stream of progress messages. It should tell the reader where to inspect progress when needed.

## Delivery

Delivery means returning the result to the original request location. Examples include:

- a pull request;
- a comment on a request;
- a message in the source conversation;
- a local report.

The public site does not define a universal delivery format. Each task should state its expected deliverable.

## Causal line

A causal line is a visual link between related messages. The public site describes lines that connect:

- a question to its answer;
- an acknowledgment (“已接单”) to the report that closes it;
- a report to the acknowledgments it covers.

The line appears on hover or click and can be pinned by clicking a message. It uses the session's color hue.

Document causal lines as a navigation and traceability aid, not as a separate messaging channel.

## Embedded session card

The embedded session card expands inside the current conversation. The public site says it can contain:

- conversation;
- trace;
- context;
- execution;
- formation/team view (“编队”).

The card opens from the avatar or status pill beside a message. It closes with the close button, the Escape key, or by clicking the message again. Double-clicking a sidebar avatar opens the same card.

The public site does not define the “编队” view in detail. **To validate.**

## Related pages

- [Product overview](01-product-overview.md)
- [Workflow](04-workflow.md)
- [Interface guide](05-interface-guide.md)
- [Glossary](09-glossary.md)
