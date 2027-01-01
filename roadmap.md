# Engineering roadmap

Work through the outcomes in priority order. Link a pull request, test result or design note when marking an outcome complete. Track implementation tasks in the repository that owns the code.

## 1. Agentic engineering

- [x] [Capture and refine a draft issue across text sessions](https://github.com/keveri/engineering-lab/issues/1) while preserving earlier decisions.
- [ ] Resume a draft by voice in a fresh session, save one decision and verify the updated body and labels on GitHub.
- [ ] Use GitHub Actions to turn a small, approved `ready` + `autonomous` issue into a tested pull request for human review.
- [ ] Verify that drafts, manual tasks and assisted tasks never trigger autonomous work. Check that repeated events do not produce duplicate pull requests.
- [ ] Review a failed run and add a regression check for the failure.

## 2. Software engineering and system design

- [ ] Design a retryable workflow and demonstrate how it handles duplicate delivery and partial failure.
- [ ] Reproduce a performance bottleneck under load, diagnose it with telemetry and compare measurements before and after the fix.

## 3. Production AI

- [ ] Build a repeatable evaluation with representative examples and known failure cases.
- [ ] Compare two implementations on quality, latency and cost. Use a trace to explain a failure.

## 4. Technical problem solving

- [ ] Complete a timed AI-assisted coding challenge and explain how the solution was verified.
- [ ] Defend a system design and adapt it when a constraint changes.
