# 0012. A failing detector is never silent: the sweep wrapper, the changed-value detector, and the claim-name boundary

**Status:** accepted; committed in `9345061`. The offline runner of 2026-12-22 ran 110 blocks: 105 `PASS`, 2 `LIMIT`, 3 `REVIEW`, 0 `FAIL`. It includes V3.38, V3.39, V3.40,
V3.04, and V2.78. The sweep over the change set ran the same day: every `FAIL` it printed is on a line or a condition of the
base revision.
**Scope:** `workflows/output-compliance.md` (the new `sweep_run` section, `project_safety_sweep`, `changed_value_candidates`,
`changed_value_check`, `claim_check`, and two `awk` redirections), `workflows/system-validation.md` (V2.73, V2.74, V2.78,
V2.81, V2.82, V2.83, V2.86, V2.99 for its GATE-002 and CLAIM-002 lines, V3.03 for its TYPE-001 line, V3.04, and the new V3.38,
V3.39, and V3.40), `workflows/commit.md` (two clauses), `references/subagent-projection.md` (one citation),
`references/system-workflow-regression-matrix.md` (R-222, R-223, R-224), and this record.
**Base:** `a4cd839` on `main`, stacked on the uncommitted change to the record reader (`docs/decisions/0011-risk-proportional-flow.md`):
four of these files hold hunks of that change, so the commit text names hunks.

## Context

Four defects were found in the roadmap analysis of the compliance detectors:

1. A detector that fails inside, for example an `awk` that is missing or has a syntax error, prints nothing, and the sweep
   reads a silent detector as a clean one. Two sweep-called detectors also hid the `awk` error on purpose with `2>/dev/null`.
2. `changed_value_check` (`SCOPE-002`) read the added lines after the removed ones of each hunk, so a number that reappeared in
   the same hunk was still a candidate; it reported one number for each removed line; it matched the manifest with a regular
   expression built from the path, so a value right after the path never matched, a dot in the path matched any character, and
   the new value after `=>` cleared a candidate; and it hid a failing `git diff`.
3. `claim_check` read the word `evidence` inside a name such as `EVIDENCE-001` as a claim that cites an artifact.
4. `references/subagent-projection.md` cited the task-tool table of `references/portability.md` for the rule that an absent
   capability makes its check `NOT VERIFIED`; the rule is in "Degradation rules".

## Decision

1. `sweep_run` is a wrapper that runs one detector in the current shell and prints `NOT VERIFIED SWEEP: <detector> wrote to
   stderr...` when it wrote to stderr. `project_safety_sweep` runs its 75 detector calls through it, and refuses to start when
   it is not loaded. It ignores the exit status, because many detectors end with a failing `grep` when they find nothing.
   `converge_calls_check` (V3.04) reads the names behind the wrapper, checks that `sweep_run` is defined, and fails a bare call.
2. `changed_value_candidates` decides the candidates one hunk at a time, and `changed_value_check` clears one by a manifest
   line that names the exact path and the old value before `=>`. A missing manifest or a failing `git diff` prints
   `NOT VERIFIED SCOPE-002:` and clears nothing. The hunk is the scope: a value that moves to another hunk is reported.
3. `claim_check` reads `evidence` and `evidencia` when they are not part of a name.
4. The citation of `references/subagent-projection.md` names the section "Degradation rules".
5. `workflows/commit.md` blocks the proposal on a `NOT VERIFIED SWEEP:` line and on a `NOT VERIFIED SCOPE-002:` line.

## Decision quotes

- The change-3 scope with its design review was approved with the user message "Sí", and the decision record as a
  fifth manifest path with "Aprobado tu recomendación"; both in the turns after the proposals of change 3.
- The implementation by stages was approved in the turn after "¿Apruebas la opción 1 para `commit.md`, el alcance por hunk, y
  que empiece la implementación del cambio 3 por etapas A, B, C y D, mostrándote cada una antes de escribirla?", with the user
  message "Aprobado".
- Stage A was approved in the turn after "¿Apruebas escribir A1, A2 y A4 tal como los acabo de mostrar?", with the user
  message "Sí", and its block V3.38 in the turn after "¿Apruebas que escriba el bloque V3.38 tal como está arriba, justo antes
  de la sección "External Skill readiness" de `workflows/system-validation.md`, sin ejecutarlo?", with "Sí".
- Stage B was approved in the turn after "¿Apruebas escribir B1 (las dos funciones y el párrafo), B2 (V2.78 y V3.39 con el
  código que te muestro antes de escribirlo) y la frase de B3 en `commit.md`?", with "Sí", and V3.39 with the user message
  "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada" in the turn after its own question.
- Stages C and D were approved with the same user message, "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe
  nada", in the turns after "¿Apruebas escribir C1 (la regex y las dos líneas de prosa, sin mover líneas) y C2 (el bloque V3.40
  al final de `workflows/system-validation.md`), sin ejecutar nada?" and "¿Apruebas escribir ese cambio de una línea en
  `references/subagent-projection.md`?".

## Patterns

| Pattern | Force | Signal | Consumers (`file:line`) | Stack translation |
|---|---|---|---|---|
| Decorator | A detector that fails inside is read as clean, and the sweep has no place to say so | ST2 | `workflows/output-compliance.md:1649`, `workflows/output-compliance.md:1670`, `workflows/output-compliance.md:1704`, `workflows/output-compliance.md:1723` | A POSIX shell function that runs its arguments with the same standard output and adds a `NOT VERIFIED SWEEP:` line; a prefix assignment, a loop body, and a list of arguments pass through it |

Count: 1 selected. The 75 call sites are enumerated by `sed -n '/^project_safety_sweep() {/,/^}/p'
workflows/output-compliance.md | grep -c 'sweep_run '`, which returns 76: the 75 calls and the guard of line 1629. Record 0017 (2026-12-23) adds three calls, so the same command now returns 79. Every call
is wrapped; `converge_calls_check` fails a bare one. Rejected, no signal: Proxy (ST3, no access is gated), Strategy (one
behavior), Chain of Responsibility (no handler passes a request on). The two functions of `SCOPE-002` split a decision from
its clearing; that is a separation of responsibilities, not a pattern.

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | `sweep_run` reports a detector that wrote to stderr | `workflows/output-compliance.md:5641` |
| SRP | APPLIES | `changed_value_candidates` lists the numbers a hunk removed | `workflows/output-compliance.md:2972` |
| SRP | APPLIES | `changed_value_check` clears them against the manifest and reports what remains | `workflows/output-compliance.md:2995` |
| OCP | APPLIES | A new detector joins the sweep as one more `sweep_run <name>` line; neither the wrapper nor the other calls change | `workflows/output-compliance.md:1649` |
| LSP | APPLIES | A wrapped call is substitutable for the bare call in the sweep: it prints the same standard output and the sweep does not read a detector's exit status; the wrapper returns 0 | `workflows/output-compliance.md:1670` |
| ISP | NOT APPLICABLE | No interfaces | Shell functions with no interface |
| DIP | NOT APPLICABLE | No module graph and no composition root | Shell functions in one document |

Responsibilities of each unit:

- `sweep_run` runs one detector and reports its stderr: `workflows/output-compliance.md:5641`.
- `project_safety_sweep` runs the detectors over the change set and names the lists they read: `workflows/output-compliance.md:1621`.
- `changed_value_candidates` lists the numbers of the removed lines that no added line of the same hunk carries: `workflows/output-compliance.md:2972`.
- `changed_value_check` reads the manifest and prints the `FAIL` or `NOT VERIFIED` lines: `workflows/output-compliance.md:2995`.
- `claim_check` reads the claim words of a document: `workflows/output-compliance.md:2036`.
- `converge_calls_check` reads the sweep calls and the wrapper in the block V3.04 of `workflows/system-validation.md`.

## Limits and residual risks

- The wrapper reads stderr, and nothing else. A detector that silences its own stderr stays silent: `verify_gen_check` and the
  `perl` calls of `I18N-001` do, and they are findings of this change that it does not correct.
- `sweep_run` ignores the exit status on purpose, so a detector that fails without a message is not seen.
- One temporary file is made for each call and removed before it returns; an interrupted sweep can leave one.
- `SCOPE-002` keeps the hunk as its scope: a value that moves to another hunk is reported and the reviewer confirms it. A
  number inside an identifier (`sha256`) is a candidate. A path with a space or a colon is not handled.
- The claim boundary is lexical: `EVIDENCE-001` is a name by its shape (`-` and a digit), and `EVIDENCE-X` is not.
- V3.38, V3.39, V3.40, and the changed V2 and V3.04 blocks ran in the offline runner of 2026-12-22, on fixtures and on macOS only.

## Deviations

- The proposal listed seven readers of the sweep call lines. Three more broke with the wrapper and were corrected: the
  GATE-002 and CLAIM-002 `need` lines in V2.99 and the TYPE-001 `need` line in V3.03.
- The guard of the sweep takes one line and the comment above it gave one back, so no line cited by
  `docs/decisions/0011-risk-proportional-flow.md` moved.
- `commit.md` gets a second added sentence, the `NOT VERIFIED SCOPE-002:` clause, beyond the one approved for the sweep line; it
  was shown to the user with the stage B proposal and approved with it.
