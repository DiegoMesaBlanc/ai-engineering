# Session Resilience Workflow

## Goal

Allow long-running engineering tasks to survive context compaction
(`/compact`) and a new session (`/new`) without losing verified progress,
reconstructing state manually, or closing and reopening the terminal.

This workflow is the canonical definition of checkpoint and recovery
behavior. `AGENTS.md` states the policy; `commands/save-checkpoint.md` and
`commands/resume-work.md` are client adapters that delegate here.

Checkpointing and recovery are read-only with respect to the target
project's source tree. The only file written is the checkpoint itself, in
the user-level handoff directory.

---

## Phase 1 — Resolve the Target

Determine:

- repository root
- task identifier, when available
- branch
- base commit
- current HEAD
- working-tree state

Use local Git inspection. Do not modify the working tree to gather this
information.

If the repository root or branch cannot be established, report the missing
information instead of guessing.

---

## Phase 2 — Handoff Location

The checkpoint is written to the user-level handoff directory **outside the
target project's source tree**, using a provider-neutral root that is not
tied to any single client:

```
${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/handoffs/<repo-slug>/<task-slug>.md
```

Rules:

- `AI_ENGINEERING_STATE_HOME` overrides the root when configured and valid;
  otherwise the default `$HOME/.ai-engineering` is used.
- Derive `<repo-slug>` from the repository root directory name.
- Derive `<task-slug>` from the task identifier. When no task identifier
  exists, `/save-checkpoint` generates a unique checkpoint identifier and uses it
  as the task slug. Never use the branch name as the task slug: two tasks
  on the same branch would reach the same path.
- A checkpoint may be updated only when it unambiguously belongs to the
  current task, identified by the same repository root and the same task
  identifier or generated checkpoint identifier. Never overwrite a
  checkpoint that belongs to a different task.
- Never write checkpoints inside the target project's source tree or into
  the canonical ai-engineering repository's tracked files.
- Re-checkpointing the same task may update that task's own checkpoint.

### Safe identifier normalization

Normalize every identifier that becomes a path component before deriving
a checkpoint path:

- Accept task and checkpoint identifiers composed only of ASCII letters,
  digits, `-`, `_`, and `.`, with a bounded length (up to 128 characters).
- Reject empty identifiers, path separators (`/` and `\`), the components
  `.` and `..`, and any other character outside the accepted set.
- Never concatenate an untrusted identifier directly into a path.
- After building the path, resolve it and verify that the resolved path
  still starts with the canonical handoff directory. Reject the write when
  the target escapes that directory or when any symlink along the path
  points outside it.
- Apply the same normalization to a task identifier used as the task slug
  and to any identifier supplied as a checkpoint or resume argument.

The handoff directory contains only checkpoint metadata. Never store
credentials, tokens, secrets, cookies, private keys, or private content
values in a checkpoint.

---

## Phase 3 — Checkpoint Contents

A checkpoint records at least:

- Repository root.
- Task identifier.
- Checkpoint identifier, when the task identifier is absent.
- Branch.
- Base commit.
- Current HEAD.
- Git status summary.
- Staged, unstaged, and untracked changes.
- Objective.
- Phase plan, with the phases completed and the one in progress.
- The current checklist, with the state of every step.
- The pending approval gate, when one is open.
- The approved scope manifest, which is recorded at alignment before the first file write: every path the approved requirement authorizes, the
  changed values it names, or an explicit empty list for an analysis-only task (M-90,
  M-91). A field that was never recorded is written as `NOT RECORDED`, never omitted.
- Teardown and cleanup steps, each with its target path, its authorization status, and
  its state: `DONE`, `NOT DONE` with the reason, or `accepted in writing` with the user's
  quoted message (M-89, M-93).
- Human approvals, each with the verbatim user message and its turn (M-92), one per line:
  `- User, verbatim: "<message>", in turn <T>.` The line starts with `User` (or `Usuario`),
  the message is in double quotes, and `<T>` is the turn number; `AUDIT-SKIP-001` reads this form.
- The rigor level, recorded at alignment with the scope manifest as
  `rigor: <level> (approved: turn <T>)`, where `<T>` is the turn of the quoted
  alignment approval; the Risk-proportional audit (M-136) reads it.
- The `Gate` field, one entry for each Skill proposal of the task (M-138), or `none`: the key, the cause or the
  need, the coverage reviewed, the output, the justification, the status observed, and the approval or rejection
  quote with its turn. The learning cycle of the same task converts it into a gate file and an index row
  (`workflows/task-to-code.md`, "Learning Cycle" step 4); a task that stops before its cycle leaves only this record.
  For a new Skill it also records the path of the evaluation root with the quote that authorizes it, the approved cost
  estimate, the SHA-256 of the candidate, the pending-eval state, and the result id.
- Review records of the design review and the learning-cycle audit, one per run, each with
  `round: N of 3`, its verdict, and its findings with their dispositions (M-135: at most three rounds).
  A run appends its entry when it starts.
- The learning-cycle record block, once the task has run its learning cycle. It is written
  after every other field, as the last element of the checkpoint ("Learning-cycle record block" below).
- Completed work.
- Decisions and rationale.
- Changed files.
- Validation evidence actually observed.
- Blockers.
- Exact next actions.

When a field cannot be determined, record it explicitly as unknown rather
than inventing a value.

### Learning-cycle record block

The commit gate reads the learning-cycle record (M-122) from the last three non-blank lines of
the checkpoint (`audit_record_line`, `AUDIT-SKIP-001`, `workflows/output-compliance.md`): three
backticks followed by `audit-record`, one record line, and three backticks. The lines are written
with no indentation; they are indented here only to show them:

    ```audit-record
    external-auditor round: 2 of 3, verdict FAIL, open P0: 0, open P1: 0
    ```

The record line takes one of three exact forms:

- `external-auditor round: <n> of 3, verdict <V>, open P0: <a>, open P1: <b>`, where `<V>` is
  `PASS`, `PASS WITH FINDINGS`, `FAIL`, `BLOCKED`, or `NOT VERIFIED (M-137 accepted)`, the last only
  when the user accepted every `NOT VERIFIED` item in writing. The gate passes it only
  when both counts are `0`.
- `auditor not started: empty scope`.
- `auditor not started: rigor R1, AUDIT-SKIP-001 SKIP-OK, repeats: 0`.

Findings, evidence, and earlier rounds stay in prose above the block. How it is written:

- It is written when the audit run returns and its P2 and P3 fixes are applied.
- In whatever order a write of the checkpoint places its other fields, the block is its last
  element. After any later entry, the block is appended again at the end. A run appends its
  entry when it starts, so an earlier record is then no longer at the end and does not pass.
- `open P0` and `open P1` count the findings of the change set that the last run returned. A fix
  does not lower them; only a later run does. A finding that `ORIGIN-001` confirms as
  pre-existing is not counted, except a violation in a unit the change consumes, which stays
  counted until it is corrected.
- Once a run with an open P0 or P1 is recorded, the closing record is a later run, never a skip.
- After a P2 or P3 fix, the record repeats the counts of the same run. Any other change to
  audited content needs a new run.
- The record of a run is written only when the run counts under M-135 (it returned a report and
  its independence was established); no acceptance criterion of the run is left `FAIL` and
  unfixed; no applicable dimension is `NOT VERIFIED`, except for items the user accepted in
  writing under M-137, each quoted; and every finding of a failed dimension is fixed, for the change set and the
  units it consumes, and recorded `not independently re-verified`.

A checkpoint that records the run or the skip in another form fails the gate until the block is
appended.

---

## Phase 4 — Checkpoint Procedure

1. Resolve the target and handoff location (Phase 1 and Phase 2).
2. When no task identifier exists, generate a unique checkpoint identifier
   and use it as the task slug.
3. Inspect Git state: branch, base commit, HEAD, status, staged, unstaged,
   and untracked changes, and changed files.
4. Summarize objective, completed work, decisions, blockers, and next
   actions from the current session.
5. Record only validation evidence that was actually executed, including
   the command and its observed result. Do not record a validation as
   passed without evidence.
6. Write the checkpoint to the task-scoped handoff path. When the task has a learning-cycle
   record, write its block last, after every other field.
7. Do not stage, commit, reset, stash, checkout, or edit source files as a
   side effect. Preserve all uncommitted work.

A checkpoint is a snapshot. It does not replace the working tree, and it
does not authorize any commit, push, merge, or remote action.

---

## Phase 5 — Recovery Procedure

1. Read the requested checkpoint.
2. Treat the checkpoint as a recovery guide, not as proof that the
   described state still exists.
3. Verify the actual repository root, branch, HEAD, and working-tree state.
4. Compare the verified state with the checkpoint and detect divergence,
   including a changed branch, moved HEAD, missing or additional changes,
   and validation that cannot be confirmed.
5. Preserve current work. Do not reset, stash, discard, or overwrite
   uncommitted changes to match the checkpoint.
6. Continue from the first incomplete action instead of repeating completed
   phases.
7. Re-emit the phase plan and the current checklist, and re-populate the
   client's native task surface when it exposes one, **before the next tool
   call**. A resumed session that continues silently has lost the contract.
8. Never claim a prior validation passed without recorded evidence; when
   evidence is missing or stale, re-execute the relevant check or report it
   as not verified.

If the checkpoint's repository root, branch, or task does not match the
current workspace, report the mismatch and ask before proceeding.

When more than one checkpoint exists for the current repository and branch,
list the available checkpoints with their task or checkpoint identifiers and
ask which to resume instead of guessing.

---

## Phase 6 — Context Management

- Keep automatic compaction enabled.
- Prune or discard old tool output where the client supports it instead of
  disabling compaction.
- Do not introduce undocumented context-threshold configuration keys.
- Use focused file reads, bounded tool output, and concise subagent
  summaries to limit context growth.
- **The operating contract survives compaction.** The summary preserves the
  phase plan, the current checklist, and any pending gate. A summary that keeps
  the objective and drops them leaves the session without the rules it was
  following.
- **After a compaction, a server restart, or an automatic model switch**, the
  plan and the checklist are re-emitted and the native surface re-populated
  before the next tool call, so the session continues under the same contract.
- Checkpoint at logical phase boundaries, before expensive validations, and
  before a context reset when needed.
- Do not depend solely on a displayed context percentage to decide when to
  checkpoint.
- Never require closing and reopening the terminal as the normal recovery
  path.
- Do not add an experimental compaction plugin unless a demonstrated
  requirement cannot be met with stable built-in functionality.

### Token and Context Efficiency

Use the smallest context that is sufficient for a correct, validated result,
not the absolute minimum token count. Keep context spend proportional to the
task, independently of the client.

Before broad exploration, record a **Context Manifest** covering:

- target project root and evidence-only paths;
- task type and provisional rigor;
- Skills and references expected to be needed;
- likely files, modules, or documentation sections;
- exploration budget and stop condition.

#### Soft exploration budgets

These are initial defaults, calibrated from measured tasks rather than
intuition. They apply to **exploration before implementation** and exclude
mandatory edits, tests, formatting, build, and validation.

| Rigor | Exploration tool calls | Unique files read | Skills loaded |
|---|---:|---:|---:|
| R1 | 4 | 3 | 1 |
| R2 | 10 | 8 | 2 |
| R3 | 20 | 15 | 3 |
| R4 | explicit plan | explicit plan | explicit plan |

A budget is a soft stop-and-report threshold, not a hard failure. If
correctness, safety, or required validation needs more context, record the
reason in the working interpretation and continue. If the expansion changes
the task scope, stop and ask before proceeding.

#### Retrieval rules

- Prefer targeted searches and ranged reads over loading whole files or
  whole sites.
- Keep tool output bounded; summarize large results instead of pasting them
  back, and discard or prune stale output where the client supports it.
- Delegate broad or exploratory search to subagents and consume their
  concise summary rather than their full transcript.
- Do not re-read or re-derive information already established earlier in the
  session; reuse prior analysis when the task state has not changed.
- Load only the Skills, references, and documentation relevant to the
  current task; never preload the entire knowledge base.
- For review and audit work, inspect the diff first and expand only where
  the diff requires repository context.
- Checkpoint before a large expansion or an expensive validation so progress
  survives a context reset instead of being repeated.

#### Stop rules

- Two consecutive searches add no new evidence: summarize and decide.
- The exploration budget is reached: report what is known, what is missing,
  and the proposed next step.
- A new repository area is needed: update the Context Manifest before
  exploring it.
- Token savings would reduce correctness, safety, or validation: stop
  optimizing.

#### Measurement

Where the client exposes per-session or per-message usage, record input,
output, reasoning, cache reads and writes, tool calls, unique and repeated
file reads, Skills loaded, and compactions. Aggregate subagent sessions into
the parent task. Use `references/token-efficiency.md` for the metric
definitions and optional client-specific queries.

Metrics guide calibration; they never justify skipping required evidence,
tests, or validation. **Never trade correctness, safety, or validation for
lower token use.** The canonical wording is in `AGENTS.md`.

---

## Phase 7 — Suspected Hangs

If a session appears stalled during compaction or a long operation:

- Report the observed symptoms, timestamps, and affected step.
- Do not assert an unverified root cause.
- Recommend the smallest safe next step, such as completing a checkpoint
  when possible, then recovering in a new session with `/resume-work`.
- Do not claim that closing and reopening the terminal is required.

For a silent subagent the same procedure applies to the delegated step: report
the symptoms, timestamps, and affected step; record boundedness as `NOT VERIFIED`
when the client exposes no enforced timeout; close the activity entry as
`DETENIDO` with the observed reason; checkpoint and recover. The bar is the
lifecycle authority, so no terminal state is claimed in the message prose.

---

## Activity status file

The activity indicator is a client status bar, not a line in message prose and
not a lifecycle label in the task panel. The Orchestrator writes runtime state
to `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/activity/<repo-slug>.json`,
where `<repo-slug>` is `basename` of `git rev-parse --show-toplevel`, resolved at
write and read time. The file is system state under the neutral root; it is
never added to the repository or to the change set.

### Schema

| Field | Meaning |
|---|---|
| `schema` | constant `ai-engineering.activity.v1` |
| `repo` | repository slug resolved at runtime |
| `status` | aggregate `running`, `done`, or `stopped` |
| `updatedAt` | timestamp of the last write |
| `sessions` | map keyed by session id; when the client gives no id, by agent name plus a note |
| `sessions.<id>.status` | `EN_CURSO`, `TERMINADO`, or `DETENIDO` |
| `sessions.<id>.phase` / `.step` | the work the entry represents |
| `sessions.<id>.heartbeat` | timestamp refreshed at every step transition |
| `sessions.<id>.timeout` | the enforced client timeout value, or `NOT VERIFIED` |

The aggregate is `running` while any non-stale session is `EN_CURSO`; otherwise
`stopped` if any session is `DETENIDO`; otherwise `done`. A stale entry — no
heartbeat beyond the declared observation window — is closed by the next
orchestrator write or recovery and cannot keep the bar at `running` once that
write happens. The bar itself does not compute staleness, so a session that
ends without a write leaves its last value: this limit is `NOT VERIFIED` for a
client that cannot evaluate it. The mapping of contract states to bar values is
in `references/subagent-projection.md` ("Activity-state map").

### Lifecycle

1. **Dispatch.** Mirror the delegated phase and its steps into the native panel,
   then add the `EN_CURSO` entry with the session id, phase, step, and heartbeat
   before the subagent tool is called.
2. **Step transition.** Refresh the heartbeat and the step name. A panel rewrite
   alone does not replace this write.
3. **Return.** Set the entry to `TERMINADO`, or `DETENIDO` with the reason, then
   rewrite the panel from the returned checklist before joining the findings.
4. **Anomalous termination.** Apply Phase 7, close the entry as `DETENIDO` with
   the observed reason, and checkpoint. No unverified root cause is asserted.

Writes are atomic: a temporary file in the same directory is `mv`-ed over the
status file. Keying by session prevents two sessions acting on the same
repository from overwriting each other's state. No write is made inside the
target project.

### Observation scenario (versioned)

| Event | `status` | Panel | Message |
|---|---|---|---|
| before dispatch | previous value | delegated steps pending | phase plan shown |
| dispatch | `running` | delegated steps `in_progress` | no lifecycle word |
| step transition | `running`, heartbeat refreshed | step states updated | checklist leads |
| return with checklist | `done` or `stopped` | rewritten from returned checklist | findings joined |
| silent subagent | `running`, then `stopped` with reason | blocked step reason | Phase 7 report |

Claude Code reads the aggregate with a `statusLine` command; its spacing-
tolerant form and single-line rendered output were verified on 2026-11-22
(decision 0002, "Visibility follow-up"). Codex has no configurable bar: lifecycle
hooks mirror activity and emit a notification, but the bar itself is `NOT
VERIFIED` and the hooks require one-time trust via `/hooks`. OpenCode V2 has
native running-subagent indicators (`down` opens the subagent picker; `right`/
`left` move between child sessions and the TUI footer shows `<n> subagent(s)`),
but no configurable bar that reads this activity file; the in-session rendering
is `NOT VERIFIED` from a headless check. Clients without a configurable bar are
`NOT VERIFIED` for the bar. The panel and the workflow gates do not depend on it.

---

## Phase Plan

Before the work starts, in every task, the agent shows the **phase plan**, so
the user knows the sequence, the outcome of each phase, and where the work can
stop. A task with one phase still shows its one-phase plan: a plan with zero
phases is a defect, and there is no maximum number of phases.

The obligation is **independent of the entry point**. A command, a plain
message in a new session, a resumed checkpoint, a subagent, and an automation
all start the same way: the phase plan and the initial checklist of the first
phase are emitted **before the first tool call**. Inspecting the repository in
order to plan later is a tool call, so it happens after the plan, never
before. A command only restates the obligation at its invocation point; a
session that shows the plan only when a command was used has failed the rule.

The **phase plan** is the sequence of phases. It is not the **task plan**,
which is the planning artifact of `workflows/task-planning.md` and says what
the task does. The phase plan says in which order it happens, and the
**phase checklist** of the phase in progress says what is being done inside
it. All three can be shown together: the phase plan for the position, the
checklist for the detail.

### Format

```
[   ] 1. Detect and analyze the repository
[   ] 2. Agree the requirements and the approach
[   ] 3. Evaluate the architecture
[   ] 4. Implement
[   ] 5. Review and validate
```

- `[   ]` the phase has not started, `[ x ]` it is complete, `[ ! ]` it is
  blocked.
- Each phase names **the outcome it produces**, not only its name.
- The phases are the canonical phases of `workflows/task-to-code.md`,
  **restricted to the ones this task actually needs**. The sequence is
  derived from the task: a documentation-only change runs a short plan, a
  new service runs a long one, and a task small enough to fit in one phase
  shows a one-phase plan, never no plan.
- The plan is shown once, before the work starts. It is refined only when
  the scope changes, and the refinement is presented and approved again.
- The plan is session state, and it does not require a commit.

### Phase boundary report and phase gate

At the end of each phase, the report states:

- what the phase produced, with the checklist of that phase;
- what remains: the pending items of the phase and the phases that follow;
- what the next phase adds, and the exact resume point.

When another phase remains, the boundary is an **approval gate**. The agent
asks, in the current conversation:

> Do you approve starting phase N?

The next phase starts only after an affirmative answer that follows that
question. These are not approval for the transition: continuing the work, the
original task request, an earlier "continue", an earlier approval of the plan,
silence, a timeout, a resumed checkpoint, or an automated retry. Approval
covers exactly the next phase; if its scope or the plan changes, it is
presented again and approved again. If the user declines or asks for changes,
the next phase does not start; the plan is adjusted and the question asked
again.

The last phase has no transition to approve: its result is delivered with the
commit text, and the commit approval gate applies only to the proposal of a
`/commit` the user typed. A single-phase task
therefore has a one-phase plan, its checklist, and no transition gate.

A phase that ends with pending work is not a failure to report as done.
The boundary report is what makes stopping a deliberate choice, and stopping
requires no commit.

### Phase size and increments

A phase is the unit of approval, and it must be small enough for the user to
validate it. A phase that rewrites 100 or 200 files cannot be reviewed step by
step, so it is not an acceptable phase. The rule is the one defined in AGENTS.md ("A phase is never a bulk change"),
and its size is decided by measurement, not by a file count:

- a code-changing phase is divided into **stages** (subfases), and each stage
  into **increments**. A planning or alignment phase writes no application
  file. A large project (several units, projects, or layers) is divided into
  **parts**, one phase per part;
- the phase plan shows the stages with their expected file count and verdict
  before any file is changed, so the user sees the whole path, not only the
  current step;
- **A stage boundary is an approval gate**: the agent stops at the next stage
  boundary and asks "Do you approve starting stage N?" when the next stage starts
  a new part, or when the unapproved cumulative change set reaches roughly 25
  files. Inside an
  approved stage, increments run as checkpoints without a question. The gate is
  never deferred until 100 or 200 files have changed;
- each increment has its own file list and verification command (format,
  lint, typecheck, and the tests of the files it touches), and it is verified
  before the next increment starts;
- **a stage is one concern.** A change of concern (a unit, a contract with its
  consumers, a behavior, or a wiring) is a new stage, and the phase plan shows
  it before its first file is written. A phase that spans several concerns is
  never a single increment, regardless of its file count;
- before an increment starts, the system measures its change set and records
  one review-load verdict: **REVIEWABLE**, **REVIEWABLE WITH JUSTIFICATION**
  (many files, one concern, mechanical and uniform), or **SPLIT REQUIRED**
  (several concerns, or a contract change spread across behavior changes, or
  a set the user cannot review in one pass);
- the verdict is shown in the phase plan. A SPLIT REQUIRED increment is divided
  before it starts; the split is shown and approved as part of the plan;
- the boundary report after each increment states the files it changed, the
  verdict, the evidence that it passed, and the next increment. The boundary
  report of each stage adds the cumulative files changed since the last
  approval and the next stage, so the user can stop, review, or continue at
  that point;
- the checklist lists the stages and their increments, each with its file
  count, and the checkpoint records the exact file list of every increment, so
  a task of thousands of files can still be reconstructed step by step.

The review trigger is roughly 25 files. The system always runs the
measurement from that size, and below it the measurement still runs, but the
number alone never splits or blocks an increment. The increments are derived
from the File Responsibility Map of the task plan and ordered so that each one
leaves the project in a valid state (for example, a contract before its
consumers, and a unit before the code that wires it).

### Concern measurement

The concern input of the verdict is measured, not estimated, and the measurement
assumes no folder convention: no `src/`, no `app/`, no framework layout. It runs
from the target project root over the change set of the increment (created,
modified, deleted, and untracked files).

A **unit** is the nearest ancestor directory that holds the manifest of its
ecosystem (`package.json`, `pyproject.toml`, `go.mod`, `pom.xml`,
`build.gradle(.kts)`, `Cargo.toml`, `composer.json`, `Gemfile`, `pubspec.yaml`,
`Package.swift`, `angular.json`, or a `*.csproj`), or the repository root when
none exists. A monorepo package, a microfrontend, or a microservice is therefore
its own unit, whatever its folder name. The procedure prints one line per unit
and directory touched, with the number of changed paths:

```sh
manifests='package.json pyproject.toml setup.py setup.cfg go.mod Cargo.toml pom.xml build.gradle build.gradle.kts settings.gradle.kts composer.json Gemfile pubspec.yaml Package.swift angular.json'
unit_of() {
  d=$(dirname "$1")
  while [ "$d" != "." ] && [ "$d" != "/" ]; do
    for m in $manifests; do [ -f "$d/$m" ] && { echo "$d"; return; }; done
    for c in "$d"/*.csproj; do [ -f "$c" ] && { echo "$d"; return; }; done
    d=$(dirname "$d")
  done
  echo "."
}
root="${1:-.}"
cd "$root" || exit 1
git --no-optional-locks status --porcelain=v1 --untracked-files=all |
  sed 's/^...//; s/^.* -> //' |
  while IFS= read -r p; do
    u=$(unit_of "$p")
    if [ "$u" = "." ]; then rel=$(dirname "$p"); else rel=$(dirname "${p#"$u"/}"); fi
    printf '%s\t%s\n' "$u" "$rel"
  done | sort | uniq -c
```

Reading the output (the output is evidence; the verdict is the judgment on the
concerns it reveals):

- one unit, the changed paths in one directory that carry one concern: the
  increment may be **REVIEWABLE**;
- two or more units (packages, services, microfrontends): a change of unit is a
  change of concern, so the units are separate stages, unless the same mechanical
  edit is applied in each unit;
- one unit with several directories whose changes differ in behavior (a port, its
  consumer, a wiring, a configuration): **SPLIT REQUIRED**;
- the same mechanical edit repeated across units or directories: **REVIEWABLE
  WITH JUSTIFICATION**, with the uniformity recorded;
- the line count and the number of changed paths never split an increment alone.
  A manifest changed next to its code adds a line for the root of its unit; that
  is evidence to read, not a concern by itself.

## Phase Checklist

While a phase is in progress, the agent shows **what it is doing, step by
step**, so the user can follow the work without committing after every
phase.

The **phase checklist** is not the **phase plan**. The plan lists the phases
the task goes through; the checklist lists the steps of the phase in
progress. A checklist is never the plan restated, and the plan is never
passed off as a checklist.

### Format

The lines below illustrate the **format only**. Their content is an example
of how a line reads, never a template: the steps are derived from the work
of the phase and are never reused.

```
[ x ] Creating the store reducers for the global cart state
[   ] Wiring the MSAL sign-in flow to the session endpoint
[   ] Building the shopping cart view over the store selectors
```

- `[ x ]` the step is done and verified.
- `[   ]` the step is pending.
- `[ ! ]` the step is blocked or failed, followed by the reason.

The canonical rendering is `[   ]` with three spaces, so the states align. The
checks accept a single space (`[ ]`) as the same pending state, because a
spacing difference is never the defect worth reporting; the meaning of the
state is.

The checklist is **session state**. It is shown in the conversation and is
not written to the repository, so following the work never requires a
commit.

### Derivation

The steps are **detected from the work of the current phase**, never taken
from a fixed template. The same phase produces different steps in different
projects, and the same project produces different steps in different phases.

**Source of the steps.** The derivation is a chain, and it always starts from
the **task plan** and the file responsibility map, never from the phase
plan:

1. The **task plan** of `workflows/task-planning.md`, and the **File
   Responsibility Map** when the task has one, name the artifacts the phase
   must produce and verify.
2. The **phase scope** narrows that list to what this phase covers.
3. One step is emitted per artifact, in the order it is executed, stating
   what is being done to it.

There is no per-phase template anywhere in the system. A step is never
carried over from another project, another phase, or another run. When a
phase has no plan yet, derive its steps from the phase's own scope, record
them in the first status update of that phase, and refine them if the scope
changes.

Each step is one action that produces or verifies a **concrete thing**:

- a file, a type, a contract, an endpoint, a reducer, a migration, a test, a
  configuration value, a document section;
- named specifically, in the order it is executed.

The artifact comes from the task plan the step was derived from, so the step
text states what is being done without repeating the path: "the store
reducers", "the MSAL sign-in flow", "the cart view".

A step that is only the name of a phase is **not a step**. Phase names are
not steps, and a checklist of phase names tells the user nothing. A checklist
whose steps are all generic is a defect.

### Emission and cadence

The checklist is a **live view of the work in progress**, not a summary shown
when the work is over. It leads every update that reports a change, and it is
re-emitted at every step transition:

| Moment | What is emitted |
|---|---|
| The phase starts | The full derived checklist, every step pending |
| A stage (subfase) starts | The mirror rewritten with the stage in progress and its steps pending, under its phase |
| A stage (subfase) ends | The mirror rewritten with the stage marked `completed` and its steps marked, before the next stage starts |
| A step is about to change the repository | The checklist, so the panel shows the step in progress before it runs |
| A step is completed | The checklist with `[ x ]` on that step, leading the update |
| A step is blocked or fails | The checklist with `[ ! ]` and the reason, leading the update |
| A new step is discovered | The checklist with the step inserted in execution order |
| Each user turn while the phase is open | The checklist as it currently stands |
| The phase ends | The final state, with every pending step reported |

Rules:

- The checklist leads the update. It is never appended as a closing summary
  after the work it describes.
- It is never held back until the task or the phase is finished. A change
  reported without its checklist is an incomplete update.
- The cadence is a lower bound, not a schedule: when several steps complete
  between two messages, the next message carries the checklist with all of
  them marked.
- A mutating step is announced by the checklist before it runs, not after it
  succeeds. A panel that only changes once the result is known is a history,
  not a live view.
- It is the same format everywhere: the creation tracker, an implementation
  phase, a review, and a validation run.
- A phase that ends with pending steps reports them, so the next session
  resumes from the same place.

### Task boundary and reset

The checklist and the native mirror describe **the work in progress**, so they
never accumulate across tasks. A new task starts a new list.

- **A new task rewrites the list.** Before the first tool call of the new task,
  the checklist and the panel are written from that task's own phase plan and
  the initial checklist of its first phase. Every item of the previous task is
  removed, including a phase marked `[ x ]` and a step that was left pending.
- **An unfinished previous task is not carried over.** Its state is reported
  once in the conversation — where it stopped, its pending steps, and its
  resume point — and preserved by its checkpoint. It is never left in the panel
  of the new task, and the new task inherits none of its phases, steps, or
  completion state.
- **The list shows the moment.** What it contains is the state of the current
  task right now: the phases of its plan, the steps of the phase in progress,
  and the state each one has. An item that describes work of another task is a
  defect, even when it is marked `[ x ]`.
- **The reset is a task boundary, never a mid-task reset.** Inside one task a
  completed phase keeps its completed steps, and the panel is never truncated
  to the phase in progress. Refining the scope of the same task is not a new
  task: the plan is refined, presented, and approved again, and the checklist
  is updated instead of replaced.

**What counts as a new task.** A request whose objective differs from the task
in progress — a different ticket, a different project, or an explicit new
instruction — is a new task. A continuation, a correction, or a refinement of
the task in progress is not. When a request could be either, the first update
states which one the agent is treating it as, so the list never mixes two
tasks.

### Native task surfaces

**First action of every prompt:** for every user prompt, whether an action, a
task, a question, or a correction, the first action is to write the work list to
the client's native task surface, before any other tool call or text answer.

When the client exposes a native task or todo surface — a `todowrite` tool
that renders a persistent todo panel, or an equivalent — the mirror is
**mandatory, not optional**. It is written at every checklist re-emission,
with the whole work, under the cadence of "Cadence of the mirror" below, so
progress is visible without reading every message.

- The **conversation copy is the authority**. When the mirror is disabled,
  unavailable, or fails, the checklist continues in the conversation and the
  failure is reported instead of being silently dropped.
- A surface that exists but is never populated is a **defect of the session**,
  even when the conversation carries the checklist. Two calls at the start and
  the end are not a live mirror.
- A surface that renders only the client's own state — the list of configured
  MCP connections, a status bar, a model selector — is **not writable**. No
  instruction makes an agent able to write into it, and the agent never claims
  an update there that it cannot perform.
- A surface that only a client plugin can extend is reported as such, with the
  plugin as the path, instead of being simulated or described as done.

**Client prerequisite (OpenCode).** The `todowrite` tool is registered only
when the client's experimental todo flag is enabled. In the user's global
global OpenCode configuration file of the user (the `opencode.jsonc` in the client's own configuration directory) the tool needs
both entries, and their absence hides the panel for every model and agent:

- `"experimental": { "todo": true }` — registers the tool; the schema describes
  it as "Enable the experimental todowrite tool. Defaults to false."
- `"permission": { "todowrite": "allow" }` — allows its use.

A session that cannot see `todowrite` reports the missing prerequisite and
does not claim that the panel is updated. The configuration is outside this
repository, so its presence is verified by `opencode debug config`, not by the
repository checks.

**Content of the mirror.** The panel must show the **whole** work, never only
the top-level items. It is one flat list, populated in this order:

1. every **phase** of the phase plan, with its state (`pending`, `in_progress`,
   `completed`), so the position in the task is always visible;
2. under each phase, its **stages** (subfases) when the phase has them, each
   with its state and its expected verdict in the phase plan. Under the stage
   in progress, every **step** of its checklist, as its own item numbered by
   its phase and stage (for example `2.1.3 Wiring the session endpoint`), with
   the same state as the conversation. A phase without stages lists its steps
   directly under it, numbered `N.M` (for example `2.3 Wiring the session
   endpoint`);
3. a step discovered later is inserted in execution order, and a completed
   stage or phase keeps its completed steps in the list, so nothing that was
   done in this task disappears from the panel. A new task replaces the whole
   list, per **Task boundary and reset** above.

A list that carries only phases, only the stages, or only the steps of the last
stage is an incomplete mirror and a defect. The mirror is rewritten in full on
every call (the surface replaces its state), so each call must contain the
complete list, not a delta.

**Encoding in the flat list.** The `todowrite` surface accepts only
`content` and `status` per item, with no parent field. The hierarchy is
therefore encoded in the text, and it is fixed:

- a phase is `N. <phase name>`, for example `2. Implement`;
- a stage (subfase) is `N.S Stage: <stage name>`, for example `2.1 Stage:
  billing contracts`, always under its phase and always with the number of its
  phase; the `Stage:` word marks the line as a stage and is the only way to tell
  it from a step;
- a step of a stage is `N.S.K <artifact it produces>`, for example `2.1.3
  session endpoint in src/auth/session.ts`, always under its stage and always
  with the numbers of its stage and phase;
- a step of a phase without stages is `N.K <artifact it produces>`, for example
  `2.3 session endpoint in src/auth/session.ts`, with no `Stage:` word;
- the status of a phase, stage, or step is the status of the list item:
  `pending`, `in_progress`, or `completed`; a blocked step is `in_progress` with
  the reason written after the artifact, and the conversation shows `[ ! ]`;
- a step never uses a phase label such as `F1:` or `Phase 1 check`; the number
  sequence is what the user reads to follow the work.

**Cadence of the mirror.** The mirror is rewritten at **every checklist
re-emission** — the same moments as the cadence table in Emission and
cadence: the phase start, the start and the end of each stage, a step
about to change the repository, a step completed, blocked, or newly
discovered, each user turn while the phase is open, and the phase end — so the
panel never trails the conversation by a stage or a step. A turn that only
re-emits the checklist, with no repository change (a plan approved, a commit
text presented, a correction), is a mirror write. Rewriting it only before
mutating steps, only at the phase boundary, only at the phase start, or only
when a file changed is a defect.

**Rewrites never lose the phase list.** Every mirror rewrite is the full
content defined above — the phases of the plan first, the stages of each
phase with their states, and the steps of the stage in progress under it —
because the surface replaces its whole state on each call. Updating the
checklist for a new state therefore rewrites the stage in progress and its
steps, and rewrites the phase list with its current states; it never deletes
the phase or stage items to show only the checklist, and it never shows the
checklist without its phase. A panel that holds only phases, only stages, or
only the steps of the last re-emission, is the defect defined above, from
either direction.

The mirror never replaces the cadence above: it makes the same checklist
persistent, and an out-of-date mirror is corrected on the next transition
rather than trusted.

**Delegated work.** A subagent runs in its own session, so the panel it writes
is not the one the user watches in the delegating session. The delegating
agent mirrors the checklist of delegated work into its own panel:

1. **Before the delegation**, the delegating agent writes the phase plan and
   the checklist of the delegated phase into its own panel, with the delegated
   steps pending. The dispatch line names the agent and the delegation reason
   (`explore`, `parallel`, `context`, `gate`, or `required-review`,
   `references/team-execution-protocol.md`): record it on the dispatch line.
2. **The delegated prompt** requires the subagent to keep its own checklist on
   its native surface when it has one, and to return that checklist with every
   result, in the format above, with the step states.
3. **On every return**, the delegating agent rewrites its panel in full from
   the returned checklist, then reports the phase with the checklist leading.
4. **A subagent with no native surface** returns the checklist in its result.
   The delegating agent mirrors it the same way.
5. **A result without a checklist** is incomplete. The delegating agent asks
   for the checklist before it reports the phase as done.
6. **No terminal language while a subagent is open.** Do not write "listo",
   "terminé", or "ya acabó", or any equivalent claim that the work has ended,
   in any position of the message. The client status bar is the lifecycle
   authority; the panel carries progress only.

The delegating agent's panel is the authority for the user. A subagent's own
panel is a supporting view, and it never replaces step 3.

### Scope

The checklist covers the phase in progress. It does not replace the phase
plan, the proposal, or the final report; it is the live view of the work
between them.

### Scenarios the checklist must cover

The derivation is framework, language, flow, and task independent, so the
checklist must work in every kind of phase. These scenarios are the
coverage, and each one yields a different checklist:

| Scenario | Shape of the phase |
|---|---|
| A new project from scratch | One slice at a time, with the tooling and the contracts |
| A bug fix in an existing project | The fix, then the test that proves it |
| A new API endpoint | The contract, the handler, the request that proves it |
| A new feature in an existing project | The contracts, then the service, then the view |
| A structural refactor | The extraction, then the consumers that change |
| Performance work | The measurement, then the change that answers it |
| A database migration | The migration, then the verification on an empty database |
| A dependency upgrade | The manifest change, then the compatibility check |
| A documentation-only change | The section that changes, and the link that proves it |
| An accessibility fix | The element, and the behavior that satisfies it |
| Localization | The catalog, and the layout that adapts to it |
| Adding tests | The test, and the behavior it locks |
| A CI/CD change | The pipeline step, and the check it runs |
| A cross-cutting configuration change | The setting, and the place that reads it |

A checklist whose steps are all phase names is a defect in any of them.

## Safety

- Read-only with respect to the target project's source tree.
- The only write is the checkpoint in the user-level handoff directory.
- Never store credentials, tokens, or secrets.
- Never overwrite a different task's checkpoint.
- Never commit, push, merge, publish, or modify remote state.
- Never claim a validation passed without evidence.
