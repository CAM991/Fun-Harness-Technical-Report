# FAQ and troubleshooting

## General questions

### Is this the official Fun Harness documentation?

No. This is an independent documentation practice project based on the public Fun Harness website. It is not endorsed by the product owner.

### What is Fun Harness?

Fun Harness is a workspace-oriented agent that accepts requests from GitHub, Feishu, or local conversation, creates isolated tickets, and returns results to the original request location.

### Which platforms are publicly supported?

The public download page lists:

- Windows 10/11 x64;
- macOS 12+ on Apple silicon or Intel;
- Linux x64 through AppImage or deb.

Detailed hardware requirements are not published on the public site.

### Does Fun Harness work offline?

The public site describes the product as local-first, but it does not document offline operation. Model calls or connected sources may still require network access. **To validate.**

### Does “data stays on the device” mean no data is transmitted?

The public site uses this phrase, but it does not publish a technical data-flow description. Do not interpret it as a guarantee until model-provider traffic, connector behavior, telemetry, logs, and storage have been verified.

## Request and policy problems

### Why was my request not accepted?

Check the documented conditions:

- Was the request addressed directly to Fun Harness?
- Did it come from an allowed person?
- Did the active policy allow the requested action?

The public site states that requests must be direct and come from allowed people.

### Why did proactive work not execute?

Proactive work is recorded by default. The public site says execution is enabled only after a human reviews the proposal.

Open the proposal, check its scope, and approve it only if it matches the intended work.

### Why did Fun Harness ask a question instead of finishing?

The documented behavior is to stop with one clear question when a human decision is needed. Answer the decision point; the ticket may be waiting for that input.

### Why did the agent stop before making a change?

The public philosophy says Fun Harness should stop when design direction is needed rather than turning an unresolved decision into a fact. Check whether the request contains conflicting requirements or an unapproved scope.

## Progress and status problems

### Why am I not receiving progress messages?

Fun Harness is designed to confirm once, stay quiet during work, and appear for a result, decision, or blocker. A lack of intermediate messages is expected behavior.

If you need to inspect progress, open the embedded session card.

### What does “waiting for user” mean?

The session needs a decision or input. Open the conversation or report and answer the single question.

### What does “unread report” mean?

A result is available but has not been opened. Open the report or session card to review it.

### How do I inspect execution details?

Open the embedded session card from the message avatar or status pill. In the execution view, filter by files, commands, images, or tools.

### How do I close the session card?

Use any documented method:

- click the close button;
- press Escape;
- click the message again.

## Delivery problems

### Where is the result?

Look in the original request location. The public site says results return as a pull request, comment, or message.

### The result is incomplete. What should I do?

Check whether the ticket is waiting for a decision. If not, reply in the original source with the missing requirement and the evidence that shows the gap.

### The result does not match the request. What should I do?

Do not accept it as complete. Identify the mismatch in observable terms:

- requested outcome;
- actual outcome;
- evidence;
- required correction.

Keep the correction within the same task scope unless the scope itself was wrong.

## Installation problems

### I downloaded the wrong package.

Confirm the operating system and architecture, then download the matching package from the public website. Do not install a package built for another architecture.

### The application does not launch.

The public site does not publish OS-specific troubleshooting. Record:

- platform and version;
- package type;
- exact symptom;
- any error message;
- whether the issue occurs before or after first launch.

Do not publish a fix until it has been reproduced and verified.

## Documentation problems

### A page contains an unverified claim.

Change the claim to **To validate**, add it to the validation record, and do not present it as tested behavior.

### An AI answer invents setup steps.

Check whether the answer is grounded in the documentation. If the documentation does not contain the step, the AI should say so. Add a clear limitation rather than filling the gap with a guess.

### A link is broken.

Update the link or remove the reference. Do not leave a dead link in a published task guide.

## Escalation record

When reporting a problem, include enough information for another person to reproduce it.

```markdown
## Summary
- One-sentence description:

## Environment
- Platform:
- Product version:
- Documentation version:
- Source:

## Reproduction
1. Step
2. Step
3. Step

## Expected result
-

## Actual result
-

## Evidence
- Screenshot or log:
- Relevant ticket or session:

## Policy context
- Allowed initiator:
- Allowed action:
- Approval status:
```

## Related pages

- [Quick start](03-quick-start.md)
- [Interface guide](05-interface-guide.md)
- [Verification and acceptance](07-verification-and-acceptance.md)
