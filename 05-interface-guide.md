# Interface guide

## Scope

This guide describes the interface elements visible in the public Fun Harness website and its published screenshots. Menu names, settings screens, and platform-specific controls that are not shown publicly are marked **To validate**.

## Main layout

The public client screenshot shows three main areas:

1. **Session sidebar** on the left;
2. **Conversation area** in the center;
3. **Input area** at the bottom.

The sidebar can collapse into an avatar strip. Each session is represented by an animated avatar.

**Claim status:** Verified from the public screenshot and interface description.

## Session status markers

The public site shows four status markers:

| Marker | Meaning | What to do |
| --- | --- | --- |
| Running | The session is executing. | Inspect only if needed; Fun Harness is designed to stay quiet during work. |
| Unread report | A result is available and has not been opened. | Open the report or session card. |
| Waiting for user | The agent needs a decision or input. | Answer the single question. |
| Idle | No active work is indicated. | Start a new request or inspect history. |

The public description also distinguishes visual treatments:

- a running session has a moving light around the avatar;
- the running avatar wears a hat marked “Fun”;
- the Superagent avatar is a sphere without a hat;
- unread report and waiting-for-user states use a dot;
- idle sessions have no additional marker.

These visual details are verified from the public page, but their exact accessibility labels are **To validate**.

## Conversation area

The conversation area contains requests, acknowledgments, reports, and questions.

The public site describes a typical sequence:

1. a request arrives;
2. Fun Harness replies with an acknowledgment such as “已接单”;
3. work proceeds without intermediate broadcasts;
4. a report returns when there is a result, decision, or blocker.

### Good documentation practice

When describing the conversation area, distinguish:

- **request:** what the user asked;
- **acknowledgment:** what the agent understood and intends to do;
- **report:** what was done and what happens next;
- **question:** the single decision currently blocking progress.

These labels are explanatory, not claimed to be official UI labels.

## Embedded session card

### Open the card

The public site documents these entry points:

- click the avatar beside a message;
- click the status pill beside a message;
- double-click a sidebar avatar.

### Card contents

The public screenshot and description show:

- session title;
- usage for the current run;
- conversation view;
- trace view;
- context view;
- execution view;
- formation/team view (“编队”).

The public site does not define the “编队” view in detail. **To validate.**

### Close the card

Use any of the documented methods:

- click the close button;
- press Escape;
- click the message again.

### Why it matters

The embedded card lets the user inspect execution without leaving the current conversation. This supports the product's attention model: detailed information is available on demand rather than pushed continuously.

## Execution view

The execution view presents each step as an inspectable card. The public site says entries can be filtered by:

| Filter | Expected content |
| --- | --- |
| Files | File reads, changes, or outputs |
| Commands | Terminal commands and their output |
| Images | Image-related steps |
| Tools | Tool calls and results |

The exact filter labels and available tool types may vary by version. **To validate** before publishing platform-specific instructions.

### Documentation requirement

When writing a troubleshooting or verification step, tell the reader which filter to use and what evidence to look for.

Example:

> Open the execution view, select **Commands**, and check whether the test command exited successfully. Record the command and its exit status.

This is an author-created example.

## Causal lines

Causal lines connect related messages in the conversation.

The public site describes connections between:

- a question and its answer;
- an acknowledgment and the report that closes it;
- a report and the acknowledgments it covers.

### Behavior

- Hover over or click a message to reveal the connection.
- Click a message to pin the line.
- The line uses the session's color hue.
- Multiple lines can remain distinguishable by color.

### Documentation requirement

Describe causal lines as a traceability aid. Do not imply that they create tasks, change policy, or replace the session card.

## Input area

The public screenshot shows a bottom input area for submitting requests.

The public site does not document:

- keyboard shortcuts;
- slash commands;
- attachments;
- voice input;
- draft persistence;
- message editing.

Do not add these features to the documentation without validation.

## Hover and progressive disclosure

The public interface uses progressive disclosure:

- the sidebar collapses to avatars;
- names and conclusions appear on hover;
- execution details are available inside the session card;
- causal lines appear when requested.

This is consistent with the product's stated goal of reducing attention cost.

## Accessibility and localization checks

Before publishing a platform-specific interface guide, validate:

- keyboard access to the session card;
- visible focus states;
- screen-reader labels for status markers;
- color contrast for causal lines;
- behavior at narrow window sizes;
- consistency of Chinese and English labels;
- whether status is communicated by text as well as color or animation.

These checks are recommended documentation QA, not claims about current product support.

## Related pages

- [Core concepts](02-core-concepts.md)
- [Quick start](03-quick-start.md)
- [FAQ and troubleshooting](08-faq-and-troubleshooting.md)
