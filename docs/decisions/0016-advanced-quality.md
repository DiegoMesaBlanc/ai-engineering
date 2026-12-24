# 0016. Advanced quality: an opt-in report for complexity with the CRAP index, duplication, and mutation testing

**Status:** accepted; committed in `9345061`. The offline runner of 2026-12-22 ran 110 blocks: 105 `PASS`, 2 `LIMIT`, 3 `REVIEW`, 0 `FAIL`. It includes V3.44, which runs the `crap_report` block on fixtures. The workflow was not run on a real project when it was created; it was run once on 2026-12-23 ("Live run").
**Scope:** `workflows/advanced-quality.md` (new); `workflows/project-validation.md` (item 9 of Phase 4, a paragraph, and one sentence of Phase 9); `references/official-documentation.md` (the section "Advanced Quality Tools" and a pinned row); `README.md` (the section "Advanced quality"); `workflows/system-validation.md` (V3.44, its index line, and the inventory entry); `references/system-workflow-regression-matrix.md` (row R-228); and this record.
**Base:** `a4cd839` on `main`, stacked on uncommitted changes of earlier tasks. Four of these files hold hunks of them (`README.md`, `references/official-documentation.md`, `workflows/system-validation.md`, `references/system-workflow-regression-matrix.md`), so the commit text names hunks; `workflows/project-validation.md` held none, and the two new files are delivered whole.

## Context
A documentation-only engineering system has no guidance for advanced code quality measures of a target project: function complexity with the CRAP index, duplicated code, and mutation testing. The system sets no universal coverage threshold (`skills/testing-strategy/SKILL.md`, section 9). Its dependency policy requires the user to approve an installation package before a tool is installed. Phase 4 of `workflows/project-validation.md` prefers existing tooling and forbids adding dependencies to satisfy a generic checklist. The duplicate detector `DUP-001` of this system checks the change set of the system itself, not a target project.

## Decision
1. An opt-in workflow `workflows/advanced-quality.md` reports the three measures on the files a change touches, from tools the project already has.
2. It starts after the user says yes, and the yes names the time bound of each tool run and the output paths the tools are expected to create.
3. The CRAP formula is the one of Savoia (2007), a community methodology, and no threshold number is cited. A threshold applies when the project configures one.
4. A missing tool is proposed as an installation package under `workflows/dependency-assessment.md`, and the measure is `SKIPPED` until the user evaluates it.
5. The report is not a gate. `workflows/project-validation.md` offers it when the user asks or when the task is High or Critical, and it does not run on its own.
6. No mandatory rule is added, `AGENTS.md` and `references/mandatory-rules.md` are not edited, and `skills/testing-strategy/SKILL.md` is not edited because a Skill change needs the Skill Gate (M-138).
7. The block `V3.44` tests the `crap_report` function and the texts on fixtures and holds 42 mutations; it runs at the end.
8. Nemotron drafted the Context and the Decision wording before this revision, and Claude reviewed and adjusted them.

## The examples of the formula

The function computes in thousandths with integers and prints one decimal by the half-up rule. Each value was recomputed with the stated integer rule before the fixtures were written.

| Complexity | Coverage percent | Thousandths | Printed |
|---|---|---|---|
| 5 | 50 | 8125 | 8.1 |
| 10 | 0 | 110000 | 110.0 |
| 10 | 100 | 10000 | 10.0 |
| 2 | 0 | 6000 | 6.0 |
| 1 | 100 | 1000 | 1.0 |
| 3 | 75 | 3141 | 3.1 |
| 4 | 75 | 4250 | 4.3 |
| 12 | 75 | 14250 | 14.3 |
| 5 | 87.5 | 5049 | 5.0 |
| 7 | 33.3 | 21540 | 21.5 |

## Review of the design (M-99)

Round 1 of 3 (fresh `external-auditor`, no conversation, nothing executed): `BLOCKED` on a P1 finding, with P2 and P3 findings. The P1: the Safety text promised that the procedure edits no file of the project, and the tools write files in the project. Disposition: revised; the procedure compares `git status` with ignored files before and after each run, names the expected outputs in the yes, and treats the removal of created files as a deletion step the user authorizes. The reviewer confirmed the CRAP formula and that omitting the threshold of 30 is correct. The P2 findings covered the complexity source and the coverage metric, the input format of the function, the pinned row for the PHPUnit page, the path forms that `ARTIFACT-001` reads, the preflight record, and the time bound; each was revised.

Round 2 of 3 (a new fresh `external-auditor`, round 1 withheld, nothing executed): `PASS`, no open P1, with P2 and P3 findings. The reviewer recomputed the worked examples and found them correct. The findings covered the status comparison (ignored and untracked files), the outputs of the tools against M-90 and M-91, the process group at the time bound, the missing awks against the Known limits of the runner, integer and locale hazards in `awk`, the responsibilities of the function, the path forms of `ARTIFACT-001`, the mapping of JaCoCo methods, a wrong sentence about the Stryker incremental file, the exit statuses of the tools, the stacks where CRAP is reachable, the coverage rounding, and non-installing invocation. Disposition: revised in the proposal v3 and in the files; the revision closed only P2 and P3 findings, so it consumed no round and is `not independently re-verified` (M-135). The two decisions that touched the gates of the user were put to the user.

## Decision quotes

Verbatim, each following the question named:

(T labels number the turns in order within this record.)

- T1, to "¿Apruebas iniciar la fase 1 de F7, de solo lectura, sin escribir ni ejecutar nada?": "Sí".
- T2, to "¿Apruebas iniciar la fase 2 de F7 (decisiones y propuesta de diseño, sin escribir en el repositorio) con las recomendaciones de los puntos 1 a 5?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada".
- T3, to "¿Apruebas la propuesta v3 con las recomendaciones D1 = A, D2 y D3 como las describí, y que inicie la fase 3, etapa A (crear `workflows/advanced-quality.md`, un archivo nuevo, sin ejecutar nada)?": "Lo recomendado siempre y cuando sean mejoras para el proyecto y no dañe nada".
- T4, to "¿Apruebas iniciar la fase 3, etapa B (esos tres archivos, solo texto, sin ejecutar nada)?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada".
- T5, to "¿Apruebas iniciar la fase 3, etapa C (esos tres archivos, solo texto, sin ejecutar nada)?": "Sí".

## Patterns

Design patterns: 0 selected. Forces inspected: a pure computation (the formula), three measures with different tools for each stack, and one report format. Rejected, no evidence: Strategy for each stack (the tool table is data and no object is chosen at run time), Adapter for each tool (no code consumes a tool), Template Method (no algorithm is shared and specialized). Stack translation: not applicable, because the system holds a workflow in Markdown and one `awk` function.

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | the `Applies` section states when the workflow applies and its scope | `workflows/advanced-quality.md:12` |
| SRP | APPLIES | the `Safety` section states what the tools may write | `workflows/advanced-quality.md:38` |
| SRP | APPLIES | the `CRAP` section defines the complexity and CRAP measure | `workflows/advanced-quality.md:95` |
| SRP | APPLIES | the `Duplication` section covers duplicated code | `workflows/advanced-quality.md:195` |
| SRP | APPLIES | the `Mutation` section covers mutation testing | `workflows/advanced-quality.md:205` |
| SRP | APPLIES | the `Statuses` section maps the results to exit statuses | `workflows/advanced-quality.md:226` |
| SRP | APPLIES | the `Report` section defines the report | `workflows/advanced-quality.md:239` |
| SRP | APPLIES | the `Tools` section covers a tool that is absent | `workflows/advanced-quality.md:258` |
| SRP | APPLIES | `crap_validate` validates a record | `workflows/advanced-quality.md:157` |
| SRP | APPLIES | `crap_value` computes the CRAP value | `workflows/advanced-quality.md:162` |
| SRP | APPLIES | `crap_format` formats the value | `workflows/advanced-quality.md:169` |
| SRP | APPLIES | the `BEGIN` rule orchestrates the three functions and maps the exit status | `workflows/advanced-quality.md:174` |
| OCP | APPLIES | a new stack is a new row of the tool table and changes no other row or function | `workflows/advanced-quality.md:100` |
| LSP | NOT APPLICABLE | no types | Markdown and one `awk` function |
| ISP | NOT APPLICABLE | no interfaces | Markdown and one `awk` function |
| DIP | NOT APPLICABLE | no module graph and no composition root; the function reads standard input and prints standard output, and the main rule that orchestrates the three functions is named in the SRP row | `workflows/advanced-quality.md:174` |

## Responsibilities of each unit

- The workflow states when the report applies, its scope, the safety of a run, the three measures, the exit statuses, the report block, the missing tools, and the limits: `workflows/advanced-quality.md:12` to `workflows/advanced-quality.md:278`.
- The `crap_report` block validates, computes, and formats: `workflows/advanced-quality.md:155`, with its three functions cited in the SRP rows.
- The block V3.44 holds the fixtures, the document check, the text check, and the mutations: `workflows/system-validation.md:16008`.
- The pointer in `workflows/project-validation.md` states when the report is offered: `workflows/project-validation.md:116`.
- The documentation index lists the consulted pages and their date: `references/official-documentation.md:421`.

## Deviations

- The threshold of 30 for CRAP is not cited. The primary page read does not state it, and the recommendation that the user approved in phase 1 said to cite it as a community reference. The user decided option A (no number) with "Lo recomendado siempre y cuando sean mejoras para el proyecto y no dañe nada", so the workflow reports the values and applies a threshold when the project configures one.
- The function prints one decimal and not three, because the coverage a tool reports has no more precision than the rounding of the conversion; the examples keep the thousandths in this record.
- The README bullet was optional in the review and is included for discovery.
- A missing awk or shell prints an informational line that starts with `INFO V3.44` and not a `NOT VERIFIED` line (the decision D3 of the user), so the runner does not need a Known limits entry, and the report names what did not run.
- No workflow reads the `run outputs:` line: `SCOPE-001` reports a file a tool leaves in the project, and the user accepts it with the same yes. Teaching `SCOPE-001` to read it is a later change.
- The preflight record and the manifest are in the task checkpoint, as M-90 and M-95 require, and not in the repository.
- `workflows/system-validation-runner.md` is not edited.

## Limits and residual risks

- The block V3.44 and the `crap_report` block passed in the offline runner of 2026-12-22 under the awk of this machine only.
- The block does not test the extraction of complexity or coverage from a tool report, the files each tool creates, the whole-run time bound, the process group, or the exit status of any tool, because no tool is run. Those items are `NOT VERIFIED` until a live run on a real project.
- Facts about Ruff, JaCoCo, jscpd, Istanbul, Vitest, coverage.py, Stryker.NET, PHPUnit, and the output files of mutmut were read by a subagent or the reviewer and are `NOT VERIFIED` where the workflow says so. The pages are read again before a change that depends on them.
- Awk portability (BWK awk, gawk, mawk, and nawk) and the integer limits were reasoned and not executed. Only the awk of this machine can run the block here; the others are named by `INFO V3.44` lines.
- Both reviews share the blind spots of the model family that wrote the proposal.
- The new URLs of the documentation index are checked by section 6.1 at the end.
- The wording of this record avoids the two retired wordings of the Repetition class without quoting them, because section 6.6 of `workflows/system-validation.md` reads every `.md` file except `references/mandatory-rules.md` for them.

## Live run, 2026-12-23

A copy of the frontend of a private React application (138 TypeScript files under `src/`, 29 of them tests), limited to the five source files with
executable code that one of its feature commits changed. The three packages were installed in the copy only, with the approval of the turn
T1 of record 0018: "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada".

| Measure | Tool | Result |
|---|---|---|
| Tests | Jest 30.5.2 | 313 pass |
| Complexity and CRAP | Oxlint 1.98.0 with the Istanbul JSON of Jest | 20 of 21 functions mapped, highest CRAP 16.0 (a complexity of 16 with 100% coverage); one function `NOT VERIFIED`, with no unique match by line |
| Duplication | jscpd 5.4.4 | 16 clone pairs, 2.7% of the lines, none in the five files; exit status 0 |
| Mutation | Stryker 10.2.0 with the Jest runner | 188 mutants: 135 killed, 11 timeouts, 42 survived, score 77.7%, 12m51s |

- The five files have full line coverage and a mutation score of 77.7%, which shows what mutation adds: 26 of the survivors are in
  the checkout form, whose lines the tests execute without asserting the change.
- A first mutation run with a bound of 9 minutes was ended by it, with status 137. The workflow now states both facts.
- ES modules needed `NODE_OPTIONS=--experimental-vm-modules`, which the test script of the project already sets, and a Stryker
  configuration file outside the project.
- The tools left no file in the copy. The installation changed its manifest, its lockfile, and its dependency folder. The original project was not touched.
- This supersedes the "no tool is run" item of Limits for these four tools. The other tools stay `NOT VERIFIED`.
