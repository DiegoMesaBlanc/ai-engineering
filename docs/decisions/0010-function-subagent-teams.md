# 0010. Function subagent teams over domain subagents

**Status:** proposed; committed in `01eef50`. The full offline runner passed on this
change before the `.v5` bump. The live dispatch run on Claude Code and the
OpenCode `writer-pr` probe run only at the end of all adjustments, when the user
says so; this record is completed with their results.
**Scope:** the agent catalog (`agents/`), the subagent contract
(`schemas/subagent-contract.md`), the class-driven projection writers and gates
of `workflows/bootstrap.md`, the routing manifests (`manifests/skill-registry@1.md`,
`manifests/skill-seniority@1.md`, `manifests/skill-triggers@1.md`), the new
`references/team-execution-protocol.md` (it replaces
`references/domain-execution-protocol.md`), the dispatch sections of
`agents/orchestrator.md` and `agents/coder.md`, the procedure and context texts
that named a domain subagent, V3.29, V3.33, V3.34 and the new V3.35 of
`workflows/system-validation.md`, and rows R-215 and R-217.
**Base:** `b78ee69` on `main`, on top of the uncommitted change of record 0009.
It supersedes the statements of records 0003 and 0004 listed under "Supersedes".

## Context

Record 0003 split development work into six domain subagents (`frontend`,
`backend`, `data`, `devops`, `mobile`, `security`), all read-only. The user
asked to split the subagents by function instead, so that a task of any domain
can run its units in parallel, to keep four main agents, and to follow
agent-teams-lite, gentle-ai and ECC:

> "Divide los subagents como debe ser para ejecutar tareas de la mejor forma
> posible. No solo por front, back, mobile y demás ya que habrían algunos
> subagents que quizá nunca se llamen. […] Pero solo deben quedar 4 como agentes
> principales que son las que ya están y las demás seran para tener subagentes y
> que puedan trabajar en paralelo en una tarea a realizar. Crea los subagentes
> que sean necesarios. Recuerda que cada subagente llamara por debajo las skills
> que sean necesarias y completar una tarea. Guiate de estos repositorios:
> agent-teams-lite, gentle-ai, ECC."

A domain subagent could not write, so no unit of work ran in parallel: every
change went back to one writer. A domain also does not decide which skills a
step needs; the step's function does, and the domain is a lens on it.

## Decision

1. **Four main agents, unchanged in role:** `orchestrator` (the composition
   root), `coder` (a dispatching surface that writes no status file), `explore`
   and `external-auditor`.
2. **Five function subagents replace the six domain subagents:** `planner`
   (reader, `underneath`), `architect` (reader, `parallel`, one instance per
   concern and lens), `implementer` (writer, `parallel`, Sonnet), `verifier`
   (runner, `underneath`, Haiku) and `reviewer` (reader with web tools,
   `parallel`, one instance per lens, finding ids `<LENS>-NNN`). The domain
   arrives as a lens: the skills the dispatch names, read on demand by the
   mechanism of record 0009. `reviewer-pr`, `writer-pr` and `external-auditor`
   stay. No test-writer, documentation writer, build fixer or per-language
   reviewer is created. The catalog has 11 agents (12 before).
3. **Capability classes in the contract** (additive, same schema id). `reader`
   (default) carries only `read grep glob webfetch websearch skill`; `writer`
   exactly `read grep glob edit write` with `editSurface: caller-declared` and
   scope `target-project`; `runner` exactly `read grep glob shell`;
   `state-writer` exactly `read write` with scope `evidence-only`, today only
   `writer-pr`. No function subagent holds both a write tool and a shell (user
   decision "b"). A definition may list `completion.reasons` (`partial`,
   `blocked`, `needs-surface`), valid only with `DETENIDO`. `gate_class`
   rejects an unknown class or a tool outside it.
4. **Per-client sets.** Claude Code projects all 11 agents. OpenCode projects
   9: `implementer` and `verifier` are skipped by class. Codex projects the 5
   readers (`explore`, `planner`, `architect`, `reviewer`, `reviewer-pr`): every
   non-reader is skipped by class, and `writer-pr` content is delivered as text
   there. Where `implementer` or `verifier` is absent, the dispatching surface
   writes and runs the gates inline, as before this change.
5. **OpenCode grants follow the canonical tools.** `webfetch` and `websearch`
   are allowed only to an agent that lists them, and the `shell *` grant of
   `writer-pr` is removed (user message in its turn: "Quitarlo (Recommended)"); its `edit` on the state root stays as
   that client's form of `write`.
6. **Team protocol** (`references/team-execution-protocol.md`): phase to
   function (understand `explore`, prepare `planner`, architect `architect`,
   build `implementer`, validate `verifier` then `reviewer`, deliver the
   dispatching surface); a delegation rule (dispatch only for a named reason;
   a small task stays inline in `coder`); a parallel rule (writers run in
   parallel only on pairwise disjoint edit surfaces, expanded with
   `git ls-files -co --exclude-standard -- ':(glob)…'`; a width above 4 is put
   to the user); a test-first protocol (RED by the `verifier`, then GREEN); and
   bounds (2 correction rounds, at most 6 `implementer` dispatches per unit, 2
   review passes per lens).
7. **Guards, after the enforcement probe.** The design approved in the phase 3
   turn (user message "Sí" to "¿Apruebas empezar la fase 3?") had a
   mechanical layer (L2) of per-path and per-command deny entries in the Claude
   projection. The probe on Claude Code 2.1.340 (`claude -p`, 2026-12-09) showed
   that a path-scoped `disallowedTools` entry removes the whole tool and that a
   `PreToolUse` hook in an agent definition does not run. L2 is not emitted. The
   guards are the tool separation by class, the prompt rules, the dispatching
   surface's snapshot around each wave, and the client's own permission prompts;
   mechanical per-path enforcement is `NOT VERIFIED`
   (`references/subagent-projection.md`, "Enforcement probe"). The probe is a
   one-off run, not a versioned test.
8. **Routing.** Registry targets and trigger delegates name function agents;
   the security trigger goes to `reviewer` with lens `security`; a new `tdd`
   trigger precedes `testing`, which loads only `testing-strategy` and delegates
   to `verifier`; `test-driven-development` moves to `senior-engineer` / build.
9. **Ready record.** One `.v4` → `.v5` bump at the end (stage S7) covers this
   change and record 0009 (user message in its turn: "1. b, 2. sí, 3. sí, 4. sí", item 3).

## Supersedes

Records 0001 to 0009 are history and are not edited. Found with
`grep -nE 'sole writable|only writable|read-only subagents|domain|six|subagent that can spawn' docs/decisions/0003*.md docs/decisions/0004*.md`
and read one by one, these statements are replaced. The other hits are excluded:
record 0003 lines 11, 39, 104-105, 119 and 165-177 and record 0004 lines 5, 15,
59, 102, 159 and 216-234 are scope and context lines, pattern and SOLID rows, and
the agent-mapping and findings tables of their own change.

| Record | Line | Statement | Replaced by |
|---|---|---|---|
| 0003 | 126-128 | No domain subagent writes to the target project; `writer-pr` is the only writable subagent | Decision 3: `implementer` (writer) and `verifier` (runner) act in the target project; `writer-pr` is the only `state-writer` |
| 0003 | 130-143 | Final catalog of ten agents with six domain subagents | Decision 2: 11 agents, five function subagents |
| 0003 | 196-199 | Decision 3: ten agents, eight subagents of which six are domains | Decision 2 (record 0004 had already replaced the count) |
| 0003 | 208-211 | Decision 9: domains, review and audit are read-only; only `writer-pr` writes | Decision 3 |
| 0003 | 212-215 | Decision 10: the six-phase skeleton lives in `references/domain-execution-protocol.md` | Decision 6: the same ladder and step contract in `references/team-execution-protocol.md` |
| 0003 | 216-220 | Decision 11: every domain whose architect phase needs a structure decision lists `architecture-advisor` | Decision 2: `architect` owns it for every lens |
| 0003 | 229-231 | Decision 14: a domain's `staff-reviewer` step is not an independent audit | Decision 2: a `reviewer` lens is not an independent audit; `external-auditor` stays the independent auditor |
| 0004 | 27-29 | `coder` dispatches the read-only domain subagents | Decision 1: `coder` dispatches the function subagents its client has |
| 0004 | 30-32 | `explore` returns the skills each domain subagent needs | Decision 2: `explore` names the skills each function subagent needs as its lens |
| 0004 | 37 | `coder` dispatches only read-only subagents | Decision 1 and the dispatch grant quoted below |
| 0004 | 42 | The six domain subagents stay read-only | Decision 2 |
| 0004 | 77-85 | Catalog rows of `coder`, the six domains and `explore` naming the domains | Decision 2 |
| 0004 | 89-92 | The six domain subagents are unchanged; the other nine are subagents | Decision 2: seven subagents |
| 0004 | 120-122 | `coder`, dispatched as a subagent, can spawn the domain subagents | Decision 6: only a dispatching surface fans out; `coder` run as a subagent does not (`agents/coder.md`, "Boundaries") |
| 0004 | 138-140 | `explore` loads a skill outside its allowlist when a domain subagent needs it | Decision 2: when a function subagent needs it as its lens |
| 0004 | 155-156 | `writer-pr` remains the sole writable subagent | Decision 3 |

Every other decision of records 0003 and 0004 stays authoritative.

## Rejected options

- **Domain subagents with a writer each** (one writer per domain): the same
  file can belong to several domains, and a domain that a task never touches is
  a definition that is never called.
- **One worker with edit and shell** (gentle-ai, option "a′"): rejected by the
  user in favor of separating writers and the runner.
- **Mechanical deny lists in the Claude projection (L2):** the probe showed
  they remove the tool they scope; see decision 7.
- **Worktrees for writers that need the same file:** creating one needs a branch
  name that only the user gives; such units run in sequence instead.
- **`implementer` and `verifier` on OpenCode in this change:** the user message
  in that turn was "Solo Claude Code (Recommended)".

## Decision quotes

Each answer is the user turn right after the quoted question, in Claude Code
session `e2891197-b031-416b-a352-ebf4daf559dc`, 2026-12-08 and 2026-12-09 (UTC).

- Turn of 2026-12-08T23:47Z, after "¿Apruebas empezar la fase 2 con esas respuestas?":
  user message "1.Los que mencionas está bien, 2.Termina F1 y seguimos con lo nuevo a implementar, 3.Se proyecta a esos clientes mencionados"
- Turn of 2026-12-09T04:44Z, after "¿Qué nombre le pongo a la rama de la nueva tarea?":
  user message "Aprobado. main"
- Turn of 2026-12-09T04:56Z, after "1. ¿(a′) o (b)? 2. ¿Codex recibe solo los agentes de lectura (`explore`, `planner`, `architect`, `reviewer`)? 3. ¿Apruebas un único cambio `.v4`→`.v5` al final, que cubra este cambio y el de F1? 4. ¿Eliminamos `test-writer`, como sugiere la lectura?":
  user message "1. b, 2. sí, 3. sí, 4. sí"
- Turn of 2026-12-09T05:11Z, after the three questions after review 2 (Codex with 5 agents, the implementer's reach, live dispatch or `NOT VERIFIED`):
  user message "1.Tu recomendación, 2.HAz lo mejor para completar la tarea lo mejor posible sin huecos en el sistema, 3.Corrida real al final"
- Turn of 2026-12-09T05:43Z, after "¿Qué hacemos con ese `shell *`?" and "¿en OpenCode se proyectan ya `implementer` y `verifier` […] o solo en Claude Code en esta tarea?":
  user message "Quitarlo (Recommended)" and "Solo Claude Code (Recommended)"
- Turn of 2026-12-09T12:49Z, after "**¿Apruebas empezar la fase 3?**", with the edit, shell and dispatch grants listed:
  user message "Sí"
- Turn of 2026-12-09T13:28Z, after "Las sondas reales de Claude Code (versión 2.1.340) mostraron que la capa L2 aprobada no funciona: […] ¿Qué hacemos?":
  user message "HAz lo necesario para que funcione en los diferentes clientes que tenemos"
- Turn of 2026-12-09T14:04Z, after "Do you approve starting stage S4b?":
  user message "Sí, y recuerda que ai-engineering debe funcionar de la mejor manera para cada cliente: Claude, Opencode y Codex"

## Responsibilities

| Unit | Responsibility | Location |
|---|---|---|
| `parse_canonical` | Reads a canonical definition, `class` and `editSurface` included | `workflows/bootstrap.md:238` |
| `emit_projection` | Emits the Codex projection of a reader; returns 4 for any other class | `workflows/bootstrap.md:336` |
| `emit_opencode` | Emits the OpenCode projection; skips writer and runner; derives web grants from the tools | `workflows/bootstrap.md:419` |
| `emit_claude` | Emits the Claude Code projection with the tools of the class | `workflows/bootstrap.md:462` |
| `gate_class` | Rejects an unknown class or a tool outside it | `workflows/bootstrap.md:577` |
| `gate_catalog` | Checks each client's projected set | `workflows/bootstrap.md:745` |
| Team dispatch | Applies the delegation, parallel and test-first rules; N `implementer` run in parallel only on disjoint surfaces | `agents/orchestrator.md:301`, `references/team-execution-protocol.md:117` |

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | Each function agent owns one function: planning, design, writing a unit, running authorized commands, lens review | `agents/planner.md:7`, `agents/architect.md:7`, `agents/implementer.md:8`, `agents/verifier.md:8`, `agents/reviewer.md:7`; `workflows/bootstrap.md` keeps one concern per function (parse, emit per client, gate) |
| OCP | APPLIES | A new function is one agent file plus its registry rows; a new lens is a trigger row | `manifests/skill-registry@1.md`, `manifests/skill-triggers@1.md` |
| LSP | APPLIES | Two `implementer` instances with different surfaces are interchangeable while each stays inside its surface | `references/team-execution-protocol.md:149` |
| ISP | APPLIES | No function subagent holds both a write tool and a shell | `gate_class`, `workflows/bootstrap.md:577`; the capability split is nominal for the `verifier`, whose shell can write (decision 7) |
| DIP | APPLIES | `orchestrator` is the composition root and the only writer of the status file; subagents depend on the contract, only the emitters know a client | `agents/orchestrator.md:270`, `schemas/subagent-contract.md:108` |

| Pattern | Force | Signal | Consumers (`file:line`) | Stack translation |
|---|---|---|---|---|
| Strategy | The skill set of an invocation varies while the agent stays fixed | BE1 | `agents/orchestrator.md:280`, `agents/coder.md:44` | The dispatch names a `lens`; the agent reads the lens skills on demand |
| Adapter | One canonical definition, three client vocabularies | ST1 | `workflows/bootstrap.md:336`, `workflows/bootstrap.md:419`, `workflows/bootstrap.md:462` | Class-driven tool maps in the three emitters |
| Splitter | A task splits into independent units | EIP-10 | `agents/planner.md:7`, `references/team-execution-protocol.md:57` | The `planner` returns units with edit surfaces; the dispatching surface fans out |
| Aggregator | Parallel results join before the next step | EIP-09 | `agents/orchestrator.md:306`, `references/team-execution-protocol.md:120` | A batch of N instances is a join; the `verifier` runs after the writers join |
| Message Router | A skill or trigger routes to the agent that owns it | EIP-02 | `manifests/skill-registry@1.md:29`, `manifests/skill-triggers@1.md:33` | Registry targets and trigger delegates name function agents |
| Mediator | The runner and the writer never talk directly | GOF-17 | `agents/orchestrator.md:309`, `references/team-execution-protocol.md:195` | The dispatching surface passes the `verifier` output to the next `implementer` dispatch |
| Timeout | Every gate command is bounded | RE4 | `agents/verifier.md:64`, `agents/orchestrator.md:306` | The Bash tool timeout parameter on every command of the runner, at most 600000 ms |

Count: 7 selected. Rejected, no signal: Chain of Responsibility, Observer,
Facade, Singleton, Command.

## Limits

- The dispatch, the parallel rule, the snapshot around each wave and the bounds
  are prompt rules. Whether models call the new agents, and how they hold the
  rules, is `NOT VERIFIED` until the live run of stage S6.
- The `verifier`'s shell can write anywhere the shell reaches, and writes
  outside the repository are invisible to the snapshot.
- On OpenCode and Codex no write or gate runs in parallel: the dispatching
  surface does both inline.
- The OpenCode behavior of `writer-pr` without `shell` is `NOT VERIFIED` until
  its probe runs. A Codex run is `NOT VERIFIED`: its local provider was not
  running. Windows and Linux are `NOT VERIFIED`.
## Deviations

None. No contract or source document is cited as a JSON contract; the upstream
repositories are design input, read at their public raw URLs.

## Evidence

- Bootstrap self-test: Claude 11, OpenCode 9, Codex 5 projections, `PASS`.
- Full offline runner (`workflows/system-validation-runner.md`), before the `.v5`
  bump: exit 0, 101 blocks, 96 `PASS`, 3 `REVIEW`, 2 `LIMIT`, 0 `FAIL`.
- A canonical agent that any gate rejects blocks the publication of every
  catalog; V3.29 case 9k asserts it.
- V3.29 `PASS` (36 of 36 controls), V3.33 `PASS` (15 of 15), V3.34 `PASS`
  (8 of 8 mutations), V3.35 `PASS` under `sh`, `bash`, `dash` and `zsh`
  (19 of 19 controls; the dispatch rules, the test-first RED scenario and the
  four main agents of the catalog table included), each run on the working tree of this change.
- Pending, at the end and on the user's word: the live dispatch run and the OpenCode probe.
