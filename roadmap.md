# Engineering roadmap

## Local execution

Every project must run and pass its checks on a Linux laptop without an AWS account or any billable service. Prefer Docker Compose for local dependencies. For AI features, use local models or deterministic fakes where appropriate.

## Next experiment · Retryable event processing

Use one small backend project to test [on-demand delegation](docs/adr/001-on-demand-cloud-delegation-and-session-handoff.md) with executable checks. Keep implementation issues in the project repository. Link a PR, test result or design note for each completed outcome.

1. **Manual design.** Pick one observable side effect. Define what a duplicate means and predict what happens if the worker crashes after the effect succeeds but before acknowledgement. Record the guarantee and its limits.
2. **Assisted specification.** Resume the draft by voice in a fresh session. Save one decision and verify that the issue body retains earlier decisions, open questions and labels.
3. **Autonomous scaffolding.** Delegate only the test harness and a happy-path smoke test. After explicit owner approval and `ready` + `autonomous`, invoke `Work on ready tasks`. Verify one linked draft PR with actual test output. If tests cannot run, record the blocker.
4. **Manual implementation.** Reproduce the crash, redeliver the event and inspect the effect count. Implement recovery and keep the failing scenario as a regression test. Explain which assumption would break the guarantee.

Move on when the recovery test demonstrates the stated guarantee and the PR records what the agent verified. Treat any dispatch blocker separately so hands-on work can continue.

## Agentic engineering

### Demonstrated

- [x] [Capture and refine a draft issue across text sessions](https://github.com/keveri/engineering-lab/issues/1) while preserving earlier decisions.
- [x] Complete a connector-only documentation change through a scheduled run and open a [draft PR](https://github.com/keveri/engineering-lab/pull/5).
- [x] Revise the existing branch after an [owner conversation comment](https://github.com/keveri/engineering-lab/pull/7#issuecomment-8306915772) and document the [revision workflow](https://github.com/keveri/engineering-lab/pull/9).

### Check during normal use

- [ ] Verify the existing subscription against the [merged prompt](docs/automation.md). A merge does not update the live task.
- [ ] Verify draft, manual and assisted issues are skipped and repeat dispatch creates no duplicate PR.
- [ ] Check inline comments and submitted reviews separately. Verify unrelated, duplicate or superseded feedback causes no extra change.
- [ ] Capture the first failed agent run and add a regression check.
- [ ] Revisit ADR-001 after two weeks or sooner if work is lost or duplicated. Direct delegation to a separate Codex Cloud worker remains unverified.

## Software engineering and system design

- [ ] Reproduce a performance bottleneck under load, diagnose it with telemetry and compare measurements before and after the fix.

## Production AI

- [ ] Build a repeatable evaluation with representative examples and known failure cases.
- [ ] Compare two implementations on quality, latency and cost. Use a trace to explain a failure.

## Technical problem solving

- [ ] Complete a timed AI-assisted coding challenge and explain how the solution was verified.
- [ ] Defend a system design and adapt it when a constraint changes.
