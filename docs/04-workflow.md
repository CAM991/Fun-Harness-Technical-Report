# Workflow

## Purpose

This page explains how a request moves from arrival to delivery. It separates the verified public behavior from implementation details that the public site does not expose.

## End-to-end flow

```mermaid
flowchart TD
    A["Request arrives<br/>GitHub / Feishu / local conversation"] --> B{"Directly addressed to Fun Harness<br/>and sender allowed?"}
    B -->|No| X["No ticket starts"]
    B -->|Yes| C{"Policy allows the action?"}
    C -->|No| X
    C -->|Yes| D{"Direct request or proactive work?"}
    D -->|Direct request| E["Open ticket"]
    D -->|Proactive work| F["Record proposed work"]
    F --> G{"Human approves?"}
    G -->|No| X
    G -->|Yes| E
    E --> H["Create isolated session and directory"]
    H --> I["Load ticket context and inputs"]
    I --> J["Work until reviewable"]
    J --> K{"Human decision needed?"}
    K -->|Yes| L["Ask one clear question"]
    L --> M["Wait for decision"]
    M --> J
    K -->|No| N["Verify result"]
    N --> O{"Result passes?"}
    O -->|No| J
    O -->|Yes| P["Return result to original location"]
```

**Claim status:** Request sources, policy gating, ticket isolation, proactive review, single-question stopping, and return-to-origin delivery are verified. The exact ordering of verification and delivery is **inferred**.

## Stage 1: Request arrival

A request can arrive through:

- a GitHub issue;
- a pull request comment;
- a Feishu message;
- a local conversation.

The public site says Fun Harness accepts only requests that directly address it and come from allowed people.

### Documentation requirement

Every request example should show:

- where the request is made;
- who is allowed to make it;
- what information the request must contain;
- where the result will be returned.

## Stage 2: Policy judgment

Policy determines whether the request may start and what the agent may do.

The public site identifies two policy dimensions:

1. **Initiator:** who may start work.
2. **Action:** what work is allowed.

Proactive work has an additional rule: by default, Fun Harness records what it would do and waits for review before execution.

### Documentation requirement

Do not write “Fun Harness can do X” without stating the policy condition. Prefer:

> If policy allows read-only repository changes, Fun Harness can prepare a documentation update for review.

Avoid:

> Fun Harness can automatically change any repository.

## Stage 3: Ticket creation

Each ticket receives:

- an independent session;
- an independent directory;
- its own context;
- its own inputs.

This isolation allows multiple tickets to proceed without sharing one long conversation.

### Documentation requirement

Explain isolation in user terms:

> Each request becomes a separate ticket. You can inspect or continue one ticket without rewriting the context of another.

Do not claim that tickets share memory, files, or execution state unless that behavior has been verified.

## Stage 4: Execution

The ticket works in its own session and directory. The public interface exposes execution entries that can be filtered by type:

- files;
- commands;
- images;
- tools.

Fun Harness is designed to remain quiet during execution. It confirms once and reports when there is a result, a decision, or a blocker.

### Documentation requirement

Tell readers where to inspect progress instead of promising continuous chat updates.

## Stage 5: Decision points

When work requires human direction, Fun Harness should stop with one clear question.

A good decision question has:

- one decision target;
- enough context to answer;
- a visible consequence for each option;
- no hidden bundle of unrelated decisions.

Example:

> Should the new Quick Start target first-time users only, or also include administrator setup? I will use the answer to set the page's audience and prerequisites.

This example is author-created.

### Anti-pattern

Avoid questions such as:

> What should I do?

or

> Please review everything and tell me all the changes you want.

These do not identify a single decision and shift unnecessary work back to the user.

## Stage 6: Reviewable output

The public philosophy says local changes should continue until they are reviewable. When design direction is needed, the agent should stop rather than turn an unresolved decision into a fact.

“Reviewable” should be defined per task. Examples:

| Task type | Reviewable output |
| --- | --- |
| Code change | A diff plus tests or reproduction evidence |
| Documentation change | A draft plus source links and open questions |
| Investigation | Findings, evidence, and a recommended next step |
| External communication | A proposed message that has not been sent |

These examples are **inferred** and should be adapted to the team's policy.

## Stage 7: Delivery

The result returns to the original request location. The public site gives three examples:

- pull request;
- comment;
- message.

Delivery closes the loop only if the recipient can find the result and understand what happened next.

### Documentation requirement

Every task guide should answer:

- Where will the result appear?
- What will it contain?
- What should the reader do next?
- What happens if the result is incomplete?

## State model for documentation

The following state names are useful for writing and testing documentation. They are not claimed to be official internal Fun Harness state names.

| State | Meaning | Expected user action |
| --- | --- | --- |
| Received | The request has arrived. | Wait for policy judgment or acknowledgment. |
| Proposed | Proactive work has been recorded. | Review and approve or reject. |
| Running | The ticket is executing. | Inspect only if needed. |
| Waiting for user | A decision or input is required. | Answer the single question. |
| Report ready | A result is available. | Review the result in the original source. |
| Idle | No active work is shown. | Start a new request or inspect history. |

The public interface visibly uses four status markers: running, unread report, waiting for user, and idle. “Received” and “Proposed” are documentation states added to make the workflow explainable.

## Failure and recovery paths

| Condition | Documented or recommended response |
| --- | --- |
| Request from a disallowed person | Do not start; policy is the boundary. |
| Action not allowed by policy | Do not start or stop before the action. |
| Proactive proposal not approved | Do not execute. |
| Missing context | Ask one concrete question. |
| Design direction unresolved | Stop with a clear decision question. |
| Result fails verification | Revise within scope or report the blocker. |
| Result cannot be returned to the source | Report the delivery failure; do not claim completion. |

Only the policy, proactive review, and single-question behaviors are directly verified. Verification and delivery-failure handling are recommended documentation practices.

## Related pages

- [Policy and approval](06-policy-and-approval.md)
- [Interface guide](05-interface-guide.md)
- [Verification and acceptance](07-verification-and-acceptance.md)
