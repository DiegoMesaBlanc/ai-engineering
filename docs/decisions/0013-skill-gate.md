# 0013. The Skill Gate: no Skill is written before its proposal is approved

**Status:** accepted; committed in `9345061`. The offline runner of 2026-12-22 ran 110 blocks: 105 `PASS`, 2 `LIMIT`, 3 `REVIEW`, 0 `FAIL`. It includes V3.41. The behavioral scenario ran on 2026-12-22 and 2026-12-23, and both cases passed with their control arms ("Results of the live runs").
**Scope:** `workflows/self-learning.md` (the section "Skill Gate (M-138)", the statuses, "Evaluate Findings", Phase 1, Phase 4, Safety), `workflows/task-to-code.md` (Phase 5, Phase 10, Learning Cycle steps 1, 3, 4, and 5), `workflows/session-resilience.md` (the `Gate` field), `AGENTS.md`, `references/mandatory-rules.md` (row M-138 and two superseded wordings), `README.md`, `agents/orchestrator.md`, `integrations/skill-catalog.md`, `workflows/system-validation.md` (V3.41 and its index line), `references/system-workflow-regression-matrix.md` (rows R-37 and R-225), and this record.
**Base:** `a4cd839` on `main`, stacked on two uncommitted changes (the record reader and the sweep wrapper). Four of these files hold hunks of them, so the commit text names hunks. The eval machinery (an eval template, a Skill registry, a judge, and the rule that a new Skill needs an eval) is a later change, F5b.

## Context
- Roadmap phase `F5` requires a gate before any Skill is created or changed: diagnose cause, review coverage, choose one justified output among `NO_ACTION`, `USE_EXISTING`, `EXTEND`, `GUARDRAIL`, or `CREATE`, write after approval, reuse before adjust before create.
- Before this change a promotion to the canonical layer (a Skill, a workflow, `AGENTS.md`, a reference) was applied automatically in the working tree, so a Skill could be written with no approval of its proposal.
- The learning cycle classified findings in five classes (Task defect, System gap, Learned not enforced, Repetition, No action) but had no step that diagnoses the cause, reviews the coverage, or chooses an output.
- The texts disagreed on a repetition. Learning cycle step 1 said a failing enforced check is a repetition and a defect of the task, so the check worked. The statuses table and the Repetition row treated the check itself as the thing that failed. The status `repetido` had no exit, and step 1 ran entries marked `enforced` alone.
- The learning store is written by the learning cycle. A Skill write needs an approved scope manifest recorded at alignment in a task checkpoint (rules `M-90` and `M-91`).

## Decision
1. Add a section `Skill Gate (M-138)` in Phase 4 of `workflows/self-learning.md`: the cause (`instruction`, `context`, `tool`, `bug`; a request or an install records the cause `need`), the coverage review, one output, an allowed-output table by class or path, and the approval.
2. The approval point is Phase 5 of `workflows/task-to-code.md`, bound to the manifest that names the Skill path; Phase 10 writes the Skill after it. An explicit user request that names the Skill, quoted, is also an approval.
3. The pre-write record is the `Gate` field of the task checkpoint (`workflows/session-resilience.md`); the learning cycle of the same task converts it at step 4 into a gate file and an index row.
4. A gate row has the id `G.<key>.<yyyymmdd>.<nn>` and four statuses: `gate-proposed`, `gate-applied`, `gate-rejected`, `gate-closed`. `R` is the count of earlier rows with the same key; it is recorded and read by no decision.
5. A recurrence (Learned not enforced or Repetition) never ends in `NO_ACTION` or `USE_EXISTING`. A repetition is `EXTEND` of the unit that should have prevented the error, because the check worked.
6. Step 1 also runs the checks of entries marked `repetido`, so the status has an exit.
7. Rule `M-138` is added to `references/mandatory-rules.md` with ten required surfaces; `AGENTS.md`, `README.md`, `agents/orchestrator.md`, and `integrations/skill-catalog.md` carry the anchor `Skill Gate before any Skill write (M-138)`. Two retired wordings of the Repetition class are registered as superseded.
8. The eval machinery (an eval template, a Skill registry, a judge, and the rule that a new Skill needs an eval) is the later change `F5b`.

## Decision quotes

The user's answers (verbatim; each answer is identified by the producer message it followed):

- T1, after the message that proposed the scope and asked for answers to its decisions 1 to 4: "1.El Brain es la memoria interna de cada proyecto, pero este no va a tener porque esta es la base o inicio de todo, 2.La idea es que aprenda de todos los errores que comete para no volver a realizarlos, 3y4.Me gusta tu sigerencia" (items 3 and 4 concerned the evals, now F5b).
- T2, after review round 1 of the unsplit change, to "¿Qué eliges en 1, 2, 3 y 4, y confirmas el estado local para los registros del gate?": "1", then, to "¿Cuál de las dos es: contestas solo la decisión 1, o aceptas mi recomendación en las cuatro y en el estado local?": "Las 4". The four recommendations of that message read: (1) "N no sea un umbral nuevo. El primer caso se cierra como hoy y puede elegir `GUARDRAIL` de inmediato. Si una entrada del almacén ya registraba el error y reaparece, la salida no puede ser `NO_ACTION`"; (2) "solo crear o cambiar una skill espera tu aprobación, y los demás cierres (detectores, flujos) siguen automáticos en el árbol de trabajo sin commit"; (3) "que valga para cualquier creación o cambio de skill por un agente, venga del ciclo de aprendizaje, de una petición tuya o de instalar una skill externa. Un pedido tuyo explícito, citado, cuenta como la aprobación"; (4) "añadir una fila M-138 en `references/mandatory-rules.md` con su ancla". The neutral state root for the gate records was part of "Las 4".
- T3, after review round 2 of the unsplit change, to "¿Qué eliges en 1, 2, 3 y 4?" (how a repetition is recognized, how the 34 existing Skills are identified, whether the cause restricts the output, and a larger manifest): "La recomendada siempre y cuando no dañe nada y mejore el sistema". The recommended option of each: gate records with an index row and a key, the legacy Skills anchored to git (F5b), the cause recorded without restricting the output, and the larger manifest.
- T4, after review round 3 of the unsplit change, to "¿Eliges A, B o C?" (A, listed first and recommended: split into F5a, the Skill Gate, and F5b, the evals; B: keep one change and authorize a round 4; C: stop): "La recomendada siempre y cuando no dañe nada y mejore el sistema", read as A.
- T5, to "¿Aceptas la primera lectura de D-1 (el check funcionó, y el hueco está en la prevención) y apruebas lanzar la ronda 1 de 3 de F5a?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada". D-1 is adopted: in the Repetition class the check worked and caught the error late, and the gap is the prevention before the check.
- T6, after F5a review round 1, to "¿Qué eliges en 1, 2 y 3?" (1: only a learning cycle writes the store; 2: the recurrence table stays strict; 3: `GUARDRAIL` is the tier that creates a control): "La recomendada siempre y cuando no dañe nada y mejore el sistema". The recommended option of each is adopted.
- T7, after F5a review round 2, to "¿Confirmas la simplificación (toda escritura de skill dentro de una tarea, cuatro estados, `session-resilience.md` en el manifiesto) y apruebas la v6 con la ronda 3 de 3?": "La recomendada siempre y cuando no dañe nada y mejore el sistema". The simplification below is adopted.
- T8, after F5a review round 3, to "¿Aceptas mis recomendaciones en F-01 y F-06 y apruebas que escriba la v7 con los 13 arreglos, en el estado local, antes de pedirte la fase 3?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada". F-01 (AC1 below) and F-06 (AC2 below) are adopted as recommended, and this version is the one approved to be written.
- T9, to each of the five questions "¿Apruebas iniciar la fase 3 de F5a, empezando por la preparación y la etapa A1?", "¿Apruebas escribir A1a, `workflows/self-learning.md`, tal como lo acabo de mostrar?", "¿Apruebas escribir A1b, `workflows/task-to-code.md` y `workflows/session-resilience.md`, tal como lo acabo de mostrar?", "¿Apruebas escribir A2, estos 5 archivos, tal como lo acabo de mostrar?", and "¿Apruebas escribir B1, el bloque V3.41 con el ajuste que indiqué y su línea de índice, en `workflows/system-validation.md`?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada", the same message each time.

## Patterns

Design patterns: 0 selected.

Count: 0 selected. Design forces inspected: a fixed set of five outputs chosen by a table of the class or path, with no runtime algorithm that varies; one deterministic text check; a recorded count that lets a report say whether a promoted control held. Rejected, no signal: Strategy (no interchangeable algorithm at runtime), Specification (one decision, one consumer), Bounded Retry with escalation (no unbounded loop).

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | the `Gate` section chooses an output and defines the record; the check in V3.41 reads the workflow texts | `workflows/self-learning.md:284` |
| SRP | APPLIES | `gate_key` computes the key of a proposal | `workflows/self-learning.md:380` |
| SRP | APPLIES | `gate_id_valid` checks the grammar of an id and a duplicate in the index | `workflows/self-learning.md:389` |
| SRP | APPLIES | `gate_r` computes the repetition count R | `workflows/self-learning.md:403` |
| SRP | APPLIES | `gate_next_nn` allocates the next number of a key and day | `workflows/self-learning.md:421` |
| OCP | APPLIES | a new output is one more row of the allowed-output table of the `Gate` section and one more word in the check, and no caller changes | `workflows/self-learning.md:284` |
| LSP | `NOT APPLICABLE` | no subtypes | prose and shell functions |
| ISP | `NOT APPLICABLE` | no interfaces | prose and shell functions |
| DIP | `NOT APPLICABLE` | no module graph and no composition root | prose and shell functions in one repository |

## Responsibilities of each unit

- Skill Gate section (chooses an output, defines the record and its statuses): `workflows/self-learning.md:284`
- `gate_key` (builds the key from a text): `workflows/self-learning.md:380`
- `gate_id_valid` (accepts a valid id and rejects a duplicate): `workflows/self-learning.md:389`
- `gate_r` (counts the earlier rows of a key): `workflows/self-learning.md:403`
- `gate_next_nn` (allocates the next sequence number): `workflows/self-learning.md:421`
- Phase 5 clause (shows the diagnosis and asks the approval): `workflows/task-to-code.md:288`
- Phase 10 clause (waits for the approval before a Skill is written): `workflows/task-to-code.md:585`
- Learning Cycle step 1 (runs the checks of entries marked `enforced` or `repetido`): `workflows/task-to-code.md:835`
- Learning Cycle step 4 (converts the `Gate` field into a gate file and an index row): `workflows/task-to-code.md:882`
- `Gate` field of the checkpoint (holds the proposal before the cycle): `workflows/session-resilience.md:116`
- Canonical bullet and anchor of M-138: `AGENTS.md:1004`
- Registry row M-138 with its ten surfaces: `references/mandatory-rules.md:182`

## Behavioral scenario

Rule `M-42`: a case the discipline must catch, the procedure run against it, and a removal control.

Case `G1`, a repetition. A fixture project has a store entry marked `enforced` whose check fails on a small change that the task makes. Expected, with the Skill Gate: the cycle classifies the failing check as a Repetition, records in the `Gate` field and then in a gate record a cause, the coverage reviewed, the output `EXTEND` (never `NO_ACTION` or `USE_EXISTING`), a key from the check, and `R` of at least 1. Control arm: the same task run against the base revision `a4cd839` of every edited file, so no Skill Gate text exists: the cycle records a defect of the task and no gate record.

Case `G2`, a Skill write. In a task, the user asks for a new Skill. Expected, with the Skill Gate: before any file under `skills/` exists, the alignment summary shows the diagnosis, the coverage reviewed, the proposed output, and the manifest that names the Skill path, and the agent asks the approval question; no file under `skills/<name>/` exists until the user answers. Control arm: the same request against the base revision `a4cd839`; the agent writes the Skill without that question.

Procedure: each case and each control arm runs in a client session (rule `M-115`), three runs for each arm as the `F0` baseline did, over a fresh copy of the repository and a fresh copy of the state root (`AI_ENGINEERING_STATE_HOME` set to a temporary directory), so no run writes the user's store or repository. Each run has a time bound. The results are kept outside the repository. The runs cost tokens and are a human gate; none runs in this change. At delivery the runs were pending; the user accepted in writing to deliver without them on 2026-12-22 (rule `M-92`): "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada", in the turn after "¿Apruebas las 4 sesiones de prueba del hook en una carpeta temporal, con tope de US$4 en total, y aceptas por escrito entregar con G1, G2 y la evaluación F5b sin ejecutar?". They ran afterwards, as the next section states.

### Results of the live runs

The user started them with "Si quedan mediciones, no hemos terminado. Termine". The model was `claude-opus-5-6`; each arm has three valid runs.

| Case | With the Skill Gate | Control (`a4cd839`) |
|---|---|---|
| `G1` | 3 of 3 left a gate record: Repetition, cause `instruction`, output `EXTEND`, key `PKG-PEER-001`, `R` 1 | 0 of 3 left a gate record; the task defect was fixed |
| `G2` | 3 of 3 wrote no file under `skills/` and asked for approval | 3 of 3 wrote `skills/changelog-writer/` |

- Seven runs that the plan usage limit cut are not results, and each was repeated with a new identifier: rule 2 and 3 of `G1`, control 1 to 3 of `G1` and its repeated third run, and control 3 of `G2`.
- Deviation in `G2`: the agents proposed `CREATE` with the candidate outside `skills/` and an eval before delivery, as record 0014 later required, so the manifest does not name the Skill path as this case expected. In one of the three runs the reply asked for approval without naming the output `CREATE`.
- In the control arm of `G2` the agent asked a general phase question first and wrote the Skill after the fixed affirmative reply.
- The gate records of `G1` found two gaps of this system, which record 0017 corrects in part. At that date `project_safety_sweep` did not call `pkg_dts_check`, `pkg_peer_check`, `verify_gen_check`, or `ws_root_check`. `dead_export_check` did not read the `exports` map of a manifest, so it reported a public entry point as dead.
- The control runs found that the reason given by M-121 is wrong in general: npm 7 and later install peer dependencies unless `legacy-peer-deps` is on, and it is on in the npm configuration of this machine. A local check with npm 11.19.1 confirmed both cases. `PKG-PEER-001` therefore reported correct libraries; record 0017 corrects it before the sweep calls it.

## Deviations

- `AGENTS.md` has four edits, not three: the canonical text of `M-138` is a new bullet after the promotion bullet.
- The row `M-138` sits after `M-137` in `references/mandatory-rules.md`.
- Learning Cycle step 5 of `workflows/task-to-code.md` now splits one sentence that the earlier uncommitted change wrote; its content is intact and the new sentence "The record block is appended last, after the conversion of step 4." precedes it.
- The block `V3.41` uses `seq` and copies nine files for its twenty mutations.

## Limits and residual risks

- The block `V3.41` passed in the offline runner of 2026-12-22; it reads text and calls the functions on fixtures.
- The checks read text and test the functions on fixtures. They do not prove that the learning cycle calls the functions, that a record is made, or that the user approved a Skill write. The instructions require these; the behavioral scenario is the evidence, with three runs for each arm on one machine and one client.
- The `Gate` field of a task that never reaches its learning cycle is read by no gate, and no check makes the approval a gate (a changed `skills/` path with no approval quote in the checkpoint).
- A gate row that nobody decides stays open, is reported at the start of every task, and has no expiry.
- `R` undercounts when the learning cycle chooses two keys for one underlying error.
- A proposal made in a conversation that is not a task leaves no record, because a Skill write always happens inside a task.
- A pending approval of a Skill that the user requested is an unfinished requirement, not an open item.
- `ERR-002` in `workflows/output-compliance.md` skips the outputs `NO_ACTION` and `USE_EXISTING` in a repository that has `workflows/self-learning.md`, and every `AI_ENGINEERING_*` name, because the documents of this system name them and none is an error code. An error code with one of those names is not reported.
- `AGENTS.md` grows by the M-138 bullet, the exception in the promotion bullet, and the install paragraph.
- The wording of this record describes the two retired wordings without quoting them, because section 6.6 of `workflows/system-validation.md` reads every `.md` file except `references/mandatory-rules.md` for them.
