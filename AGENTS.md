# Issue refinement

Use this workflow when capturing, resuming or reviewing a GitHub issue. Keep implementation issues in the repository that owns the code. Read its local instructions and relevant architecture decision records (ADRs).

## Capture

When asked to save an idea, infer a short title and one-sentence objective. Create the issue with the `draft` label immediately. If something is unclear, record the most useful next question without waiting for an answer. Return the issue link.

Use this Markdown template. Only the objective and title are required for a draft. Omit unused sections.

```markdown
## Objective
What outcome should change, and why?

## Requirements
Describe agreed behaviour, scope and edge cases.

## Non-goals
What stays unchanged?

## Constraints and decisions
Link relevant ADRs and record technical constraints.

## Acceptance criteria
- [ ] Describe an observable outcome.

## Verification
How can someone check the outcome?

## Open questions
List unresolved decisions in priority order.
```

## Resume and refine

1. Fetch the latest issue body, labels and relevant comments. The body holds the current specification. Treat comments as discussion.
2. Briefly recap the last decision and ask one unresolved question at a time. Offer a recommendation when useful. Keep proposals separate from agreements.
3. When asked to save, re-read the issue and merge agreed changes into the body. Preserve unrelated edits, earlier decisions and remaining questions. Ask about conflicting edits. Keep personal details and transcripts out of public content.
4. Preserve labels during refinement. Fetch the issue again to verify the update and return the link with the next open question, if any.

## Review for autonomous work

Check scope, non-goals, expected behaviour, relevant edge cases, verifiable acceptance criteria or tests, constraints and applicable ADRs. Identify any decision that still needs human judgement. Ask about the first blocker.

The coding agent can choose routine implementation details and derive its own plan. A written plan is optional. Pause if a new decision needs human judgement.

## Handoff

- Status labels are `draft`, `ready` and `in-progress`.
- Execution labels are `manual` for independent work, `assisted` for interactive coding and `autonomous` for delegated implementation.
- A successful review alone never changes status. Require explicit owner approval before marking an issue `ready`.
- Only `ready` plus `autonomous` permits autonomous implementation. Never infer that approval from a request to edit a specification.
