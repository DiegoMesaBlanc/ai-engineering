# 0009. Skills load on demand in every client projection

**Status:** accepted; committed in `01eef50`. The measurement of roadmap F1 (phase 4)
ended on 2026-12-23: the start of the nine agents costs 25.3% fewer tokens in sum,
with fewer runs than planned ("Measurement").
**Scope:** the projection writers, their structural gates and self-test fixtures,
and the new "Skill read rule (Claude Code)" section in `workflows/bootstrap.md`;
V3.29 and the new V3.33 in `workflows/system-validation.md`; rows R-193 and R-215;
the Claude Code, OpenCode, and Codex rows of `references/subagent-projection.md`;
the Claude Code and Codex rows of `references/portability.md`; and the validate step
of the read-only domains in `agents/backend.md`, `agents/data.md`,
`agents/devops.md`, `agents/frontend.md`, `agents/mobile.md`,
`references/domain-execution-protocol.md`, and `manifests/skill-seniority@1.md`.
**Base:** `b78ee69` on `main`. It changes part of record 0002 (the Claude Code
projection) and nothing of record 0007.
**Later change:** `docs/decisions/0010-function-subagent-teams.md` removes the
six domain agents and `references/domain-execution-protocol.md` named in the
scope above. Their gate-mismatch fix carries over to the function agents and
`references/team-execution-protocol.md`, and V3.33 now reads those files. The
F1 diff of the removed files is kept in the state root, outside the repository.

## Context

Claude Code injects every Skill named in the `skills` frontmatter of a subagent
when the subagent starts. The Claude Code writer emitted that key from the
canonical allowlist, so each delegated domain agent paid for its whole allowlist
before its first step, whether or not a step needed a Skill. OpenCode already
loaded Skills on demand through its per-id `skill` grant, and the Codex projection
carried neither the Skill content nor its ids or path.

Roadmap F1 asks to remove the preload, to load the right Skill when a step needs
it, and to correct the "desajuste de gates" (the gate mismatch). The user requires
that the saving holds in Claude Code, OpenCode, and Codex.

Calibration on this machine, before the design was fixed (subagent tokens from
the `task_notification` usage of a delegated first turn): `backend` 105,573 with
the preload, 74,570 with a `Read` of the Skill (−31,003), 84,587 with the Claude
Code Skill tool (−20,986); `writer-pr` 74,216, 72,963 (−1,253), and 82,976
(+8,760). The Skill tool adds its listing of every installed Skill (about 10k
tokens here); `Read` adds nothing. In the default permission mode a headless
`Read` outside the working directory was denied, and passed with an allow rule.
These runs are outside the repository and are not cited as files.

## Decision

- **No preload.** The Claude Code writer emits no `skills` key (neither a list nor
  `[]`) and adds no tool. When the canonical allowlist is not empty, the existing
  note line of the projection carries one on-demand sentence: read
  `<root>/skills/<id>/SKILL.md` with `Read` when a step names a Skill; a
  repository path inside a Skill resolves from `<root>`; if that read, or the read
  of another repository path a step names, is denied, stop with `DETENIDO` and
  name the missing rule; the allowed ids. An empty allowlist gets no sentence.
- **Every client.** The Codex projection gains the same sentence without the
  permission rule (its read-only sandbox reads the file system). The OpenCode note
  line names the allowed ids and says to load each with the skill tool by its id.
- **Read rule, a human gate.** From a target project, Claude Code reads a file of
  this repository only with the read-only rule `Read(/<root>/**)` in
  `permissions.allow` of the user settings. The user adds it; the bootstrap only
  reads the settings file and prints `NOTE claude-skill-read` while the literal is
  absent from the `allow` array, like the `statusLine` entry. No write is granted.
- **Gates.** `gate_claude` rejects a `skills` key and requires every id, the path,
  `DETENIDO`, and the rule literal in the note line; `structural_gate` (Codex) and
  `gate_opencode` require their sentence. The count of the old `skills` list is
  removed. Self-test fixtures and mutation controls cover each client.
- **Gate mismatch.** The read-only domains (no shell) were told to return gate
  results they cannot run. Their validate step now returns the gate commands with
  their pass criteria and evaluates the gate output the caller supplies; output not
  supplied is `NOT VERIFIED`, never claimed. The protocol and the seniority manifest
  say the same, and V3.33 keeps the old wordings out.
- **Ready record.** The key moves from `.v4` to `.v5` once, in the change of
  record 0010, for both changes (user message in its turn:
  "1. b, 2. sí, 3. sí, 4. sí", item 3), so installed projections are
  regenerated at the next session of each client. The measurement is a separate
  flow with its own commit.

## Rejected options

- **Claude Code Skill tool** (grant `Skill` to each projection): it saved about
  10k tokens less per start than `Read` and cost `writer-pr` 8,760 more than the
  preload, because the tool lists every installed Skill.
- **The bootstrap writes the read rule** into the user settings: writing the
  user's client configuration is a human gate in this system; the block reports
  and the user decides.
- **A narrower rule** `Read(/<root>/skills/**)`: a Skill step also names files
  under `references/` and `manifests/`, so the user widened it to the repository,
  read-only.

## Decision quotes

Each answer is the user turn right after the quoted question, in Claude Code
session `b824850e-81d4-4c95-b8f3-8dcfb59aae89`, 2026-12-04.

- "¿Eliges A o B? ¿Y el "desajuste de gates" es el 1, el 2 u otra cosa?" —
  "A. Toma la mejor decisión para "desajustes de gates""
- "¿Apruebas la calibración (2 ejecuciones, tope 3 USD, […]) dentro del presupuesto de 45 USD?" —
  "No tenemos topes. No coloques valores. La idea es ahorrar lo más que se pueda sin importar el cliente"
- "¿Apruebas la opción (a), y que la medición se haga delegando en cada uno de los 9 subagentes, antes y después, con 3 ejecuciones cada uno y sin tope?" —
  "Apruebo a, pero no es solo para back y front; el ahorro es para todo en general. Para cualquier tarea"
- "¿Cambiamos a la opción (b): `Read` más la regla `Read(//<raíz>/skills/**)` en tu configuración de Claude, ofrecida por el bootstrap como decisión tuya, y con el agente deteniéndose si no puede leer la Skill?" —
  "Sí"
- "¿Sigo con (1) o con (2)? ¿Y amplío la regla a todo el repositorio, sí o no?" —
  "1. Ampliala"
- "¿Apruebas empezar la fase 3, y aplico la regla de la dispersión de F0 (F-05)?" —
  "Sí, pero debe funcionar para Claude, opencode o coddex"

## Responsibilities

| Unit | Responsibility | Location |
|---|---|---|
| `skill_rule` | Builds the read rule literal from the resolved root | `workflows/bootstrap.md:299` |
| `ondemand_note` | Prints the on-demand sentence of one client, or nothing for an empty allowlist | `workflows/bootstrap.md:300` |
| `ondemand_check` | Checks that a text carries that sentence, or none | `workflows/bootstrap.md:312` |
| `emit_claude` | Emits the Claude Code projection, with no `skills` key | `workflows/bootstrap.md:462` |
| `gate_claude` | Checks one Claude Code projection | `workflows/bootstrap.md:653` |
| Settings probe | Reads the user settings and reports the rule's absence | `workflows/bootstrap.md:1187` |

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | `ondemand_note` builds the sentence, `ondemand_check` verifies it, and the settings probe only reads and reports | `workflows/bootstrap.md:300`, `:312`, and `:1187`; each writer calls `ondemand_note` and each gate calls `ondemand_check`, so the sentence has one source |
| OCP | NOT APPLICABLE | No extension point | Shell functions of one block; a client is a `case` branch |
| LSP | NOT APPLICABLE | Nothing is substitutable | The functions have different inputs and results |
| ISP | APPLIES | No tool is added to any projection | A reader keeps `read`, `grep`, and `glob`; the Skill tool was rejected |
| DIP | NOT APPLICABLE | No module import | The block is its own composition root: it defines the writers and the gates and calls them |

Design patterns: 0 selected. Forces inspected: varying client formats (the
existing per-client writers of record 0002) and lazy retrieval (the existing
retrieval profile). No new force.

## Limits

- The saving is per subagent start. A task that never delegates saves nothing from
  this change; the size of what every session loads is roadmap F4.
- The allowlist is advisory: the rule allows reading any file of the repository,
  so a read outside the allowlist is observed, not prevented.
- The settings probe matches the literal inside the `allow` array of
  `$HOME/.claude/settings.json`, read with `awk`, not a JSON parser. An equivalent
  or broader rule, a rule in another settings file, or another `CLAUDE_CONFIG_DIR`
  still prints the `NOTE`.
- Until the user adds the rule, a headless Claude Code subagent in the default
  permission mode stops with `DETENIDO` in a target project; an interactive one
  asks; the `auto` mode reads.
- A Codex run is `NOT VERIFIED`: its local provider was not running. Windows and
  Linux are `NOT VERIFIED`.

## Deviations

None. No contract or source document is cited.

## Evidence

- V3.29: the on-demand sentences of every projection of a first run in a temporary
  HOME, the settings probe over six settings files, and their mutation controls.
- V3.33: the read-only domain files, and each pre-F1 wording as a control.
- Measurement (phase 4): the next section. The change was to be reverted if any agent
  loaded the wrong Skill or if the sum of the per-agent medians did not drop; neither
  happened.

## Measurement

Tokens of a delegated first turn (median of the valid runs; the number of runs is in
parentheses), before and after the change:

| Agent | Before | After | Difference |
|---|---|---|---|
| backend | 105,581 (3) | 74,747 (3) | -29.2% |
| data | 94,647 (2) | 74,820 (2) | -20.9% |
| devops | 96,539 (1) | 74,884 (1) | -22.4% |
| explore | 109,700 (1) | 84,979 (1) | -22.5% |
| frontend | 129,644 (1) | 74,785 (1) | -42.3% |
| mobile | 116,820 (1) | 74,982 (1) | -35.8% |
| reviewer-pr | 80,836 (1) | 74,544 (1) | -7.8% |
| security | 104,795 (1) | 75,286 (1) | -28.2% |
| writer-pr | 74,194 (1) | 73,090 (1) | -1.5% |
| Sum | 912,756 | 682,117 | -25.3% |

- With the read rule, each of the nine agents opened the named Skill and gave the
  expected fact. Without the rule, each of the nine stopped with `DETENIDO` and named
  the rule.
- Deviation: the plan asked for three runs of each kind for each agent. Only backend has
  three start runs, data has two, and the other seven have one. The Skill question has one
  valid run for eight agents and two for writer-pr. A small difference, such as the one of
  writer-pr, is not a result.
- Deviation: eleven of the graded question runs have no separate subagent transcript, so the grader
  reads the same events from the stream of the main session. This was added after the
  runs. With the original grader, only writer-pr has a valid Skill run.
- Deviation D-1: five agents (backend, data, frontend, reviewer-pr, security) opened
  the exact `SKILL.md` with Grep and not with Read. It is counted as an access, because
  the read rule of Claude Code governs both tools; the user has not decided this point.
- Six of the nine agents were later removed by record 0010, so the figures describe the
  agents of that date.
