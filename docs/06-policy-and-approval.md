# Policy and approval

## Why policy matters

Fun Harness is designed to act only when a request is explicit or a team rule allows the action. Policy is therefore not an optional add-on; it is the boundary that makes proactive behavior safe and reviewable.

The public site states that:

- only requests directly addressed to Fun Harness from allowed people are accepted;
- team policy determines who can initiate work and what can be done;
- proactive work is recorded by default and executed only after review;
- unresolved design decisions should stop the work rather than become facts.

## Policy dimensions

A useful policy answers six questions.

| Dimension | Question | Example |
| --- | --- | --- |
| Initiators | Who may start work? | Repository maintainers |
| Sources | Where may requests arrive? | GitHub issues and PR comments |
| Read access | What may the agent inspect? | Repository files and public issue metadata |
| Write access | What may the agent change? | Documentation files and test files |
| Approval gates | What requires review before execution? | External messages, deploys, destructive actions |
| Stop conditions | When must the agent ask and wait? | Ambiguous scope, missing access, unresolved design |

These dimensions are author-created guidance based on the public policy model. They are not official Fun Harness configuration syntax.

## Illustrative policy

The following example shows how a team could express boundaries in natural language.

```markdown
# Workspace policy: documentation repository

## Allowed initiators
- Repository maintainers
- Documentation contributors

## Allowed sources
- GitHub issues
- Pull request comments
- Local conversation

## Allowed without additional approval
- Read repository files
- Propose documentation changes
- Run local documentation checks
- Prepare a pull request for review

## Requires explicit approval before execution
- Sending any external message
- Deploying or publishing a site
- Deleting files or history
- Changing credentials or access permissions
- Modifying production configuration

## Forbidden
- Accessing repositories outside this workspace
- Using secrets in generated documentation
- Treating an unapproved proposal as authorization

## Proactive work
- Record proposed work first
- Do not execute until a human approves
- Limit each proposal to one reviewable outcome

## Stop conditions
- The target audience is unclear
- Two requirements conflict
- A required permission is missing
- A design decision would change product behavior
```

This policy is an example, not an official Fun Harness file format.

## Direct request versus proactive work

| Mode | Trigger | Default behavior | Human role |
| --- | --- | --- | --- |
| Direct request | An allowed person explicitly asks for work. | Start if policy allows the action. | Review the result. |
| Proactive work | The agent identifies possible work without a direct request. | Record the proposal; do not execute yet. | Approve, revise, or reject. |

This distinction should be visible in documentation. “Proactive” does not mean “unauthorized.”

## Approval record

For high-impact work, record enough information to make the approval auditable:

- ticket or request identifier;
- proposed action;
- affected files or systems;
- expected impact;
- verification method;
- approver;
- approval date;
- expiry or scope limit, if relevant.

A short approval record is usually more useful than a long chat thread because it can be retrieved later.

## Stop and ask

Fun Harness's public philosophy says to stop according to impact: continue local changes until they are reviewable, then stop with a clear question when design direction is needed.

A good stopping rule is:

> Stop before an action that is difficult to reverse, outside the approved scope, or dependent on a decision the agent is not authorized to make.

### Good question

> The request could mean either a wording fix or a structural rewrite. Which scope should this ticket use? I will proceed with the wording fix only if that is the intended scope.

### Poor question

> What do you want me to do?

The first question identifies one decision, provides context, and states the consequence. The second transfers the task definition back to the user.

## Verification before delivery

Approval does not replace verification. Before delivering proactive work, check:

1. The executed action matches the approved proposal.
2. The work stayed within policy.
3. The result is reviewable.
4. Evidence is recorded.
5. Any remaining risk is stated.

See [Verification and acceptance](07-verification-and-acceptance.md).

## Related pages

- [Workflow](04-workflow.md)
- [Ticket summary template](../templates/ticket-summary-template.md)
- [Sources and version notes](10-sources-and-version-notes.md)
