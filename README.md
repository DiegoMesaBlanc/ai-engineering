# AI Engineering System

A provider-agnostic, free-first engineering workflow with shared engineering guidance and client-specific entry points.

## Design principles

- One canonical repository for Skills, agents, commands, contracts, and workflows.
- Load Skills on demand; do not load the entire knowledge base for every task.
- Prefer local Git and supplied artifacts when sufficient; MCP is optional.
- Detect project stack, architecture, repository topology, and conventions from evidence.
- Evaluate architecture, reuse, and code organization before implementing, and validate the result against the proposed design and project conventions.
- Ask the user for an exact branch name before implementation if one was not supplied.
- Preserve user changes and use isolated worktrees for PR inspection when needed.
- Prefer free/open-source options, but use company-provided licenses when authorized.
- Use official documentation on demand for the detected technology and version.
- Evaluate external Skills across the full supported stack without installing one per framework by default.
- Require a configured formatter and linter for every software project, per its detected stack, with reproducible commands and honest validation results; documentation-only repositories are not converted to satisfy this policy.
- Delivery and CI/CD checks are read-only by default; deployment and publication require explicit authorization for the specific operation.

## Current top-level structure

- `agents/`: canonical agent definitions, projected to each client by the bootstrap.
- `commands/`: one adapter per command, listed in the Commands section, such as `/task`, `/generate-pr`, `/review-pr`, `/system-check`, `/validate`, `/code-audit`, `/commit`, `/audit-e2e`, `/create-project`, `/adopt-baseline`, `/bootstrap`, `/save-checkpoint`, `/resume-work`, `/provider-check`, `/delivery-check`, and `/estimate`.
- `contracts/`: provider-neutral task, design, and Git contracts.
- `integrations/`: provider access, security, cost, and compatibility policy.
- `references/`: official documentation indexes and technical references.
- `integrations/skill-catalog.md`: evaluation decisions for external Skills.
- `integrations/external-skill-registry.md`: provenance and license records for Skills actually installed.
- `skills/`: reusable domain and engineering knowledge.
- `workflows/`: end-to-end engineering processes.
- `AGENTS.md`: canonical shared engineering instructions.
- `CLAUDE.md`: Claude Code compatibility entry point importing `AGENTS.md`.

Do not create `core/` or `external/` solely to match a previous folder proposal. Add a directory only when it owns real, non-duplicated content.

## Commands

- `/task`: start or continue an engineering task.
- `/generate-pr`: generate copy-ready PR/MR content.
- `/review-pr`: generate copy-ready review feedback.
- `/system-check`: see "System validation versus project validation".
- `/save-checkpoint`: write a user-level checkpoint of the current task state
  outside the target project's source tree, without modifying source files
  or remote state.
- `/validate`: see "System validation versus project validation".
- `/resume-work`: recover a long-running task from a checkpoint by verifying
  actual repository state and continuing from the first incomplete action.
- `/provider-check`: see "Provider verification".
- `/delivery-check`: see "Delivery and secure CI/CD readiness".
- `/code-audit`: see "Code audit" and "Independent audit of our own deliverable".
- `/commit`: see "Commit generation".
- `/bootstrap`: prepare this machine (links and local state root) so every
  client discovers the system. Runs once per repository; see
  `workflows/bootstrap.md`.
- `/estimate`: see "Estimation".
- `/audit-e2e`: apply an adjustment to the AI Engineering System and audit it
  structurally and behaviorally. See `workflows/system-audit.md`.
- `/create-project`: create a new project progressively, with stopping points
  at every checkpoint. See `workflows/project-initialization.md`.
- `/adopt-baseline`: see "Engineering baseline".

The command files are written as OpenCode adapters, and the bootstrap also links
them for Claude Code, which runs them in the current session. Codex uses the
shared `AGENTS.md` and native `SKILL.md` format; its CLI does not discover this
repository's `commands/` directory, and the bootstrap links no command or Skill
directory for it.

### System validation versus project validation

- `/system-check` audits the AI Engineering System, file structure,
  Skills, workflows, references, and client configuration. Its executable
  checks run with the one command in the Run section of
  `workflows/system-validation-runner.md`, which exits 0 only when every check
  passes, is a declared limit, or is a `REVIEW` block that a person reads. Nothing runs it automatically: run it before a
  commit that changes a workflow or a reference. The decision is
  `docs/decisions/0008-executable-checks.md`.
- `/validate` audits the current software project's changes using
  detected tooling, relevant tests, static checks, and build validation,
  and configures the mandatory formatter and linter when they are missing.
- `/delivery-check` is described once, in "Delivery and secure CI/CD
  readiness" below.
- Formatting and linting live in the project's own `eslint.config.*` and
  Prettier configuration. The structural policy is verified by
  `workflows/output-compliance.md`; no custom rule file, plugin, or checker
  script is installed in a project.

### Code audit

- `/code-audit` performs a senior/staff whole-cycle audit of generated code:
  architecture, patterns, quality, security, data, tests, performance,
  accessibility, i18n, SEO, UI, and mobile — in read-only mode.
- Scope: the last commit by default, or the whole project with `--all`. It
  reports improvement suggestions ordered by impact; it never applies them and
  never blocks a commit by itself. It does not check out commits or change the
  working tree.

### Independent audit of our own deliverable

- The Independent Mode of `/code-audit` audits a deliverable **we** produced,
  from outside the context that produced it. It is the same flow as the
  code-audit, not a second one. It exists because a plain code audit is for
  code written by someone else: a colleague, another AI, or a supplied change
  set. When the code is ours, the auditor must not share our reasoning.
- It is invoked through the `external-auditor` agent (`agents/external-auditor.md`),
  which has no command of its own. It runs in a fresh context in one of two
  ways: as a fresh subagent, or as the **Auditor** mode selected with Tab in a
  **new session**. Selecting that mode inside the session that implemented the
  deliverable does **not** create independence: the history persists. In Codex
  and Claude, start a new process or session. In the same session the audit
  still runs end to end, but its verdict is capped at `NOT VERIFIED` until a
  fresh session re-runs it.
- It rebuilds the acceptance criteria from the requirement, re-executes the
  project's gates and the structural compliance checks, falsifies every
  delivery claim, applies the code-audit dimensions, and issues one verdict:
  `PASS`, `PASS WITH FINDINGS`, `FAIL`, or `NOT VERIFIED`.
- It is read-only. A skipped check is `NOT_VERIFIED`, never a pass.

### Engineering baseline

- `/adopt-baseline` adopts an opt-in engineering baseline that removes one
  specific failure: onboarding that only works when an existing team member
  explains the project from memory. It also reduces the configuration a
  project repeats at the start: skeleton, tooling, environment, decisions,
  documentation gate, and delivery pipeline.
- It is **opt-in and asked once**. The question appears in
  `/create-project` Phase 3 for a new project and in the task flow Phase 1
  for an existing one, only when the project is software, the task changes
  source code, and `docs/engineering-baseline.md` is absent. "Not now"
  writes nothing and asks again later; "never" writes `status: declined`
  and is respected.
- It is **additive and incremental**. Existing files, tooling, scripts, and
  conventions are preserved; a conflict is reported, never resolved
  silently. Each module is applied, verified, and recorded before the next
  one starts, and every module is a stopping point.
- The six modules are `onboarding`, `docs-gate`, `decisions`, `bootstrap`,
  `devops`, and `release`, in that order. `onboarding` is accepted only when
  the **newcomer test** passes: a clean copy plus a fresh session following
  only `docs/onboarding.md`, with zero questions and a green suite.
  `docs-gate` is an executable `scripts/check-docs` wired into CI and
  the project's validation gates, not prose.
- The state lives in `docs/engineering-baseline.md`, in the target project,
  with `status`, `version`, `date`, and the per-module state. It travels with
  the repository and survives sessions.
- The baseline changes the project; it does not audit it.
- The out-of-scope declaration is explicit: incident response,
  infrastructure provisioning, capacity and cost, privacy and compliance,
  and product analytics remain separate gaps.

### Commit generation

- `/commit` generates and validates commits from the current change set
  using project-native quality gates (format, lint, typecheck, tests,
  build, security, AI sanity review), creating atomic commits with
  English messages only when the user typed `/commit`, after the user
  reviewed the proposed change set and approved it in the current
  conversation, including when the prompt itself asks for the commit. Without
  a `/commit` the user typed, the system delivers only the commit text and
  the user commits manually. It never pushes or deploys.
- Documentation-only repositories skip application gates; only Git hygiene
  and commit message rules apply.

### Provider verification

- `/provider-check` distinguishes documented support, client
  configuration, authentication, verified read access, and write
  capability.
- Proven capabilities are reported with observed evidence; simulated
  results are labeled SIMULATED and never reported as real verification.
- The absence of optional external providers is not a failure of the
  provider-agnostic core.

### Delivery and secure CI/CD readiness

- `/delivery-check` assesses the CI/CD, security, and delivery readiness
  of a target software project in read-only mode. It reports the detected
  stack, platform, configured quality gates, executed security controls,
  and delivery safeguards, and distinguishes configured from executed,
  passed, failed, blocked, and not verified.
- `/delivery-check` modifies nothing: assessment does not install, deploy,
  publish, or change CI configuration. Recommended controls are handled as
  scoped implementation work under the existing authorization and branch
  policies.
- Missing controls are recommendations for a later implementation, not
  proof of execution. Documentation-only repositories are not converted
  into software projects to satisfy software-project CI/CD checks.
- Authoring a delivery pipeline is a separate, authorized mode of
  `workflows/secure-delivery.md`. It builds one artifact and promotes it
  across environments (local, development, QA, staging, production), runs
  the required validation gates before every deployment, keeps environment
  differences out of the artifact, and requires explicit approval for
  production. A failing pipeline is met with a proposed fix or rollback,
  never by weakening gates.

### Dependency decisions

- Every software implementation task completes the evidence-based
  dependency assessment in `workflows/dependency-assessment.md` before its
  implementation plan is finalized. The assessment records one outcome:
  `NO_NEW_DEPENDENCY`, `REUSE_EXISTING`, `NEW_DEPENDENCY_PROPOSED`, or
  `BLOCKED`.
- The assessment prefers the existing stack, native APIs, and project
  abstractions, and checks for a compatible installed dependency before
  proposing a new one. No new dependency is requested when none is needed.
- Adding or installing a new runtime or development dependency requires
  explicit authorization for that specific option, except for the mandatory
  formatter and linter setup. A general task approval is not authorization
  to introduce arbitrary libraries.
- This policy applies to target software projects. The documentation-only
  ai-engineering repository is never converted into a software package to
  satisfy it.

### Architecture-first engineering

- The task flow evaluates architecture, reuse, and code organization before
  implementing, for every framework, language, and application type. The
  canonical evaluation lives in `skills/architecture-advisor/SKILL.md` and
  is performed in the architecture phase of `workflows/task-to-code.md`.
- The evaluation covers where components, hooks, services, configuration,
  types, and interfaces belong; cohesion and separation of
  responsibilities; public exports, barrels, import aliases, and module
  conventions; design patterns selected from the task's design forces; and
  styling decisions.
- Design patterns are selected with `references/design-patterns.md`: every
  selected pattern has a signal and a force, existing mechanisms are
  preferred, the set is composed and deduplicated, and the count is derived.
  It may be 0, 2, 32, or 100+; it is never targeted or capped, and each
  pattern is translated to the detected stack's idiom.
- The diagnosis is evidence-based and classified as detected, inferred, or
  absent; directory names alone do not establish an architecture. When no
  coherent architecture is detected, conventions conflict, or a new one must
  be chosen, options and trade-offs are presented and the user decides
  before implementation.
- After implementation, the result is validated against the proposed design
  and the project's conventions, in addition to functional tests.
- No universal folder structure, fixed file count, or preferred pattern
  count is imposed. Routine technical details remain autonomous; only
  significant product or architecture decisions reach a human decision
  gate.

### Contracts, recipes, and decisions

- When a task changes a boundary, interface, or integration, the API and
  integration contract is defined before implementation following
  `skills/api-contract-design/SKILL.md`; the contract covers schemas, error
  model, authorization, versioning, and compatibility.
- Concrete, stack-appropriate implementation guidance lives in
  `skills/implementation-recipes/SKILL.md`. It defines the non-negotiable
  quality baseline: quality is never proportional to task size, so even
  trivial changes follow the project's conventions, typing, error handling,
  security, and tests. Only planning rigor and test depth are proportional.
- When a task touches the database — schema, migration, query, index, or
  transaction — `skills/database-engineering/SKILL.md` guides safe,
  backward-compatible changes that protect integrity, performance, and
  production data. It is not loaded for ordinary feature work.
- Significant, hard-to-reverse decisions are recorded briefly only when they
  meet the threshold, following the Decision Records guidance in
  `skills/architecture-advisor/SKILL.md`. Trivial or easily reversible
  decisions are not documented.
- For work with user-facing text, localization is settled early (required
  locales, RTL, locale-aware formatting); `skills/internationalization/SKILL.md`
  then guides correct externalization, pluralization, formatting, direction,
  and translation workflow. It is not loaded for work without user-facing text.
- Mobile interfaces get mobile-specific analysis and implementation guidance
  from the Mobile Analysis section of `skills/design-analysis/SKILL.md` and the
  Mobile section of `skills/implementation-recipes/SKILL.md`, instead of
  reusing desktop assumptions.

### Proportional planning (SDD)

- The task flow plans proportionally to the change. Complexity is classified and a
  rigor level is recommended in `skills/complexity-advisor/SKILL.md`; the
  procedure lives in `workflows/task-planning.md`, and the retained result
  belongs to `skills/task-context/SKILL.md`.
- Rigor levels: R1 Brief (trivial, low), R2 Moderate (medium), R3 Complex
  (high), R4 High-risk (critical). Simple changes are not forced into a heavy
  specification; complex or high-risk changes define their expected behavior
  before implementing.
- Approval is triggered by the Human Decision Gates (risk, irreversible or
  high-impact operations, security or data, cost, scope, shared or production
  resources, project rules), not by the classification label.
- Every task shows a phase plan before the work starts, with at least one
  phase and a live checklist per phase: it leads every update, is refreshed at
  every step transition rather than only at the end, and mirrors to the
  client's task panel when the client exposes one. The obligation is
  independent of the entry point — a plain session, a resumed one, or a
  subagent carries it exactly as a command does — and no tool call precedes the
  plan. Each phase boundary is the phase gate: the next phase starts only after
  the user approves in the current conversation. The task request is never
  approval to continue.
- Plans are session state by default; a durable artifact is created only when
  traceability, approval, or an explicit request requires it.

### System workflow regression matrix

- `references/system-workflow-regression-matrix.md` is a lightweight,
  optional reference for protecting the transversal behavior of the system.
  It is not a mandatory procedure for every task and does not define a closed
  architecture, a fixed process order, or a new layer.
- Scenarios are selected according to the files, policies, and behaviors a
  change affects, not run wholesale by default. Broader integral validation
  is reserved for significant changes such as the orchestrator, permission
  boundaries, or interaction between several workflows.
- Recorded outcomes are classified REAL, SIMULATED, or STATIC and are never
  conflated. The matrix requires no new command, no package.json, and no
  testing framework in the canonical documentation repository.

### Self-learning and maturity

- The system improves itself by capturing lessons from real work,
  consolidating them, and proposing the stable, general ones into the
  canonical knowledge layer. The procedure is
  `workflows/self-learning.md`, and it is not a retrospective of people or
  teams.
- Learnings and checkpoints live in a provider-neutral user-level state root,
  `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}`, outside every target
  project and the canonical repository. The same root is used by OpenCode,
  Claude, Codex, and Aider; no client has a hardcoded path.
- Promotion to a Skill, workflow, `AGENTS.md`, or a reference is applied
  automatically in the ai-engineering working tree, validated by the system
  audit, and never committed, pushed, or merged by the agent: the user
  commits it, manually or with a `/commit` the user typed after its approval.
  A Skill write is the exception: Skill Gate before any Skill write (M-138), so
  its proposal waits for the user's approval.
  Maturity (L1 Guided to L5 Adaptive) is
  evidence-based and descriptive, never self-declared authority.

### Project Brain

- A Brain is optional local memory inside one project, in
  `<project>/.ai-engineering-brain/`. Git ignores it from its creation, and no
  other project file changes. Work and conversations continue from its short
  notes. The procedure is `workflows/project-brain.md` (M-134).
- Every project receives the offer, and a Brain is created only after the user
  confirms its exact path. ai-engineering is installed once per machine; a
  project holds only memory.
- A Brain is separate from learnings and checkpoints: learnings are reusable
  lessons, and a checkpoint resumes one long task.
- **Limits.** It uses no service, and ai-engineering never uploads it, but an AI
  client may send the notes that it reads or writes to its model provider. There
  is no backup: `git clean -fdx` or deleting the folder removes it, and each
  worktree, clone, and machine starts without one. Docker builds, archives, and
  sync tools may include it. Only git is checked. Linux and Git Bash are not
  verified, agents may not always follow the rule, and no token saving is
  claimed.

### Project wiki

- A project may have one shared page, `02-DOCS/wiki/decisions.md`, with the
  reasons of its decisions. It is a normal tracked file, created only after the
  user's yes. The procedure is `workflows/project-wiki.md`, Project Wiki (M-139).

### Estimation

- Estimation is a standalone activity, not a step of implementation, and it
  is scoped to **complete projects from start to finish** — not to tickets,
  stories, or individual tasks. `/estimate` takes a supplied project artifact
  and follows `workflows/estimation.md`, which is the canonical definition of
  the accepted artifacts, the procedure, and the report. Estimation never
  modifies application source, configuration, a branch, or remote state.

### Advanced quality

- Advanced quality is an opt-in report on the files a change touches: function
  complexity with the CRAP index, duplicated code, and mutation testing. It
  follows `workflows/advanced-quality.md`, runs after the user's yes with a time
  bound and the expected output paths named, uses tools the project already has,
  proposes a missing tool as an installation package, and cites no threshold. It
  has not been run on a real project yet.

## Codex CLI setup

Codex CLI reads `AGENTS.md` files in the working project and supports Skills
in its native skill directories. It does not automatically discover this
repository's `skills/` directory from another project. To use the canonical
Skills without changing global configuration, give Codex access to this
repository and explicitly direct it to read the relevant `SKILL.md` files.
This uses the installed CLI; it does not install a plugin or create a slash
command.

Set the canonical repository path and verify it:

```sh
export AI_ENGINEERING_HOME="$HOME/Documents/ai-engineering"
git -C "$AI_ENGINEERING_HOME" status --short --branch
```

From the target project, start an implementation task with the original task
wording. Codex must inspect the project and complete architecture analysis
before changing application code:

```sh
codex -C "$PWD" --add-dir "$AI_ENGINEERING_HOME" \
  "Read '$AI_ENGINEERING_HOME/AGENTS.md', '$AI_ENGINEERING_HOME/workflows/task-to-code.md', '$AI_ENGINEERING_HOME/workflows/dependency-assessment.md', '$AI_ENGINEERING_HOME/skills/discovery/SKILL.md', '$AI_ENGINEERING_HOME/skills/project-analysis/SKILL.md', and '$AI_ENGINEERING_HOME/skills/architecture-advisor/SKILL.md'. Follow the canonical task workflow. Treat commands/task.md as an OpenCode adapter, not a Codex command. My task is: <describe the task>."
```

Codex must ask for the exact branch name before changing application code
when the task did not provide one. Preserve the shared repository: use it as
read-only guidance and make task changes only in the target project.

To validate a completed project change, invoke the project workflow explicitly:

```sh
codex -C "$PWD" --add-dir "$AI_ENGINEERING_HOME" \
  "Read '$AI_ENGINEERING_HOME/AGENTS.md' and '$AI_ENGINEERING_HOME/workflows/project-validation.md'. Validate this project's current changes using its configured tooling. Report commands and actual results, including failed, blocked, and unexecuted checks. Do not install dependencies or modify application source during validation."
```

To audit the engineering system itself, ask Codex to read
`$AI_ENGINEERING_HOME/workflows/system-validation.md` and report each check
with evidence. That workflow validates system consistency; it does not
assert that a custom Codex slash command exists or that Codex was executed
unless an actual CLI run is recorded.

## Aider setup

Aider reads this system as plain files. Its documentation lists in-chat commands
and no skills, subagents, or hooks, so `commands/`, `skills/`, and `agents/` do not
apply, and a workflow is reached by its path. The documentation does not say
whether Aider reads `AGENTS.md` by default, which is `NOT VERIFIED`, so the
shared instructions are loaded explicitly.

Aider creates git commits on its own by default (`--auto-commits`, and
`--dirty-commits` for a dirty repository). That conflicts with the commit policy,
so both are turned off:

```sh
export AI_ENGINEERING_HOME="$HOME/Documents/ai-engineering"
git -C "$AI_ENGINEERING_HOME" status --short --branch
aider --read "$AI_ENGINEERING_HOME/AGENTS.md" --no-auto-commits --no-dirty-commits
```

The option `--read` loads the file read-only. Inside a session, load a workflow
with `/read "$AI_ENGINEERING_HOME/workflows/task-to-code.md"`, giving the real
path. The same settings in the Aider configuration file are the keys `read`,
`auto-commits`, and `dirty-commits`; the documentation shows `auto-commits` and
the options page lists `--dirty-commits`, so confirm the key names and the
defaults with `aider --help` on the installed version. No guardrail hook exists
for Aider, so the commit policy rests on those options and on the agent rules.

To use a local model served by Ollama, set the server address and name the model
with the prefix the Aider page recommends:

```sh
export OLLAMA_API_BASE=http://127.0.0.1:11434
aider --model ollama_chat/<model> --read "$AI_ENGINEERING_HOME/AGENTS.md" --no-auto-commits --no-dirty-commits
```

The Aider page states that Ollama uses a 2k context window by default and
silently discards what exceeds it, and shows how to raise it with `num_ctx` under
`extra_params` in the model settings file. It also states that Aider by default
sets a window large enough for each request plus 8k tokens for the reply, so
`num_ctx` is optional with Aider. `AGENTS.md` is much larger than 2k tokens: with
another client, raise the window first. Do not assume that the model supports that
window or that a small local model follows the rules. Codex reaches Ollama with `--oss` or with
`oss_provider = "ollama"` in its configuration. OpenCode with Ollama was not
consulted and is `NOT VERIFIED`. On Windows, run these commands in Git Bash; the
Aider and Ollama setup there was not run and is `NOT VERIFIED`. The sources are
registered in `references/official-documentation.md`, except the Codex `--oss` and `oss_provider` facts, which have no registered page and are `NOT VERIFIED`.

## Client guardrails (Claude Code)

`references/client-guardrails.md` carries an opt-in guard for the PreToolUse
hook of Claude Code: it blocks `git push`, asks before `git commit`, `merge`, `cherry-pick`, `revert`, `am`, and `rebase`,
and asks before a write outside the allowed roots. It is a guardrail and
not an enforcement boundary, and the reference lists what it does not cover. The
system does not install it, because the bootstrap does not write the user
settings. The steps below are the user's.

1. Extract the script from the reference into the hooks folder of the state root:

```sh
export AI_ENGINEERING_HOME="$HOME/Documents/ai-engineering"
hooks="${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/hooks"
mkdir -p "$hooks"
awk '/^## The guard script/{s=1} s&&/^[`][`][`]sh$/{f=1;next} f&&/^[`][`][`]$/{exit} f' \
  "$AI_ENGINEERING_HOME/references/client-guardrails.md" > "$hooks/pretooluse-guard.sh"
```

2. Add the entry to the user settings file of Claude Code, without changing another
   key; its path is in the first line of the block below. The second group names
   the extra roots for writes, a colon-separated list, and the example allows the
   memory directory of Claude Code. Settings edits reload without a restart.

```sh
settings="$HOME/.claude/settings.json"
```

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "sh \"${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/hooks/pretooluse-guard.sh\"",
            "timeout": 10
          }
        ]
      },
      {
        "matcher": "Write|Edit|MultiEdit|NotebookEdit",
        "hooks": [
          {
            "type": "command",
            "command": "AI_ENGINEERING_GUARD_ROOTS=\"$HOME/.claude/projects\" sh \"${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/hooks/pretooluse-guard.sh\"",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

3. Optional smoke test of the script outside the client; it should print the
   reason and `exit=2`:

```sh
printf '%s' '{"tool_name":"Bash","tool_input":{"command":"git push"}}' |
  sh "$hooks/pretooluse-guard.sh"; echo "exit=$?"
```

To remove the guard, delete the two groups from the settings file, or set
`"disableAllHooks": true`. Without the handler field `onFailure` set to `block`, a
crash, a missing script, or a timeout lets the call proceed; the field exists
from Claude Code 2.1.295 and was not tested here, and it would block Bash calls
while the script is broken. Live headless sessions of 2026-12-22 ran the hook, also
inside a subagent; `docs/decisions/0015-client-guardrails.md` states what they
showed and what they did not cover.

## Setup (macOS, Linux, and Windows)

Clone the repository, then open OpenCode, Claude Code, or Codex from inside it.
The first session prepares the machine on its own: `AGENTS.md` makes the agent
run the bootstrap block of `workflows/bootstrap.md` once. The block creates the
global links that make the shared instructions, commands, Skills, and agents
available in every project to the clients that read them, and it never installs
software. Codex receives the instructions and the agents, and no command or Skill
link. Restart each client once after the first session, so it picks up the new
links.

```sh
# macOS or Linux
git clone <repository-url> ai-engineering
cd ai-engineering
opencode        # or: claude, or codex
```

On Windows, install Git for Windows (`winget install --id Git.Git -e`) and clone
in **Git Bash**. Before cloning, run once `git config --global core.autocrlf
input`, so shell blocks keep their line endings. Symbolic links need Developer
Mode; without it the block reports the failure, and the client is pointed at the
repository path.

Rerunning the block leaves the client links as they are, except that, when
`~/.claude/CLAUDE.md` links to this repository, it removes an
old `~/.claude/AGENTS.md` link of this repository, which loaded the shared
instructions a second time in Claude Code, or a broken link there to an
`AGENTS.md`; it publishes the agent catalogs again and
rewrites the ready record. A destination that exists and does
not point at its target is reported and kept, except a broken link, which is
repaired, and an `agents` link to the canonical directory in OpenCode or Claude
Code, which is repointed. The block prints the old target of each client link it
changes, and it does not change an `agents` destination whose catalog does not
exist.

What it creates:

- the local state root, `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}`,
  with the learning ledger header and the directories for learnings and
  handoffs;
- the generated agent projections for OpenCode, Claude Code, and Codex, and
  their stable symlinks;
- the global links that expose `AGENTS.md`, `CLAUDE.md`, `commands/`, and the
  agent projections to the clients that read them, and one compatibility link
  whose discovery is not verified;
- the Claude Code Skill directory, `~/.claude/skills`, as a real directory with
  one link per Skill of `skills/`, so the Skills that the Claude app syncs into
  it stay out of the repository. The full list, with the destination of every
  link, is the Authorized paths table of `workflows/bootstrap.md`.

No client destination outside that table is linked. The block also creates the
missing parent directories of those links; its other writes stay under the local
state root.

Windows notes: symbolic links need Developer Mode or an elevated shell. When
they are not available, point the client at the repository path instead; no
rule depends on the link. The location where OpenCode reads its configuration on
Windows is not verified by this repository, so confirm it inside the client.

After the bootstrap, start OpenCode or Claude Code and run `/system-check`. The
installation is complete when it reports `PASS` for client discovery: the global
shared instructions, commands, agents, and Skills. Codex has no `/system-check`
command and receives no command or Skill link; ask it to follow
`workflows/system-validation.md` for its instructions and agents.

The installation must use one canonical repository. Client adapters must not
duplicate Skills, contracts, or workflows. The portability contract is in
`references/portability.md`.

## Branch policy

For a task, the assistant must ask for the exact branch name before changing application code. It must validate the name, inspect branch collisions and working-tree state, preserve uncommitted changes, create/prepare the branch or an isolated worktree, and verify the working location. It must not push unless separately requested.

## PR policy

The assistant prepares copy-ready titles, descriptions, checks, and feedback, grounding review findings in the reviewed revision with evidence, severity, and confidence. The user manually creates the PR and pastes review comments. Current workflows must not publish comments, create PRs, approve, merge, or update remote tasks.

The shared procedures assume a POSIX shell (M-22).

The first-run rule of this repository is First Run on This Machine in AGENTS.md (M-120).
