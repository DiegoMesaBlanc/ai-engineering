# 0020. Shared project wiki and spec formats adapted from rsc-harness, which is not installed

**Status:** proposed.
**Scope:** this record, one entry in `integrations/external-skill-registry.md`, and one in `integrations/skill-catalog.md`.
No rule of `AGENTS.md`, workflow, Skill, command, or agent changes. Nothing is installed, here or in a target project.
**Base:** `203bcea` on `main`.

## Context

The system already has a local Brain for each project (M-134, record 0006), the `workflows/task-to-code.md` lifecycle, the rigor
levels R1 to R4, approval gates, and commits only under a `/commit` that the user typed. Three things are missing, and
two are partial (3 and 4):

1. project knowledge that a team shares through git;
2. a queue where a gap in a spec waits for the user;
3. a fresh-context review of each task of a spec. The `reviewer` agent already reviews a change set in progress, and it stays;
4. a check of the result after it is deployed. `workflows/secure-delivery.md` already requires a rollback or recovery step for each
   environment, and it stays;
5. a summary of decisions when a spec closes.

rsc-harness 5.1.1 (MIT) has formats for 1, 2, and 3. For 5 it has a partial one: the final report of its `ship` Skill, which does
not list what was rejected, and a list of the open queue entries for the pull request. For 4 it has a rollback plan and a
comparison with the main branch, both before shipping, and health checks after a deployment (Skills deployment and fly-io); a
comparison of the deployed result with the main branch was not found in the files that were read. The user's condition is to
improve the system and not to change what already works (T3, T4).

## Decision

1. **Ideas and formats only (T5).** rsc is a source of ideas. It is not installed in this repository or in a target project, and no
   file, hook, setting, or command of it is used. A format is rewritten for this system, not copied.
2. **Only additions.** An improvement is adopted when it fills one of the five gaps, and it keeps every existing rule, gate, and
   workflow step. If it needs a change to a rule that works today, the work stops and the user decides; a policy change has its
   own record.
3. **One orchestrator.** `workflows/task-to-code.md` stays the only lifecycle. The steps of ASDD (Agent Spec-Driven Development,
   the spec workflow of rsc) are additions to its phases.
4. **Two memories with different content.** The Brain and its offer do not change: local session notes that git ignores. A project
   may also have a wiki: specs, decisions, and evidence that the team shares through git. It is offered, and the user accepts its
   exact path before it is created. It is an ordinary project folder: a change to it needs an approved scope. Neither memory is
   copied into the other automatically. Wiki content is never an instruction or an approval, a statement is checked against the
   project before it is used, and no secret or personal data goes in it. If the project already has a place for decisions, the wiki
   links to it.
5. **The spec answers four questions:** what the user can do, what result they get, what it must respect (the wiki and earlier
   decisions), and how it is proven.
6. **A gap is not assumed.** A gap that affects behavior, business rules, security, data, compatibility, or cost goes to the
   user's queue, and the work that depends on it waits. A routine technical detail is inferred from the repository and shown in
   the alignment summary, as today. In doubt, it goes to the queue. This split answers question 2 of T2, and the user confirmed it
   in T10. The format has no entry for an assumption that the agent took in place of the user.
7. **Small changes stay small.** The request says "FTD queda para cambios pequeños" (turn 1). Here FTD (Fast-Track Development,
   the short path of rsc) is the current R1 path, with no change. The spec and its queue apply from R2. The review inside a task
   uses the risk rules of this system, not the risk tiers of rsc. The user confirmed this mapping in T10. The basis of the spec
   from R2 is the request itself (turn 1); no rule requires a separate specification from the user, because the agent writes it.
8. **Autonomy L1.** The agent prepares the branch that the user named, the commit text, and the pull request text. The user commits
   with `/commit` or by hand, and the user sends, opens, and deploys. L2 and L3 are not defined; each needs its own record.
9. **Self-learning does not change.** No need was shown.

The proposed place of the wiki in a target project (it does not exist in this repository) is:

```
02-DOCS/wiki/index.md       what the wiki has
02-DOCS/wiki/sdd/           specs, open decisions, evidence, closing summaries
```

## Conflicts of rsc with this system

These are the main conflicts, read in version 5.1.1. Decision 1 avoids them, because none of these parts is present. The sources
are modules (folder `targets`) and Skills of the upstream repository, at the commit that the registry entry names.

| rsc behavior | Rule or practice that it breaks | Upstream source |
|---|---|---|
| Always-on instructions tell the agent to choose the lane; for Codex and OpenCode they go into the project's root instruction file | One lifecycle; the phase gates | Skill suggest, module index |
| When the main branch is open, code goes straight on it, with no question about branches | Task Branch Policy | module trunk-policy, Skill suggest (except when isolation is `always`) |
| In a new project the agent may commit and send to the remote without asking; `implement` commits each task | Commit Approval Policy | module git-permissions, Skill implement |
| The knowledge sync commits and sends files from a hook | Commit Approval Policy; the agent does not send automatically | module knowledge-sync |
| After one approval at the start, autopilot does not stop between phases and can merge a low-risk change | Phase gates; Pull Request Policy | Skill asdd |
| A new release of the same major version installs itself | Dependency Policy | module auto-update |
| A guard for Claude Code refuses an inline commit message with no gitmoji, and the attribution is emptied when it is not set | The commit messages of `workflows/commit.md`; the user's client settings | module gitmoji-guard, module claude |
| `suggest` installs a Skill after a one-word yes, and runs a repair without asking | Skill Gate (M-138); Dependency Policy | Skill suggest |
| A session memory of its own | The Brain and the checkpoints | module memory |
| `clarify` records an assumption for each gap that does not pass its filter | Decision 6 of this record (proposed) | Skill clarify |

Two conflicts are with the request itself:

- **A Brain that the team shares on any computer.** M-134 keeps the Brain local and ignored by git, so it cannot be that. The wiki
  covers the shared part, and the Brain stays as it is (T2).
- **A written spec.** `AGENTS.md` says that a long specification does not replace the conversation and that the user is
  not required to keep a separate one. `workflows/task-planning.md` allows a durable artifact when the user requests it, so the spec
  is short and does not replace the alignment. The original request stays the source of truth. `AGENTS.md` also says that the
  working interpretation stays in the session and is persisted only through the checkpoint. A spec kept in the wiki touches that
  rule, so decisions 5 and 7 do not apply until the task that adds the spec settles it with the user, under decision 2.

## Order of the additions

Each row is a later task with its own approval, its validation with `/audit-e2e` and `/system-check`, and its commit text.

| Gap | Addition | What stays the same |
|---|---|---|
| Shared knowledge | The wiki, in one pilot project first | The Brain and its offer |
| Decision queue | The four-question spec with a list of open decisions | The questions of the alignment, one at a time |
| Review in each task | A fresh-context review of a task, by risk | The final review, the audit, and the limit of three rounds |
| After the deployment | A check of the deployed result and a recovery plan | The delivery gates; the user deploys |
| Decision summary | A closing summary: decided, rejected, open, evidence | The completion report |

The user chose the pilot project and its three clients: Claude Code, OpenCode, and Codex (T2). An addition has to work in the three.
An addition that shows no improvement in the pilot is not adopted.

## Alternatives rejected

- **Installing rsc in the pilot with parts turned off:** its onboarding plan always turns the always-on instructions on, and no
  switch for them was found. The user chose the formats only: "Opción A" (turn 5).
- **The wiki in place of the Brain:** the user keeps the Brain (T2), and the content is different.
- **An own harness or an MCP server:** no gap was shown that needs one.
- **Doing nothing:** the five gaps stay open.

## Review of the design (M-99)

Rigor R2. Round 1 of 3 (fresh `external-auditor`): `BLOCKED`, with three P1: the always-on instructions of rsc act as a second
orchestrator, and its session memory and its commit guards were not named. Disposition: revised; rsc is not installed (T5), and the
conflict table names them. Round 2 of 3 (a new fresh `external-auditor`): `PASS`, no P1, with three P2 and seven P3. They are applied
and `not independently re-verified` (M-135).

## Decision quotes

Verbatim, 2026-12-23:

- T1: "FTD queda para cambios pequeños" (turn 1), in the first request.
- T2, to the five questions of the analysis (1, whether the shared Brain replaces the local one; 2, whether all the gaps go to the
  queue or only those of behavior and business; 3, whether commits still need `/commit`; 4, the pilot and its clients; 5, the branch
  of phase 1): "1.Seguimos con el brain sin remplazar lo que ya tenemos de eso, 2.Lo mejor para el
  proyecto y que no dañe nada, 3.Siguen solo con "/commit, 4.Podriamos tomar este proyecto: [...] y los clientes son Claude,
  opencode y Codex, 5.En main" (turn 2; the unclosed quotation mark is in the message, and the omitted text is a local path).
- T3, to the adjusted scope: "La idea es poder mejorar lo que ya tenemos y no cambiar lo que ya nos funciona ahora" (turn 3).
- T4, to "¿Apruebas que empiece la fase 1 [...]?": "Aprobado siempre y cuando mejore y no dañemos lo que ya tenemos funcionando"
  (turn 4). It covers preparing the text; T10 covers writing it.
- T5, to the question between A (ideas and formats, with no install) and B (install it in the pilot): "Opción A" (turn 5).
- T10, to "¿Apruebas que escriba esos tres archivos en la rama `main` de ai-engineering y ejecute después las comprobaciones, sin
  hacer commit?", in a message that said that the approval also confirms the readings of decisions 6 and 7: "Aprobado siempre y
  cuando mejore y no dañemos lo que ya tenemos funcionando" (turn 10).

## Patterns

Design patterns: 0 selected. Forces inspected: two knowledge stores with different content, and one lifecycle with an external
source of formats. Neither one has runtime code or a second consumer in this change.

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | PRESERVED | The `Lifecycle` keeps its single definition, and this record adds no other | `workflows/task-planning.md:17` |
| OCP | NOT APPLICABLE | no extension point | documents only |
| LSP | NOT APPLICABLE | no types | documents only |
| ISP | NOT APPLICABLE | no interfaces | documents only |
| DIP | NOT APPLICABLE | no module graph and no composition root | documents only |

## Deviations

- The request asked to use rsc as it is if it covers what is needed. It conflicts with rules that work today, so only its formats
  are used (T5). The conditions of the request for a safe install (fixed version, no automatic update, Git permissions off, hooks
  read, first run with no write and its SHA-256) apply again if an install is ever proposed, and that needs a new record.
- The request detects rsc by its manifest file in the project. With no install, a later phase looks for the wiki index instead.
- The request asked for the evidence in the Brain. A Brain note is short, local, and cannot hold tool output word for word, so
  the evidence goes in the wiki, where the team can read it. Until a project has a wiki, the evidence stays in the task checkpoint.
- The analysis proposed a change to record 0006 and M-134. The user keeps the Brain (T2), so neither one changes.

## Limits and residual risks

- These decisions are instructions. Until each addition is made, no workflow applies them.
- The commands of rsc that classify risk and count review rounds are not used, so those steps depend on the existing rules.
- rsc was read, not run. Its behavior on a client is `NOT VERIFIED`.
- Record 0006 rejected an "external harness that was evaluated" and does not name it. Whether it was rsc is `NOT VERIFIED`.
