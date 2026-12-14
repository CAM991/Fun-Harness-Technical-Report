# Verification and acceptance

## Purpose

A documentation page is not complete because it reads well. It is complete when a reader can use it, its claims are supported, and its limitations are visible.

This page defines a verification process for the Fun Harness documentation practice project. The process is inspired by harness engineering: make the expected behavior explicit, run a check, and record evidence.

## Definition of done

A page is ready to publish only when all of the following are true:

- the target reader and task are stated;
- every product claim is verified, inferred, or marked for validation;
- the task can be completed from the page without hidden knowledge;
- expected results and recovery paths are present;
- terminology is consistent with the glossary;
- links resolve;
- screenshots or UI labels match the tested version;
- an independent reviewer has checked the page;
- source and version metadata are current.

## Verification layers

### 1. Claim verification

For each substantive claim, record its source.

| Claim | Status | Evidence |
| --- | --- | --- |
| Fun Harness accepts GitHub, Feishu, and local requests. | Verified | Public website, “How it works” |
| Each ticket has an independent session and directory. | Verified | Public website, “How it works” |
| The current UI uses a specific settings menu. | To validate | Requires hands-on test |
| Data never leaves the device. | Not established | Public marketing statement requires technical validation |

Do not convert a marketing statement into a technical guarantee without evidence.

### 2. Task verification

Ask a reviewer to complete the task using only the page.

Record:

- start time;
- point where the reviewer first hesitates;
- incorrect action taken, if any;
- time to completion;
- whether the expected result matched reality;
- missing recovery information.

A page that requires the author to explain it verbally is not yet self-contained.

### 3. Interface verification

For every UI instruction, confirm:

- the control exists in the tested version;
- the label matches exactly;
- the action produces the documented result;
- the state change is visible;
- the instruction works on the target platform;
- the screenshot is current and contains no private data.

### 4. Link verification

Check:

- internal links resolve to existing files;
- anchors match headings;
- external links open;
- download links match the intended platform;
- no link points to a local temporary path;
- no link exposes credentials or private tokens.

### 5. Terminology verification

Check that the same concept uses the same term throughout the documentation.

Common inconsistencies to avoid:

- “ticket” versus “task” used interchangeably without explanation;
- “session” versus “conversation”;
- “workspace” versus “repository”;
- “proactive” versus “automatic”;
- “report” versus “result” when they refer to the same object.

### 6. AI retrieval verification

Because the documentation includes an AI-readable layer, test whether an AI system can answer:

- What is Fun Harness?
- Where can a request originate?
- What is a ticket?
- What happens to proactive work by default?
- Where does a result return?
- Which details are not publicly documented?

A good answer should cite the relevant page and preserve uncertainty. A poor answer may invent setup steps, permissions, or configuration options.

### 7. Independent review

Use a reviewer who did not write the page. The reviewer should check:

- factual accuracy;
- task completeness;
- clarity;
- scope discipline;
- consistency with the source;
- whether any important limitation is missing.

The author should not be the only evaluator of their own documentation.

## Evaluation rubric

Score each category from 0 to 2.

| Category | Question | Score |
| --- | --- | --- |
| Task fit | Does the page help the stated reader complete the stated task? | |
| Factual support | Are claims sourced or clearly marked? | |
| Completeness | Are prerequisites, steps, expected results, and recovery paths present? | |
| Clarity | Can a new reader understand the page without verbal explanation? | |
| Consistency | Are terms, UI labels, and links consistent? | |
| Limitation handling | Are unknowns and unsupported claims stated rather than hidden? | |
| Retrievability | Can a human or AI system find the relevant answer quickly? | |

## Verdict

- **Accept:** all critical checks pass; no unsupported product claims remain.
- **Revise:** the page is useful but has specific correctable gaps.
- **Block:** the page depends on unverified behavior that could mislead users.

## Evidence record

Keep a short record for each release of the documentation.

| Field | Value |
| --- | --- |
| Documentation version | 0.1 |
| Product version | Not published |
| Platform tested | To validate |
| Test date | To validate |
| Tester | To validate |
| Pages reviewed | To validate |
| Open issues | First-run setup, connector permissions, privacy details |
| Verdict | Draft |

## Related pages

- [Sources and version notes](10-sources-and-version-notes.md)
- [Documentation verification checklist](../templates/documentation-verification-checklist.md)
- [FAQ and troubleshooting](08-faq-and-troubleshooting.md)
