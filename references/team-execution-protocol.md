# Team Execution Protocol

## Purpose

Define how the engineering team executes work: which function each subagent
owns, how a dispatching surface runs them in parallel, and how seniority follows
the skill being used rather than the agent that was dispatched. The
`orchestrator` and the primary `coder` surface dispatch five function subagents
(`planner`, `architect`, `implementer`, `verifier`, `reviewer`) and `explore`.
A subagent owns a **function**; the domain (frontend, backend, mobile, data,
devops, security) arrives as a **lens**: the skills the dispatch names, read on
demand. This reference is the shared behavior of those definitions, so the rule
is authored once.

## Model

- `agents/orchestrator.md` is the composition root. It alone binds the client
  tools, selects and dispatches subagents, and writes the runtime status file.
  `agents/coder.md` is the primary implementation surface: it is a second
  dispatching surface, not a second composition root, and when it dispatches it
  returns the results to its caller and writes no status file. Only a
  dispatching surface fans out; a subagent never dispatches, and `coder` run as
  a subagent does not fan out. The canonical id of the exploration agent is
  `explore`; dispatch it as `Explore` in Claude.
- A function subagent is a thin execution unit. It owns one function, an
  allowlist of skills, and this protocol. It does not own a persona or a domain.
- Skills are **shared capabilities**, not function-owned assets. The `target`
  column in `manifests/skill-registry@1.md` is the default route. The skills a
  dispatch names are the lens; the agent loads them in the phase it owns.
- Seniority is resolved per step from `manifests/skill-seniority@1.md`. The
  subagent adopts it for that step and records it in its returned checklist.

## Functions

| Function | Agent | Class | Phase | Default seniority |
|---|---|---|---|---|
| Read the project | `explore` | reader | `understand` | `tech-lead` |
| Plan the units | `planner` | reader | `prepare` | `tech-lead` |
| Design a concern | `architect` | reader | `architect` | `architect` |
| Write a unit | `implementer` | writer | `build` | `senior-engineer` |
| Run the gates | `verifier` | runner | `validate` | `staff-reviewer` |
| Review a lens | `reviewer` | reader | `validate` | `staff-reviewer` |
| Deliver | the dispatching surface | | `deliver` | `tech-lead` |

The classes are defined in `schemas/subagent-contract.md`: a `reader` has no
write or shell tool; a `writer` has `edit` and `write` and no shell, and works
inside a caller-declared edit surface; a `runner` has `shell` and no `edit` or
`write`. The `implementer` and the `verifier` exist in Claude Code only; where
they are absent (OpenCode, Codex) the dispatching surface writes and runs the
gates inline, as it did before.

## Worked example

A task changes a REST endpoint, its migration and its mobile client. `explore`
reads the project. `architect` runs twice in parallel, one instance for the
backend and data lens and one for the mobile lens, each loading its own skills.
`planner` turns both decisions into three units with disjoint edit surfaces and
marks the endpoint unit `test-first`. The dispatching surface dispatches the
three `implementer` instances in one turn, then the `verifier` with the exact
gate commands, then two `reviewer` instances (engineering and security), and
delivers.

## Seniority ladder

| Seniority | Owns | Does not own |
|---|---|---|
| `architect` | Structure, contracts, patterns, folder trees, schema shape | Unapproved architecture changes |
| `tech-lead` | Rigor, sequencing, dependency package assembly, delivery | Installation or commit |
| `senior-engineer` | Implementation under the quality baseline | Weakening gates for speed |
| `staff-reviewer` | Evidence-based findings; the gate commands of the `verifier`, which returns evidence and judges nothing | Editing the code it reviews |

## Phases

A function subagent runs the phase it owns. A phase may be skipped with a
recorded reason. A phase that changes a material requirement or approved design
stops the subagent and returns the reason to the dispatching surface.

| Phase | Id | Function | Entry | Exit artifact |
|---|---|---|---|---|
| 1 Understand | `understand` | `explore` | Task and evidence available | Normalized requirements, detected stack, rigor |
| 2 Architect | `architect` | `architect` | Requirements understood | Structure decision and pattern selection with forces |
| 3 Prepare | `prepare` | `planner` | Structure decided | Unit plan: surfaces, criteria, gates, marks, and the dependency installation package proposal |
| 4 Build | `build` | `implementer` | Plan approved and package approved by the human | Changed files of each unit |
| 5 Validate | `validate` | `verifier`, then `reviewer` | Change set exists | Gate evidence (command, exit code, output tail), then findings by severity; output not supplied is `NOT VERIFIED` |
| 6 Deliver | `deliver` | dispatching surface | Gate output green, as returned by the `verifier` | Copy-ready delivery content and the returned checklist |

## Step contract

For every step the subagent writes one checklist line before moving on:

```
[ x ] F2 · architect · architecture-advisor → structure decision (pattern set + forces)
```

A line names the phase, the seniority resolved from the manifest, the skill
loaded or the action, and the artifact produced. A step that produces no
artifact does not get a line. The returned checklist carries every line in
execution order. The dispatching surface mirrors every returned checklist into
its own task surface.

## Delegation rule

Work stays inline in the dispatching surface unless a named reason holds:

1. `explore`: reading beyond a small evidence batch;
2. `parallel`: independent units that can run at once;
3. `context`: the parent context would be inflated without need;
4. `gate`: a gate long enough to bound separately (`verifier`);
5. `required-review`: a review a rule requires in a fresh context, the pre-code
   design review (M-99) and the learning-cycle audit.

A unit smaller than a few minutes of work is not worth a dispatch. A small task
(one understood change) is done inline by `coder`; `planner` is dispatched only
for Medium or higher rigor or more than one unit. The dispatching surface
reports the agents and the width before it dispatches and names the reason: it
must record it on the dispatch line of its checklist, by its name above. A dispatch with no recorded reason is a protocol defect, reported
in the phase report.

## Parallel rule

- Independent units go in one turn: N `explore` over disjoint slices, N
  `architect` per concern, N `reviewer` per lens, N `verifier` per scope, N
  `implementer` only when the plan marks the units `parallel` and their declared
  edit surfaces are pairwise disjoint. A batch of N instances is a join: the
  dispatching surface waits for all N.
- **Disjointness** is checked by the dispatching surface by comparing exact paths
  and by expanding every glob with
  `git ls-files -co --exclude-standard -- ':(glob)<surface>'` plus the stated
  new-file directories. Two surfaces that overlap, or a glob that cannot be
  expanded, run in sequence. Units that need the same file run in sequence.
  There are no worktrees.
- A unit with no declared surface is never dispatched. Every declared surface is
  a subset of the approved scope manifest recorded in the task checkpoint
  (`AGENTS.md` M-90, `SCOPE-001`).
- Lockfiles, manifests and configuration are edited only when a surface names
  them. A formatter or linter never runs in a writer: the `verifier` runs it,
  and a rewrite that touches a file outside every surface is a defect reported
  by the post-wave check.
- The `verifier` runs only after the writers of the wave have joined. The
  dispatching surface owns git; no subagent commits.
- The width is the number of independent units. A width above 4 concurrent
  agents is put to the user first, because parallel subagents multiply usage.
- One wave is at most one concern. Each unit gets a review-load verdict before
  the wave, the 25-file gate of `AGENTS.md` M-41 applies to the cumulative
  output before the next wave, and a wave that would cross it is split.
- Parallel `verifier` runs on one working tree can collide on build or cache
  artifacts: the dispatching surface lists the expected outputs in each
  authorization.
- The dispatching surface passes the diff and the changed-file list to each
  `reviewer`, and the exact commands to each `verifier`; each result states what
  it received.

## Edit-surface rule

A declared edit surface is a literal path or a glob, never `.`. The
`implementer` stops with `DETENIDO` and `reason: needs-surface` when it needs a
path outside it. A request inside the approved scope manifest is adjudicated by
the dispatching surface at most once per unit; a second request is `DETENIDO`.
A request beyond the manifest is a human gate.

## Post-wave check

The dispatching surface, not a subagent, takes a snapshot before and after each
wave: `git status --porcelain --ignored`, a digest of `git diff`, and the
ignored files by path, size and modification time (content digests only for
untracked and ignored files inside a declared surface), capped at 50,000
entries; over the cap the ignored set is `NOT VERIFIED`. Its git calls neutralize
configuration (`git -c core.fsmonitor=false -c core.hooksPath=/dev/null`,
`--no-ext-diff --no-textconv`). A changed path outside the union of the declared
surfaces and the approved scope manifest is `DETENIDO`, reported, and nothing is
reverted without the user. Before the `verifier` runs, the dispatching surface
reads the diff of every file the authorized commands execute (tests, package
scripts, configuration, `conftest`, `.npmrc`).

Stated limits: this check is detection at the prompt level and prevents nothing;
writes outside the repository are invisible to it; within one wave it cannot
attribute a change inside surface B to unit A; the client does not enforce a
per-path or per-command deny list for a subagent, so a `verifier` command that
runs a script or an interpreter can write anywhere the shell reaches.

## Test-first protocol

For a unit marked `test-first`:

1. Wave 1: the `implementer` writes tests only (its surface is the test files).
2. The `verifier` runs the named test command expecting a failure and returns
   the command, the non-zero exit and the failing test names.
3. The dispatching surface judges **RED**: tests that fail for the stated
   behavioral reason are RED. Tests that pass mean the behavior exists or the
   test is wrong: `DETENIDO` with `reason: blocked` and the evidence. A failure
   that is not behavioral (for example an import error) is RED only when the
   message names a symbol the plan says the unit will create; otherwise it
   counts as a correction round.
4. Wave 2: the `implementer` writes the code; the `verifier` runs the command
   again (GREEN).

The two-wave split of one unit across two dispatches of the `implementer` is
needed because it has no shell. The loop between a `verifier` failure and an
`implementer` correction is mediated by the dispatching surface.

## Bounds

- At most two correction rounds per unit; the same cause twice is `DETENIDO`
  with `reason: partial`.
- At most 6 `implementer` dispatches per unit, review fixes included: two
  initial dispatches when the unit is test-first, otherwise one; two correction
  rounds; one `needs-surface`; one review-fix pass.
- At most two review passes per lens per wave; two passes without closure end as
  `DETENIDO` with `reason: blocked` and the open findings go to the user.
- The two-pass bound above is per lens inside a wave of the team. The
  whole-artifact independent reviews, the pre-code design review (M-99) and the
  learning-cycle audit, run at most three rounds each (M-135, `AGENTS.md`).
- These bounds are prompt-level rules, `NOT VERIFIED` except as a live
  dispatched run exercises them; they are not code retry loops.

## Envelope mapping

The result envelope of a subagent maps to the contract as follows: `status` is
`TERMINADO` or `DETENIDO`, with a `reason` only together with `DETENIDO`;
`artifacts` is `changes` (writer), `gates` (runner) or `evidence`; `risks` and
`next` are lines of the result; `skill_resolution` is the list of skill ids
read.

| Reason | Trigger |
|---|---|
| `partial` | Part of a unit is done and the rest cannot be, or the same cause failed twice |
| `blocked` | The unit cannot proceed: an unauthorized command, tests that already pass, two review passes without closure |
| `needs-surface` | The `implementer` needs a path outside its declared surface |

## Boundaries

- A reader is `readOnly`: it returns artifacts and evidence and never writes to
  the target repository, installs packages, commits, publishes, or writes to the
  home or client-configuration directories.
- A writer changes only its declared surface and never commits. A runner runs
  only the authorized commands and never edits.
- The `prepare` step on dependencies produces an installation package only.
  `workflows/dependency-assessment.md` requires explicit human authorization
  before anything is installed; the dispatching surface performs it.
- A review reports findings with `file:line` and a severity and never edits the
  code under review. An applicable `NOT VERIFIED` blocks.
- Every external call carries a timeout enforced by the client tool. A client
  with no enforced timeout is reported `NOT VERIFIED`, never claimed as bound.
- Scope and evidence-only paths come from the dispatcher's task context. A path
  supplied as reference stays read-only.

## Completion

A subagent returns the artifacts of its class (`findings`, `evidence`,
`verdict`, `changes`, `gates`) and its `checklist`, then ends with `TERMINADO`
and the result or `DETENIDO` with the reason. A result without its checklist is
incomplete and the dispatching surface asks for it before reporting the phase.

## Validation

Check a function definition against this protocol: its allowlist contains only
real skill ids and is a subset of the ceiling the registry gives it, every step
in its sample trace resolves a seniority row, no step grants a write capability
to a reader, and the returned checklist format matches the step contract above.
Verify the manifest and the registry name the same skill set in both directions.
