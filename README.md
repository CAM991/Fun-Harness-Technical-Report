# Fun Harness Documentation

> Independent documentation practice project. This is not official Fun Harness documentation.

Fun Harness is described by its public site as a proactive agent for a workspace. It accepts requests from GitHub, Feishu, or a local conversation, organizes each request into an isolated ticket, and returns the result to the place where the request originated.

This documentation set explains the product's public behavior, gives task-based usage guidance, and provides templates for writing and validating future documentation. It is written for two readers at once: people who need to complete a task and AI systems that need to retrieve accurate, self-contained information.

## Documentation status

- **Reference draft:** 0.1
- **Last updated:** 2026-12-14
- **Product version:** not published on the public site
- **Primary source:** the public Fun Harness website
- **Validation status:** public claims are sourced; first-run configuration and platform-specific installation details still require hands-on validation

## Start here

| If you need to... | Read |
| --- | --- |
| Understand what Fun Harness is | [Product overview](docs/01-product-overview.md) |
| Learn the core terms | [Core concepts](docs/02-core-concepts.md) |
| Complete a first task | [Quick start](docs/03-quick-start.md) |
| Understand the request-to-delivery flow | [Workflow](docs/04-workflow.md) |
| Find a control or status indicator | [Interface guide](docs/05-interface-guide.md) |
| Configure safe boundaries for proactive work | [Policy and approval](docs/06-policy-and-approval.md) |
| Check whether documentation is ready to publish | [Verification and acceptance](docs/07-verification-and-acceptance.md) |
| Resolve a common problem | [FAQ and troubleshooting](docs/08-faq-and-troubleshooting.md) |
| Look up terminology | [Glossary](docs/09-glossary.md) |
| Check sources, dates, and claim status | [Sources and version notes](docs/10-sources-and-version-notes.md) |

## Templates

- [Request template](templates/request-template.md)
- [Ticket summary template](templates/ticket-summary-template.md)
- [Documentation verification checklist](templates/documentation-verification-checklist.md)

## Machine-readable layer

- [`llms.txt`](llms.txt): compact documentation index for AI tools
- [`llms-full.txt`](llms-full.txt): concatenated documentation text for retrieval and citation

## Scope and evidence policy

This draft uses three claim labels:

- **Verified:** stated on the public Fun Harness website or directly visible in its published screenshots.
- **Inferred:** a reasonable explanation derived from verified behavior, but not explicitly documented by the vendor.
- **To validate:** plausible documentation that must be checked against the running product before publication.

The labels are intentional. They prevent a practice draft from turning assumptions into product facts.

## Sources

- Fun Harness public website: <https://u482785-pyaqmtiw3lgrubmu92dnyjdmf4ptbwol-l8z4-5e9eca93.weste.seetacloud.com:8443/#philosophy>
- Learn Harness Engineering: <https://walkinglabs.github.io/learn-harness-engineering/en/>
- DeepSeek Harness repository: <https://github.com/deepseek-ai/deepseek-harness>

The structure is inspired by Learn Harness Engineering, but the wording, task flow, templates, and acceptance checks are written for Fun Harness.
