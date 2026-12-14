# Product overview

## What Fun Harness is

Fun Harness is a workspace-oriented agent that receives requests from connected sources, turns each request into an isolated ticket, works in a dedicated session and directory, and returns the result to the original request location.

The public site summarizes the product as a “proactive agent for your workspace” and emphasizes local-first operation, limited notifications, and parallel tickets.

**Claim status:** Verified for positioning and request flow. The exact meaning of “local-first” requires further validation; see [Data and privacy](#data-and-privacy).

## Who it is for

Fun Harness is designed for people who want to:

- submit requests without moving between multiple tools;
- run several independent requirements in parallel;
- keep each ticket's context and working directory separate;
- reduce status-checking and unnecessary notifications;
- review proactive work before it is executed;
- receive results in the GitHub, Feishu, or local conversation where the request began.

This audience description is **inferred** from the public workflow and attention model.

## When to use Fun Harness

Use Fun Harness when a request has these properties:

1. It can be expressed as a concrete task.
2. It belongs to a workspace or project.
3. It can be worked on in an isolated session and directory.
4. Its result can be reviewed as a pull request, comment, message, or local report.
5. Any required human decision can be reduced to one clear question.

Examples:

- investigate and fix a repository issue;
- prepare a pull request from an approved requirement;
- summarize or continue a Feishu request;
- perform a local workspace task with a reviewable output.

These examples are **inferred** from the documented sources and delivery behavior.

## When not to use it

Fun Harness should not be treated as a substitute for explicit human approval when:

- a task changes production infrastructure;
- a task sends external messages;
- a task deletes or overwrites important data;
- the design direction is unresolved;
- the request comes from a person or source that policy does not allow;
- the work cannot be reviewed before it has real-world impact.

The public site states that Fun Harness works only when explicitly requested or allowed by team rules. It also states that unresolved decisions should stop the work rather than become facts.

## How it works at a glance

```mermaid
flowchart TD
    A["Request arrives<br/>GitHub / Feishu / local conversation"] --> B{"Policy check<br/>Allowed person and action?"}
    B -->|No| C["Do not start"]
    B -->|Yes| D{"Requested or proactive?"}
    D -->|Requested| E["Open ticket<br/>isolated session + directory"]
    D -->|Proactive| F["Record proposed work"]
    F --> G{"Human reviews"}
    G -->|Approved| E
    G -->|Not approved| C
    E --> H["Work until reviewable"]
    H --> I{"Human decision needed?"}
    I -->|Yes| J["Ask one clear question"]
    J --> H
    I -->|No| K["Return result to original location"]
```

**Claim status:** The components are verified. The exact decision order is **inferred** from the public description.

## Core properties

| Property | Public description | Documentation consequence |
| --- | --- | --- |
| Workspace-oriented | The agent works for one workspace at a time in the public description. | State the workspace context in every task. |
| Multi-source input | Requests can arrive through GitHub, Feishu, or local conversation. | Explain where results will be returned. |
| Ticket isolation | Each ticket has its own session, directory, context, and inputs. | Do not assume tickets share mutable state. |
| Parallel requirements | Multiple requirements can become separate tickets and proceed in parallel. | Keep requirements independently understandable. |
| Attention-aware communication | Confirm once, stay quiet during work, and report results, decisions, or blockers. | Avoid documenting notification behavior as continuous streaming. |
| Policy-gated action | Team policy decides who may initiate work and what actions are allowed. | Document policy before proactive or high-impact work. |
| Reviewable stopping point | Local work continues until it is reviewable; design decisions trigger a clear question. | Define what “reviewable” means for each task. |

## Supported platforms

The public download page lists:

| Platform | Package type | Architecture or requirement |
| --- | --- | --- |
| Windows | Installer | Windows 10/11, x64 |
| macOS | Desktop application | macOS 12+, Apple silicon or Intel |
| Linux | AppImage or deb | x64 |

**Claim status:** Verified.

The public site does not publish detailed hardware requirements, dependency versions, checksum files, or upgrade instructions.

## Data and privacy

The public site describes Fun Harness as “local-first” and states that data stays on the device.

This documentation does not independently verify:

- which data is sent to model providers;
- whether GitHub or Feishu connectors store tokens locally;
- what telemetry is collected;
- how logs, caches, and ticket directories are retained or deleted;
- whether offline operation is supported.

Before publishing privacy-sensitive guidance, validate these points with the product owner or the running application.

## Limitations of the current public information

The public website is a product overview, not a complete administrator or developer guide. It does not document:

- first-run account or connector setup;
- exact permission scopes for GitHub or Feishu;
- API endpoints or authentication flows;
- plugin development;
- environment variables or configuration files;
- enterprise policy administration;
- backup, restore, or uninstall procedures;
- a numbered product release.

Sections that depend on these details are marked **To validate** rather than guessed.

## Related pages

- [Core concepts](02-core-concepts.md)
- [Quick start](03-quick-start.md)
- [Workflow](04-workflow.md)
- [Sources and version notes](10-sources-and-version-notes.md)
