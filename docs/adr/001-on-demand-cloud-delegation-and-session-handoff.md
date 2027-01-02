# ADR-001: On-demand cloud delegation and session handoff

- **Status:** Accepted
- **Date:** 2027-01-02
- **Related:** [Issue #6](https://github.com/keveri/engineering-lab/issues/6), [AGENTS.md](../../AGENTS.md), [PR #5](https://github.com/keveri/engineering-lab/pull/5)

## Context

Engineering work should be possible from a mobile device with the laptop offline. The workflow should preserve learning opportunities, fit within included subscription usage and avoid operating additional infrastructure. Specifications must survive the end of a conversation or agent session.

The scheduled ChatGPT experiment for issue #4 successfully claimed the issue, changed AGENTS.md through the GitHub connector, verified the diff and created the linked draft PR #5 without a repository-specific execution environment. This establishes that connector-based, background implementation is feasible for a documentation-only change. It does not establish that Dot can delegate an implementation task to a separate Codex Cloud worker.

## Decision

Start with explicit, on-demand delegation to a cloud agent and one coordinator (Dot). GitHub is the durable source of truth; chat history is not required to resume work.

1. Refine specifications in dedicated ChatGPT sessions. On resumption, fetch the current issue body, labels and relevant comments, ask one unresolved question at a time, and merge agreed decisions into the issue body when asked. Preserve existing decisions and labels. Keep personal context and conversation transcripts out of public content.
2. Dot reads GitHub to summarise open work, pending PR reviews, blockers and the next roadmap activity. Execution mode remains a deliberate learning decision: manual and assisted tasks are not candidates for autonomous execution.
3. The owner invokes `Work on ready tasks` to dispatch work. The command alone grants no issue approval. The coordinator must verify an open issue with explicit owner approval, both `ready` and `autonomous`, and no conflicting status or execution labels. A readiness review alone cannot change an issue to ready.
4. Following AGENTS.md, the coordinator checks for a linked PR, an active claim and an existing branch with the issue-number prefix. It replaces only `ready` with `in-progress`, verifies the claim, then creates one deterministic branch from `main`. On an uncertain claim or branch collision, stop. Do not run competing dispatchers against the same queue.
5. The coordinator selects the execution method using the approved specification and its verification requirements. Prefer the GitHub connector when it can complete and verify the change, such as a Markdown change with a content and diff check. Use a configured execution environment when the work requires builds, executable tests, dependencies or other checks unavailable through the connector. If required verification cannot be performed, report the blocker rather than treating an inspection as a passing test. Delegation from Dot to a separate Codex Cloud worker remains to be verified; do not make the initial workflow depend on it.
6. Implement only the approved scope and verify the result. Open one draft PR against `main` with `Closes #<number>` and the verification results. The owner reviews the PR and decides whether to approve and merge; the agent never merges. For explicit owner feedback, revise the same PR branch and reverify. If blocked, preserve the claim, branch and any PR, record the blocker and next question, and wait for explicit authorisation to resume.

### Event-driven revisions

Keep initial dispatch on demand. Once a PR exists, a repository-wide ChatGPT Work automation listens for GitHub comments and reviews so the owner can request revisions directly in GitHub without polling or a second dispatch through Dot. The event prompts a check. Only an explicit owner request within the approved issue scope authorises a change. Ignore duplicate or superseded feedback and leave merging to the owner.

On PR #7, an [owner comment](https://github.com/keveri/engineering-lab/pull/7#issuecomment-8306915772) triggered the [status revision](https://github.com/keveri/engineering-lab/commit/1ab5df2b038405ca0441d14e6a6f4e5ebc0fff62) on the existing branch. This verified the conversation-comment path. Inline comments and submitted reviews remain untested.

## Alternatives and trade-offs

| Alternative | Reason deferred |
| --- | --- |
| Recurring polling for ready issues | Adds repeated checks and usage even when there is no work, creates opportunities for duplicate dispatch, and is unnecessary for the initial on-demand trial. |
| Laptop listener | Requires a running, connected laptop and a service to maintain, contrary to mobile-first operation. |
| API-funded GitHub Actions | Would introduce separate API billing and credential management; the initial goal is to stay within the existing subscription. |
| Custom hosted coordinator | Adds hosting, security and operational responsibility before there is evidence that the built-in coordinator is insufficient. |

On-demand dispatch keeps authorisation and intent clear and minimises background work. The trade-off is that an approved issue will not start until someone invokes the command. GitHub makes handoff state durable, but labels are not an atomic lock; the single dispatcher and duplicate checks reduce the chance of conflicting claims. A connector-only change is simpler to execute but cannot substitute for a real test environment when executable verification is required.

## Revisit criteria

Reassess after two weeks of use, or earlier if handoffs lose context, work is missed or duplicated, or native issue triggers become available. Evaluate whether refinement directly in Dot would reduce handoff friction while preserving decisions in GitHub. Separately verify a Dot-to-Codex Cloud handoff before making that a required part of the workflow.

This ADR does not set up automation, change existing schedules or edit the roadmap.
