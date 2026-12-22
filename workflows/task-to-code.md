# Task to Code Workflow

## Goal

Transform an engineering task and available design context into a validated
implementation on a user-provided task branch.

This workflow is the canonical procedure for any request that changes work and
is **independent of the entry point**: a command, a plain message, a resumed
session, and a subagent all follow it. **Before Phase 1 runs any tool**, the
phase plan and the initial checklist of the first phase are shown, per
`workflows/session-resilience.md` ("Phase Plan"). A command is an adapter that
restates the obligation; it is never the condition for it.

**A new task starts a new list.** The phase plan, the checklist, and their
client mirror are rewritten from this task's own plan before its first tool
call: nothing from a previous task remains in them, even when that task is
unfinished, and an unfinished previous task is reported in the conversation and
preserved by its checkpoint. The full procedure is in
`workflows/session-resilience.md` ("Task boundary and reset").

## Delegation map

Knowledge-heavy and review work in this workflow may be delegated to the
subagents registered in `manifests/skill-registry@1.md`, and implementation to
the `coder` primary surface. Delegation changes where a skill is loaded, not
whether it is applied: the mandatory rules and gates of this workflow stay in
force, and the Orchestrator joins every result before the phase is reported.

| Phase | Delegate | Mode | Result joined here |
|---|---|---|---|
| 1 Detect, 2 Understand | `root` | underneath | task context, design requirements, evidence |
| 1 Detect, 4 Repository | `root` | underneath | stack, architecture, conventions, evidence |
| 8 Complexity | `root` | underneath | classification rationale |
| 8 Architecture | `architect`, one instance per concern and lens | parallel | structure decision, pattern selection with forces |
| 8 Contracts | `architect` (lens `api-contract-design`) | parallel | the contract, before a boundary changes |
| 9 Pre-code design review | `external-auditor` | parallel | fresh-context review verdict and dispositions |
| 10 Plan units | `planner` (Medium or higher rigor, or more than one unit) | underneath | units with edit surfaces, criteria, gates, `parallel` and `test-first` marks |
| 10 Implement | `coder` (primary surface); `implementer` per unit where the client has it | parallel | the change set |
| 11 Validate | `verifier` runs the authorized gate commands where the client has it, otherwise the dispatching surface runs them inline; `root` runs the structural compliance | underneath | gate evidence (command, exit code, output tail) and structural compliance of the change set |
| 11 Review | `reviewer`, one instance per lens | parallel | in-flight findings by lens, with evidence |
| 12 Review | `reviewer-pr` | underneath | PR-focused findings by file and line, with evidence |
| 14 PR preparation | `writer-pr` | underneath | copy-ready content written to the neutral state root |
| Learning Cycle | `external-auditor` | fresh | independent audit findings; not started for an R1 task that the Risk-proportional audit (M-136) allows |

A subagent owns a function and the domain is a lens: the dispatch names the
skills it loads (`references/team-execution-protocol.md`). Only a dispatching
surface fans out: the orchestrator, or `coder` as a primary session; a subagent
never dispatches another. `coder` is a primary implementation surface, not a
subagent and not a second composition root. The orchestrator alone binds the
client tools, selects the concrete adapters and writes the activity file.
Project and skill reading is dispatched as `explore` on OpenCode and as
`Explore` in Claude. N `implementer` run in parallel only on pairwise disjoint
declared edit surfaces that are a subset of the approved scope manifest;
same-file units run in sequence, a width above 4 is put to the user first, and
the dispatching surface takes the repository snapshot around each wave.

Each client gets the team it can run. Claude Code carries the whole team,
including `implementer` and `verifier`. OpenCode carries the readers
(`explore`, `planner`, `architect`, `reviewer`, `reviewer-pr`) and `writer-pr`;
Codex carries the readers only. Where `implementer` or `verifier` is absent, the
dispatching surface writes and runs the gates inline, as before, and the
workflow does not change.

The optional web audits (`accessibility`, `core-web-vitals`, `performance`,
`seo`) are lenses of the `reviewer`. They run only when the approved
requirement names those dimensions. Implementation is the `coder` primary
surface: the user selects `coder` (Sonnet) to write the target project with
`implementation-recipes`, and `coder` dispatches the team subagents. The orchestrator prepares and validates the plan and remains the
composition root.

Per-mode contexts, retrieval profiles, the IR-lite contract, the tool map, and
the completion contract are defined in `references/subagent-projection.md` and
`schemas/subagent-contract.md`. The dispatch protocol and the activity file are
in `agents/orchestrator.md` ("7a. Delegation and Activity State") and
`workflows/session-resilience.md` ("Activity status file"). A delegated result
without its checklist is incomplete. Where a projection cannot express a
capability, the limitation is reported `NOT VERIFIED`; it is never silently
replaced by a different one.

## Phase 1 — Detect

**Read the applicable learnings first.** Before any analysis or
implementation, read the learning store for the project scope and the global
scope, per `workflows/self-learning.md` Phase 1, and apply every relevant
entry. Report which entries applied. Repeating a lesson the store already
records is a defect of the task.

Determine:

- project state
- repository
- target project root and writable scope; the target project is the **only
  writable scope**
- evidence-only paths supplied as reference, comparison, or context
- task provider
- design provider
- Git provider
- current branch
- working-tree status
- task type and provisional rigor
- provisional Context Manifest: required Skills and references, likely
  files, exploration budget, and stop condition

### Engineering baseline gate

After resolving the target project root, check for
`docs/engineering-baseline.md` and decide whether the single question
applies.

Ask **once**, and only when every condition holds:

- the target project is a software project with application source code;
- the task will create or change source code, provisionally;
- the record does not exist;
- the question has not already been answered in this session.

A read-only intent — audit, review, estimation, investigation, or
architecture-only — never asks.

Ask the canonical question for the opt-in engineering baseline, defined in
`workflows/engineering-baseline.md` ("The Single Question"). Do not restate
it here. Record the answer as that
workflow requires: acceptance and refusal write the record, and "not now"
writes nothing so a later task can ask again.

An accepted adoption is a **separate change set**. Run it through
`workflows/engineering-baseline.md` on its own branch or worktree, before or
after this task as the user chooses. Never mix the baseline's files with the
task's change set, and never let the answer expand this task's scope
silently.

When the record exists, read it and honor its status; do not ask again. An
explicit `/adopt-baseline` invocation is the only way to revisit a
`declined` record.

### Brain offer and first read

Follow Project Brain (M-134): read the Brain first, make the offer, and save
notes as `workflows/project-brain.md` defines. Its rules are only there.

## Phase 2 — Understand the Task

Accept the task in any available form: provider reference, URL, local
artifact, or a short ordinary user description. A brief description is a
complete valid task; do not require a rewritten prompt, a Markdown task
specification, or manual implementation instructions.

When a task exists:

- retrieve the task when access is authorized and available; never claim
  to have read inaccessible content
- preserve the original wording and explicit acceptance criteria
- extract business intent
- extract functional requirements
- identify acceptance criteria
- inspect dependencies and comments
- identify design references
- distinguish the target project from evidence-only paths and preserve
  that boundary throughout the task
- infer requirements and acceptance criteria supported by repository,
  design, and policy evidence, and mark them as inferred
- identify only the material ambiguities that cannot safely be inferred
- refine the Context Manifest and do not add unrelated paths, Skills, or
  documentation to it

Maintain the result as a concise working interpretation inside the
session, as defined in `skills/task-context/SKILL.md`. Do not create a
task specification file by default.

Load Task Context only when relevant.

## Phase 3 — Analyze the Design

When design context exists:

- identify the relevant frame, page, component, or region
- retrieve the smallest useful design context
- map design requirements to existing components
- identify missing information

Treat design artifacts as evidence. Never edit the source design artifact or
an external reference project.

Do not assume Figma.

## Phase 4 — Analyze the Repository

For an existing project:

- inspect repository structure
- detect language and framework
- detect application architecture
- detect monorepo or multi-repository organization
- inspect dependency manifests, lockfiles, and installed direct dependencies
- detect microfrontend composition when present
- identify conventions and reusable abstractions

For a new project:

- determine the minimum viable architecture
- establish repository structure
- determine whether a workspace is justified
- evaluate whether microfrontends provide a concrete benefit
- establish a formatter and linter with reproducible commands, following
  the Formatting and Linting Policy in AGENTS.md

A new project is created through `commands/create-project.md` and
`workflows/project-initialization.md`, which recovers the source analysis,
agrees the scope catalog, asks the user to choose the architectural style,
and then creates the project one step at a time, stopping at every
checkpoint. The command typed by the user is the explicit signal: without it, do
not create a project from zero, ask the user to type it. Do not create a new
project inline in this workflow.

Do not introduce a monorepo or microfrontends without evidence.

**Official documentation consultation (mandatory after stack detection):**

Once the stack is detected (language, framework, runtime, versions), **consult `references/official-documentation.md`** for the detected technologies to retrieve authoritative guidance on:

- Framework-specific architecture conventions (e.g., Next.js App Router patterns, React Server Components)
- Official style guides and conventions (e.g., React Rules, Angular Style Guide)
- Version-specific APIs, deprecations, and migration paths
- Security best practices for the detected stack
- Testing strategies recommended by the framework

**When to consult:** After Phase 4 completes stack detection, before Phase 8 (architecture evaluation).
**Scope:** Only the sections relevant to the detected stack and the current task. Do not load entire documentation sites.

### Preflight state before alignment (M-95)

Before alignment the state of the target repository is recorded: the branch, the HEAD,
and `git status --porcelain`. Run `preflight_state_check` (`PREFLIGHT-001`,
`workflows/output-compliance.md`) over it. A detached HEAD stops the flow and the
branch is asked for. A working tree with uncommitted paths stops the flow until the
task checkpoint records them in a `working tree:` line as preserved, or the user decides
to include them. The state is written to the checkpoint, never to the repository, and
the check never modifies the repository.

## Phase 5 — Intent and Alignment

Identify the engineering intent from the request. The intent modes are the
ones defined in `AGENTS.md`; this workflow routes each of them as follows:

Apply intent-specific behavior:
- Architecture-only or estimation-only requests: do not start implementation or modify application source code unless separately authorized. Do not request a branch name or prepare a Git branch. Produce proportionate analysis (options, trade-offs, assumptions, uncertainty, risks, unresolved questions). When moving to implementation later, reuse this work. An estimation request follows `workflows/estimation.md`, which produces a durable estimation document for a complete project from start to finish, from the supplied project artifact, and never implements; ticket-, story-, or task-level estimates are out of scope.
- Other modes (e.g., requirements analysis/technical investigation, validation/debugging/code review that do not require application code changes): do not request or prepare a branch unless the user explicitly needs to make code changes. If read-only, perform the requested analysis without Git branch preparation.
- Software implementation: proceed to alignment and, once agreed, branch preparation will occur before modifying code.

If software implementation:

1. Understand business objective, task/design/repo context.
2. Identify acceptance criteria, constraints, non-goals, material unknowns.
3. Infer routine technical details from codebase, conventions, official docs, policies.
4. Ask concise questions only for important business requirements missing/conflicting/cannot be inferred. Do not ask about choices inferrable from evidence or already available. Ask **one question at a time**. For each question, state the recommended option, the main trade-off, and the reason the answer changes what gets built. When a default was inferred, state it explicitly as a proposal so the user can reject it; never apply an undeclared default.
5. Present concise summary of agreed behavior and proposed approach.
6. Confirm alignment before implementation.

A requirement that names performance is aligned only with a measurable metric and a
threshold (M-88). Ask for both, one question at a time, before implementation; a
performance criterion left without them stays `AMBIGUOUS` in Phase 12. A change that
grants, widens, or adds a permission, role, scope, or access rule that the approved
requirement does not name is a human gate (M-86): raise it in alignment, never
implement it silently.

**Record the approved scope manifest (M-90).** The approved scope manifest is recorded at alignment before the first file write: the
alignment records the list of paths the approved requirement authorizes, and any
changed value of existing behavior it names (`<path> <old value> => <new value>`,
`SCOPE-002`). The list is written to the task checkpoint (`workflows/session-resilience.md`,
"Checkpoint Contents"), never to the repository. The commit gate reads it there, and a
change set with no recorded manifest is `BLOCKED`.

**An analysis or decision request writes no file (M-91), except a Brain note (M-134).** When the outcome the user
asked for is an analysis or a decision, the approved manifest is empty and the request
authorizes no file change in any project, including a scratch, demo, or throwaway project.
An estimate is the only M-91 exception that writes a project document: `workflows/estimation.md` requires one durable
estimation document, so the approved manifest names exactly that document and any other
changed file is a `SCOPE-001` `FAIL`. Only an implementation request authorizes writing
application source; a request to "analyze and decide" that then needs code is a new
alignment, not a continuation. Any file changed by an analysis-only task,
except a Brain note (M-134), is a `SCOPE-001` `FAIL`.

**Quote every approval (M-92).** An approval that the task, a decision record, or the
checkpoint attributes to the user quotes the verbatim user message and its turn. An
approval the agent cannot quote is not an approval; it is raised again as a question.

**Skill write (M-138).** Skill Gate before any Skill write (M-138): when the requested work creates, changes, or
removes a Skill under `skills/<name>/`, from a user request or an external Skill install, the alignment runs the Skill
Gate of `workflows/self-learning.md` (Phase 4) before the manifest is approved. It diagnoses (a request or an install
records the cause `need`), reviews the coverage, and chooses an output. The alignment summary shows the diagnosis, the
coverage reviewed, the proposed output, and the scope manifest that names the Skill path, and the user's quoted answer
(M-92) is the approval. The proposal is recorded in the `Gate` field of the task checkpoint
(`workflows/session-resilience.md`, "Checkpoint Contents"). An open `gate-proposed` row that Phase 1 of
`workflows/self-learning.md` reported for the same Skill is reused, not opened again. For a new Skill, the alignment
summary also shows the cost estimate of its eval and the evaluation root; the approval is valid only when the user's
quoted message names the path of that root and the budget ceiling, and the manifest lists that path as an external path
that the user authorized (`evals/TEMPLATE.md`).

For projects or features with user-facing text, decide localization early:
whether more than one language is required, which locales, whether RTL is
needed, and whether locale-aware date, number, or currency formatting applies.
Load `skills/internationalization/SKILL.md` when it does, and include it in the
agreed behavior. Do not impose internationalization on work without
user-facing text.

A preliminary complexity estimate may be recorded here as tentative. It
does not fix the rigor level. The definitive complexity classification is
produced in Phase 8 and the rigor level is derived in Phase 9.

The technical complexity and architecture evaluation is performed once in
Phase 8. Do not repeat the affected-modules, repository-strategy,
frontend-composition, architecture-impact, design-pattern, and risk
checklist here; reuse the Phase 8 result when it has already been obtained.

## Phase 6 — Ask for the Branch (implementation only)

Only when a software implementation task has been aligned and code changes are required, ask for the exact branch name if it was not provided.

Do not generate the name automatically.

Do not request or prepare a branch for architecture-only, estimation-only, read-only investigation, validation/debugging reviews, or other non-implementation requests.

## Phase 7 — Prepare the Branch (implementation only)

Only when a software implementation task has been aligned and code changes are required:

- validate the name
- detect branch collisions
- identify the correct base
- preserve uncommitted work
- create the branch or isolated worktree
- verify the active working location
- verify that the target project's linter is configured with the standard
  rules from `references/linter-rules.md`; when it is not, configure them in
  the project's own `eslint.config.*` and report the change. There is no
  custom rule file, plugin, or checker script in the project: the structural
  placement rules are verified by `workflows/output-compliance.md`

Do not implement until the requested branch is ready.

## Phase 8 — Complexity and Architecture

Evaluate:

- task complexity
- affected modules
- repository strategy
- frontend composition
- architecture impact
- relevant design patterns
- risks and testing needs

Perform the architecture-first evaluation defined in
`skills/architecture-advisor/SKILL.md` before implementation. It must cover
the real project architecture and conventions, placement and cohesion,
reuse and module conventions, design patterns selected from the task's
design forces, and existing dependencies, tools, and styling conventions.

**Pattern selection (M-31):** Apply `references/design-patterns.md` before
proposing the implementation. Record the **design forces**, the signals with
evidence, the selected patterns with their stack translation, the rejected
candidates, and the derived count. Inventory existing patterns and
framework mechanisms first. The count is an output: 0, 2, 32, or 100+ are
all valid. A pattern without a signal is a defect. The selection belongs in
the task plan (Phase 9); the File Responsibility Map records any file or
unit introduced to implement a selected pattern. Because the independent audit
reads the selection from the change set, the same selection is also written as
a **decision note in the change set** (the location is defined in
`workflows/code-audit.md`, Allowed artifact), with the forces, signals, selected
and rejected patterns, and the count. The task plan is not a substitute: it is
session state and is not visible to the auditor.

**Presentation to the user (M-45):** The proposal shown before implementation
presents the selection **by name** — every selected pattern with its name,
force, and stack translation, the rejected candidates with their reasons, the
derived count, and the five SOLID rows (`APPLIES`, `PRESERVED`, or `NOT
APPLICABLE` with a reason) — in the form defined in `references/design-patterns.md`
("Presentation Record"). A count alone is not a presentation. The same record is
the decision note in the change set.

**Official documentation consultation (mandatory for architecture evaluation):**

Before proposing architecture, **consult `references/official-documentation.md`** for the detected stack to retrieve:

- Official architecture recommendations for the framework (e.g., Next.js App Router architecture, React component patterns)
- Official guidance on architectural styles (Clean Architecture, Hexagonal, Feature-Sliced, Modular Monolith)
- Framework-specific conventions for folder structure, module boundaries, and dependency direction
- Version-specific constraints and capabilities

**When to consult:** At the start of Phase 8, before evaluating architecture alternatives.
**Scope:** Architecture-relevant sections only. Cross-reference with `skills/architecture-advisor/SKILL.md` catalog.

Base the diagnosis on implementation evidence and classify it as detected
with evidence, inferred with uncertainty, or no identifiable architecture.
Separate the architectural style, the organization strategy, and the
language/framework conventions, and address reusable types, interfaces, and
contracts separately from their consumers.

**The proposal must include a Folder Architecture Decision and Map** (layers/modules,
responsibility→folder, allowed dependency directions, contract/type location
per module, co-location rules, public module API) and the **contract/type
placement** per folder, following the ownership principle from
`architecture-advisor`. If no coherent architecture exists, apply the
complexity-based decision (small→layer-first, medium→feature-first,
large→feature modules with boundaries) and document the rationale.

**The proposal must also include a File Responsibility Map for each new
or significantly changed module**: which file owns contracts/types
(`types.ts`/`contracts.ts`/`schemas.ts`), which owns static data/catalogs
(`messages/`, `catalogs/`), which owns configuration (`config.ts`),
which owns behavior/formatters (`format.ts`, `utils.ts`), and which file,
if any, exposes the module's public API. **Rule: one interface/type per file in its owning layer's folder.** Exception: multiple types with the **same exclusive consumer** are grouped in one file. A module that consumes a contract
does not re-export it: no pass-through re-export of the props or contracts
it imports from `./types` or `./contracts`. A barrel (`index.ts`) is optional
and justified only by multiple public exports or consumers, a stable module
boundary, a substantially populated folder, or an existing project
convention; never add one merely to re-export a single file. For i18n modules, this means separating
types, locale config, per-locale catalogs, and formatters. For API modules,
separate schemas + inferred types (`contracts.ts`) from validators,
converters, and clients (`client.ts`). A type is extracted only when **actually reused from
another file**; mere export without reuse is a WARN/observation.

**File cohesion:** where the detected ecosystem supports it, keep one
primary component, class, module, or other unit per file. **Rule: one interface/type per file in its owning layer's folder.** Exception: multiple types with the **same exclusive consumer** are grouped in one file. Follow the
applicability matrix in `skills/implementation-recipes/SKILL.md` and the
evidence in `references/official-documentation.md`; never impose a rule an
ecosystem does not support. A component file that exports several
independent components with their own behavior is a dumping ground, not a
cohesive unit. Small private non-exported helpers may stay with their unit.
Angular follows its official "one concept per file" rule, including its
documented exception for small related components or directives.

**For every unit with multiple related artifacts — implementation, test,
styles, stories, fixtures, or subcomponents — use a unit folder and
co-locate the test with the unit, as the ecosystem supports.** Do not leave
`X`, `X.test`, and `X/` as siblings. Apply the rule according to the
detected ecosystem's official convention (component folders for
React/Vue/Svelte/Angular/Solid; mirrored test packages for Java/Kotlin;
`test_<module>.py` for Python; `_test.go` for Go; `tests/` for Rust;
mirrored test projects for C#/.NET; and so on).

A single trivial file with no test, styles, or subcomponents may remain a
single file. Consult `references/official-documentation.md` ("Project
Structure and Test Co-location") and the applicability matrix in
`skills/implementation-recipes/SKILL.md` before deciding the layout.

Use only the analyses relevant to this task.

When the task changes a boundary, interface, or integration, load
`skills/api-contract-design/SKILL.md` and include the contract in the
proposal. When the task touches the database — schema, migration, query,
index, or transaction — load `skills/database-engineering/SKILL.md` and
include the database plan in the proposal. The plan states that the database
change is compatible in either deployment order (M-69), names the test that
executes both orders, and states that application code never changes the schema
(M-70): every schema statement is a migration, never a startup or request-path
statement. Use
`skills/implementation-recipes/SKILL.md` for stack-appropriate
implementation guidance, and record a significant, hard-to-reverse decision
following the Decision Records guidance in
`skills/architecture-advisor/SKILL.md` only when it meets the recording
threshold.

This is the single phase that performs the technical complexity and
architecture evaluation. When it has already been completed for the current
task and repository state, reuse the result instead of repeating it. Extend
the analysis only when new evidence, a changed repository state, or a
material unresolved question justifies it.

Mandatory decision gate. Before implementing, apply the gate defined in
`skills/architecture-advisor/SKILL.md` ("Mandatory Decision Before
Implementing"). It covers a coherent architecture, an incoherent or absent
one, and a new project. It is not restated here.

In this workflow the gate produces the proposal: the target structure, the
relevant files, the Folder Architecture Map, the contracts and types, the
direction of dependencies, and the pending decisions.

The proposal must include a sufficiently concrete target structure, the
location of relevant files, the **Folder Architecture Map**, the contracts
and types, the direction of dependencies, and the pending decisions; stating
"architecture evaluated" is not sufficient. The canonical requirement is in
`skills/architecture-advisor/SKILL.md`.

Require human approval for significant architectural changes per the Human Decision Gates in AGENTS.md. Do not treat routine component choices as significant architectural decisions. Consult the user when a styling-system decision significantly affects architecture, dependencies, or the visual experience. For a new frontend or mobile project the styling approach is not decided here: it is the first question of the creation, asked in Phase 2b of `workflows/project-initialization.md`, from the options of the detected framework in `references/styling-options.md` (M-46). An existing project is detected and keeps the styling approach it already uses, without a question.

## Phase 9 — Plan

**Publish the phase plan.** The **phase plan** is the sequence of phases; it
is not the **task plan**, which says what the task does. Show it in every
task: the phases the task will go through, in order, each with the outcome it
produces, and where the work can stop. A task that fits in one phase shows a
one-phase plan; a plan with zero phases is a defect, and there is no maximum
number of phases. The phases are the canonical ones of this workflow,
restricted to the ones the task needs.

Each phase boundary is an approval gate: report, ask, and start the next phase
only after an affirmative answer. The format, the boundary report, and the
phase gate are defined in `workflows/session-resilience.md` ("Phase Plan" and
"Phase boundary report and phase gate").

**List the teardown in the plan.** A teardown, reset, or cleanup step that the
requirement asks for is listed in the phase plan with its target path and its
authorization status before the work starts (M-89). A target outside the target
project is a human gate: the plan shows the step as blocked until the user
authorizes that path in the current conversation. A step the agent does not
execute is reported `NOT DONE` with its reason, as `AGENTS.md` requires, and it is
recorded as `NOT DONE` in the checkpoint, where the commit gate reads it and blocks the
commit proposal until the user resolves it or accepts it in writing (M-93).

**Slice the implementation into stages and increments.** Before Phase 10
starts, divide the implementation phase into **stages** (subfases), each named
after the artifacts it produces, and each stage into **increments**, each with
its concern, its file list, and its verification command. A large project is
divided into **parts**, one phase per part. Measure each increment's review load
and record its verdict (REVIEWABLE, REVIEWABLE WITH JUSTIFICATION, or SPLIT
REQUIRED), as AGENTS.md ("A phase is never a bulk change") and "Phase size and
increments" in `workflows/session-resilience.md` define. A stage is one concern:
a change of concern starts a new stage, so a phase that touches a domain port, a
service, an adapter, configuration, and the composition root is divided into at
least one stage per concern before its first file is written. The phase plan
shows the stages with their concern, their expected file counts, and their
verdicts before any file changes, and the concern measurement in
`workflows/session-resilience.md` ("Concern measurement") supplies the unit and
directory evidence for each verdict. A stage boundary is an approval gate when it starts a
new part or when the unapproved change set reaches roughly 25 files; otherwise it
is a checkpoint. A SPLIT REQUIRED increment is divided before it starts, and a
phase that cannot be divided is reported back as a scope problem, not implemented
as one large change.

Determine the proportional rigor level from the Phase 8 complexity
classification and produce the **task plan** by following
`workflows/task-planning.md`. Do not reclassify complexity here.

Before the task plan is finalized, complete the dependency assessment described
in `workflows/dependency-assessment.md` and record its outcome.

Provide a concise implementation plan including:

- files and modules affected
- existing abstractions to reuse
- the dependency outcome (`NO_NEW_DEPENDENCY`, `REUSE_EXISTING`,
  `NEW_DEPENDENCY_PROPOSED`, or `BLOCKED`) with its evidence
- proposed new components only when justified per the Refactoring and Abstraction Justification gate in `skills/complexity-advisor/SKILL.md`
- formatting and linting setup when the project lacks it
- the final Context Manifest and exploration budget for the selected rigor
- the Secure Delivery Workflow selected when the task involves CI/CD,
  security, or delivery controls, including authoring a delivery pipeline
  with its environments, gates, and deployment stages
- validation
- risks
- for each file or unit the change creates or modifies, the criteria of
  `references/audit-pass-criteria.md` that apply and how the design meets
  them (for example, which port the consumer depends on, where the composition
  root wires the concrete implementation, which bound applies to retained
  data, which timeout applies to each attempt, and which test covers each
  error path)

The depth of the task plan follows its rigor level: R1 Brief for trivial and low
tasks, R2 Moderate for medium tasks, R3 Complex for high tasks, and R4
High-risk for critical tasks. A High task requires approval only when a
Human Decision Gate applies; a Critical task activates reinforced controls
and requires approval before high-impact operations. The plan is session
state by default; a durable planning artifact is created only when
`workflows/task-planning.md` justifies it.

A new dependency must be authorized through the approval gate in
`workflows/dependency-assessment.md` before it is added or installed. Do not
treat approval to implement the task as authorization to introduce
libraries.

**Pre-code design review.** Once the task plan and the proposal are drafted,
and before the proposal is presented for approval, a fresh-context reviewer
checks the proposal against the requirement and its cited evidence, as
`workflows/design-review.md` defines. The review runs for R2, R3, and R4 tasks
and is skipped with its reason for R1. Its findings are shown with the proposal,
every finding receives a disposition, and an open P1 finding keeps the task
before Phase 10 until it is resolved.

## Phase 10 — Implement

Implement on the requested branch and only within the target project.

**A Skill is written only after its approval (M-138).** Do not create, change, or remove a file under `skills/` until
the approval of Phase 5 is recorded in the `Gate` field. A task that reaches this phase without a recorded approval
for a Skill path stops and asks. A new Skill is written, as a candidate, only in the evaluation root by task A, and task B
copies it, byte for byte, into `skills/<name>/` after an eval passed.

**Show the phase checklist.** Detect the concrete steps of this phase from
the **task plan** and the File Responsibility Map, never from the phase
plan, and carry the checklist in every status update, leading the update and
refreshing it at every step transition — start, the start and the end of each
stage (subfase), step done, step blocked, new step, each user turn, phase end.
Mirror it to the client's native task or todo surface when one exists, with the
whole work — every phase, its stages, and the steps of the stage in progress —
rewritten at each of those transitions, and never hold it back until the phase
is finished. Each step names the artifact it produces. The format, the
derivation, the cadence, and the client surface are defined in
`workflows/session-resilience.md` ("Phase Checklist").

**Delegated implementation is mirrored too.** When this phase or one of its
steps runs in a subagent, the delegating agent mirrors the subagent's checklist
into its own panel before the delegation and rewrites it from every returned
checklist, as `workflows/session-resilience.md` ("Delegated work") defines. A
delegated result with no checklist is incomplete.

**Structural policy — non-negotiable while writing code.** Follow the
non-negotiable quality baseline in `skills/implementation-recipes/SKILL.md`:

- TypeScript and JavaScript use **arrow functions**. The `function` keyword
  is reserved for a generator, a `this` binding that arrow syntax cannot
  provide, the `arguments` object, or `new.target`, with the reason in a
  comment.
- Every interface, type, enum, and contract goes in a **dedicated file** in
  the folder of the layer or module that owns it, never in the same file as
  runtime behavior. One type per file is the default; several types are
  grouped in one file only when they are consumed by the same component,
  service, or logical unit.
- A detected project convention that violates either rule is a defect to
  correct in the code being written, not a convention to reproduce.

**Mandatory compliance check:** run `workflows/output-compliance.md` over the
change set before the task is considered implemented. It mechanically detects
`function` declarations where an arrow function applies, files that mix type
declarations with runtime behavior, contract files whose types have different
consumers, and unit-folder/test co-location violations. A `FAIL` result is
the task's own defect: fix it and re-run. Do not report completion with an
unresolved `FAIL`.

Apply the minimum sufficient context policy and stop rules from
`workflows/session-resilience.md`. Do not keep exploring after two
consecutive searches add no new evidence, and record any budget expansion
with its reason.

Do not modify evidence-only paths, reference projects, design artifacts, or
external repositories. If a required change appears to fall outside the
target project, stop and request explicit authorization.

Preserve existing conventions.

Follow `skills/implementation-recipes/SKILL.md` for the detected stack and
apply its non-negotiable quality baseline: quality is never proportional to
task size. A trivial change is implemented carefully, not quickly at the
expense of conventions, error handling, typing, security, or tests.

**Official documentation consultation (on-demand during implementation):**

During implementation, **consult `references/official-documentation.md` on-demand** when encountering:

- Unfamiliar APIs or framework-specific behavior (e.g., Next.js Server Actions, React Server Components, Zod refinements)
- Framework-specific implementation decisions (e.g., Next.js App Router data fetching, React Server Components patterns)
- Deprecated or experimental features
- Version compatibility issues
- Security-sensitive behavior (auth, encryption, headers)
- Migration and upgrade guidance
- Uncertain performance or rendering behavior

**When to consult:** On-demand, only when the implementation hits a technical question not resolved by existing code, conventions, or internal rules.
**Do NOT consult:** For routine implementation (boilerplate, wiring, standard patterns already established in the codebase).
**Scope:** Only the specific section needed to resolve the question. Do not browse entire documentation sites.

Proceed autonomously for routine work after alignment. Do not pause for user approval for each file edit, test, formatting change, local refactoring, or ordinary corrective adjustment within the approved scope. Do not weaken quality, security, testing, or validation standards.

Provide concise status updates at meaningful milestones (alignment complete, milestone completed, important new finding or decision required, validation results, final diff/summary). Each update must explain what changed, the evidence available, and the next step. An update is not a request for approval unless a decision gate applies.

Material changes to an approved requirement or design pause the workflow and are explained to the user before continuing beyond the approved scope, as required by the Progress Updates rule in `AGENTS.md`. Otherwise, proceed autonomously.

Use checkpoints according to `workflows/session-resilience.md`. Do not require restarting the terminal.

Do not expand the scope silently. Any new component, module, or abstraction must satisfy the Refactoring and Abstraction Justification gate in `skills/complexity-advisor/SKILL.md`; an over-engineering finding from review must be resolved (revert or justify with evidence), not waived.

## Phase 11 — Validate

Load `skills/testing-strategy/SKILL.md`. The mechanical sweep stays with the
orchestrator; when an independent compliance verdict is required, dispatch
`external-auditor` with the sweep result and `REPORT-001` from
`workflows/output-compliance.md`.

1. Inspect the current changes and project tooling.
2. Determine validation risk.
3. Select the smallest sufficient validation plan.
4. Run relevant checks using existing project commands.
5. Broaden validation when risk, failure evidence, or project policy
   requires it.
6. Record commands, outcomes, and limitations.
7. Report failures and checks that were not executed.
8. Never claim that validation passed without evidence.
9. A task is not reported as complete while formatting, linting, typecheck,
   or tests fail on the change set (M-37). A failing gate sets the task to
   `BLOCKED`, with the failing command and its output. Fix the failure within
   the approved scope, or report `BLOCKED` and ask; never report the task as
   complete with the failure listed as an observation.
10. Verify each acceptance criterion against a test that exercises the
    behavior through its real entry point, not through an internal helper
    (see `skills/testing-strategy/SKILL.md`, "Criterion Traceability").
    Then, for a behavior change, run the real entry point once over the changed
    flow, as **Real execution after a behavior change (M-137)** in `AGENTS.md`
    defines: a local or development target, the command, input, and observed
    output recorded, `git status --porcelain` equal before and after, a
    temporary data directory, a time bound, and the process stopped. A bug fix
    reproduces the bug through that entry point before the fix and runs it
    again after. A run that cannot execute is `NOT VERIFIED` and the task is
    `BLOCKED` until the user accepts the limit in writing; the procedure is in
    `workflows/project-validation.md` (Phase 7).
11. Run the project's validation commands with the runtime version the project
    pins (`.nvmrc`, `engines`, or the equivalent). If the active runtime differs,
    switch to the pinned version before running them.
    A result is reported for the version that ran; a claim that it holds on another
    runtime or version is `NOT VERIFIED` until that version is executed (M-80).

When the change set touches CI/CD, security, or delivery configuration,
follow `workflows/secure-delivery.md` for scoped delivery checks and
respect its read-only and authorization boundaries. When a task authors a
delivery pipeline, follow the same workflow's authoring mode: build once
and promote across environments, run the required validation gates before
every deployment, keep environment differences out of the artifact, and
require explicit authorization for production and remote operations.

Formatting and linting are mandatory for the application code of the
software project, for every detected language in scope. If the project
lacks a configured formatter or linter, configure them as part of the
task, as described in the Formatting and Linting Policy in AGENTS.md and
in `workflows/project-validation.md`. Report missing tooling in scope as
`SETUP_REQUIRED`, never as `NOT_APPLICABLE`. A documentation-only
knowledge repository is out of scope and must not be converted into a
software project to comply.

Prefer focused tests for changed behavior before running broad suites.

Before an expensive validation, and at logical phase boundaries, record a
checkpoint as described in `workflows/session-resilience.md` so the task can
continue after `/compact` or `/new`. Keep compaction enabled and limit
context growth with focused reads and bounded output.

Use existing test frameworks, type checkers, linters, formatters, build
commands, and configured security tools.

For monorepos, target the affected project or packages when reliable
workspace tooling is available.

Never install dependencies, add frameworks, change configuration, or
execute potentially destructive validation commands without appropriate
authorization, except for the mandatory formatting and linting setup.

Preserve unrelated and uncommitted user changes.

A passing build alone does not establish completion.

## Phase 12 — Review

For PR-focused review, delegate to `reviewer-pr` (`agents/reviewer-pr.md`) with
cold inputs and join its findings before the phase is reported. Security,
accessibility, Core Web Vitals, performance, SEO and independent gate audits go
to `external-auditor` when the approved requirement names them; `reviewer-pr`
does not absorb those dimensions.

**Learning cycle.** Mandatory in every implementation task. It runs after the
pre-delivery gate below and is defined in "Learning Cycle" after Phase 12.

Load `skills/engineering-review/SKILL.md`.

Validate every finding with the canonical procedure in that Skill ("Validate
Findings Against Context").

Review the resulting implementation for:

- correctness
- requirements
- architecture
- security
- performance
- maintainability
- testing
- scope

**Pre-delivery PASS gate.** Before the task is reported as complete, audit the
change set against the 14 dimensions of `workflows/code-audit.md`, using the
criteria in `references/audit-pass-criteria.md`, with the applicability decided
from the approved requirement. Every applicable dimension must be `PASS`. A
criterion the change violates is a defect of the task: fix it within the
approved scope and re-run the gate. If it cannot be fixed within scope, the
task is `BLOCKED` with the criterion, the file and line, and the reason. A
violation is never delivered as a `WARN` or as an observation. Pre-existing
violations outside the change set are recorded as findings and do not block
the task.

**Evidence per criterion.** The gate result is reported as a table with one
row per applicable criterion of `references/audit-pass-criteria.md`: the
criterion, the verdict, and the evidence (`file:line`, the test name that
covers each error path, or the executed command). For every decorator or
adapter that wraps a dependency, the table includes two rows: the test with
that dependency failing (asserting the primary result) and the test that fills
the bound to its cap and exercises the read and the write. A dimension marked `PASS`
without this table is not `PASS`, and the report is incomplete. Every
criterion in section 7 (testing) names the test that exercises it through its
real entry point. A criterion that cannot be evidenced is `NOT VERIFIED`, and
the task is not reported as complete while any applicable criterion is
`NOT VERIFIED`. The one named exception is the real run of a behavior change
that cannot execute, which the user accepts in writing, quoted per M-92
(Real execution after a behavior change (M-137), `AGENTS.md`).

**Consumed code and NOT VERIFIED.** A criterion violated by a pre-existing unit the
change consumes is fixed in the change set, because the change consumes a pre-existing unit which violates a requirement the change states (M-67). A `NOT VERIFIED` verdict on an applicable dimension blocks delivery, except a real run that cannot execute and that the user accepts in writing (M-137), and a dimension whose review was not executed is run before its verdict is written (M-39).

**Independence of the gate.** The gate is the implementer's self-check. It is
not an independent audit. In every implementation task, except an R1 task that
the Risk-proportional audit (M-136) allows to skip it, and always when the
change set is High or Critical or the user asks for an audit, the independent audit defined in
`workflows/code-audit.md` (Independent Mode) runs in a fresh session or as the
`external-auditor` subagent, and it is not run in the session that implemented
the change.

Perform the post-implementation architectural validation defined in
`skills/architecture-advisor/SKILL.md`: compare the real architecture with
the proposal and the approved decision, in addition to the functional
tests. Each important conclusion must cite concrete evidence (files,
modules, imports, configuration, or executed commands), and any property
that cannot be verified automatically must be reported as such. Report
deviations and their impact, and do not claim the agent's behavior is proven
by verifying instructions alone.

## Verdict Matrix Gate

A verdict matrix is consistent with its own rules (M-80). Before this output is delivered, run `REPORT-001` (`workflows/output-compliance.md`) over every verdict matrix it carries, and correct each `FAIL` first. A `NOT VERIFIED` reason names a tool or environment limit, never an unexecuted review; a `PASS` never carries an open item; and a conclusion never claims a closure or a `PASS` verdict that a row leaves open.

**Git claims gate.** Git claims are verified (M-127). Before the task is reported as complete, `GIT-001` (`git_claim_check` in `workflows/output-compliance.md`) runs over the whole delivery report text, not only over the verdict matrix, with the task's base revision. A commit that does not resolve, a commit that is not on its cited branch, and a claim of uncommitted work on a branch that holds commits beyond the base are `FAIL`; every `FAIL` is corrected in the report before it is delivered. A claim whose repository or branch cannot be read is `NOT VERIFIED` and blocks delivery. The gate runs after the report text is written and before the completion report, so a header or status line that contradicts the recorded commit history cannot be delivered. Running the detector only in the audit does not satisfy this gate: the producer of the report runs it first.

### Learning Cycle

Runs in every implementation task, after the pre-delivery gate and before
Phase 13. It is mandatory; only the capture of a lesson is conditional, on a
real gap found in the system's own artifacts.

1. **Apply.** For each store entry of the project and global scopes that is
   marked `enforced` or `repetido`, run its check on the change set. A passing check removes
   that item from the audit scope, so it is not audited again. A failing check
   is a repetition (an `enforced` or `repetido` entry whose check failed on this change): a defect of this task,
   fixed before continuing, and a finding of class Repetition for step 3.
2. **Audit.** Start `external-auditor` as a fresh subagent with the minimal
   contract in `agents/external-auditor.md` ("Learning-Cycle Invocation"):
   requirement, artifact root, scope, the IDs of the enforced checks to skip,
   and the unit-local criteria already passed on unchanged content (Audit memory
   (M-125), `workflows/self-learning.md`). The
   scope sent to the auditor is the set of criteria that the Phase 12 gate did
   not verify with executable evidence, minus those two skips. A criterion is
   verified by the gate when its row in the "Evidence per criterion" table of
   this phase cites a command with its exit code or a named test that runs it;
   a row with only `file:line` is not verified and is sent. The auditor still
   reads `references/audit-pass-criteria.md` in full, as Phase 5 of
   `workflows/code-audit.md` requires. When the scope is empty, because every
   criterion is reused or gate-verified, the auditor is not started. The M-122
   record block then holds `auditor not started: empty scope`
   (`workflows/session-resilience.md`, "Learning-cycle record block"), and the
   checkpoint lists above it the reused records and the gate evidence that
   covers each criterion. Each skip is
   decided by `audit_memory_check` in `workflows/self-learning.md` ("Audit
   Memory"), which prints `REUSE` or `AUDIT`; a `NOT VERIFIED` is audited. The
   caller computes the criteria version and passes it to the decision. The
   delegation is mirrored as in `workflows/session-resilience.md` ("Delegated
   work").
   **Risk-proportional audit (M-136).** The auditor is not started, and only
   its start is skipped, when the checkpoint records `rigor: R1 (approved: turn
   <T>)` bound to the quoted approval of that turn, `audit_skip_scan <base>`
   (`AUDIT-SKIP-001`, `workflows/output-compliance.md`) prints `SKIP-OK` for the
   change set, the user did not ask for an audit, and step 1 found no
   repetition. Steps 1, 3, 4, and 5 still run. A real run that the user
   accepted as not executable (M-137) is left out of the audit scope, with the
   quote of that acceptance, the same way a reused record is. The record block
   holds `auditor not started: rigor R1, AUDIT-SKIP-001 SKIP-OK, repeats: 0`,
   and the checkpoint states above it the Phase 12 gate commands, their exit
   codes, and the sweep result. A High or
   Critical task, or any `ESCALATE` line, starts the auditor.
3. **Classify.** Each returned finding, and each failing check of step 1, is classified with the table in
   `workflows/self-learning.md` ("Evaluate Findings"). The caller then writes
   the audit-memory rows of the audited units from the auditor's `PASS` lines,
   each with the SHA-256 of the content it audited, and a `FAIL` or
   `NOT VERIFIED` for the record only, never reused (M-125). A repetition
   (an `enforced` or `repetido` entry whose check failed on this change) writes the `REPEAT`
   row of its criterion and version, with `unit` = `*`. The same write removes
   that row only when a full audit run of the criterion passes.
4. **Close.** Defects of the task are fixed in the task. System gaps, unenforced
   learnings, and repetitions go to the gap closure of `workflows/self-learning.md`
   Phase 4, through the Skill Gate. The cycle converts the `Gate` field of the
   checkpoint into a gate file and an index row with the functions of the Skill
   Gate (`gate_key`, `gate_next_nn`, `gate_id_valid`, `gate_r`), before it appends
   the record block; a `Gate` field of `none` writes nothing. A proposal that the
   cycle raised and that is still `gate-proposed` is reported as open and does not
   block the commit text; a pending approval of a Skill that the user requested is
   an unfinished requirement and does. A pending eval of a Skill that the user requested is also an unfinished
   requirement: it is recorded `NOT DONE` in the checkpoint, and the task is not reported as complete until the user
   accepts in writing, quoted, that the Skill stays pending.
   Nothing is committed here.
5. **Report.** The applied entries, the auditor run with its round, the findings
   by class, and the gaps pending closure. The record block is appended last,
   after the conversion of step 4. The checkpoint ends with the record
   block that `audit_skip_record_check` reads
   (`workflows/session-resilience.md`, "Learning-cycle record block"). Read the store index first, and open an entry only
   when it applies, to keep token use low. Record this report in the task
   checkpoint as the learning-cycle record: the commit gate reads it, and a
   missing record blocks the proposal (M-122).

6. **A learning-cycle audit converges (M-133).** When the audit reports findings, the caller does not start the next run until the batch is
   complete: each finding has a fixture that fails before its fix and passes after it, and the class of each finding is
   searched across the change set (the same pattern in every surface). The audit subagent is not sent a message while it
   runs; a follow-up is a new subagent with the full contract. A run that repeats a finding of an earlier run is reported
   as a defect of the fix procedure, with the surface the first fix missed. The audit runs at most three rounds (M-135):
   after the third, no open P0 or P1 is closed by the cap, the delivery stays `BLOCKED`, and the user authorizes one more
   round, revises the scope, or stops; a P0 or P1 of the code audit is never accepted in writing.

## Phase 13 — Git Delivery

Inspect:

- current branch
- status
- diff
- changed files
- unrelated changes

Propose the commit groups, messages, and files, and include the change set the
user has to review (files, line ranges, diff).

Without a `/commit` the user typed, deliver the commit text: each group with
its files and its message in English, prepared as `workflows/commit.md`
("Commit Text Delivery") prepares it. Do not stage and do not commit; the user
creates the commit manually. Invoking `/task`, a general request to implement
the task, and an instruction to commit in the original task or prompt are not
commit approval, and they are not a `/commit` the user typed.

Only under a `/commit` the user typed, present the proposal and ask for
explicit approval in the current conversation; the proposal and the question
come first, every time. Create the commit only after the user replies
affirmatively to that question. An approval expressed before the proposal
exists is not approval. If the user declines or requests changes, do not
commit; adjust the proposal and ask again. If the approved scope or message
changes, re-present the proposal.

Do not push automatically.

Before the proposal, compare the approved requirement with the end state the
change set reaches. A required step that the agent does not execute, such as a
teardown, reset, cleanup, or rollback, is reported as `NOT DONE` with its reason
and put to the user as a question (M-74). An end state reached by a side effect
is not completion: the step's own evidence verifies it, or the user accepts the
equivalence in the current conversation.

## Phase 14 — PR Preparation

Delegate this phase to `writer-pr` (`agents/writer-pr.md`). It writes the
copy-ready content to a unique file under the neutral state root and cites the
exact path; the orchestrator does not write PR content itself.

When requested, generate:

- copy-ready PR title
- copy-ready PR description
- testing summary
- risks and limitations
- reviewer notes

The user creates the PR/MR manually.

Never create or publish the PR/MR.

## Phase 15 — Engineering Insights

After implementation and validation, report meaningful engineering
observations related to the task.

Include only observations with practical value, such as:

- relevant improvement opportunities
- technical debt discovered during the task
- reusable abstractions worth considering
- architectural risks
- testing gaps
- security or performance concerns

Separate these observations from the task deliverable.

Do not implement unrelated improvements automatically.

Explain the expected benefit and relevant trade-offs.

Keep the report concise and proportional to the task complexity.
