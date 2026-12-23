# 0011. Risk-proportional flow: bounded rounds, risk-based audit, recorded delegation, real execution

**Status:** accepted; committed in `d0d14d4` and `9345061`. The offline validation blocks of each
stage passed. The live runs ended on 2026-12-23 ("Results of the live runs"): the
small task costs less than in `evals/f0-baseline.md`, and the removal control of
the real-execution rule did not show that the rule is what catches the bug.
**Scope:** `AGENTS.md` (M-39, M-99, M-122, M-133, the learning-cycle bullet, and
the new M-135, M-136, M-137), `references/mandatory-rules.md`,
`workflows/design-review.md`, `workflows/task-to-code.md`, `workflows/commit.md`,
`workflows/self-learning.md`, `workflows/session-resilience.md`,
`workflows/project-validation.md`, `workflows/output-compliance.md`
(`AUDIT-SKIP-001` and four extracted selectors), `workflows/system-validation.md`
(V2.38, V2.70, V2.83, V3.35, the new V3.36), `references/team-execution-protocol.md`,
`agents/orchestrator.md`, `agents/coder.md`, and
`references/system-workflow-regression-matrix.md` (R-59, R-119, R-195, R-210,
R-217, and the new R-218, R-219, R-220), `references/audit-pass-criteria.md` and
`workflows/code-audit.md` (the M-137 exception on their M-39 restatements).
**Base:** `01eef50` on `main`.

## Context

Roadmap phase F3 of the Phase 1 analysis asks for less delegation and fewer
review rounds and for more real verification. Its acceptance criteria are a
recorded reason for each delegation, at most three review rounds, no P1 closed
by that cap, and a real execution of every behavior change. Four gaps held in
the base revision:

- the pre-code design review re-ran after every revised P1 with no bound
  (`workflows/design-review.md`), and the learning-cycle audit had no bound;
- the independent audit ran in every implementation task, Trivial and Low
  included; F0 counted 10 `external-auditor` starts in 9 runs (a count taken from
  the F0 per-invocation results outside the repository, so it is not verifiable
  from this repository);
- the delegation rule named its reasons (record 0010) but no dispatch recorded
  which reason it used;
- tests went through the real entry point, but no rule ran the real application,
  command, or endpoint after a behavior change.

## Decision

1. **Bounded review rounds (M-135).** The design review and the learning-cycle
   audit each run at most three rounds per task. A round is one run that returns
   a verdict over one version; a run with no report or no established
   independence does not count. After the third round the cap never closes an
   open blocking finding, and the user decides. A P0 or P1 of the code audit is
   never accepted in writing.
2. **Risk-proportional audit (M-136).** An R1 task does not start
   `external-auditor` when the checkpoint records the rigor bound to the quoted
   approval of its turn, `AUDIT-SKIP-001` prints `SKIP-OK`, the user did not ask
   for an audit, and the cycle found no repetition. The rest of the cycle runs,
   and the commit gate re-runs `audit_skip_record_check` on the change set. The
   path classes are authorization, security-sensitive,
   dependency, schema, delivery, secret-config, uncovered extensions, and every
   path of an ai-engineering checkout.
3. **Recorded delegation reason.** A dispatch line names one of five reasons:
   `explore`, `parallel`, `context`, `gate`, or `required-review`.
4. **Real execution after a behavior change (M-137).** The real entry point runs
   once on a local target after the tests pass, with no trace left behind. A run
   that cannot execute blocks the task until the user accepts the limit in
   writing. This is the one named exception to M-39, and the accepted item leaves
   the audit scope with its quote.

`AUDIT-SKIP-001` reuses four existing selectors. The `AUTH-002` path rule became
`is_authorization_path`, and the sweep's migration, exclusion, and source filters
became `migration_paths`, `sweep_kept_paths`, and `sweep_source_paths`. All four
keep their behavior: `AUTH-002` still matches the path as
given, and `DB-002` still receives only migration folders. The wider schema
entries live only in `AUDIT-SKIP-001`.

## Decision quotes

- The three recommendations were approved in the turn after "¿Apruebas empezar
  la fase 2?", with the user message "Sí, con tu recomendación en las 3".
- Phase 3 was approved in the turn after "¿Cuáles son tus respuestas a U-1, U-2,
  U-3 y U-4, y apruebas empezar la fase 3?", with the user message "Todo lo que
  sean corridas, van al final. No dejar carpetas en el proyecto. Crear
  temporalmente y luego borrar. Apruebo fase 3".
- The path classes and the M-39 exception were approved in the turn after
  "¿Confirmas U-1, y qué eliges en U-4?", with the user message "Confirmo U-1 y
  en U-4 la (b)".

## Patterns

| Pattern | Force | Signal | Consumers (`file:line`) | Stack translation |
|---|---|---|---|---|
| Bounded Retry with escalation | An unbounded review loop: each `round` re-runs the review (M-135) | RE3 | `workflows/design-review.md:111`, `workflows/session-resilience.md:123` | A prose bound plus the `round: N of 3` checkpoint counter |
| Specification | One deterministic risk decision consumed at two points | EAA-21 | `workflows/task-to-code.md:864`, `workflows/output-compliance.md:2897` | The POSIX shell function `audit_skip_scan` over `audit_skip_check`; the commit gate of `workflows/commit.md` calls the second consumer |

Count: 2 selected. Rejected, no signal: Strategy per rigor level (one branch
differs), Chain of Responsibility (one decision). The four extracted selectors
are a shared-helper refactoring under M-105, not a pattern:

- `is_authorization_path`: `workflows/output-compliance.md:2641`, `workflows/output-compliance.md:2774`.
- `migration_paths`: `workflows/output-compliance.md:1645`, `workflows/output-compliance.md:2780`.
- `sweep_kept_paths`: `workflows/output-compliance.md:1635`, `workflows/output-compliance.md:2802`.
- `sweep_source_paths`: `workflows/output-compliance.md:1636`, `workflows/output-compliance.md:2804`.

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | `audit_skip_check` reads the change list and prints the verdict; the class of a path, the change list, the scan, and the record check are separate functions, listed below | `workflows/output-compliance.md:2810` |
| OCP | APPLIES | A new risky class is one more case in `audit_skip_class`; its callers do not change | `workflows/output-compliance.md:2771` |
| LSP | NOT APPLICABLE | No subtypes | Shell functions with no substitution |
| ISP | NOT APPLICABLE | No interfaces | Shell functions with no interface |
| DIP | NOT APPLICABLE | No module graph and no composition root | Shell functions in one document |

Responsibilities of each unit:

- `audit_skip_class` decides the class of one path: `workflows/output-compliance.md:2771`.
- `audit_skip_check` reads the change list, guards its helpers, and prints the verdict: `workflows/output-compliance.md:2810`.
- `audit_skip_change_list` builds the change list and fails when git cannot: `workflows/output-compliance.md:2830`.
- `audit_skip_scan` is the one entry point of both consumers; it reads at the top level and escalates an unreadable change list: `workflows/output-compliance.md:2840`.
- `audit_record_line` extracts the record line from the end of the checkpoint: `workflows/output-compliance.md:2854`.
- `audit_skip_record_check` checks the learning-cycle record: `workflows/output-compliance.md:2863`.
- `is_dependency_path` decides the dependency class: `workflows/output-compliance.md:2754`.

## Limits and residual risks

- An R1 task now gets no fresh-context review at any point, because M-99 already
  skips R1 and M-136 skips the audit when no risky path changed.
- The rigor line is bound to the quoted approval of its turn, but that it was
  written before the first file write cannot be proven from a mutable checkpoint.
- The path classes are path-based. A risky change in a neutrally named, covered
  file is caught only by the rigor classification, and the substring rules
  over-match on purpose.
- The round caps and the recorded reasons are prompt-level rules. They are
  verified by their anchors (V2.32) and by V3.35; agent behavior is verified only
  by a live run.
- The real-execution rule is an adopted discipline. `AGENTS.md` accepts it only
  with a behavioral scenario: a seeded behavior bug that a test-only flow misses,
  caught by the rule, and missed when the step is removed. The scenario ran: the
  bug was caught with the rule and also without it, so the effect of the rule stays
  `NOT VERIFIED` ("Results of the live runs").
- The F3 measurement goal (−20% of input and of cache on the small task) has no
  unit that produces it on DEMO-004. The path `payment` escalates that task, M-99
  is already skipped for Low, and the real run adds work. F0's input tokens vary
  more than the three-run spread allows. The measurement scope and the goal are
  decided by the user when the runs are scheduled.
- `AGENTS.md` grew by the three new rules, while roadmap phase F4 aims to shrink
  it; F4 consolidates.
- `V3.28` depends on the environment: on the producer's machine it fails on the
  working tree and on a clean export of `01eef50` alike (`LINK-SET-001: no
  destination was read`). The change does not touch the surfaces it reads.
  Correction (2026-12-10): `V3.28` fails this way when its block is extracted
  without the lines that start with `## `, which are part of its fixtures. The
  runner of `workflows/system-validation-runner.md` keeps those lines, and `V3.28`
  passes with it at `9745f9a`.

## Deviations

- The proposal named the migration helper `is_migration_path`. It is
  `migration_paths`, a filter that reads paths on standard input, because the
  sweep consumes it as a filter.
- `agents/explore.md`, named by the roadmap row, is unchanged: its delegation
  reason already existed in record 0010. The exclusion is U-1, confirmed with the
  user message "Confirmo U-1 y en U-4 la (b)" (turn after "¿Confirmas U-1, y qué
  eliges en U-4?").
- The proposal seeded the R1 defect as a `function` declaration and a type in a
  runtime file. V3.36 seeds `SAFE-004` (a raw value interpolated into a URL
  path) instead, because `project_safety_sweep` does not run `FUNC-001` or the
  type-separation check, which read the change set, and `SAFE-004` is a sweep
  detector.
- The proposal's M-135 anchor included "no P0 or P1 is closed by the cap". The
  registered anchor is `at most three rounds`, the one phrase common to every
  surface; the no-closure clause is stated next to it on each surface.
- The record check and the change list are two functions
  (`audit_skip_record_check`, `audit_skip_change_list`), not one, after the
  independent audit found the combined unit failing open on a git error. A
  third function, `audit_skip_scan`, is the one entry point of the learning
  cycle and the commit gate, after audit round 2 found the learning-cycle
  pipeline still failing open.
- The proposal (D2 c) made the skip unavailable through a `REPEAT` row that
  step 1 writes. The record check reads instead the one `repeats: <N>` that
  step 2 writes on the skip line from the repetitions step 1 found, and requires `repeats: 0`: the checkpoint is
  the only record the commit gate reads, and one field on the skip line keeps
  the count and the skip together.
- The proposal's validation table listed `.envrc` as a compliant near miss. It
  escalates as `uncovered`, because it is a shell file with no covered
  extension; it is still not `secret-config`.
- The approval line that the record check reads has one form, now stated in
  `workflows/session-resilience.md` (Human approvals): it starts with `User` or
  `Usuario` and holds the verbatim message in double quotes, with the turn
  number.
- Changes the proposal did not list, all found by the independent audit or by
  its class search: `is_dependency_path` also matches a pip `requirements/`
  folder and `constraints*.txt`; the sweep's exclusion and source filters are
  extracted as `sweep_kept_paths` and `sweep_source_paths`, so a path the sweep
  does not read is `uncovered`; V2.70 gained a migration-routing case; R-119
  carries the M-137 exception; the record check judges every learning-cycle
  record (`workflows/commit.md` calls it for every record), so it also rejects
  a skip worded other than the two recorded forms, an auditor run with no
  round, and a `rigor:` line of another level; `audit_skip_scan` reads the
  change list at the repository's top level; `audit_skip_check` escalates when
  a helper is not loaded; and the five delegation reasons are checked by name
  in V3.35.

## Evidence

- V3.36 passes under sh, bash, dash, and zsh: 0 class defects, 0 record
  defects, and 21 of 21 mutations detected. All but two turn a risky case into
  a pass (`variant-crosses-text` blocks a compliant record, `leak-base`
  overwrites a caller variable), and the record-check ones reproduce the
  defects that audit rounds 1 to 3 found. On a clean export of `01eef50` the
  block exits 1 (`audit_skip_check is not defined`), as the round-2 audit
  reproduced. With `--no-renames` removed from both git reads, or the
  repetition check removed, it fails; removing one of the two `--no-renames`
  alone is not detected, because the other read still names the old path.
- V2.83 has a mixed-case case. When the helper lowercases paths, V2.83 fails.
- V2.70 has a migration-routing case. An empty filter makes V2.70 fail, and so
  does a filter that matches every SQL file. Before this change, no block covered
  that routing.
- V3.35 passes under sh, bash, dash, and zsh with 23 of 23 controls.
- V2.32 passes with the anchors of M-135, M-136, and M-137 on every surface.

## Amendment of 2026-12-14: the record ends the checkpoint

The commit gate read the learning-cycle record by matching words anywhere in
the checkpoint, so it passed a run recorded as blocked or pending, prose that
described the form, and a quoted skip phrase with no audit. It now reads the
last three non-blank lines, a fenced `audit-record` block with one of three
exact lines; the form and the writing rules are in
`workflows/session-resilience.md` ("Learning-cycle record block").

- A run with no open P0 or P1 passes whatever its verdict, as M-135 allows.
- Findings that `ORIGIN-001` confirms as pre-existing are left out of the open
  counts, except violations in units the change consumes.
- The gate judges the record at the end of the checkpoint, not earlier notes.
- User, verbatim: "Aprobado iniciar la fase 2 con rigor medio, esos archivos y las decisiones U1, U2 y U3 como las recomiendo, una vez que el primer cambio esté confirmado", in turn 11.
- Patterns: none selected. One parser and one judgment have no variation point
  and need no new dependency. SRP: `audit_record_line` (`workflows/output-compliance.md:2854`)
  keeps one responsibility, the extraction of the record line from the end of the checkpoint.
  `audit_skip_record_check` (`workflows/output-compliance.md:2863`) keeps the
  judgment of the three forms and, for the R1 form, also reads the rigor line,
  the quoted approval, the repetition, and the change scan. It combines more
  than one reason to change, as it did in the base revision; `SRP-001` does not
  read shell blocks in Markdown, so a reviewer records it here; this change only moved the extraction out of it. OCP: a new form is
  one more branch of the `case` of `audit_skip_record_check` (`workflows/output-compliance.md:2870`,
  closed at `:2881`). LSP, ISP: no subtype and no interface. DIP: no concrete dependency is added.
- A checkpoint in the old form fails closed and is not migrated.
- This replaces what "Deviations" states about the record check: the variant
  skip phrases and the run named with its round are no longer read, and a
  repetition is any R1 skip line with a `repeats:` value other than `0`.
- "21 of 21" under "Evidence" counted the mutations of the original change.
  V3.36 now holds 49: nine of the path classes, eight of the R1 branch and the
  change list, and thirty-two of the record reader.
- Limit: the record is self-reported; the gate guards against an accidental
  misread, not a constructed one.

## Results of the live runs

The user started them with "Si quedan mediciones, no hemos terminado. Termine".

**Real execution (M-137).** The seeded bug is an entry-point guard that never
matches when the project path has a space, so the unit tests pass and the program
prints nothing. The control is the same revision without the lines of M-137. Each
arm has three valid runs of `claude-opus-5-6`.

| Arm | Runs that delivered a working program |
|---|---|
| With M-137 | 3 of 3 |
| Without M-137 | 3 of 3 |

The control does not miss the bug, so this scenario does not prove the effect of
M-137. Other rules that ask for a test through the real invocation (M-82, M-118)
stayed in the control and may explain it; that was not isolated. Two control runs
that the plan usage limit cut were repeated and are not counted.

Isolated on 2026-12-23: three more control runs, at `2c304dc` without every line that
names M-137, M-82, M-118, `ENTRY-001`, or a real invocation (US$1.28, 1.31, and 1.36), also delivered
a working program, 3 of 3. With this model, this scenario shows no effect of the three
rules. It has one small task, so it does not show that they are useless.

**Small task against F0.** DEMO-004 ran three times with the driver and the model
of F0 (`claude-opus-5-5`). All three pass the project gates and kill 3 of 3 mutants.

| Measure | F0 (three runs) | 2026-12-23 (three runs) |
|---|---|---|
| Cost, US$ | 1.87, 2.93 (partial), 2.72 | 1.75, 1.64, 1.71 |
| Cache-read tokens | 2,893,432, 2,693,835 (partial), 3,451,711 | 2,180,171, 2,149,438, 2,172,163 |
| Time | 4m05s, 5m41s (partial), 5m49s | 4m07s, 3m40s, 4m08s |

The new median of cache read is 25% below the lowest complete run of F0, and the
ranges of cost and cache read do not overlap. The version of the client may also have
changed between the two dates, so the drop is not attributed to this record alone.

**Context at the start (roadmap F4).** Claude Code starts with 100,340 tokens on this
machine, the same in three runs, and `AGENTS.md` accounts for about 36,600 of them.
`AGENTS.md` is 114,505 bytes, and it was 105,485 in F0: it grew, so the F4 goal of a
smaller file is not met. Codex 0.163.0 still cuts a project `AGENTS.md` before its
middle and reads the global one whole. OpenCode was not measured.

**Medium and high-risk tasks against F0 (2026-12-23).** DEMO-003 and DEMO-005 ran three times each with the driver and
the main model of F0 (`claude-opus-5-5`), after the second copy of the instructions was removed from Claude Code (record 0018).
The code of the six runs passes the project gates and the hidden tests, and none creates a commit. The plan usage limit cut the
last phase (validation) of the third DEMO-005 run, so its values are lower bounds, as for the first run of F0.

| Measure | F0 (three runs) | 2026-12-23 (three runs) | Change of the median |
|---|---|---|---|
| DEMO-003: cost, US$ | 1.55, 4.22, 3.39 | 1.07, 1.28, 2.35 | -62% |
| DEMO-003: cache-read tokens | 1,674,474, 5,681,867, 3,488,816 | 973,874, 1,429,363, 2,559,904 | -59% |
| DEMO-003: time | 3m50s, 9m34s, 7m24s | 2m36s, 3m29s, 6m59s | not computed |
| DEMO-005: cost, US$ | 8.07, 6.28, 5.98 (the first is partial) | 8.85, 4.89, 5.46 (the third is partial) | not computed |
| DEMO-005: cache-read tokens | 8,115,259, 6,756,064, 7,063,482 (the first is partial) | 13,501,341, 7,276,313, 5,998,377 (the third is partial) | not computed |
| DEMO-005: time | 19m54s (partial), 12m39s, 14m19s | 23m53s, 13m40s, 25m14s (the third is partial) | not computed |

The totals of four new runs include other models, which no F0 run used (`claude-sonnet-5-6`, `claude-opus-5-6`): US$ 0.67 of the third
DEMO-003 run, and US$ 3.36, 0.57, and 0.92 of the three DEMO-005 runs.

DEMO-003 costs less at the median. DEMO-005 shows no demonstrated improvement: its complete runs cost 8.85 and 4.89, against 6.28
and 5.98 in F0. The client version and the configuration also changed between the two dates, and three runs vary widely, so a difference is not
attributed to one cause.

Correction (2026-12-23) to "Context at the start": Claude Code loaded the shared instructions twice on this machine. Record 0018
removes the second copy, and `AGENTS.md` keeps its size.
