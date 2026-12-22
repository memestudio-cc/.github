# agent-office Multi-Agent Benchmark — Testbed Description

meme studio · Seoul, South Korea · hello@memestudio.cc
Last updated: 2026-12-22. All figures below are measured results from our own development runs; anything not yet measured is marked TODO, not estimated.

## 1. The testbed

**Codebase.** agent-office (github.com/jianhuaMr/agent-office, public, open source): an Electron desktop app that turns local AI coding-agent sessions into a living, observable pixel office. Development started 2026-12-16; v0.3.0 is in progress. A second, private line (agent-office-cg) develops the same version in parallel under a different agent setup; results are compared before anything moves to the public repo via PR.

**Ticket queue.** Work is decomposed into numbered tickets (CG-008 … CG-014 completed as of 2026-12-21; ticket 13 in progress, ticket 14 planned). Each ticket has a written brief, an isolated git worktree, and acceptance criteria fixed before dispatch. Design and acceptance are separated from execution: one model designs and accepts, worker agents execute.

**Isolation.** Dual-repository separation (public line vs private line), per-ticket worktrees, and a read-only precheck that verifies both the local and remote baselines before a run starts (upgraded 2026-12-21 after an audit found the precheck only checked origin/main and would miss local unpushed commits; re-verified NO_CHANGE at baseline a620ac6).

## 2. Acceptance criteria and scoring

Every run is scored on objective gates, in this order:

| Dimension | How it is measured |
|---|---|
| Tests | Typecheck, unit tests, E2E, packaging smoke — pass/fail per platform (macOS, Linux, Windows CI) |
| Isolation violations | Writes outside the assigned worktree/repository; precheck baseline drift; count per run, target zero |
| Blind-audit findings | Independent reviewer grades the diff without the worker's reasoning: P0 (red-line breach) / P1 (must fix before next node) / P2 (minor) |
| Design compliance | Output checked against the project design charter before acceptance |
| Archive integrity | Status/handoff/review records complete for every ticket; dangling branches flagged |

A run is accepted only when tests pass on all three platforms, isolation violations are zero, and no P0/P1 audit finding is open against it.

## 3. Measured results so far

- **2026-12-20** — PR #2 (v0.3.0 draft), commit 9caddc8: all three CI platforms green, including the first real macOS run (typecheck, unit, E2E, packaging smoke). Linux and Windows also green.
- **2026-12-21 evening** — blind audit of 20 local private-line commits (CG-008~014): **0 P0 / 2 P1 / 3 P2**, isolation red lines intact. P1s: readOnly/noCounters guards not covering scripts/experience and renderer/experience; status/handoff/review records missing CG-010~013 with one dangling briefing branch. Both P1s filed to the next major node by decision, not silently dropped.
- **2026-12-21** — precheck upgraded to dual local+remote baseline and verified (NO_CHANGE / EXIT_SKIP=1 at a620ac6).

TODO (not yet measured — will not be quoted until they are):
- TODO: per-ticket wall-clock time and token cost by worker model
- TODO: acceptance first-pass rate per model over a full ticket batch
- TODO: spec-drift incidents per multi-hour run, counted from audit logs
- TODO: duplicate-work incidents between parallel workers

## 4. How GPT-Ada would be evaluated here

1. **Same queue, same briefs.** GPT-Ada receives the identical ticket briefs, worktree isolation and acceptance criteria currently given to our existing worker/coordinator models. No prompt tuning per model beyond the shared brief format.
2. **Same gates.** Three-platform CI, isolation precheck, blind audit (P0/P1/P2), design-compliance review — scored by the same pipeline, with auditors blind to which model produced the diff where practical.
3. **Comparable reporting.** Per ticket: tests pass/fail by platform, isolation violations, audit findings by severity, wall-clock time, token usage, and number of human interventions required.
4. **Failure feedback.** Full failure logs from long autonomous runs — spec drift, duplicated work, isolation near-misses, plausible-but-rejected output — shared as safety-boundary and reliability cases, not just headline scores.
5. **Coordinator role test.** Beyond worker execution, GPT-Ada would also be tested as coordinator of the existing worker fleet, since long-horizon orchestration with minimal steering is the capability this testbed is built to measure.

## 5. What we are asking for

Access to GPT-Ada through the Voyager program to run the evaluation above on a real, already-instrumented multi-agent development system — and to report comparable numbers and failure cases back to OpenAI.

Contact: Jianhua Yang, Founder, meme studio — hello@memestudio.cc
