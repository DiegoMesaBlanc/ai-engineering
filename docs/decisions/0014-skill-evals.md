# 0014. The Skill evals: a new Skill proves itself before it reaches skills/

**Status:** accepted; committed in `9345061`. The offline runner of 2026-12-22 ran 110 blocks: 105 `PASS`, 2 `LIMIT`, 3 `REVIEW`, 0 `FAIL`. It includes V3.42. The agent eval ran on 2026-12-22 and passed (`evals/external-auditor-model.md`, "Result").
**Scope:** `evals/TEMPLATE.md`, `evals/registry.md`, `evals/judge.md`, and `evals/external-auditor-model.md` (new); `workflows/output-compliance.md` (the section `SKILL-EVAL-001` to `SKILL-EVAL-004`), `workflows/commit.md`, `workflows/self-learning.md`, `workflows/task-to-code.md`, `workflows/session-resilience.md`, `integrations/skill-catalog.md`, `AGENTS.md`, and `references/mandatory-rules.md` (the extension of M-138); `workflows/system-validation.md` (V3.42 and its index line); `references/system-workflow-regression-matrix.md` (row R-226); the citations of `docs/decisions/0012-sweep-run-wrapper.md` and `docs/decisions/0013-skill-gate.md`; and this record.
**Base:** `a4cd839` on `main`, stacked on three uncommitted changes (the record reader, the sweep wrapper, and the Skill Gate). Ten of these files hold hunks of them, so the commit text names hunks. The planted artifacts and the live runs are a later change.

## Context
The roadmap phase F5 brief requests agent evaluations: a coordinator defines the exam, multiple agents execute in parallel, a judge applies a rubric to score them, the work is refined until a threshold is reached with an iteration cap, and a skill lacking an evaluation remains inactive.
The Skill Gate introduced in `docs/decisions/0013-skill-gate.md` governs who may author a Skill but does not specify how a new Skill demonstrates competence.
The repository stores its checks as Markdown blocks and does not provide a script file, as noted in `docs/decisions/0008-executable-checks.md` (D4).
Bootstrap links every directory under `skills/` that contains a `SKILL.md`; consequently a Skill becomes active as soon as it appears in the working tree.
The current set of 34 Skills has no associated evaluation.

## Decision
1. Introduce a template `evals/TEMPLATE.md` that defines an agent shape and a skeleton for a Skill shape.
2. Create a registry `evals/registry.md` with one row per Skill; the 34 existing Skills are marked `legacy` and `unmeasured`.
3. Add a judge in `evals/judge.md` expressed as a Markdown block containing six `sh` functions.
4. Provide an agent evaluation `evals/external-auditor-model.md` that compares `model: sonnet` with Opus on planted defects; this evaluation was not executed in that change; it ran later, on 2026-12-22. `agents/external-auditor.md` already carries `model: sonnet`, an uncommitted change of an earlier task; it stays pending this evaluation.
5. Implement a detector `skill_eval_check` in `workflows/output-compliance.md` that the commit gate runs and that emits no output outside this repository.
6. Require a new Skill to complete two tasks: a candidate placed in the evaluation root, followed by delivery into `skills/` after the evaluation passes.
7. Extend the text of rule `M-138`, preserving its anchor and adding two additional surfaces.
8. Include block `V3.42` that exercises the detector and the judge and contains 40 mutations.

## Decision quotes

The user's answers (verbatim; each is identified by the producer message it followed):

- T1, after the message that proposed the scope and asked for answers to its decisions 1 to 4: "1.El Brain es la memoria interna de cada proyecto, pero este no va a tener porque esta es la base o inicio de todo, 2.La idea es que aprenda de todos los errores que comete para no volver a realizarlos, 3y4.Me gusta tu sigerencia". Items 3 and 4 of that message read: "3. Qué es "skill sin eval = no activa". Propongo que se refleje en el SKILL-GATE (una skill nueva necesita su eval antes de activarse) y que no desactive las 34 existentes, que no tienen eval. Medirlas sería una lista de trabajo posterior. Desactivarlas sería un cambio grande que no me pediste. 4. Alcance de los evals de agentes. Propongo una plantilla de eval y uno o dos casos reales de un agente, por ejemplo `external-auditor`: Sonnet frente a Opus sobre la misma tarea, que además respondería la duda del modelo del auditor. Cada corrida cuesta tokens y va al final con tu palabra."
- T2, after the message that split the change into F5a and F5b, to "¿Eliges A, B o C?" (A, recommended: F5a the Skill Gate, F5b the evals): "La recomendada siempre y cuando no dañe nada y mejore el sistema".
- T3, after F5b phase 1, to "¿Qué eliges en 1 a 5, y apruebas iniciar la fase 2 de F5b (alinear y pasar la revisión de diseño, sin escribir en el repositorio)?": "La recomendada siempre y cuando no dañe nada y mejore el sistema". The five decisions of that message, with the recommendation adopted: (1) the size of the auditor eval, 3 tasks with planted defects, 3 runs for each model, 2 models, 18 runs; (2) the numbers: a recall of planted defects of at least 0.8, Sonnet no more than 0.1 below Opus, an iteration cap of 3, 3 parallel runs for each arm, and 20 minutes for each run; (3) "ampliar el texto de M-138 con esa condición (misma ancla, una sola fila del registro) y no crear una regla M-139"; (4) the existing Skills are identified by the full hash `a4cd839ff7449474f48e59543c3901659fea72f1`; (5) the results live outside the repository and the evaluation root needs the user's authorization that names its path.
- T4, after design review round 1, to "¿Qué eliges en 1 y 2, aceptas por escrito el límite estadístico de 3 corridas, confirmas la recomendación de 3, y apruebas que escriba la v2 y lance la ronda 2 de 3?": "La recomendada siempre y cuando no dañe nada y mejore el sistema. Las corridas van al final de todo esto". The recommendations of that message read: (1) "la skill candidata se escribe **fuera de `skills/`**, en la raíz de evaluación. Allí corre la eval sobre una copia nueva del repositorio. Solo cuando su fila queda `passed` se escribe en `skills/<nombre>/`"; (2) "recall agrupado por modelo: defectos encontrados entre defectos plantados en las 9 corridas de ese modelo, con 5 defectos plantados por tarea. Pasa si el agrupado de cada modelo es ≥ 0,8 y Sonnet no queda más de 0,1 por debajo de Opus. El tope de 3 limita los reajustes del archivo del agente tras un resultado malo, cada uno con tu aprobación porque cuesta tokens"; (3) "que cuente cualquier directorio `skills/<nombre>/` que no existiera en la base, creado o importado de fuera. La actualización del pin de una skill existente queda exenta".
- T5, after design review round 2, to "¿Qué eliges en 1, 2 y 3, respondes sí o no al límite estadístico, y apruebas que escriba la v3 y lance la ronda 3 de 3?": "La recomendada siempre y cuando no dañe nada y mejore el sistema. Las corridas van al final de todo esto". The recommendations of that message read: (1) a new Skill in two tasks, "Tarea A: se redacta la candidata en la raíz de evaluación, se escribe la especificación `evals/skills/<nombre>.md`, se registra su hash en el campo `Gate` y se cierra "candidata lista, skill pendiente de la eval". Tarea B, tras tu palabra y una eval aprobada: se copia la candidata (con el mismo hash) a `skills/<nombre>/`, se añade la fila `passed` y se pasa por la validación, la auditoría y el commit normales"; (2) the activation residual accepted and declared, with a guard in `bootstrap` as a future improvement; (3) "US$ 5 por corrida (techo de US$ 90 para las 18) como punto de partida", measured by a first dry run and approved by the user before any run. The message also asked, for the statistical limit, "¿aceptas que tres corridas por tarea solo detectan diferencias grandes y que un resultado cercano al umbral no es concluyente?". The answer does not say yes or no. This proposal reads it as acceptance, because the recommendation of the earlier message was to accept it, and states that reading here so that the reviewer and the user can reject it; the acceptance is asked again at delivery, quoted per M-92.

- T6, after design review round 3, to "¿Respondes sí o no al límite estadístico, aceptas 2 y 3, y apruebas que escriba la v4 en el estado local antes de pedirte la fase 3?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada". The three items of that message were: the statistical limit, "¿aceptas que tres corridas por tarea solo detectan diferencias grandes y que un resultado cercano al umbral no es concluyente?"; item 2, the pending eval of task A recorded `NOT DONE` in the checkpoint, accepted in writing by the user, quoted, so that task A commits its specification alone, with a run session started by the user's word that writes the result id only in the evaluation root and the user quoting that id in the Phase 5 approval of task B; item 3, a dry run of one run for each arm before the 18 runs, inside the ceiling. The answer is an approval of a message that asked the limit among other items. This proposal reads it as yes to each item, and the acceptance of the limit is asked once more at delivery, quoted per M-92.
- T7, to each of the questions "¿Apruebas iniciar la fase 3 de F5b, empezando por la preparación (guardar el parche base fuera del repositorio) y la etapa A (los cuatro archivos de `evals/`, que te muestro antes de escribirlos)?", "¿Apruebas escribir los cuatro archivos de la etapa A en `evals/` tal como los describí, y quieres que te pegue alguno completo antes?", and "¿Apruebas escribir la etapa B (los 11 archivos de la regla y las citas de los registros 0012 y 0013) tal como la describí, y quieres que te pegue el detector completo antes?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada", the same message each time.

## Patterns

Design patterns: 0 selected.

Count: 0 selected. Design forces inspected: a fixed set of statuses, one deterministic comparison of two lists, one pooling of lines, and one registry read against a directory listing. Rejected, no signal: Strategy (no interchangeable algorithm at runtime), Specification (one decision, one consumer), Bounded Retry with escalation (the iteration cap is a prose bound on a manual loop, not a retry of a call).

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | `eval_thousandths` converts a decimal to thousandths | `evals/judge.md:34` |
| SRP | APPLIES | `eval_extract_findings` extracts the path and line tokens of a report | `evals/judge.md:48` |
| SRP | APPLIES | `eval_judge_validate` validates the planted and findings files | `evals/judge.md:68` |
| SRP | APPLIES | `eval_judge_score` computes the recall against a minimum | `evals/judge.md:91` |
| SRP | APPLIES | `eval_pool` pools the runs of each arm | `evals/judge.md:136` |
| SRP | APPLIES | `eval_compare` compares two arms by an integer rule | `evals/judge.md:162` |
| SRP | APPLIES | `skill_eval_applies` decides whether the check applies to a root and a change set | `workflows/output-compliance.md:5631` |
| SRP | APPLIES | `skill_eval_rows` checks the header, the cells, the duplicates, and the formats of the registry | `workflows/output-compliance.md:5676` |
| SRP | APPLIES | `skill_eval_legacy` checks the Skills against the rows and the constant commit | `workflows/output-compliance.md:5718` |
| SRP | APPLIES | the `Fields` section defines the fields of an eval | `evals/TEMPLATE.md:12` |
| SRP | APPLIES | the `status` column states the status of each Skill | `evals/registry.md:7` |
| SRP | APPLIES | `skill_eval_date` validates the date of a row | `workflows/output-compliance.md:5637` |
| SRP | APPLIES | `skill_eval_table` reads the table of the registry | `workflows/output-compliance.md:5657` |
| SRP | APPLIES | `skill_eval_check` orchestrates the check and prints its result | `workflows/output-compliance.md:5753` |
| OCP | APPLIES | a new status is one more case in `skill_eval_rows`, and a new matching rule is a change of `eval_judge_score` with its own cases | `workflows/output-compliance.md:5676` |
| LSP | `NOT APPLICABLE` | no subtypes | prose and shell functions |
| ISP | `NOT APPLICABLE` | no interfaces | prose and shell functions |
| DIP | `NOT APPLICABLE` | no module graph and no composition root; the invoking points are the commit gate for the detector and the run session for the judge | shell functions in Markdown blocks in one repository |

## Responsibilities of each unit

- `eval_thousandths` reads one number grammar: `evals/judge.md:34`.
- `eval_extract_findings` turns a report into `path:line` tokens: `evals/judge.md:48`.
- `eval_judge_validate` checks the inputs of a run: `evals/judge.md:68`.
- `eval_judge_score` matches findings to planted defects and scores one run: `evals/judge.md:91`.
- `eval_pool` adds the runs of each arm: `evals/judge.md:136`.
- `eval_compare` compares two arms with integers and orders its exit statuses: `evals/judge.md:162`.
- `skill_eval_applies` decides whether the detector applies: `workflows/output-compliance.md:5631`.
- `skill_eval_date` validates a calendar date: `workflows/output-compliance.md:5637`.
- `skill_eval_table` reads the rows of the registry: `workflows/output-compliance.md:5657`.
- `skill_eval_rows` checks the header, the cells, the duplicates, and the formats: `workflows/output-compliance.md:5676`.
- `skill_eval_legacy` compares `skills/` with the rows and the constant commit: `workflows/output-compliance.md:5718`.
- `skill_eval_check` runs the parts in order for the commit gate: `workflows/output-compliance.md:5753`.
- The order for a new Skill in two tasks: `workflows/self-learning.md:346`.
- The blocker of the commit proposal: `workflows/commit.md:76`.
- The agent eval states its arms and runs, how the arms differ, and its decision rule: `evals/external-auditor-model.md:15`, `evals/external-auditor-model.md:22`, and `evals/external-auditor-model.md:33`.
- The block V3.42 holds the fixtures and the 40 mutations: `workflows/system-validation.md:15221`.

## Deviations

- The detector has six functions, not five: `skill_eval_table` was separated from `skill_eval_rows` so that the reading of the table is written once.
- Phase 12 of `workflows/task-to-code.md` is not edited: step 4 of the Learning Cycle and `TEARDOWN-001` already carry a pending eval as an unfinished requirement.
- M-138 lists ten required surfaces: V3.41 checks the anchor on eight of them, and V3.42 checks the condition text on the others. The row R-225 keeps its text as a record of the eight.
- No evaluation specification of a Skill exists yet: the first Skill eval creates it in a new folder under `evals/`, named `skills`.
- The planted artifacts of the agent eval are not created by this change, so the hash fields of `evals/external-auditor-model.md` hold `NOT RECORDED`.
- The citations of `docs/decisions/0012-sweep-run-wrapper.md` and `docs/decisions/0013-skill-gate.md` were moved to the new line numbers, because this change inserted lines before the cited ones.
- Nemotron drafted the prose of `evals/TEMPLATE.md`, of `evals/external-auditor-model.md`, and of the Context and Decision of this record, and Claude reviewed and adjusted it. The code was written by Claude after every code request to Nemotron ended in a read timeout.

## Limits and residual risks

- The block V3.42, with the detector and the judge, passed in the offline runner of 2026-12-22 on fixtures; no eval had run at delivery. The user accepted in writing to deliver without the agent eval on 2026-12-22 (M-92): "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada", in the turn after "¿Apruebas las 4 sesiones de prueba del hook en una carpeta temporal, con tope de US$4 en total, y aceptas por escrito entregar con G1, G2 y la evaluación F5b sin ejecutar?". The eval ran later that day, after the user's message "Si quedan mediciones, no hemos terminado. Termine": Sonnet and Opus each found 45 of 45 planted defects. Both reach the maximum, so a difference on harder defects is not excluded. No Skill eval has run.
- The checks read text and test the functions on fixtures. They do not prove that an eval ran, that a result is real, that a candidate was written outside `skills/`, or that a Skill was not written by hand into `skills/`; the instructions require these.
- A Skill written by hand in `skills/` without a commit is linked by `workflows/bootstrap.md` at the next first-run, and its file can be read by path before any commit. The detector sees it at the next commit proposal. A guard in bootstrap is future work.
- A legacy Skill that is deleted and recreated keeps its legacy mark.
- Three runs for each task detect large differences alone, so a difference of 0.1 may not be told from noise. The user's answer is read as acceptance, and it is asked once more at delivery, quoted.
- The results of the evals live outside the repository, so none of their numbers can be re-derived from it.
- The matching of the judge is greedy in the order of the planted file, and false positives are reported and do not decide the result.
- If the constant commit disappears from a clone, every commit proposal that touches `skills/` or `evals/` is `NOT VERIFIED`; the remedy is a change of the constant with its own approval.
- The wording of this record describes the two retired wordings of the Repetition class without quoting them, because section 6.6 of `workflows/system-validation.md` reads every `.md` file except `references/mandatory-rules.md` for them.
