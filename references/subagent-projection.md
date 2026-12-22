# Subagent projection

## Purpose

Define how one canonical subagent definition (`agents/<id>.md`, conforming to
`schemas/subagent-contract.md`) is projected to each client, and which
invariants survive every projection. Load this reference when authoring,
reviewing, or validating a projection.

This is provider-neutral. It does not assume a client exposes a given tool or
surface; where a capability is absent, the projection reports it and the check
is `NOT VERIFIED` with the capability named
(`references/portability.md`, "Degradation rules").

## Model

One canonical definition, many thin projections. The canonical Markdown file
is the single source of truth. Projections contain no independent behavior:
they name the same `id`, `description`, retrieval profile, and tool
capabilities, and translate them to the client's native format. A change to
behavior is made once, in the canonical file.

The composition root is `agents/orchestrator.md`. It alone binds the client
tools and selects the concrete adapters, and it selects and dispatches the
subagents. A subagent never dispatches another subagent unless its contract
explicitly lists the `delegate` capability. `coder` is a primary implementation
surface, not a subagent and not a second composition root: as a dispatching
surface it may dispatch the same subagents the orchestrator does, including the
writer and runner classes, it returns the results to its caller and writes no
status file, and it writes only inside the target project. It is outside the v1 subagent contract, so the `delegate` field does
not apply to it; the client's agent-dispatch tool is its mechanism. It does not
bind client tools or select concrete adapters.

## Catalog

The catalog has four main agents and seven subagents. "Main" is a catalog
label: OpenCode runs `orchestrator`, `coder` and `external-auditor` as primary
agents and `explore` as a subagent, and Claude Code has no primary or subagent
flag.

| id | role | class | projected to |
|---|---|---|---|
| `orchestrator` | main | legacy | Claude Code, OpenCode |
| `coder` | main | legacy | Claude Code, OpenCode |
| `explore` | main | `reader` | Claude Code, OpenCode, Codex |
| `external-auditor` | main | legacy | Claude Code, OpenCode |
| `planner` | subagent | `reader` | Claude Code, OpenCode, Codex |
| `architect` | subagent | `reader` | Claude Code, OpenCode, Codex |
| `reviewer` | subagent | `reader` | Claude Code, OpenCode, Codex |
| `reviewer-pr` | subagent | `reader` | Claude Code, OpenCode, Codex |
| `implementer` | subagent | `writer` | Claude Code |
| `verifier` | subagent | `runner` | Claude Code |
| `writer-pr` | subagent | `state-writer` | Claude Code, OpenCode |

## Canonical tool map

The contract names capabilities, never client tool names. Each projection maps
a capability to its client tool and records the mapping. A capability the
client cannot express is omitted from the projection and reported; it is never
silently replaced with a different tool.

| Capability | Meaning | Projected where supported |
|---|---|---|
| `read` | Read a file at a path | Native read tool of the client |
| `grep` | Search file contents | Native search tool |
| `glob` | Match file paths | Native glob tool |
| `shell` | Run a bounded shell command | Native shell tool. Claude's Bash tool takes a per-call timeout parameter, which the runner prompt requires on every command (at most 600 seconds); the contract keeps `timeout.source: unavailable` |
| `webfetch` | Read a public URL | Native fetch tool |
| `websearch` | Search the public web | Native web-search tool |
| `skill` | Load a skill's content on demand | Native skill tool; `explore` uses it to name the skills a team subagent needs as its lens |
| `edit` | Modify an existing file | Native edit tool (class `writer` only) |
| `write` | Create a file | Native write tool (classes `writer` and `state-writer` only) |
| `todowrite` | Maintain the native task panel | Native task tool, no lifecycle labels |
| `delegate` | Dispatch a further subagent | Native subagent tool; the composition root or a primary implementation surface only |

The tools of a subagent follow its class (`schemas/subagent-contract.md`):

| Class | Agents | Tools | Reaches |
|---|---|---|---|
| `reader` | `explore`, `planner`, `architect`, `reviewer`, `reviewer-pr` | `read`, `grep`, `glob`; `reviewer` also `webfetch` and `websearch`; `explore` also `webfetch`, `websearch` and `skill` | Claude, OpenCode, Codex |
| `writer` | `implementer` | `read`, `grep`, `glob`, `edit`, `write`; no shell | Claude Code only |
| `runner` | `verifier` | `read`, `grep`, `glob`, `shell`; no `edit` or `write` | Claude Code only |
| `state-writer` | `writer-pr` | `read`, `write`; writes only generated PR content to a per-run directory under the neutral state root | Claude Code and OpenCode |

No agent lists `delegate`: only a dispatching surface (the orchestrator, or
`coder` as a primary session) fans out. `writer` and `runner` write the target
project only through a declared edit surface or an authorized command list, both
prompt-level rules. Where the client does not carry them (OpenCode, Codex) the
dispatching surface writes and runs the gates inline. `coder` is a primary
implementation surface, not a subagent: it writes application code inside the
target project and is outside the class rules.

A projection never carries a grant the canonical definition does not list. The
OpenCode `webfetch` and `websearch` allows are emitted only for an agent whose
canonical tools list them, and the OpenCode `edit` on the state root is the form
in which that client authorizes the `write` of `writer-pr`; `writer-pr` gets no
`shell` there.

**Enforcement probe (Claude Code 2.1.340, `claude -p`, 2026-12-09).** A
path-scoped `disallowedTools` entry (`Write(<path>)`, `Edit(<path>)`,
`Bash(<pattern>)`) in an agent definition removed the whole tool from the
subagent, and a `PreToolUse` hook declared in an agent definition did not run;
only a hook in the user settings blocked a path. The projection therefore emits
no per-path or per-command deny list: the separation of tools by class, the
prompt rules, the dispatching surface's snapshot around each wave
(`references/team-execution-protocol.md`, "Post-wave check") and the client's own
permission prompts are the guards, and mechanical per-path enforcement is
`NOT VERIFIED`. A user may add a settings-level hook; the bootstrap never writes
the user settings. The Claude Code documentation states that hooks in the user
settings also run inside subagents, and `references/client-guardrails.md` carries
an opt-in guard for them; one live session of 2026-12-22 ran it in a subagent. Each is a one-off probe, not
a versioned test.

## Security invariants (every projection)

These come from the contract's `invariants` object and are non-negotiable in
every client:

- `readOnly`: a reader subagent performs no repository writes. Its projection
  grants no write tool. A `writer` or `runner` is `readOnly: false` and
  `scope: target-project`; a `state-writer` is `scope: evidence-only`.
- `scope`: `evidence-only` means the subagent reads evidence paths but never
  modifies them; the target project is the only writable scope and only for a
  writable agent acting inside it.
- `noCommit`: no subagent creates a commit. Commit approval is a human gate in
  the caller session.
- `noHomeWrite`: no subagent writes to the home or client-configuration
  directories, except the `state-writer` class (`writer-pr`) writing generated PR
  content to the neutral state root. Only the orchestrator writes the runtime
  status file, and only
  after the human gate in Phase D authorizes the client configuration paths.
- `timeout`: a declared bound counts only when the client tool enforces it. If
  the tool exposes no enforced timeout, the projection records `unavailable`
  and boundedness is `NOT VERIFIED`; the caller applies Phase 7 of
  `workflows/session-resilience.md` (report symptoms, timestamps and affected
  step; no unverified root cause; checkpoint and recover), and never claims a
  hard stop.

## Retrieval profiles

A projection never loads the full skill catalog. It selects a profile:

- `lean@1`: the minimum discovery kernel for routing; most skills stay routed.
- `full@1`: the complete set for deep audit or design tasks.

Profiles are data in `manifests/context-profiles/`, not executable emitters.
They are read by the orchestrator to decide what context a dispatched subagent
receives. Overriding a budget reports and refines retrieval; it never becomes
a hard token gate (`workflows/session-resilience.md`, "Token and Context
Efficiency").

The optional `model` field is a client hint. The Claude projection emits it and
binds `opus`, `sonnet` and `haiku`; `explore` is projected as `Explore` so it
overrides the built-in Explore and keeps `model: haiku`. A client that cannot
bind it omits it and reports `NOT VERIFIED`, and never claims the model.

## Activity-state map

The status file is `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/activity/<repo-slug>.json`,
under the neutral state root and outside the repository. The orchestrator
writes it at dispatch and at closure. The client status bar is the lifecycle
authority; there is no activity line in message prose and no lifecycle label in
the task panel.

| Contract state | Status value | Terminal? | Step marker |
|---|---|---|---|
| `EN_CURSO` | `running` | no | `in_progress` |
| `TERMINADO` | `done` | yes | `completed` |
| `DETENIDO` | `stopped` | yes | `[ ! ]` plus the reason |

The file is keyed by session or run in addition to the repository slug, written
atomically, closed on anomalous termination through Phase 7, and expires stale
state so the bar never shows `done` while a subagent is active. Where a client
has no configurable status bar, the indicator is `NOT VERIFIED` for that
client; the design does not depend on it.

The step markers in the task panel remain the canonical `[ x ]`, `[   ]`,
`[ ! ]` (`AGENTS.md`, "Phase Checklist"); the panel mirrors progress only and
carries no lifecycle label.

## Per-client projections

The canonical `agents/<id>.md` is the source of truth and validates against
`schemas/subagent-contract.md`. Its `mode` field means delegation
mode (`underneath` / `parallel`), not the client's agent-type flag; the
projection records that value in a note and the canonical file still wins on
conflict. Each client gets the set it can run: Claude carries every canonical
agent (11 with the legacy `orchestrator`, `coder` and `external-auditor`),
OpenCode carries 9 (no `implementer` and no `verifier`), and Codex carries the 5
readers (`explore`, `planner`, `architect`, `reviewer`, `reviewer-pr`;
`writer-pr` is not projected to Codex because its read-only sandbox cannot
write, so the PR content is delivered as text there). OpenCode projections emit
`mode: subagent` for every projected canonical agent: on OpenCode only `Plan`,
`Build`, `orchestrator`, `coder` and `external-auditor` are agents, and every
other definition is a subagent visible
through the native subagent picker, not the interactive agent list. Claude has
no client-level agent/subagent flag: it ignores `mode`, discovers every
definition as a subagent, and `claude --agent <id>` can run any of them as the
main session agent. The five-agent restriction is therefore enforced by the
canonical catalog and the OpenCode gate; Claude enforcement is `NOT VERIFIED`.
The projector skips an agent by class with its own status and counter, so a
client never receives a definition it cannot run.
The canonical id is `explore`; the Claude projection's `name` is `Explore` so
it overrides the built-in. Callers dispatch `explore` in OpenCode and `Explore`
in Claude; the dispatch protocol resolves the client projection. Read-only is
enforced by the deny-first permission block on OpenCode and by the native tool
grants on Claude, not by the client mode. At bootstrap, OpenCode and Claude
receive generated native Markdown projections and Codex receives generated TOML
projections under
`${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/projections/<client>/agents/`;
that path is a stable symlink to a versioned catalog. The client discovery links
point at the stable path. Legacy canonical files without the v1 schema are
passed through to both Markdown clients so the full catalogue stays
discoverable; the OpenCode copy drops the semantic model hint because OpenCode
binds a provider-qualified id, and the Claude copy of `external-auditor` denies
the writing and dispatch tools because Claude does not read the OpenCode
permission block. `Bash` remains available on Claude because the auditor
executes read-only evidence commands; a shell write is a prompt-level
violation, not a mechanically denied one, so Claude mechanical read-only for
`Bash` is `NOT VERIFIED`. No projection is stored in the repository.

| Client | Native projection | Status-bar support |
|---|---|---|
| OpenCode | `<id>.md` generated at bootstrap: native frontmatter, deny-first permissions, per-id skill grants, and an on-demand sentence that names the allowed Skill ids; linked at the client discovery path | Native task navigation; no configurable count bar in v2.3.2 (`NOT VERIFIED`) |
| Claude Code | `<id>.md` generated at bootstrap: native `name`/`description`/`tools` and no `skills` key, so no Skill is preloaded; an on-demand sentence names the allowed ids, `<root>/skills/<id>/SKILL.md`, `DETENIDO`, and the read rule `Read(/<root>/**)`, which the user adds to the user settings (a human gate; the bootstrap prints a `NOTE` while it is absent); linked at the client discovery path | `statusLine` in the user configuration file, resolved at setup time; writing it is a human gate |
| Codex | `<id>.toml` generated at bootstrap from the canonical files, outside the repository, with an on-demand sentence that names the allowed ids, `<root>/skills/<id>/SKILL.md`, and `DETENIDO`, and linked at the client discovery path | `SubagentStart`/`SubagentStop` hooks with a bounded bridge; real trigger in the user session `NOT VERIFIED` |
| Other chat clients | Manual selection from the canonical definition using the retrieval profile | No native bar; `NOT VERIFIED`, documented only |

All three generators live in the single POSIX bootstrap block of
`workflows/bootstrap.md`: one awk parse feeds the Codex, OpenCode and Claude
writers, each output has a structural gate, and an executing self-test covers
rejection, capability mapping, catalog completeness and idempotency. Legacy
canonical files without the v1 schema use the client-aware pass-through
described above. A run stages the complete catalog in a private temp directory,
checks the exact id set and count, then swaps the stable symlink with
`rename(2)`. A
client therefore sees either the previous complete catalog or the next complete
one, never a partial list — the failure that originally cached a broken agent
catalog. Superseded versioned directories are pruned only after a successful
swap. The generated catalogs are runtime targets, not checked-in projections.

Writing a client configuration file in the home directory is a human decision
gate: the exact paths require verbatim approval before any write. Client paths
in this reference resolve from environment variables; no machine-specific
absolute path is named.

## Delegation completion contract

A delegated result is incomplete unless it contains the fields named by the
contract's `completion.returns` and its own R-step checklist. A result that
carries no checklist is asked for it before the phase is reported. The caller
mirrors the subagent's checklist into its own panel before delegation and
rewrites it from each returned checklist
(`workflows/session-resilience.md`, "Delegated work").

## Validation

Validate each canonical definition against the contract in
`schemas/subagent-contract.md`: required fields present, field types and enums
respected, reader agents granted no write or delegate capability. The repository
is documentation-only, so validation is structural review over the change set
(`workflows/output-compliance.md`), not an executable JSON Schema check. Then
check, per projection: same `id` and description, same profile, no capability
the client cannot express, invariants preserved, and no write or commit granted
to a reader. A failing projection blocks the change set that introduces it. For
all three clients, the bootstrap structural gate, the staged catalog gate and
the executing self-test are the projection checks (`workflows/bootstrap.md`,
"The block"); the generated files are outside the change set and are never
checked in. The live catalog is checked with `opencode api get /api/agent`: every
id of the OpenCode set (9) must be present and `implementer` and `verifier`
absent; the only non-`subagent` custom ids are
`orchestrator`, `coder` and `external-auditor`; `Plan` and `Build` are the
built-in agents on OpenCode. Claude has `Plan` but no `Build`. Every other
custom id must report `mode: subagent`.
