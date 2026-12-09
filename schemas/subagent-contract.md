---
id: subagent-contract
schemaVersion: 1
schema: ai-engineering.subagent.v1
title: AI Engineering subagent contract
---

# Subagent contract

Canonical, harness-neutral contract for every subagent in the AI Engineering
System. One definition is authored in `agents/<id>.md` and projected to each
client (OpenCode Markdown, Claude Markdown, Codex TOML, manual guidance). Tools
are named canonically; each projection maps them through its own tool map. The
Codex projection carries `reader` agents only; a writer, a runner, and a
state-writer are not projected to Codex, and only Claude Code projects a writer
and a runner.

This is an adaptation of the ECC agent IR idea, not a copy: it adds delegation
mode, a completion contract, security invariants, and an activity-state
contract. Budgets are report-only here, never a hard gate.

Conformance is verified by structural review over the change set, following
`workflows/output-compliance.md`, and by the executable class gate of the
bootstrap block (`gate_class`) with the controls of validation block V3.34.
The fields below are the authoritative list.

## Required fields

| Field | Type | Constraint | Meaning |
|---|---|---|---|
| `schema` | string | const `ai-engineering.subagent.v1` | Version discriminator; a different value is rejected by the loader. |
| `id` | string | `^[a-z0-9-]+$` | Stable canonical id; the source filename stem in kebab-case. |
| `name` | string | non-empty | Human-readable name shown in logs and the status file. |
| `description` | string | non-empty | When to delegate; consumed by the skill-trigger proxy. |
| `mode` | enum | `underneath` \| `parallel` | `underneath`: the caller waits. `parallel`: the caller may continue and join later. This is the delegation mode, not the client's agent-type flag. |
| `responsibility` | string | non-empty | The single reason this unit changes (SRP). |
| `context` | object | see below | Retrieval inputs: profile plus on-demand skills and references. |
| `tools` | array | enum, see below | Canonical capabilities the subagent may use. |
| `invariants` | object | see below | Security and boundary rules that every projection declares. `noHomeWrite` and `scope` of a `writer` or a `runner` are client rules where the projection lists them and prompt rules otherwise. |
| `completion` | object | see below | What the result contains and how its end is observed. |
| `activity` | object | see below | Visibility contract for the client status bar. |
| `model` | string | optional; `inherit`, `opus`, `sonnet`, `haiku`, `fable`, or a provider-qualified id | Client model hint. A projection that cannot bind it reports `NOT VERIFIED` and never claims it. |
| `body` | string | non-empty | The Markdown body after the frontmatter: system prompt and steps, in English. |
| `class` | enum | optional; `reader` (default) \| `writer` \| `runner` \| `state-writer` | The capability class of the subagent. See `tools` below. An unknown value is rejected by the class gate. |

No additional fields are allowed at the top level beyond the optional `model` and
the optional `class`.

## `context`

| Field | Type | Constraint |
|---|---|---|
| `profile` | enum | `lean@1` or `full@1`; id of a profile in `manifests/context-profiles/`. |
| `skills` | array of string | ids this subagent may load, in retrieval order; `^[a-z0-9-]+$`. |
| `references` | array of string | optional; reference paths relative to the repository root. |

Skills are loaded on demand, never eagerly beyond the profile.

## `tools`

Allowed values: `read`, `grep`, `glob`, `shell`, `webfetch`, `websearch`,
`skill`, `edit`, `write`, `todowrite`, `delegate`.

The `class` of a subagent closes its tool vocabulary. A tool outside the class
is rejected by the class gate.

| `class` | Tools allowed | `readOnly` | `scope` | Notes |
|---|---|---|---|---|
| `reader` (default) | `read`, `grep`, `glob`, `webfetch`, `websearch`, `skill` | `true` | either | Analyst, advisor, reviewer, auditor, compliance check. Never lists `edit`, `write`, `shell`, or `delegate`. `explore` lists `skill`, which loads a skill's content on demand for the function subagent it is preparing. |
| `writer` | exactly `read`, `grep`, `glob`, `edit`, `write` | `false` | `target-project` | Requires the invariant `editSurface: caller-declared`. Never lists `shell`, web tools, `skill`, or `delegate`. |
| `runner` | exactly `read`, `grep`, `glob`, `shell` | `false` | `target-project` | Runs the commands the dispatcher authorizes. Never lists `edit`, `write`, web tools, `skill`, or `delegate`. |
| `state-writer` | exactly `read`, `write` | `false` | `evidence-only` | The only class that writes the neutral state root. Today its only member is `writer-pr`. Never lists `edit`, `shell`, or `delegate`. |

A projection never carries a grant that the canonical definition does not
list. Only Claude Code projects a `writer` and a `runner`. `edit` and `write`
in a `writer` reach any path the client session permissions allow, and the
shell of a `runner` writes wherever the shell reaches: the prohibitions of the
class are enforced by the client where the per-client table of
`references/subagent-projection.md` lists a rule, and by the prompt otherwise.

## `invariants`

| Field | Type | Constraint |
|---|---|---|
| `readOnly` | boolean | `true` = no repository writes. `true` for every `reader`; `false` for every other class. |
| `scope` | enum | `target-project` or `evidence-only`; fixed by the class for `writer`, `runner`, and `state-writer`. |
| `editSurface` | enum | `caller-declared`; required for a `writer`, absent otherwise. The dispatch names the exact repository-relative paths or narrow globs the writer may change, never `.`. A writer stops with `DETENIDO` and `reason: needs-surface` naming the paths it needs when it needs a path outside the surface. |
| `noCommit` | boolean | const `true`; a subagent never creates a commit. |
| `noHomeWrite` | boolean | const `true`; a subagent never writes to home or client-config directories. The single exception is the class `state-writer` (today `writer-pr`), which writes generated PR content to the neutral state root and nowhere else. |
| `timeout` | object | `{ source: client-enforced \| unavailable, seconds?: integer >= 1 }`. `seconds` is required when `source` is `client-enforced`. A declared value with no enforcing timer is `NOT VERIFIED`. |

## `completion`

| Field | Type | Constraint |
|---|---|---|
| `returns` | array | one or more of `findings`, `evidence`, `verdict`, `checklist`, `changes`, `gates`, in the order the result must present them. `changes` is the result of a `writer`; `gates` is the result of a `runner`. |
| `terminalStates` | array | one or more of `TERMINADO`, `DETENIDO`, unique. |
| `reasons` | array | optional; each one of `partial`, `blocked`, `needs-surface`, unique. A result may carry a `reason` only together with `DETENIDO`. `needs-surface` is a local value (the upstream worker reports `interaction_required`). |
| `checklist` | boolean | const `true`; the result carries the subagent's own R-step checklist. |

A delegated result without its checklist is incomplete.

## `activity`

| Field | Type | Constraint |
|---|---|---|
| `states` | array | one or more of `EN_CURSO`, `TERMINADO`, `DETENIDO`, unique. |
| `statusFile` | boolean | const `true`; the `orchestrator` is the only agent that writes the runtime status file in the neutral state root, outside the repository. A `coder` that dispatches returns its results to its caller and writes no status file. |
| `lifecycleAuthority` | string | const `client-status-bar`; no activity line in message prose and no lifecycle label in the task panel. |
