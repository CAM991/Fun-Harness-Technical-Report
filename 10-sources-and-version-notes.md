# Sources and version notes

## Documentation metadata

| Field | Value |
| --- | --- |
| Documentation title | Fun Harness Documentation |
| Documentation version | 0.1 |
| Status | Independent teaching reference draft |
| Last updated | 2026-12-14 |
| Product version | Not published on the public site |
| Primary product source | Public Fun Harness website |
| Structural reference | Learn Harness Engineering |
| Underlying framework reference | DeepSeek Harness public repository |

## Source register

### S1: Fun Harness public website

URL: <https://u482785-pyaqmtiw3lgrubmu92dnyjdmf4ptbwol-l8z4-5e9eca93.weste.seetacloud.com:8443/#philosophy>

Used for:

- product positioning;
- philosophy principles;
- request sources;
- workflow;
- ticket isolation;
- policy and proactive-work behavior;
- interface layout and status markers;
- causal lines and embedded session cards;
- supported platforms and download links;
- footer statement that Fun Harness is built on DeepSeek Harness.

Access date: 2026-12-14.

### S2: Learn Harness Engineering

URL: <https://walkinglabs.github.io/learn-harness-engineering/en/>

Repository: <https://github.com/walkinglabs/learn-harness-engineering>

Used for:

- documentation architecture;
- task-based project structure;
- separation of overview, concepts, protocol, measurement, and submission;
- templates and verification rubrics;
- the principle that documentation should be usable by both humans and agents.

This source informs structure and method. It is not evidence for Fun Harness product behavior.

### S3: DeepSeek Harness repository

URL: <https://github.com/deepseek-ai/deepseek-harness>

Used for:

- the public statement that DeepSeek Harness is an open-source agent harness;
- the “everything is a plugin” architecture description;
- the fact that DeepSeek Harness is in developer preview;
- background context for Fun Harness's footer statement.

DeepSeek Harness behavior must not be attributed to Fun Harness unless it is independently verified.

## Claim matrix

| Claim | Status | Source | Notes |
| --- | --- | --- | --- |
| Fun Harness is a proactive agent for a workspace. | Verified | S1 | Public positioning. |
| Requests can come from GitHub, Feishu, or local conversation. | Verified | S1 | Public workflow section. |
| Each ticket has an independent session and directory. | Verified | S1 | Public workflow section. |
| Multiple requirements can proceed as parallel tickets. | Verified | S1 | Public workflow and philosophy. |
| Proactive work is recorded before execution. | Verified | S1 | Public philosophy and workflow. |
| Policy determines allowed initiators and actions. | Verified | S1 | Public workflow section. |
| Fun Harness asks one concrete question when a decision is needed. | Verified | S1 | Public attention model and workflow. |
| Results return to the original request location. | Verified | S1 | Public workflow section. |
| The interface shows running, unread report, waiting-for-user, and idle states. | Verified | S1 | Public interface section. |
| The embedded card includes conversation, trace, context, execution, and “编队” views. | Verified | S1 | Detailed behavior of “编队” is not documented. |
| Windows 10/11 x64, macOS 12+, and Linux x64 are supported. | Verified | S1 | Public download section. |
| Fun Harness has a public GitHub repository. | Not established | — | No repository link was found on the public site. |
| Fun Harness works fully offline. | Not established | — | “Local-first” does not prove offline operation. |
| No data leaves the device. | Not established | — | Requires technical validation of model and connector traffic. |
| First-run setup uses specific menus or labels. | To validate | — | Not shown in the public material. |
| Connector permissions are known. | To validate | — | Not documented publicly. |
| The current product version is known. | To validate | — | No version number is published. |

## Change log

### 0.1 — 2026-12-14

- Created the initial documentation structure.
- Added product overview, core concepts, quick start, workflow, interface guide, policy guidance, verification process, FAQ, glossary, and source notes.
- Added request, ticket-summary, and verification templates.
- Added a compact AI-readable index.
- Marked unverified installation, configuration, privacy, and version details for validation.

## Maintenance rules

1. Update the source register when a new public source is added.
2. Record the product version and tested platform before removing **To validate** labels.
3. Do not use DeepSeek Harness documentation as proof of Fun Harness behavior.
4. Keep a change log for substantive documentation changes.
5. Re-check download links and interface labels when the product changes.
6. Preserve uncertainty when the public information is incomplete.

## Related pages

- [README](../README.md)
- [Verification and acceptance](07-verification-and-acceptance.md)
- [Product overview](01-product-overview.md)
