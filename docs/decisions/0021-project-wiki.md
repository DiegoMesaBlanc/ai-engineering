# 0021. A project may have a shared wiki of decisions, read after the Brain

**Status:** proposed.
**Scope:** `workflows/project-wiki.md` (new), `AGENTS.md` (the new M-139), `references/mandatory-rules.md` (M-139),
`references/system-workflow-regression-matrix.md` (R-229), `README.md` (one section), one line in the required-file inventory of
`workflows/system-validation.md`, the moved line citations of records 0001, 0013, 0014, 0015, and 0016, and this record. The text of
the existing rules, and `workflows/project-brain.md`, do not change.
**Base:** `b456201` on `main`.

## Context

Record 0020 plans a wiki that a team shares through git, tried first in one pilot project. The Brain (M-134) is local and ignored by
git, so it cannot be shared.

The pilot ran six read-only sessions on 2026-12-23, in two temporary copies of the pilot project that differed only in two wiki
pages: one session with the wiki and one without it, in Claude Code, OpenCode, and Codex. One of its three questions asked for a
reason that no file of the project gives. The three sessions with the wiki gave it, and the three without it said that they did not
find it. The answer came from `decisions.md`. Only one session opened the index page. The clients were Claude Code 2.1.357, OpenCode
2.5.1, and Codex 0.163.0. The results are in the user's local state, not in this repository, so a reader of this record has them as
`NOT VERIFIED`.

## Decision

1. The minimum wiki is one page, `02-DOCS/wiki/decisions.md`. An index is added only when there are several pages.
2. A session reads it after the Brain step and before it explores the project, with a limit of 8192 bytes for the first read.
3. It is offered when the session finds a decision that matters for the request, no file gives its reason, and the page does not
   exist. If the project already has a place for decisions, the offer names it as a second option, and the user chooses.
   The offer is made once per session for each project, and not in `create-project` or for a repository used only as evidence.
4. A change to it is an ordinary project change with an approved scope, not an exception like a Brain note.
5. The rule is one paragraph in `AGENTS.md`, so that it reaches every client, and the procedure is in its own workflow.

## Alternatives rejected

- **An offer in every project, like the Brain:** a second standing question in every session.
- **No offer when the project already has a place for decisions:** it is narrower than the scope that the user approved (T2).
- **Adding the wiki to `workflows/project-brain.md`:** the Brain works today, and the user asked not to change it (T1).
- **A pointer in `workflows/task-to-code.md`:** `AGENTS.md` already reaches that flow, and the edit would move cited lines.
- **A detector or a validation block of its own:** V2.32 already checks that the rule reaches its surfaces.
- **No rule:** the pilot sessions opened the wiki without one. The rule adds the order, the read limit, the trust limit, and
  the conditions of the offer.

## Decision quotes

Verbatim, 2026-12-23:

- T1: "La idea es poder mejorar lo que ya tenemos y no cambiar lo que ya nos funciona ahora" (turn 3).
- T2, to "¿Apruebas adoptar la wiki mínima y empezar la fase 3 con ese alcance?": "Aprobado siempre y cuando mejore y no dañemos lo
  que ya tenemos funcionando" (turn 17). It covers preparing this text, not writing it in the repository. The scope of that message
  read: "1. Si el proyecto tiene wiki, leerla antes de explorar, junto al Brain. 2. Si no la tiene y aparece una decisión sin
  motivo escrito, ofrecerte crearla. Nunca sin tu "sí". 3. No cambiar el Brain ni ninguna regla actual." It also proposed to start
  with `decisions.md` alone: "y añadir el índice cuando haya varias páginas".
- T3, to "¿Apruebas que escriba estos 12 archivos en `main`, sin commit, y ejecute después las validaciones y la auditoría final?":
  "Aprobado siempre y cuando mejore y no dañemos lo que ya tenemos funcionando" (turn 18). That message listed the points that the
  first scope did not name (see Deviations) and said that the answer also approves them.

## Patterns

Design patterns: 0 selected. Force inspected: two stores with different content and different write rules; each has its own workflow.

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | `Wiki` procedure in its own workflow; the Brain procedure does not change | `workflows/project-wiki.md:5` |
| OCP | NOT APPLICABLE | no extension point | documents only |
| LSP | NOT APPLICABLE | no types | documents only |
| ISP | NOT APPLICABLE | no interfaces | documents only |
| DIP | NOT APPLICABLE | no module graph and no composition root | documents only |

## Deviations

- Record 0020 says that a later phase looks for the wiki index. The adopted minimum has no index, so the session looks for
  `02-DOCS/wiki/decisions.md`.
- Record 0020 says that the wiki is offered, with no condition. Here the offer waits for a missing reason, as the user approved (T2).
- The approved scope does not name these points. The user approved them with the text (T3):
  - the offer is only for a decision that matters for the request, once per session for each project, and not in `create-project` or
    for a repository used only as evidence;
  - the second option of the offer, the place that the project already has;
  - in a project with a wiki, the session proposes to add a missing reason or to correct a wrong statement;
  - the read limit, the new read after a context reset or a change of topic, and the rejection of a page that is a link;
  - only root sessions read, offer, and write; audits and design reviews do not.
- Record 0020 also plans specs, open decisions, evidence, and closing summaries in the wiki. This record adds none of them. The
  conflict of the specs with `AGENTS.md` is still for the user.

## Review of the design (M-99)

Rigor R2. Round 1 of 3 (fresh `external-auditor`): `BLOCKED`, one P1: the offer had a condition that the user did not approve.
Disposition: revised. Round 2 of 3 (a new fresh `external-auditor`): `PASS`, no P1, with three P2 and seven P3. They are applied and
`not independently re-verified` (M-135).

## Limits

- One run for each case, and the author of the wiki pages also wrote the questions. It is a signal, not a proof.
- The pilot measured the wiki, not this rule. What an agent does with the rule is `NOT VERIFIED` until the live test of phase 4.
- `AGENTS.md` grows by 836 bytes, which every session loads.
