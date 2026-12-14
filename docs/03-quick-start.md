# Quick start

## Goal

By the end of this guide, you should be able to submit one concrete request, identify its ticket, inspect its execution, and find the returned result.

## Before you start

Confirm the following:

- Your device matches a published platform: Windows 10/11 x64, macOS 12+ on Apple silicon or Intel, or Linux x64.
- You have access to the GitHub repository, Feishu conversation, or local workspace you want to use.
- You can state the task in one or two sentences.
- You know what a successful result should look like.

The public site confirms platform support and download locations. It does not document first-run account setup, connector permissions, or offline behavior. Those steps are marked **To validate**.

## 1. Download the package for your platform

Use the download links published on the Fun Harness website.

| Platform | Download |
| --- | --- |
| Windows 10/11 x64 | [Installer](https://u482785-pyaqmtiw3lgrubmu92dnyjdmf4ptbwol-l8z4-5e9eca93.weste.seetacloud.com:8443/download/windows) |
| macOS Apple silicon | [macOS package](https://u482785-pyaqmtiw3lgrubmu92dnyjdmf4ptbwol-l8z4-5e9eca93.weste.seetacloud.com:8443/download/macos) |
| macOS Intel | [Intel package](https://u482785-pyaqmtiw3lgrubmu92dnyjdmf4ptbwol-l8z4-5e9eca93.weste.seetacloud.com:8443/download/macos-intel) |
| Linux x64 | [AppImage](https://u482785-pyaqmtiw3lgrubmu92dnyjdmf4ptbwol-l8z4-5e9eca93.weste.seetacloud.com:8443/download/linux-appimage) or [deb](https://u482785-pyaqmtiw3lgrubmu92dnyjdmf4ptbwol-l8z4-5e9eca93.weste.seetacloud.com:8443/download/linux-deb) |

**Expected result:** a package downloads for the selected platform.

**If this does not happen:** confirm the architecture and operating system version. Do not substitute a package built for another architecture.

## 2. Install and launch Fun Harness

**To validate:** Follow the installation flow provided by the downloaded package and launch the application.

The public site shows the running client but does not publish platform-specific installation screenshots or first-run settings. Before publishing this guide, record the actual steps for at least one target platform.

**Expected result:** the Fun Harness client opens and displays a conversation area, a session sidebar, and an input area.

## 3. Select or establish the workspace context

**To validate:** Identify how the current product lets you choose a repository, project, or local working directory.

The public site says that Fun Harness works for a workspace, but it does not document the setup controls. Do not invent menu names. Record the exact labels after testing.

**Expected result:** you can identify which workspace the next request will affect.

**Why this matters:** a request without a clear workspace can produce work in the wrong context or require an unnecessary clarification.

## 4. Connect or choose a request source

Fun Harness publicly supports requests from:

- GitHub;
- Feishu;
- local conversation.

**To validate:** Use the product's current setup flow to enable one source. Record:

- the exact UI labels;
- required permissions;
- how to confirm the connection succeeded;
- how to disconnect or revoke access.

**Expected result:** you can submit a request through the selected source.

**If this does not happen:** check that the request is addressed directly to Fun Harness and that the sender is allowed by the active policy.

## 5. Submit one concrete request

Use a request that contains four elements:

1. **Context:** the workspace, repository, or relevant location.
2. **Outcome:** what should be true when the task is complete.
3. **Constraints:** what must not change.
4. **Evidence:** how the result should be checked.

Example:

> In the documentation repository, update the Quick Start so that each step includes an expected result. Do not change product claims. Verify that every step has an action, an expected result, and a recovery note.

This example is author-created, not an official Fun Harness template.

**Expected result:** Fun Harness acknowledges the request once and indicates that it has accepted the ticket.

The public site describes the acknowledgment as “已接单.”

## 6. Review the acknowledgment and any approval request

Read the acknowledgment to confirm that Fun Harness understood:

- the task;
- the workspace;
- the intended output.

If the work is proactive rather than directly requested, the documented default is to record the proposed work first. Review it before allowing execution.

**Expected result:** you can tell whether the agent is about to do the right thing.

**If the understanding is wrong:** correct the scope before work proceeds. Do not rely on a later report to repair an incorrect task definition.

## 7. Inspect the ticket when needed

Open the embedded session card from the message avatar or status pill. The public site says the card can show:

- conversation;
- trace;
- context;
- execution;
- formation/team view.

In the execution view, entries can be filtered by:

- files;
- commands;
- images;
- tools.

**Expected result:** you can inspect what the ticket is doing without leaving the current conversation.

**Attention note:** Fun Harness is designed to stay quiet during work. A lack of progress messages is not, by itself, evidence that the ticket has stopped.

## 8. Find the result in the original location

When the work is reviewable, Fun Harness returns the result to the place where the request originated. The public site gives these examples:

- a pull request;
- a comment;
- a message.

**Expected result:** the result is available in the original source and the session status changes from running to a report or idle state.

If the result requires a human decision, the documented behavior is to ask one clear question and stop at that decision point.

## 9. Verify before accepting

Use the task's own evidence requirements. For a documentation task, check:

- every claim has a source or validation note;
- all links resolve;
- terminology is consistent;
- a new reader can complete the task without hidden knowledge;
- the result matches the requested scope;
- unresolved limitations are stated explicitly.

See [Verification and acceptance](07-verification-and-acceptance.md).

## Common first-run problems

| Problem | What to check |
| --- | --- |
| The request is not accepted | Is it addressed to Fun Harness? Is the sender allowed by policy? |
| Nothing appears to happen | Inspect the session status and open the embedded card. |
| The agent asks a question | Answer the single decision point; the work may be paused until then. |
| Proactive work does not execute | Review the recorded proposal; execution is approval-gated by default. |
| The result is not in the expected place | Return to the original request source and look for the report, comment, or pull request. |

## Validation record

Before publishing this Quick Start as tested documentation, fill in the following table.

| Item | Validated value |
| --- | --- |
| Product version | To validate |
| Platform and architecture | To validate |
| Installation steps | To validate |
| Workspace selection labels | To validate |
| Connector setup labels | To validate |
| Required permissions | To validate |
| First successful request | To validate |
| Result location | To validate |
| Tester and date | To validate |
