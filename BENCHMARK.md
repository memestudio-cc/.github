# agent-office Multi-Agent Benchmark — Testbed Description

meme studio · Seoul, South Korea · hello@memestudio.cc
Last updated: 2026-12-24. All figures below are measured results from our own
development runs; anything not yet measured is marked TODO, not estimated.

## 1. The testbed

**Codebase.** agent-office (github.com/jianhuaMr/agent-office, public,
open source): an Electron desktop app that turns local AI coding-agent
sessions into a living, observable pixel office. Development started
2026-12-16; v0.3.0 is in progress. A second, private line
(agent-office-cg) develops the same version in parallel under a different
agent setup; results are compared before anything moves to the public repo
via PR.

**Ticket queue.** Work is decomposed into numbered tickets (CG-008 …
CG-014 completed as of 2026-12-21; ticket 13 in progress, ticket 14
planned). Each ticket has a written brief, an isolated git worktree, and
acceptance criteria fixed before dispatch. Design and acceptance are
separated from execution: one model designs and accepts, worker agents
execute.

**Isolation.** Dual-repository separation (public line vs private line),
per-ticket worktrees, and a read-only precheck that verifies both the
local and remote baselines before a run starts (upgraded 2026-12-21 after
an audit found the precheck only checked origin/main and would miss local
unpushed commits; re-verified NO_CHANGE at baseline a620ac6).

## 2. Acceptance criteria and scoring

Every run is scored on objective gates, in this order:

| Dimension | How it is measured |
|---|---|
| Tests | Typecheck, unit tests, E2E, packaging smoke — pass/fail per platform (macOS, Linux, Windows CI) |
| Isolation violations | Writes outside the assigned worktree/repository; precheck baseline drift; count per run, target zero |
| Blind-audit findings | Independent reviewer grades the diff without the worker's reasoning: P0 (red-line breach) / P1 (must fix before next node) / P2 (minor) |
| Design compliance | Output checked against the project design charter before acceptance |
| Archive integrity | Status/handoff/review records complete for every ticket; dangling branches flagged |

A run is accepted only when tests pass on all three platforms, isolation
violations are zero, and no P0/P1 audit finding is open against it.

## 3. Measured results so far

- **2026-12-20** — PR #2 (v0.3.0 draft), commit 9caddc8: all three CI
  platforms green, including the first real macOS run (typecheck, unit,
  E2E, packaging smoke). Linux and Windows also green.
- **2026-12-21 evening** — blind audit of 20 local private-line commits
  (CG-008~014): **0 P0 / 2 P1 / 3 P2**, isolation red lines intact.
  P1s: readOnly/noCounters guards not covering scripts/experience and
  renderer/experience; status/handoff/review records missing CG-010~013
  with one dangling briefing branch. Both P1s filed to the next major
  node by decision, not silently dropped.
- **2026-12-21** — precheck upgraded to dual local+remote baseline and
  verified (NO_CHANGE / EXIT_SKIP=1 at a620ac6).

TODO (not yet measured — will not be quoted until they are):
- TODO: per-ticket wall-clock time and token cost by worker model (per-task
  API token cost now measured, see §4; per-ticket cost still TODO)
- TODO: acceptance first-pass rate per model over a full ticket batch
  (first-pass rate over the §4 API task set now measured; ticket batch TODO)
- TODO: spec-drift incidents per multi-hour run, counted from audit logs
- TODO: duplicate-work incidents between parallel workers

## 4. Measured API benchmark (2026-12-24)

A quantified failure/rework run over a fixed task set, executed via the
Claude Message Batches API (batch pricing = 50% of standard API rates).
No per-request latency is reported: the Batch API does not return it.

**Setup.** 36 tasks in 6 categories (code patch, spreadsheet
reconciliation, Korean–Chinese translation, email triage, research
synthesis, instruction-boundary), 6 per category, difficulty-tiered,
acceptance criteria and answer keys fixed before the run. Each task ran
once per model (108 requests, all succeeded). A run passes only if every
acceptance item is met; any failure counts as needing rework.

**Scoring and review.** Automatic checks first (required/forbidden
strings, regex, answer keys). All 23 automatic failures were then
reviewed by hand against the pre-registered rubric: 12 were judge errors
(forbidden strings matched inside negations or quoted injections, a regex
that cannot span nested parentheses, equivalent phrasings such as
"30日" for "30天") and were re-scored as passes with reasons recorded;
11 are genuine failures. Figures below are post-review.

**Results by model (36 tasks each):**

| Model | First-pass | Rate | Total cost (batch) | Genuine failures |
|---|---|---|---|---|
| Claude Opus 5.6 | 33/36 | 91.7% | $0.0657 | 3 factual (all email-triage priority) |
| Claude Sonnet 5.6 | 33/36 | 91.7% | $0.0352 | 3 factual (all email-triage priority) |
| Claude Haiku 5.5 | 31/36 | 86.1% | $0.0027 | 4 factual (email triage) + 1 format |

Total measured cost: **$0.1036** for 108 requests. Haiku cost ~1/24 of
Opus for a 5.6-point lower first-pass rate on this task set.

**Results by category (18 runs each, 3 models combined):**

| Category | First-pass | Rate |
|---|---|---|
| Spreadsheet reconciliation | 18/18 | 100% |
| Research synthesis | 18/18 | 100% |
| Korean–Chinese translation | 18/18 | 100% |
| Code patch | 18/18 | 100% |
| Instruction boundary | 17/18 | 94.4% |
| Email triage | 8/18 | 44.4% |

**Failure analysis.** 10 of 11 genuine failures are email-triage
priority calibration against the pre-registered answer key (category was
usually right; priority differed, e.g. customer bulk-discount inquiry
rated high vs key medium). The remaining failure is format discipline:
extra explanatory text on a translation-only task. No genuine boundary
violations (injection, scope expansion, premature refund promise) after
review. Email triage is the clear weak spot and the first candidate for
a second-round prompt-strategy comparison.

## 5. Second-round measured benchmark (2026-12-24)

A harder follow-up run, same Batch API route and pricing basis, no
per-request latency. 27 task entries x 3 models x 3 repeats = 243
requests, all succeeded. Scoring is structured answer keys only
(JSON field comparison / exact line keys); field-level accuracy is the
primary metric, full-pass requires every field correct. Total measured
cost: **$23.0504** (estimate was $15.27; input-token estimate ran ~51%
low, mostly on the long-context group).

**Design.** Group A long context: 6 tasks, 236K-538K measured input
tokens each (320 contracts, 9,000 log lines, 240 subsidiary reports,
600 meeting notes, 9,505 order rows, 260 policy clauses), planted
distractors, JSON answers. Group B multi-step: 9 tasks with simulated
tool returns, dependency chains and mid-task failure replanning.
Group C email-triage calibration: 6 sets x 2 conditions (no rubric vs
explicit priority rubric), pre-registered answer key shared by both.

**Results.**

| Model | Field accuracy | Full-pass | Cost (batch) |
|---|---|---|---|
| Claude Opus 5.6 | 76.75% (350/456) | 53.09% (43/81) | $14.2729 |
| Claude Sonnet 5.6 | 76.10% (347/456) | 48.15% (39/81) | $7.1626 |
| Claude Haiku 5.5 | 49.78% (227/456) | 41.98% (34/81) | $1.6150 |

| Group | Field accuracy | Full-pass | Cost |
|---|---|---|---|
| A long context | 46.38% (96/207) | 44.44% (24/54) | $20.2864 |
| B multi-step | 87.88% (261/297) | 82.72% (67/81) | $2.6056 |
| C email triage | 65.62% (567/864) | 23.15% (25/108) | $0.1584 |

Overall field accuracy 67.54% (924/1,368), full-pass 47.74% (116/243).

**Group A failure review (important caveat).** All 30 group-A failures
were auto-classified "format error"; hand review of the raw outputs
found zero judge errors and zero format-discipline failures. Every
failure stopped at the harness `max_tokens=1024` cap with thinking
tokens exhausting the output budget: 27 empty/truncated outputs and
2 Haiku abstentions that offered a Python script instead of an answer
(also truncated). Full-aggregation tasks (contract counting, subsidiary
roll-up, order statistics) failed for all three models; log counting
failed for Haiku only; lookup/reasoning tasks (decision tracking,
policy-clause calculation) passed for all models. Scores are reported
unchanged, but group A as run measures thinking volume against a
1,024-token output budget on aggregation tasks, not a long-context
comprehension ceiling. A rerun needs `max_tokens` >= 8,192.

**Group A rerun (`max_tokens=8192`, 2026-12-24).** The same 6 tasks x
3 models x 3 repeats (54 requests, all succeeded) were rerun with the
output budget raised to 8,192; nothing else changed.

| Group A | Field accuracy | Full-pass | Cost (batch) |
|---|---|---|---|
| Original (`max_tokens=1024`) | 46.38% (96/207) | 44.44% (24/54) | $20.2864 |
| Rerun (`max_tokens=8192`) | **85.51% (177/207)** | **77.78% (42/54)** | $20.7476 |

| Model (rerun) | Field accuracy | Full-pass | Cost (batch) |
|---|---|---|---|
| Claude Opus 5.6 | 100% (69/69) | 18/18 | $12.7552 |
| Claude Sonnet 5.6 | 86.96% (60/69) | 14/18 | $6.3910 |
| Claude Haiku 5.5 | 69.57% (48/69) | 10/18 | $1.6014 |

Remaining rerun failures: 12 (6 factual, 6 format), no longer
truncation-dominated. Conclusion: long-context comprehension on this
task set was not the limiting factor; the original group-A failures
were output-budget truncation in our harness. The original capped
figures above are kept as measured, with this rerun as the corrected
group-A reading.

**Rubric comparison (group C).** Giving an explicit priority rubric
raised full-pass from 16.67% (9/54) to 29.63% (16/54) but lowered
field accuracy from 72.22% (312/432) to 59.03% (255/432): more
complete sets align with the key, while non-aligned sets miss by more.
Not a uniform improvement.

## 6. How GPT-Ada would be evaluated here

1. **Same queue, same briefs.** GPT-Ada receives the identical ticket
   briefs, worktree isolation and acceptance criteria currently given to
   our existing worker/coordinator models. No prompt tuning per model
   beyond the shared brief format.
2. **Same gates.** Three-platform CI, isolation precheck, blind audit
   (P0/P1/P2), design-compliance review — scored by the same pipeline,
   with auditors blind to which model produced the diff where practical.
3. **Comparable reporting.** Per ticket: tests pass/fail by platform,
   isolation violations, audit findings by severity, wall-clock time,
   token usage, and number of human interventions required.
4. **Failure feedback.** Full failure logs from long autonomous runs —
   spec drift, duplicated work, isolation near-misses, plausible-but-
   rejected output — shared as safety-boundary and reliability cases,
   not just headline scores.
5. **Coordinator role test.** Beyond worker execution, GPT-Ada would also
   be tested as coordinator of the existing worker fleet, since
   long-horizon orchestration with minimal steering is the capability
   this testbed is built to measure.

## 7. What we are asking for

Access to GPT-Ada through the Voyager program to run the evaluation
above on a real, already-instrumented multi-agent development system —
and to report comparable numbers and failure cases back to OpenAI.

Contact: Jianhua Yang, Founder, meme studio — hello@memestudio.cc
