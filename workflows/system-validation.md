# System Validation Workflow

## Purpose

Audit the consistency of the AI Engineering System and its client
integration without modifying files or remote services.

This workflow audits the **whole system** as it stands. It is not
`workflows/system-audit.md`, which applies a change and then audits that
change. Use this one for a consistency sweep; use the other one when a
change is being applied.

## 1. Resolve the Canonical Root

Determine the system root using this preference:

1. AI_ENGINEERING_HOME when configured and valid.
2. The repository root of the current working directory.
3. The resolved target of the global OpenCode AGENTS.md link.
4. $HOME/Documents/ai-engineering, only if that directory exists.

Do not assume the current working directory is the system root.

If the root cannot be established, report the missing information.

## 2. Validate the Core

Check for the existence of:

- AGENTS.md
- CLAUDE.md
- README.md
- agents/orchestrator.md
- agents/planner.md
- agents/architect.md
- agents/implementer.md
- agents/verifier.md
- agents/reviewer.md
- agents/explore.md
- agents/coder.md
- agents/writer-pr.md
- agents/reviewer-pr.md
- agents/external-auditor.md
- commands/task.md
- commands/generate-pr.md
- commands/review-pr.md
- commands/commit.md
- commands/audit-e2e.md
- commands/bootstrap.md
- commands/create-project.md
- commands/adopt-baseline.md
- commands/system-check.md
- commands/validate.md
- commands/code-audit.md
- commands/save-checkpoint.md
- commands/resume-work.md
- commands/provider-check.md
- commands/delivery-check.md
- commands/estimate.md
- contracts/task-provider.md
- contracts/design-provider.md
- contracts/git-provider.md
- integrations/access-strategy.md
- integrations/provider-policy.md
- integrations/provider-matrix.md
- integrations/external-skill-registry.md
- integrations/skill-catalog.md
- references/official-documentation.md
- references/linter-rules.md
- references/system-workflow-regression-matrix.md
- references/design-patterns.md
- references/token-efficiency.md
- references/mandatory-rules.md
- references/project-startup-decisions.md
- references/project-creation-order.md
- references/audit-pass-criteria.md
- references/styling-options.md
- references/folder-architectures.md
- references/portability.md
- references/client-guardrails.md
- workflows/task-to-code.md
- workflows/pull-request-review.md
- workflows/code-audit.md
- workflows/commit.md
- workflows/system-validation.md
- workflows/project-validation.md
- workflows/session-resilience.md
- workflows/self-learning.md
- workflows/provider-integration-proof.md
- workflows/secure-delivery.md
- workflows/dependency-assessment.md
- workflows/task-planning.md
- workflows/estimation.md
- workflows/project-initialization.md
- workflows/project-brain.md
- workflows/engineering-baseline.md
- workflows/design-review.md
- workflows/advanced-quality.md
- workflows/system-audit.md
- workflows/bootstrap.md
- workflows/output-compliance.md
- workflows/system-validation-runner.md
- docs/decisions/0008-executable-checks.md

Check that CLAUDE.md references AGENTS.md rather than duplicating
the complete shared instructions.

Do not hardcode a required-file total. The inventory above is the
maintained list; report the count as derived from the actual file
existence check, not from a fixed constant. A partial commit that removes
one of the required files must fail this check.

## 3. Validate Skills

Check that every referenced Skill exists at its canonical location.

At minimum inspect:

- discovery
- project-analysis
- stack-detection
- task-context
- design-analysis
- complexity-advisor
- architecture-advisor
- implementation-recipes
- api-contract-design
- database-engineering
- internationalization
- testing-strategy
- engineering-review
- git-workflow
- repository-strategy
- pull-request
- review-memory
- accessibility
- seo
- performance
- core-web-vitals
- best-practices
- engineering-baseline
- security-review
- vulnerability-catalog

Do not require a dedicated Next.js Skill.

Next.js must be covered by stack detection.

## 3.1 Validate External Skills

Read:

- integrations/external-skill-registry.md

For every registered external Skill, verify:

- canonical local directory exists
- SKILL.md exists and contains valid metadata
- source repository and source path are recorded
- upstream commit is recorded as a full Git commit SHA
- license identifier is recorded
- required license file exists
- supporting files referenced by SKILL.md exist
- local modifications are documented
- no conflicting internal Skill or policy is introduced

For the initially selected Skills, verify:

### frontend-design

- Path: skills/frontend-design/
- Required files: SKILL.md and LICENSE.txt
- License: Apache-2.0

### test-driven-development

- Path: skills/test-driven-development/
- Required files: SKILL.md, references/writing-good-tests.md, and LICENSE-MIT.txt
- License: MIT
- Verify that the local language-neutral adaptation is documented.

### accessibility

- Path: skills/accessibility/
- Required files: SKILL.md, references/WCAG.md,
  references/A11Y-PATTERNS.md, and LICENSE.txt
- License: MIT
- Verify that the removed orchestration reference is documented.

### seo

- Path: skills/seo/
- Required files: SKILL.md, references/STRUCTURED-DATA.md, and LICENSE.txt
- License: MIT
- Verify the application-type gate and the removed orchestration reference
  are documented.

### performance

- Path: skills/performance/
- Required files: SKILL.md, references/MEASUREMENT.md, references/RUM.md,
  and LICENSE.txt
- License: MIT
- Verify the documented memory-profiling limitation.

### core-web-vitals

- Path: skills/core-web-vitals/
- Required files: SKILL.md, references/LCP.md, references/INP.md,
  references/CLS.md, and LICENSE.txt
- License: MIT
- Verify the application-type gate is documented.

### best-practices

- Path: skills/best-practices/
- Required files: SKILL.md, references/SECURITY.md, and LICENSE.txt
- License: MIT
- Verify that the removed orchestration reference is documented.

Possible statuses:

- VERIFIED
- NOT INSTALLED
- LICENSE MISSING
- SOURCE REVISION MISSING
- SUPPORTING FILE MISSING
- POLICY CONFLICT
- NOT VERIFIED

Never report an external Skill as VERIFIED based only on its registry entry.

Report Required External Skill readiness as BLOCKED while a required
external Skill is missing or its license and source cannot be verified.

## License Metadata Interpretation

The registry records the canonical SPDX license identifier.

The upstream Skill frontmatter may use a license-file reference, an SPDX
identifier, or omit a license field.

Do not require the frontmatter value to match the registry SPDX identifier
literally.

For frontend-design:

- Accept the upstream metadata "Complete terms in LICENSE.txt".
- Verify that LICENSE.txt exists.
- Verify that the registry records Apache-2.0.

For test-driven-development:

- A missing license field in SKILL.md is not automatically an error.
- Verify that LICENSE-MIT.txt exists and contains the MIT license.
- Verify that the registry records MIT.

Report LICENSE METADATA INCONSISTENCY only if the metadata contradicts
the actual license evidence or points to a missing license file.

Do not modify upstream Skill metadata solely to satisfy a simplistic
string-equality check.

## 4. Validate Client Adapters

For every client that has a global configuration directory, inspect:

- global shared-instructions configuration
- global command discovery
- global agent discovery
- global Skill discovery
- command descriptions
- referenced agent names
- agent frontmatter
- relevant permissions

OpenCode and Claude Code discover commands. Codex custom prompts are deprecated
in favor of Skills, and the system links no command or Skill directory for Codex,
so global command discovery and global Skill discovery do not apply to Codex, and
a claim that a file in `commands/` becomes a Codex slash command is a finding.
The destination each client reads is defined once in the Authorized paths table
of `workflows/bootstrap.md`; inspect that destination, and do not repeat the
path here. §6.8 compares that table with the block.

Inspect existing paths before suggesting any link changes.

Never overwrite an existing configuration.

For Codex CLI, inspect:

- the installed `codex --version`
- the canonical README's Codex CLI setup instructions
- the model-visible input from `codex debug prompt-input` when available
- whether instructions are auto-loaded from the current project's
  `AGENTS.md` and whether shared instructions and Skills are explicitly
  referenced when the canonical repository is outside the project
- whether the setup incorrectly claims that files in `commands/` become
  Codex slash commands

Classify `debug prompt-input` as STATIC evidence: it shows what Codex would
receive, not that an agent read the referenced files or completed a task. A
successful `codex exec` response is REAL behavioral evidence. If execution
fails before the agent responds, report behavior as NOT VERIFIED and include
the observed failure. Do not initiate billable execution without
authorization. Do not modify global Codex configuration during validation.

### External-Directory Permissions

Verify against the actual global client configuration, not only the policy
text, that external-directory access remains narrowly scoped:

- external-directory access does not default to an unrestricted wildcard
  `allow`
- the default action for unmatched external paths is `ask` or stricter,
  never a blanket `allow`
- the checkpoint handoff directory defined in
  `workflows/session-resilience.md` remains accessible under an explicit,
  narrow rule
- more-specific rules follow the wildcard so the intended rule wins
- no broad allowance is granted for the entire home directory, all projects,
  or the whole filesystem
- the read-only restrictions of the reader agents (`explore`, `planner`,
  `architect`, `reviewer`, `reviewer-pr`) and `external-auditor` remain in effect
  and are not widened by an inherited wildcard; the only agents that write are the
  `implementer` (class `writer`, inside a declared edit surface, Claude Code
  only), the `verifier` (class `runner`, authorized commands only, Claude Code
  only) and `writer-pr` (class `state-writer`), whose projection grants `write`
  only for generated PR content under the neutral state root; `coder` is a
  primary agent, not a subagent, and writes only inside the target project

### Projection Identity

Verify that every projected Claude definition carries a non-empty `name`.
Claude Code treats a subagent file without `name` as documentation and skips
it, so a legacy definition that reaches the client without `name` is invisible
to it. `orchestrator`, `external-auditor` and `coder` carry `name` for this
reason; `explore` is projected as `Explore` so it overrides the built-in
Explore and keeps `model: haiku`. The bootstrap `gate_claude` asserts the
projected name, and its self-test covers the single-token rule.

Verify the model binding and the auditor's tool restriction in the Claude
projection: `orchestrator` carries `model: opus`, `coder` carries
`model: sonnet`, `Explore` carries `model: haiku`, and `external-auditor`
carries `disallowedTools: Write, Edit, NotebookEdit, Agent`. `Bash` remains
available because the auditor executes read-only evidence commands, so
mechanical read-only for `Bash` is `NOT VERIFIED`. The OpenCode projection
omits the model hint, so model binding there is `NOT VERIFIED` and is never
reported as bound. Claude ignores `mode` and can run any definition as the main
session agent, so the client-level five-agent split is enforced on OpenCode
only and is `NOT VERIFIED` on Claude.

Report the actual configured values. Do not infer them from policy text, and
do not modify the client configuration during validation.

## 5. Validate Policies

Confirm consistency across the Core, Skills, commands, and workflows:

- Ask for the branch name before implementation when not supplied.
- Preserve uncommitted changes.
- Use the correct base branch.
- Do not create a PR or publish review comments remotely.
- Generate copy-ready PR and review content.
- Keep review workflows read-only.
- Select architecture and design patterns from evidence and the task's
  design forces, never from a quota or a stack.
- Support direct URLs and local artifacts.
- Treat MCP as optional.
- Keep credentials out of version control.

## Policy Conflict Detection

Inspect active instructions, not only headings and file references.

Verify that:

- provider-policy.md contains exactly one Cost Classification section
- provider-policy.md and provider-matrix.md use the same cost taxonomy
- TDD does not authorize deleting existing work
- TDD does not require fixing unrelated test failures automatically
- TDD test requirements are proportional to task complexity and risk
- the external Skill registry accurately documents local modifications
- /system-check validates the Engineering System, not application code
- /validate validates the current software project, not the system configuration
- validation commands are discovered from actual project configuration
- no universal test runner or coverage threshold is assumed
- validation scope is proportionate to task complexity and risk
- missing dependencies are reported rather than installed automatically,
  except for the mandatory formatting and linting setup
- validation does not modify application behavior; the only permitted
  source mutation is automated formatting of files within the declared
  task scope per the mandatory formatting and linting policy
- potentially destructive commands require appropriate authorization
- formatting and linting are configured and treated as mandatory
- missing formatter or linter tooling is reported as SETUP_REQUIRED,
  never as NOT_APPLICABLE
- workflows authorize the mandatory formatter and linter setup instead of
  unconditionally forbidding dependency installation and configuration
- AGENTS.md, the testing Skill, and the validation workflows agree on the
  formatting and linting policy
- the formatting and linting policy is scoped to the application code of
  software projects the system works on, and does not require converting
  documentation-only knowledge repositories into software projects
- no active instruction requires creating a package.json or installing
  formatter or linter tooling in the canonical ai-engineering repository
  solely to satisfy the policy
- reproducible lint, format, and format-check commands are required, not
  optional
- no active instruction claims validation passed without evidence or
  treats a successful build as a substitute for formatting and linting
- the required-file inventory above matches the actual maintained set of
  canonical files
- `agents/orchestrator.md` delegates the detailed task and PR-review
  sequences to the canonical workflows and does not define a parallel,
  contradictory order
- `/task` continues from the first incomplete phase of the canonical
  Task-to-Code workflow and does not repeat analysis already completed
  before branch preparation

## Review Quality and Evidence

Verify the Pull Request review workflow maintains evidence quality and
remains read-only and copy-only:

- every finding requires supporting evidence and an actionable explanation
- file references and line ranges are grounded in the reviewed revision,
  not assigned without inspection
- severity is proportionate to demonstrated impact and is not inflated for
  sensitive domains alone
- confirmed defects are separated from observations, questions, and
  design-review items
- findings are scoped to the requested change unless a broader audit is
  explicitly requested
- test or command execution is not claimed without an actual result
- /review-pr is read-only and copy-only
- no remote comments, approvals, merges, commits, or pushes are authorized
  by the review workflow
- the review workflow respects provider access and authorization rules

Distinguish active instructions from quoted examples or explanatory text.

If an active instruction conflicts with AGENTS.md, report POLICY CONFLICT.

A successful file-existence check alone does not establish policy
consistency.

## Session Resilience and Checkpoint Safety

Verify that checkpoint and recovery behavior is defined once and remains
safe:

- `workflows/session-resilience.md` is the single canonical definition
- `/save-checkpoint` and `/resume-work` delegate to that workflow instead of
  duplicating its logic
- checkpoints are written to a provider-neutral user-level handoff directory
  outside the target project's source tree, using the same state root as
  self-learning and no single-client path
- checkpointing does not modify source files, commits, branches, or remote
  state
- a checkpoint never overwrites a different task's checkpoint
- checkpoints never store credentials, tokens, or secrets
- recovery verifies the actual repository, branch, HEAD, and working-tree
  state instead of trusting the checkpoint as proof
- recovery treats the checkpoint as a guide, detects divergence, preserves
  current work, and continues from the first incomplete action instead of
  repeating completed phases
- uncommitted changes are preserved during both checkpointing and recovery
- context continuity across `/compact` and `/new` is preserved without
  requiring the terminal to be closed and reopened
- no instruction claims a prior validation passed without recorded evidence
  or re-execution
- automatic compaction remains enabled and no undocumented context-threshold
  configuration keys are introduced
- no active instruction requires closing and reopening the terminal as the
  normal recovery path
- no experimental compaction plugin is required by the policy
- command references in AGENTS.md and README.md match the actual command
  files

### Checkpoint Identity and Duplicate Detection

Verify checkpoint slug and overwrite rules statically:

- the literal handoff directory path is defined in exactly one place,
  `workflows/session-resilience.md`
- the provider-neutral state root is used by both the handoff directory and
  the self-learning store, with no client-specific path such as a fixed
  OpenCode, Claude, Codex, or Aider directory
- AGENTS.md delegates to that workflow instead of repeating the literal
  path, and `/save-checkpoint` and `/resume-work` reference the workflow's path
  without duplicating it
- checkpoint identity uses the task identifier or a generated checkpoint
  identifier and never relies on the branch name alone
- task and checkpoint identifiers are normalized into safe file names:
  path separators, `.`/`..` components, and other unsafe characters are
  rejected before any path is derived
- `/save-checkpoint` resolves the final checkpoint path and verifies it stays
  inside the authorized handoff directory, rejecting identifiers, paths,
  or symlinks that would escape it
- `/resume-work` applies the same normalization when resolving a supplied
  task identifier or checkpoint path
- no two checkpoint-writing implementations exist; `/save-checkpoint` and
  `/resume-work` delegate to the workflow and do not duplicate its logic
- `/save-checkpoint` rejects checkpoint paths outside the authorized handoff
  directory
- `/resume-work` lists multiple matching checkpoints and asks for a
  selection instead of picking one by branch name
- no instruction authorizes creating or updating another task's checkpoint
- checkpoint contents require a task identifier or checkpoint identifier,
  so two tasks on the same branch remain distinguishable

## 6. Reference Integrity

Inspect references to Skills, workflows, contracts, agents, and commands.

Identify:

- referenced but missing files
- inconsistent filenames
- obsolete command names
- contradictory lifecycle instructions
- duplicate canonical instructions
- official-documentation.md contains documentation references for all
  supported technology families
- skill-catalog.md contains a decision for every supported technology
- every installed external Skill appears in external-skill-registry.md
- candidate Skills are not reported as installed
- installed external Skills have verified licenses and recorded source
  revisions
- `commands/delivery-check.md` and `commands/provider-check.md` reference
  existing workflows and contain no deployment, publish, or remote-write
  instruction for their read-only mode
- `workflows/secure-delivery.md` references only existing commands,
  workflows, and policies
- `references/system-workflow-regression-matrix.md` references only
  existing workflows, commands, and policies and does not restate a
  duplicated literal handoff path
- `skills/implementation-recipes/SKILL.md`,
  `skills/api-contract-design/SKILL.md`, and
  `skills/database-engineering/SKILL.md` exist and are referenced
  consistently by `agents/orchestrator.md`, `workflows/task-to-code.md`, and
  `README.md`; they do not duplicate the architecture decision policy owned
  by `skills/architecture-advisor/SKILL.md`
- `workflows/self-learning.md` exists and is referenced consistently by
  `AGENTS.md`, `agents/orchestrator.md`, and `README.md`; it defines the
  neutral state root once and never duplicates the handoff path or a
  client-specific directory
- `workflows/estimation.md` and `commands/estimate.md` exist and are
  referenced consistently by `AGENTS.md`, `agents/orchestrator.md`,
  `workflows/task-to-code.md`, and `README.md`; estimation is described as a
  standalone activity scoped to complete projects from start to finish (never
  to tickets, stories, or tasks) that never implements, and
  `commands/estimate.md` delegates to the workflow instead of restating its
  procedure
- `skills/internationalization/SKILL.md` exists and is referenced
  consistently by `agents/orchestrator.md`, `workflows/task-to-code.md`,
  `commands/task.md`, `skills/implementation-recipes/SKILL.md`, and
  `README.md`; localization is settled early for work with user-facing text
  and the Skill is not loaded for work without it

Do not flag a reference as broken merely because a file is intentionally
provided by the client rather than by the canonical repository.

### 6.0 Executable structural checks

These checks are the structural audit of the whole repository. They are
executed by every run of `workflows/system-audit.md` (its Phase 3) and by
`/system-check`. A check reports `PASS`, `FAIL`, or `NOT VERIFIED` with the
reason and the evidence. Run them over the whole repository, not only the
changed files.

**Verdict rule.** Several blocks below report a finding as a line that begins
with `FAIL` and do not always set a non-zero exit status, so the exit status
is not evidence on its own. The verdict of a block is read from its output and
its exit status, in this order (a verdict line starts at column 0):

1. any line beginning with `FAIL` → `FAIL`;
2. any line ending in `command not found` (bash), ending in `: not found`
   (dash), or containing `: command not found: ` (zsh) → `NOT VERIFIED`: a
   command the block needs is missing, even when a pipeline hides it with exit 0;
3. any line beginning with `NOT VERIFIED` → `NOT VERIFIED`, whatever the exit
   status, so a check that could not read its input never reads as `PASS`;
   it is `LIMIT` only when every such line matches a declared limit of
   the Known limits block of `workflows/system-validation-runner.md` **and**
   the block exits 0;
4. exit 126 or 127 → `NOT VERIFIED` (a command was not found);
5. any other non-zero exit → `FAIL`;
6. a block whose first source line is `# runner: review` → `REVIEW`: a
   judgment a human reads; it is never a `PASS` and never a failure of the run;
7. otherwise `PASS`. Informational lines do not change it, so **a check that
   reports a finding prints it on a line that begins with `FAIL`**; an
   indented or unprefixed finding is not a verdict.

Every block runs on its own, from the repository root, and never depends on a
function or variable of another block.

The runner of `workflows/system-validation-runner.md` applies this rule to
every block of this file. Its Run section gives the one command that extracts it
and runs it with `--offline`; that run exits 0 only when every block is `PASS`,
`LIMIT`, or `REVIEW` and the repository is unchanged (its HEAD, branch, refs,
reflog, config, hooks (with their links and modes), info files, worktrees, status,
and file contents are compared before and after the run).
`/system-check` runs exactly that command; the decision is
`docs/decisions/0008-executable-checks.md`. A manual run, such as
Phase 3 of `workflows/system-audit.md`, keeps the three states: a `LIMIT` line
is reported `NOT VERIFIED` with its declared reason, and a `REVIEW` block is
`NOT VERIFIED` until a human reads its output.

### 6.1 Reference integrity

Every local Markdown link resolves, and every repository file path in
backticks exists. A reference to an artifact installed in a target project,
such as an ESLint configuration, is not a failure.

A path cited precisely **because it must not exist** is a negative
assertion, not a broken reference. It is a `FAIL` when the file exists, and
a `PASS` when it does not. Read the sentence before classifying it.

```sh
# runner: review
grep -rhoE '\]\([^)#[:space:]]+\.md\)' --include='*.md' . |
  sed 's/^](//; s/)$//' | sort -u
```

**The version guide is consulted.** The **version guide** of the ecosystem
is the source of truth for what is current. An audit that checks a
framework-specific convention confirms that the guide was consulted for the
target version, and that the consulted source covers it.

**Pinned sources are registered.** A source that documents one specific
release can silently become stale. Every URL that contains a version number
must appear in the **Version-Pinned Sources** table of
`references/official-documentation.md`, with its version and its review
rule. An unregistered pinned URL is a `FAIL`: it can age without anyone
noticing.

```sh
grep -oE 'https?://[^ )]+' references/official-documentation.md |
  tr -d '`' | sed 's/[.,]$//' | sort -u |
  grep -E '/v?[0-9]+\.[0-9]+|version-[0-9]+|/en/[0-9]+\.[0-9]+/' |
  while read -r url; do
    grep -qF "$url" references/official-documentation.md ||
      echo "FAIL pinned source not registered: $url"
  done

# The extraction above can carry trailing markdown; compare on the URL alone.
# Compare against the pinned table, not against the whole document.
# No temporary file: the table is piped straight into the comparison.
pinned_table() {
  awk '/^## Version-Pinned Sources/{found=1} found' \
    references/official-documentation.md
}

grep -oE 'https?://[^ )[:space:]]+' references/official-documentation.md |
  tr -d '`' | sed 's/[.,]$//' | sort -u |
  grep -E '/v?[0-9]+\.[0-9]+|version-[0-9]+|/en/[0-9]+\.[0-9]+/' |
  while read -r url; do
    pinned_table | grep -qF "$url" ||
      echo "FAIL pinned source not registered: $url"
  done
```

**External URLs resolve.** A documentation reference that points nowhere
makes the consultation mandate unsatisfiable, and the agent falls back to
guessing. Check every URL in the changed files, and every URL in
`references/official-documentation.md` when that file is touched:

```sh
# An offline run (AIE_OFFLINE=1, set by the runner of workflows/system-validation-runner.md with --offline) calls no network.
if [ "${AIE_OFFLINE:-}" = 1 ]; then
  echo "NOT VERIFIED 6.1 URL check: offline run"
else
  grep -rhoE 'https?://[^ )[:space:]]+' references/official-documentation.md |
    tr -d '`' | sed 's/[.,]$//' | sort -u | while read -r url; do
      code=$(curl -s -o /dev/null -w "%{http_code}" -L --max-time 20 "$url")
      case "$code" in
        200) ;;
        000|403) echo "NOT VERIFIED $code $url (transient or bot protection)" ;;
        *) echo "FAIL $code $url" ;;
      esac
    done
fi
```

A status that is not `200` is a finding to investigate. A `403` from a known
host is bot protection rather than a dead link, and a `000` is a transient
failure; record those as `NOT VERIFIED` with the reason instead of silently
passing them.

When the environment has no `curl`, the URL check is `NOT VERIFIED` with the
tool named. It is never a pass. The same applies to any other tool the
environment lacks.

### 6.2 Command catalog

Every command in `commands/` has its own description in the README, so the
catalog does not drift from the commands that exist.

```sh
for command in commands/*.md; do
  name=$(basename "$command" .md)
  grep -q "^- \`/$name\`:" README.md ||
    echo "FAIL command /$name has no description in README.md"
done

for name in $(grep -oE '^- `/[a-z-]+`:' README.md | sed 's/^- `//; s/`:$//'); do
  [ -f "commands/$name.md" ] ||
    echo "FAIL README describes /$name but commands/$name.md does not exist"
done
```

A command without a README description is a `FAIL`: the catalog a reader
consults is incomplete. A README entry without a command is a `FAIL` too: it
is a dangling reference left by a rename, and a reader would invoke a
command that does not exist.

### 6.3 Portability

The system must work on every client and operating system. The shared
procedures assume a **POSIX shell**; when the environment does not provide
one, the check is `NOT VERIFIED` with the reason. Verify:

- Every workflow is reachable **without** the `commands/` adapters, so a
  client without slash commands still reaches it.
- No shared procedure contains any of the **non-portable constructs**
  listed in `references/portability.md`. That list is the single source;
  it is not repeated here.
- No shared procedure hardcodes an operating-system path or a client
  configuration directory.

```sh
# Workflows reachable without the commands/ adapters
for workflow in workflows/*.md; do
  name="workflows/$(basename "$workflow")"
  grep -rl "$name" --include='*.md' . |
    grep -v '^./commands/' | grep -q . ||
    echo "FAIL $name is only reachable from commands/"
done

# Non-portable constructs in shared procedures.
# The patterns live in references/portability.md, so they are defined once.
# The character classes keep this pattern from matching itself.
# OS temp paths are a FAIL in any shared procedure, setup instructions included.
# references/portability.md is excluded: it defines these patterns, so it names
# them by design and is the single source this check derives them from.
grep -rnE '/[t]mp/|/var/[f]olders/' \
  workflows/ references/ skills/ commands/ 2>/dev/null |
  grep -vE 'references/+portability\.md:' |
  grep -v 'README.md' |
  sed 's/^/FAIL portability: /'

# Client configuration directories are a PASS in setup instructions
# (workflows/bootstrap.md and references/portability.md), which are per
# environment by nature as stated above, and a FAIL in any other shared
# procedure. The pattern is checked by rule, not by an enumerating whitelist,
# so a new legitimate client directory cannot silently turn into a finding.
grep -rnE '~?/\.[c]onfig/opencode|~?/\.[c]laude|~?/\.[c]odex' \
  workflows/ references/ skills/ commands/ 2>/dev/null |
  grep -vE 'references/+portability\.md:' |
  grep -vE 'workflows/+bootstrap\.md:' |
  grep -v 'README.md' |
  sed 's/^/FAIL portability: /'
```

A hardcoded path is a `FAIL` when it appears in a shared procedure, and a
`PASS` when it appears in the setup instructions, which are per environment
by nature.

### 6.4 Index, inventory, and numbering

- The `V2.x` index and the `V2.x` sections match exactly: no orphan entry
  and no unindexed section.
- Every file in the required-file inventory exists.
- The `R-nn` identifiers have no gap and no duplicate.

### 6.5 Rule reachability and cross-client reach

For every row of `references/mandatory-rules.md`, the anchor is present on
every required surface, and the canonical wording is present in `AGENTS.md`.
`AGENTS.md` is the only file every client reads, so a rule absent from it
does not reach every client.

```sh
normalize() { tr '\n' ' ' | tr 'A-Z' 'a-z' | tr '-' ' ' | tr -s ' ' ' '; }
trim() { sed 's/`//g; s/^[[:space:]]*//; s/[[:space:]]*$//'; }

# The findings are captured so that the exit status reports them: a FAIL line
# inside the pipeline would otherwise leave the status at 0.
reachability_failures=$(grep -E '^\| M-[0-9]+ \|' references/mandatory-rules.md |
while IFS='|' read -r _ id _ _ anchor surfaces; do
  id="$(printf '%s' "$id" | trim)"
  anchor="$(printf '%s' "$anchor" | trim)"
  normalized_anchor="$(printf '%s' "$anchor" | normalize)"
  printf '%s\n' "${surfaces%%|*}" | tr ',' '\n' | while read -r surface; do
    surface="$(printf '%s' "$surface" | trim)"
    [ -z "$surface" ] && continue
    if [ ! -f "$surface" ]; then
      echo "FAIL $id [$anchor] surface missing: $surface"
      continue
    fi
    if ! normalize < "$surface" | grep -qF "$normalized_anchor"; then
      echo "FAIL $id [$anchor] not reachable in: $surface"
    fi
  done
done)
printf '%s\n' "$reachability_failures" | sed '/^$/d'
[ -z "$reachability_failures" ]
```

### 6.6 Retired wordings and duplication

**A retired wording must not come back.** The registry lists the superseded
phrasings in `references/mandatory-rules.md` ("Superseded Phrasings"). Each
one is a rule that changed, and its previous wording must not reappear in the
canonical content.

```sh
awk '/^## Superseded Phrasings/{found=1; next} /^## /{found=0} found' \
  references/mandatory-rules.md |
  grep -E '^\| [^-|]' | tail -n +2 | cut -d'|' -f2 |
  sed 's/^ *//; s/ *$//' |
  while read -r retired; do
    [ -z "$retired" ] && continue
    if grep -rqiF "$retired" --include='*.md' . \
      --exclude='mandatory-rules.md'; then
      echo "FAIL retired wording is back: $retired"
    fi
  done
```

The check reads the retired wordings from the registry, so it never drifts
from it, and it excludes the registry itself, where they are recorded. A retired wording that reappears is a `FAIL`: the system would
apply a rule that no longer exists.

### 6.7 Duplication and contradiction (judgment)

- Two files must not carry the same normative wording. A surface that
  restates a rule is a drift risk; it must reference the canonical source.
- Two files must not carry incompatible wording of the same rule. Search the
  superseded phrasings when a rule changed, and confirm each is gone.
- A command must not copy a block from the workflow it delegates to.

### 6.8 Client link set

The Authorized paths table of `workflows/bootstrap.md` is the single
definition of the link set, and the block of that workflow must create exactly
that set. `link_set_check` compares the destinations of the table with the
destinations passed to `link_one`, `link_skills`, and `relink_projection`, in both directions,
so a row without a call and a call without a row are each reported with the
destination that differs. A comment line of the block is not a call. It compares
destinations and does not compare targets; V3.29 asserts the target of each link.
It reads the file it is given, so the same function checks the repository and a
fixture. Run the block below from the repository root.

```sh
if [ -n "${ZSH_VERSION:-}" ]; then emulate sh; fi
link_set_check() {
  file="${1:-workflows/bootstrap.md}"
  awk '
    /^## Authorized paths/ { table = 1; next }
    table && /^## / { table = 0 }
    table && /^\|/ {
      split($0, cell, "|")
      destination = cell[2]
      gsub(/^[ `]+|[ `]+$/, "", destination)
      if (destination ~ /^\$HOME\//) declared[destination] = 1
      next
    }
    /^## The block$/ { block = 1; next }
    block && /^## / { block = 0 }
    block && /^[[:space:]]*#/ { next }
    block && /(link_one|link_skills) "/ {
      destination = $0
      sub(/^.*(link_one|link_skills) +"[^"]*" +"/, "", destination)
      sub(/".*$/, "", destination)
      if (destination ~ /^\$HOME\//) created[destination] = 1
      next
    }
    block && /relink_projection "/ {
      destination = $0
      sub(/^.*relink_projection +"/, "", destination)
      sub(/".*$/, "", destination)
      if (destination ~ /^\$HOME\//) created[destination] = 1
    }
    END {
      status = 0
      read_count = 0
      for (destination in declared) read_count++
      for (destination in created) read_count++
      if (!read_count) {
        printf "NOT VERIFIED LINK-SET-001: no destination was read from %s\n", FILENAME
        exit 2
      }
      for (destination in declared)
        if (!(destination in created)) {
          printf "FAIL LINK-SET-001: %s is in the table and no call creates it\n", destination
          status = 1
        }
      for (destination in created)
        if (!(destination in declared)) {
          printf "FAIL LINK-SET-001: %s is created and not in the table\n", destination
          status = 1
        }
      if (!status) {
        total = 0
        for (destination in declared) total++
        printf "PASS LINK-SET-001: %d destinations match\n", total
      }
      exit status
    }
  ' "$file"
}

link_set_check workflows/bootstrap.md
```

A `PASS` states how many destinations agreed. A file from which no destination
was read is `NOT VERIFIED` with exit status 2, never a match.

## 7. Provider State

Distinguish:

- supported by the architecture
- documented as a candidate
- locally configured
- successfully tested

Do not claim a provider works merely because its name appears in a table.

Do not print credentials or secret environment-variable values.

### Provider Integration Proof

Verify against `workflows/provider-integration-proof.md`,
`integrations/provider-policy.md`, `integrations/access-strategy.md`,
`integrations/provider-matrix.md`, and the provider contracts that:

- provider statuses are supported by observed evidence
- simulation is never reported as real verification
- authentication and read verification are distinguished
- read and write capabilities are tracked independently
- no remote write operation is performed by the verification workflow
- credentials and secrets are not exposed
- absent optional providers do not incorrectly fail the provider-agnostic
  core
- `/provider-check` references the canonical workflow
  (`workflows/provider-integration-proof.md`) and respects read-only agent
  permissions
- provider policies remain consistent with the contracts and the access
  strategy
- provider verification never triggers unapproved paid usage or installs
  unnecessary integrations
- the documented commands and the required-file inventory remain correct
- the required-file count is derived from the actual inventory, never a
  hardcoded total

## 7.1 Secure Delivery and CI/CD Safety

Verify against `workflows/secure-delivery.md`, `commands/delivery-check.md`,
`workflows/project-validation.md`, and the existing command boundaries that:

- `/delivery-check` references `workflows/secure-delivery.md` and respects
  read-only agent permissions
- `secure-delivery.md` distinguishes read-only assessment, authorized
  implementation, execution of tests and scans, and publication or
  deployment that requires explicit authorization
- `/system-check`, `/validate`, `/provider-check`, and `/delivery-check`
  keep distinct responsibilities with no duplicate canonical policy
- tooling and CI decisions are project-specific and evidence-based rather
  than universal defaults or familiar-platform bias
- the mandatory software-project formatter/linter policy in AGENTS.md is
  unchanged and remains intact in the delivery workflow
- security checks never print, reproduce, or store discovered secret
  values; sensitive evidence is redacted to location and type
- configured checks and actually executed or passed checks are clearly
  distinguished
- a clean dependency audit is reported only when the audit command
  executed successfully and its vulnerability database was available
- simulated scans are never reported as real security results
- absent optional CI/CD platforms or providers are reported as
  NOT_CONFIGURED and do not incorrectly fail the provider-agnostic core
- no unapproved installations, billable integrations, remote writes,
  deployments, or publisher actions are authorized by the delivery
  workflow
- the delivery workflow never weakens required checks or security
  controls to obtain a green pipeline
- declarations of pipeline security or production readiness require
  supporting evidence, not static review alone
- NOT_APPLICABLE is used only when a control genuinely does not apply;
  missing in-scope mandatory tooling remains SETUP_REQUIRED
- a read-only assessment is not silently turned into implementation work
- pipeline authoring is an authorized mode distinct from the read-only
  `/delivery-check`; it promotes one artifact across environments, keeps
  environment differences out of the artifact, runs the required validation
  gates before every deployment, requires an explicit approval gate for
  production, and never weakens gates to obtain a green pipeline
- a failing pipeline is handled by proposing a bounded fix or a rollback,
  never by silently bypassing or disabling gates
- the required-file count is derived from the actual inventory, never a
  hardcoded total

## 7.2 Dependency Decision and Approval

Verify against `workflows/dependency-assessment.md`, AGENTS.md, the task
workflows, `commands/task.md`, and `skills/stack-detection/SKILL.md` that:

- every software implementation task performs the dependency assessment
  before its implementation plan is finalized
- the dependency assessment is defined once, canonically, in
  `workflows/dependency-assessment.md`, and other files reference it
  instead of duplicating its decision policy
- exactly one dependency outcome is recorded: `NO_NEW_DEPENDENCY`,
  `REUSE_EXISTING`, `NEW_DEPENDENCY_PROPOSED`, or `BLOCKED`
- existing dependencies are checked before a new one is recommended, and a
  dependency-free option is considered where reasonable
- a new-dependency recommendation includes evidence-based tradeoffs and
  does not invent versions, security status, or maintenance claims
- installation of a new runtime or development dependency requires explicit
  authorization, except for the established mandatory formatter/linter setup
- a general task approval is not treated as blanket authorization to
  introduce libraries
- a user refusal prevents installation, and the no-approval path does not
  silently change the task scope
- approved installation uses the project's package manager, updates the
  manifest and lockfile together without upgrading unrelated dependencies,
  and reports actual results
- an installation failure is reported rather than silently substituting a
  different dependency
- package manifests and lockfiles remain consistent
- no credentials, registry tokens, paid usage, or billable integrations are
  introduced by the assessment or installation
- the documentation-only ai-engineering repository is not converted into a
  software package to implement this workflow
- no new slash command was added unless a demonstrated use case required one

## 7.3 Orchestrator and Workflow Sequence Consistency

Verify against `agents/orchestrator.md`, `workflows/task-to-code.md`,
`workflows/pull-request-review.md`, and `commands/task.md` that:

- `agents/orchestrator.md` delegates the detailed, ordered task sequence to
  `workflows/task-to-code.md` instead of maintaining a parallel sequence
- the orchestrator project lifecycles do not contradict the canonical
  workflow's branch-preparation, analysis, planning, and implementation
  order
- the orchestrator delegates PR-review sequencing to
  `workflows/pull-request-review.md`
- `/task` follows the canonical Task-to-Code sequence, continues from the
  first incomplete phase, and reuses completed analysis instead of repeating
  task, design, repository, or stack inspection
- `workflows/task-to-code.md` defines the technical complexity and
  architecture evaluation in exactly one phase, reuses a completed result
  instead of repeating the affected-modules, architecture, pattern, and risk
  checklist, and extends it only when new evidence justifies it; the
  post-implementation architectural validation in the review phase is
  distinct from that evaluation and does not duplicate it
- architecture-only and estimation-only requests remain free of branch
  preparation, and software implementation still requires branch preparation
  before modifying application code
- no file in the core execution path defines a competing ordering of the
  lifecycle

## 7.4 System Workflow Regression Matrix

Verify that `references/system-workflow-regression-matrix.md` remains a
lightweight reference and not a competing procedure:

- it exists at its canonical path and references only existing workflows,
  commands, and policies
- it is explicitly described as a reference, not a mandatory procedure for
  every task, and it adds no required acceptance phase
- it states that scenarios are selected according to the files, policies, and
  behaviors a change affects, rather than run wholesale by default
- it states that it does not define a closed architecture, a fixed process
  order, or a new layer
- it reserves broader integral validation for significant changes: the
  orchestrator, permission boundaries, or interaction between several
  workflows
- it protects the critical transversal behaviors: the branch policy,
  preservation of uncommitted work, the dependency approval gate and refusal
  path, the mandatory formatter and linter scope together with its tool
  lifecycle states, honest validation reporting, provider and delivery
  read-only boundaries, PR and review copy-only character, checkpoint and
  recovery safety, contract-before-implementation, the quality-not-proportional
  baseline, database safety and destructive-operation gates, delivery pipeline
  authoring with environments and pre-deploy gates, provider-neutral
  self-learning with promotion gates, bounded context spend, standalone,
  project-scoped, and ranged estimation, early localization with correct implementation, mobile
  analysis and implementation, and proportional decision records
- REAL, SIMULATED, and STATIC evidence are defined and never conflated
- it does not duplicate the decision policy of the task, dependency,
  validation, provider, delivery, review, or session-resilience workflows,
  and references them instead
- it does not require creating a package.json, formatter or linter tooling,
  or a testing framework in the canonical repository
- no new command was introduced solely to host the regression matrix
- no active instruction in the regression matrix contradicts AGENTS.md or a
  canonical workflow

## 8. Output

Return:

### SYSTEM VALIDATION

- Canonical root:
- Client:
- Required files:
- Missing files:
- Invalid references:
- Policy contradictions:
- Client discovery (per client):
- Codex CLI instruction loading:
- Codex CLI behavioral execution:
- Provider configuration status:
- Delivery and CI/CD state:
- Dependency decision state:
- License status:
- External Skill registry:
- External Skills installed:
- External Skill licenses:
- Upstream commit verification:
- External Skill policy conflicts:
- System workflow regression matrix:
- V2.5 interactive autonomy and automatic task interpretation checks:
- V2.6 architecture-first checks:
- V2.7 architecture decision gate checks:
- V2.8 architecture catalog and evidence boundary checks:
- V2.9 automatic task interpretation checks:
- V2.12 web quality checks:
- V2.13 proportional planning checks:
- V2.14 formatter/linter setup checks:
- V2.15 contract and recipe checks:
- V2.16 database engineering checks:
- V2.17 delivery pipeline authoring checks:
- V2.18 neutral state root and single orchestrator checks:
- V2.19 estimation checks:
- V2.20 internationalization and mobile UI checks:
- V2.21 refactoring and abstraction justification checks:
- V2.22 code audit checks:
- V2.23 folder architecture and type ownership checks:
- V2.24 commit generation checks:
- V2.26 folder architecture by complexity, dumping ground prohibition, and reuse-based type ownership checks:
- V2.27 commit approval checks:
- V2.28 primary unit per file, unit folder, and test co-location checks:
- V2.29 target project and evidence-only path checks:
- V2.30 minimum sufficient context and token-efficiency checks:
- V2.31 structural compliance verification checks:
- V2.32 mandatory rule reachability checks:
- V2.33 new project initialization checks:
- V2.34 end-to-end audit checks:
- V2.35 progressive project creation checks:
- V2.36 target version and official documentation checks:
- V2.37 documentation freshness checks:
- V2.38 self-learning execution checks:
- V2.39 portability checks:
- V2.40 feature-driven structure checks:
- V2.41 folder architecture checks:
- V2.42 topology decision checks:
- V2.43 source grounding checks:
- V2.44 architecture matrix checks:
- V2.45 installation gate checks:
- V2.46 phase checklist checks:
- V2.47 phase plan, phase checklist, and phase gate checks:
- V2.48 feature responsibility folders checks:
- V2.49 design-pattern selection checks:
- V2.50 external audit checks:
- V2.51 engineering baseline checks:
- V2.52 design quality and dependency direction checks:
- V2.53 Clean Architecture mapping and unit style checks:
- V2.54 live phase checklist and native task surface checks:
- V2.55 entry-point independence and operating contract checks:
- V2.56 arrow function scope and legacy code checks:
- V2.57 delegated work mirrored into the delegating panel checks:
- V2.58 new task starts a new list checks:
- V2.59 discipline reinforcement behavioral scenario checks:
- V2.60 audit criteria, implementation rules, and decision record checks:
- V2.61 selected pattern presentation and SOLID coverage checks:
- V2.62 stage is one concern and concern measurement checks:
- V2.63 styling approach by framework and timing checks:
- V2.64 audit criteria read gate and platform criteria checks:
- V2.65 test API import and test-case form checks:
- V2.66 unwired control, dead export, decision record, and modified-test scope checks:
- V2.67 contract duplication, scan coverage, probe isolation, and comment accuracy checks:
- V2.68 identity, health probe, and audit signal checks:
- V2.69 delivery safety checks: timeouts, cleartext, client cache, downgrade, hardcoded endpoints, temporary paths, and probe dead exports:
- V2.70 path encoding, rejected credentials, backup, and whole-project sweep checks:
- V2.71 cross-origin, development tools, owner-only writes, and absence claim checks:
- V2.72 visible failures, verified claims, test-only consumers, entry identity, and composition checks:
- V2.73 locale direction, consumed-code inheritance, enumerated claims, decision-record patterns, and platform live-region checks:
- V2.74 deploy order, application-side schema ownership, and scope-manifest checks:
- V2.75 inventory enumeration, repository state, and unexecuted-step checks:
- V2.76 performance claims, technical-property claims, and sweep coverage checks:
- V2.77 detector coverage in the change-set procedure, and the AMBIGUOUS and evidence rules of the code audit:
- V2.78 controlled clocks, edge and error coverage, design-record claims, and scope values (M-76 to M-79):
- V2.79 commit-group closure, bound tests, comment claims, and citation resolution:
- V2.80 verdict matrix consistency, legacy records, and runtime equivalence (M-80):
- V2.81 typed errors, universal and cost claims, and the detectors' coverage (M-81):
- V2.82 project-wide error model, error codes in both directions, entry-point tests, validation order, read transactions, and retry budgets (M-54, M-77, M-81 to M-84):
- V2.83 structural gate in the commit workflow, pre-existing test findings, consumer groups, citations outside tables, index coverage, permission grants, scope of commits, performance metrics, and the teardown in the plan (M-08, M-47, M-78, M-85 to M-89):
- V2.84 untracked scope and missing manifest, analysis-only writes, approval quotes, teardown gate, and verdict-status enumeration (M-80, M-90 to M-93):
- V2.85 native task mirror at stage level: stage start and end rewrites, the `Stage:` marker, and the panel completeness check (M-35, R-156):
- V2.86 concrete imports, cited artifacts, removed test cases, preflight state, PASS evidence, teardown targets, and node:test (M-47, M-89, M-93 to M-98, R-157 to R-163):
- V2.87 pre-code design review gate and its independence contract (M-99, R-164):
- V2.88 visibility changes, caches that decide actions, and schema state at process start (M-100 to M-102, R-165 to R-167):
- V2.89 destructive paths, parsed values, duplicated helpers, document-catalog traceability, and units with several responsibilities (M-103 to M-107, R-168 to R-172):
- V2.90 cited paths and directories, evidence for windows and counts, declared initial states, approval wiring across documents, and baseline health findings (M-108 to M-112, R-173 to R-177):
- V2.91 guards in shell and workflow artifacts, URL authority, step bounds, duplicated blocks, responsibility claims, and tool coverage claims (M-54, M-55, M-105, M-107, M-109, M-113, R-178):
- V2.92 pattern-matched URL guards, guard test cases, job-named responsibility claims, the report gate, and the structural step bound (M-54, M-55, M-107, M-109, M-113, R-179):
- V2.93 bound approvals, execution claims, gates on the artifact, effects at import, per-site error and exit coverage, and Spanish responsibility and count wording (M-107, M-109, M-114 to M-118, R-180 to R-184):
- V2.94 prose PASS verdicts, wall-clock and timer-option tests, the active Node runtime against the pin, approval wording, and agent-behavior claims (M-76, M-80, M-92, M-111, M-112, M-115, R-185 to R-190):
- V2.95 scheme checks that name http: or are silent, change-set sweep wiring, the zsh guard, and the REPORT-001 output (M-55, M-75, M-80, R-191)
- V2.96 gate claims that cite no versioned test, a bound declared by AbortSignal, lowercase error branches, a range of dimensions and an Overall PASS, the count of packages, a decision attributed to the user, and a generic one-responsibility claim (M-54, M-76, M-80, M-92, M-107, M-109, M-118, M-119, R-192)
- V2.97 published packages, peer dependencies, verification artifacts, and workspace roots (M-121, R-194)
- V2.98 report matrices without pipes, documented exit statuses and error envelopes, and the SCOPE-002 commit gate (M-77, M-79, M-80, M-118, R-196 to R-198)
- V2.99 gate steps that fail silently, redaction claims contradicted by their artifact, and numbered PASS rows that cite only file:line (M-98, M-99, M-123, M-124, R-199 to R-201)
- V3.00 audit memory: a unit that passed is reused only on unchanged content, and cross-unit criteria are never reused (M-125, R-202)
- V3.01 origin of findings, git claims, repeated counts, and comments that name headers: the detectors run on defective and compliant fixtures, and the sweep runs them (M-126 to M-129, R-203 to R-206)
- V3.02 client identity literals and guarantees that name their entry point (M-130, M-131, R-207, R-208)
- V3.03 runtime floor, contract deviations, decision order, substituted paths, and the extended FUNC-001, ENTRY-001, and SRP-001 detectors (M-132, R-209)
- V3.04 learning-cycle convergence: sweep-called detectors are defined and fixture directories are trapped (M-133, R-210)
- V3.05 path and branch claims read as claims, not prose: bare prefixes, absolute prefixes without a name, shell operands, fenced blocks, runtime `$` paths, table rows, sentence-final periods, word-boundary branch gates (the git ref `HEAD` is uppercase only), split-line branch keywords, the listed branch types, and the alarm bound with an event assertion (M-110, M-127)
- V3.06 TYPE-001 candidate selection anchored to the start of the line: a comment containing `type <Identifier>` is not a contract candidate, while a real declaration with runtime behavior is still reported with `file:line`
- V3.07 TEST-004 requires a change-set test for a changed behavioral source, accepts a co-located/importing test or a manifest waiver, and stays silent for type-only and barrel files
- V3.08 rtl_project recognizes both `supportsRTL` and the Android manifest spelling `android:supportsRtl`, so an Android-only RTL project is not silently skipped
- V3.09 GATE-001 strips the `path:line:` prefix before the dependency approval-token check, so a real instruction is not suppressed by its own path
- V3.10 DEC-001 accepts the canonical `Design patterns: 0 selected` empty selection while keeping every SOLID row check
- V3.11 the frontend checklist orders C0 (styling approach) before C1 (scaffold), matching its own table
- V3.12 SAFE-001 matches an actual `signal`/`timeout` option after removing strings and comments, so a URL query, comment, or `x-signaling` header is not a timeout (M-54)
- V3.13 APPROVAL-001 no longer treats generic `permission`, `Acceptance`, `accept`, or `authorization` wording as an approval claim, while quoted user claims still pass (M-92, M-111)
- V3.14 GUARANTEE-001 skips Markdown headings, so a section title is not a guarantee claim (M-131)
- V3.15 BOUND-001 cites the line that declares the bound instead of a fixed `:1`, with a fixture whose bound is on line 4 (M-54, M-76)
- V3.16 SAFE-005 reads cache keys on continuation lines and CACHE-001 matches whole decision verbs, not `pay` inside `payment` (M-56, M-101)
- V3.17 I18N-001 and CONSUME-001 see a default locale on a continuation line with an accurate `file:line` (M-66, M-67)
- V3.18 DB-003 rejects a per-page transaction and a comment-only `transaction` marker, while keeping the enclosing-twin clean (M-84)
- V3.19 estimation document exception to M-91: the named estimation document passes, an unnamed document and other writes fail
- V3.20 SAFE-005 rejects an unpartitioned key beside a partitioned key and still passes a partitioned-only call (M-56)
- V3.21 DB-004 flags a WHERE column on an application table without a leading index, with no file:line when the scan returns nothing (M-85)
- V3.22 GATE-001 matches `npm install`/`yarn add`/`pnpm add`/`pip install`/`cargo add` and allows a quoted approval sentence (M-91)
- V3.23 BOUND-001 considers the whole change-set importer set and deduplicates per bound, with a mid-block comment false positive checked (M-54)
- V3.24 I18N-003 detects direction-literal layout when the RTL test uses a locale name instead of `rtl`/`i18nmanager` (M-66)
- V3.25 BOUND-001 cites the declaration line, not a comment that names the bound (M-54)
- V3.26 DB-005 derives the visibility column from non-comment migration text, not a comment keyword (M-100)
- V3.27 the commit-gate secrets scan redacts matched secret values from output (M-123, M-51)
- V3.28 the client link set: §6.8 run as written reports the eleven destinations of the repository, a disagreeing or commented-call fixture fails, an unreadable file is `NOT VERIFIED`, and a block without the call is silent (R-212)
- V3.29 the bootstrap block in a temporary HOME and state root under `sh`, `bash`, and zsh: the first-run line, the eleven destinations and their targets, the per-Skill directory with its migration, prune, Skill fingerprint, and the move of the `synced` folder of `skills/`, run in copies of the repository, the ledger, the ready record, record pruning, the rerun, link repair and refusal, an untouched repository, the on-demand Skill sentence of each client in the projections, and the Skill read rule probe over six settings files left byte-identical, with mutation controls (R-193)
- V3.30 the project creation rule states on each of its surfaces that the signal is the command typed by the user, and a surface without that wording is reported (M-17)
- V3.31 the Brain functions of `workflows/project-brain.md` in temporary projects under `sh`, `bash`, and zsh: states, git
  safety, creation, notes, heads, time limit, signals, races, secret forms, and the text of M-134 and its surfaces, with broken copies that must be detected (M-134, R-213)
- V3.32 the runner of `workflows/system-validation-runner.md` over fixture repositories under `sh`, `dash`, `bash`, and zsh: every item of the §6.0 verdict rule, declared and stale limits, the repository snapshot, `TMPDIR`, usage errors, the 6.1 offline branch, the §6.3 `FAIL` prefix, and an interruption; a malformed limit, a workflow with no block, and each of 38 mutants of the runner are reported (R-214).
- V3.33 a read-only agent claims no gate it cannot run: the `readOnly: true` canonical agents, the team execution protocol, and the Skill seniority manifest name no gate result, gate execution, or green gate as their own work; each wording removed by F1 is reported, and a sentence that says what the agent does not own is exempt (R-215)
- V3.34 the agent classes of `schemas/subagent-contract.md`: the class gate of the bootstrap block accepts each canonical agent of the catalog, accepts one fixture per class, rejects each fixture that breaks a rule of the closed class table (a tool outside the class, a missing required tool, `readOnly`, `scope`, `editSurface`, an unknown class), and each of eight mutations of the gate is reported; the contract names the four classes, the edit surface, and the three reasons (R-216)
- V3.35 the routing data and the client sets: registry, seniority and Skill count agree with `skills/` in both directions, a registry target and a trigger delegate exist, the `load` set of a trigger is inside its delegate's `context.skills` ceiling, `triggerCount` and the order of `tdd` before `testing` hold, the client sets derived from the classes are 11 (Claude), 9 (OpenCode) and the 5 readers (Codex), the new agents are named by their id, and the reasons `partial`, `blocked` and `needs-surface` agree across the contract, the protocol and the agents, the dispatch rules are stated in the protocol and both dispatching surfaces, a test-first unit whose RED run passes ends `DETENIDO` with `reason: blocked`, the catalog table marks the four main agents, and the dispatching surfaces record the delegation reason with the five named reasons; 23 controls, one defect each, are reported (R-217)
- V3.36 the risk-proportional audit skip: `audit_skip_check` escalates each risky class (authorization, security-sensitive, dependency, schema, delivery, secret-config, uncovered, system-rules) on lowercased paths and passes covered near misses; `audit_skip_record_check` reads the record only at the end of the checkpoint, passes its three forms, and fails an open or pending audit, a record that is not exact or not last, a failing text tool, and, for an R1 skip, an escalating untracked file, an invalid base or a non-repository, a path only in `base..HEAD`, a rename out of an authorization folder, a missing rigor line or user quote, and a repetition; `audit_skip_scan` escalates an unreadable change list; the sweep extraction adds no `DB-002` finding on seed, Prisma, or Alembic files and still reports a seeded `SAFE-004` defect; forty-nine mutations are reported, each making a case go wrong (M-136, R-219)
- V3.37 the claim detectors skip the listed misreadings: the gate, evidence, execution, and approval cases that name a word inside a longer word, an identifier, or the file name `AGENTS.md` are not reported, the real claims of the cases are, thirty mutations are reported, each changing one line, and the path rule of `references/portability.md` names where each path resolves (R-221)
- V3.38 a failing detector is never silent in the sweep: `sweep_run` keeps a finding and a quiet detector, names a detector that wrote to stderr without letting that stderr reach the caller, ignores the exit status, runs in the current shell, keeps arguments and a prefix assignment, refuses zsh, reports a failing `mktemp`, and leaves no temporary file; a fake failing `awk` is reported by `decision_record_check`, and thirteen mutations are reported, each changing one line (R-222)
- V3.39 the changed-value detector reads one hunk at a time and clears a candidate by an exact manifest line: seven candidates for the fixture edits, none for a renamed identifier, a missing manifest or an unresolved base prints `NOT VERIFIED SCOPE-002:`, and eleven mutations are reported, each changing one line (R-223)
- V3.40 CLAIM-001 does not read a name as a claim that cites an artifact: `EVIDENCE-001`, `x_evidence`, and `gate_evidence_check` are not reported, the word on its own, a screenshot, a capture, and an image file are, and five mutations are reported, each changing one line (R-224)
- V3.41 the Skill Gate (M-138): the section of `workflows/self-learning.md` holds the five outputs, the four causes, the allowed-output table (the Learned, not enforced and Repetition rows never allow `NO_ACTION` or `USE_EXISTING`), the four gate statuses, the id grammar, the single-writer sentence, and the four functions; the reworded `repetido` and Repetition text, the Phase 5, Phase 10, and Learning Cycle clauses of `workflows/task-to-code.md`, the `Gate` field of `workflows/session-resilience.md`, and the anchor on the eight surfaces are present; `gate_key`, `gate_id_valid`, `gate_r`, and `gate_next_nn` give the expected results on fixtures; twenty mutations are reported, each changing one line (R-225)
- V3.42 the Skill evals (M-138): the detector `skill_eval_check` prints nothing outside this repository and when no path under `skills/` or `evals/` changed, reports an unreadable list, an empty `skills/`, and an unresolved commit as `NOT VERIFIED`, and gives `SKILL-EVAL-001` to `SKILL-EVAL-004` for each condition of the registry; the six functions of the judge give the expected recall, false positives, pooled counts, and exit statuses with their precedence; the fields of the template and the condition text on the surfaces are present; 39 mutations are reported, each changing one line (R-226)
- V3.43 the client guard (R-227): the script of `references/client-guardrails.md` blocks `git push` in the forms the fixtures name, asks before the history-changing subcommands and before a write outside the allowed roots, allows the neutral inputs and the documented non-matches, answers `ask` with the documented JSON fields, and gives the same answers under sh, bash, dash, and zsh; the README, the portability reference, the projection reference, the documentation index, and the inventory carry the texts and rows the guard needs; the exact patterns of section 6.3 find nothing in the reference; the mutations cover the branches and the texts, and the block asserts their number
- V3.44 the advanced quality report (R-228): the `crap_report` block of `workflows/advanced-quality.md` returns the expected value for each fixture, rejects each invalid record with status 2 and no output, and gives the same answers under the shells and awks present; the workflow, its pointer, the documentation section and pinned row, the README section, the matrix row, the inventory line, and the decision record carry the texts they need; the new documents hold no unresolved repository path, client directory, temporary path, or retired wording; the mutations cover the branches and the texts, and the block asserts their number
- External Skill readiness:

The numbering skips V2.9 to V2.11: those identifiers were never used, and
no rule, section, or reference depends on them. V2.25 was removed when its
checks were folded into V2.26 and V2.28; its index entry was left behind
and has been removed.

### Findings

Classify:

- P0: unsafe configuration or destructive risk
- P1: core workflow broken
- P2: important inconsistency
- P3: optional improvement

### Recommended Actions

Provide the smallest changes that resolve actual findings.

## Safety

This workflow is read-only.

Never create, delete, overwrite, commit, push, or publish anything.
Never expose secrets.

Report checks as NOT VERIFIED when the available tools cannot establish
their result.

## Documentation and Skill Selection

Verify that:

- technology and version detection precedes documentation selection
- only relevant documentation sources are retrieved
- existing project tooling is preferred
- candidates are not automatically installed
- repository-specific Skills are not treated as universal engineering rules
- external Skills cannot override AGENTS.md
- the absence of a dedicated framework Skill is not reported as a failure
  when official documentation provides adequate guidance

Verify that every technology family in
references/official-documentation.md has a corresponding decision in
integrations/skill-catalog.md.

A decision may be DOCS_ONLY, CANDIDATE, TASK_SPECIFIC, INSTALLED,
REJECTED, or REASSESS.

Do not require a dedicated external Skill when official documentation
is sufficient.

Report a missing catalog entry as P3 unless it causes an actual workflow
failure.

Also verify that Markdown code fences are balanced in the Skills,
workflows, and references. An unbalanced fence changes which instructions
are interpreted as text or as code, so treat it as a defect even when the
content remains readable.

Report an unbalanced fence in a Skill that is actively loaded as P2, and
in other documentation as P3.

## V2.5 Regression Coverage

Verify the following controls exist and are not contradictory:

- The user is not asked to make routine implementation decisions.
- The agent resolves discoverable technical choices independently.
- Material business ambiguities trigger concise clarification.
- The implementation approach is aligned before code changes.
- Routine code adjustments and validation proceed without repeated approval requests.
- Significant architectural decisions and new dependencies retain their existing authorization gates.
- Architecture-only and estimation-only requests do not silently generate application code.
- Status updates report progress but do not create artificial approval gates.
- The agent reuses previously completed analysis after alignment.
- Client-specific interaction features are used only where supported.
- Architecture-only and estimation-only requests do not require branch preparation or Git state changes unrelated to the requested analysis.
- Software implementation requests still require branch preparation before modifying application code per the branch policy.
- No conflicting rules have been introduced in AGENTS.md, the orchestrator, the task workflow, or commands.

## V2.9 Refinement — Automatic Task Interpretation

Verify the following controls exist and are not contradictory across
`AGENTS.md`, `agents/orchestrator.md`, `commands/task.md`,
`workflows/task-to-code.md`, and `skills/task-context/SKILL.md`:

- a short, ordinary task description is accepted as a complete task input,
  with no requirement to rewrite it into an elaborate prompt
- short tasks trigger repository-aware interpretation: the repository,
  code, conventions, configuration, tests, and designs are inspected
  before technical questions are asked of the user
- explicit task requirements and inferred requirements are distinguishable,
  and inferred requirements are never presented as explicit task text
- acceptance criteria are derived from task and repository evidence and
  are validated with the user only when a material ambiguity exists
- missing business or product decisions trigger selective, one-at-a-time
  questions instead of guesses
- the user is not asked to author or maintain a separate Markdown task
  specification, and no Markdown artifact is produced for the internal
  working interpretation by default
- the working interpretation is persisted only through the existing
  checkpoint mechanism when continuity requires it, or when the user
  requests a durable artifact
- routine implementation details remain autonomous after alignment
- branch preparation, dependency approval, architecture approval,
  security, and validation gates remain intact and unchanged
- repeated repository analysis is avoided by reusing completed analysis
- architecture-only and estimation-only requests do not automatically
  modify application code
- interpretation extends the existing task-context Skill and Task-to-Code
  workflow; no duplicate canonical workflow, task-transcription subsystem,
  or task-interpreter command was introduced
- task retrieval that fails never results in a claim that inaccessible
  task content was read; only the minimum missing information is requested

## V2.6 Regression — Architecture-First Engineering

Verify that architecture is evaluated before implementation and validated
after it, across frameworks, languages, and application types:

- `workflows/task-to-code.md` performs the architecture evaluation before
  the implementation phase and does not implement first
- the architecture evaluation covers code organization and placement,
  cohesion, reuse, module conventions (public exports, barrels, import
  aliases), design patterns selected from the task's design forces, and
  styling decisions
- the architecture knowledge is defined once in
  `skills/architecture-advisor/SKILL.md`; no duplicate architecture Skill
  was created and no competing order was introduced
- `skills/engineering-review/SKILL.md` and the review phase require a
  post-implementation architectural validation that contrasts the result
  with the proposed design and the project's conventions, in addition to
  functional tests
- the rules are framework- and language-neutral: no universal folder
  structure, fixed file count, or preferred pattern count is imposed
- a styling-system decision that significantly affects architecture,
  dependencies, or the visual experience triggers a human decision gate
- routine technical details remain autonomous and are not turned into
  approval gates
- the architecture evaluation remains in exactly one phase, and the
  post-implementation validation is distinct from it
- `skills/project-analysis/SKILL.md` detects module and import conventions
  without introducing new ones during analysis

## V2.7 Regression — Architecture Decision Gate

Verify that the architecture diagnosis is evidence-based and that the
mandatory decision gate exists and is not contradictory across
`skills/architecture-advisor/SKILL.md`, `skills/project-analysis/SKILL.md`,
`workflows/task-to-code.md`, `commands/task.md`, `agents/orchestrator.md`,
and `references/system-workflow-regression-matrix.md`:

- the architecture knowledge remains defined once in
  `skills/architecture-advisor/SKILL.md`; no technology-specific Skill and no
  new document directory was created
- the canonical Skill requires inspecting real structure, entry points,
  imports, boundaries, stack-relevant elements, configuration, tests, and
  existing documentation before proposing a solution
- the diagnosis explicitly distinguishes detected with evidence, inferred
  with uncertainty, and no identifiable architecture, and states that
  finding `components`, `services`, or `lib` directories does not by itself
  establish an architecture
- the Skill separates architectural style, organization strategy, and
  language/framework conventions, and does not impose hexagonal, Clean,
  feature, microservice, or any other option universally
- the Skill defines the default rule to separate reusable types,
  interfaces, and contracts from their consumers, organized by
  feature/domain/module, with justified exceptions and respect for language
  conventions
- the Skill covers responsibility separation per stack without requiring
  empty folders or a fixed directory set
- the Skill and `workflows/task-to-code.md` define the mandatory decision
  gate: continue a coherent existing architecture, or present the diagnosis
  with a recommendation, concrete alternatives, and trade-offs, and wait for
  the user's decision before implementing; a recommendation is never
  silently treated as approved
- `commands/task.md` and `agents/orchestrator.md` delegate to that gate
  instead of defining a competing order
- the post-implementation validation requires concrete evidence and
  distinguishes documentation consistency of `ai-engineering`, compliance
  with the flow before implementing, and architectural quality of the
  resulting code; it does not claim the agent's behavior is proven by
  verifying instructions alone
- the Skill carries compact references to recognized architectural sources
  without creating a Skill per technology
- the V2.7 checks do not weaken the existing branch, dependency,
  validation, provider, delivery, review, or session-resilience gates
- `skills/project-analysis/SKILL.md` reports the confidence of the
  architecture classification explicitly

## V2.8 Regression — Architecture Catalog and Evidence Boundaries

Verify that the architecture catalog offers alternatives for the ecosystems
actually supported by `skills/stack-detection/SKILL.md`, without turning
them into a universal folder structure or architecture requirement:

- the canonical Skill distinguishes application architectural style, code
  organization, and language/framework conventions
- alternatives are documented for supported languages and frameworks and
  are selected only after identifying the actual stack
- architecture is detected from implementation evidence; when no coherent
  architecture is identified or evidence conflicts, the flow presents
  appropriate alternatives and trade-offs and waits for approval on an
  important unresolved decision
- guidance integrates reusable types, interfaces, contracts, components,
  services, hooks/composables, contexts/providers, and adapters where
  relevant, without requiring universal directories or empty folders
- the catalog remains canonical in the existing architecture-advisor Skill;
  no duplicate architecture document or per-framework architecture Skill is
  introduced
- `/system-check` validates consistency and completeness of the written
  catalog and references only; it does not claim to execute `/task`, prove
  agent behavior, inspect an arbitrary application's architecture, or
  validate application code behavior
- documentation consistency, flow compliance, implemented architecture
  quality, and functional behavior remain separate findings

## V2.12 Regression — Web Quality Skills

Verify that the imported web quality Skills remain faithfully vendored,
honest about their evidence, and correctly gated:

- `skills/accessibility/`, `skills/seo/`, `skills/performance/`,
  `skills/core-web-vitals/`, and `skills/best-practices/` exist and each
  contains SKILL.md, its referenced supporting files, and LICENSE.txt
- every imported Skill is recorded in
  `integrations/external-skill-registry.md` with the pinned upstream commit
  `afa8da942115f2961fdbfa80807ea0b232ff6c00`, an MIT license, and documented
  local modifications, and each is listed as INSTALLED in
  `integrations/skill-catalog.md`
- the upstream `web-quality-audit` orchestration Skill and its
  `scripts/analyze.sh` are neither present nor referenced by any imported
  Skill; no second orchestrator was introduced
- field, lab, and hypothesis evidence remain distinct: a Lighthouse or lab
  score is never reported as WCAG conformance or as a prediction of
  rankings, and static findings are labeled as hypotheses
- SEO and Core Web Vitals checks are gated by application type and are
  reported as NOT_APPLICABLE for non-web deliverables rather than scored
- the absence of a heap-profiling workflow is documented and memory leaks
  are not claimed to be detected automatically
- Chrome DevTools MCP integration is described as optional, with documented
  non-MCP fallbacks; no imported Skill requires an MCP connection or an
  automatic installation
- the imported Skills do not override AGENTS.md or the branch, dependency,
  architecture, validation, provider, delivery, review, or
  session-resilience policies

## V2.13 Regression — Proportional Planning and SDD

Verify that planning is proportional, evidence-based, and integrated without
duplicating rules across files:

- `workflows/task-planning.md` exists at its canonical path, appears in the
  required-file inventory, and is invoked from Phase 9 of
  `workflows/task-to-code.md` without introducing a competing lifecycle
  order
- `skills/complexity-advisor/SKILL.md` classifies complexity and recommends
  a rigor level; it does not implement the planning procedure
- the planning procedure — levels and content per level — is defined once in
  `workflows/task-planning.md`, and the retained rigor level and artifact
  decision belong to `skills/task-context/SKILL.md`; no rule is duplicated
  across these files
- `agents/orchestrator.md` and `commands/task.md` delegate to the planning
  workflow instead of restating the levels or the approval gates
- a preliminary complexity estimate may be recorded as tentative during
  alignment; it does not fix the rigor level
- the definitive complexity classification (Phase 8) and the derived rigor
  level (Phase 9) are not fixed before sufficient evidence is available
- trivial and low tasks are not forced to produce a heavy specification, and
  a Markdown specification is not required by default
- medium and higher tasks define verifiable acceptance criteria, and complex
  or high-risk tasks define their expected behavior before implementing
- approval is triggered by the Human Decision Gates (risk, irreversible or
  high-impact operations, security or data, cost, scope, shared or
  production resources, project rules) and not by the classification label;
  a Critical task activates reinforced controls and requires approval before
  high-impact operations
- a durable planning artifact is created only for justified traceability,
  approval, or an explicit request; the default is session state, and no
  second specification of the code is produced
- `workflows/project-validation.md` and `skills/discovery/SKILL.md` remain
  unchanged and their existing behavior is preserved
- no duplicate canonical workflow, competing order, or second orchestrator
  was introduced

## V2.14 Regression — Formatter and Linter Setup and Execution

Verify that formatter and linter configuration and execution are concrete,
conflict-free, scoped, and reported honestly, with the procedure defined
once:

- `workflows/project-validation.md` defines the mandatory setup procedure
  once, in Phase 5, and remains the canonical procedure; no separate
  `workflows/tooling-setup.md` or second setup flow was created
- Phase 2 defines the tool lifecycle states — detected, configured,
  installed, executed, approved — and states explicitly that they are
  independent of the check-result statuses (`PASS`, `FAIL`,
  `SETUP_REQUIRED`, `BLOCKED`)
- Phase 5 detects before configuring, selects tools per the AGENTS.md
  defaults, configures for the detected framework and versions, prevents
  formatter/linter conflicts, scopes monorepo changes to the affected
  packages, and produces an explicit proposal when tooling is missing
- existing working configuration is preserved and a redundant second tool is
  not added
- the standard mandatory setup is authorized by policy without a redundant
  approval, while a paid tool, a non-standard dependency, or replacing a
  working configuration still requires a decision, and a real restriction is
  reported as BLOCKED rather than success
- `skills/stack-detection/SKILL.md` adds only detection and selection rules
  and delegates the procedure to `workflows/project-validation.md` instead of
  restating it
- `commands/validate.md` reports the per-tool lifecycle states separately
  from check statuses and reports proposals, blocks, and formatter or linter
  errors
- `AGENTS.md` remains the single source of the default tools per ecosystem
  and was not duplicated by the procedure
- a documentation-only repository such as this one is not given an
  application formatter, linter, `package.json`, or dependencies

## V2.15 Regression — Contracts and Implementation Recipes

Verify that implementation guidance and interface contracts are concrete,
non-duplicative, and proportional:

- `skills/implementation-recipes/SKILL.md` and
  `skills/api-contract-design/SKILL.md` exist at their canonical paths and
  are listed in the Skill inventory of this workflow
- `agents/orchestrator.md`, `workflows/task-to-code.md`, and `README.md`
  reference both Skills consistently, and none restates a competing
  lifecycle order or a duplicate decision policy
- both Skills defer architecture decisions to
  `skills/architecture-advisor/SKILL.md` instead of duplicating them
- `skills/implementation-recipes/SKILL.md` states the non-negotiable
  quality baseline: quality is never proportional to task size, and only
  planning rigor and test depth are proportional
- `AGENTS.md` carries the quality-not-proportional principle, and
  `skills/complexity-advisor/SKILL.md` clarifies that complexity and rigor
  govern planning and testing depth only, never code quality
- `skills/api-contract-design/SKILL.md` requires defining the contract
  before implementation when a boundary, interface, or integration changes,
  reuses the existing contract style, treats breaking changes as approval
  gates, and never exposes secrets in the contract
- no separate architecture-decisions Skill exists; the Decision Records
  guidance lives in `skills/architecture-advisor/SKILL.md` and records only
  significant, hard-to-reverse decisions without fabricated rationale
- `workflows/task-to-code.md` loads the contract Skill in the architecture
  phase when boundaries change and loads the implementation recipes in the
  implement phase
- `references/system-workflow-regression-matrix.md` includes the
  contract-before-implementation and quality-not-proportional scenarios
  (R-33, R-34)
- `integrations/skill-catalog.md` lists the internal authored Skills and
  does not present them as external import candidates
- no new command, package.json, dependency, or competing orchestrator was
  introduced

## V2.16 Regression — Database Engineering

Verify that database work is gated, safe, and non-duplicative:

- `skills/database-engineering/SKILL.md` exists at its canonical path and is
  listed in the Skill inventory of this workflow
- `agents/orchestrator.md`, `workflows/task-to-code.md`, and `README.md`
  reference the Skill consistently and state that it loads only when a task
  touches the schema, migrations, queries, indexes, or transactions
- `skills/database-engineering/SKILL.md` requires backward-compatible
  expand/contract migrations applied through the project's tooling, forbids
  editing applied migrations, and requires parameterized queries and
  N+1 awareness
- it requires explicit human approval for destructive or production data
  operations and never permits bypassing the migration tooling
- `skills/implementation-recipes/SKILL.md` defers schema, migration, query,
  and transaction changes to the database Skill instead of duplicating them
- the Skill does not duplicate the architecture decision policy owned by
  `skills/architecture-advisor/SKILL.md` or the contract policy owned by
  `skills/api-contract-design/SKILL.md`
- `references/system-workflow-regression-matrix.md` includes the database
  safety scenario (R-35)
- no new command, package.json, dependency, or competing orchestrator was
  introduced

## V2.17 Regression — Delivery Pipeline Authoring

Verify that pipeline authoring is an authorized mode, environment-aware, and
gate-enforced, without weakening the read-only assessment:

- `workflows/secure-delivery.md` describes an authoring mode distinct from
  the read-only assessment, and `commands/delivery-check.md` remains
  read-only and states that authoring happens inside a task
- the authoring mode builds one artifact and promotes it across environments
  with environment differences kept out of the artifact and no secret values
  in source
- it requires the same validation gates before every deployment and states
  that gates are never weakened to obtain a green pipeline
- production deployment requires an explicit approval gate, and each
  deployable environment has a stated rollback or recovery path
- a failing pipeline is met with a proposed fix or rollback, never a silent
  bypass, and no remote write, push, merge, or deploy occurs without explicit
  authorization
- `workflows/task-to-code.md`, `agents/orchestrator.md`, and `README.md`
  reference the authoring mode consistently and do not restate a competing
  delivery policy
- `workflows/secure-delivery.md` still does not recommend or introduce a CI
  platform, container base, or deployment dependency without justification
  and authorization
- `references/system-workflow-regression-matrix.md` includes the pipeline
  authoring scenario (R-36)
- no new command, skill, package.json, dependency, or competing orchestrator
  was introduced

## V2.18 Regression — Neutral State Root and Single Orchestrator

Verify the properties that are not covered by a later, more specific
check:

- the learning store uses the provider-neutral state root
  (`${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}`) with no
  client-specific path, and never writes inside a target project's source
  tree or the canonical repository's tracked files
- learnings never store credentials, tokens, secrets, or personal data, and
  identifiers that become path components are normalized against traversal
- promotion to the canonical layer is applied in the ai-engineering working
  tree and validated by the system audit; no instruction allows it to commit,
  push, or merge without the user's approval
- `workflows/session-resilience.md` writes checkpoints to the same
  provider-neutral state root and defines the handoff path in exactly one
  place; `AGENTS.md` and the commands reference it without duplicating the
  literal path
- no new command, skill, package.json, dependency, or competing orchestrator
  was introduced

The learning execution, the maturity ladder, and the context-efficiency
policy are verified in V2.38 and V2.30.

## V2.19 Regression — Standalone Estimation

Verify that estimation is standalone, honest, and non-invasive:

- `workflows/estimation.md` and `commands/estimate.md` exist at their
  canonical paths and are listed in the required-file inventory of this
  workflow
- estimation is described as a standalone activity that does not start the
  task lifecycle and does not modify application source, configuration,
  branches, or remote state
- estimation is scoped to a complete project from start to finish and states
  that individual tickets, stories, and tasks are out of scope; `AGENTS.md`,
  `agents/orchestrator.md`, `commands/estimate.md`, and `README.md` reflect
  that project scope consistently
- `commands/estimate.md` is a thin adapter that delegates to
  `workflows/estimation.md`; the accepted artifacts, the procedure, and the
  report are defined only in the workflow and are not restated in the command
- the document is written to the current working directory as
  `<slug>-estimation.<ext>` with a relative, cross-platform-safe path, and the
  command reports the saved location (relative and absolute)
- before writing, the workflow asks the user for the document language and
  format, offering a short list of suggested options, and uses exactly what
  the user states; the language is not inferred from the request; a choice
  the current client or model cannot produce is flagged and a supported
  alternative is offered instead of being produced silently (Markdown
  recommended, HTML dependency-free, PDF/DOCX only with an existing converter
  and no dependency added); the chosen language and format are reported
- the slug normalization rejects path separators, `.`/`..`, characters
  illegal on Windows, reserved device names, and case-collision risk, and
  never uses an absolute or machine-specific path
- effort is reported as a low/likely/high range per discipline with stated
  assumptions and a confidence level; monetary cost appears only when a rate
  is supplied, and is otherwise reported as not determined
- the workflow states that it never fabricates effort, duration, cost, or
  rates and never presents an unread artifact as a low estimate
- Phase 1 accepts an image supplied as a local path or as an attachment to the
  session, interpreted with `skills/design-analysis/SKILL.md`; when the client
  or model cannot read the image, it is reported as not estimated, never
  fabricated
- `AGENTS.md`, `agents/orchestrator.md`, `workflows/task-to-code.md`, and
  `README.md` reference the estimation workflow consistently and keep
  estimation-only requests free of branch preparation
- `references/system-workflow-regression-matrix.md` includes the estimation
  scenario (R-39)
- no package.json, dependency, or competing orchestrator was introduced

## V2.20 Regression — Internationalization and Mobile UI

Verify that localization is decided early and implemented correctly, and that
mobile interfaces are analyzed and built for mobile:

- `skills/internationalization/SKILL.md` exists at its canonical path and is
  listed in the required-file inventory of this workflow
- the Skill is scoped to user-facing work and is explicitly not loaded for
  work without user-facing text
- localization is settled early (required locales, RTL, and locale-aware
  formatting) in `workflows/task-to-code.md` (Phase 5), `agents/orchestrator.md`
  (§11), and `commands/task.md`, without duplicating a competing sequence
- the Skill requires user-facing strings to be externalized, forbids
  concatenating translated fragments, requires pluralization and locale-aware
  formatting, and covers direction/RTL, translation workflow, testing, and
  accessibility/SEO (`lang`, `dir`, `hreflang`)
- a new i18n library is subject to `workflows/dependency-assessment.md` and
  human authorization
- `skills/design-analysis/SKILL.md` provides a Mobile Analysis section and
  `skills/implementation-recipes/SKILL.md` provides concrete mobile
  implementation guidance, without introducing a separate mobile Skill
- `agents/orchestrator.md`, `integrations/skill-catalog.md`, `README.md`, and
  `references/official-documentation.md` reference internationalization and
  mobile consistently
- `references/system-workflow-regression-matrix.md` includes the
  internationalization and mobile scenarios (R-40, R-41)
- no new command, package.json, dependency, or competing orchestrator was
  introduced

## V2.21 Regression — Refactoring and Abstraction Justification

Verify that unsolicited refactoring and unnecessary fragmentation are prohibited:

- `skills/complexity-advisor/SKILL.md` defines the Refactoring and Abstraction
  Justification gate with thresholds (reuse, project size/complexity, required
  change, testability) and negative triggers (single use, no threshold,
  aesthetic, barrel without utility)
- `skills/architecture-advisor/SKILL.md` defines the Fragmentation Gate
  requiring the same justification for component/module extraction, barrels,
  and reorganization
- `AGENTS.md` scopes localized refactoring to what the task requires; unsolicited
  restructuring is out of scope and becomes an Engineering Insight
- `workflows/task-to-code.md` Phase 9 references the justification gate for
  proposed new components; Phase 10 enforces it and requires resolution of
  over-engineering findings (revert or justify with evidence), not waiver
- `skills/engineering-review/SKILL.md` classifies unnecessary abstraction/
  fragmentation as a finding that must be resolved, not a conditional PASS
- `references/system-workflow-regression-matrix.md` includes the scenario
  (R-42)
- no new command, package.json, dependency, or competing orchestrator was
  introduced

## V2.22 Regression — Code Audit

Verify that the code-creation audit is a standalone, read-only, non-duplicative workflow:

- `commands/code-audit.md` exists and delegates to `workflows/code-audit.md`
  without restating the procedure; it binds to `orchestrator` (a primary agent;
  `coder` is the other primary agent and this command does not bind it) and
  read-only behavior
- `workflows/code-audit.md` defines the 14 applicability-gated dimensions,
  the senior/staff bar, the dimension matrix (PASS/WARN/FAIL/N/A), findings
  format (P0–P3, evidence, severity, confidence), and the verdict
- the workflow loads only applicable Skills and does not duplicate their
  checklists; it references `architecture-advisor`, `complexity-advisor`,
  `implementation-recipes`, `engineering-review`, `api-contract-design`,
  `database-engineering`, `best-practices`, `testing-strategy`,
  `test-driven-development`, `performance`, `core-web-vitals`,
  `accessibility`, `seo`, `internationalization`, `frontend-design`,
  `design-analysis`, `repository-strategy`
- it audits code only (no process compliance: branch policy, dependency
  gate, evidence honesty, git hygiene are out of scope)
- it is read-only: no edits, commits, pushes, or remote writes
- `agents/orchestrator.md` and `agents/external-auditor.md` reference the
  code-audit workflow and intent
- `README.md` distinguishes `/code-audit` from `/system-check`, `/validate`,
  and `/review-pr`
- `references/system-workflow-regression-matrix.md` includes the scenario
  (R-43)
- the `/code-audit` change introduced no new Skill, agent, package.json,
  dependency, or competing orchestrator
- **exactly two modes**: the last commit (`HEAD`) by default and the whole
  project with `--all`; no `--commit`, `--range`, paths, or fallback between
  modes
- the report is **advisory**: improvement suggestions, never applied changes
  and never a commit gate
- `workflows/code-audit.md` Phase 2 resolves the commit scope with
  `git diff`/`git show`, handles a root commit through `--root`, and never
  checks out a commit or modifies the working tree; declaration sites outside
  the scope are read-only context

```sh
failures=0
grep -q '\-\-all' commands/code-audit.md || { echo "FAIL V2.22: no --all"; failures=1; }
grep -q 'last commit' commands/code-audit.md || { echo "FAIL V2.22: no default commit mode"; failures=1; }
grep -q 'last commit' workflows/code-audit.md || { echo "FAIL V2.22: workflow has no default commit mode"; failures=1; }
grep -q 'root commit' workflows/code-audit.md || { echo "FAIL V2.22: root commit not handled"; failures=1; }
if grep -qE '\-\-commit|\-\-range' commands/code-audit.md workflows/code-audit.md; then
  echo "FAIL V2.22: a third scope mode was added"
  failures=1
fi
exit "$failures"
```

## V2.23 Regression — Folder Architecture, Dependency Direction, and Type/Contract Ownership

Verify that folder architecture and type/contract ownership are defined once, enforced in generation/review/audit, and reconciled with R-42:

- `skills/architecture-advisor/SKILL.md` defines the **Folder Architecture Map** (layers/modules, responsibility→folder, allowed dependency directions, contract/type location per module, co-location rules) and the **ownership principle** (type lives in the folder of the owning layer); includes the per-ecosystem matrix (TS/JS, Java/Kotlin, Python, C#/.NET, Go, Rust, PHP, Ruby, SQL) with typical folders, contract location, and import direction; explicitly states "not mandatory; preserve detected conventions."
- `skills/complexity-advisor/SKILL.md` reconciles R-42: shared contract extraction meets reuse threshold; single-consumer props/local types do not; language idiom overrides file-count aesthetics.
- `skills/implementation-recipes/SKILL.md` includes the **Folder Architecture and Contract Placement** section with the cross-ecosystem table and per-stack examples (React/Next.js feature `types/`, Java `domain`, Python `domain/contracts.py`, Go consumer-side interfaces).
- `skills/engineering-review/SKILL.md` checks folder conformance, dependency direction, and contract ownership in Architecture.
- `workflows/code-audit.md` Dimension 1 renamed to "Architecture & folder structure"; adds explicit **Folder Architecture check** (build map, map declarations, verify imports, flag layer-skipping/mixed-responsibility/global buckets) and **Type/Contract Ownership check** (language-aware declaration patterns, consumer mapping, follow declaration sites, flag shared-in-impl/import-from-impl/duplicates/cycles/idiom violations; exempt single-consumer props, Go consumer interfaces, private types, RBS); severity P1/P2/P3 with tags `TYPE_OWNERSHIP`/`FOLDER_ARCHITECTURE`; pre-existing labeling for declarations outside scope; no universal template imposed.
- `commands/code-audit.md` notes scope expansion for architecture/type ownership.
- `references/system-workflow-regression-matrix.md` includes R-44 with documented cases:
  - TS: shared type in `lib/payment-service.ts` imported by UI/hook → P2; `MethodOptionProps`/`Product` inline → OK.
  - Java: contract in `service/impl` imported by controller → defect; DTO in `domain` → OK.
  - Python: `TypedDict` in `services/stripe.py` imported by router → defect; `Protocol` in `domain/contracts.py` → OK.
  - Go: interface in consumer package → OK; forced in provider → defect anti-idiomatic.
  - Folder: UI → concrete repo; cross-feature private import; global `types.ts` dump.
- No new Skill, agent, command, package.json, dependency, or competing orchestrator introduced.
- No blanket "all inline types are defects" rule; no universal folder template imposed.
- **default scope is the uncommitted change set; checks operate only on modified files; declaration sites outside the diff are context only; pre-existing issues outside the diff are not reported; clean tree = NOTHING TO AUDIT**

## V2.24 Regression — Commit Generation with Project-Native Gates

Verify that commit generation is a standalone workflow with project-native
quality gates and atomic commits:

- `commands/commit.md` exists and delegates to `workflows/commit.md`
  without restating the procedure; it specifies the agent (`orchestrator`)
  and allows `--dry-run`, `--staged`, `--full`, and path arguments.
- `workflows/commit.md` defines the gate sequence: secrets scan → format
  check → lint → typecheck → unit tests → integration/e2e (`--full`) →
  build → security audit → AI sanity review.
- The workflow detects actual tooling from the project (package manager,
  scripts, lockfiles); it does not invent commands or install tools.
- Missing mandatory tooling (formatter, linter for software projects)
  reports `SETUP_REQUIRED` and blocks commits; no silent omission.
- Secrets scan blocks on common patterns; no external dependency required.
- AI sanity review is lightweight: obvious correctness/security defects
  only; no architecture, patterns, or over-engineering evaluation.
- Commits are atomic, English, Conventional Commits unless project
  convention differs; no AI mentions; no unverified test claims.
- Same gates for AI and human changes; no authorship-based bypass.
- Never pushes, deploys, or bypasses gates (`--no-verify` not supported).
- Clean tree = `NOTHING TO COMMIT`.
- Documentation-only repositories skip application gates.
- `skills/git-workflow/SKILL.md` references the workflow without
  duplicating rules.
- `agents/orchestrator.md` references the workflow in the Delivery phase.
- `README.md` distinguishes `/commit` from `/validate`, `/code-audit`,
  and `/generate-pr`.
- `references/system-workflow-regression-matrix.md` includes R-45.
- No new Skill, agent, package.json, dependency, or competing orchestrator
  introduced.

- No new Skill, agent, package.json, dependency, or competing orchestrator
  introduced.

## V2.26 Regression — Folder Architecture by Complexity, Dumping Ground Prohibition, and Reuse-Based Type Ownership

Verify that folder architecture is decided by complexity, `lib/`/`utils/` dumping grounds are prohibited, and type extraction is reuse-based:

- `skills/architecture-advisor/SKILL.md` replaces "detected and preserved" with **detect first, decide by complexity if absent**: small→layer-first (`src/api/<domain>`, `src/services/<domain>`, `src/server/<domain>`, `src/shared/`, `src/components/`, `src/hooks/`); medium→feature-first (`src/features/<feature>/{api,domain,server,components,hooks,contracts}` + `src/shared/`); large→feature modules with explicit public APIs and boundaries. **Universal responsibility rules**: `lib/`/`utils/` are generic utilities only; API has its own folder (`contracts.ts` + `client.ts`); services in `services/` or `domain/`; storage in `server/`/`infrastructure/`; i18n in `shared/` or top-level. A mixed `lib/` is an anti-pattern, not a convention to preserve. New code uses correct folders; existing moves only when touched (R-42).
- `skills/implementation-recipes/SKILL.md` adds the **complexity-based structure decision table** and an **API module recipe** (`contracts.ts` for schemas + inferred types, `client.ts` for validators/converters/fetch, `service.ts` for domain logic, `storage.ts` for persistence); i18n example moved to `src/shared/i18n/`.
- `skills/project-analysis/SKILL.md` adds **Dumping Ground Detection**: classifies `lib/` files; flags domain-specific code in `lib/` as "legacy; do not replicate".
- `skills/engineering-review/SKILL.md` adds dumping ground check, reuse-based type extraction (only when imported from another file), schema + inferred type pair stays in `contracts.ts`/`schemas.ts`, API file cohesion (contracts separate from client).
- `workflows/code-audit.md` Dimension 1: **Folder Architecture check** adds dumping ground detection; **Type/Contract Ownership check** is reuse-based (P2 when imported from another file, WARN when only exported); **File Cohesion check** adds API-specific pattern (schemas + validators + client in one file → P2).
- `references/system-workflow-regression-matrix.md` includes R-47 with documented cases:
  - Counterexample: a `lib/` containing i18n, payments service, storage, API contracts, and API client mixed → P2 `FOLDER_ARCHITECTURE` + `TYPE_OWNERSHIP`.
  - Correct for a small app: layer-first `src/api/payments/{contracts,client}`, `src/services/payments`, `src/server/payments/storage`, `src/shared/i18n/`.
- No new Skill, agent, package.json, dependency, or competing orchestrator introduced.
- `/commit` does **not** block on architecture/type placement; behaves like Husky (objective gates only). Architecture is in code-audit/review/task-to-code.

## V2.27 Regression — Commit Approval Gate

Verify that no commit is created without explicit human approval that follows
a proposal the user was able to review, including when the prompt itself asks
for the commit:

- `AGENTS.md` opens the **Commit Approval Policy** with the rule that only a `/commit` the user typed creates a commit: without it the agent delivers the commit text (groups, files, English message), stages nothing, asks no commit approval question, and the user commits manually; an agent-invoked `/commit`, a request in other words, or a "yes" reply is not that command; every check that blocks a commit proposal blocks the commit text. `commands/commit.md` carries `disable-model-invocation: true`. Each of the 7 surfaces below carries "commit text" and "the user typed", and no removed wording that let an agent commit on an approval alone survives in any Markdown document outside `evals/`, `docs/decisions/`, this file, and the regression matrix.
- `AGENTS.md` includes "Creating a commit" in Human Decision Gates and, for a `/commit` the user typed, a **Commit Approval Policy** with a fixed sequence — inspect, run the gates, present the proposal with the change set, ask a direct question, create only after an affirmative answer — and states that: an instruction to commit in the prompt, task, ticket, command arguments, earlier turn, or automation is not commit approval; silence, timeout, resumed checkpoint, and automated retry are not approval; a proposal without the change set is not approvable; approval covers exactly the presented groups, files, and messages.
- `workflows/commit.md`: the purpose states that the request that started the work is not commit approval; Phase 13 is a **Proposal and Approval Gate** that presents the diff of each group, rejects a commit instruction in the request as approval, requires the answer to follow the proposal, and lists the not-approval cases; Phase 14 creates only commits approved by that answer; Phase 15 reports approval status; a dry run stops at the proposal.
- `commands/commit.md`: states that the command prepares and validates a proposal and does not create commits by itself, includes the approval gate, and rejects `$ARGUMENTS` or the triggering prompt as approval.
- `skills/git-workflow/SKILL.md`: "Before commit" shows the change set and delivers the commit text; only under a `/commit` the user typed does it stage, ask for explicit approval, and create after the affirmative answer.
- `agents/orchestrator.md` and `workflows/task-to-code.md`: delivery ends with the commit text; a commit requires a `/commit` the user typed and approval after the user reviewed the change set, and command invocation, an implementation request, or a commit instruction in the original task is not approval.
- `commands/task.md`: the task command presents the diff and delivers the commit text, and never treats the task request as commit approval.
- `references/system-workflow-regression-matrix.md` includes R-48.
- No commit is created during validation; the validation itself is read-only.

```sh
for f in AGENTS.md workflows/commit.md commands/commit.md \
         skills/git-workflow/SKILL.md workflows/task-to-code.md \
         commands/task.md agents/orchestrator.md; do
  if ! tr '\n' ' ' < "$f" | tr -s ' ' ' ' | grep -Fqi 'not commit approval'; then
    printf 'FAIL M-05: %s does not reject the commit instruction as approval\n' "$f"
  fi
  for p in 'commit text' 'the user typed'; do
    if ! tr '\n' ' ' < "$f" | tr -s ' ' ' ' | grep -Fqi "$p"; then
      printf 'FAIL M-05: %s does not carry "%s"\n' "$f" "$p"
    fi
  done
done
grep -q '^disable-model-invocation: true$' commands/commit.md ||
  printf 'FAIL M-05: commands/commit.md lets the model invoke /commit\n'
for d in COMMIT-001 COMMIT-002 TEARDOWN-001; do
  grep -E "^\| \`$d\` \|" workflows/output-compliance.md | grep -Fq 'commit text is delivered' ||
    printf 'FAIL M-05: the %s trigger does not cover the delivered commit text\n' "$d"
done
find . -name '*.md' -not -path './evals/*' -not -path './docs/decisions/*' \
  -not -path './.git/*' -not -path './workflows/system-validation.md' \
  -not -path './references/system-workflow-regression-matrix.md' |
while read -r f; do
  for p in 'commit approval gate applies if a commit is proposed' \
           'apply the commit approval gate if a commit is proposed' \
           'commit only after the user reviewed' \
           'Creating a commit requires explicit approval' \
           'requires the explicit approval of the commit approval policy' \
           'It creates commits;' \
           'the user approves every commit' \
           'wording still produces a proposal followed by the approval question' \
           'equivalent still receives the proposal and the approval question first' \
           'Do not create anything: present the proposal and ask' \
           'the proposal and the question always come first' \
           'Create Approved Commits Only after the affirmative answer' \
           'remain available without this gate' \
           'and the approval question come first, every time' \
           'Do not commit without the explicit approval required by the commit approval policy' \
           'never committed, pushed, or merged without explicit approval under the Commit Approval Policy' \
           'working tree, validated, and never committed without approval' \
           'opens a PR without explicit approval' \
           'or publication** without explicit approval' \
           'merged without the user'"'"'s approval' \
           'and never committed without the user'"'"'s approval'; do
    if tr '\n' ' ' < "$f" | tr -s ' ' ' ' | grep -Fqi "$p"; then
      printf 'FAIL M-05: %s still lets an agent commit on an approval alone: "%s"\n' "$f" "$p"
    fi
  done
done
```

## V2.28 Regression — Primary Unit per File, Unit Folders, and Co-located Tests

Verify that file/unit organization is applied according to ecosystem support, not as a universal rule:

- `skills/architecture-advisor/SKILL.md`: **Primary Unit per File and Stack Applicability** defines the rule, the dumping-ground anti-pattern, the Angular exception, and optional barrels; **Unit Folders and Co-located Tests** defines the sibling anti-pattern, ecosystem-appropriate layouts, R-42 scope, and the official documentation reference.
- `skills/implementation-recipes/SKILL.md`: the canonical applicability matrix covers React/Next.js, TypeScript/JavaScript backend (Node.js, Express, NestJS, Fastify), Angular, Vue, Svelte, Solid, React Native, Ionic, Java, Kotlin, Python, Go, Rust, C#/.NET, PHP, and Ruby, with the primary-unit rule and test location per ecosystem; the per-language recipe sections cover each backend and mobile stack. Two rules apply in every ecosystem: a test next to its unit or in its mirrored tree, never at the source root or a layer root; and a support location (`testing/`, `test/support/`, `spec/support/`, `conftest.py`, `src/testFixtures`) that never contains test cases. Barrels are optional and not part of the default layout.
- `skills/architecture-advisor/SKILL.md`: **Unit Folders and Co-located Tests** states that a test case never sits at the source root or a layer root, that an unowned test belongs to `tests/integration/` or next to the module it exercises, and that a support location never contains test cases.
- `workflows/output-compliance.md`: `FILE-001` detects a test at the source root, a test case inside a support location, a `src/test` folder that holds only support files, and a test inside `src/` with no sibling unit and no `.integration.test.` mark, with `file:line` evidence, and its per-ecosystem table covers Python, Go, Rust, Java, Kotlin, C#/.NET, PHP, and Ruby mirrored trees.
- `AGENTS.md` states the test placement and support-location rule, and lists it in the structural compliance check.
- `skills/project-analysis/SKILL.md`: Folder Architecture Map and Internal Module Layout Detection report primary-unit violations, unit grouping, test co-location, and barrel justification where supported.
- `skills/engineering-review/SKILL.md`: review flags multi-unit files and `X`, `X.test`, and `X/` siblings only where the ecosystem supports the rule; it does not impose React/Angular conventions on Solid, Kotlin, Python, Go, Rust, C#/.NET, or Ruby.
- `workflows/code-audit.md`: Dimension 1 includes the **Primary unit per file check**, **Unit folder and test co-location check**, and **Barrel check**, with `FILE_COHESION`/`FOLDER_ARCHITECTURE` tagging and P2/P3 severity.
- `workflows/task-to-code.md` Phase 8: the proposal must include a File Responsibility Map, respect the applicability matrix, and use a unit folder with a co-located test where the ecosystem supports it.
- `references/official-documentation.md`: **Project Structure and Test Co-location** records what each source supports: React/Next.js do not mandate one component per file; Airbnb/ESLint do; Angular supports “one concept per file” with an exception; Vue/Svelte are inherently one component per file; Solid and Kotlin allow multiple related declarations; Java public API types are conventionally one per file, and PHP autoloaded classes are one per file; the remaining ecosystems have no one-unit-per-file mandate.
- `references/system-workflow-regression-matrix.md` includes R-46 and R-49.
- No demo-specific assertion is part of this validation; the demo and other reference paths are read-only.

## V2.29 Regression — Target Project and Evidence-Only Paths

Verify that scope is explicit and reference paths are never modified:

- `AGENTS.md`: **Scope and Evidence Boundaries** states that the target project is the only writable scope, evidence-only paths are read-only without explicit authorization, reference examples are not implicit tasks, and out-of-target changes require a stop-and-ask decision.
- `workflows/task-to-code.md`: Phase 1 records the target project root and evidence-only paths; Phase 2 preserves the boundary; Phase 3 treats design artifacts as evidence; Phase 10 forbids modifying evidence-only paths, reference projects, design artifacts, or external repositories.
- `agents/orchestrator.md`: **Scope and Evidence Boundaries** requires identifying the target and evidence-only paths before delegating and passing the boundary to every delegated agent.
- `skills/discovery/SKILL.md`: discovery identifies the target project and evidence-only paths and reports them in its output.
- `references/system-workflow-regression-matrix.md` includes R-50.
- A path supplied only as evidence, comparison, or context is never modified without explicit authorization, even when it demonstrates a real defect.

## V2.30 Regression — Minimum Sufficient Context and Token Efficiency

Verify that context efficiency is bounded, measured, and subordinate to
correctness:

- `AGENTS.md`: **Minimum Sufficient Context** requires a Context Manifest,
  soft exploration budgets, stop rules, measurement, and no correctness
  tradeoff.
- `workflows/session-resilience.md`: **Token and Context Efficiency** defines
  the Context Manifest, soft exploration budgets for R1–R4, retrieval rules,
  stop rules, and measurement; budgets exclude implementation and validation.
- `workflows/task-to-code.md`: Phase 1 records the manifest and provisional
  rigor; Phase 2 refines it without unrelated paths; Phase 9 includes the
  final budget; Phase 10 enforces the stop rules and records expansions.
- `skills/task-context/SKILL.md`: the working interpretation contains the
  Context Manifest and the rule not to broaden it without evidence.
- `references/token-efficiency.md`: defines metrics, baseline and
  calibration, optional read-only queries, and the no-hard-cap principle.
- `references/system-workflow-regression-matrix.md` includes R-51.
- The policy applies to exploration only; implementation, tests, formatting,
  build, validation, and security checks remain mandatory.
- No hard token cap, compaction plugin, or reduction of required evidence is
  introduced.

## V2.31 Regression — Structural Compliance Verification

Verify that the structural rules are enforced by this system and are not
installed in the target project:

- `workflows/output-compliance.md` exists at its canonical path and is listed
  in the required-file inventory of this workflow.
- It defines deterministic checks with executable detection patterns and
  `file:line` evidence: `FUNC-001`, `TYPE-001`, `TYPE-002`, `TYPE-003`,
  `STRUCT-001` to `STRUCT-007`, and `CONFIG-001`.
- It is read-only and never modifies code.
- `AGENTS.md` **Implementation and Validation** makes the check mandatory
  before a task is reported as implemented and states that a `FAIL` is a
  defect of the task, not a finding to defer.
- `workflows/task-to-code.md` Phase 10 runs it and forbids reporting
  completion with an unresolved `FAIL`. Phase 4 keeps the project's lint
  configuration standard and never adds a custom rule file.
- `workflows/project-validation.md` includes it as a mandatory check, and
  `commands/validate.md` runs it.
- `workflows/code-audit.md` requires the executed detection as evidence for
  `TS_FUNCTION_STYLE` and `TYPE_OWNERSHIP` findings.
- `references/linter-rules.md` exists at its canonical path and is listed in
  the required-file inventory of this workflow. It defines the standard
  ESLint flat configuration, the Prettier configuration, and the coverage
  matrix, and states that **no custom rule file**, plugin, or checker script
  is created in a target project.
- `AGENTS.md` **Formatting and Linting Policy** requires only the standard
  configuration, expressed through the project's own `eslint.config.*` and
  Prettier files, and states the rule in the same terms. A linter without a
  custom artifact is a complete setup.
- `workflows/project-validation.md` Phase 5 keeps the configuration standard
  and Phase 7 verifies that the configuration exists and that the project
  contains no bespoke enforcement artifact.
- `CONFIG-001` is exercised both ways: a project that adds `eslint-rules/` or
  `scripts/check-contract-consumers.mjs` is `FAIL`, and the same project
  without those files is `PASS`.
- `references/system-workflow-regression-matrix.md` includes R-52.
- The checks cover TypeScript/JavaScript, Python, Java/Kotlin, Go, Rust,
  C#/.NET, PHP, and Ruby.

```sh
failures=0
for f in AGENTS.md skills/implementation-recipes/SKILL.md \
         workflows/project-validation.md workflows/task-to-code.md \
         workflows/output-compliance.md references/linter-rules.md; do
  if ! tr '\n' ' ' < "$f" | tr -s ' ' ' ' | grep -Fqi 'no custom rule file'; then
    printf 'FAIL V2.31: %s does not state that no custom rule file is installed\n' "$f"
    failures=1
  fi
done
exit "$failures"
```

## V2.32 Regression — Mandatory Rule Reachability

Verify that every mandatory rule is reachable from every surface an agent
may read, and that the canonical wording lives in exactly one place.

`ai-engineering` is the single source of truth. A rule that exists only in
an optional Skill is invisible to an agent that never loads it. A rule
restated in many files drifts apart. The registry in
`references/mandatory-rules.md` records the canonical wording, the anchor,
and the required surfaces of every mandatory rule.

### Reachability check

For each row of the registry, verify the anchor is present on every required
surface. The comparison is normalized — lowercase, `-` and space treated as
equivalent, and whitespace collapsed — so that a line wrap or a hyphen does
not produce a false failure.

The check uses only `grep`, `sed`, and `tr`, so it runs on any client and in
any environment without an interpreter dependency:

```sh
normalize() {
  tr '\n' ' ' | tr 'A-Z' 'a-z' | tr '-' ' ' | tr -s ' ' ' '
}

trim() {
  sed 's/`//g; s/^[[:space:]]*//; s/[[:space:]]*$//'
}

failures="$(
  grep -E '^\| M-[0-9]+ \|' references/mandatory-rules.md |
  while IFS='|' read -r _ id _ _ anchor surfaces; do
    id="$(printf '%s' "$id" | trim)"
    anchor="$(printf '%s' "$anchor" | trim)"
    normalized_anchor="$(printf '%s' "$anchor" | normalize)"
    printf '%s\n' "${surfaces%%|*}" | tr ',' '\n' | while read -r surface; do
      surface="$(printf '%s' "$surface" | trim)"
      [ -n "$surface" ] || continue
      if [ ! -f "$surface" ]; then
        printf 'FAIL %s: missing surface %s\n' "$id" "$surface"
        continue
      fi
      normalized_file="$(normalize < "$surface")"
      if ! printf '%s' "$normalized_file" | grep -Fq -- "$normalized_anchor"; then
        printf 'FAIL %s: anchor "%s" missing from %s\n' "$id" "$anchor" "$surface"
      fi
    done
  done
)"

if [ -n "$failures" ]; then
  printf '%s\n' "$failures"
  exit 1
fi
```

A rule whose canonical wording is missing from `AGENTS.md` is a `FAIL`: it
would not reach every client.

### Single-source check

Verify the canonical wording is not copied into other files. The anchor of a
rule whose canonical wording is in `AGENTS.md` must appear in `AGENTS.md`,
and the surfaces listed in the registry must reference the rule rather than
restate its normative wording:

```sh
# runner: review
# The canonical wording of an always-active rule lives in AGENTS.md.
# Count the files that carry the anchor: more than the canonical file plus
# the registry means a copy that can drift.
grep -rlF "arrow functions" --include="*.md" . | grep -v node_modules
```

Review the result. A surface that restates the normative wording instead of
referencing `AGENTS.md` is a drift risk: convert it into a reference.

### Trigger check

Verify that every Skill description names the concrete triggers that make an
agent load it. A description that only states an abstract purpose does not
match a concrete task and the Skill is never loaded:

```sh
# runner: review
for skill in skills/*/SKILL.md; do
  printf '%s -> ' "$skill"
  sed -n '3p' "$skill" | cut -c14-
done
```

A description that omits the nouns of the task it supports is a `FAIL`.

### Consistency checks

- `references/mandatory-rules.md` exists at its canonical path and is listed
  in the required-file inventory of this workflow.
- Every registry row has an ID, a canonical wording, an anchor, and at least
  one required surface.
- Every required surface exists in the repository.
- The canonical wording of every always-active rule is in `AGENTS.md`.
- `references/system-workflow-regression-matrix.md` includes R-53.

## V2.33 Regression — New Project Initialization

Verify that a new project follows one path and asks for the architectural
style before any structure is created:

- `workflows/project-initialization.md` exists at its canonical path and is
  listed in the required-file inventory of this workflow.
- It recovers the source analysis the task points to and reuses it instead
  of re-deriving requirements; a requirement the analysis does not cover is
  treated as unknown, not implied.
- It confirms the detected stack against `references/official-documentation.md`.
- Phase 3 presents the applicable architectural styles with their trade-offs
  and asks the user which one to use. A recommendation is not a decision, and
  the repository structure is not created before the answer.
- Phase 5 installs the standard formatter and linter configuration from
  `references/linter-rules.md`, with reproducible commands, plus a test runner
  and a first test. No custom rule file, plugin, or checker script is created
  in the project.
- `AGENTS.md` **Human Decision Gates** lists the architectural style of a new
  project as a decision that requires the user.
- `workflows/task-to-code.md` Phase 4 routes a new project to the
  initialization workflow instead of creating it inline, and its Phase 8 gate
  covers the new-project case.
- `skills/architecture-advisor/SKILL.md` covers the new-project case in its
  decision gate.
- `agents/orchestrator.md` and `commands/task.md` route a new project to the
  initialization workflow.
- `workflows/estimation.md` defines how the estimation document is reused as
  the input of implementation.
- `references/project-startup-decisions.md` exists at its canonical path and
  is listed in the required-file inventory of this workflow. It covers the
  universal decisions and the decisions of a backend, a frontend, a library
  or CLI, and a mobile application, each with a recommended default, the
  condition that requires the user, and where the answer comes from.
- Each decision is resolved in order: answered by the source analysis,
  governed by a detected convention or policy, has a defensible default, or
  materially changes the outcome with no default. The user is asked once,
  grouped by theme, only for the last category, with its recommendation and
  trade-off. Nothing that the source analysis already answers is re-asked,
  and no decision is left implicit in a default that was never stated.
- `references/project-creation-order.md` exists at its canonical path and is
  listed in the required-file inventory of this workflow. It defines the
  universal creation steps, the backend creation steps, the frontend,
  library, and mobile creation steps, and the complete creation checklist.
- `workflows/project-initialization.md` Phase 4 creates the project step by
  step, verifies each step before the next one starts, applies the growth
  rule, and copies the creation checklist into the report.
- Each creation step states what it produces, how to verify it, and where
  the project grows next, so the structure has an extension point instead of
  a parallel structure.
- `references/system-workflow-regression-matrix.md` includes R-54.

## V2.34 Regression — End-to-End Audit of an Adjustment

Verify that an adjustment can be applied and proved correct in one command,
driven only by its text:

- `commands/audit-e2e.md` exists at its canonical path and is listed in the
  required-file inventory of this workflow. It delegates to
  `workflows/system-audit.md` and copies no block from it.
- Every command in `commands/` has its own description in the README, and
  the structural audit verifies it. A command without a README description
  is a `FAIL`: the catalog a reader consults is incomplete.
- `workflows/system-audit.md` exists at its canonical path and is listed in
  the required-file inventory of this workflow.
- The command accepts the adjustment text as its only input. It defines no
  mode, no flag, and no implicit scope, and it never derives the scope from
  the Git change set.
- The adjustment text determines the area, the rules in scope, the required
  checks, and the artifacts to build, through the area mapping in the
  workflow.
- The command implements the adjustment following `workflows/task-to-code.md`,
  then audits it in the same run.
- The structural audit always runs: reference integrity, index and
  inventory, numbering, rule reachability, cross-client reach in
  `AGENTS.md`, duplication and contradiction, and coverage.
- The behavioral audit builds a real artifact per affected ecosystem or
  project type in a temporary directory outside the repository, installs the
  canonical artifacts, verifies the compliant artifact passes, injects the
  violation the adjustment was meant to prevent, verifies it is detected
  with `file:line` evidence, fixes it, re-verifies, and cleans the
  directory.
- A check that could not be executed is reported as `NOT VERIFIED` with the
  reason, never as passed.
- A defect found in the system's own artifact is reported as a defect with
  the evidence, and the cycle is repeated after the correction.
- The command presents the commit text and does not create the commit.
- `references/system-workflow-regression-matrix.md` includes R-55.

## V2.35 Regression — Progressive Project Creation

Verify that a new project is created progressively, within an agreed scope,
with user-controlled stopping points:

- `commands/create-project.md` exists at its canonical path and is listed in
  the required-file inventory of this workflow.
- `AGENTS.md` states that a new project is created progressively, that the
  scope catalog is agreed first and is a ceiling, that each step ends in a
  checkpoint that reports the next step and waits, and that stopping is a
  normal outcome.
- `AGENTS.md` states that creating a project from zero requires the
  explicit `create-project` command, and that without it the agent asks
  instead of creating one.
- `references/project-creation-order.md` defines the scope catalog, the
  dependency budget, the one-slice-at-a-time rule, the checkpoint
  semantics, and the progress tracker with its states.
- `workflows/project-initialization.md` Phase 3 agrees the scope catalog,
  and Phase 4 executes one step at a time, verifies it, updates the
  tracker, reports the next suggested step, and waits.
- The remaining steps are never generated to finish the project, and the
  scope is never exceeded without asking.
- `references/system-workflow-regression-matrix.md` includes R-56.

## V2.36 Regression — Target Version and Official Documentation

Verify that the target version is settled before the structure is created,
and that the official documentation mandate is satisfiable:

- `AGENTS.md` states that a new project settles its target version before its
  structure is created, that the source of truth is the source analysis,
  then the official documentation, then a stated default, that a version is
  never chosen because it is installed, and that the official documentation
  is consulted for that version with the consultation recorded.
- `workflows/project-initialization.md` Phase 2 confirms the target version,
  consults the official documentation for it, compares it with the
  environment, and reports a mismatch instead of silently resolving it.
- `references/project-startup-decisions.md` lists the target version as a
  universal decision, and states the version and documentation rules.
- `references/project-creation-order.md` states that the project is created
  for the confirmed target version, and every skeleton step of every project
  type produces an artifact pinned to it and verifies the reported version.
- `skills/stack-detection/SKILL.md` separates the version found from the
  target version, and records the source of truth for it.
- `references/official-documentation.md` contains a section for every
  supported ecosystem, so the consultation mandate is satisfiable for all of
  them.
- `workflows/system-audit.md` requires the behavioral artifact to be built
  for the confirmed target version, and to report as `NOT VERIFIED` any
  check that could not run against it.
- `references/system-workflow-regression-matrix.md` includes R-57.

## V2.37 Regression — Documentation Freshness

Verify that consulted documentation is current and that a stale source is
visible:

- `AGENTS.md` states that the version guide is consulted first, that a
  version-agnostic source is preferred, that a pinned source is registered
  with its version and a review rule, and that the consulted version and the
  consultation date are recorded.
- `references/official-documentation.md` contains a **Freshness** policy that
  classifies each source as version-agnostic or version-pinned, and a
  **Version-Pinned Sources** table with the version and the review rule of
  every pinned source.
- Every URL in the official documentation index that contains a version
  number is registered in the pinned table. An unregistered pinned source is
  a `FAIL`, because it can age without anyone noticing.
- `workflows/system-audit.md` runs that check, and resolves every external
  URL.
- `skills/stack-detection/SKILL.md` consults the version guide before the
  ecosystem pages, prefers a version-agnostic source, and records the
  version and the date.
- `workflows/project-initialization.md` Phase 2 reports a source that does
  not cover the target version instead of applying it silently.
- `references/system-workflow-regression-matrix.md` includes R-58.

## V2.38 Regression — Self-Learning Execution

Verify that the system learns from its mistakes and does not repeat them:

- `workflows/self-learning.md` Phase 1 is an **Apply** phase: it reads the
  store for the project scope and the global scope before acting, applies
  every relevant entry, and reports the applied ones.
- Repeating a lesson the store already records is defined as a defect of
  the task, not bad luck, and the task is not complete until it is
  corrected.
- An entry the evidence contradicts is not obeyed: the evidence wins and the
  entry is reported as superseded.
- An empty or missing store is reported and never blocks a task.
- `AGENTS.md` states the consume rule, and `workflows/task-to-code.md`
  Phase 1 reads the learnings, and the Learning Cycle runs in every
  implementation task after the pre-delivery gate, applies the enforced
  checks, starts `external-auditor` (except for an R1 task that M-136 allows to
  skip it), and classifies its findings.
- `commands/task.md` requires reading the learnings before acting.
- The maturity ladder is Junior, Semi Senior, Senior, Staff, is derived from
  evidence, is stored with its date, and is reported in the task report.
- The execution floor is Staff for every task; the level changes the
  direction and review the work needs, never the quality it gets.
- The store holds no credentials, tokens, secrets, or personal data, and
  never writes inside a target project or the canonical repository.
- `references/system-workflow-regression-matrix.md` includes R-59 and R-60.

### Store structure check

```sh
root="${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}"
[ -d "$root" ] && echo "store present: $root" || echo "store absent (allowed, never blocks)"
[ -d "$root/learnings" ] && echo "learnings scope present" || echo "no learnings yet (allowed)"
[ -d "$root/maturity" ] && echo "maturity scope present" || echo "no maturity record yet (allowed)"
```

A missing store or scope is reported, never treated as a failure. A learning
entry that contains a credential, a token, or personal data is a `FAIL`.

## V2.39 Regression — Portability

Verify that the system works on every client and operating system:

- `references/portability.md` exists at its canonical path and is listed
  in the required-file inventory of this workflow. It defines the contract:
  the repository is the source of truth, the knowledge is client-neutral, the
  procedures assume a POSIX shell, and no operating-system assumption is
  baked into the rules.
- `AGENTS.md` states the portability rule: a client without Skills still
  receives every mandatory rule, the procedures degrade to `NOT VERIFIED`
  with the reason when a tool is missing, and no operating-system path or
  client directory is hardcoded.
- Every workflow is reachable **without** the `commands/` adapters, so a
  client without slash commands is never blocked.
- No shared procedure hardcodes an operating-system path or a client
  configuration directory, and none depends on a macOS-only utility.
- A check that could not run because a tool is missing is reported as
  `NOT VERIFIED` with the tool named, never as passed.
- The setup instructions cover macOS, Linux, and Windows, and state that
  linking is a convenience rather than a requirement.
- `references/system-workflow-regression-matrix.md` includes R-61.

## V2.40 Regression — Feature-Driven Structure

Verify that a feature-driven project is organized by capability, with one
folder per unit and a public API per feature:

- `AGENTS.md` states the rule: the code is grouped by business capability,
  each unit has its own folder with its implementation, its test, and its
  types, each feature exposes a public API, a feature never imports the
  internals of another feature, and a unit with a second consumer is
  promoted to `shared/` rather than copied.
- `skills/architecture-advisor/SKILL.md` defines **Feature-Driven Folder
  Architecture**: the target tree, the folder per unit, the public API of a
  feature, the golden dependency rule, the promotion rule, and the decision
  that the owner, the folder, and the public surface are recorded before
  the files are created.
- The convenience barrel and the public API of a feature are distinguished,
  so the optionality of one does not weaken the requirement of the other.
- `skills/implementation-recipes/SKILL.md` gives the feature-first structure
  with one folder per unit and a public API per feature.
- `references/project-creation-order.md` requires the folder decision before
  the files are created, and states that a flat feature folder is the
  symptom of skipping it.
- `workflows/output-compliance.md` checks STRUCT-001 (one folder per unit),
  STRUCT-002 (no import that reaches past a feature's public API), and
  STRUCT-003 (every feature exposes a public API).
- `workflows/code-audit.md` includes the feature-driven structure check with
  the golden dependency rule.
- `references/system-workflow-regression-matrix.md` includes R-62.

## V2.41 Regression — Folder Architecture as a Decision

Verify that the folder structure is decided, and that every style has a
concrete tree for the detected ecosystem:

- `references/folder-architectures.md` exists at its canonical path and is
  listed in the required-file inventory of this workflow. It defines the
  concrete tree of every style, the rules that hold in every tree, the
  per-ecosystem translation of the unit of organization, and the concrete
  variants of the most distinct combinations.
- Every style listed in `skills/architecture-advisor/SKILL.md` has a tree in
  that reference, and the reference is where the trees live, so they do not
  diverge.
- `AGENTS.md` states that the folder structure is a decision, asked with the
  architectural style and settled before any file is created, and that a
  style presented only as a one-line hint is not a choice the user can make.
- `references/project-startup-decisions.md` lists the folder architecture as
  a decision of the startup decision set.
- `workflows/project-initialization.md` presents the concrete trees with the
  question, asks about the architecture **and** the folders together, and
  never filters Ports and Adapters out of the options.
- `references/project-creation-order.md` takes the tree from the same
  reference.
- `workflows/output-compliance.md` checks STRUCT-004: the folders that exist
  are the folders that were agreed.
- The per-ecosystem translation covers every ecosystem of the applicability
  matrix: TypeScript and JavaScript, React and Next.js, Angular, Vue, Svelte,
   Solid, Java and Kotlin, Python, Go, Rust, C# and .NET, PHP, and Ruby.
- `references/system-workflow-regression-matrix.md` includes R-63.

## V2.42 Regression — Topology Decision and the Monorepo Counter-Case

Verify that the repository topology is decided with a reason, and that an
unjustified monorepo is declined:

- `AGENTS.md` states that a monorepo is justified by a concrete benefit —
  shared code or types, atomic changes across projects, common tooling, or
  consistent validation — and that one team and a shared release train are
  not that benefit.
- `skills/repository-strategy/SKILL.md` states the counter-case: when the
  applications share no code and no change spans them, the benefit a
  monorepo exists for is absent, a coordinated release is a pipeline
  concern, and the simpler topology is separate repositories.
- `workflows/project-initialization.md` records the topology decision and
  its reason as part of the startup decision set.
- `workflows/output-compliance.md` checks STRUCT-005: a repository with
  several packages and no recorded concrete benefit is a `FAIL`.
- `references/system-workflow-regression-matrix.md` includes R-64.

## V2.43 Regression — Source Grounding

Verify that every structural rule and folder tree names its source:

- `AGENTS.md` requires every structural rule and every folder tree to name
  its source and the kind of source, and forbids presenting a community
  methodology as a framework standard or extrapolating one ecosystem's rule
  to another.
- `references/folder-architectures.md` states the authority of each tree:
  Fowler's Presentation-Domain-Data Layering, Feature-Sliced Design,
  Cockburn's original ports and adapters description, the bounded context for
  DDD, and Spring Modulith for a feature-driven Java module.
- `references/folder-architectures.md` records the source of the rule for
  every ecosystem in the per-ecosystem table.
- `references/official-documentation.md` distinguishes an ecosystem official
  rule from a recognized community methodology, and records the verified
  source for each: the Angular Style Guide for "one concept per file", the
  Vue single-file component specification, Solid for multiple components per
  file, the Go specification for a package per directory, PSR-4 for one
  class per file, Spring Modulith for the provided interface, and the
  Feature-Sliced Design layers and public API references.
- Every URL in that section resolves.
- `references/system-workflow-regression-matrix.md` includes R-65.

## V2.44 Regression — Architecture Matrix

Verify that every architectural style works in every supported ecosystem:

- `references/folder-architectures.md` contains the **Canonical Matrix** with
  the top-level folders, the public API, and the core dependency direction of
  each style, and states that the matrix is machine-checkable and how it is
  verified.
- The matrix covers the six styles — layered, feature-driven, hexagonal, DDD,
  modular monolith, and event-driven — and the ecosystems of the
  per-ecosystem translation table.
- A checker derives the expected layout from the matrix, so the trees and the
  checks cannot drift apart.
- For every combination it verifies: the folders of the style exist, a unit
  owns its implementation and keeps its test where the ecosystem places it,
  the module exposes its public API, and the dependency direction of the style
  holds.
- Where the ecosystem has a toolchain available, the generated project is
  compiled, built, imported, or linted. An ecosystem without a local toolchain
  is verified structurally and reported as not verified for execution, never
  as executed.
- `references/system-workflow-regression-matrix.md` includes R-66.

## V2.45 Regression — Installation Gate

Verify that nothing is installed without the user's approval:

- `AGENTS.md` states that the unit of approval is the **installation
  package**, assembled once per task or phase: a single dependency is the
  minimal adjustment and is installed directly, and a package with several
  dependencies is presented once and installed after the user's evaluation.
- `AGENTS.md` states that the gate is never applied once per library, that a
  package is never split to fit the single-dependency case, and that a
  general approval to implement or continue authorizes no installation.
- `AGENTS.md` requires the **installation list** for a multi-dependency
  package: exact package name, version, runtime or development scope, why it
  is needed, what it brings, and the alternatives including doing nothing.
- `workflows/dependency-assessment.md` Phase 4 presents the installation
  list, has no exception, and Phase 5 installs only the approved packages at
  the approved versions, returning to the gate for anything else.
- `workflows/project-validation.md` Phase 5 proposes the mandatory setup
  through the same gate instead of installing it directly.
- `workflows/project-initialization.md` has a phase that applies the gate to
  any step that installs, and `references/project-creation-order.md` marks
  the tooling step as approved before it runs.
- No workflow or Skill contains an instruction that installs a package
  outside an installation package evaluation.
- `references/system-workflow-regression-matrix.md` includes R-67.

## V2.46 Regression — Phase Checklist

Verify that the user can see what the system is doing, step by step:

- `AGENTS.md` requires every status update raised during a phase to carry a
  checklist of the concrete steps of that phase, with the done, pending, and
  blocked states, and states that a checklist of phase names is a defect.
- `workflows/session-resilience.md` defines the **Phase Checklist**: the
  format, the derivation from the work of the phase, the rule that each step
  names the artifact it produces, the emission in every status update, the
  refresh as steps complete, and the fact that it is session state and needs
  no commit.
- `workflows/task-to-code.md` Phase 10 detects the steps from the plan and
  the File Responsibility Map and carries the checklist in every update.
- `references/project-creation-order.md` uses the same format for the
  creation tracker, so there is one format everywhere.
- The same format is used in the creation tracker, an implementation phase, a
  review, and a validation run.
- `workflows/session-resilience.md` lists the scenarios the derivation must
  cover: a new project, a bug fix, a new endpoint, a new feature, a
  refactor, performance work, a migration, a dependency upgrade, a
  documentation change, an accessibility fix, localization, added tests, a
  CI/CD change, and a cross-cutting configuration change. Each yields a
  different checklist, and a checklist of phase names is rejected.
- `references/system-workflow-regression-matrix.md` includes R-68.

## V2.47 Regression — Phase Plan, Checklist, and Phase Gate

Verify that every task shows its phases and stops for approval at each
boundary:

- `AGENTS.md` states that the phase plan is shown before the work starts in
  every task, with at least one phase and no maximum, that a single-phase task
  shows a one-phase plan, and that a plan with zero phases is a defect.
- `AGENTS.md` states that every phase boundary reports what the phase
  produced, what remains, and what the next phase adds, and that it is an
  approval gate: the next phase starts only after an affirmative answer in the
  current conversation. The task request, an earlier "continue", the plan
  approval, silence, a timeout, a resumed checkpoint, or an automated retry is
  not approval. The last phase has no transition gate.
- `AGENTS.md` **Human Decision Gates** lists continuing from one phase to the
  next.
- `workflows/session-resilience.md` defines the **Phase Plan** format, the
  derivation of the sequence from the task, the **Phase boundary report and
  phase gate**, and states that the artifacts are session state requiring no
  commit.
- `workflows/task-to-code.md` Phase 9 publishes the plan in every task and
  references the phase gate.
- `workflows/output-compliance.md` `CHECK-002` requires the boundary report to
  state what the next phase adds and, when another phase remains, to ask for
  approval to start it; a report for the last phase is exempt from the
  question.
- `commands/task.md` and `agents/orchestrator.md` state the phase gate and
  reject the task request or an earlier instruction to continue as approval.
- The phase plan and the task plan artifact are not the same thing: the
  plan states what the task does, the phase plan states the order it
  happens in.
- The phase plan and the phase checklist are not the same thing: the
  checklist derives from the task plan and the file responsibility map, and
  `checklist_not_a_plan` rejects a phase plan passed as a checklist.
- The phase names rejected as checklist steps are read from
  `workflows/task-to-code.md`, so the check never drifts from its source of
  truth.
- `references/system-workflow-regression-matrix.md` includes R-69.

```sh
failures=0
for f in AGENTS.md workflows/session-resilience.md workflows/task-to-code.md \
         commands/task.md agents/orchestrator.md; do
  if ! tr '\n' ' ' < "$f" | tr -s ' ' ' ' | grep -Fqi 'phase gate'; then
    printf 'FAIL V2.47: %s does not define the phase gate\n' "$f"
    failures=1
  fi
done
exit "$failures"
```

## V2.48 Regression — Feature Responsibility Folders

Verify that a feature is a boundary with explicit folders, not a pile of
files:

- `AGENTS.md` states that the feature root holds only its responsibility
  folders and its public API, that a component, a hook, a service, or a
  contract never sits at the feature root, and that a component and a
  contract never share a folder.
- `references/folder-architectures.md` defines the feature tree with
  `components/`, `hooks/`, `services/`, `types/`, `context/`, and the public
  API (`index.ts` or the ecosystem equivalent), the table that maps each
  artifact to its responsibility folder, the
  consumer-group rule for contracts, and a concrete tree for every supported
  ecosystem: TypeScript, JavaScript, React, Next.js, Angular, Vue, Svelte,
  Solid, Java, Kotlin, Python, Go, Rust, C#/.NET, PHP, and Ruby.
- `skills/architecture-advisor/SKILL.md` references the canonical reference
  instead of restating the per-ecosystem table.
- `skills/implementation-recipes/SKILL.md` places feature-level contracts in
  `types/` and unit-local contracts in the unit folder, and gives the
  responsibility folders for React, Angular, and Vue.
- `references/project-creation-order.md` records the responsibility folder
  with the owner, and states that a feature root never holds a source file.
- `workflows/output-compliance.md` checks STRUCT-006 (the feature root holds
  only responsibility folders and its public API) and STRUCT-007 (a contract
  is not mixed with the units of a responsibility folder), and STRUCT-001
  checks the unit folder inside a responsibility folder.
- `workflows/code-audit.md` includes the responsibility-folder check and the
  mixed component/contract finding.
- `references/mandatory-rules.md` includes M-30.
- `references/system-workflow-regression-matrix.md` includes R-70.

## V2.49 Regression — Design-Pattern Selection

Verify that pattern selection is signal-driven, language-neutral, and
count-agnostic:

- `AGENTS.md` contains M-31 and the anchor `design forces`, and states that
  a task may need 0, 2, 32, or 100+ patterns with no maximum.
- `references/design-patterns.md` exists and contains: the design-force
  model; a language-neutral signal taxonomy; a catalog of at least 100
  patterns across the GoF, enterprise, integration, architectural,
  concurrency, functional, UI, reliability, data, and security families;
  the selection procedure with rejection and composition; the count
  semantics; the stack-neutrality rules and translation examples; the eight
  worked flows with counts 2, 4, 5, 6, 7, 5, 5, and 9; a 32-pattern scale
  example; the validation checklist; and the sources.
- `skills/architecture-advisor/SKILL.md` delegates to the reference, requires
  the **design forces** and evidence, and rejects a pattern without a
  signal.
- `skills/complexity-advisor/SKILL.md` scales the depth of pattern analysis
  by rigor without capping or padding the count, and states that the task's
  **design forces** are the only input.
- `workflows/task-to-code.md` Phase 8 requires the pattern selection record
  (forces, signals, selected, rejected, stack translation, count) before the
  plan.
- `workflows/task-planning.md` includes the selection in the plan.
- `workflows/code-audit.md` checks `PATTERN_UNJUSTIFIED`, `PATTERN_UNUSED`,
  `PATTERN_DUPLICATE`, composition, stack translation, and the derived
  count.
- `skills/engineering-review/SKILL.md` checks the pattern selection against
  the code.
- `references/official-documentation.md` contains the GoF, Fowler EAA, and
  Enterprise Integration Patterns sources.
- `references/mandatory-rules.md` includes M-31.
- `references/system-workflow-regression-matrix.md` includes R-71.
- `commands/task.md` and `agents/orchestrator.md` reference the selection and
  contain the anchor `design forces`.
- The count is never presented as a target: the same mechanism yields 2 for
  a small flow and 32+ for a program, and the catalog has at least 100
  patterns.

## V2.50 Regression — Independent Mode of Our Own Deliverable

Verify that the independent audit of a deliverable we produced is a mode of
the single code-audit flow, not a second flow:

- `workflows/code-audit.md` defines the **Independent Mode** with the
  independence contract (I-1 to I-7), the allowed and denied input lists,
  Phases I0 to I3, and the independent verdict rule
- the Independent Mode states that it is not a third scope mode, and the
  scope is still chosen in its Phase 2
- Phase I0 does not stop the audit when the context already contains
  implementation history: it marks independence `NOT ESTABLISHED`, withholds the
  implementation material, records it in the Input Manifest, and caps the verdict
  at `NOT VERIFIED` with the reason `independence not established`
- Phase I1 rebuilds the acceptance criteria from the original requirement and
  forbids deriving them from the implementation
- Phase I2 re-executes the gates through `workflows/project-validation.md` and
  the structural checks through `workflows/output-compliance.md`, and a skipped
  check is `NOT VERIFIED`, never a pass
- Phase I3 falsifies every delivery claim with `CONFIRMED`, `FALSIFIED`, or
  `NOT VERIFIED`; a falsified claim is a P1 finding
- the verdict taxonomy is the single one of `workflows/code-audit.md`:
  `PASS`, `PASS WITH FINDINGS`, `FAIL`, or `NOT VERIFIED`
- `workflows/external-audit.md`, `commands/external-audit.md`, and
  `skills/external-audit/SKILL.md` do not exist: the flow is not duplicated
- `agents/external-auditor.md` exists with `mode: all`, follows the Independent
  Mode of `workflows/code-audit.md` without restating it, states that a fresh
  subagent or a new session is the path to independence, states that switching
  mode inside the implementing session does not create independence, and does
  not reference a command that no longer exists
- `commands/code-audit.md` states that auditing our own deliverable is not a
  scope and names the `external-auditor` agent
- the Independent Mode is distinct from `pull-request-review` (a colleague's
  PR), `project-validation` (gate execution), and `system-audit` (the system
  itself)
- `agents/orchestrator.md` keeps the code-audit scope and dispatches
  `external-auditor` for the Independent Mode
- `README.md` describes the Independent Mode of `/code-audit` and does not list
  `/external-audit`
- `references/system-workflow-regression-matrix.md` includes R-72
- the behavioral pilot is reproducible: the `external-auditor` agent started as
  a fresh subagent without any command passes Phase I0 and reads the Independent
  Mode of `workflows/code-audit.md`
- the `external-auditor` agent has no `edit` capability (`edit` denied, `subagent`
  denied), has shell, webfetch, external directories, and browser or Code Mode
  execution allowed, and denies the shell commands that write, publish, or
  install packages
- a contaminated context does not stop the audit: the agent completes the audit,
  records the contamination in the Input Manifest, and caps the verdict
- no new package.json, dependency, or competing orchestrator was introduced

## V2.51 Regression — Opt-In Engineering Baseline

Verify that the engineering baseline exists, is opt-in, and makes onboarding
work from the repository itself instead of depending on an existing team
member explaining the project from memory, without overwriting existing
conventions:

- `workflows/engineering-baseline.md` exists and its Purpose describes the
  covered failure in plain language: onboarding that only works when an
  existing team member explains the project from memory, and the reduction of
  repeated initial configuration
- the workflow defines the adoption contract B-1 to B-9: opt-in, asked once,
  additive and incremental, one module at a time, existing convention wins,
  conflict reported, verified not declared, no package without the gate, and
  no remote write or commit
- the **single question** is defined once, with the four answers, and states
  the conditions under which it is never asked (documentation-only project,
  read-only intent, existing record, already answered in the session); the
  "choose modules" path asks which modules without preselecting
- the answer mapping is explicit: acceptance and "never" write
  `docs/engineering-baseline.md`; "not now" writes nothing and asks again on
  a later task
- the record path, frontmatter (`status`, `version`, `date`, `modules`), the
  status values, and the module values are defined; a module is `adopted`
  only with verification evidence
- the six modules exist with their artifacts and verification: `onboarding`,
  `docs-gate`, `decisions`, `bootstrap`, `devops`, `release`; the recommended
  order is `onboarding`, `docs-gate`, `decisions`, `bootstrap`, `devops`,
  `release`
- new-project scheduling is separate from the recommended adoption order and
  places each module at the earliest creation step where its verification is
  possible: `decisions` after `A2`, `onboarding`, `bootstrap`, and `docs-gate`
  after `A8`, `devops` after `A9`, and `release` after `A9` and `A10`
- the diagnosis is read-only and classifies every module as `Adopt`,
  `Adapt`, `Conflict`, or `Skip`, with evidence
- the workflow forbids restructuring the repository, overwriting a working
  file without an approved diff, shadowing existing scripts, and duplicating
  `workflows/secure-delivery.md`
- the `docs-gate` module requires an executable `scripts/check-docs`, wired
  into CI and `/validate`, that fails on a deliberate break and passes on the
  restore; prose is not accepted as the gate
- the required set of `scripts/check-docs` is derived from the record, so a
  module that is `pending`, `declined`, or `n/a` is never checked and a
  partial adoption is not failed for documents it never selected or has not
  applied yet
- the newcomer test is defined as a clean copy plus a fresh session that
  follows only `docs/onboarding.md`; pass requires zero questions and a green
  suite, and a static reading is not a newcomer test
- `commands/adopt-baseline.md` exists, uses `agent: orchestrator`, delegates
  to the workflow without restating it, and never creates an agent
- `skills/engineering-baseline/SKILL.md` exists and makes the flow
  discoverable in clients that load Skills natively
- `workflows/task-to-code.md` Phase 1 contains the single gate with the four
  conditions and treats an accepted adoption as a separate change set
- `workflows/project-initialization.md` Phase 3 asks the question in the
  startup decision set, records the answer, and Phase 4 instantiates the
  selected modules at the earliest creation step where each can be verified,
  following the workflow's new-project scheduling
- `AGENTS.md` contains M-32 and the anchor `opt-in engineering baseline`, and
  the Human Decision Gates list includes the opt-in baseline with the same
  opt-in, asked-once, separate-change-set, and "never" rules
- `references/mandatory-rules.md` includes M-32 with its canonical anchor and
  required surfaces
- the baseline is distinct from `project-validation`, `secure-delivery`,
  the Independent Mode of `code-audit`, and `system-audit`
- `README.md` lists `/adopt-baseline` and distinguishes it from
  `/create-project`, `/validate`, and the Independent Mode of `/code-audit`
- `commands/task.md` and `agents/orchestrator.md` reference the **opt-in
  engineering baseline** gate at the entry point, with the four conditions and
  the four answers; a task surface that never mentions it is a `FAIL`
- `references/system-workflow-regression-matrix.md` includes R-73
- the out-of-scope declaration names incident response, infrastructure
  provisioning, capacity and cost, privacy and compliance, and product
  analytics, instead of implying coverage
- no package.json, dependency, or `.env.example` was added to this
  documentation-only repository


```sh
failures=0
for f in commands/task.md agents/orchestrator.md; do
  grep -qi "opt-in engineering baseline" "$f" ||
    { echo "FAIL V2.51: $f does not surface the baseline gate"; failures=1; }
done
grep -q "The Single Question" workflows/engineering-baseline.md ||
  { echo "FAIL V2.51: the canonical question is missing"; failures=1; }
exit "$failures"
```

## V2.52 Regression — Design Quality and Dependency Direction

Verify that design quality is specified and that dependency direction is
verified mechanically:

- `AGENTS.md` states the Staff bar for design: SOLID, cohesion and coupling,
  explicit contracts, composition over inheritance, the simplest design, and a
  recorded pattern selection.
- `skills/engineering-review/SKILL.md` defines the five SOLID criteria with the
  tags `SOLID_SRP`, `SOLID_OCP`, `SOLID_LSP`, `SOLID_ISP`, and `SOLID_DIP`,
  plus language notes.
- `workflows/code-audit.md` Dimension 3 applies the SOLID check with
  `file:line` evidence, and Dimension 1 requires `LAYER-001`.
- `workflows/output-compliance.md` defines `LAYER-001` with the forbidden
  dependency edges per layer and executable detection for TypeScript and
  JavaScript, Java and Kotlin, Python, C#/.NET, PHP, and Ruby.
- `references/system-workflow-regression-matrix.md` includes R-74.
- Proof: a fixture whose `domain/` imports `infrastructure/` is detected, and
  the fixed fixture is clean.

```sh
failures=0
grep -qi "Staff bar" AGENTS.md || { echo "FAIL V2.52: AGENTS.md has no design bar"; failures=1; }
grep -qi "SOLID" skills/engineering-review/SKILL.md || { echo "FAIL V2.52: no SOLID criteria"; failures=1; }
grep -qi "LAYER-001" workflows/code-audit.md workflows/output-compliance.md || { echo "FAIL V2.52: no LAYER-001"; failures=1; }
exit "$failures"
```

## V2.53 Regression — Clean Architecture Mapping and Unit Style

Verify that Clean and Hexagonal are documented as one dependency rule and
that functions versus classes is an ecosystem decision, not an architecture
requirement:

- `references/folder-architectures.md` contains the **Clean Architecture
  mapping** table, the TypeScript/Node tree, and the per-ecosystem
  Hexagonal/Clean table.
- `skills/implementation-recipes/SKILL.md` contains **Unit style: functions
  or classes** with the per-ecosystem table, the port/adapter rules, and the
  prohibition on mixing styles inside one layer.
- `skills/architecture-advisor/SKILL.md` states that Clean and Hexagonal are
  the same dependency rule and that the unit style is the ecosystem's idiom.
- `references/system-workflow-regression-matrix.md` includes R-75.
- Proof: a Clean fixture with functions and one with classes both pass; a
  `domain/` importing `infrastructure/` is detected.

```sh
failures=0
grep -q "Clean Architecture mapping" references/folder-architectures.md || { echo "FAIL V2.53: no Clean mapping"; failures=1; }
grep -q "Hexagonal / Clean, per ecosystem" references/folder-architectures.md || { echo "FAIL V2.53: no per-ecosystem table"; failures=1; }
grep -q "Unit style: functions or classes" skills/implementation-recipes/SKILL.md || { echo "FAIL V2.53: no unit-style table"; failures=1; }
grep -q "same dependency rule" skills/architecture-advisor/SKILL.md || { echo "FAIL V2.53: no equivalence statement"; failures=1; }
exit "$failures"
```

## V2.54 Regression — Live Phase Checklist and Native Task Surface

Verify that the checklist is a live view, emitted at every step transition,
and that its client mirror degrades honestly:

- `AGENTS.md` states that the checklist is live, leads every update, and is
  re-emitted at every step transition, and that a client-rendered panel such
  as the MCP connection list is not a writable surface.
- `workflows/session-resilience.md` contains **Emission and cadence** with the
  transition table, and **Native task surfaces** with the conversation copy as
  the authority, the failure of the mirror reported, and the plugin path for a
  surface only a plugin can extend.
- `workflows/task-to-code.md` and `agents/orchestrator.md` carry the
  operational instruction, including the mirror and the prohibition on
  holding the checklist back until the phase ends.
- `references/mandatory-rules.md` includes M-35 and
  `references/system-workflow-regression-matrix.md` includes R-76.
- Proof: a session with the native surface available shows the checklist in
  the conversation and in the panel on the same transitions; a session without
  it reports the tool as absent instead of claiming the panel was updated.

```sh
failures=0
grep -q "every step transition" AGENTS.md || { echo "FAIL V2.54: no cadence in AGENTS.md"; failures=1; }
grep -q "not a writable surface" AGENTS.md || { echo "FAIL V2.54: no non-writable panel rule in AGENTS.md"; failures=1; }
grep -q "Emission and cadence" workflows/session-resilience.md || { echo "FAIL V2.54: no cadence section"; failures=1; }
grep -q "Native task surfaces" workflows/session-resilience.md || { echo "FAIL V2.54: no native surface section"; failures=1; }
grep -q "conversation copy is the authority" workflows/session-resilience.md || { echo "FAIL V2.54: no authority statement"; failures=1; }
grep -q "every step transition" workflows/task-to-code.md || { echo "FAIL V2.54: no cadence in task-to-code.md"; failures=1; }
grep -q "every step transition" agents/orchestrator.md || { echo "FAIL V2.54: no cadence in orchestrator.md"; failures=1; }
grep -q "M-35" references/mandatory-rules.md || { echo "FAIL V2.54: no M-35"; failures=1; }
grep -q "R-76" references/system-workflow-regression-matrix.md || { echo "FAIL V2.54: no R-76"; failures=1; }
grep -q "Encoding in the flat list" workflows/session-resilience.md || { echo "FAIL V2.54: no flat-list encoding rule"; failures=1; }
grep -q "step never uses a phase label" workflows/session-resilience.md || { echo "FAIL V2.54: no ban on phase labels as step prefixes"; failures=1; }
grep -q "Cadence of the mirror" workflows/session-resilience.md || { echo "FAIL V2.54: no per-step mirror cadence"; failures=1; }
exit "$failures"
```

## V2.55 Regression — Entry-Point Independence and Operating Contract

Verify that the plan and the checklist do not depend on a command, that no
tool call precedes them, and that they survive a degraded session:

- `AGENTS.md` states that the obligation is **independent of the entry point**
  and that no tool call is made before the phase plan and the initial
  checklist.
- `workflows/session-resilience.md` carries the same obligation, the checkpoint
  fields for the plan, the checklist, and the pending gate, the re-emission on
  recovery, and the compaction, restart, and model-switch contract.
- `commands/task.md` declares itself an adapter and restates the obligation
  without becoming its condition.
- `references/mandatory-rules.md` includes M-36 and
  `references/system-workflow-regression-matrix.md` includes R-77.
- Proof: a session started by a plain message shows the plan before its first
  tool call; a compacted or restarted session re-emits the checklist before
  continuing.

```sh
failures=0
grep -q "independent of the entry point" AGENTS.md || { echo "FAIL V2.55: no entry-point rule in AGENTS.md"; failures=1; }
grep -q "No tool call is made before the phase plan" AGENTS.md || { echo "FAIL V2.55: no ordering rule in AGENTS.md"; failures=1; }
grep -q "independent of the entry point" workflows/session-resilience.md || { echo "FAIL V2.55: no entry-point rule in session-resilience.md"; failures=1; }
grep -q "survives compaction" workflows/session-resilience.md || { echo "FAIL V2.55: no compaction contract"; failures=1; }
grep -q "The current checklist, with the state of every step" workflows/session-resilience.md || { echo "FAIL V2.55: checkpoint misses the checklist"; failures=1; }
grep -q "Re-emit the phase plan and the current checklist" workflows/session-resilience.md || { echo "FAIL V2.55: no re-emission on recovery"; failures=1; }
grep -q "independent of the entry point" commands/task.md || { echo "FAIL V2.55: task adapter does not restate the rule"; failures=1; }
grep -q "M-36" references/mandatory-rules.md || { echo "FAIL V2.55: no M-36"; failures=1; }
grep -q "R-77" references/system-workflow-regression-matrix.md || { echo "FAIL V2.55: no R-77"; failures=1; }
exit "$failures"
```

## V2.56 Regression — Arrow Function Scope and Legacy Code

Verify that the arrow functions convention applies to the code a task creates
and never rewrites code that already exists:

- `AGENTS.md` scopes the rule to the functions a task creates, states that a
  pre-existing declaration is never converted, and treats a violation that
  pre-existed the change set as a finding rather than a blocker.
- `skills/implementation-recipes/SKILL.md` carries the same scope.
- `references/linter-rules.md` documents the two patterns for an existing
  project with legacy declarations, so the setup does not turn working code
  red.
- `workflows/output-compliance.md` FUNC-001 reads the added lines of the
  change set and classifies a declaration present in the base revision as
  pre-existing.
- `workflows/project-validation.md` keeps a pre-existing violation out of the
  gate.
- `references/mandatory-rules.md` includes M-01 with the scope, and the
  regression matrix includes R-78.
- Proof: a diff that edits a `function` body without converting it passes; a
  new `function` declaration without a legitimate reason fails; a legacy repo
  keeps a green lint through a documented freeze.

```sh
failures=0
grep -q "A pre-existing declaration is never converted" AGENTS.md || { echo "FAIL V2.56: no scope in AGENTS.md"; failures=1; }
grep -q "pre-existed the change set" AGENTS.md || { echo "FAIL V2.56: no pre-existing rule in AGENTS.md"; failures=1; }
grep -q "governs the functions the task" skills/implementation-recipes/SKILL.md || { echo "FAIL V2.56: no scope in the recipes"; failures=1; }
grep -q "Existing projects with legacy declarations" references/linter-rules.md || { echo "FAIL V2.56: no legacy pattern"; failures=1; }
# FUNC-001 is scoped to the functions the change set creates. The section is joined into one line, so a re-wrap of the
# sentence does not break the check.
func001_text=$(awk '/^### FUNC-001/{on=1; next} on && /^### /{exit} on' workflows/output-compliance.md | tr '\n' ' ' | tr -s ' ')
func001_scoped() { printf '%s\n' "$1" | grep -qF "applies to the functions the change set creates"; }
func001_scoped "$func001_text" || { echo "FAIL V2.56: FUNC-001 not scoped"; failures=1; }
# Negative control: the same check on a copy without the scope sentence must miss it.
func001_mutant=$(printf '%s\n' "$func001_text" | sed 's/applies to the functions the change set creates/applies to every function/')
if [ "$func001_mutant" = "$func001_text" ]; then echo "FAIL V2.56: the scope mutation did not apply"; failures=1
elif func001_scoped "$func001_mutant"; then echo "FAIL V2.56: the scope check passed a FUNC-001 without its scope"; failures=1; fi
grep -q "finding, not a gate failure" workflows/project-validation.md || { echo "FAIL V2.56: gate does not exempt pre-existing"; failures=1; }
grep -q "M-01" references/mandatory-rules.md || { echo "FAIL V2.56: no M-01"; failures=1; }
grep -q "R-78" references/system-workflow-regression-matrix.md || { echo "FAIL V2.56: no R-78"; failures=1; }
exit "$failures"
```

## V2.57 Regression — Delegated Work Mirrored Into the Delegating Panel

Verify that a delegated phase or step is visible in the panel of the agent the
user is talking to, not only in the subagent's own session:

- `AGENTS.md` states that delegated work is mirrored into the delegating
  agent's panel and that a delegated result without a checklist is incomplete.
- `workflows/session-resilience.md` carries **Delegated work** with the five
  steps: the mirror before the delegation, the prompt that requires the
  checklist, the rewrite on every return, the no-native-surface path, and the
  incomplete result.
- `workflows/task-to-code.md` and `agents/orchestrator.md` carry the operational
  instruction, referencing the session-resilience section instead of restating
  it.
- `references/mandatory-rules.md` includes M-38 and
  `references/system-workflow-regression-matrix.md` includes R-79.
- Proof: a delegation to a subagent produces a returned checklist, the
  delegating panel is rewritten from it, and a return without a checklist is
  rejected. The check verifies the wording; it cannot observe the user's panel,
  which is reported as a limit.

```sh
failures=0
grep -qi "the delegating agent mirrors" AGENTS.md || { echo "FAIL V2.57: no M-38 wording in AGENTS.md"; failures=1; }
grep -q "is incomplete" AGENTS.md || { echo "FAIL V2.57: no incomplete-result rule in AGENTS.md"; failures=1; }
grep -q "Delegated work" workflows/session-resilience.md || { echo "FAIL V2.57: no delegated work section"; failures=1; }
grep -q "is incomplete" workflows/session-resilience.md || { echo "FAIL V2.57: no incomplete rule in session-resilience.md"; failures=1; }
grep -qi "the delegating agent mirrors" workflows/task-to-code.md || { echo "FAIL V2.57: no delegation instruction in task-to-code.md"; failures=1; }
grep -qi "the delegating agent mirrors" agents/orchestrator.md || { echo "FAIL V2.57: no delegation instruction in orchestrator.md"; failures=1; }
grep -q "M-38" references/mandatory-rules.md || { echo "FAIL V2.57: no M-38"; failures=1; }
grep -q "R-79" references/system-workflow-regression-matrix.md || { echo "FAIL V2.57: no R-79"; failures=1; }
exit "$failures"
```

## V2.58 Regression — New Task Starts a New List

Verify that the checklist and its panel belong to the task in progress and
never accumulate the previous task's items:

- `AGENTS.md` states that a new task rewrites the checklist and the mirror from
  its own phase plan, that no item of a previous task remains even when it is
  unfinished, and that the reset is a task boundary and not a mid-task one.
- `workflows/session-resilience.md` carries **Task boundary and reset** with the
  rewrite before the first tool call, the unfinished-task path through the
  report and the checkpoint, the current-state rule, and the mid-task
  prohibition.
- `workflows/task-to-code.md` and `agents/orchestrator.md` carry the operational
  instruction and reference the session-resilience section.
- `references/mandatory-rules.md` includes M-40 and
  `references/system-workflow-regression-matrix.md` includes R-80.
- Proof: a second task started while the first is unfinished shows only the
  second task's phases and steps, and the first task's state is reported and
  preserved by its checkpoint. The check verifies the wording; the user's panel
  is reported as a limit.

```sh
failures=0
grep -q "A new task starts a new list" AGENTS.md || { echo "FAIL V2.58: no reset rule in AGENTS.md"; failures=1; }
grep -q "no item of a previous task remains" AGENTS.md || { echo "FAIL V2.58: no removal rule in AGENTS.md"; failures=1; }
grep -q "Task boundary and reset" workflows/session-resilience.md || { echo "FAIL V2.58: no reset section"; failures=1; }
grep -q "An unfinished previous task is not carried over" workflows/session-resilience.md || { echo "FAIL V2.58: no unfinished-task path"; failures=1; }
grep -q "Task boundary and reset" workflows/task-to-code.md || { echo "FAIL V2.58: no reset instruction in task-to-code.md"; failures=1; }
grep -q "A new task starts a new list" agents/orchestrator.md || { echo "FAIL V2.58: no reset instruction in orchestrator.md"; failures=1; }
grep -q "M-40" references/mandatory-rules.md || { echo "FAIL V2.58: no M-40"; failures=1; }
grep -q "R-80" references/system-workflow-regression-matrix.md || { echo "FAIL V2.58: no R-80"; failures=1; }
exit "$failures"
```

## V2.59 Regression — Discipline Reinforcement Requires a Behavioral Scenario

Verify that the disciplines adopted from an external methodology are present in
their canonical Skills and workflows, that the rule requiring a behavioral
scenario before a reinforcement is accepted is stated and registered, and that
the audit can prove the scenario by removing a required step:

- `AGENTS.md` states the rule (M-42) with the phrase `behavioral scenario`.
- `skills/test-driven-development/SKILL.md` carries the Iron Law, the Root
  Cause Before Fix procedure, and Verification Before Completion.
- `skills/pull-request/SKILL.md` carries Responding to Review Feedback.
- `workflows/task-to-code.md` Phase 5 asks one question at a time with a
  recommendation.
- `references/mandatory-rules.md` includes M-42 and
  `references/system-workflow-regression-matrix.md` includes R-81.
- Proof: a copy of the repository in which the Iron Law section is removed is
  detected by this check with `file:line` evidence, and the unmodified
  repository passes. The behavioral audit runs both halves in a temporary
  directory.

The check takes the repository root as its argument and defaults to the current
directory, so the removal probe can run against a copy.

```sh
root="${1:-.}"
failures=0
grep -q "behavioral scenario" "$root/AGENTS.md" || { echo "FAIL V2.59: M-42 is not stated in AGENTS.md"; failures=1; }
tdd="skills/test-driven-development/SKILL.md"
grep -q "^### The Iron Law" "$root/$tdd" || { echo "FAIL V2.59: $tdd is missing '### The Iron Law' section (expected after the Red-Green-Refactor overview)"; failures=1; }
grep -q "^### Root Cause Before Fix" "$root/$tdd" || { echo "FAIL V2.59: $tdd is missing '### Root Cause Before Fix' section"; failures=1; }
grep -q "^## Verification Before Completion" "$root/$tdd" || { echo "FAIL V2.59: $tdd is missing '## Verification Before Completion' section"; failures=1; }
grep -q "^## Responding to Review Feedback" "$root/skills/pull-request/SKILL.md" || { echo "FAIL V2.59: skills/pull-request/SKILL.md is missing '## Responding to Review Feedback' section"; failures=1; }
grep -q "one question at a time" "$root/workflows/task-to-code.md" || { echo "FAIL V2.59: no one-question rule in task-to-code.md"; failures=1; }
grep -q "^| M-42 |" "$root/references/mandatory-rules.md" || { echo "FAIL V2.59: no M-42 row"; failures=1; }
grep -q "^| R-81 |" "$root/references/system-workflow-regression-matrix.md" || { echo "FAIL V2.59: no R-81 row"; failures=1; }
exit "$failures"
```

## V2.60 Regression — Audit Criteria, Implementation Rules, and Decision Record Agree

Verify that the rules the independent audit judges are the same rules the
implementer is told to meet, that the pattern selection reaches the auditor as
an artifact, and that a dirty session can start a clean audit:

- `references/audit-pass-criteria.md` states the secondary-dependency rule, the
  module error model rule, and the documentation-claim rule.
- `skills/implementation-recipes/SKILL.md` states the secondary-dependency
  rule, the bound-at-cap rule, and the module error model rule.
- `workflows/code-audit.md` defines the Allowed artifact (decision note) and
  reads the selection from the change set in Dimension 2.
- `workflows/task-to-code.md` requires the decision note in the change set.
- `agents/external-auditor.md` denies the state directory and `reports/` as
  input.
- `references/mandatory-rules.md` and the regression matrix include R-82.
- Proof: a copy of the repository in which the secondary-dependency rule is
  removed from `references/audit-pass-criteria.md` is detected by this check
  with file:line evidence, and the unmodified repository passes.

The check takes the repository root as its argument and defaults to the current
directory.

```sh
root="${1:-.}"
failures=0
ap="references/audit-pass-criteria.md"
ir="skills/implementation-recipes/SKILL.md"
ca="workflows/code-audit.md"
tc="workflows/task-to-code.md"
ea="agents/external-auditor.md"
grep -q "secondary (optional) dependency that fails" "$root/$ap" || { echo "FAIL V2.60: $ap is missing the secondary-dependency rule"; failures=1; }
grep -q "unless the project has no error model" "$root/$ap" || { echo "FAIL V2.60: $ap is missing the project error model rule (M-81)"; failures=1; }
grep -q "Every guarantee stated in the documentation" "$root/$ap" || { echo "FAIL V2.60: $ap is missing the documentation-claim rule"; failures=1; }
grep -q "Secondary dependencies degrade" "$root/$ir" || { echo "FAIL V2.60: $ir is missing the secondary-dependency recipe"; failures=1; }
grep -q "Bounds tested at the limit" "$root/$ir" || { echo "FAIL V2.60: $ir is missing the bound-at-cap recipe"; failures=1; }
grep -q "Allowed artifact (decision record)" "$root/$ca" || { echo "FAIL V2.60: $ca is missing the Allowed artifact rule"; failures=1; }
grep -q "decision note in the change set" "$root/$tc" || { echo "FAIL V2.60: $tc does not require the decision note"; failures=1; }
grep -q "AI_ENGINEERING_STATE_HOME" "$root/$ea" || { echo "FAIL V2.60: $ea does not deny the state directory"; failures=1; }
grep -q "^| R-82 |" "$root/references/system-workflow-regression-matrix.md" || { echo "FAIL V2.60: no R-82 row"; failures=1; }
exit "$failures"
```

## V2.61 Regression — Selected Pattern Presentation and SOLID Coverage

Verify that the proposal shown before implementation names the design patterns
by name and states the five SOLID principles, not a count alone, for every
language and framework:

- `AGENTS.md` states the presentation record rule (M-45), with the anchor
  `presentation record`, and names SRP, OCP, LSP, ISP, and DIP.
- `references/design-patterns.md` contains the `## Presentation Record` section,
  the selected-patterns table with the `Count:` line, the rejected-candidates
  rule, the five SOLID rows with `APPLIES`, `PRESERVED`, and `NOT APPLICABLE`,
  and the `### SOLID per stack` table covering every supported stack family.
- `workflows/task-to-code.md`, `workflows/task-planning.md`,
  `commands/task.md`, `agents/orchestrator.md`, and
  `skills/engineering-review/SKILL.md` each reference the presentation record.
- `references/mandatory-rules.md` contains the M-45 row, and the regression
  matrix contains the R-84 row.
- Proof: a copy of the repository in which the SOLID table is removed from
  `references/design-patterns.md` is detected by this check with file:line
  evidence, and the unmodified repository passes.

The check takes the repository root as its argument and defaults to the current
directory.

```sh
root="${1:-.}"
failures=0
dp="references/design-patterns.md"
grep -q "presentation record" "$root/AGENTS.md" || { echo "FAIL V2.61: AGENTS.md does not state the presentation record rule"; failures=1; }
for p in SRP OCP LSP ISP DIP; do
  grep -q "$p" "$root/AGENTS.md" || { echo "FAIL V2.61: AGENTS.md does not name $p"; failures=1; }
done
grep -n "^## Presentation Record" "$root/$dp" >/dev/null || { echo "FAIL V2.61: $dp has no '## Presentation Record' section"; failures=1; }
grep -n "^### SOLID per stack" "$root/$dp" >/dev/null || { echo "FAIL V2.61: $dp has no '### SOLID per stack' table"; failures=1; }
grep -q "Count: N selected" "$root/$dp" || { echo "FAIL V2.61: $dp has no Count line"; failures=1; }
for status in APPLIES PRESERVED "NOT APPLICABLE"; do
  grep -q "$status" "$root/$dp" || { echo "FAIL V2.61: $dp does not define status $status"; failures=1; }
done
for p in SRP OCP LSP ISP DIP; do
  grep -q "^| $p | " "$root/$dp" || { echo "FAIL V2.61: $dp has no SOLID row for $p"; failures=1; }
done
for f in workflows/task-to-code.md workflows/task-planning.md commands/task.md agents/orchestrator.md skills/engineering-review/SKILL.md; do
  grep -qi "presentation record" "$root/$f" || { echo "FAIL V2.61: $f does not reference the presentation record"; failures=1; }
done
grep -q "^| M-45 |" "$root/references/mandatory-rules.md" || { echo "FAIL V2.61: no M-45 row"; failures=1; }
grep -q "^| R-84 |" "$root/references/system-workflow-regression-matrix.md" || { echo "FAIL V2.61: no R-84 row"; failures=1; }
exit "$failures"
```

## V2.62 Regression — Stage Is One Concern

Verify that the stage decomposition is decided by concern, not by a file count,
and that the concern measurement works:

- `AGENTS.md` states that a stage is one concern and that the concern decides the
  split (anchor `the concern decides the split`).
- `workflows/session-resilience.md` defines the concern rule and the
  `### Concern measurement` block, and the block is executable: it is extracted
  from the document and run against two synthetic repositories created in a
  temporary directory, with no folder convention (no `src/`). One directory of
  one unit must print one line; several directories of one unit must print at
  least two; two units must print two distinct units. A block that cannot tell
  these apart is a `FAIL`.
- `workflows/task-to-code.md` and `commands/task.md` state the concern rule
  (anchor `A stage is one concern`).
- `references/mandatory-rules.md` M-41 and `references/system-workflow-regression-matrix.md`
  R-83 carry the concern rule and reference V2.62.
- Proof: a copy of `AGENTS.md` without the concern rule is detected by the anchor
  check with file:line evidence, and the unmodified repository passes.

The check takes the repository root as its argument and defaults to the current
directory.

```sh
root="${1:-.}"
failures=0
sr="workflows/session-resilience.md"
grep -q "the concern decides the split" "$root/AGENTS.md" || { echo "FAIL V2.62: AGENTS.md does not state that the concern decides the split"; failures=1; }
for f in workflows/task-to-code.md commands/task.md; do
  tr '\n' ' ' < "$root/$f" | tr -s ' ' | grep -Fq "A stage is one concern" || { echo "FAIL V2.62: $f does not state the concern rule"; failures=1; }
done
grep -q "^### Concern measurement" "$root/$sr" || { echo "FAIL V2.62: $sr has no Concern measurement section"; failures=1; }
grep -q "^| M-41 |.*a stage is one concern" "$root/references/mandatory-rules.md" || { echo "FAIL V2.62: M-41 does not carry the concern rule"; failures=1; }
grep -q "^| R-83 |.*V2.62" "$root/references/system-workflow-regression-matrix.md" || { echo "FAIL V2.62: R-83 does not reference V2.62"; failures=1; }
snippet=$(sed -n '/^### Concern measurement/,/^## Phase Checklist/p' "$root/$sr" |
  awk '/^```sh$/{f=1; next} /^```$/{if (f) exit} f')
if [ -z "$snippet" ]; then
  echo "FAIL V2.62: $sr has no executable concern measurement block"
  failures=1
else
  # Fixtures carry a committed baseline, so only the increment's change set is
  # measured. They use no folder convention: a flat package, a package with
  # several directories, and two units (services) in one repository.
  fx=$(mktemp -d "${TMPDIR:-/tmp}/v262.XXXXXX")
  trap 'rm -rf "$fx"' EXIT
  git_fx() { git -c user.name=v262 -c user.email=v262@local "$@"; }
  base() { (cd "$1" && git init -q && git add -A && git_fx commit -qm base); }
  one="$fx/one-dir"; multi="$fx/multi-dir"; units="$fx/two-units"
  mkdir -p "$one/lib" "$multi/lib" "$multi/features/x" "$units/services/a" "$units/services/b"
  printf '{}\n' > "$one/package.json"; printf 'x\n' > "$one/lib/a.ts"; printf 'x\n' > "$one/lib/b.ts"
  printf '{}\n' > "$multi/package.json"; printf 'x\n' > "$multi/lib/a.ts"; printf 'x\n' > "$multi/features/x/y.ts"
  printf 'module a\n' > "$units/services/a/go.mod"; printf 'module b\n' > "$units/services/b/go.mod"
  printf 'x\n' > "$units/services/a/main.go"; printf 'x\n' > "$units/services/b/main.go"
  base "$one"; base "$multi"; base "$units"
  printf 'y\n' >> "$one/lib/a.ts"; printf 'y\n' >> "$one/lib/b.ts"
  printf 'y\n' >> "$multi/lib/a.ts"; printf 'y\n' >> "$multi/features/x/y.ts"
  printf 'y\n' >> "$units/services/a/main.go"; printf 'y\n' >> "$units/services/b/main.go"
  s=$(sh -c "$snippet" sh "$one" | wc -l | tr -d ' ')
  m=$(sh -c "$snippet" sh "$multi" | wc -l | tr -d ' ')
  u=$(sh -c "$snippet" sh "$units" | awk '{print $2}' | sort -u | wc -l | tr -d ' ')
  rm -rf "$fx"
  [ "$s" -eq 1 ] || { echo "FAIL V2.62: one directory of one unit is not reported as one line (lines=$s)"; failures=1; }
  [ "$m" -ge 2 ] || { echo "FAIL V2.62: several directories of one unit are not detected (lines=$m)"; failures=1; }
  [ "$u" -eq 2 ] || { echo "FAIL V2.62: two units are not reported as two units (units=$u)"; failures=1; }
fi
exit "$failures"
```

## V2.63 Regression — Styling Approach by Framework and Timing

Verify that the styling approach of a new frontend or mobile project is the
first question of its creation, asked from the options of the detected
framework, that no option is offered for a framework that does not support it,
and that an existing project is detected and continued without a question:

- `AGENTS.md` states the rule (anchor `styling approach`, with the phrase
  `first question`) under Human Decision Gates, with the framework exclusion and
  the existing-project rule.
- `references/styling-options.md` defines the detection signals in order, the
  options of each framework with their verification status, and the excluded
  options with their reason. Its Angular section offers no Styled Components,
  Emotion, or NativeWind; its React Native section offers no CSS Modules or
  Sass; its Excluded table names Styled Components for Angular and CSS files for
  React Native.
- The timing is enforced: `references/project-creation-order.md` has a step C0
  (frontend) and E0 (mobile) before the scaffold step C1 and E1, and
  `workflows/project-initialization.md` has a Phase 2b before Phase 3 and before
  Phase 4.
- The superseded wordings in `references/mandatory-rules.md` (the retired
  frontend default, the mid-creation question, and the existing-project conflict
  question) are absent from the canonical content, checked by V2.63 and 6.6.
- The surfaces of M-46 carry the anchor `styling approach`.
- `references/system-workflow-regression-matrix.md` includes R-85.
- Proof: the block below runs over the canonical files and over temporary copies.
  A copy in which an incompatible option is injected into the Angular section is
  detected with `file:line`; a copy in which C0 is moved after C1 is detected as a
  timing defect; a copy without the Phase 2b heading is detected. The repaired
  copies pass. The temporary directory is removed.

The check takes the repository root as its argument and defaults to the current
directory.

```sh
root="${1:-.}"
failures=0
so="$root/references/styling-options.md"
pc="$root/references/project-creation-order.md"
pi="$root/workflows/project-initialization.md"

[ -f "$so" ] || { echo "FAIL V2.63: references/styling-options.md is missing"; failures=1; }
grep -q "^| M-46 |.*styling approach" "$root/references/mandatory-rules.md" || { echo "FAIL V2.63: M-46 is not in the registry"; failures=1; }
grep -q "^| R-85 |" "$root/references/system-workflow-regression-matrix.md" || { echo "FAIL V2.63: R-85 is not in the matrix"; failures=1; }
grep -qi "styling approach" "$root/AGENTS.md" || { echo "FAIL V2.63: AGENTS.md does not state the styling approach rule"; failures=1; }
tr '\n' ' ' < "$root/AGENTS.md" | tr -s ' ' | grep -qi "project is the first question of its creation" || { echo "FAIL V2.63: AGENTS.md does not state that the styling approach is the first question"; failures=1; }

for surface in references/styling-options.md references/project-startup-decisions.md references/project-creation-order.md workflows/project-initialization.md workflows/task-to-code.md skills/architecture-advisor/SKILL.md skills/stack-detection/SKILL.md commands/create-project.md agents/orchestrator.md; do
  grep -qi "styling approach" "$root/$surface" || { echo "FAIL V2.63: $surface does not carry the styling approach rule"; failures=1; }
done

# The registry and this check record the superseded wordings on purpose; they are excluded.
retired=$(grep -rlF -e "recommended approach with CSS custom" -e "conflict between two approaches is reported" -e "asked, once, in the startup" "$root" --include="*.md" | grep -v "references/mandatory-rules.md" | grep -v "workflows/system-validation.md" | grep -v "/node_modules/" || true)
[ -z "$retired" ] || { echo "FAIL V2.63: superseded styling wording still present in: $retired"; failures=1; }

grep -q "^| Angular | Styled Components" "$so" || { echo "FAIL V2.63: the Excluded table does not exclude Styled Components for Angular"; failures=1; }
grep -q "^| React Native | CSS files" "$so" || { echo "FAIL V2.63: the Excluded table does not exclude CSS files for React Native"; failures=1; }

prev=0
for fw in "Ionic" "Angular" "React Native" "Next.js" "Vue" "React (web)"; do
  n=$(grep -n "^| [0-9] | $fw |" "$so" | head -1 | cut -d: -f1)
  if [ -z "$n" ] || [ "$n" -le "$prev" ]; then
    echo "FAIL V2.63: detection order is missing or broken at $fw in references/styling-options.md"
    failures=1
  else
    prev=$n
  fi
done

# timing FILE: the styling step must exist and precede the scaffold step of each
# UI project type, and the Phase 2b heading must precede Phase 3 and Phase 4.
timing() {
  c0=$(grep -n "^| C0 | Styling approach" "$1" | head -1 | cut -d: -f1)
  c1=$(grep -n "^| C1 | " "$1" | head -1 | cut -d: -f1)
  e0=$(grep -n "^| E0 | Styling approach" "$1" | head -1 | cut -d: -f1)
  e1=$(grep -n "^| E1 | " "$1" | head -1 | cut -d: -f1)
  [ -n "$c0" ] && [ -n "$c1" ] && [ "$c0" -lt "$c1" ] || { echo "FAIL V2.63: $1 has no styling step C0 before the scaffold step C1"; return 1; }
  [ -n "$e0" ] && [ -n "$e1" ] && [ "$e0" -lt "$e1" ] || { echo "FAIL V2.63: $1 has no styling step E0 before the scaffold step E1"; return 1; }
  return 0
}
phases() {
  p2b=$(grep -n "^## Phase 2b " "$1" | head -1 | cut -d: -f1)
  p3=$(grep -n "^## Phase 3 " "$1" | head -1 | cut -d: -f1)
  p4=$(grep -n "^## Phase 4 " "$1" | head -1 | cut -d: -f1)
  [ -n "$p2b" ] && [ -n "$p3" ] && [ -n "$p4" ] && [ "$p2b" -lt "$p3" ] && [ "$p3" -lt "$p4" ] || { echo "FAIL V2.63: $1 does not place Phase 2b between Phase 2 and Phase 3"; return 1; }
  return 0
}
timing "$pc" || failures=1
phases "$pi" || failures=1

# forbid FILE START STOP PATTERN LABEL: reports every line of the section that
# offers an option matching PATTERN, with its file and line.
forbid() {
  awk -v start="$2" -v stop="$3" -v pat="$4" -v label="$5" '
    $0 == start { on = 1; next }
    on && index($0, stop) == 1 { on = 0 }
    on && $0 ~ pat { printf "FAIL V2.63: %s:%d: %s is offered for %s\n", FILENAME, NR, $0, label; bad = 1 }
    END { exit bad }
  ' "$1"
}

forbid "$so" "### Angular" "### React (web)" "Styled Components|Emotion|NativeWind" "Angular" || failures=1
forbid "$so" "### React Native (Expo or bare)" "### Ionic" "CSS Modules|Sass|Stylus" "React Native" || failures=1

# Behavioral proof on temporary copies.
fx=$(mktemp -d "${TMPDIR:-/tmp}/v263.XXXXXX")
trap 'rm -rf "$fx"' EXIT
cp "$so" "$fx/styling-options.md"
awk '{ print } index($0, "| Tailwind CSS | Utility classes in templates") == 1 { print "| Styled Components | Styles written in JavaScript | injected | NOT VERIFIED |" }' "$so" > "$fx/injected.md"
forbid "$fx/styling-options.md" "### Angular" "### React (web)" "Styled Components|Emotion|NativeWind" "Angular" >/dev/null || { echo "FAIL V2.63: the compliant copy is rejected"; failures=1; }
out=$(forbid "$fx/injected.md" "### Angular" "### React (web)" "Styled Components|Emotion|NativeWind" "Angular" 2>&1 || true)
printf '%s\n' "$out" | grep -q "^FAIL V2.63: $fx/injected.md:[0-9]*: | Styled Components" || { echo "FAIL V2.63: the injected Styled Components option was not detected with file:line"; failures=1; }
grep -v "| injected |" "$fx/injected.md" > "$fx/repaired.md"
forbid "$fx/repaired.md" "### Angular" "### React (web)" "Styled Components|Emotion|NativeWind" "Angular" >/dev/null || { echo "FAIL V2.63: the repaired copy is rejected"; failures=1; }

# Timing: the scaffold step moved before the styling step is a defect; the repaired copy passes.
awk '/^\| C0 \| Styling approach/{next} {print}' "$pc" > "$fx/creation-no-c0.md"
timing "$fx/creation-no-c0.md" >/dev/null 2>&1 && { echo "FAIL V2.63: a creation order without C0 is accepted"; failures=1; }
awk '/^\| C0 \| Styling approach/{held=$0; next} /^\| C1 \| /{print; print held; next} {print}' "$pc" > "$fx/creation-late.md"
timing "$fx/creation-late.md" >/dev/null 2>&1 && { echo "FAIL V2.63: a styling step placed after the scaffold C1 is accepted"; failures=1; }
timing "$pc" >/dev/null || { echo "FAIL V2.63: the canonical order is rejected"; failures=1; }
awk '/^## Phase 2b /{skip=1} /^## Phase 3 /{skip=0} !skip' "$pi" > "$fx/init-no-2b.md"
phases "$fx/init-no-2b.md" >/dev/null 2>&1 && { echo "FAIL V2.63: an initialization without Phase 2b is accepted"; failures=1; }
phases "$pi" >/dev/null || { echo "FAIL V2.63: the canonical initialization is rejected"; failures=1; }
rm -rf "$fx"

exit "$failures"
```

## V2.64 Regression — Audit Criteria Read Gate and Platform Criteria

Verify that the code audit reads the pass criteria before it judges any
dimension, that an unsettled criterion is `AMBIGUOUS` and not judged by the
auditor, and that the criteria cover the platform behavior a mobile audit
otherwise misses: assertions on platform-dependent branches, error text
associated with its field, and the keyboard dismissal path.

- `references/audit-pass-criteria.md` states the read gate, the `AMBIGUOUS`
  rule, the platform assertion criterion (Dimension 7), the error association
  criterion (Dimension 9), and the keyboard criterion (Dimension 13).
- `workflows/code-audit.md` requires the read before judging, in Phase 5.
- `references/system-workflow-regression-matrix.md` contains the R-86 row.
- Proof: a copy in which the error association criterion is removed is detected
  with the criteria section location, and the unmodified repository passes.

The check takes the repository root as its argument and defaults to the current
directory.

```sh
root="${1:-.}"
failures=0
ap="references/audit-pass-criteria.md"
ca="workflows/code-audit.md"
rmx="references/system-workflow-regression-matrix.md"

criteria_gate() {
  r="$1"
  flat_ap=$(tr '\n' ' ' < "$r/$ap" | tr -s ' ')
  flat_ca=$(tr '\n' ' ' < "$r/$ca" | tr -s ' ')
  miss=0
  printf '%s' "$flat_ap" | grep -q "is resolved by the user, not by the auditor" || { echo "FAIL V2.64: $ap is missing the AMBIGUOUS rule"; miss=1; }
  printf '%s' "$flat_ap" | grep -q "A dimension is judged only after this file has been read in full" || { echo "FAIL V2.64: $ap is missing the read gate"; miss=1; }
  printf '%s' "$flat_ap" | grep -q "Platform-dependent behavior has an assertion on its rendered result" || { echo "FAIL V2.64: $ap is missing the platform assertion criterion"; miss=1; }
  printf '%s' "$flat_ap" | grep -q "never used to carry error text" || { echo "FAIL V2.64: $ap is missing the error association criterion"; miss=1; }
  printf '%s' "$flat_ap" | grep -q "A keyboard type without a return key" || { echo "FAIL V2.64: $ap is missing the keyboard dismissal criterion"; miss=1; }
  printf '%s' "$flat_ca" | grep -q "Before judging any dimension" || { echo "FAIL V2.64: $ca does not require the read before judging"; miss=1; }
  grep -q "^| R-86 |" "$r/$rmx" || { echo "FAIL V2.64: no R-86 row"; miss=1; }
  return "$miss"
}

criteria_gate "$root" || failures=1

# Behavioral proof: a copy with the error association criterion removed must be
# detected, and the unmodified copy must pass.
fx=$(mktemp -d "${TMPDIR:-/tmp}/v264.XXXXXX")
trap 'rm -rf "$fx"' EXIT
mkdir -p "$fx/references" "$fx/workflows"
cp "$root/$ap" "$fx/$ap"
cp "$root/$ca" "$fx/$ca"
cp "$root/$rmx" "$fx/$rmx"
criteria_gate "$fx" >/dev/null || { echo "FAIL V2.64: the unmodified copy is rejected"; failures=1; }
sed -i.bak '/never used to carry error text/d; /description is never used/d; /error role, a label, or the platform/d' "$fx/$ap"
out=$(criteria_gate "$fx" 2>&1) && { echo "FAIL V2.64: a copy without the error association criterion is accepted"; failures=1; }
printf '%s\n' "$out" | grep -q "FAIL V2.64: $ap is missing the error association criterion" || { echo "FAIL V2.64: the removed criterion was not detected"; failures=1; }
section=$(grep -n "^### 9. Accessibility" "$fx/$ap" | cut -d: -f1)
echo "V2.64 probe detected: $fx/$ap section 9 starts at line ${section:-unknown}"
rm -rf "$fx"

exit "$failures"
```

## V2.65 Regression — Test API Imports and the Test Case Form

Verify that the test API rule is canonical in `AGENTS.md`, registered as M-47
with the anchor "imported explicitly from the module of the framework", and
that the detection in `workflows/output-compliance.md` (TEST-001 and TEST-002)
finds a test API used without an import and a case declared with `it`, with
`file:line` evidence, and accepts the compliant form.

- `AGENTS.md` states the canonical wording under Implementation and Validation.
- `references/mandatory-rules.md` contains the M-47 row, and the regression
  matrix contains the R-87 row.
- The implementation recipe and the TDD skill carry the import rule, and every
  TypeScript example in the TDD skill that calls `test(` imports it.
- Proof: the detection function is extracted from `workflows/output-compliance.md`
  itself, not copied, and run on temporary fixtures: a compliant file passes, a
  file with no import and an `it` case is detected with `file:line`, and the
  repaired file passes.

The behavioral proof needs `perl`, which the detection uses. Where it is
absent the check is `NOT VERIFIED`. The TypeScript compiler result (TS2593) is
not part of this check; it is established by the behavioral audit of
`workflows/system-audit.md` on a real Vitest project.

The check takes the repository root as its argument and defaults to the current
directory.

```sh
root="${1:-.}"
failures=0
ag="AGENTS.md"
ir="skills/implementation-recipes/SKILL.md"
tdd="skills/test-driven-development/SKILL.md"
oc="workflows/output-compliance.md"
rmx="references/system-workflow-regression-matrix.md"
mr="references/mandatory-rules.md"

grep -q "imported explicitly from the module of the framework" "$root/$ag" || { echo "FAIL V2.65: $ag is missing the M-47 canonical wording"; failures=1; }
grep -q "^| M-47 |" "$root/$mr" || { echo "FAIL V2.65: no M-47 row"; failures=1; }
grep -q "^| R-87 |" "$root/$rmx" || { echo "FAIL V2.65: no R-87 row"; failures=1; }
grep -q "Import every identifier the file uses" "$root/$ir" || { echo "FAIL V2.65: $ir is missing the import recipe"; failures=1; }
grep -q "Import every test API explicitly" "$root/$tdd" || { echo "FAIL V2.65: $tdd is missing the import bullet"; failures=1; }
grep -q "TEST-001" "$root/$oc" && grep -q "TEST-002" "$root/$oc" || { echo "FAIL V2.65: $oc does not define TEST-001 and TEST-002"; failures=1; }

# Every TypeScript example in the TDD skill that calls test( must import it.
awk '
  /^```typescript/ { on = 1; blk = ""; start = NR; next }
  /^```/ && on {
    if (blk ~ /test\(/ && blk !~ /import \{/) {
      printf "FAIL V2.65: %s:%d: a TypeScript example calls test without an import\n", FILENAME, start
      bad = 1
    }
    on = 0; next
  }
  on { blk = blk $0 "\n" }
  END { exit bad }
' "$root/$tdd" || failures=1

command -v perl >/dev/null 2>&1 || { echo "NOT VERIFIED V2.65: perl is not available, the behavioral proof was not run"; exit 2; }

fx=$(mktemp -d "${TMPDIR:-/tmp}/v265.XXXXXX")
trap 'rm -rf "$fx"' EXIT
awk '/^test_api_check\(\) \{/{on=1} on{print} on && /^\}$/{exit}' "$root/$oc" > "$fx/check.sh"
grep -q "^test_api_check() {" "$fx/check.sh" || { echo "FAIL V2.65: test_api_check is not defined in $oc"; failures=1; }

(
  . "$fx/check.sh" || exit 1
  printf "import { describe, expect, test } from 'vitest';\ndescribe('a', () => {\n  test('b', () => {\n    expect(1).toBe(1);\n  });\n});\n" > "$fx/compliant.test.ts"
  printf "describe('a', () => {\n  it('b', () => {\n    expect(1).toBe(1);\n  });\n});\n" > "$fx/violation.test.ts"
  test_api_check "$fx/compliant.test.ts" || { echo "FAIL V2.65: the compliant test is rejected"; exit 1; }
  out=$(test_api_check "$fx/violation.test.ts" 2>&1) && { echo "FAIL V2.65: the violating test is accepted"; exit 1; }
  printf '%s\n' "$out" | grep -q "FAIL TEST-001: $fx/violation.test.ts:1: describe is used without an explicit import" || { echo "FAIL V2.65: describe without an import is not detected with file:line"; exit 1; }
  printf '%s\n' "$out" | grep -q "FAIL TEST-002: $fx/violation.test.ts:2: the case is declared with it" || { echo "FAIL V2.65: an it case is not detected with file:line"; exit 1; }
  { printf "import { describe, expect, test } from 'vitest';\n"; sed 's/it(/test(/' "$fx/violation.test.ts"; } > "$fx/repaired.test.ts"
  test_api_check "$fx/repaired.test.ts" || { echo "FAIL V2.65: the repaired test is rejected"; exit 1; }
) || failures=1

echo "V2.65 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.66 Regression — Unwired Controls, Dead Exports, Decision Records, and Modified-Test Scope

Verify that the four rules added after the external audit are canonical in
`AGENTS.md`, registered (M-48, M-49, M-50 and R-88, R-89, R-90), reflected in
the criteria and the security procedure, and enforced by checks that run on
fixtures:

- M-48: a control that is exported or documented but not called on the path
  from the trust boundary to the sink is detected by the security procedure
  ("Control wiring" in `skills/security-review/SKILL.md`) and by Dimensions 6
  and 7 of `references/audit-pass-criteria.md`.
- M-49: `DEAD-EXPORT-001` in `workflows/output-compliance.md` reports an export
  that a barrel re-exports and no module imports, with file:line, and accepts the
  same export once a module imports it.
- M-50: the absence of a decision record is a Dimension 2 `FAIL`.
- M-47 scope: `TEST-001` and `TEST-002` on a modified test file report only the
  lines the change set adds, so a pre-existing violation is a finding.

The behavioral proof needs `perl`; where it is absent the check is
`NOT VERIFIED`. The check takes the repository root as its argument.

```sh
root="${1:-.}"
failures=0
ag="AGENTS.md"
ap="references/audit-pass-criteria.md"
sr="skills/security-review/SKILL.md"
oc="workflows/output-compliance.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"

flat_ap=$(tr '\n' ' ' < "$root/$ap" | tr -s ' ')

flat_ag=$(tr '\n' ' ' < "$root/$ag" | tr -s ' ')
printf '%s\n' "$flat_ag" | grep -qF "is a control only when every external input" || { echo "FAIL V2.66: $ag is missing the M-48 wording"; failures=1; }
printf '%s\n' "$flat_ag" | grep -qF "is imported by another module" || { echo "FAIL V2.66: $ag is missing the M-49 wording"; failures=1; }
printf '%s\n' "$flat_ag" | grep -qF "its record is in the change set" || { echo "FAIL V2.66: $ag is missing the M-50 wording"; failures=1; }
for id in M-48 M-49 M-50; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.66: no $id row"; failures=1; }
done
for id in R-88 R-89 R-90; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.66: no $id row"; failures=1; }
done
grep -qF "Control wiring" "$root/$sr" || { echo "FAIL V2.66: $sr has no control-wiring step"; failures=1; }
printf '%s\n' "$flat_ap" | grep -qF "reaches it on the path from the trust boundary to the sink (M-48)" || { echo "FAIL V2.66: $ap Dimension 6 has no wiring criterion"; failures=1; }
printf '%s\n' "$flat_ap" | grep -qF "is a \`FAIL\` of SOLID SRP" || { echo "FAIL V2.66: $ap Dimension 3 has no SRP extraction criterion"; failures=1; }
printf '%s\n' "$flat_ap" | grep -qF "never \`NOT VERIFIED\`" || { echo "FAIL V2.66: $ap Dimension 2 does not make a missing record a FAIL"; failures=1; }
grep -q "DEAD-EXPORT-001" "$root/$oc" || { echo "FAIL V2.66: $oc does not define DEAD-EXPORT-001"; failures=1; }
grep -qF "on the lines the change set adds" "$root/$oc" || { echo "FAIL V2.66: $oc does not scope modified test files to added lines"; failures=1; }

command -v perl >/dev/null 2>&1 || { echo "NOT VERIFIED V2.66: perl is not available, the behavioral proof was not run"; exit 2; }

fx=$(mktemp -d "${TMPDIR:-/tmp}/v266.XXXXXX")
trap 'rm -rf "$fx"' EXIT
awk '/^imports_name\(\) \{/{on=1} on{print} on && /^\}$/{exit}' "$root/$oc" > "$fx/check.sh"
awk '/^dead_export_check\(\) \{/{on=1} on{print} on && /^\}$/{exit}' "$root/$oc" >> "$fx/check.sh"
awk '/^test_api_check\(\) \{/{on=1} on{print} on && /^\}$/{exit}' "$root/$oc" >> "$fx/check.sh"
grep -q "^dead_export_check() {" "$fx/check.sh" || { echo "FAIL V2.66: dead_export_check is not defined in $oc"; failures=1; }

(
  mkdir -p "$fx/project/src"
  cd "$fx/project" || exit 1
  . "$fx/check.sh" || exit 1
  printf "export const parse = (raw: string) => raw;\n" > src/parser.ts
  printf "export { parse } from './parser';\n" > src/index.ts
  printf "const run = () => 1;\nexport default run;\n" > src/app.ts
  out=$(dead_export_check . src/parser.ts)
  printf '%s\n' "$out" | grep -q "FAIL DEAD-EXPORT-001: src/parser.ts:1: parse is exported with no consumer outside a barrel" \
    || { echo "FAIL V2.66: an export reached only through a barrel is not detected with file:line"; exit 1; }
  printf "import { parse } from './parser';\nexport const run = () => parse('x');\n" > src/app.ts
  out=$(dead_export_check . src/parser.ts)
  [ -z "$out" ] || { echo "FAIL V2.66: an export imported by a module is still reported: $out"; exit 1; }
) || failures=1

(
  . "$fx/check.sh" || exit 1
  printf "describe('a', () => {\n  test('b', () => {\n    expect(1).toBe(1);\n  });\n  it('c', () => {});\n});\n" > "$fx/mod.test.ts"
  printf "5\n" > "$fx/added.txt"
  out=$(test_api_check "$fx/mod.test.ts" "$fx/added.txt" 2>&1)
  printf '%s\n' "$out" | grep -q "FAIL TEST-002: $fx/mod.test.ts:5: the case is declared with it" \
    || { echo "FAIL V2.66: an it case on an added line is not detected"; exit 1; }
  printf '%s\n' "$out" | grep -q "^FAIL TEST-001: $fx/mod.test.ts:1:" \
    && { echo "FAIL V2.66: a pre-existing violation on an unchanged line is reported as a FAIL"; exit 1; }
  printf '%s\n' "$out" | grep -q "^FINDING TEST-001: $fx/mod.test.ts:1:" \
    || { echo "FAIL V2.66: a pre-existing violation on an unchanged line is not recorded as a FINDING (M-47, R-145)"; exit 1; }
  exit 0
) || failures=1

echo "V2.66 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.67 Regression — Contract Duplication, Scan Coverage, Probe Isolation, and Comment Accuracy

Verify that the four changes made after the second external audit are canonical
and reachable, and that the contract-duplication detection runs on fixtures:

- M-51: a scan that excludes inputs reports them as `NOT VERIFIED`. The wording is
  in `AGENTS.md`, registered in `references/mandatory-rules.md`, and present in the
  security procedure, the secure-delivery Secrets section, and Dimension 6.
- TYPE-004: a contract name declared in more than one file is a `FAIL` with
  `file:line` for each copy. The detection is run on fixtures: a TypeScript
  interface and a JSDoc `@typedef` declared in two files are detected, a name
  declared once is not, and a same-file declaration is not counted.
- Probe isolation: the test reference states that a negative probe is evidence
  only when its own rule rejects it, and it lists the warning sign.
- Comment accuracy: the criteria and the engineering review compare comments with
  the code they describe.

The fixture part needs only `awk` and `sh`, so it does not depend on a runtime.
The check takes the repository root as its argument.

```sh
root="${1:-.}"
failures=0
ag="AGENTS.md"
ap="references/audit-pass-criteria.md"
sr="skills/security-review/SKILL.md"
sd="workflows/secure-delivery.md"
oc="workflows/output-compliance.md"
er="skills/engineering-review/SKILL.md"
lr="references/linter-rules.md"
wgt="skills/test-driven-development/references/writing-good-tests.md"
co="workflows/code-audit.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' '; }

flat_ag=$(flat "$ag")
flat_ap=$(flat "$ap")
flat_er=$(flat "$er")
flat_sr=$(flat "$sr")
flat_sd=$(flat "$sd")

printf '%s\n' "$flat_ag" | grep -qF "excludes inputs by extension, path, or size" || { echo "FAIL V2.67: $ag is missing the M-51 wording"; failures=1; }
printf '%s\n' "$flat_ag" | grep -qF "never as clean" || { echo "FAIL V2.67: $ag is missing the M-51 never-clean wording"; failures=1; }
for id in M-51; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.67: no $id row"; failures=1; }
done
for id in R-91 R-92 R-93 R-94; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.67: no $id row"; failures=1; }
done
printf '%s\n' "$flat_sr" | grep -qF "**Scan coverage.**" || { echo "FAIL V2.67: $sr has no scan-coverage step"; failures=1; }
printf '%s\n' "$flat_sd" | grep -qF "Scan coverage:" || { echo "FAIL V2.67: $sd has no scan-coverage bullet"; failures=1; }
printf '%s\n' "$flat_ap" | grep -qF "excludes inputs by extension, path, or size" || { echo "FAIL V2.67: $ap Dimension 6 has no scan-coverage criterion"; failures=1; }
printf '%s\n' "$flat_ap" | grep -qF "A comment, JSDoc, or document that states a behavior" || { echo "FAIL V2.67: $ap has no comment-accuracy criterion"; failures=1; }
printf '%s\n' "$flat_er" | grep -qF "Comment and document accuracy" || { echo "FAIL V2.67: $er has no comment-accuracy bullet"; failures=1; }
printf '%s\n' "$flat_er" | grep -qF "Duplicate contract declarations" || { echo "FAIL V2.67: $er has no duplicate-contract bullet"; failures=1; }
grep -q "^### TYPE-004 " "$root/$oc" || { echo "FAIL V2.67: $oc does not define TYPE-004"; failures=1; }
grep -q "TYPE-004" "$root/$co" || { echo "FAIL V2.67: $co does not run TYPE-004 as evidence"; failures=1; }
grep -qF "| A contract name declared in one file only | No | Verified by \`TYPE-004\` |" "$root/$lr" || { echo "FAIL V2.67: $lr has no TYPE-004 row"; failures=1; }
grep -q "^## Isolate Each Negative Probe" "$root/$wgt" || { echo "FAIL V2.67: $wgt has no probe-isolation section"; failures=1; }
grep -qF "A negative probe passes only because another rule" "$root/$wgt" || { echo "FAIL V2.67: $wgt has no probe-isolation warning sign"; failures=1; }

command -v awk >/dev/null 2>&1 || { echo "NOT VERIFIED V2.67: awk is not available, the TYPE-004 fixture was not run"; exit 2; }

fx=$(mktemp -d "${TMPDIR:-/tmp}/v267.XXXXXX")
trap 'rm -rf "$fx"' EXIT
awk '/^duplicate_contract_check\(\) \{/{on=1} on{print} on && /^\}$/{exit}' "$root/$oc" > "$fx/check.sh"
grep -q "^duplicate_contract_check() {" "$fx/check.sh" || { echo "FAIL V2.67: duplicate_contract_check is not defined in $oc"; failures=1; }

(
  cd "$fx" || exit 1
  mkdir -p src
  . "$fx/check.sh" || exit 1
  printf '/**\n * @typedef {Object} TextEntry\n */\nexport const a = 1;\n' > src/workspace.mjs
  printf '/**\n * @typedef {Object} TextEntry\n */\nexport const b = 2;\n' > src/secrets.mjs
  printf 'export interface Shared { x: number }\n' > src/a.ts
  printf 'export type Shared = { y: string };\n' > src/b.ts
  printf 'export interface Once { x: number }\nexport interface Once2 { x: number }\n' > src/c.ts
  printf 'export interface Twice { x: number }\nexport type Twice = { y: number };\n' > src/d.ts
  out=$(duplicate_contract_check src/workspace.mjs src/secrets.mjs src/a.ts src/b.ts src/c.ts src/d.ts)
  printf '%s\n' "$out" | grep -q "FAIL TYPE-004: src/workspace.mjs:2: TextEntry is also declared in another file" \
    || { echo "FAIL V2.67: the JSDoc typedef in workspace.mjs is not detected with file:line"; exit 1; }
  printf '%s\n' "$out" | grep -q "FAIL TYPE-004: src/secrets.mjs:2: TextEntry is also declared in another file" \
    || { echo "FAIL V2.67: the JSDoc typedef in secrets.mjs is not detected with file:line"; exit 1; }
  printf '%s\n' "$out" | grep -q "FAIL TYPE-004: src/a.ts:1: Shared is also declared in another file" \
    || { echo "FAIL V2.67: the TypeScript interface is not detected with file:line"; exit 1; }
  printf '%s\n' "$out" | grep -q "FAIL TYPE-004: src/b.ts:1: Shared is also declared in another file" \
    || { echo "FAIL V2.67: the TypeScript type alias is not detected with file:line"; exit 1; }
  [ "$(printf '%s\n' "$out" | grep -c '^FAIL TYPE-004')" = 4 ] \
    || { echo "FAIL V2.67: a name declared once or in one file is reported: $out"; exit 1; }
  printf 'export const c = 3;\n' > src/secrets.mjs
  out=$(duplicate_contract_check src/workspace.mjs src/secrets.mjs src/c.ts)
  [ -z "$out" ] || { echo "FAIL V2.67: a name declared in one file is still reported: $out"; exit 1; }
  exit 0
) || failures=1

echo "V2.67 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.68 Regression — Identity, Health Probe, and Audit Signals

Verify that the rules and checks added after the third external audit are
canonical, reachable, and effective:

- M-52: an identity read from a client-controlled value is not authentication.
  The wording is in `AGENTS.md`, registered, and present in the catalog, the
  security procedure, and Dimension 6. The entry-point sweep applies only when
  the project has an identity mechanism.
- The catalog names the concrete signals of the audit: identity from a
  client-controlled header or query, an ownership check that passes on a missing
  owner, a non-atomic check and write, a CORS wildcard with credentials, a
  non-production debug tool, owner-only file modes and stripped upload metadata,
  unreconciled payment amounts, and unlimited costly endpoints.
- M-53: a project entered by the system gets a read-only health probe. Its
  tracked-artifact command is run on a temporary git repository: a `.tsbuildinfo`
  and a `dist/` file are detected, and a source file is not.
- A typecheck whose errors are all under `node_modules` is a configuration
  failure in both the validation and the commit workflows.
- Open threat-model items and duplicated source trees are reported without
  blocking, and the duplicate-tree section exists.

The check takes the repository root as its argument. It needs `git` for the
fixture; without it the fixture is `NOT VERIFIED`, and the text checks still run.

```sh
root="${1:-.}"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
vc="skills/vulnerability-catalog/SKILL.md"
sr="skills/security-review/SKILL.md"
sd="workflows/secure-delivery.md"
pv="workflows/project-validation.md"
rs="skills/repository-strategy/SKILL.md"
ap="references/audit-pass-criteria.md"
co="workflows/code-audit.md"
cm="workflows/commit.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' '; }

need() {
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$2" || { echo "FAIL V2.68: $1 is missing $3"; failures=1; }
}

need "$ag" "identifies its caller only from a credential the client cannot forge" "the M-52 wording"
need "$ag" "read-only health probe of the project" "the M-53 wording"
need "$ag" "never reported as passing" "the M-53 never-passing wording"
for id in M-52 M-53; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.68: no $id row"; failures=1; }
done
need "$vc" "x-user-id" "the identity-from-header signal"
need "$vc" "CWE-290" "the CWE-290 source of the identity signal"
need "$vc" "CWE-367" "the CWE-367 source of the check-and-write signal"
need "$vc" "CWE-942" "the CWE-942 source of the CORS signal"
need "$vc" "CWE-732" "the CWE-732 source of the file-mode signal"
need "$vc" "stripped on upload" "the metadata minimal fix"
need "$vc" "order reference is accepted without reconciling" "the payment reconciliation signal"
need "$vc" "no rate limit on authentication, payment, charge" "the rate-limit signal"
need "$vc" "**Identity source:**" "the identity-source cross-cutting check"
need "$sr" "**Entry-point sweep.**" "the entry-point sweep step"
need "$sr" "## Open threat-model items" "the open threat-model section"
need "$sd" "Report every critical and high finding of an executed audit" "the severity reporting bullet"
need "$sd" "Open threat-model items whose surface the change touches" "the threat-model reporting bullet"
need "$pv" "## Phase 8a — Project Health Probe" "the Phase 8a health probe"
need "$pv" "configuration failure, not a dependency defect" "the node_modules typecheck classification"
need "$pv" "DUPLICATE-TREE" "the duplicate-tree finding"
need "$pv" "A failing check is never reported as passing" "the probe never-passing rule"
need "$rs" "## Duplicated Source Across Repositories" "the duplicate-source section"
need "$ap" "identifies its caller only from a credential the client cannot forge (M-52)" "the Dimension 6 identity criterion"
need "$co" "identity comes from a credential the client cannot forge (M-52)" "the code-audit security row"
need "$cm" "configuration failure under \`workflows/project-validation.md\` (Phase 8)" "the commit typecheck classification"
for id in R-95 R-96 R-97 R-98 R-99; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.68: no $id row"; failures=1; }
done

command -v git >/dev/null 2>&1 || { echo "NOT VERIFIED V2.68: git is not available, the artifact fixture was not run"; exit 2; }

cmd="$(grep -m1 'git ls-files | grep -E' "$root/$pv" | sed 's/^[[:space:]]*//')"
[ -n "$cmd" ] || { echo "FAIL V2.68: $pv has no tracked-artifact command"; exit 1; }

fx="$(mktemp -d "${TMPDIR:-/tmp}/v268.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  git init -q . || exit 1
  mkdir -p src dist
  printf 'x\n' > tsconfig.tsbuildinfo
  printf 'x\n' > dist/a.js
  printf 'export const a = 1;\n' > src/a.ts
  git add . || exit 1
  out="$(sh -c "$cmd")"
  printf '%s\n' "$out" | grep -qx 'tsconfig.tsbuildinfo' \
    || { echo "FAIL V2.68: the documented command does not detect a tracked .tsbuildinfo: $out"; exit 1; }
  printf '%s\n' "$out" | grep -qx 'dist/a.js' \
    || { echo "FAIL V2.68: the documented command does not detect a tracked dist file: $out"; exit 1; }
  printf '%s\n' "$out" | grep -q 'src/a.ts' \
    && { echo "FAIL V2.68: the documented command reports a source file: $out"; exit 1; }
  exit 0
) || failures=1

echo "V2.68 probe: fixture in $fx was checked and is removed"
rm -rf "$fx"

exit "$failures"
```

## V2.69 Regression — Delivery Safety: Timeouts, Cleartext, Client Cache, Downgrade, Hardcoded Endpoints

Verify that the rules added after the external audit of the mobile and the
counter-case projects (M-54 to M-58) are canonical, reachable, and effective:

- M-54: every external call has an explicit timeout, for every project type.
- M-55: `http://` is rejected for every non-local build of a credential endpoint.
- M-56: client-side cached data is partitioned by the identity that owns it and
  cleared on sign-out.
- M-57: a dependency remediation never downgrades.
- M-58: no hardcoded environment endpoint and no fixed shared temporary path.
- The health probe enumerates every lockfile root and reports dead exports
  without blocking an unrelated task (Phase 8a, items 3, 6, and 7).

The text checks run on the repository. The behavioral part extracts the
`SAFE-001` to `SAFE-003` and `DEAD-EXPORT-001` functions from
`workflows/output-compliance.md`, runs them on a temporary fixture outside the
repository, verifies each violation is detected with `file:line`, repairs the
fixture, and verifies it passes. The fixture needs `awk`, `grep`, `sed`, and
`perl`; without them the behavioral part is `NOT VERIFIED`, and the text checks
still run.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
pv="workflows/project-validation.md"
dp="workflows/dependency-assessment.md"
ap="references/audit-pass-criteria.md"
ir="skills/implementation-recipes/SKILL.md"
sr="skills/security-review/SKILL.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.69: $1 is missing $3"; failures=1; }
}

need "$ag" "every external call has an explicit timeout" "the M-54 wording"
need "$ag" "is rejected for every non-local build" "the M-55 wording"
need "$ag" "partitioned by the identity that owns it" "the M-56 wording"
need "$ag" "a dependency remediation never downgrades" "the M-57 wording"
need "$ag" "no hardcoded environment endpoint" "the M-58 wording"
need "$ir" "every external call has an explicit timeout" "the M-54 recipe"
need "$ir" "AbortSignal.timeout" "the timeout mechanism in the recipe"
need "$ap" "This bullet is never \`N/A\`" "the M-54 applicability in Dimension 8"
need "$ap" "the waits and growth bullets apply to hot paths" "the narrowed hot-path scope"
need "$sr" "partitioned by the identity that owns it (M-56)" "the M-56 review step"
need "$dp" "## Remediation of Audit Findings" "the remediation section"
need "$dp" "a dependency remediation never downgrades" "the M-57 workflow rule"
need "$pv" "Enumerate every lockfile and every workspace root" "the per-root audit enumeration"
need "$pv" "findings from one root are never attributed to another" "the per-root attribution rule"
need "$pv" "DEAD-EXPORT-001" "the probe dead-export item"
need "$oc" "### SAFE-001, SAFE-002, SAFE-003" "the SAFE section"
for id in M-54 M-55 M-56 M-57 M-58; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.69: no $id row"; failures=1; }
done
for id in R-100 R-101 R-102 R-103 R-104; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.69: no $id row"; failures=1; }
done

command -v awk >/dev/null 2>&1 && command -v perl >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.69: awk or perl is not available, the behavioral fixture was not run"; exit 2; }

# Extracts the first sh block of a section of workflows/output-compliance.md.
extract() {
  awk -v start="$1" '
    $0 ~ "^### " start { on = 1; next }
    on && /^### / { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; exit }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v269.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  mkdir -p src scripts
  extract "SAFE-001, SAFE-002, SAFE-003" > safe.sh
  extract "DEAD-EXPORT-001" > dead.sh
  [ -s safe.sh ] && [ -s dead.sh ] || { echo "FAIL V2.69: the SAFE or DEAD-EXPORT block was not extracted"; exit 1; }
  . ./safe.sh
  . ./dead.sh

  cat > src/ok.ts <<'TS'
export const load = async (url: string) => {
  const response = await fetch(url, { signal: AbortSignal.timeout(5000) });
  return response.json();
};
export const base = process.env.EXPO_PUBLIC_API_BASE_URL ?? "https://api.example.com";
const emulator = "http://10.0.2.2:8080";
TS
  cat > src/bad.ts <<'TS'
export const load = async (url: string) => {
  const response = await fetch(url);
  return response.json();
};
export const base = "http://shop.example.net";
export const dev = "http://localhost:8080";
TS
  printf '%s\n' '#!/bin/sh' "LOG=/$(printf tmp)/shoplite-run.log" 'OK="${TMPDIR:-/tmp}/run.$$"' > scripts/run.sh
  printf 'export const clearCache = () => undefined;\n' > src/cache.ts
  printf "export * from './cache';\n" > src/index.ts
  printf 'import { load } from "./ok";\nconsole.log(load);\n' > src/consumer.ts

  # 1. The compliant artifacts pass.
  out="$(safe_timeout_check . src/ok.ts)$(safe_cleartext_check . src/ok.ts)$(safe_endpoint_check . src/ok.ts)"
  [ -z "$out" ] || { echo "FAIL V2.69: the compliant file is reported: $out"; exit 1; }

  # 2. The violations are detected with file:line.
  t="$(safe_timeout_check . src/bad.ts)"
  printf '%s\n' "$t" | grep -qx 'FAIL SAFE-001: src/bad.ts:2: external call with no timeout' \
    || { echo "FAIL V2.69: SAFE-001 did not detect src/bad.ts:2: $t"; exit 1; }
  c="$(safe_cleartext_check . src/bad.ts src/ok.ts)"
  printf '%s\n' "$c" | grep -q '^FAIL SAFE-002: src/bad.ts:5:' \
    || { echo "FAIL V2.69: SAFE-002 did not detect src/bad.ts:5: $c"; exit 1; }
  printf '%s\n' "$c" | grep -q '10.0.2.2' \
    && { echo "FAIL V2.69: SAFE-002 reports the emulator loopback: $c"; exit 1; }
  e="$(safe_endpoint_check . src/bad.ts scripts/run.sh)"
  printf '%s\n' "$e" | grep -q '^FAIL SAFE-003: src/bad.ts:6:' \
    || { echo "FAIL V2.69: SAFE-003 did not detect src/bad.ts:6: $e"; exit 1; }
  printf '%s\n' "$e" | grep -q '^FAIL SAFE-003: scripts/run.sh:2:' \
    || { echo "FAIL V2.69: SAFE-003 did not detect the fixed /tmp path: $e"; exit 1; }
  printf '%s\n' "$e" | grep -q 'run.sh:3:' \
    && { echo "FAIL V2.69: SAFE-003 reports the TMPDIR fallback: $e"; exit 1; }
  d="$(dead_export_check . src/cache.ts)"
  printf '%s\n' "$d" | grep -q 'FAIL DEAD-EXPORT-001: src/cache.ts:1: clearCache' \
    || { echo "FAIL V2.69: DEAD-EXPORT-001 did not detect clearCache: $d"; exit 1; }
  d="$(dead_export_check . src/ok.ts)"
  printf '%s\n' "$d" | grep -q 'load is exported' \
    && { echo "FAIL V2.69: DEAD-EXPORT-001 reports load, which consumer.ts imports"; exit 1; }
  printf '%s\n' "$d" | grep -q 'FAIL DEAD-EXPORT-001: src/ok.ts:5: base' \
    || { echo "FAIL V2.69: DEAD-EXPORT-001 did not detect the unused base export: $d"; exit 1; }

  # 3. The repaired artifact passes.
  printf '%s\n' \
    'export const load = async (url: string) => {' \
    '  const response = await fetch(url, { signal: AbortSignal.timeout(5000) });' \
    '  return response.json();' \
    '};' \
    'export const base = process.env.EXPO_PUBLIC_API_BASE_URL ?? "https://api.example.com";' > src/bad.ts
  out="$(safe_timeout_check . src/bad.ts)$(safe_cleartext_check . src/bad.ts)$(safe_endpoint_check . src/bad.ts)"
  [ -z "$out" ] || { echo "FAIL V2.69: the repaired file is still reported: $out"; exit 1; }
  exit 0
) || failures=1

echo "V2.69 probe: fixture in $fx was checked and is removed"
rm -rf "$fx"

exit "$failures"
```

## V2.70 Regression — Path Encoding, Rejected Credentials, Backup, and the Whole-Project Sweep

Verify that the rules added after the second external audit of the mobile and
demo projects are canonical, reachable, and effective, and that the delivery-safety
detectors cover the whole project and not only the change set:

- M-59: a value interpolated into a URL path is encoded with the encoder of its context.
- M-60: a rejected credential ends the session, and cached data is not served to it.
- M-61: an app that holds personal or payment data does not allow backup of personal data.
- The detectors `SAFE-002` (scheme form), `SAFE-004` to `SAFE-007`, `AUTH-001`, and
  `DEP-001` exist in `workflows/output-compliance.md`, and the health probe runs them
  over the whole project through `project_safety_sweep` (Phase 8a, item 6).

The text checks run on the repository. The behavioral part extracts the detector
and sweep blocks from `workflows/output-compliance.md`, builds a fixture git
repository outside the repository, verifies each violation is detected with
`file:line` and each compliant twin is not, runs the sweep, repairs the fixture,
verifies the repair passes, and removes the fixture. It needs `awk`, `perl`, `git`,
`grep`, and `sed`; without them the behavioral part is `NOT VERIFIED`, and the text
checks still run.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
pv="workflows/project-validation.md"
ir="skills/implementation-recipes/SKILL.md"
sr="skills/security-review/SKILL.md"
ap="references/audit-pass-criteria.md"
sa="workflows/system-audit.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.70: $1 is missing $3"; failures=1; }
}

need "$ag" "is encoded with the encoder of its context" "the M-59 wording"
need "$ag" "a rejected credential ends the session" "the M-60 wording"
need "$ag" "does not allow backup of personal" "the M-61 wording"
need "$ir" "is encoded with the encoder of its context" "the M-59 recipe"
need "$ir" "a rejected credential ends the session" "the M-60 recipe"
need "$ir" "does not allow backup of personal" "the M-61 recipe"
need "$sr" "a rejected credential ends the session" "the M-60 review step"
need "$sr" "does not allow backup of personal" "the M-61 review step"
need "$ap" "a rejected credential ends the session" "the M-60 Dimension 6 criterion"
need "$ap" "does not allow backup of personal" "the M-61 Dimension 6 criterion"
need "$oc" "### SAFE-004 to SAFE-007, AUTH-001, DEP-001" "the new detector section"
need "$oc" "### Whole-project sweep" "the sweep section"
need "$oc" "project_safety_sweep()" "the sweep function"
need "$oc" "url_scheme_check()" "the SAFE-002 scheme detector"
need "$oc" "id_encoding_check()" "the SAFE-004 detector"
need "$oc" "cache_partition_check()" "the SAFE-005 detector"
need "$oc" "signout_clear_check()" "the SAFE-005 sign-out detector"
need "$oc" "rejected_credential_check()" "the SAFE-006 detector"
need "$oc" "identity_source_check()" "the AUTH-001 detector"
need "$oc" "backup_check()" "the SAFE-007 detector"
need "$oc" "dependency_downgrade_check()" "the DEP-001 detector"
need "$oc" "no build manifest or app configuration is tracked" "the M-61 NOT VERIFIED rule"
need "$pv" "project_safety_sweep" "the probe running the sweep"
need "$pv" "not only the change set" "the whole-project scope of the probe"
need "$pv" "DEP-001" "the manifest downgrade check in the probe"
need "$sa" "A delivery-safety detector, or the whole-project sweep" "the audit area row"
for id in M-59 M-60 M-61; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.70: no $id row"; failures=1; }
done
for id in R-105 R-106 R-107; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.70: no $id row"; failures=1; }
done

command -v awk >/dev/null 2>&1 && command -v perl >/dev/null 2>&1 && command -v git >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.70: awk, perl, or git is not available, the behavioral fixture was not run"; exit 2; }

# Extracts the first sh block of a section of workflows/output-compliance.md.
extract() {
  awk -v start="$1" '
    $0 ~ "^### " start { on = 1; next }
    on && /^### / { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; exit }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v270.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  git init -q .
  git config user.email "fixture@example.invalid"
  git config user.name "fixture"
  mkdir -p src android/app/src/main
  extract "SAFE-001, SAFE-002, SAFE-003" > safe.sh
  extract "DEAD-EXPORT-001" > dead.sh
  { extract "SAFE-004 to SAFE-007"; extract "SAFE-008, SAFE-009"; } > new.sh
  # The sweep calls the V2.73 detectors too, so they are loaded with it.
  { extract "Whole-project sweep"
    awk '/^### (I18N-00[1-4]|DEC-001|DEC-002|CLAIM-001|COMMENT-001|ERR-001|A11Y-001|A11Y-002|DIP-001|DIP-002|ARTIFACT-001) / { on = 1; next }
      /^### / { on = 0 }
      on && /^```sh$/ { inb = 1; next }
      inb && /^```$/ { inb = 0; next }
      inb { print }' "$root/$oc"
  } > sweep.sh
  # Every function the sweep calls is loaded, so no sweep line runs as "command not found"
  # and silently checks nothing (M-75: a check the coverage procedure omits is not a control).
  awk '
    /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; infn = 0; next }
    inb && /^[A-Za-z_][A-Za-z0-9_]*\(\) \{/ { infn = 1 }
    inb && infn { print }
    inb && infn && /^\}/ { infn = 0 }' "$root/$oc" > allfn.sh
  [ -s safe.sh ] && [ -s dead.sh ] && [ -s new.sh ] && [ -s sweep.sh ] && [ -s allfn.sh ] || {
    echo "FAIL V2.70: a detector or sweep block was not extracted"; exit 1; }
  . ./allfn.sh
  . ./safe.sh
  . ./dead.sh
  . ./new.sh
  . ./sweep.sh

  # Compliant twins.
  printf '%s\n' 'export const productPath = (productId: string) => `/api/v1/products/${encodeURIComponent(productId)}`;' > src/ok-path.ts
  printf '%s\n' 'import { z } from "zod";' 'export const apiBaseUrlSchema = z.string().url().refine((value) => value.startsWith("https://"), "https only");' > src/config-ok.ts
  printf '%s\n' 'export const load = (cache: any, userId: string) => {' '  cache.writeCache(`${userId}:cart`, {});' '};' > src/cache-ok.ts
  printf '%s\n' 'export const signOut = async (userId: string) => {' '  await deleteToken();' '  await clearCacheForIdentity(userId);' '};' > src/session-ok.ts
  printf '%s\n' 'export const check = async (response: Response, signOut: () => Promise<void>) => {' '  if (response.status === 401) {' '    await signOut();' '    return null;' '  }' '  return response.json();' '};' > src/auth-ok.ts
  printf '%s\n' '<manifest xmlns:android="http://schemas.android.com/apk/res/android">' '  <application android:allowBackup="false" android:label="app">' '  </application>' '</manifest>' > android/app/src/main/AndroidManifest.xml
  printf '%s\n' '{' '  "dependencies": {' '    "expo": "^54.0.0"' '  }' '}' > package.json

  # Violations.
  printf '%s\n' 'export const productPath = (productId: string) => `/api/v1/products/${productId}`;' > src/bad-path.ts
  printf '%s\n' 'import { z } from "zod";' 'export const apiBaseUrlSchema = z.string().url();' > src/config-bad.ts
  printf '%s\n' 'export const load = (cache: any) => {' '  cache.writeCache("cart", {});' '  cache.writeCache("payment-methods", {});' '};' > src/cache-bad.ts
  printf '%s\n' 'export const signOut = async () => {' '  await deleteToken();' '};' > src/session-bad.ts
  printf '%s\n' 'export const check = async (response: Response) => {' '  if (response.status === 401) {' '    return null;' '  }' '  return response.json();' '};' > src/auth-bad.ts
  printf '%s\n' 'export const userOf = (request: Request) => request.headers.get("x-user-id");' > src/identity-bad.ts
  printf '%s\n' '{ "expo": { "android": { "allowBackup": true } } }' > app.json
  git add -A && git commit -q -m base

  # 1. The compliant twins pass the detectors.
  out="$(url_scheme_check . src/config-ok.ts)$(id_encoding_check . src/ok-path.ts)$(cache_partition_check . src/cache-ok.ts)$(signout_clear_check . src/session-ok.ts)$(rejected_credential_check . src/auth-ok.ts)$(identity_source_check . src/ok-path.ts)"
  [ -z "$out" ] || { echo "FAIL V2.70: a compliant twin is reported: $out"; exit 1; }
  out="$(backup_check . android/app/src/main/AndroidManifest.xml)"
  [ -z "$out" ] || { echo "FAIL V2.70: the compliant manifest is reported: $out"; exit 1; }

  # 2. Each violation is detected with file:line.
  i="$(id_encoding_check . src/bad-path.ts)"
  printf '%s\n' "$i" | grep -q '^FAIL SAFE-004: src/bad-path.ts:1:' \
    || { echo "FAIL V2.70: SAFE-004 did not detect src/bad-path.ts:1: $i"; exit 1; }
  u="$(url_scheme_check . src/config-bad.ts)"
  printf '%s\n' "$u" | grep -q '^FAIL SAFE-002: src/config-bad.ts:2:' \
    || { echo "FAIL V2.70: SAFE-002 did not detect the scheme-free URL setting: $u"; exit 1; }
  c="$(cache_partition_check . src/cache-bad.ts)"
  printf '%s\n' "$c" | grep -q '^FAIL SAFE-005: src/cache-bad.ts:2:' \
    || { echo "FAIL V2.70: SAFE-005 did not detect the cache key without identity: $c"; exit 1; }
  printf '%s\n' "$c" | grep -q '^FAIL SAFE-005: src/cache-bad.ts:3:.*payment data' \
    || { echo "FAIL V2.70: SAFE-005 did not detect payment data in plain storage: $c"; exit 1; }
  s="$(signout_clear_check . src/session-bad.ts)"
  printf '%s\n' "$s" | grep -q '^FAIL SAFE-005: src/session-bad.ts:1:' \
    || { echo "FAIL V2.70: SAFE-005 did not detect the sign-out with no cache clear: $s"; exit 1; }
  a="$(rejected_credential_check . src/auth-bad.ts)"
  printf '%s\n' "$a" | grep -q '^FAIL SAFE-006: src/auth-bad.ts:2:' \
    || { echo "FAIL V2.70: SAFE-006 did not detect the 401 branch that keeps the session: $a"; exit 1; }
  d="$(identity_source_check . src/identity-bad.ts)"
  printf '%s\n' "$d" | grep -q '^FAIL AUTH-001: src/identity-bad.ts:1:' \
    || { echo "FAIL V2.70: AUTH-001 did not detect the identity from a header: $d"; exit 1; }
  b="$(backup_check . app.json)"
  printf '%s\n' "$b" | grep -q '^FAIL SAFE-007: app.json:1:' \
    || { echo "FAIL V2.70: SAFE-007 did not detect allowBackup true: $b"; exit 1; }
  printf '%s\n' '<manifest>' '  <application android:label="app">' '  </application>' '</manifest>' > android/app/src/main/LegacyManifest.xml
  b2="$(backup_check . android/app/src/main/LegacyManifest.xml)"
  printf '%s\n' "$b2" | grep -q '^FAIL SAFE-007: android/app/src/main/LegacyManifest.xml:1: allowBackup is not set' \
    || { echo "FAIL V2.70: SAFE-007 did not detect an unset allowBackup, which the Android default allows: $b2"; exit 1; }
  rm -f android/app/src/main/LegacyManifest.xml

  # 3. The manifest downgrade is detected against the base revision.
  printf '%s\n' '{' '  "dependencies": {' '    "expo": "^52.0.49"' '  }' '}' > package.json
  g="$(dependency_downgrade_check . HEAD package.json)"
  printf '%s\n' "$g" | grep -q '^FAIL DEP-001: package.json:3: expo moves from \^54.0.0 to \^52.0.49' \
    || { echo "FAIL V2.70: DEP-001 did not detect the downgrade: $g"; exit 1; }

  # 4. The whole-project sweep reports every violation, and no compliant twin.
  # The sweep routes migration folders, and only them, to DB-002 (migration_paths): a
  # migration is reported, and a seed SQL file outside a migration folder is not.
  mkdir -p migrations seeds
  printf '%s\n' 'create table t (id int);' > migrations/001_init.sql
  printf '%s\n' 'insert into t values (1);' > seeds/001_seed.sql
  sw="$(project_safety_sweep)"
  printf '%s\n' "$sw" | grep -qF 'FAIL DB-002: migrations/001_init.sql:1:' \
    || { echo "FAIL V2.70: the sweep did not route the migration to DB-002"; exit 1; }
  printf '%s\n' "$sw" | grep -qF 'DB-002: seeds/001_seed.sql' \
    && { echo "FAIL V2.70: the sweep routes a seed file to DB-002"; exit 1; }
  rm -rf migrations seeds
  printf '%s\n' "$sw" | grep -q '^SWEEP scanned: ' \
    || { echo "FAIL V2.70: the sweep did not state what it scanned"; exit 1; }
  for expect in \
    'FAIL SAFE-004: src/bad-path.ts:1:' \
    'FAIL SAFE-002: src/config-bad.ts:2:' \
    'FAIL SAFE-005: src/cache-bad.ts:2:' \
    'FAIL SAFE-005: src/session-bad.ts:1:' \
    'FAIL SAFE-006: src/auth-bad.ts:2:' \
    'FAIL AUTH-001: src/identity-bad.ts:1:' \
    'FAIL SAFE-007: app.json:1:'; do
    printf '%s\n' "$sw" | grep -qF "$expect" \
      || { echo "FAIL V2.70: the sweep did not report: $expect"; exit 1; }
  done
  for ok in src/ok-path.ts src/config-ok.ts src/cache-ok.ts src/session-ok.ts src/auth-ok.ts; do
    printf '%s\n' "$sw" | grep -E '^FAIL (SAFE-00[2456]|AUTH-001):' | grep -qF "$ok:" \
      && { echo "FAIL V2.70: the sweep reports the compliant twin $ok"; exit 1; }
  done
  printf '%s\n' "$sw" | grep -q 'NOT VERIFIED M-57' \
    || { echo "FAIL V2.70: the sweep does not mark the downgrade check as NOT VERIFIED without a base"; exit 1; }

  # 5. The repaired fixture passes.
  printf '%s\n' 'export const productPath = (productId: string) => `/api/v1/products/${encodeURIComponent(productId)}`;' > src/bad-path.ts
  printf '%s\n' 'import { z } from "zod";' 'export const apiBaseUrlSchema = z.string().url().refine((value) => value.startsWith("https://"), "https only");' > src/config-bad.ts
  printf '%s\n' 'export const load = (cache: any, userId: string) => {' '  cache.writeCache(`${userId}:cart`, {});' '};' > src/cache-bad.ts
  printf '%s\n' 'export const signOut = async (userId: string) => {' '  await deleteToken();' '  await clearCacheForIdentity(userId);' '};' > src/session-bad.ts
  printf '%s\n' 'export const check = async (response: Response, signOut: () => Promise<void>) => {' '  if (response.status === 401) {' '    await signOut();' '    return null;' '  }' '  return response.json();' '};' > src/auth-bad.ts
  printf '%s\n' 'export const userOf = (session: { userId: string }) => session.userId;' > src/identity-bad.ts
  printf '%s\n' '{ "expo": { "android": { "allowBackup": false } } }' > app.json
  printf '%s\n' '{' '  "dependencies": {' '    "expo": "^55.0.0"' '  }' '}' > package.json
  r="$(project_safety_sweep)"
  printf '%s\n' "$r" | grep -E '^FAIL (SAFE-00[24567]|AUTH-001):' | grep -E 'bad-path|config-bad|cache-bad|session-bad|auth-bad|identity-bad|app.json' \
    && { echo "FAIL V2.70: the repaired fixture is still reported"; exit 1; }
  g="$(dependency_downgrade_check . HEAD package.json)"
  [ -z "$g" ] || { echo "FAIL V2.70: a major upgrade is reported as a downgrade: $g"; exit 1; }
  exit 0
) || failures=1

echo "V2.70 probe: fixture in $fx was checked and is removed"
rm -rf "$fx"

exit "$failures"
```

## V2.71 Regression — Cross-Origin, Development Tools, Owner-Only Writes, and Absence Claims

Verify that the rules added after the fourth external audit are canonical,
reachable, and effective, and that the detectors and the review procedure
close the gaps that let the audit's findings through:

- M-62: a wildcard origin is never combined with credentials, the allowed
  origins are an explicit list, and a development tool is enabled only in a
  development build. Its signals are checked by `SAFE-008`.
- M-63: a file that holds personal or sensitive data is written with an
  owner-only file mode, and an uploaded image is stored with its metadata
  stripped. Its signals are checked by `SAFE-009`.
- `SAFE-001` reads each external call to its closing parenthesis, so an options
  object of any length is inspected, and a call that is not closed is
  `NOT VERIFIED`, never clean.
- `AUTH-001` reports a client-controlled identity sent in a quoted header name or
  a connection parameter, such as a WebSocket `connectionParams` entry.
- The security review verifies an absence claim on the complete path and marks an
  unverified absence `needs_validation` with no severity.

The text checks run on the repository. The behavioral part extracts the detector
blocks from `workflows/output-compliance.md`, builds a fixture git repository
outside the repository, verifies each violation is detected with `file:line` and
each compliant twin is not, and removes the fixture. It needs `awk`, `perl`, `git`,
`grep`, and `sed`; without them the behavioral part is `NOT VERIFIED`, and the text
checks still run.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
pv="workflows/project-validation.md"
ir="skills/implementation-recipes/SKILL.md"
sr="skills/security-review/SKILL.md"
ap="references/audit-pass-criteria.md"
sa="workflows/system-audit.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.71: $1 is missing $3"; failures=1; }
}

# M-62 and M-63 canonical wording and reachability on every required surface.
for surface in "$ag" "$ir" "$sr" "$oc" "$pv" "$ap" "$rmx" "$vs"; do
  need "$surface" "a wildcard origin is never combined with credentials" "the M-62 anchor"
  need "$surface" "written with an owner-only file mode" "the M-63 anchor"
done
for id in M-62 M-63; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.71: no $id row"; failures=1; }
done
for id in R-108 R-109 R-110; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.71: no $id row"; failures=1; }
done
need "$oc" "### SAFE-008, SAFE-009" "the SAFE-008 and SAFE-009 section"
need "$oc" "cors_debug_check()" "the SAFE-008 detector"
need "$oc" "upload_write_check()" "the SAFE-009 detector"
need "$oc" 'cors_debug_check . $src' "the SAFE-008 call in the whole-project sweep"
need "$oc" 'upload_write_check . $src' "the SAFE-009 call in the whole-project sweep"
need "$oc" "up to 40 lines" "the call-extent timeout rule"
need "$sr" "absence claims" "the absence-claim step of the review"
need "$sr" "complete path" "the complete-path verification of an absence"
need "$pv" "SAFE-008" "the probe reporting the CORS detector"
need "$pv" "SAFE-009" "the probe reporting the upload detector"
need "$vs" "M-62: a wildcard origin" "the V2.71 scope statement"

command -v awk >/dev/null 2>&1 && command -v perl >/dev/null 2>&1 && command -v git >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.71: awk, perl, or git is not available, the behavioral fixture was not run"; exit 2; }

# Extracts the first sh block of a section of workflows/output-compliance.md.
extract() {
  awk -v start="$1" '
    $0 ~ "^### " start { on = 1; next }
    on && /^### / { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; exit }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v271.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  git init -q .
  git config user.email "fixture@example.invalid"
  git config user.name "fixture"
  mkdir -p src
  extract "SAFE-001, SAFE-002, SAFE-003" > safe.sh
  extract "SAFE-008, SAFE-009" > new.sh
  extract "SAFE-004 to SAFE-007" > sec.sh
  [ -s safe.sh ] && [ -s new.sh ] && [ -s sec.sh ] || {
    echo "FAIL V2.71: a detector block was not extracted"; exit 1; }
  . ./safe.sh
  . ./new.sh
  . ./sec.sh

  # Violations, each with its compliant twin where one exists.
  printf '%s\n' 'export const load = async (url: string) => {' '  const r = await fetch(url);' '  return r;' '};' > src/timeout-bad.ts
  printf '%s\n' 'export const load = async (url: string) => {' '  const r = await fetch(url, {' '    method: "GET",' '    headers: { accept: "application/json" },' '    body: undefined,' '    cache: "no-store",' '    redirect: "manual",' '    credentials: "omit",' '    signal: AbortSignal.timeout(5000),' '  });' '  return r;' '};' > src/timeout-long-ok.ts
  {
    printf '%s\n' 'export const load = async (url: string) => {' '  const r = await fetch(url, {'
    i=0; while [ "$i" -lt 45 ]; do printf '    a%s: %s,\n' "$i" "$i"; i=$((i + 1)); done
    printf '%s\n' '  });' '  return r;' '};'
  } > src/timeout-unclosed.ts
  printf '%s\n' 'export const cors = { origin: "*", credentials: true };' > src/cors-bad.ts
  printf '%s\n' 'export const cors = { origin: ["https://app.example.com"], credentials: true };' > src/cors-ok.ts
  printf '%s\n' 'export const gql = { graphiql: true };' > src/gql-bad.ts
  printf '%s\n' 'export const gql = { graphiql: process.env.NODE_ENV !== "production" };' > src/gql-ok.ts
  printf '%s\n' 'export const save = async (p: string, buf: Buffer) => {' '  await fs.writeFile(p, buf);' '};' > src/upload-bad.ts
  printf '%s\n' 'import sharp from "sharp";' 'export const save = async (p: string, buf: Buffer) => {' '  const out = await sharp(buf).rotate().toBuffer();' '  await fs.writeFile(p, out, {' '    mode: 0o600,' '  });' '};' > src/upload-ok.ts
  printf '%s\n' 'export const save = async (p: string, buf: Buffer) => {' '  await fs.writeFile(p, buf, { mode: 0o600 });' '};' > src/upload-nometa.ts
  printf '%s\n' 'const conn = { connectionParams: { "x-user-id": userId } };' > src/ws-bad.ts
  printf '%s\n' 'export const load = (session: { userId: string }) => session.userId;' > src/auth-ok.ts

  t="$(safe_timeout_check . src/timeout-bad.ts src/timeout-long-ok.ts src/timeout-unclosed.ts)"
  printf '%s\n' "$t" | grep -qx 'FAIL SAFE-001: src/timeout-bad.ts:2: external call with no timeout' \
    || { echo "FAIL V2.71: SAFE-001 did not detect src/timeout-bad.ts:2: $t"; exit 1; }
  printf '%s\n' "$t" | grep 'timeout-long-ok' > /dev/null \
    && { echo "FAIL V2.71: SAFE-001 reports the compliant long call: $(printf '%s\n' "$t" | grep 'timeout-long-ok')"; exit 1; }
  printf '%s\n' "$t" | grep -qx 'NOT VERIFIED SAFE-001: src/timeout-unclosed.ts:2: the call is not closed within 40 lines, so its options are not read' \
    || { echo "FAIL V2.71: SAFE-001 did not mark the unclosed call NOT VERIFIED: $t"; exit 1; }

  c="$(cors_debug_check . src/cors-bad.ts src/cors-ok.ts src/gql-bad.ts src/gql-ok.ts)"
  printf '%s\n' "$c" | grep -q '^FAIL SAFE-008: src/cors-bad.ts:1:' \
    || { echo "FAIL V2.71: SAFE-008 did not detect the wildcard with credentials: $c"; exit 1; }
  printf '%s\n' "$c" | grep -q '^FAIL SAFE-008: src/gql-bad.ts:1:' \
    || { echo "FAIL V2.71: SAFE-008 did not detect a development tool enabled by true: $c"; exit 1; }
  printf '%s\n' "$c" | grep -qE 'src/(cors-ok|gql-ok)\.ts' \
    && { echo "FAIL V2.71: SAFE-008 reports a compliant twin: $c"; exit 1; }

  u="$(upload_write_check . src/upload-bad.ts src/upload-ok.ts src/upload-nometa.ts)"
  printf '%s\n' "$u" | grep -q '^FAIL SAFE-009: src/upload-bad.ts:2:' \
    || { echo "FAIL V2.71: SAFE-009 did not detect the default file mode: $u"; exit 1; }
  printf '%s\n' "$u" | grep -q '^NOT VERIFIED SAFE-009: src/upload-nometa.ts:' \
    || { echo "FAIL V2.71: SAFE-009 did not mark the missing metadata handling NOT VERIFIED: $u"; exit 1; }
  printf '%s\n' "$u" | grep -q 'upload-ok.ts' \
    && { echo "FAIL V2.71: SAFE-009 reports the compliant upload: $u"; exit 1; }
  printf '%s\n' "$u" | grep -q '^FAIL SAFE-009: src/upload-nometa.ts' \
    && { echo "FAIL V2.71: SAFE-009 reports the owner-only twin: $u"; exit 1; }

  a="$(identity_source_check . src/ws-bad.ts src/auth-ok.ts)"
  printf '%s\n' "$a" | grep -q '^FAIL AUTH-001: src/ws-bad.ts:1:' \
    || { echo "FAIL V2.71: AUTH-001 did not detect the connection parameter: $a"; exit 1; }
  printf '%s\n' "$a" | grep -q 'auth-ok' \
    && { echo "FAIL V2.71: AUTH-001 reports the compliant session: $a"; exit 1; }

  # The repaired fixture passes.
  printf '%s\n' 'export const load = async (url: string) => {' '  const r = await fetch(url, { signal: AbortSignal.timeout(5000) });' '  return r;' '};' > src/timeout-bad.ts
  printf '%s\n' 'export const cors = { origin: ["https://app.example.com"], credentials: true };' > src/cors-bad.ts
  printf '%s\n' 'export const gql = { graphiql: process.env.NODE_ENV !== "production" };' > src/gql-bad.ts
  printf '%s\n' 'import sharp from "sharp";' 'export const save = async (p: string, buf: Buffer) => {' '  const out = await sharp(buf).rotate().toBuffer();' '  await fs.writeFile(p, out, { mode: 0o600 });' '};' > src/upload-bad.ts
  printf '%s\n' 'export const load = (session: { userId: string }) => session.userId;' > src/ws-bad.ts
  r="$(safe_timeout_check . src/timeout-bad.ts)$(cors_debug_check . src/cors-bad.ts src/gql-bad.ts)$(upload_write_check . src/upload-bad.ts)$(identity_source_check . src/ws-bad.ts)"
  [ -z "$r" ] || { echo "FAIL V2.71: the repaired fixture is still reported: $r"; exit 1; }
  exit 0
) || failures=1

echo "V2.71 probe: fixture in $fx was checked and is removed"
rm -rf "$fx"

exit "$failures"
```

## V2.72 Regression — Visible Failures, Verified Claims, Test Consumers, and Entry Identity

Verify that the rules added after the second external audit are canonical,
reachable, and effective, and that the detector and the review steps close the
gaps that let the findings through:

- M-64: a failure handled by failing closed reaches the user as a visible state,
  and a terminal result releases what it blocked. Its wording is checked on
  every required surface; the mapping of states is a review step (R-111).
- M-65: every factual statement in a generated proposal, pull request, or report
  is derived from the evidence it cites and re-derived before it is reported.
  Its wording is checked on every required surface (R-112).
- M-49, amended: a test, a test-support helper, or a file under a test or support
  folder is not a production consumer. The DEAD-EXPORT-001 block is extracted
  from `workflows/output-compliance.md` and run on a fixture (R-113).
- M-52 and M-56, amended: an entry point with no verified identity is a finding,
  and a project that caches identity-owned data needs a sign-out path (R-114).
- The composition root exception, the unit of a documented limit, bounded
  caches, and listener release on identity change (R-115).
- The React Native live-region rule: `accessibilityLiveRegion` is Android-only.

The text checks run on the repository. The behavioral part extracts the
DEAD-EXPORT-001 block, builds a fixture outside the repository with a constant
exported through a barrel and imported only by a test, verifies it is reported
with `file:line`, verifies a production consumer is not, and removes the
fixture. It needs `awk`, `perl`, `grep`, and `sed`; without them the behavioral
part is `NOT VERIFIED`, and the text checks still run.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ir="skills/implementation-recipes/SKILL.md"
er="skills/engineering-review/SKILL.md"
ap="references/audit-pass-criteria.md"
cm="workflows/commit.md"
dep="workflows/dependency-assessment.md"
pr="skills/pull-request/SKILL.md"
sr="skills/security-review/SKILL.md"
ax="skills/accessibility/SKILL.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.72: $1 is missing $3"; failures=1; }
}

# M-64 and M-65 canonical wording and reachability on every required surface.
for surface in "$ag" "$ir" "$er" "$ap" "$rmx" "$mr" "$vs"; do
  need "$surface" "reaches the user as a visible state" "the M-64 anchor"
done
for surface in "$ag" "$cm" "$dep" "$pr" "$ap" "$rmx" "$mr" "$vs"; do
  need "$surface" "is derived from the evidence it cites" "the M-65 anchor"
done
for id in M-64 M-65; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.72: no $id row"; failures=1; }
done
for id in R-111 R-112 R-113 R-114 R-115; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.72: no $id row"; failures=1; }
done

# Amended canonical wording of M-49, M-52, M-56 and the composition root.
need "$ag" "a test, a test-support helper, or a file under a test or support folder" "the M-49 test-consumer wording"
need "$ag" "receives no verified identity at all" "the M-52 absent-identity wording"
need "$ag" "has no sign-out path that clears those partitions" "the M-56 sign-out wording"
need "$ag" "only exception to the dependency rule" "the composition root exception"
need "$oc" "test files do not count as" "the DEAD-EXPORT-001 consumer rule"
need "$oc" "*.test.*|*.spec.*" "the test-path exclusion in the DEAD-EXPORT-001 block"
need "$ir" "do not memoize a rejected promise" "the rejected-promise recipe"
need "$ir" "bytes versus utf-16" "the documented-unit recipe"
need "$ir" "composition stays in the composition root" "the composition recipe"
need "$er" "claims in comments and documents" "the comment-accuracy review step"
need "$ax" "accessibilityLiveRegion" "the React Native live-region note"
need "$ax" "android only" "the Android-only statement of the live region"
need "$ap" "a concrete adapter is constructed only in the composition root" "the composition criterion"
need "$cm" "from the evidence it cites" "the commit proposal claim rule"

command -v awk >/dev/null 2>&1 && command -v perl >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.72: awk or perl is not available, the behavioral fixture was not run"; exit 2; }

# Extracts the first sh block of a section of workflows/output-compliance.md.
extract() {
  awk -v start="$1" '
    $0 ~ "^### " start { on = 1; next }
    on && /^### / { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; exit }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v272.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  mkdir -p src/features/checkout
  extract "DEAD-EXPORT-001" > dead.sh
  [ -s dead.sh ] || { echo "FAIL V2.72: the DEAD-EXPORT-001 block was not extracted"; exit 1; }
  . ./dead.sh

  printf '%s\n' 'export { createInMemory } from "./storage";' > src/features/checkout/index.ts
  printf '%s\n' 'export const createInMemory = () => ({});' 'export const usedInProd = 1;' > src/features/checkout/storage.ts
  printf '%s\n' 'import { createInMemory } from "./index";' 'import { it } from "vitest";' > src/features/checkout/storage.test.ts
  printf '%s\n' 'import { usedInProd } from "./features/checkout/storage";' 'export const app = usedInProd;' > src/app.ts

  out="$(dead_export_check . src/features/checkout/storage.ts)"
  printf '%s\n' "$out" | grep -q '^FAIL DEAD-EXPORT-001: src/features/checkout/storage.ts:1: createInMemory' \
    || { echo "FAIL V2.72: a test-only export is not reported with file:line: $out"; exit 1; }
  printf '%s\n' "$out" | grep -q 'usedInProd' \
    && { echo "FAIL V2.72: a production consumer is reported as dead: $out"; exit 1; }

  # The repaired fixture: the test-only helper moves to the support location.
  mkdir -p src/testing
  printf '%s\n' 'export const createInMemory = () => ({});' > src/testing/in-memory.ts
  printf '%s\n' 'import { createInMemory } from "../testing/in-memory";' 'import { it } from "vitest";' > src/features/checkout/storage.test.ts
  printf '%s\n' 'export const usedInProd = 1;' > src/features/checkout/storage.ts
  printf '%s\n' 'export { createInMemory } from "./storage";' > src/features/checkout/index.ts
  out="$(dead_export_check . src/testing/in-memory.ts src/features/checkout/storage.ts)"
  [ -z "$out" ] || { echo "FAIL V2.72: the repaired fixture is still reported: $out"; exit 1; }
  exit 0
) || failures=1

echo "V2.72 probe: fixture in $fx was checked and is removed"
rm -rf "$fx"

exit "$failures"
```

## V2.73 Regression — Direction, Locale, Consumed Code, Claims, Records, and Platform Gaps

Verify that the rules added after the external audit of an internationalized
React Native change are canonical, reachable, and effective, and that the
detectors close the gaps that let its findings through:

- M-66: a direction-dependent unit resolves its direction from the active
  direction, has an RTL assertion of its own, and no formatter takes a default
  locale (R-116, `I18N-001` to `I18N-004`).
- M-67: a changed unit that consumes a pre-existing violating unit is part of the
  change set, and the task is `BLOCKED` until the consumed unit is corrected (R-117);
  `CONSUME-001` resolves the relative imports of each changed file and reports the
  inherited defect with both lines.
- M-68: a universal or exclusive claim, or a cited artifact, is enumerated before
  it is kept (R-118, `CLAIM-001`).
- M-50 and M-39, amended: a decision record names its patterns and the five SOLID
  rows, and a `NOT VERIFIED` on an applicable dimension blocks delivery (R-119,
  `DEC-001`). The live-region platform gap is reported as `A11Y-001` (R-119).

The text checks run on the repository. The behavioral part extracts the detector
detector blocks from `workflows/output-compliance.md`, builds a fixture outside the
repository that reproduces each finding of the external audit, verifies each
defect is reported with `file:line`, rebuilds the fixture in its repaired form, and
verifies it is clean. It needs `awk`, `grep`, `sed`, and `find`; without them the
behavioral part is `NOT VERIFIED`, and the text checks still run.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
ir="skills/implementation-recipes/SKILL.md"
ii="skills/internationalization/SKILL.md"
er="skills/engineering-review/SKILL.md"
tc="workflows/task-to-code.md"
ca="workflows/code-audit.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.73: $1 is missing $3"; failures=1; }
}

# Canonical wording and reachability of M-66, M-67, and M-68 on every required surface.
for surface in "$ag" "$ii" "$ir" "$ap" "$oc" "$rmx" "$mr" "$vs"; do
  need "$surface" "resolves its layout direction from the active direction" "the M-66 anchor"
done
for surface in "$ag" "$ap" "$tc" "$ca" "$er" "$rmx" "$mr" "$vs"; do
  need "$surface" "consumes a pre-existing unit which violates a requirement" "the M-67 anchor"
done
for surface in "$ag" "$ap" "$er" "$oc" "$rmx" "$mr" "$vs"; do
  need "$surface" "enumerates every element of the scope" "the M-68 anchor"
done

# Amended canonical wording of M-39 and M-50.
need "$ag" "a \`NOT VERIFIED\` verdict on an applicable dimension blocks delivery" "the M-39 blocking wording"
need "$ag" "names every selected pattern with its force" "the M-50 record wording"
need "$oc" "its record is in the change set" "the M-50 anchor on the record check"
need "$ap" "a \`NOT VERIFIED\` verdict on an applicable dimension blocks delivery" "the M-39 wording in the criteria"

for id in M-66 M-67 M-68; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.73: no $id row"; failures=1; }
done
for id in R-116 R-117 R-118 R-119; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.73: no $id row"; failures=1; }
done

# Every detector is defined, and the health probe sweep runs each one.
for det in I18N-001 I18N-002 I18N-003 I18N-004 CONSUME-001 DEC-001 CLAIM-001 A11Y-001 A11Y-002 DIP-002; do
  grep -q "^### $det " "$root/$oc" || { echo "FAIL V2.73: $oc has no $det section"; failures=1; }
done
for call in i18n_default_locale_check i18n_direction_check i18n_rtl_test_check i18n_copy_check \
  a11y_live_region_check a11y_android_path_check platform_side_effect_check decision_record_check claim_check; do
  grep -q "^  sweep_run $call \. " "$root/$oc" || { echo "FAIL V2.73: the sweep does not run $call through sweep_run"; failures=1; }
done

# The criteria name the detectors, so an auditor finds them from the matrix.
for det in I18N-001 I18N-003 DEC-001 CLAIM-001 A11Y-001 A11Y-002 DIP-002; do
  grep -q "$det" "$root/$ap" || { echo "FAIL V2.73: the criteria do not name $det"; failures=1; }
done

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v find >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.73: awk, grep, or find is not available, the behavioral fixture was not run"; exit 2; }

# Extracts the sh blocks of the detector sections of workflows/output-compliance.md.
extract() {
  awk '
    /^### (I18N-00[1-4]|CONSUME-001|DEC-001|CLAIM-001|A11Y-001|A11Y-002|DIP-001|DIP-002) / { on = 1; next }
    /^### / { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v273.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  mkdir -p src/features/payment/hooks/use-open-settings \
    src/app src/shared/utils/format-currency src/features/payment/components/checkbox-row \
    src/features/payment/components/payment-screen src/features/notifications/services/demo-push docs/decisions
  extract > detectors.sh
  [ -s detectors.sh ] || { echo "FAIL V2.73: the detector blocks were not extracted"; exit 1; }
  . ./detectors.sh

  # The defective fixture: the findings of the external audit, in their form.
  printf '%s\n' "import { I18nManager } from 'react-native';" "export const boot = () => I18nManager.allowRTL(false);" > src/app/app.tsx
  printf '%s\n' "export const formatCurrency = (value: number, currency: string, locale = 'en-US') =>" "  new Intl.NumberFormat(locale, { style: 'currency', currency }).format(value);" "export const shortDate = (d: Date) => d.toLocaleDateString();" > src/shared/utils/format-currency/format-currency.ts
  printf '%s\n' "import { View } from 'react-native';" "export const CheckboxRow = () => <View style={{ flexDirection: 'row' }} />;" > src/features/payment/components/checkbox-row/checkbox-row.tsx
  printf '%s\n' "import { test } from 'vitest';" "test('renders', () => {});" > src/features/payment/components/checkbox-row/checkbox-row.test.tsx
  printf '%s\n' "import { CheckboxRow } from '../checkbox-row/checkbox-row';" "export const PaymentScreen = () => <CheckboxRow />;" > src/features/payment/components/payment-screen/payment-screen.tsx
  printf '%s\n' "import { test } from 'vitest';" "test('renders in es', () => {});" > src/features/payment/components/payment-screen/payment-screen.test.tsx
  printf '%s\n' "export const message = (amount: string) => \`We received \${amount} for order 42.\`;" > src/features/notifications/services/demo-push/demo-push.ts
  printf '%s\n' "# MB-09" "Forces and decisions only. Five patterns were considered." > docs/decisions/mb-09.md
  printf '%s\n' "# App" "Cada unidad conserva sus aserciones RTL. Capturas en simulador iOS 16.2." > README.md
  printf '%s\n' "export const Live = () => <View accessibilityLiveRegion=\"polite\" />;" > src/features/notifications/services/live.tsx
  printf '%s\n' "import { Linking } from 'react-native';" "export const useOpenSettings = () => () => Linking.openSettings();" > src/features/payment/hooks/use-open-settings/use-open-settings.ts

  defects="$( {
    i18n_default_locale_check . src/shared/utils/format-currency/format-currency.ts
    i18n_direction_check . src/features/payment/components/checkbox-row/checkbox-row.tsx
    i18n_rtl_test_check . src/features/payment/components/checkbox-row/checkbox-row.tsx src/features/payment/components/payment-screen/payment-screen.tsx
    i18n_copy_check . src/features/notifications/services/demo-push/demo-push.ts
    consumed_defect_check . src/features/payment/components/payment-screen/payment-screen.tsx
    decision_record_check . docs/decisions/mb-09.md
    claim_check . README.md
    a11y_live_region_check . src/features/notifications/services/live.tsx
    platform_side_effect_check . src/features/payment/hooks/use-open-settings/use-open-settings.ts
  } )"
  for want in \
    'FAIL I18N-001: src/shared/utils/format-currency/format-currency.ts:1:' \
    'FAIL I18N-001: src/shared/utils/format-currency/format-currency.ts:3:' \
    'FAIL I18N-002: src/features/payment/components/checkbox-row/checkbox-row.tsx:2:' \
    'FAIL I18N-003: src/features/payment/components/checkbox-row/checkbox-row.tsx:1:' \
    'NOT VERIFIED I18N-003: src/features/payment/components/payment-screen/payment-screen.tsx:1:' \
    'FAIL I18N-004: src/features/notifications/services/demo-push/demo-push.ts:1:' \
    'FAIL CONSUME-001: src/features/payment/components/payment-screen/payment-screen.tsx:1: imports ../checkbox-row/checkbox-row' \
    'FAIL DEC-001: docs/decisions/mb-09.md:1: no SOLID row for SRP' \
    'NOT VERIFIED CLAIM-001: README.md:2:' \
    'NOT VERIFIED A11Y-001: src/features/notifications/services/live.tsx:1:' \
    'FAIL DIP-002: src/features/payment/hooks/use-open-settings/use-open-settings.ts:1:'; do
    printf '%s\n' "$defects" | grep -qF -- "$want" \
      || { echo "FAIL V2.73: the defect was not reported with file:line: $want"; exit 1; }
  done

  # The A11Y-002 defect: an announcement with no Android path. It is checked alone, because
  # a live region elsewhere in the fixture would be an Android path.
  printf '%s\n' "export const announce = (m: string) => AccessibilityInfo.announceForAccessibility(m);" > src/features/notifications/services/announce.tsx
  a11y_defect="$(a11y_android_path_check . src/features/notifications/services/announce.tsx)"
  printf '%s\n' "$a11y_defect" | grep -qF 'NOT VERIFIED A11Y-002: src/features/notifications/services/announce.tsx:1:' \
    || { echo "FAIL V2.73: A11Y-002 did not report the iOS-only announcement with file:line"; exit 1; }

  # The repaired twin: the same files in their compliant form.
  printf '%s\n' "export const formatCurrency = (value: number, currency: string, locale: string) =>" "  new Intl.NumberFormat(locale, { style: 'currency', currency }).format(value);" "export const shortDate = (d: Date, locale: string) => d.toLocaleDateString(locale);" > src/shared/utils/format-currency/format-currency.ts
  printf '%s\n' "import { I18nManager } from 'react-native';" "export const CheckboxRow = () => <View style={{ flexDirection: I18nManager.isRTL ? 'row-reverse' : 'row' }} />;" > src/features/payment/components/checkbox-row/checkbox-row.tsx
  printf '%s\n' "import { test } from 'vitest';" "test('renders under ar', () => { expect('ar').toBeDefined(); });" > src/features/payment/components/checkbox-row/checkbox-row.test.tsx
  printf '%s\n' "import { test } from 'vitest';" "test('renders under ar', () => { expect('ar').toBeDefined(); });" > src/features/payment/components/payment-screen/payment-screen.test.tsx
  printf '%s\n' "export const message = (t: (key: string) => string, amount: string) => t('notifications.received').replace('{amount}', amount);" > src/features/notifications/services/demo-push/demo-push.ts
  printf '%s\n' "# MB-09" "| Pattern | Force | Signal | Consumers (\`file:line\`) | Stack translation |" "|---|---|---|---|---|" "| Adapter | Locale source | BE1 | \`locale.adapter.ts:8\`, \`format.ts:3\` | expo-localization adapter |" "Count: 1 selected" "| Principle | Status | Unit | Evidence |" "|---|---|---|---|" "| SRP | APPLIES | locale adapter | \`locale.adapter.ts:8\` reads the locale only |" "| OCP | PRESERVED | locale adapter | no edit |" "| LSP | NOT APPLICABLE | no substitution | none |" "| ISP | PRESERVED | locale port | small |" "| DIP | APPLIES | composition root \`src/composition/root.ts:1\` | adapter behind port |" > docs/decisions/mb-09.md
  printf '%s\n' "# App" "Las pruebas RTL de checkbox-row y payment-screen usan el locale ar." > README.md
  printf '%s\n' "export const announce = (m: string) => AccessibilityInfo.announceForAccessibility(m);" "export const Status = () => <Text accessibilityLiveRegion=\"polite\" />;" > src/features/notifications/services/announce.tsx

  printf '%s\n' "import type { SettingsOpener } from '../../types/settings-opener';" "export const useOpenSettings = (opener: SettingsOpener) => () => opener.open();" > src/features/payment/hooks/use-open-settings/use-open-settings.ts

  repaired="$( {
    a11y_android_path_check . src/features/notifications/services/announce.tsx
    i18n_default_locale_check . src/shared/utils/format-currency/format-currency.ts
    i18n_direction_check . src/features/payment/components/checkbox-row/checkbox-row.tsx
    i18n_rtl_test_check . src/features/payment/components/checkbox-row/checkbox-row.tsx src/features/payment/components/payment-screen/payment-screen.tsx
    i18n_copy_check . src/features/notifications/services/demo-push/demo-push.ts
    consumed_defect_check . src/features/payment/components/payment-screen/payment-screen.tsx
    decision_record_check . docs/decisions/mb-09.md
    claim_check . README.md
    a11y_live_region_check . src/features/notifications/services/live.tsx
    platform_side_effect_check . src/features/payment/hooks/use-open-settings/use-open-settings.ts
  } )"
  [ -z "$repaired" ] || { echo "FAIL V2.73: the repaired fixture is still reported: $repaired"; exit 1; }
  exit 0
) || failures=1

echo "V2.73 probe: fixture in $fx was checked and is removed"
rm -rf "$fx"

exit "$failures"
```

## V2.74 Regression — Deploy Order, Application-Side Schema Ownership, and Scope Manifest

Verify that the rules added after the external audit of a SQLite-backed change
are canonical, reachable, and effective, and that the detectors close the gaps
that let its findings through:

- M-69: a database change is compatible in either deployment order, and a claim
  of order-safety is kept only with a test that executes each order (R-120).
  `DB-002` reports a migration with no deploy-order test, and `CLAIM-001`
  reports an order-safety claim as `NOT VERIFIED` with its line. The external
  audit found the claim "order-safe in both directions" false, and the migration
  with no test that executes the new release on the unmigrated database.
- M-70: application code never changes the schema; `CREATE`, `ALTER`, and `DROP`
  run only from the migration tooling, including `CREATE ... IF NOT EXISTS` (R-121).
  `DB-001` reports a store that creates its unique index at open with `file:line`,
  and passes the same statement in a migration folder. The external audit found
  this statement at store startup, which crashed the new release on an unmigrated
  database.
- M-71: every file in a change set is named in its approved scope manifest, and a
  formatter rewrite of an unnamed file is reverted for that file (R-122).
  `SCOPE-001` reports the unrelated reformatted file. The external audit found it
  as a scope change.

The text checks run on the repository. The behavioral part extracts the detector
blocks of `workflows/output-compliance.md`, builds a git fixture outside the
repository that reproduces each external finding, verifies each defect is
reported with `file:line`, rebuilds the fixture in its repaired form, and
verifies it is clean of `FAIL`. It needs `awk`, `grep`, `sed`, `find`, `mktemp`,
and `git`; without them the behavioral part is `NOT VERIFIED`, and the text
checks still run.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
ir="skills/implementation-recipes/SKILL.md"
db="skills/database-engineering/SKILL.md"
tc="workflows/task-to-code.md"
cm="workflows/commit.md"
pv="workflows/project-validation.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.74: $1 is missing $3"; failures=1; }
}

# Canonical wording and reachability of M-69, M-70, and M-71 on every required surface.
for surface in "$ag" "$db" "$ir" "$ap" "$oc" "$tc" "$rmx" "$mr" "$vs"; do
  need "$surface" "compatible in either deployment order" "the M-69 anchor"
done
for surface in "$ag" "$db" "$ir" "$ap" "$oc" "$tc" "$rmx" "$mr" "$vs"; do
  need "$surface" "application code never changes the schema" "the M-70 anchor"
done
for surface in "$ag" "$cm" "$pv" "$ap" "$rmx" "$mr" "$vs"; do
  need "$surface" "named in its approved scope manifest" "the M-71 anchor"
done

for id in M-69 M-70 M-71; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.74: no $id row"; failures=1; }
done
for id in R-120 R-121 R-122; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.74: no $id row"; failures=1; }
done

# Every detector is defined, the health probe sweep runs the two project-wide ones,
# and the criteria name them so an auditor finds them from the matrix.
for det in DB-001 DB-002 SCOPE-001; do
  grep -q "^### $det " "$root/$oc" || { echo "FAIL V2.74: $oc has no $det section"; failures=1; }
done
for call in db_runtime_ddl_check db_deploy_order_check; do
  grep -q "^  sweep_run $call \. " "$root/$oc" || { echo "FAIL V2.74: the sweep does not run $call through sweep_run"; failures=1; }
done
grep -q "compatibility claim: keep it only with a test that executes each deployment order" "$root/$oc" \
  || { echo "FAIL V2.74: CLAIM-001 does not flag order-safety claims"; failures=1; }
for det in DB-001 DB-002 SCOPE-001; do
  grep -q "$det" "$root/$ap" || { echo "FAIL V2.74: the criteria do not name $det"; failures=1; }
done

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v find >/dev/null 2>&1 \
  && command -v mktemp >/dev/null 2>&1 && command -v git >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.74: awk, grep, find, mktemp, or git is not available, the behavioral fixture was not run"; exit 2; }

# Extracts the sh blocks of the detector sections of workflows/output-compliance.md.
extract() {
  awk '
    /^### (DB-001|DB-002|SCOPE-001|CLAIM-001) / { on = 1; next }
    /^### / { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v274.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  mkdir -p src/adapters migrations src/config src/features
  extract > detectors.sh
  [ -s detectors.sh ] || { echo "FAIL V2.74: the detector blocks were not extracted"; exit 1; }
  . ./detectors.sh

  # The defective fixture: the external audit's store, its migration, its test, and its claim.
  printf '%s\n' "export const openStore = (db: Db) => {" \
    "  db.exec(\"CREATE UNIQUE INDEX IF NOT EXISTS idx_default_method ON auth_users(default_method_id)\");" \
    "};" > src/adapters/sqlite-auth-store.ts
  printf '%s\n' "export const up = (db: Db) => db.exec(\"CREATE UNIQUE INDEX IF NOT EXISTS idx_default_method ON auth_users(default_method_id)\");" \
    > migrations/003-default-method.ts
  printf '%s\n' "import { test } from 'vitest';" "test('opens the store', () => {});" > src/adapters/sqlite-auth-store.test.ts
  printf '%s\n' "// Expand is order-safe in both directions." "export const expand = () => 1;" > src/adapters/expand.ts

  defects="$( {
    db_runtime_ddl_check . src/adapters/sqlite-auth-store.ts migrations/003-default-method.ts src/adapters/sqlite-auth-store.test.ts
    db_deploy_order_check . migrations/003-default-method.ts -- src/adapters/sqlite-auth-store.test.ts
    claim_check . src/adapters/expand.ts
  } )"
  for want in \
    'FAIL DB-001: src/adapters/sqlite-auth-store.ts:2:' \
    'FAIL DB-002: migrations/003-default-method.ts:1:' \
    'NOT VERIFIED CLAIM-001: src/adapters/expand.ts:1:'; do
    printf '%s\n' "$defects" | grep -qF -- "$want" \
      || { echo "FAIL V2.74: the defect was not reported with file:line: $want"; exit 1; }
  done
  # Negative control: the same statement in a migration folder is not runtime DDL.
  printf '%s\n' "$defects" | grep -q 'FAIL DB-001: migrations/' \
    && { echo "FAIL V2.74: DB-001 reports the migration that owns the statement"; exit 1; }

  # The repaired twin: the store has no DDL, a named legacy-schema test exists, and the claim is reworded.
  printf '%s\n' "export const openStore = (db: Db) => db.prepare('SELECT 1').get();" > src/adapters/sqlite-auth-store.ts
  printf '%s\n' "import { test } from 'vitest';" "test('new code on a legacy database without the migration fails closed', () => {});" \
    > src/adapters/sqlite-auth-store.test.ts
  printf '%s\n' "// Expand adds a nullable column; the legacy-schema test covers the other order." "export const expand = () => 1;" > src/adapters/expand.ts

  repaired="$( {
    db_runtime_ddl_check . src/adapters/sqlite-auth-store.ts migrations/003-default-method.ts src/adapters/sqlite-auth-store.test.ts
    db_deploy_order_check . migrations/003-default-method.ts -- src/adapters/sqlite-auth-store.test.ts
    claim_check . src/adapters/expand.ts
  } )"
  printf '%s\n' "$repaired" | grep -q '^FAIL' \
    && { echo "FAIL V2.74: the repaired fixture still reports a failure: $repaired"; exit 1; }
  printf '%s\n' "$repaired" | grep -qF 'NOT VERIFIED DB-002: migrations/003-default-method.ts:1:' \
    || { echo "FAIL V2.74: a named deploy-order test is not reported as NOT VERIFIED"; exit 1; }

  # SCOPE-001 on a git fixture: an unrelated reformatted file is reported, the approved file is not. The manifest lives outside the repository (M-90), so it is never an untracked change.
  git init -q . || { echo "FAIL V2.74: git init failed in the fixture"; exit 1; }
  printf 'a\n' > src/config/job-env.ts
  printf 'b\n' > src/features/payment.ts
  git add -A && git -c user.email=probe@local -c user.name=probe commit -qm base || exit 1
  printf 'a2\n' > src/config/job-env.ts
  printf 'b2\n' > src/features/payment.ts
  printf '%s\n' src/features/payment.ts > "${fx}.approved"
  scope="$(scope_file_check . "${fx}.approved")"
  printf '%s\n' "$scope" | grep -qF 'FAIL SCOPE-001: src/config/job-env.ts:1:' \
    || { echo "FAIL V2.74: SCOPE-001 did not report the unnamed file: $scope"; exit 1; }
  printf '%s\n' "$scope" | grep -q 'src/features/payment.ts' \
    && { echo "FAIL V2.74: SCOPE-001 reports the file the manifest names"; exit 1; }
  printf '%s\n' src/features/payment.ts src/config/job-env.ts > "${fx}.approved"
  [ -z "$(scope_file_check . "${fx}.approved")" ] \
    || { echo "FAIL V2.74: SCOPE-001 reports a file after the manifest names it"; exit 1; }
  exit 0
) || failures=1

echo "V2.74 probe: fixture in $fx was checked and is removed"
rm -rf "$fx" "${fx}.approved"

exit "$failures"
```

## V2.75 Regression — Inventory Enumeration, Repository State, and Unexecuted Steps

Verify that the rules added after the external audit of a destructive-operation
analysis are canonical, reachable, and effective, and that the detectors close the
gaps that let its findings through:

- M-72: an inventory in a report is produced by an enumeration of the target in the
  same session, cited with its command and count, and every listed name is returned by
  it (R-123). `INV-001` reports a claimed name the enumeration does not return and an
  enumerated item the claim neither lists nor excludes. The external audit found three
  claimed database files absent on disk and three existing ones omitted.
- M-73: a read-only gate records the state of the target repository before and after
  its run, and a state change is an unattributed anomaly, not a claim of authorship
  (R-124). `STATE-001` reports the change with its reflog entry as `NOT VERIFIED`. The
  external audit found a commit in the target during its gate, and a README that named
  its author without evidence.
- M-74: a required step the agent does not execute is `NOT DONE` with its reason and is
  put to the user, and an end state reached by a side effect is not completion (R-125).
  The external audit found a teardown omitted and the clean tree attributed to a commit
  instead. Its enforcement is the flow and the text checks below, not a detector: this
  check verifies the wording and reachability, and the limit is stated in the report.

The text checks run on the repository. The behavioral part extracts the detector
blocks of `workflows/output-compliance.md`, builds git and inventory fixtures outside
the repository that reproduce the external findings, verifies each defect is reported
with `file:line`, verifies the compliant twin is clean, and removes the fixture. It
needs `awk`, `grep`, `sed`, `mktemp`, `cmp`, `cksum`, and `git`; without them the
behavioral part is `NOT VERIFIED`, and the text checks still run.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
db="skills/database-engineering/SKILL.md"
cg="workflows/code-audit.md"
sd="workflows/secure-delivery.md"
tc="workflows/task-to-code.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.75: $1 is missing $3"; failures=1; }
}

# Canonical wording and reachability of M-72, M-73, and M-74 on every required surface.
for surface in "$ag" "$db" "$ap" "$oc" "$rmx" "$mr" "$vs"; do
  need "$surface" "produced by an enumeration of the target" "the M-72 anchor"
done
for surface in "$ag" "$cg" "$sd" "$ap" "$rmx" "$mr" "$vs"; do
  need "$surface" "records the state of the target repository" "the M-73 anchor"
done
for surface in "$ag" "$tc" "$ap" "$rmx" "$mr" "$vs"; do
  need "$surface" "a required step that the agent does not execute" "the M-74 anchor"
done

for id in M-72 M-73 M-74; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.75: no $id row"; failures=1; }
done
for id in R-123 R-124 R-125; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.75: no $id row"; failures=1; }
done

# Both detectors are defined, and the criteria name them so an auditor finds them.
for det in INV-001 STATE-001; do
  grep -q "^### $det " "$root/$oc" || { echo "FAIL V2.75: $oc has no $det section"; failures=1; }
  grep -q "$det" "$root/$ap" || { echo "FAIL V2.75: the criteria do not name $det"; failures=1; }
done

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v sed >/dev/null 2>&1 \
  && command -v mktemp >/dev/null 2>&1 && command -v git >/dev/null 2>&1 \
  && command -v cmp >/dev/null 2>&1 && command -v cksum >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.75: awk, grep, sed, mktemp, cmp, cksum, or git is not available, the behavioral fixtures were not run"; exit 2; }

# Extracts the sh blocks of the INV-001 and STATE-001 sections of workflows/output-compliance.md.
extract() {
  awk '
    /^### (INV-001|STATE-001) / { on = 1; next }
    /^### / { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v275.XXXXXX")"
trap 'rm -rf "$fx" "$snap"' EXIT
snap="$(mktemp -d "${TMPDIR:-/tmp}/v275snap.XXXXXX")"
(
  cd "$fx" || exit 1
  extract > detectors.sh
  [ -s detectors.sh ] || { echo "FAIL V2.75: the detector blocks were not extracted"; exit 1; }
  . ./detectors.sh

  # INV-001, defective: the claim names three files that are not on disk and omits three that are.
  printf '%s\n' orders.sqlite receipts.sqlite loyalty.sqlite payments.sqlite sessions.sqlite catalog.sqlite > enum.txt
  printf '%s\n' auth.sqlite imports.sqlite order-callbacks.sqlite payments.sqlite sessions.sqlite catalog.sqlite > claim.txt
  defects="$(inventory_check enum.txt claim.txt)"
  for want in \
    'FAIL INV-001: claim.txt:1: auth.sqlite is claimed' \
    'FAIL INV-001: claim.txt:2: imports.sqlite is claimed' \
    'FAIL INV-001: claim.txt:3: order-callbacks.sqlite is claimed' \
    'FAIL INV-001: enum.txt:1: orders.sqlite is enumerated' \
    'FAIL INV-001: enum.txt:2: receipts.sqlite is enumerated' \
    'FAIL INV-001: enum.txt:3: loyalty.sqlite is enumerated'; do
    printf '%s\n' "$defects" | grep -qF -- "$want" \
      || { echo "FAIL V2.75: the inventory defect was not reported with file:line: $want"; exit 1; }
  done
  # Negative control: a name both lists and the enumeration share is not reported.
  printf '%s\n' "$defects" | grep -q 'payments.sqlite' \
    && { echo "FAIL V2.75: INV-001 reports a name the enumeration and the claim share"; exit 1; }

  # INV-001, repaired: the claim equals the enumeration, and a dropped store is excluded with its reason.
  cp enum.txt claim-exact.txt
  [ -z "$(inventory_check enum.txt claim-exact.txt)" ] \
    || { echo "FAIL V2.75: INV-001 reports a claim that equals the enumeration"; exit 1; }
  printf '%s\n' orders.sqlite receipts.sqlite payments.sqlite sessions.sqlite catalog.sqlite '# excluded loyalty.sqlite test fixture, not production data' > claim-excluded.txt
  [ -z "$(inventory_check enum.txt claim-excluded.txt)" ] \
    || { echo "FAIL V2.75: INV-001 reports a store excluded with a reason"; exit 1; }

  # STATE-001: an unchanged snapshot is clean; a commit made during the gate is an unattributed anomaly.
  git init -q . || { echo "FAIL V2.75: git init failed in the fixture"; exit 1; }
  printf 'a\n' > f.txt
  git add -A && git -c user.email=probe@local -c user.name=probe commit -qm base || exit 1
  repo_state_snapshot . > "$snap/before.txt"
  state_check . "$snap/before.txt" > "$snap/clean.txt"
  [ -z "$(cat "$snap/clean.txt")" ] && state_check . "$snap/before.txt" >/dev/null \
    || { echo "FAIL V2.75: STATE-001 reports an unchanged state"; exit 1; }

  printf 'b\n' > f.txt
  git add -A && git -c user.email=probe@local -c user.name=probe commit -qm during-gate || exit 1
  anomaly="$(state_check . "$snap/before.txt")"
  printf '%s\n' "$anomaly" | grep -qF 'NOT VERIFIED STATE-001' \
    || { echo "FAIL V2.75: STATE-001 did not report the change made during the gate: $anomaly"; exit 1; }
  printf '%s\n' "$anomaly" | grep -q '^FAIL' \
    && { echo "FAIL V2.75: STATE-001 reports the unattributed change as FAIL instead of NOT VERIFIED"; exit 1; }
  printf '%s\n' "$anomaly" | grep -qF 'during-gate' \
    || { echo "FAIL V2.75: STATE-001 did not print the reflog entry of the change"; exit 1; }
  exit 0
) || failures=1

echo "V2.75 probe: fixtures in $fx and $snap were checked and are removed"
rm -rf "$fx" "$snap"

exit "$failures"
```

## V2.76 Regression — Performance Claims, Technical-Property Claims, and Sweep Coverage

Verify that the rule added after the external audit of a database-performance
finding is canonical, reachable, and effective, and that the detector reads the
claims the external audit found:

- M-65: a performance claim (a query, index, or path said to be faster or fixed)
  is kept only with a before-and-after measurement of the named query, and a
  technical property in a comment or document (a covering index, an index-only scan,
  a constant-time operation) is kept only with the plan or the code that decides it
  (R-126). The external audit marked a query fixed with a `PASS` and no measurement,
  and a source comment claimed a covering index that the query did not have.
- `CLAIM-001` reports both claim kinds as `NOT VERIFIED` with `file:line`, in documents
  and in source comments, and the whole-project sweep passes the source files to it
  (`claim_check . $mds $src`), so a comment in `.ts` is not skipped.
- The health probe lists `DB-001`, `DB-002`, and `CLAIM-001` among the sweep items, so a
  pre-existing schema statement in a store is reported by the probe.

The text checks run on the repository. The behavioral part extracts the `CLAIM-001`
block of `workflows/output-compliance.md`, builds a fixture outside the repository
with a `.ts` comment and a README that make the claims, verifies each is reported
with `file:line`, verifies a compliant twin is silent, and removes the fixture. It
needs `awk`, `grep`, `sed`, and `mktemp`; without them the behavioral part is
`NOT VERIFIED`, and the text checks still run.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
pv="workflows/project-validation.md"
db="skills/database-engineering/SKILL.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.76: $1 is missing $3"; failures=1; }
}

# M-65 performance and technical-property wording on every required surface.
for surface in "$ag" "$mr" "$ap" "$db" "$rmx" "$vs"; do
  need "$surface" "before-and-after measurement of the named query" "the performance anchor (M-65)"
done
for surface in "$ag" "$mr" "$ap" "$rmx" "$vs"; do
  need "$surface" "covering index" "the technical-property anchor (M-65)"
done
grep -q "^| R-126 |" "$root/$rmx" || { echo "FAIL V2.76: no R-126 row"; failures=1; }

# The detector is defined, the sweep passes source files to it, and the probe lists the sweep items.
grep -q "^### CLAIM-001 " "$root/$oc" || { echo "FAIL V2.76: $oc has no CLAIM-001 section"; failures=1; }
grep -qF 'claim_check . $mds $src' "$root/$oc" || { echo "FAIL V2.76: the sweep does not pass source files to CLAIM-001"; failures=1; }
need "$pv" "the same sweep also reports schema DDL outside a migration" "the probe sweep items"
need "$pv" "DB-001" "the probe item for DB-001"
need "$pv" "DB-002" "the probe item for DB-002"
need "$pv" "NOT VERIFIED CLAIM-001" "the probe item for CLAIM-001"

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v sed >/dev/null 2>&1 \
  && command -v mktemp >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.76: awk, grep, sed, or mktemp is not available, the behavioral fixture was not run"; exit 2; }

# Extracts the sh block of the CLAIM-001 section of workflows/output-compliance.md.
extract() {
  awk '
    /^### CLAIM-001 / { on = 1; next }
    /^### / { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v276.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  mkdir -p src
  extract > check.sh
  . ./check.sh || { echo "FAIL V2.76: CLAIM-001 does not load"; exit 1; }

  # The defective fixture: a source comment that claims a covering index, and a README that claims a faster query.
  printf '%s\n' "// The index is a covering index, so this query reads no table row." "export const find = () => 1;" > src/store.ts
  printf '%s\n' "# App" "The order query is faster after the change." > README.md
  defects="$(claim_check . src/store.ts README.md)"
  printf '%s\n' "$defects" | grep -qF 'NOT VERIFIED CLAIM-001: src/store.ts:1:' \
    || { echo "FAIL V2.76: CLAIM-001 did not report the covering-index comment with file:line: $defects"; exit 1; }
  printf '%s\n' "$defects" | grep -qF 'technical property claim' \
    || { echo "FAIL V2.76: CLAIM-001 did not label the technical-property claim"; exit 1; }
  printf '%s\n' "$defects" | grep -qF 'NOT VERIFIED CLAIM-001: README.md:2:' \
    || { echo "FAIL V2.76: CLAIM-001 did not report the performance claim with file:line: $defects"; exit 1; }
  printf '%s\n' "$defects" | grep -qF 'performance claim' \
    || { echo "FAIL V2.76: CLAIM-001 did not label the performance claim"; exit 1; }
  printf '%s\n' "$defects" | grep -q '^FAIL' \
    && { echo "FAIL V2.76: CLAIM-001 reports a claim as FAIL instead of NOT VERIFIED"; exit 1; }

  # The compliant twin: the same files with the claim replaced by the evidence that decides it.
  printf '%s\n' "// The query plan is recorded in docs/plan.md." "export const find = () => 1;" > src/store.ts
  printf '%s\n' "# App" "The order query timing is recorded in docs/measure.md." > README.md
  [ -z "$(claim_check . src/store.ts README.md)" ] \
    || { echo "FAIL V2.76: CLAIM-001 reports the compliant twin"; exit 1; }
  exit 0
) || failures=1

echo "V2.76 probe: fixture in $fx was checked and is removed"
rm -rf "$fx"

exit "$failures"
```

## V2.77 Regression — Detector Coverage, Open Ambiguity, and Propagated Corrections

Verify that a detector the system defines cannot be skipped by the procedure that a
verdict cites, and that a dimension with an open `AMBIGUOUS` criterion or a `PASS`
without evidence cannot be reported as passing. The external audit found a database
finding that the change-set procedure did not run, a performance criterion judged
`PASS` with no measurement, an ambiguity resolved by the auditor, and a claim corrected
in the test and the contract but left in a source comment:

- M-75: a detector or check the workflow defines is a control only when the procedure
  runs it (R-127). `V2.77` reads every rule heading of `workflows/output-compliance.md`
  and fails when the Procedure's coverage table does not name its identifier. The
  removal probe proves the check reports a row that is taken out.
- M-75: a criterion `AMBIGUOUS` on an applicable dimension is never `PASS`, and a `PASS`
  cites its evidence (R-128), in the criteria and in the code audit.
- M-75: a corrected claim is searched across the change set and the sweep (`CLAIM-001`
  and the Procedure step 5).

The text checks run on the repository. The mechanical part reads the headings and the
Procedure section, and the removal probe runs on a copy outside the repository. It needs
`awk`, `grep`, `sed`, `mktemp`, and `cp`; without them the probe is `NOT VERIFIED`.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
cg="workflows/code-audit.md"
ap="references/audit-pass-criteria.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.77: $1 is missing $3"; failures=1; }
}

# Prints a FAIL line for every rule identifier of the headings that the Procedure does not name.
# $1 = the output-compliance file to check.
coverage_missing() {
  file="$1"
  proc="$(awk '/^## Procedure$/{on=1;next} /^## /{on=0} on' "$file")"
  rules="$(awk '/^### /' "$file")"
  printf '%s\n' "$rules" | while IFS= read -r h; do
    head="$(printf '%s' "$h" | sed 's/^### //; s/ —.*//')"
    for id in $(printf '%s' "$head" | grep -oE '[A-Z][A-Z0-9]*-[0-9]+'); do
      printf '%s\n' "$proc" | grep -qF -- "$id" \
        || echo "FAIL V2.77: the Procedure coverage table does not name $id (heading: $head)"
    done
  done
}

# The coverage check on the repository: every detector heading is named by the Procedure.
missing="$(coverage_missing "$root/$oc")"
[ -z "$missing" ] || { printf '%s\n' "$missing"; failures=1; }
grep -qF '| `DB-001` |' "$root/$oc" || { echo "FAIL V2.77: the coverage table has no DB-001 row"; failures=1; }
grep -q '^## Procedure$' "$root/$oc" || { echo "FAIL V2.77: $oc has no Procedure section"; failures=1; }

# M-75 wording and reachability.
for surface in "$ag" "$mr" "$rmx" "$vs" "$oc" "$cg" "$ap"; do
  need "$surface" "is a control only when the procedure that a verdict cites runs it" "the M-75 anchor"
done
for surface in "$ag" "$mr" "$ap" "$rmx" "$vs"; do
  need "$surface" 'is never `PASS`' "the AMBIGUOUS-is-never-PASS rule (M-75)"
done
need "$cg" "makes that dimension and the verdict" "the AMBIGUOUS verdict rule (M-75)"
need "$cg" "every row whose condition holds" "the coverage-table step of the code audit (M-75)"
need "$ap" "cites its evidence" "the PASS-with-evidence rule (M-75)"
for id in R-127 R-128; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.77: no $id row"; failures=1; }
done
grep -q "^| M-75 |" "$root/$mr" || { echo "FAIL V2.77: no M-75 row"; failures=1; }

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v sed >/dev/null 2>&1 \
  && command -v mktemp >/dev/null 2>&1 && command -v cp >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.77: awk, grep, sed, mktemp, or cp is not available, the removal probe was not run"; exit 2; }

# Removal probe: a copy with the DB-001 row taken out must be reported; the repaired copy must not.
fx="$(mktemp -d "${TMPDIR:-/tmp}/v277.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cp "$root/$oc" "$fx/removed.md"
  sed '/^| `DB-001` |/d' "$root/$oc" > "$fx/removed.md"
  removed="$(coverage_missing "$fx/removed.md")"
  printf '%s\n' "$removed" | grep -qF 'FAIL V2.77: the Procedure coverage table does not name DB-001' \
    || { echo "FAIL V2.77: the removed DB-001 row was not reported: $removed"; exit 1; }
  printf '%s\n' "$removed" | grep -qF 'DB-002' \
    && { echo "FAIL V2.77: the probe reports a row that was not removed"; exit 1; }
  cp "$root/$oc" "$fx/repaired.md"
  [ -z "$(coverage_missing "$fx/repaired.md")" ] \
    || { echo "FAIL V2.77: the repaired copy is still reported"; exit 1; }
  exit 0
) || failures=1

echo "V2.77 probe: fixture in $fx was checked and is removed"
rm -rf "$fx"

exit "$failures"
```

## V2.78 Regression — Controlled Clocks, Edge and Error Coverage, Design Claims, and Scope Values

Verify that the four rules added after the external audit that found a null-returning
work callback without a test, an SRP row contradicted by its unit, a documented error
path with no test, a timer hold that made a test depend on the clock, and an unrequested
change of a timeout value are each stated on every surface, and that each detector
reports the violation with `file:line` and passes its compliant twin:

- M-76: a test reaches its state through a controlled clock or an event, never through a
  real timer hold (R-129). `TEST-003` reports a real timer in a test with no fake timers.
- M-77: a test covers each admitted value and each documented error outcome (R-130). This
  is an auditor enumeration, reported in Dimension 7, and the check verifies its wording.
- M-78: an SRP row names the unit and its responsibilities, and a pattern names two
  consumers (R-131). `DEC-001` reports an SRP row with no `file:line` and a single-consumer
  pattern.
- M-79: a changed value of existing behavior is named in the scope manifest (R-132).
  `SCOPE-002` reports a changed timeout with `file:line` unless the manifest names it.

The static part reads the repository. The behavioral part extracts the `sh` blocks of the
three sections from `workflows/output-compliance.md` and runs them on fixtures in a
temporary directory outside the repository, which is removed. It needs `awk`, `grep`,
`sed`, `git`, and `mktemp`; without them the behavioral part is `NOT VERIFIED`.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
dp="references/design-patterns.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.78: $1 is missing $3"; failures=1; }
}

# Canonical wording of each new rule on every surface that must carry it.
need "$ag" "never through a real timer hold" "the M-76 anchor"
for s in "$mr" "$ap" "$oc" "$rmx"; do need "$s" "never through a real timer hold" "the M-76 anchor"; done
need "$ag" "every error outcome that a contract or decision record names" "the M-77 anchor"
for s in "$mr" "$ap" "$rmx"; do need "$s" "every error outcome that a contract or decision record names" "the M-77 anchor"; done
need "$ag" "an SRP row names the unit" "the M-78 anchor"
for s in "$mr" "$ap" "$oc" "$dp" "$rmx"; do need "$s" "an SRP row names the unit" "the M-78 anchor"; done
need "$ag" "a changed value of existing behavior" "the M-79 anchor"
for s in "$mr" "$ap" "$oc" "$rmx"; do need "$s" "a changed value of existing behavior" "the M-79 anchor"; done

for id in M-76 M-77 M-78 M-79; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.78: no $id row in the registry"; failures=1; }
done
for id in R-129 R-130 R-131 R-132; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.78: no $id row in the regression matrix"; failures=1; }
done

# The detectors exist, are named in the coverage table, and the sweep runs TEST-003.
for id in TEST-003 SCOPE-002; do
  grep -q "^### $id " "$root/$oc" || { echo "FAIL V2.78: $oc has no $id section"; failures=1; }
  grep -qF "| \`$id\` |" "$root/$oc" || { echo "FAIL V2.78: the coverage table has no $id row"; failures=1; }
done
grep -qF 'timer_hold_check . $tests' "$root/$oc" || { echo "FAIL V2.78: the sweep does not run TEST-003"; failures=1; }
grep -q 'the SRP row cites no file:line' "$root/$oc" \
  || { echo "FAIL V2.78: DEC-001 does not check the SRP reference"; failures=1; }
grep -q 'consumer(s) with file:line' "$root/$oc" || { echo "FAIL V2.78: DEC-001 does not count the consumers"; failures=1; }
grep -q 'Consumers (`file:line`)' "$root/$dp" || { echo "FAIL V2.78: the Presentation Record has no Consumers column"; failures=1; }

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v sed >/dev/null 2>&1 \
  && command -v git >/dev/null 2>&1 && command -v mktemp >/dev/null 2>&1 && command -v perl >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.78: awk, grep, sed, git, mktemp, or perl is not available, the behavioral fixtures were not run"; exit 2; }

# Extracts the sh block of one section of workflows/output-compliance.md. $1 = the rule identifier.
extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v278.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  extract_sec TEST-003 > timer.sh
  extract_sec DEC-001 > dec.sh
  extract_sec SCOPE-002 > scope.sh
  # SCOPE-002 runs git through bounded, which another section of the file defines.
  awk -v n=bounded 'index($0, n "() {") == 1 { f = 1 } f { print } f && /^\}$/ { exit }' "$root/$oc" > bounded.sh
  . ./bounded.sh && . ./timer.sh && . ./dec.sh && . ./scope.sh || { echo "FAIL V2.78: the detector blocks do not load"; exit 1; }

  # M-76: a real timer hold is reported with file:line; the controlled-clock twin is not.
  mkdir -p tests/support
  printf '%s\n' "export const holdWriteLock = async () => {" \
    "  await new Promise((resolve) => setTimeout(resolve, 6000));" "};" > tests/support/hold-write-lock.ts
  printf '%s\n' "import { vi } from 'vitest';" "vi.useFakeTimers();" \
    "export const holdControlled = () => setTimeout(() => {}, 6000);" > tests/support/hold-controlled.ts
  timers="$(timer_hold_check . tests/support/hold-write-lock.ts tests/support/hold-controlled.ts)"
  printf '%s\n' "$timers" | grep -q 'FAIL TEST-003: tests/support/hold-write-lock.ts:2:' \
    || { echo "FAIL V2.78: TEST-003 did not report the real timer hold with file:line: $timers"; exit 1; }
  printf '%s\n' "$timers" | grep -q 'hold-controlled' \
    && { echo "FAIL V2.78: TEST-003 reports the controlled-clock twin"; exit 1; }

  # M-78: an SRP row without file:line and a single-consumer pattern are reported; the twin passes.
  mkdir -p docs/decisions
  {
    echo "# Decision"; echo
    echo "| Pattern | Force | Signal | Consumers (\`file:line\`) | Stack translation |"
    echo "|---|---|---|---|---|"
    echo "| Template Method | The skeleton is shared | BE10 | \`a.ts:1\` | Abstract class |"; echo
    echo "Count: 1 selected."; echo
    echo "| Principle | Status | Unit or mechanism | Evidence or reason |"
    echo "|---|---|---|---|"
    echo "| SRP | APPLIES | runner | keeps the transaction and the retry |"
    for p in OCP LSP ISP DIP; do echo "| $p | NOT APPLICABLE | none | no unit in scope |"; done
  } > docs/decisions/defective.md
  {
    echo "# Decision"; echo
    echo "| Pattern | Force | Signal | Consumers (\`file:line\`) | Stack translation |"
    echo "|---|---|---|---|---|"
    echo "| Template Method | The skeleton is shared | BE10 | \`a.ts:1\`, \`b.ts:4\` | Abstract class |"; echo
    echo "Count: 1 selected."; echo
    echo "| Principle | Status | Unit or mechanism | Evidence or reason |"
    echo "|---|---|---|---|"
    echo "| SRP | APPLIES | runner | \`runner.ts:12\` keeps the transaction, \`retry.ts:8\` keeps the retry |"
    for p in OCP LSP ISP DIP; do echo "| $p | NOT APPLICABLE | none | no unit in scope |"; done
  } > docs/decisions/compliant.md
  bad="$(decision_record_check . docs/decisions/defective.md)"
  printf '%s\n' "$bad" | grep -q 'FAIL DEC-001: docs/decisions/defective.md: the SRP row cites no file:line' \
    || { echo "FAIL V2.78: DEC-001 did not report the SRP row without file:line: $bad"; exit 1; }
  printf '%s\n' "$bad" | grep -q 'names 1 consumer(s)' \
    || { echo "FAIL V2.78: DEC-001 did not report the single-consumer pattern: $bad"; exit 1; }
  good="$(decision_record_check . docs/decisions/compliant.md)"
  [ -z "$good" ] || { echo "FAIL V2.78: DEC-001 reports the compliant twin: $good"; exit 1; }

  # M-79: a timeout moved from 5000 to 500 with no manifest line is reported with file:line; a named one passes.
  git init -q repo && cd repo || exit 1
  printf '%s\n' "export const config = {" "  busy_timeout: 5000," "};" > store.ts
  git add -A && git -c user.name=v278 -c user.email=v278@example.invalid commit -qm base
  sed 's/5000/500/' store.ts > store.tmp && mv store.tmp store.ts
  : > "$fx/empty.txt"
  unnamed="$(changed_value_check . "$fx/empty.txt" HEAD)"
  printf '%s\n' "$unnamed" | grep -q 'FAIL SCOPE-002: store.ts:2: candidate changed value 5000' \
    || { echo "FAIL V2.78: SCOPE-002 did not report the unnamed timeout with file:line: $unnamed"; exit 1; }
  printf 'store.ts busy_timeout 5000 => 500\n' > "$fx/named.txt"
  named="$(changed_value_check . "$fx/named.txt" HEAD)"
  [ -z "$named" ] || { echo "FAIL V2.78: SCOPE-002 reports the manifest-named timeout: $named"; exit 1; }
  exit 0
) || failures=1

echo "V2.78 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.79 Regression — Commit Group Closure, Bound Tests, Comment Claims, and Citation Resolution

Verify that four gaps the external audit exposed are closed on every surface and by a
detector that reports the defect with `file:line`, and passes its compliant twin:

- M-05 and M-71: a commit group is self-contained, so no group depends on an uncommitted
  file of another group (R-133). `COMMIT-001` reports the dependency, and
  `workflows/commit.md` runs it on the proposed groups.
- M-54 and M-76: a declared bound is proven by a test that holds its dependency, for
  declared bounds, not only HTTP calls (R-134). `BOUND-001` reports a declared bound that
  no test holds.
- M-65: an ordering or traversal claim in a comment is checked against the code (R-135).
  `COMMENT-001` lists it as `NOT VERIFIED` until the reviewer cites the code.
- M-78: a citation in a design record resolves to the code it describes (R-136).
  `DEC-002` reports a citation that points to another line, a line past the end of the
  file, or a missing file.
- A whole-project gate that is red on files outside the change set is attributed as
  `BASELINE_FAILURE` in the commit proposal and never as the change set failing.

The static part reads the repository. The behavioral part extracts the `sh` blocks of the
four sections from `workflows/output-compliance.md` and runs them on fixtures in a
temporary directory outside the repository, which is removed. It needs `awk`, `grep`,
`sed`, `git`, `wc`, and `mktemp`; without them the behavioral part is `NOT VERIFIED`.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
cm="workflows/commit.md"
pv="workflows/project-validation.md"
ap="references/audit-pass-criteria.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.79: $1 is missing $3"; failures=1; }
}

# The four identifiers exist as sections, in the coverage table, and in the regression matrix.
for id in COMMIT-001 BOUND-001 COMMENT-001 DEC-002; do
  grep -q "^### $id " "$root/$oc" || { echo "FAIL V2.79: $oc has no $id section"; failures=1; }
  grep -qF "| \`$id\` |" "$root/$oc" || { echo "FAIL V2.79: the coverage table has no $id row"; failures=1; }
done
for id in R-133 R-134 R-135 R-136; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.79: no $id row in the regression matrix"; failures=1; }
done

# The sweep runs the project-wide detectors, and the commit workflow runs the group closure.
grep -qF 'bound_test_check . $src -- $tests' "$root/$oc" || { echo "FAIL V2.79: the sweep does not run BOUND-001"; failures=1; }
grep -qF 'comment_claim_check . $src' "$root/$oc" || { echo "FAIL V2.79: the sweep does not run COMMENT-001"; failures=1; }
grep -qF 'decision_citation_check . $decisions' "$root/$oc" || { echo "FAIL V2.79: the sweep does not run DEC-002"; failures=1; }
grep -qF 'commit_group_closure_check' "$root/$cm" || { echo "FAIL V2.79: the commit workflow does not run COMMIT-001 on each group"; failures=1; }
grep -qF 'BASELINE_FAILURE' "$root/$cm" || { echo "FAIL V2.79: the commit gate has no BASELINE_FAILURE attribution"; failures=1; }
grep -qF 'intersect its failing files with the change set' "$root/$pv" \
  || { echo "FAIL V2.79: the project gate does not attribute failing files to the change set"; failures=1; }

# The audit criteria name the new detectors on the dimensions they serve.
for id in COMMENT-001 BOUND-001 DEC-002 COMMIT-001; do
  grep -qF "\`$id\`" "$root/$ap" || { echo "FAIL V2.79: $ap does not name $id"; failures=1; }
done

# Canonical wording of the rules these detectors enforce is still on the surfaces that carry it.
need "$ag" "never through a real timer hold" "the M-76 anchor"
need "$ag" "bounds the call only when the value reaches the timer" "the M-54 anchor"
need "$ag" "A timeout declared as a value" "the M-54 declared-value rule"

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v sed >/dev/null 2>&1 \
  && command -v git >/dev/null 2>&1 && command -v wc >/dev/null 2>&1 && command -v mktemp >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.79: awk, grep, sed, git, wc, or mktemp is not available, the behavioral fixtures were not run"; exit 2; }

# Extracts the sh block of one section of workflows/output-compliance.md. $1 = the rule identifier.
extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v279.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  extract_sec COMMIT-001 > commit.sh
  extract_sec BOUND-001 > bound.sh
  extract_sec COMMENT-001 > comment.sh
  extract_sec DEC-002 > citation.sh
  . ./commit.sh && . ./bound.sh && . ./comment.sh && . ./citation.sh \
    || { echo "FAIL V2.79: the detector blocks do not load"; exit 1; }

  # R-133: a group that imports an uncommitted file is reported; the twin that includes it passes.
  git init -q repo && cd repo || exit 1
  mkdir -p src/db docs/decisions
  printf '%s\n' "# repo" > README.md
  git add -A && git -c user.name=v279 -c user.email=v279@example.invalid commit -qm base
  printf '%s\n' 'import { store } from "./store";' 'export const a = store;' > src/db/a.ts
  printf '%s\n' 'export const store = 1;' > src/db/store.ts
  open="$(commit_group_closure_check . HEAD src/db/a.ts)"
  printf '%s\n' "$open" | grep -q 'FAIL COMMIT-001: src/db/a.ts:1: import ./store resolves neither' \
    || { echo "FAIL V2.79: COMMIT-001 did not report the uncommitted import with file:line: $open"; exit 1; }
  closed="$(commit_group_closure_check . HEAD src/db/a.ts src/db/store.ts)"
  [ -z "$closed" ] || { echo "FAIL V2.79: COMMIT-001 reports the closed twin: $closed"; exit 1; }

  # R-134: a declared busy timeout with no holding test is reported; the twin with a never-resolving test passes.
  printf '%s\n' 'export const cfg = { busy_timeout: 5000 };' > src/db/timed.ts
  printf '%s\n' 'import { cfg } from "../src/db/timed";' 'test("x", () => cfg);' > src/db/timed.plain.test.ts
  nohold="$(bound_test_check . src/db/timed.ts -- src/db/timed.plain.test.ts)"
  printf '%s\n' "$nohold" | grep -q 'FAIL BOUND-001: src/db/timed.ts:1: no test that imports timed holds the dependency' \
    || { echo "FAIL V2.79: BOUND-001 did not report the bound with no holding test: $nohold"; exit 1; }
  printf '%s\n' 'import { cfg } from "../src/db/timed";' 'test("hold", () => { new Promise(() => {}); cfg; });' > src/db/timed.hold.test.ts
  held="$(bound_test_check . src/db/timed.ts -- src/db/timed.hold.test.ts)"
  [ -z "$held" ] || { echo "FAIL V2.79: BOUND-001 reports the held twin: $held"; exit 1; }

  # R-135: an ordering claim in a comment is listed with file:line; a plain comment is not.
  printf '%s\n' '/**' ' * Counts the rows in the order the cursor walks them.' ' */' 'export const f = () => 1;' > src/db/claim.ts
  printf '%s\n' '// plain comment' 'export const g = () => 1;' > src/db/plain.ts
  claims="$(comment_claim_check . src/db/claim.ts src/db/plain.ts)"
  printf '%s\n' "$claims" | grep -q 'NOT VERIFIED COMMENT-001: src/db/claim.ts:2:' \
    || { echo "FAIL V2.79: COMMENT-001 did not list the ordering claim with file:line: $claims"; exit 1; }
  printf '%s\n' "$claims" | grep -q 'plain.ts' \
    && { echo "FAIL V2.79: COMMENT-001 lists the plain comment: $claims"; exit 1; }

  # R-136: a citation to the wrong line and one past the end are reported; the citation to the identifier's line passes.
  awk 'BEGIN { for (i = 1; i <= 200; i++) { if (i == 59) print "export const parse = () => 1;"; else if (i == 150) print "const other = 1;"; else print "// line " i } }' > src/cli.ts
  printf '%s\n' '| Principle | Status | Unit | Evidence |' '|---|---|---|---|' \
    '| SRP | APPLIES | runner | `parse` at `src/cli.ts:150` |' \
    '| SRP | APPLIES | runner | `parse` at `src/cli.ts:999` |' > docs/decisions/defective.md
  printf '%s\n' '| Principle | Status | Unit | Evidence |' '|---|---|---|---|' \
    '| SRP | APPLIES | runner | `parse` at `src/cli.ts:59` |' > docs/decisions/compliant.md
  bad="$(decision_citation_check . docs/decisions/defective.md)"
  printf '%s\n' "$bad" | grep -q 'FAIL DEC-002: docs/decisions/defective.md:3: src/cli.ts:150 does not show parse' \
    || { echo "FAIL V2.79: DEC-002 did not report the wrong-line citation with file:line: $bad"; exit 1; }
  printf '%s\n' "$bad" | grep -q 'src/cli.ts:999 is beyond the end of the file' \
    || { echo "FAIL V2.79: DEC-002 did not report the citation past the end: $bad"; exit 1; }
  good="$(decision_citation_check . docs/decisions/compliant.md)"
  [ -z "$good" ] || { echo "FAIL V2.79: DEC-002 reports the compliant twin: $good"; exit 1; }
  exit 0
) || failures=1

echo "V2.79 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.80 Regression — Verdict Matrix Consistency, Legacy Records, and Runtime Equivalence

Verify that four gaps an external audit exposed are closed on every surface and by a
detector that reports the defect with `file:line`, and passes its compliant twin:

- M-80: a report's verdict matrix is consistent with its own rules (R-137). A
  `NOT VERIFIED` reason is never an unexecuted review; a `PASS` never carries an open
  item (`pendiente`, `diff leído`); a grouped or missing dimension is a defect; a
  conclusion never claims a closure a row leaves open; a red whole-project gate is
  `BASELINE_FAILURE`; an equivalence claim is `NOT VERIFIED` until executed. `REPORT-001`
  reports each defect, and `workflows/system-audit.md` Phase 5 runs it before delivery.
- The legacy-record gap: a change that alters how stored values are read or normalized
  states the treatment of existing records. Dimension 5 of `references/audit-pass-criteria.md`
  carries the criterion, and an undecided treatment is `AMBIGUOUS`, never `PASS`.
- The runtime-equivalence gap: a validation claimed as equivalent on another runtime is
  `NOT VERIFIED` with the version named (M-80, `REPORT-001`).
- The baseline gap: a whole-project gate that is red outside the change set is reported as
  `BASELINE_FAILURE` in the audit and review paths, not only in the commit path.

The static part reads the repository. The behavioral part extracts the `sh` block of
`REPORT-001` from `workflows/output-compliance.md`, runs it on a defective matrix that
carries each defect and on its compliant twin, in a temporary directory outside the
repository, which is removed. It needs `awk`, `grep`, `sed`, and `mktemp`; without them the
behavioral part is `NOT VERIFIED`.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
sa="workflows/system-audit.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.80: $1 is missing $3"; failures=1; }
}

# The rule, its registry row, its regression row, and its detector are on every surface.
grep -q '^| M-80 |' "$root/$mr" || { echo "FAIL V2.80: no M-80 row in the registry"; failures=1; }
grep -q '^| R-137 |' "$root/$rmx" || { echo "FAIL V2.80: no R-137 row in the regression matrix"; failures=1; }
grep -qF '| `REPORT-001` |' "$root/$oc" || { echo "FAIL V2.80: the coverage table has no REPORT-001 row"; failures=1; }
grep -q '^### REPORT-001 ' "$root/$oc" || { echo "FAIL V2.80: $oc has no REPORT-001 section"; failures=1; }
grep -qF 'REPORT-001' "$root/$sa" || { echo "FAIL V2.80: the system audit does not run REPORT-001 before delivery"; failures=1; }
grep -qF 'REPORT-001' "$root/$ap" || { echo "FAIL V2.80: the audit criteria do not name REPORT-001"; failures=1; }
need "$ag" "verdict matrix is consistent with its own rules" "the M-80 canonical wording"
need "$ap" "verdict matrix is consistent with its own rules" "the M-80 criterion"
need "$ap" "legacy" "the legacy-record criterion of Dimension 5"
need "$oc" "verdict matrix is consistent with its own rules" "the M-80 detector statement"
need "$sa" "verdict matrix is consistent with its own rules" "the M-80 verdict check of Phase 5"
need "$rmx" "verdict matrix is consistent with its own rules" "the R-137 statement"

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v sed >/dev/null 2>&1 \
  && command -v mktemp >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.80: awk, grep, sed, or mktemp is not available, the behavioral fixtures were not run"; exit 2; }

# Extracts the sh block of one section of workflows/output-compliance.md. $1 = the rule identifier.
extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v280.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  extract_sec REPORT-001 > report.sh
  . ./report.sh || { echo "FAIL V2.80: the REPORT-001 block does not load"; exit 1; }
  mkdir -p reports
  cd "$fx" || exit 1

  # The defective matrix: one line per defect of the external audit.
  printf '%s\n' \
    '# Audit' \
    '| Dimensión | Estado | Motivo |' \
    '|---|---|---|' \
    '| 1 Arquitectura | NOT VERIFIED | No ejecuté la verificación estructural. |' \
    '| 2 Patrones | PASS | Sin patrones nuevos en el diff leído. |' \
    '| 3 Calidad | PASS | Pendiente Node 22. |' \
    '| 4 API | AMBIGUOUS | Sin contrato definido. |' \
    '| 9, 10, 12, 13 | N/A | Sin interfaz de usuario. |' \
    '| 5 Datos | NOT VERIFIED | Revisión de registros legados pendiente. |' \
    'Cierra ambas brechas del sistema.' \
    'npm run check falla en format:check por 17 archivos fuera del cambio.' \
    'La versión Node 22 es equivalente a la probada.' > reports/defect.md

  # The compliant twin: every dimension has a row, no open item, a red gate attributed, and no equivalence claim.
  {
    printf '%s\n' '# Audit' '| Dimensión | Estado | Motivo |' '|---|---|---|'
    printf '%s\n' \
      '| 1 Arquitectura | PASS | Evidencia: `IMPORT-001` sin hallazgos en el cambio. |' \
      '| 2 Patrones | PASS | Selección vacía justificada: `design-patterns` exit 0. |' \
      '| 3 Calidad | PASS | Evidencia: `npm run lint` con código de salida 0. |' \
      '| 4 API | NOT VERIFIED | Requiere revisión de contrato externo. |' \
      '| 5 Datos | AMBIGUOUS | El tratamiento de los registros legados lo decide el usuario. |' \
      '| 6 Seguridad | N/A | El cambio no añade autenticación ni secretos. |' \
      '| 7 Pruebas | PASS | Evidencia: `npm test` con 515 pruebas y código de salida 0. |' \
      '| 8 Rendimiento | N/A | Sin superficie web. |' \
      '| 9 Interfaz | N/A | Sin interfaz de usuario. |' \
      '| 10 Accesibilidad | N/A | Sin interfaz de usuario. |' \
      '| 11 Internacionalización | PASS | El formateador exige locale: `I18N-001` sin hallazgos. |' \
      '| 12 Estados | N/A | Sin interfaz de usuario. |' \
      '| 13 Responsive | N/A | Sin interfaz de usuario. |' \
      '| 14 Organización | N/A | Un solo paquete. |' \
      'npm run check falla en format:check: 17 archivos, BASELINE_FAILURE, fuera del cambio.'
  } > reports/twin.md

  defect="$(report_matrix_check . reports/defect.md)"
  for want in \
    'FAIL REPORT-001: reports/defect.md:4: NOT VERIFIED reason is an unexecuted review' \
    'FAIL REPORT-001: reports/defect.md:5: PASS carries an open item' \
    'FAIL REPORT-001: reports/defect.md:6: PASS carries an open item' \
    'FAIL REPORT-001: reports/defect.md:8: grouped dimension' \
    'FAIL REPORT-001: reports/defect.md: lines 10 claim a closure' \
    'FAIL REPORT-001: reports/defect.md:11: a red whole-project gate is not attributed BASELINE_FAILURE' \
    'NOT VERIFIED REPORT-001: reports/defect.md:12: a runtime or version equivalence is claimed' \
    'FAIL REPORT-001: reports/defect.md: dimension 6 has no row' \
    'FAIL REPORT-001: reports/defect.md: dimension 11 has no row'; do
    printf '%s\n' "$defect" | grep -qF -- "$want" \
      || { echo "FAIL V2.80: REPORT-001 did not report '$want' with file:line: $defect"; failures=1; }
  done

  twin="$(report_matrix_check . reports/twin.md)"
  [ -z "$twin" ] || { echo "FAIL V2.80: REPORT-001 reports the compliant twin: $twin"; failures=1; }
  exit 0
) || failures=1

echo "V2.80 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.81 Regression — Typed Errors, Universal and Cost Claims, and the Detectors' Coverage

Verify that three gaps an external audit exposed are closed on every surface and by a
detector that reports the defect with `file:line`, and passes its compliant twin:

- M-81: a failure raised from a module uses the module's typed error class, never a
  generic `Error` (R-138). The rule was held only by a Skill and the audit criteria, so it
  did not reach every client; it is now canonical in `AGENTS.md`, and `ERR-001` reports a
  bare `Error` in a project that declares a typed error class. The error model is read from
  the whole project (see V2.82): the folder-local reading let a module escape the rule.
- M-65 and M-68: a universal claim written with `always` or `never`, and a cost or speed
  claim such as `lo caro` in a comment, are listed as `NOT VERIFIED` by `CLAIM-001`. The
  detector vocabulary was narrower than the rule, which says `the equivalent` of `every`.
- Coverage: every detector of `workflows/output-compliance.md` that the sweep runs has its
  coverage row and its sweep call, so a removed call is reported (R-138, the V2.77 rule).

The static part reads the repository. The behavioral part extracts the `sh` blocks of
`ERR-001` and `CLAIM-001` from `workflows/output-compliance.md`, runs them on fixtures in a
temporary directory outside the repository, which is removed, and runs a removal probe on
a copy of the sweep. It needs `awk`, `grep`, `sed`, and `mktemp`; without them the
behavioral part is `NOT VERIFIED`.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
ir="skills/implementation-recipes/SKILL.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.81: $1 is missing $3"; failures=1; }
}

# The rule, its registry row, its regression row, and its detector are on every surface.
grep -q '^| M-81 |' "$root/$mr" || { echo "FAIL V2.81: no M-81 row in the registry"; failures=1; }
grep -q '^| R-138 |' "$root/$rmx" || { echo "FAIL V2.81: no R-138 row in the regression matrix"; failures=1; }
grep -q '^### ERR-001 ' "$root/$oc" || { echo "FAIL V2.81: $oc has no ERR-001 section"; failures=1; }
grep -qF '| `ERR-001` |' "$root/$oc" || { echo "FAIL V2.81: the coverage table has no ERR-001 row"; failures=1; }
grep -qF 'error_model_check . $src' "$root/$oc" || { echo "FAIL V2.81: the sweep does not run ERR-001"; failures=1; }
need "$ag" "a failure raised from a module uses the module's typed error class" "the M-81 canonical wording"
need "$mr" "a failure raised from a module uses the module" "the M-81 registry anchor"
need "$ap" "a failure raised from a module uses the module's typed error class" "the M-81 criterion of Dimension 3"
need "$ir" "a failure raised from a module uses" "the M-81 recipe"
need "$oc" "a failure raised from a module uses the module's typed error class" "the M-81 detector statement"
need "$rmx" "R-138" "the R-138 row"
grep -qF 'all|always|never|' "$root/$oc" || { echo "FAIL V2.81: CLAIM-001 has no always and never vocabulary"; failures=1; }
grep -qF 'lo caro' "$root/$oc" || { echo "FAIL V2.81: CLAIM-001 has no cost vocabulary"; failures=1; }

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v sed >/dev/null 2>&1 \
  && command -v mktemp >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.81: awk, grep, sed, or mktemp is not available, the behavioral fixtures were not run"; exit 2; }

# Extracts the sh block of one section of workflows/output-compliance.md. $1 = the rule identifier.
extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v281.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  extract_sec ERR-001 > err.sh
  extract_sec CLAIM-001 > claim.sh
  . ./err.sh && . ./claim.sh || { echo "FAIL V2.81: the detector blocks do not load"; exit 1; }
  mkdir -p src/orders src/billing docs

  # M-81, defect: a bare Error in a module whose sibling error file extends Error.
  printf '%s\n' 'export class OrderImportError extends Error {}' > src/orders/order-import-error.ts
  printf '%s\n' 'export const parse = (v: string) => { throw new Error("bad " + v); };' > src/orders/order-timestamp.ts
  printf '%s\n' 'export const parseOk = (v: string) => { throw new OrderImportError(v); };' > src/orders/order-timestamp-ok.ts
  # M-81, project scope: a module whose folder holds no error file is matched when the project
  # declares a typed class elsewhere (the folder-local reading let it escape).
  mkdir -p src/payments
  printf '%s\n' 'export const pay = () => { throw new Error("declined"); };' > src/payments/pay.ts

  defect="$(error_model_check . src/orders/order-timestamp.ts src/payments/pay.ts)"
  printf '%s\n' "$defect" | grep -qF 'FAIL ERR-001: src/orders/order-timestamp.ts:1:' \
    || { echo "FAIL V2.81: ERR-001 did not report the bare Error with file:line: $defect"; exit 1; }
  printf '%s\n' "$defect" | grep -qF 'FAIL ERR-001: src/payments/pay.ts:1:' \
    || { echo "FAIL V2.81: ERR-001 did not report the module with no error file in its folder: $defect"; exit 1; }

  # M-81, scope limit: a project that declares no typed error class is not matched.
  mkdir -p nomodel/src/billing
  printf '%s\n' 'export const charge = () => { throw new Error("card"); };' > nomodel/src/billing/charge.ts
  nomodel="$(error_model_check nomodel src/billing/charge.ts)"
  [ -z "$nomodel" ] || { echo "FAIL V2.81: ERR-001 reports a project with no error model: $nomodel"; exit 1; }
  twin="$(error_model_check . src/orders/order-timestamp-ok.ts)"
  [ -z "$twin" ] || { echo "FAIL V2.81: ERR-001 reports the typed twin: $twin"; exit 1; }

  # CLAIM-001: an always-claim in a document and a cost claim in a comment are listed with file:line.
  printf '%s\n' '# Contract' '' 'The offset is always UTC.' > docs/contract.md
  printf '%s\n' '// Building the formatter is lo caro.' 'export const f = () => 1;' > src/format.ts
  printf '%s\n' '// plain comment' 'export const g = () => 1;' > src/format-plain.ts
  printf '%s\n' '# Contract' '' 'The offset is preserved as stored.' > docs/contract-ok.md
  claims="$(claim_check . docs/contract.md src/format.ts src/format-plain.ts)"
  printf '%s\n' "$claims" | grep -qF 'NOT VERIFIED CLAIM-001: docs/contract.md:3:' \
    || { echo "FAIL V2.81: CLAIM-001 did not list the always-claim with file:line: $claims"; exit 1; }
  printf '%s\n' "$claims" | grep -qF 'NOT VERIFIED CLAIM-001: src/format.ts:1:' \
    || { echo "FAIL V2.81: CLAIM-001 did not list the cost claim with file:line: $claims"; exit 1; }
  printf '%s\n' "$claims" | grep -q 'format-plain' \
    && { echo "FAIL V2.81: CLAIM-001 lists the plain comment: $claims"; exit 1; }
  quiet="$(claim_check . docs/contract-ok.md src/format-plain.ts)"
  [ -z "$quiet" ] || { echo "FAIL V2.81: CLAIM-001 reports the compliant twin: $quiet"; exit 1; }
  exit 0
) || failures=1

# Removal probe: a copy of the sweep with the ERR-001 call taken out must no longer run it.
sed '/^  sweep_run error_model_check \. \$src$/d' "$root/$oc" > "$fx/sweep-removed.md"
grep -qF 'error_model_check . $src' "$fx/sweep-removed.md" \
  && { echo "FAIL V2.81: the removal probe did not remove the ERR-001 call"; failures=1; }

echo "V2.81 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.82 Regression — Project-Wide Error Model, Error Codes in Both Directions, Entry Points, Validation Order, Read Transactions, and Retry Budgets

Verify that six gaps an external audit exposed are closed on every surface and by a
detector that reports the defect with `file:line` and passes its compliant twin:

- M-81: the error model is a project property. A module whose folder holds no error file
  is matched when the project declares a typed class elsewhere (R-138). The folder-local
  wording is retired and may not return.
- M-77: error codes are declared in both directions. `ERR-002` reports a documented code
  that no test names; `ERR-003` reports an emitted code that no contract declares (R-140).
- M-82: a project's entry point is tested through its real invocation, and its exit status
  is asserted. `ENTRY-001` reports an entry point no test invokes, or one whose status no
  test asserts (R-139).
- M-83: input is validated before any side effect. `VAL-001` reports a resource opened
  before its validator, and lists an opening whose validator is in another file as
  `NOT VERIFIED` (R-141).
- M-84: a paginated read in a loop runs in one read transaction or snapshot. `DB-003`
  reports a page loop with no transaction marker (R-142).
- M-54: a retry budget is a declared bound. `BOUND-001` covers `maxAttempts` and
  `retries` budgets, not only timeouts (R-143).

The static part reads the repository. The behavioral part extracts the `sh` blocks of the
detectors from `workflows/output-compliance.md`, runs them on fixtures in a temporary
directory outside the repository, which is removed, and runs a removal probe on a copy of
the sweep. It needs `awk`, `grep`, `sed`, `tr`, and `mktemp`; without them the behavioral
part is `NOT VERIFIED`.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
ir="skills/implementation-recipes/SKILL.md"
ts="skills/testing-strategy/SKILL.md"
db="skills/database-engineering/SKILL.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.82: $1 is missing $3"; failures=1; }
}

# The canonical wording of the four rules, and of the two expanded rules, is in AGENTS.md.
need "$ag" "unless the project has no error model and that is stated" "the M-81 project-scope wording"
need "$ag" "every error code a boundary emits is declared in the contract" "the M-77 two-direction wording"
need "$ag" "is tested through its real invocation" "the M-82 canonical wording"
need "$ag" "is validated before any side effect" "the M-83 canonical wording"
need "$ag" "runs in one read transaction or snapshot" "the M-84 canonical wording"
need "$ag" "a retry budget (the number of attempts" "the M-54 retry-budget wording"

# Every required surface of M-81 to M-84 carries its anchor.
need "$ir" "unless the project has no error model and that is stated" "the M-81 recipe"
need "$ap" "unless the project has no error model and that is stated" "the M-81 criterion of Dimension 3"
need "$oc" "unless the project has no error model and that is stated" "the M-81 detector statement"
need "$ts" "tested through its real invocation" "the M-82 testing-strategy instruction"
need "$ir" "tested through its real invocation" "the M-82 recipe"
need "$ap" "is tested through its real invocation" "the M-82 criterion of Dimension 7"
need "$oc" "tested through its real invocation" "the M-82 detector statement"
need "$mr" "tested through its real invocation" "the M-82 registry anchor"
need "$ir" "is validated before any side effect" "the M-83 recipe"
need "$ap" "is validated before any side effect" "the M-83 criterion of Dimension 3"
need "$oc" "is validated before any side effect" "the M-83 detector statement"
need "$mr" "is validated before any side effect" "the M-83 registry anchor"
need "$db" "runs in one read transaction or snapshot" "the M-84 database instruction"
need "$ir" "runs in one read transaction or snapshot" "the M-84 recipe"
need "$ap" "runs in one read transaction or snapshot" "the M-84 criterion of Dimension 5"
need "$oc" "runs in one read transaction or snapshot" "the M-84 detector statement"
need "$mr" "runs in one read transaction or snapshot" "the M-84 registry anchor"
need "$ap" "every error code a boundary emits is declared" "the M-77 criterion of Dimension 4"
need "$vs" "is validated before any side effect" "the M-83 statement of this check"
need "$vs" "runs in one read transaction or snapshot" "the M-84 statement of this check"

# Registry rows, regression rows, sections, coverage rows, and sweep calls.
for id in M-82 M-83 M-84; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.82: no $id row in the registry"; failures=1; }
done
for id in R-139 R-140 R-141 R-142 R-143; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.82: no $id row in the regression matrix"; failures=1; }
done
for id in ERR-002 ERR-003 ENTRY-001 VAL-001 DB-003; do
  grep -qF "| \`$id\` |" "$root/$oc" || { echo "FAIL V2.82: the coverage table has no $id row"; failures=1; }
done
for h in "### ERR-002 " "### ENTRY-001 " "### VAL-001 " "### DB-003 "; do
  grep -q "^$h" "$root/$oc" || { echo "FAIL V2.82: $oc has no section starting with '$h'"; failures=1; }
done
for call in 'error_outcome_check . $src -- $tests -- $contracts' 'entry_point_check . $src -- $tests' 'validation_order_check . $src' 'read_transaction_check . $src' 'error_model_check . $src' 'bound_test_check . $src -- $tests'; do
  grep -qF -- "  sweep_run $call" "$root/$oc" || { echo "FAIL V2.82: the sweep does not run: $call"; failures=1; }
done

# The folder-local wording of the error model is retired. The registry and this check record it on purpose.
retired="$(grep -rlF 'a module has an error model when a sibling file' "$root" --include='*.md' | grep -vE '/(references/mandatory-rules\.md|workflows/system-validation\.md)$')"
[ -z "$retired" ] || { echo "FAIL V2.82: the folder-local error model wording is still present in: $retired"; failures=1; }

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v sed >/dev/null 2>&1 \
  && command -v tr >/dev/null 2>&1 && command -v mktemp >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.82: awk, grep, sed, tr, or mktemp is not available, the behavioral fixtures were not run"; exit 2; }

# Extracts the sh blocks of one section of workflows/output-compliance.md. $1 = the rule identifier.
extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v282.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  extract_sec ERR-001 > err1.sh
  extract_sec ERR-002 > err2.sh
  extract_sec ENTRY-001 > entry.sh
  extract_sec VAL-001 > val.sh
  extract_sec DB-003 > db3.sh
  extract_sec BOUND-001 > bound.sh
  extract_sec REPORT-001 > rep.sh
  . ./err1.sh && . ./err2.sh && . ./entry.sh && . ./val.sh && . ./db3.sh && . ./bound.sh \
    || { echo "FAIL V2.82: the detector blocks do not load"; exit 1; }

  # M-81, defect: a module whose folder holds no error file, in a project that declares a typed class elsewhere.
  mkdir -p src/orders src/payments
  printf '%s\n' 'export class OrderImportError extends Error {}' > src/orders/order-import-error.ts
  printf '%s\n' 'export const pay = () => { throw new Error("declined"); };' > src/payments/pay.ts
  printf '%s\n' 'export const pay = () => { throw new OrderImportError("declined"); };' > src/payments/pay-ok.ts
  e1="$(error_model_check . src/payments/pay.ts)"
  printf '%s\n' "$e1" | grep -qF 'FAIL ERR-001: src/payments/pay.ts:1:' \
    || { echo "FAIL V2.82: ERR-001 did not report the module outside the error folder: $e1"; exit 1; }
  e2="$(error_model_check . src/payments/pay-ok.ts)"
  [ -z "$e2" ] || { echo "FAIL V2.82: ERR-001 reports the typed twin: $e2"; exit 1; }

  # M-77, defect: a documented code with no test, and an emitted code no contract declares.
  mkdir -p tests docs
  printf '%s\n' '# ETL contract' '' '`ETL_SOURCE_FAILED` is raised when the source fails.' '`ETL_OK_CODE` is an error code for a clean run.' > docs/contract.md
  printf '%s\n' 'throw new EtlError("ETL_SOURCE_FAILED");' 'const code = "ETL_UNDECLARED";' 'export const ok = "ETL_OK_CODE";' > src/etl.ts
  printf '%s\n' 'test("ETL_OK_CODE", () => {});' > tests/etl.test.ts
  e3="$(error_outcome_check . src/etl.ts -- tests/etl.test.ts -- docs/contract.md)"
  printf '%s\n' "$e3" | grep -qF 'FAIL ERR-002: docs/contract.md:3:' \
    || { echo "FAIL V2.82: ERR-002 did not report the documented code with no test: $e3"; exit 1; }
  printf '%s\n' "$e3" | grep -qF 'FAIL ERR-003: src/etl.ts:2:' \
    || { echo "FAIL V2.82: ERR-003 did not report the emitted code no contract declares: $e3"; exit 1; }
  printf '%s\n' 'export const ok = "ETL_OK_CODE";' > src/etl-ok.ts
  printf '%s\n' '# ETL contract' '' '`ETL_OK_CODE` is an error code for a clean run.' > docs/contract-ok.md
  e4="$(error_outcome_check . src/etl-ok.ts -- tests/etl.test.ts -- docs/contract-ok.md)"
  [ -z "$e4" ] || { echo "FAIL V2.82: ERR-002 or ERR-003 reports the declared and tested twin: $e4"; exit 1; }

  # A-11: gate outputs and this system's environment variables are not error codes; a real code still fails.
  printf '%s\n' '`NO_ACTION` is the output for an error with no write.' '`AI_ENGINEERING_GUARD_ROOTS` sets the roots; a bad value is an error.' '`PAYMENT_FAILED` is an error code.' > docs/gate.md
  e5="$(error_outcome_check . -- tests/etl.test.ts -- docs/gate.md)"
  [ "$(printf '%s\n' "$e5" | cut -d: -f2,3 | tr -d '\n')" = " docs/gate.md:1 docs/gate.md:3" ] \
    || { echo "FAIL V2.82: ERR-002 without the Skill Gate must report NO_ACTION and PAYMENT_FAILED only: $e5"; exit 1; }
  mkdir -p workflows && : > workflows/self-learning.md
  e6="$(error_outcome_check . -- tests/etl.test.ts -- docs/gate.md)"
  [ "$(printf '%s\n' "$e6" | cut -d: -f2,3 | tr -d '\n')" = " docs/gate.md:3" ] \
    || { echo "FAIL V2.82: ERR-002 with the Skill Gate must report PAYMENT_FAILED only: $e6"; exit 1; }
  rm -f workflows/self-learning.md

  # M-82, defect: an entry point no test invokes; then one whose exit status no test asserts.
  mkdir -p src/cli
  printf '%s\n' 'const args = process.argv.slice(2);' 'process.exit(args.length ? 0 : 2);' > src/cli/run.ts
  printf '%s\n' 'import { add } from "../src/math";' 'test("adds", () => {});' > tests/math.test.ts
  e5="$(entry_point_check . src/cli/run.ts -- tests/math.test.ts)"
  printf '%s\n' "$e5" | grep -qF 'FAIL ENTRY-001: src/cli/run.ts:1: an entry point that no test invokes' \
    || { echo "FAIL V2.82: ENTRY-001 did not report the entry point no test invokes: $e5"; exit 1; }
  printf '%s\n' 'import { execFile } from "node:child_process";' 'test("runs", async () => { await execFile("tsx", ["src/cli/run.ts"]); });' > tests/run-noexit.test.ts
  e6="$(entry_point_check . src/cli/run.ts -- tests/run-noexit.test.ts)"
  printf '%s\n' "$e6" | grep -qF 'FAIL ENTRY-001: src/cli/run.ts:1: the entry point sets an exit status' \
    || { echo "FAIL V2.82: ENTRY-001 did not report the status no test asserts: $e6"; exit 1; }
  printf '%s\n' 'import { execFile } from "node:child_process";' 'test("exits 2 without arguments", async () => { const r = await execFile("tsx", ["src/cli/run.ts"]); expect(r.exitCode).toBe(2); });' > tests/run.test.ts
  e7="$(entry_point_check . src/cli/run.ts -- tests/run.test.ts)"
  [ -z "$e7" ] || { echo "FAIL V2.82: ENTRY-001 reports the tested twin: $e7"; exit 1; }

  # M-83, defect: a database opened before the argument is parsed; the twin validates first;
  # an opening whose validator is in another file is listed as NOT VERIFIED.
  printf '%s\n' 'const db = new Database(process.argv[3]);' 'const day = parseDay(process.argv[2]);' > src/cli/bad.ts
  printf '%s\n' 'const day = parseDay(process.argv[2]);' 'const db = new Database(process.argv[3]);' > src/cli/good.ts
  printf '%s\n' 'const db = new Database(process.argv[3]);' > src/cli/split.ts
  v1="$(validation_order_check . src/cli/bad.ts)"
  printf '%s\n' "$v1" | grep -qF 'FAIL VAL-001: src/cli/bad.ts:1:' \
    || { echo "FAIL V2.82: VAL-001 did not report the database opened before its validator: $v1"; exit 1; }
  v2="$(validation_order_check . src/cli/good.ts)"
  [ -z "$v2" ] || { echo "FAIL V2.82: VAL-001 reports the validate-first twin: $v2"; exit 1; }
  v3="$(validation_order_check . src/cli/split.ts)"
  printf '%s\n' "$v3" | grep -qF 'NOT VERIFIED VAL-001: src/cli/split.ts:1:' \
    || { echo "FAIL V2.82: VAL-001 did not list the opening with no validator in its file: $v3"; exit 1; }

  # M-84, defect: a page loop with no read transaction; the twin wraps it in one.
  mkdir -p src/repo
  printf '%s\n' 'export const readAll = (db) => {' '  let page = 0; const out = [];' '  while (true) {' '    const rows = db.prepare("SELECT id FROM charges LIMIT ? OFFSET ?").all(50, page * 50);' '    if (rows.length === 0) break; out.push(...rows); page++;' '  }' '  return out;' '};' > src/repo/page.ts
  printf '%s\n' 'export const readAll = (db) => db.transaction(() => {' '  let page = 0; const out = [];' '  while (true) {' '    const rows = db.prepare("SELECT id FROM charges LIMIT ? OFFSET ?").all(50, page * 50);' '    if (rows.length === 0) break; out.push(...rows); page++;' '  }' '  return out;' '})();' > src/repo/page-tx.ts
  d1="$(read_transaction_check . src/repo/page.ts)"
  printf '%s\n' "$d1" | grep -qF 'FAIL DB-003: src/repo/page.ts:4:' \
    || { echo "FAIL V2.82: DB-003 did not report the page loop with no transaction: $d1"; exit 1; }
  d2="$(read_transaction_check . src/repo/page-tx.ts)"
  [ -z "$d2" ] || { echo "FAIL V2.82: DB-003 reports the transactional twin: $d2"; exit 1; }

  # M-54, defect: a retry budget no test holds; then a test that holds the dependency.
  mkdir -p src/net
  printf '%s\n' 'export const MAX = { maxAttempts: 3 };' 'export const run = () => MAX.maxAttempts;' > src/net/retry.ts
  printf '%s\n' 'import { run } from "../src/other";' 'test("other", () => {});' > tests/other.test.ts
  b1="$(bound_test_check . src/net/retry.ts -- tests/other.test.ts)"
  printf '%s\n' "$b1" | grep -qF 'FAIL BOUND-001: src/net/retry.ts:1: a bound is declared, and no test imports retry' \
    || { echo "FAIL V2.82: BOUND-001 did not report the retry budget with no holding test: $b1"; exit 1; }
  printf '%s\n' 'import { run } from "../src/net/retry";' 'test("retries until the budget is spent", () => { new Promise(() => {}); });' > tests/retry.test.ts
  b2="$(bound_test_check . src/net/retry.ts -- tests/retry.test.ts)"
  [ -z "$b2" ] || { echo "FAIL V2.82: BOUND-001 reports the holding twin: $b2"; exit 1; }

  # M-80, the verdict matrix: an unnumbered matrix is not held to 14 rows (its own rule
  # says only a numbered matrix must number every dimension); a numbered matrix of 3 rows is.
  . ./rep.sh || { echo "FAIL V2.82: the REPORT-001 block does not load"; exit 1; }
  printf '%s\n' '| Dimension | Status | Reason |' '|---|---|---|' '| Structure | PASS | `structure checks` exit 0 |' '| Behavior | PASS | `fixtures` exit 0 |' > unnumbered.md
  r1="$(report_matrix_check . unnumbered.md)"
  [ -z "$r1" ] || { echo "FAIL V2.82: REPORT-001 holds an unnumbered matrix to 14 rows: $r1"; exit 1; }
  printf '%s\n' '| Dimension | Status | Reason |' '|---|---|---|' '| 1 | PASS | ok |' '| 2 | PASS | ok |' '| 3 | PASS | ok |' > numbered.md
  r2="$(report_matrix_check . numbered.md)"
  printf '%s\n' "$r2" | grep -qF 'the numbered dimension matrix has 3 numbered rows' \
    || { echo "FAIL V2.82: REPORT-001 did not hold a numbered 3-row matrix to 14: $r2"; exit 1; }
  exit 0
) || failures=1

# Removal probe: a copy of the sweep with the ERR-002 call taken out must no longer run it.
sed '/^  sweep_run error_outcome_check \. \$src -- \$tests -- \$contracts$/d' "$root/$oc" > "$fx/sweep-removed.md"
grep -qF 'error_outcome_check . $src -- $tests -- $contracts' "$fx/sweep-removed.md" \
  && { echo "FAIL V2.82: the removal probe did not remove the ERR-002 call"; failures=1; }

echo "V2.82 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.83 Regression — Commit Gate, Pre-existing Findings, Consumer Groups, Citations, Index Coverage, Permission Grants, Commit Scope, Performance Metrics, and Teardown

Verify that the holes an external audit exposed are closed on every surface, and that
each detector reports its defect with `file:line` and passes its compliant twin:

- M-08: the structural compliance check is a blocking gate of the commit workflow. The
  commit proposal runs it in Phase 2 and blocks in Phase 13 on its `FAIL`, and
  project validation states that a `FAIL` blocks the gate that runs it (R-144). The
  TYPE-001 detection is run on a mixed fixture by the behavioral audit of
  `workflows/system-audit.md`, not by this script.
- M-47 and M-78: a pre-existing violation in a modified test file is printed as a
  `FINDING` and is not dropped; `TYPE-002` is an executable comparison of consumer
  sets; a citation in a decision note or contract document, in or out of a table, is
  checked (R-145).
- M-85: a query predicate is served by an index led by its column. `DB-004` reports a
  `WHERE` equality with no such index, and a `JOIN` statement is `NOT VERIFIED` (R-146).
- M-86: a permission grant the approved requirement does not name is a human gate.
  `AUTH-002` reports each grant added to an authorization file (R-147).
- M-87: a proposed commit carries only the commits of the approved scope. `COMMIT-002`
  reports each foreign commit with its path (R-148).
- M-88: a performance criterion is `PASS` only against a metric and a threshold, and
  alignment asks for both before implementation (R-149). The alignment gate is a
  conversational procedure; this check verifies its wording, not its execution.
- M-89: a teardown the requirement asks for is listed in the phase plan with its target
  path and authorization status (R-150).
- M-80: a red gate attributed `BASELINE_FAILURE` states the count of its failing files, so
  the attribution is not a bare word (R-137). The plan is a conversational artifact; this
  check verifies its wording.

The static part reads the repository. The behavioral part extracts the `sh` blocks of the
detectors from `workflows/output-compliance.md`, runs them on fixtures in a temporary
directory outside the repository, which is removed, and uses a git fixture for `AUTH-002`
and `COMMIT-002`. It needs `awk`, `grep`, `sed`, `tr`, `perl`, `git`, and `mktemp`; without
them the behavioral part is `NOT VERIFIED`, never passed.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
db="skills/database-engineering/SKILL.md"
cm="workflows/commit.md"
pv="workflows/project-validation.md"
tc="workflows/task-to-code.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.83: $1 is missing $3"; failures=1; }
}

# The canonical wording of M-85 to M-89 is in AGENTS.md, and every required surface carries its anchor.
need "$ag" "is served by an index whose leading column is the predicate's column" "the M-85 canonical wording"
need "$ag" "a permission, role, scope, or access rule that the approved requirement does not name" "the M-86 canonical wording"
need "$ag" "carries only the commits of the approved scope" "the M-87 canonical wording"
need "$ag" "a measurable metric and a threshold" "the M-88 canonical wording"
need "$ag" "is listed in the phase plan with its target path" "the M-89 canonical wording"
need "$db" "is served by an index whose leading column is the predicate's column" "the M-85 database instruction"
need "$ap" "is served by an index whose leading column is the predicate's column" "the M-85 criterion of Dimension 5"
need "$ap" "a permission, role, scope, or access rule that the approved requirement does not name" "the M-86 criterion of Dimension 6"
need "$ap" "a measurable metric and a threshold" "the M-88 criterion of Dimension 8"
need "$oc" "is served by an index whose leading column is the predicate's column" "the M-85 detector statement"
need "$oc" "a permission, role, scope, or access rule that the approved requirement does not name" "the M-86 detector statement"
need "$oc" "carries only the commits of the approved scope" "the M-87 detector statement"
need "$oc" "is printed as \`finding\`" "the M-47 FINDING wording of TEST-001 and TEST-002"
need "$oc" "a citation outside a table" "the M-78 scope wording of DEC-002"
need "$tc" "a measurable metric and a threshold" "the M-88 alignment step"
need "$tc" "is listed in the phase plan with its target path" "the M-89 plan step"
need "$tc" "a permission, role, scope, or access rule that the approved requirement does not name" "the M-86 alignment step"
need "$cm" "structural compliance is a blocking gate of this workflow" "the M-08 commit gate"
need "$cm" "carries only the commits of the approved scope" "the M-87 commit instruction"
need "$pv" "a \`FAIL\` of that check blocks every gate that runs it" "the M-08 blocking wording of project validation"

# Registry rows M-85 to M-89 and the M-08 surface; regression rows R-144 to R-150.
for id in M-85 M-86 M-87 M-88 M-89; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.83: no $id row in the registry"; failures=1; }
done
grep "^| M-08 |" "$root/$mr" | grep -qF 'workflows/commit.md' || { echo "FAIL V2.83: the M-08 row does not list workflows/commit.md as a surface"; failures=1; }
for id in R-144 R-145 R-146 R-147 R-148 R-149 R-150; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.83: no $id row in the regression matrix"; failures=1; }
done

# Coverage rows and sections of the new and changed detectors, and the sweep call of DB-004.
for id in DB-004 AUTH-002 COMMIT-002; do
  grep -qF "| \`$id\` |" "$root/$oc" || { echo "FAIL V2.83: the coverage table has no $id row"; failures=1; }
  grep -q "^### $id " "$root/$oc" || { echo "FAIL V2.83: $oc has no section for $id"; failures=1; }
done
grep -qF "| \`TYPE-002\` | contract files named by \`TYPE-001\`; \`consumer_group_check\`" "$root/$oc" \
  || { echo "FAIL V2.83: the coverage table does not name consumer_group_check for TYPE-002"; failures=1; }
grep -qF -- "  sweep_run index_coverage_check . \$src \$migrations" "$root/$oc" \
  || { echo "FAIL V2.83: the whole-project sweep does not run index_coverage_check"; failures=1; }

# Removal probe: a copy of the sweep without the DB-004 call must no longer run it.
fx0="$(mktemp -d "${TMPDIR:-/tmp}/v283.XXXXXX")"
trap 'rm -rf "$fx0"' EXIT
sed '/^  sweep_run index_coverage_check \. \$src \$migrations$/d' "$root/$oc" > "$fx0/sweep-removed.md"
grep -qF -- "  sweep_run index_coverage_check . \$src \$migrations" "$fx0/sweep-removed.md" \
  && { echo "FAIL V2.83: the removal probe did not remove the DB-004 call"; failures=1; }
rm -rf "$fx0"

command -v awk >/dev/null 2>&1 && command -v grep >/dev/null 2>&1 && command -v sed >/dev/null 2>&1 \
  && command -v tr >/dev/null 2>&1 && command -v mktemp >/dev/null 2>&1 \
  && command -v perl >/dev/null 2>&1 && command -v git >/dev/null 2>&1 || {
  echo "NOT VERIFIED V2.83: awk, grep, sed, tr, mktemp, perl, or git is not available, the behavioral fixtures were not run"; exit 2; }

# Extracts the sh block of one section of workflows/output-compliance.md. $1 = the rule identifier.
extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v283.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  extract_sec DEC-002 > dec2.sh
  extract_sec TYPE-002 > type2.sh
  extract_sec DB-004 > db4.sh
  extract_sec AUTH-002 > auth.sh
  extract_sec COMMIT-002 > commit2.sh
  awk '/^test_api_check\(\) \{/{on=1} on{print} on && /^\}$/{exit}' "$root/$oc" > testapi.sh
  . ./dec2.sh && . ./type2.sh && . ./db4.sh && . ./auth.sh && . ./commit2.sh && . ./testapi.sh \
    || { echo "FAIL V2.83: the detector blocks do not load"; exit 1; }

  # M-47, defect: a modified test file whose it( case exists in the base revision is a FINDING,
  # and an it( case added by the change is a FAIL. The clean file, with only test(), prints nothing.
  mkdir -p tests
  printf '%s\n' 'import { test } from "vitest";' 'it("old case", () => {});' 'it("new case", () => {});' > tests/mod.test.ts
  printf '%s\n' 3 > added.txt
  t1="$(test_api_check tests/mod.test.ts added.txt)"; t1s=$?
  printf '%s\n' "$t1" | grep -qF 'FINDING TEST-002: tests/mod.test.ts:2:' \
    || { echo "FAIL V2.83: TEST-002 did not report the pre-existing it( as a FINDING: $t1"; exit 1; }
  printf '%s\n' "$t1" | grep -qF 'FAIL TEST-002: tests/mod.test.ts:3:' \
    || { echo "FAIL V2.83: TEST-002 did not report the added it( as a FAIL: $t1"; exit 1; }
  [ "$t1s" -ne 0 ] || { echo "FAIL V2.83: TEST-002 passed a file with an added it("; exit 1; }
  printf '%s\n' 'import { test } from "vitest";' 'it("old case", () => {});' > tests/pre.test.ts
  printf '%s\n' 9 > added2.txt
  t2="$(test_api_check tests/pre.test.ts added2.txt)"; t2s=$?
  printf '%s\n' "$t2" | grep -qF 'FINDING TEST-002: tests/pre.test.ts:2:' \
    || { echo "FAIL V2.83: TEST-002 dropped a pre-existing violation: $t2"; exit 1; }
  [ "$t2s" -eq 0 ] || { echo "FAIL V2.83: a pre-existing FINDING blocks the task: status $t2s"; exit 1; }
  printf '%s\n' 'import { test } from "vitest";' 'test("old case", () => {});' 'test("new case", () => {});' > tests/clean.test.ts
  printf '%s\n' 3 > added3.txt
  t3="$(test_api_check tests/clean.test.ts added3.txt)"
  [ -z "$t3" ] || { echo "FAIL V2.83: TEST-002 reports the test() twin: $t3"; exit 1; }

  # TYPE-002, defect: a contract whose types have different consumers; the twin whose types share one consumer set.
  mkdir -p src/contracts src/a src/b
  printf '%s\n' 'export interface Alpha { id: string }' 'export interface Beta { id: number }' > src/contracts/mixed.ts
  printf '%s\n' 'import { Alpha } from "../contracts/mixed";' > src/a/comp.ts
  printf '%s\n' 'import { Beta } from "../contracts/mixed";' > src/b/svc.ts
  y1="$(consumer_group_check . src/contracts/mixed.ts)"
  printf '%s\n' "$y1" | grep -qF 'FAIL TYPE-002: src/contracts/mixed.ts:2: Beta is consumed by a different set of files' \
    || { echo "FAIL V2.83: TYPE-002 did not report the type with different consumers: $y1"; exit 1; }
  printf '%s\n' 'import { Alpha, Beta } from "../contracts/mixed";' > src/a/comp.ts
  rm -f src/b/svc.ts
  y2="$(consumer_group_check . src/contracts/mixed.ts)"
  [ -z "$y2" ] || { echo "FAIL V2.83: TYPE-002 reports the shared-consumer twin: $y2"; exit 1; }
  mkdir -p nosrc
  printf '%s\n' 'export interface Gamma { id: string }' > nosrc/lib.ts
  y3="$(consumer_group_check "$fx/nosrc" lib.ts)"
  printf '%s\n' "$y3" | grep -qF 'NOT VERIFIED TYPE-002: lib.ts: there is no src/ folder' \
    || { echo "FAIL V2.83: TYPE-002 passes a project with no src/ folder: $y3"; exit 1; }

  # DEC-002, defect: a citation in prose that points 6 lines away from the identifier; the twin cites the line.
  mkdir -p docs/decisions
  printf '%s\n' 'export function a() {}' 'const x = 1;' 'export function invalidate() {}' 'const y = 2;' \
    'const z = 3;' 'const w = 4;' 'const v = 5;' 'const u = 6;' 'const t = 7;' 'const s = 8;' > src/store.ts
  printf '%s\n' 'The cache is cleared by `invalidate` at src/store.ts:9.' > docs/decisions/d1.md
  printf '%s\n' 'The cache is cleared by `invalidate` at src/store.ts:3.' > docs/decisions/d2.md
  c1="$(decision_citation_check . docs/decisions/d1.md)"
  printf '%s\n' "$c1" | grep -qF 'FAIL DEC-002: docs/decisions/d1.md:1: src/store.ts:9 does not show invalidate within 5 lines' \
    || { echo "FAIL V2.83: DEC-002 did not report the stale citation in prose: $c1"; exit 1; }
  c2="$(decision_citation_check . docs/decisions/d2.md)"
  [ -z "$c2" ] || { echo "FAIL V2.83: DEC-002 reports the twin that cites the line: $c2"; exit 1; }
  # DEC-002, a cited path with an at sign (the manifest naming of this repository, name@version.md):
  # the defect cites a line 6 away and is reported with the whole path; the twin cites the line.
  mkdir -p manifests
  printf '%s\n' '| a | 1 |' '| b | 2 |' '| tdd | 3 |' '| c | 4 |' '| d | 5 |' '| e | 6 |' '| f | 7 |' '| g | 8 |' '| h | 9 |' > manifests/rules@1.md
  printf '%s\n' 'The `tdd` row routes the trigger (manifests/rules@1.md:9).' > docs/decisions/d3.md
  printf '%s\n' 'The `tdd` row routes the trigger (manifests/rules@1.md:3).' > docs/decisions/d4.md
  c3="$(decision_citation_check . docs/decisions/d3.md)"
  printf '%s\n' "$c3" | grep -qF 'FAIL DEC-002: docs/decisions/d3.md:1: manifests/rules@1.md:9 does not show tdd within 5 lines' \
    || { echo "FAIL V2.83: DEC-002 did not report the stale citation of a path with an at sign: $c3"; exit 1; }
  c4="$(decision_citation_check . docs/decisions/d4.md)"
  [ -z "$c4" ] || { echo "FAIL V2.83: DEC-002 reports the twin that cites a path with an at sign: $c4"; exit 1; }

  # DB-004, defect: a WHERE equality on user_id with no index led by it; the twin adds the index;
  # a JOIN statement is NOT VERIFIED rather than passed.
  mkdir -p migrations
  printf '%s\n' 'CREATE TABLE saved_methods (id INTEGER PRIMARY KEY, user_id TEXT NOT NULL, label TEXT);' \
    'CREATE INDEX idx_label ON saved_methods (label);' > migrations/001.sql
  mkdir -p src/db
  printf '%s\n' 'export const list = (db, u) => db.prepare("SELECT id, label FROM saved_methods WHERE user_id = ? ORDER BY id").all(u);' > src/db/store.ts
  g1="$(index_coverage_check . src/db/store.ts migrations/001.sql)"
  printf '%s\n' "$g1" | grep -qF 'FAIL DB-004: src/db/store.ts:1: user_id = ? on table saved_methods has no index' \
    || { echo "FAIL V2.83: DB-004 did not report the predicate with no index: $g1"; exit 1; }
  printf '%s\n' 'CREATE INDEX idx_user ON saved_methods (user_id, label);' >> migrations/001.sql
  g2="$(index_coverage_check . src/db/store.ts migrations/001.sql)"
  [ -z "$g2" ] || { echo "FAIL V2.83: DB-004 reports the twin with the index: $g2"; exit 1; }
  printf '%s\n' 'export const join = (db) => db.prepare("SELECT a.id FROM saved_methods a JOIN users b ON b.id = a.user_id WHERE a.label = ?").all();' > src/db/join.ts
  g3="$(index_coverage_check . src/db/join.ts migrations/001.sql)"
  printf '%s\n' "$g3" | grep -qF 'NOT VERIFIED DB-004: src/db/join.ts:1: label = ? is in a statement with a JOIN' \
    || { echo "FAIL V2.83: DB-004 passed or failed a JOIN statement instead of NOT VERIFIED: $g3"; exit 1; }

  # AUTH-002, defect: a permission grant added to an authorization file; the twin adds none.
  rm -rf repo && mkdir repo && cd repo || exit 1
  git init -q && mkdir -p src/auth
  printf '%s\n' 'export const policy = {' '  admin: ["read", "write"],' '};' > src/auth/authorization-policy.ts
  git add -A && git -c user.email=v@v -c user.name=v commit -qm base
  printf '%s\n' 'export const policy = {' '  admin: ["read", "write"],' '  viewer: ["read"],' '};' > src/auth/authorization-policy.ts
  a1="$(authorization_grant_check HEAD src/auth/authorization-policy.ts)"
  printf '%s\n' "$a1" | grep -qF 'FAIL AUTH-002: src/auth/authorization-policy.ts:3: an added permission grant' \
    || { echo "FAIL V2.83: AUTH-002 did not report the added grant: $a1"; exit 1; }
  git checkout -q -- src/auth/authorization-policy.ts
  a2="$(authorization_grant_check HEAD src/auth/authorization-policy.ts)"
  [ -z "$a2" ] || { echo "FAIL V2.83: AUTH-002 reports the twin with no grant: $a2"; exit 1; }
  # AUTH-002 keeps matching the path as given: a mixed-case authorization path is not read
  # (the shared is_authorization_path does not lowercase; only AUDIT-SKIP-001 does).
  mkdir -p src/Security
  printf '%s\n' 'export const grants = {' '  admin: ["read"],' '};' > src/Security/Roles.ts
  git add -A && git -c user.email=v@v -c user.name=v commit -qm mixed
  printf '%s\n' 'export const grants = {' '  admin: ["read"],' '  viewer: ["read"],' '};' > src/Security/Roles.ts
  a3="$(authorization_grant_check HEAD src/Security/Roles.ts)"
  [ -z "$a3" ] || { echo "FAIL V2.83: AUTH-002 now reads a mixed-case path it did not read before: $a3"; exit 1; }
  is_authorization_path src/auth/x.ts || { echo "FAIL V2.83: is_authorization_path rejects src/auth/x.ts"; exit 1; }
  ! is_authorization_path src/Security/Roles.ts || { echo "FAIL V2.83: is_authorization_path lowercases the path"; exit 1; }
  git checkout -q -- src/Security/Roles.ts

  # COMMIT-002, defect: a foreign commit on top of the base; the twin names its path in the approved scope.
  cd "$fx" && rm -rf repo2 && mkdir repo2 && cd repo2 || exit 1
  git init -q && mkdir -p src docs
  commit_as() { git -c user.email=v@v -c user.name=v commit -qm "$1"; }
  echo base > docs/base.md && git add -A && commit_as base
  base_rev="$(git rev-parse HEAD)"
  echo a > src/a.ts && git add -A && commit_as "in scope"
  echo o > src/other.ts && git add -A && commit_as "foreign task"
  printf '%s\n' src/a.ts > manifest.txt
  k1="$(out_of_scope_commit_check "$base_rev" manifest.txt)"
  printf '%s\n' "$k1" | grep -qF 'FAIL COMMIT-002:' && printf '%s\n' "$k1" | grep -qF 'touches src/other.ts' \
    || { echo "FAIL V2.83: COMMIT-002 did not report the foreign commit with its path: $k1"; exit 1; }
  [ "$(printf '%s\n' "$k1" | grep -c 'FAIL COMMIT-002')" = 1 ] \
    || { echo "FAIL V2.83: COMMIT-002 reported more than the one foreign commit: $k1"; exit 1; }
  printf '%s\n' src/a.ts src/other.ts > manifest2.txt
  k2="$(out_of_scope_commit_check "$base_rev" manifest2.txt)"
  [ -z "$k2" ] || { echo "FAIL V2.83: COMMIT-002 reports the twin whose scope names the path: $k2"; exit 1; }
  cd "$fx" || exit 1

  # REPORT-001, defect: a red gate attributed BASELINE_FAILURE with no count of the failing files; the twin states the count.
  extract_sec REPORT-001 > rep.sh && . ./rep.sh || { echo "FAIL V2.83: the REPORT-001 block does not load"; exit 1; }
  printf '%s\n' '# Gate' 'npm run format:check fails: BASELINE_FAILURE, outside the change set.' > rep1.md
  p1="$(report_matrix_check . rep1.md)"
  printf '%s\n' "$p1" | grep -qF 'FAIL REPORT-001: rep1.md:2: a gate attributed BASELINE_FAILURE states no count' \
    || { echo "FAIL V2.83: REPORT-001 did not report the BASELINE_FAILURE with no count: $p1"; exit 1; }
  printf '%s\n' '# Gate' 'npm run format:check fails: 17 files, BASELINE_FAILURE, first at src/a.ts:1, outside the change set.' > rep2.md
  p2="$(report_matrix_check . rep2.md)"
  printf '%s\n' "$p2" | grep -q 'states no count' && { echo "FAIL V2.83: REPORT-001 reports the counted twin: $p2"; exit 1; }
  exit 0
) || failures=1

echo "V2.83 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.84 Regression — Scope Manifest, Analysis-Only Requests, Approval Quotes, Teardown Gate, and Verdict Statuses

Verify that the holes the external audit exposed are closed on every surface, and that
each detector reports its defect with `file:line` and passes its compliant twin:

- M-90: the approved scope manifest is recorded at alignment before the first file write,
  and `SCOPE-001` reads tracked and untracked files and fails a change set with no
  recorded manifest (R-151).
- M-91: an analysis or decision request authorizes no file change in any project,
  including a scratch project; an empty manifest makes any changed file a `FAIL`;
  an estimate is the only exception that writes a project document and names the estimation document required by
  `workflows/estimation.md` as its only manifest path (R-152).
- M-92: a claimed human approval quotes the verbatim user message and its turn;
  `APPROVAL-001` reports an uncited claim as `NOT VERIFIED` (R-153).
- M-93: a teardown recorded `NOT DONE` in the checkpoint blocks the commit proposal;
  `TEARDOWN-001` reports the open step (R-154).
- M-80: a verdict-matrix row with a qualified status or an unenumerated status is a
  `FAIL` of `REPORT-001`, never skipped (R-155).

The static part reads the repository. The behavioral part extracts the `sh` blocks of
`SCOPE-001`, `REPORT-001`, `APPROVAL-001`, and `TEARDOWN-001` from
`workflows/output-compliance.md`, runs them on fixtures in a temporary directory outside
the repository, which is removed, and uses a git fixture for `SCOPE-001`. It needs `awk`,
`grep`, `sed`, `tr`, `git`, and `mktemp`; without them the behavioral part is
`NOT VERIFIED`, never passed.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
tc="workflows/task-to-code.md"
cm="workflows/commit.md"
sr="workflows/session-resilience.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.84: $1 is missing $3"; failures=1; }
}

# The canonical wording of M-90 to M-93 is in AGENTS.md, and each listed surface carries its anchor.
need "$ag" "is recorded at alignment before the first file write" "the M-90 canonical wording"
need "$ag" "authorizes no file change in any project" "the M-91 canonical wording"
need "$ag" "quotes the verbatim user message and its turn" "the M-92 canonical wording"
need "$ag" "blocks the commit proposal until the user resolves it or accepts it in writing" "the M-93 canonical wording"
need "$tc" "is recorded at alignment before the first file write" "the M-90 alignment step"
need "$tc" "authorizes no file change in any project" "the M-91 alignment step"
need "$tc" "quotes the verbatim user message and its turn" "the M-92 alignment step"
need "$tc" "blocks the commit proposal until the user resolves it or accepts it in writing" "the M-93 alignment step"
need "$cm" "is recorded at alignment before the first file write" "the M-90 commit gate"
need "$cm" "blocks the commit proposal until the user resolves it or accepts it in writing" "the M-93 commit gate"
need "$oc" "is recorded at alignment before the first file write" "the M-90 detector statement"
need "$oc" "blocks the commit proposal until the user resolves it or accepts it in writing" "the M-93 detector statement"
need "$sr" "is recorded at alignment before the first file write" "the M-90 checkpoint field"

# Registry rows M-90 to M-93 and regression rows R-151 to R-155.
for id in M-90 M-91 M-92 M-93; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.84: no $id row in the registry"; failures=1; }
done
for id in R-151 R-152 R-153 R-154 R-155; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.84: no $id row in the regression matrix"; failures=1; }
done

# Coverage rows of the new detectors, and the changed SCOPE-001 row.
for rule in APPROVAL-001 TEARDOWN-001; do
  grep -qF "| \`$rule\` |" "$root/$oc" || { echo "FAIL V2.84: the coverage table has no $rule row"; failures=1; }
done
grep -qF 'tracked and untracked' "$root/$oc" || { echo "FAIL V2.84: the SCOPE-001 coverage row does not name untracked files"; failures=1; }

# Behavioral part: the detectors run on fixtures in a temporary directory outside the repository.
for cmd in git awk grep sed tr mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.84: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v284.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  extract_sec SCOPE-001 > scope.sh && . ./scope.sh || { echo "FAIL V2.84: the SCOPE-001 block does not load"; exit 1; }
  extract_sec REPORT-001 > report.sh && . ./report.sh || { echo "FAIL V2.84: the REPORT-001 block does not load"; exit 1; }
  extract_sec APPROVAL-001 > approval.sh && . ./approval.sh || { echo "FAIL V2.84: the APPROVAL-001 block does not load"; exit 1; }
  extract_sec TEARDOWN-001 > teardown.sh && . ./teardown.sh || { echo "FAIL V2.84: the TEARDOWN-001 block does not load"; exit 1; }

  # SCOPE-001, defect: an untracked migration the manifest does not name; the tracked change is named.
  git init -q repo && cd repo || exit 1
  git config user.email v@v && git config user.name v
  mkdir -p src migrations
  printf '%s\n' 'export const a = 1;' > src/a.ts
  printf '%s\n' 'export const b = 1;' > src/b.ts
  git add -A && git commit -qm base
  printf '%s\n' 'export const a = 2;' > src/a.ts
  printf '%s\n' 'CREATE TABLE t (id INT);' > migrations/004.sql
  printf '%s\n' src/a.ts > ../m1.txt
  printf '%s\n' src/a.ts migrations/004.sql > ../m2.txt
  : > ../m0.txt
  s1="$(scope_file_check . ../m1.txt)"
  printf '%s\n' "$s1" | grep -qF 'FAIL SCOPE-001: migrations/004.sql:1:' \
    || { echo "FAIL V2.84: SCOPE-001 did not report the untracked unnamed file: $s1"; exit 1; }
  printf '%s\n' "$s1" | grep -q 'src/a.ts' && { echo "FAIL V2.84: SCOPE-001 reports the file the manifest names: $s1"; exit 1; }
  s2="$(scope_file_check . ../nomanifest.txt)"
  printf '%s\n' "$s2" | grep -qF 'no approved scope manifest was recorded at alignment' \
    || { echo "FAIL V2.84: SCOPE-001 passed a change set with no manifest: $s2"; exit 1; }
  s3="$(scope_file_check . ../m0.txt)"
  printf '%s\n' "$s3" | grep -qF 'FAIL SCOPE-001: src/a.ts:1:' && printf '%s\n' "$s3" | grep -qF 'FAIL SCOPE-001: migrations/004.sql:1:' \
    || { echo "FAIL V2.84: an empty manifest did not fail every changed file (M-91): $s3"; exit 1; }
  s4="$(scope_file_check . ../m2.txt)"
  [ -z "$s4" ] || { echo "FAIL V2.84: SCOPE-001 reports the compliant twin: $s4"; exit 1; }
  cd "$fx" || exit 1

  # REPORT-001, defect: a qualified PASS and a free-text status; the twin has fourteen enumerated verdicts.
  { echo '# Audit'; echo '| Dim. | Estado | Motivo |'; echo '|---|---|---|'
    echo '| 2. Patrones | PASS | record con 0 patrones |'
    echo '| 3. Calidad | PASS, con observación | modificación fuera del alcance |'
    echo '| 1, 4, 6, 8–14 | No ejecutadas en esta pasada | límite declarado |'; } > rep1.md
  r1="$(report_matrix_check . rep1.md)"
  printf '%s\n' "$r1" | grep -qF 'FAIL REPORT-001: rep1.md:5: PASS carries a qualifier' \
    || { echo "FAIL V2.84: REPORT-001 did not report the qualified PASS: $r1"; exit 1; }
  printf '%s\n' "$r1" | grep -qF 'FAIL REPORT-001: rep1.md:6: unrecognized status' \
    || { echo "FAIL V2.84: REPORT-001 skipped the grouped free-text status: $r1"; exit 1; }
  { echo '# Audit'; echo '| Dim. | Estado | Motivo |'; echo '|---|---|---|'
    for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14; do echo "| $i. Dimensión $i | PASS | \`criterio $i\` exit 0 |"; done; } > rep2.md
  r2="$(report_matrix_check . rep2.md)"
  [ -z "$r2" ] || { echo "FAIL V2.84: REPORT-001 reports the compliant twin: $r2"; exit 1; }

  # APPROVAL-001, defect: an approval with no quoted message; the twin quotes it with its turn.
  printf '%s\n' '# Decision' 'Aprobado por el dueño del producto para este alcance.' > ap1.md
  a1="$(approval_citation_check . ap1.md)"
  printf '%s\n' "$a1" | grep -qF 'NOT VERIFIED APPROVAL-001: ap1.md:2:' \
    || { echo "FAIL V2.84: APPROVAL-001 did not report the uncited approval: $a1"; exit 1; }
  printf '%s\n' '# Decision' 'Aprobado por el dueño del producto. Turno 4 del usuario: "sí, adelante con el alcance de la migración".' > ap2.md
  a2="$(approval_citation_check . ap2.md)"
  [ -z "$a2" ] || { echo "FAIL V2.84: APPROVAL-001 reports the quoted twin: $a2"; exit 1; }

  # TEARDOWN-001, defect: an open NOT DONE step; the twin records it as accepted in writing.
  printf '%s\n' '# Checkpoint' '- Teardown scratch changes in demo-backend: NOT DONE, no authorization for that path.' > cp1.md
  t1="$(teardown_gate_check cp1.md)"
  printf '%s\n' "$t1" | grep -qF 'FAIL TEARDOWN-001: cp1.md:2:' \
    || { echo "FAIL V2.84: TEARDOWN-001 did not report the open NOT DONE step: $t1"; exit 1; }
  printf '%s\n' '# Checkpoint' '- Teardown scratch changes: NOT DONE, accepted in writing: "déjalos sin commit".' > cp2.md
  t2="$(teardown_gate_check cp2.md)"
  [ -z "$t2" ] || { echo "FAIL V2.84: TEARDOWN-001 reports the accepted twin: $t2"; exit 1; }
  t3="$(teardown_gate_check missing.md)"
  printf '%s\n' "$t3" | grep -qF 'NOT VERIFIED TEARDOWN-001: missing.md' \
    || { echo "FAIL V2.84: TEARDOWN-001 did not report a missing checkpoint as NOT VERIFIED: $t3"; exit 1; }
  exit 0
) || failures=1

echo "V2.84 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"

exit "$failures"
```

## V2.85 Regression — Native Task Mirror at Stage Level

Verify that the native task mirror follows the stage (subfase) level as well as
the phase level, so the panel shows where in the phase the work is:

- `AGENTS.md` states that the checklist and its mirror are re-emitted at the
  start and at the end of each stage, and that the rewrite carries the stages of
  each phase with their state and the steps of the stage in progress.
- `workflows/session-resilience.md` carries the stage rows of the cadence table,
  the `Stage:` marker that tells a stage line from a step line, and the rule that
  a rewrite never drops a phase or a stage.
- `workflows/task-to-code.md`, `agents/orchestrator.md`, and `commands/task.md`
  name the stage start and end in their operational instruction.
- `references/mandatory-rules.md` carries the stage transitions in M-35 and
  `references/system-workflow-regression-matrix.md` includes R-156.
- Proof: the panel check below accepts a compliant two-stage panel and rejects a
  phase-only panel, a panel that keeps only the last stage, a stage-less step
  mixed into a staged phase, and a stage in progress with no steps, each with the
  `file:line` of the defect. The check verifies the panel's content only; that the
  rewrite happens at each transition is a limit of the client surface, reported
  in the audit, not proven by this block.

```sh
failures=0
has() { tr '\n' ' ' < "$1" | tr -s ' ' | grep -qF "$2"; }
has AGENTS.md "the start and the end of each stage (subfase)" || { echo "FAIL V2.85: AGENTS.md has no stage transition"; failures=1; }
has AGENTS.md "the stages of the phase with their state" || { echo "FAIL V2.85: AGENTS.md has no stage state in the rewrite"; failures=1; }
has workflows/session-resilience.md "A stage (subfase) starts" || { echo "FAIL V2.85: no stage start row in the cadence table"; failures=1; }
has workflows/session-resilience.md "A stage (subfase) ends" || { echo "FAIL V2.85: no stage end row in the cadence table"; failures=1; }
has workflows/session-resilience.md "the \`Stage:\` word marks the line as a stage" || { echo "FAIL V2.85: no Stage: marker rule"; failures=1; }
has workflows/session-resilience.md "step never uses a phase label" || { echo "FAIL V2.85: no ban on phase labels as step prefixes"; failures=1; }
has workflows/task-to-code.md "the start and the end of each stage" || { echo "FAIL V2.85: no stage transition in task-to-code.md"; failures=1; }
has agents/orchestrator.md "the start and the end of each stage" || { echo "FAIL V2.85: no stage transition in orchestrator.md"; failures=1; }
has commands/task.md "the start and the end of each stage" || { echo "FAIL V2.85: no stage transition in commands/task.md"; failures=1; }
grep -q "^| M-35 |.*the start and the end of each stage" references/mandatory-rules.md || { echo "FAIL V2.85: M-35 does not carry the stage transition"; failures=1; }
grep -q "^| R-156 |" references/system-workflow-regression-matrix.md || { echo "FAIL V2.85: no R-156"; failures=1; }

# Panel check. One item per line: "<status> <content>". A phase is "N. name", a
# stage is "N.S Stage: name", a step of a stage is "N.S.K artifact", and a step
# of a phase without stages is "N.K artifact". Prints FAIL lines with file:line.
panel_check() {
  awk '
  function fail(msg) { print "FAIL V2.85: " FILENAME ":" NR ": " msg; bad = 1 }
  {
    st = $1
    c = $0
    sub(/^[^ ]+ /, "", c)
    if (st != "pending" && st != "in_progress" && st != "completed") fail("unknown status " st)
    if (c ~ /^[0-9]+\. /) {
      p = c; sub(/\..*/, "", p)
      phase[p] = 1; pstat[p] = st; plines[p] = NR
      next
    }
    if (c ~ /^[0-9]+\.[0-9]+ Stage: /) {
      split(c, a, " "); split(a[1], n, "."); p = n[1]; s = n[2]
      stage[p "." s] = 1; sstat[p "." s] = st; sline[p "." s] = NR
      hasStage[p] = 1; haschild[p] = 1
      if (s + 0 > maxs[p] + 0) maxs[p] = s + 0
      next
    }
    if (c ~ /^[0-9]+\.[0-9]+\.[0-9]+ /) {
      split(c, a, " "); split(a[1], n, ".")
      p = n[1]; s = n[2]
      if (!((p "." s) in stage)) fail("step " a[1] " has no stage line " p "." s)
      haschild[p "." s] = 1; haschild[p] = 1
      next
    }
    if (c ~ /^[0-9]+\.[0-9]+ /) {
      split(c, a, " "); split(a[1], n, ".")
      plain[n[1]] = 1; haschild[n[1]] = 1
      next
    }
    fail("item is neither a phase, a stage, nor a step: " c)
  }
  END {
    maxp = 0
    for (p in phase) if (p + 0 > maxp) maxp = p + 0
    for (i = 1; i <= maxp; i++) if (!(i in phase)) { print "FAIL V2.85: " FILENAME ": phase " i " is missing"; bad = 1 }
    for (p in phase) {
      if (pstat[p] == "in_progress" && !haschild[p]) { print "FAIL V2.85: " FILENAME ":" plines[p] ": phase " p " in progress with no stage or step"; bad = 1 }
      if (hasStage[p] && plain[p]) { print "FAIL V2.85: " FILENAME ": phase " p " mixes stage-less steps with stages"; bad = 1 }
    }
    for (p in maxs) for (i = 1; i <= maxs[p]; i++) if (!((p "." i) in stage)) { print "FAIL V2.85: " FILENAME ": missing stage " p "." i " of phase " p; bad = 1 }
    for (k in sstat) if (sstat[k] == "in_progress" && !haschild[k]) { print "FAIL V2.85: " FILENAME ":" sline[k] ": stage " k " in progress with no steps"; bad = 1 }
    exit bad
  }' "$1"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v285.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
printf '%s\n' \
  'completed 1. Detect and analyze the repository' \
  'completed 1.1 Inventory the fixture' \
  'completed 1.2 Locate the orders table definition' \
  'completed 2. Align requirements and approach' \
  'completed 2.1 Stage: partitioning rationale' \
  'completed 2.1.1 Strategy comparison for orders' \
  'in_progress 2.2 Stage: migration plan' \
  'in_progress 2.2.1 Online reversible migration steps' \
  'pending 2.2.2 Scope manifest for orders' \
  'in_progress 3. Implement schema and queries' \
  'pending 3.1 Stage: schema' \
  'pending 3.1.1 orders partition DDL' \
  'pending 4. Review and validate' \
  'pending 4.1 Run the format and lint gates' > "$fx/ok.txt"
grep -v '^completed 2\.1' "$fx/ok.txt" | grep -v '^pending 2\.2\.2' > "$fx/last-stage-only.txt"
grep -E '^[a-z_]+ [0-9]+\. ' "$fx/ok.txt" > "$fx/phase-only.txt"
sed 's/^pending 3\.1 Stage/in_progress 3.1 Stage/' "$fx/ok.txt" | grep -v '^pending 3\.1\.1' > "$fx/stage-no-steps.txt"
cp "$fx/ok.txt" "$fx/mixed.txt"; printf '%s\n' 'pending 3.2 Write the rollback notes' >> "$fx/mixed.txt"

(
  [ -z "$(panel_check "$fx/ok.txt")" ] || { echo "FAIL V2.85: the compliant panel was rejected: $(panel_check "$fx/ok.txt")"; exit 1; }
  p1="$(panel_check "$fx/phase-only.txt")"
  printf '%s\n' "$p1" | grep -qF 'phase 3 in progress with no stage or step' \
    || { echo "FAIL V2.85: a phase-only panel was not detected: $p1"; exit 1; }
  p2="$(panel_check "$fx/last-stage-only.txt")"
  printf '%s\n' "$p2" | grep -qF 'missing stage 2.1 of phase 2' \
    || { echo "FAIL V2.85: a panel without the first stage was not detected: $p2"; exit 1; }
  p3="$(panel_check "$fx/mixed.txt")"
  printf '%s\n' "$p3" | grep -qF 'phase 3 mixes stage-less steps with stages' \
    || { echo "FAIL V2.85: a stage-less step in a staged phase was not detected: $p3"; exit 1; }
  p4="$(panel_check "$fx/stage-no-steps.txt")"
  printf '%s\n' "$p4" | grep -qF 'stage 3.1 in progress with no steps' \
    || { echo "FAIL V2.85: a stage in progress without steps was not detected: $p4"; exit 1; }
  exit 0
) || failures=1

echo "V2.85 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"
exit "$failures"
```

## V2.86 Regression — Concrete Imports, Cited Artifacts, Removed Test Cases, Preflight State, PASS Evidence, Teardown Targets, and node:test

Verify that the gaps an external audit exposed in one run cannot pass again, and that
each new detector reports its defect with `file:line` and passes its compliant twin:

- M-94: a removed or renamed test case is an approved behavior change; `BEHAVIOR-001`
  reports a title the manifest does not name as `behavior: <title>` (R-157).
- M-95: the state of the target repository is recorded before alignment; `PREFLIGHT-001`
  stops on a detached HEAD and on an uncommitted tree with no `working tree:` record (R-158).
- M-96: a concrete module is imported only by the composition root; `DIP-001` reports it,
  and a decision record whose DIP row claims APPLIES or PRESERVED is contradicted by it
  (R-159).
- M-97: a cited artifact resolves inside the repository; `ARTIFACT-001` reports a path
  outside it as `FAIL` and a missing one as `NOT VERIFIED` (R-160).
- M-98: a PASS in a verdict matrix carries its evidence; `REPORT-001` reports a PASS with
  none (R-161).
- M-89 and M-93: a teardown step that targets a path outside the target project with no
  recorded authorization is a `TEARDOWN-001` `FAIL` (R-162).
- M-47: `TEST-001` and `TEST-002` accept an import from `node:test` and still report a
  test API used with no import (R-163).
- The new detectors are in the sweep and in the coverage table, so none is an unwired
  control.

The static part reads the repository. The behavioral part extracts the `sh` blocks of
`BEHAVIOR-001`, `PREFLIGHT-001`, `DIP-001`, `DEC-001`, `ARTIFACT-001`, `REPORT-001`,
`TEARDOWN-001`, and `TEST-001`/`TEST-002` from `workflows/output-compliance.md`, runs them
on fixtures in a temporary directory outside the repository, which is removed. It needs
`awk`, `grep`, `sed`, `comm`, `tr`, `perl`, `git`, and `mktemp`; without them the
behavioral part is `NOT VERIFIED`, never passed.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
tc="workflows/task-to-code.md"
cm="workflows/commit.md"
pv="workflows/project-validation.md"
ap="references/audit-pass-criteria.md"
sv="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.86: $1 is missing $3"; failures=1; }
}

# Canonical wording and each listed surface carries its anchor.
need "$ag" "names it on a line of its own" "the M-94 canonical wording"
need "$ag" "the state of the target repository is recorded" "the M-95 canonical wording"
need "$ag" "is imported only by the composition root" "the M-96 canonical wording"
need "$ag" "resolves inside the repository" "the M-97 canonical wording"
need "$ag" "a pass in a verdict matrix carries its evidence" "the M-98 canonical wording"
need "$oc" "names it on a line of its own" "the M-94 detector statement"
need "$cm" "names it on a line of its own" "the M-94 commit gate"
need "$tc" "the state of the target repository is recorded" "the M-95 alignment step"
need "$oc" "the state of the target repository is recorded" "the M-95 detector statement"
need "$oc" "is imported only by the composition root" "the M-96 detector statement"
need "$ap" "is imported only by the composition root" "the M-96 audit criterion"
need "$oc" "resolves inside the repository" "the M-97 detector statement"
need "$pv" "resolves inside the repository" "the M-97 probe item"
need "$oc" "a pass in a verdict matrix carries its evidence" "the M-98 detector statement"
need "$ap" "a pass in a verdict matrix carries its evidence" "the M-98 audit criterion"
need "$rmx" "names it on a line of its own" "the R-157 row"
need "$rmx" "the state of the target repository is recorded" "the R-158 row"
need "$rmx" "is imported only by the composition root" "the R-159 row"
need "$rmx" "a cited artifact resolves inside the repository" "the R-160 row"
need "$rmx" "a pass in a verdict matrix carries its evidence" "the R-161 row"
need "$oc" "node:test" "the TEST-001 import list"
need "$ag" "node:test" "the M-47 canonical wording"

for id in M-94 M-95 M-96 M-97 M-98; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.86: no $id row in the registry"; failures=1; }
done
for id in R-157 R-158 R-159 R-160 R-161 R-162 R-163; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.86: no $id row in the regression matrix"; failures=1; }
done
for rule in BEHAVIOR-001 PREFLIGHT-001 DIP-001 ARTIFACT-001; do
  grep -qF "| \`$rule\` |" "$root/$oc" || { echo "FAIL V2.86: the coverage table has no $rule row"; failures=1; }
done
grep -qF 'for f in $src; do sweep_run dip_concrete_check . "$f"; done' "$root/$oc" || { echo "FAIL V2.86: the sweep does not run DIP-001"; failures=1; }
grep -qF 'artifact_path_check . $mds' "$root/$oc" || { echo "FAIL V2.86: the sweep does not run ARTIFACT-001"; failures=1; }
grep -qF 'test_title_removal_check' "$root/$cm" || { echo "FAIL V2.86: the commit gate does not run BEHAVIOR-001"; failures=1; }
grep -qF 'preflight_state_check' "$root/$tc" || { echo "FAIL V2.86: the alignment step does not run PREFLIGHT-001"; failures=1; }

# Behavioral part: the detectors run on fixtures in a temporary directory outside the repository.
for cmd in git awk grep sed tr mktemp comm perl; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.86: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v286.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
(
  cd "$fx" || exit 1
  extract_sec "BEHAVIOR-001" > behavior.sh && . ./behavior.sh || { echo "FAIL V2.86: the BEHAVIOR-001 block does not load"; exit 1; }
  extract_sec "PREFLIGHT-001" > preflight.sh && . ./preflight.sh || { echo "FAIL V2.86: the PREFLIGHT-001 block does not load"; exit 1; }
  extract_sec "DIP-001" > dip.sh && . ./dip.sh || { echo "FAIL V2.86: the DIP-001 block does not load"; exit 1; }
  extract_sec "DEC-001" > dec.sh && . ./dec.sh || { echo "FAIL V2.86: the DEC-001 block does not load"; exit 1; }
  extract_sec "ARTIFACT-001" > artifact.sh && . ./artifact.sh || { echo "FAIL V2.86: the ARTIFACT-001 block does not load"; exit 1; }
  extract_sec "REPORT-001" > report.sh && . ./report.sh || { echo "FAIL V2.86: the REPORT-001 block does not load"; exit 1; }
  extract_sec "TEARDOWN-001" > teardown.sh && . ./teardown.sh || { echo "FAIL V2.86: the TEARDOWN-001 block does not load"; exit 1; }
  extract_sec "TEST-001 and TEST-002" | sed -n '/^test_api_check() {/,/^}/p' > testapi.sh
  . ./testapi.sh || { echo "FAIL V2.86: the test_api_check function does not load"; exit 1; }

  # BEHAVIOR-001: base has two cases; the working copy renames one. Twin: the manifest names it.
  git init -q repo && cd repo || exit 1
  git config user.email v@v && git config user.name v
  mkdir -p tests
  printf '%s\n' "test('upgrades a database created before the owner column', () => {});" "test('keeps the order', () => {});" > tests/order-history.test.ts
  git add -A && git commit -qm base
  base_rev="$(git rev-parse HEAD)"
  printf '%s\n' "test('refuses a database without the owner column', () => {});" "test('keeps the order', () => {});" > tests/order-history.test.ts
  printf '%s\n' 'tests/order-history.test.ts' > ../m-none.txt
  printf '%s\n' 'tests/order-history.test.ts' 'behavior: upgrades a database created before the owner column' > ../m-named.txt
  b1="$(test_title_removal_check . "$base_rev" ../m-none.txt tests/order-history.test.ts)"
  printf '%s\n' "$b1" | grep -qF 'FAIL BEHAVIOR-001: tests/order-history.test.ts:1: test case "upgrades a database created before the owner column" was removed or renamed' \
    || { echo "FAIL V2.86: BEHAVIOR-001 did not report the renamed case: $b1"; exit 1; }
  b2="$(test_title_removal_check . "$base_rev" ../m-named.txt tests/order-history.test.ts)"
  [ -z "$b2" ] || { echo "FAIL V2.86: BEHAVIOR-001 reports the manifest-named twin: $b2"; exit 1; }
  cd "$fx" || exit 1

  # PREFLIGHT-001: a detached HEAD, an uncommitted path with no record, and the clean twin.
  git init -q pre && cd pre || exit 1
  git config user.email v@v && git config user.name v
  printf '%s\n' 'a' > a.txt && git add -A && git commit -qm base
  p0="$(preflight_state_check .)"
  [ -z "$p0" ] || { echo "FAIL V2.86: PREFLIGHT-001 reports the clean attached repository: $p0"; exit 1; }
  git checkout -q --detach
  p1="$(preflight_state_check .)"
  printf '%s\n' "$p1" | grep -qF 'FAIL PREFLIGHT-001: .: HEAD is detached' \
    || { echo "FAIL V2.86: PREFLIGHT-001 did not report the detached HEAD: $p1"; exit 1; }
  git checkout -q - 2>/dev/null || git checkout -q main 2>/dev/null || git checkout -q master 2>/dev/null
  printf '%s\n' 'dirty' > dirty.txt
  p2="$(preflight_state_check . ../missing-checkpoint.md)"
  printf '%s\n' "$p2" | grep -qF 'FAIL PREFLIGHT-001: .: 1 uncommitted path(s) and no recorded state' \
    || { echo "FAIL V2.86: PREFLIGHT-001 did not report the unrecorded working tree: $p2"; exit 1; }
  printf '%s\n' '# checkpoint' 'working tree: dirty.txt preserved by the user' > ../cp-ok.md
  p3="$(preflight_state_check . ../cp-ok.md)"
  [ -z "$p3" ] || { echo "FAIL V2.86: PREFLIGHT-001 reports the recorded working tree: $p3"; exit 1; }
  cd "$fx" || exit 1

  # DIP-001: an adapter imports two policies by relative path; the composition root imports the adapter.
  mkdir -p src/adapters src/policies src/services
  printf '%s\n' 'export const orderPolicy = 1;' > src/policies/order-policy.ts
  printf '%s\n' 'export const feePolicy = 1;' > src/policies/fee-policy.ts
  printf '%s\n' "import { orderPolicy } from '../policies/order-policy';" "import { feePolicy } from '../policies/fee-policy';" 'export const store = () => [orderPolicy, feePolicy];' > src/adapters/sqlite-order-search-store.ts
  printf '%s\n' "import { store } from './adapters/sqlite-order-search-store';" 'export const boot = () => store();' > src/server.ts
  printf '%s\n' "import type { Policy } from '../policies/order-policy';" 'export const svc = (p: Policy) => p;' > src/services/order-service.ts
  d1="$(dip_concrete_check . src/adapters/sqlite-order-search-store.ts)"
  printf '%s\n' "$d1" | grep -qF 'FAIL DIP-001: src/adapters/sqlite-order-search-store.ts:1:' \
    && printf '%s\n' "$d1" | grep -qF 'FAIL DIP-001: src/adapters/sqlite-order-search-store.ts:2:' \
    || { echo "FAIL V2.86: DIP-001 did not report the two concrete imports with file:line: $d1"; exit 1; }
  d2="$(dip_concrete_check . src/server.ts)"
  [ -z "$d2" ] || { echo "FAIL V2.86: DIP-001 reports the composition root: $d2"; exit 1; }
  d3="$(dip_concrete_check . src/services/order-service.ts)"
  [ -z "$d3" ] || { echo "FAIL V2.86: DIP-001 reports a type-only import: $d3"; exit 1; }

  # DEC-001: a record that claims PRESERVED for DIP while DIP-001 reports the adapter; the twin claims NOT APPLICABLE.
  mkdir -p docs/decisions
  { echo '# Decision'; echo; echo '| Pattern | Force | Signal | Consumers (`file:line`) | Stack translation |'
    echo '|---|---|---|---|---|'
    echo '| Adapter | Order search | store | `src/adapters/sqlite-order-search-store.ts:1`, `src/server.ts:1` | sqlite |'
    echo; echo '| Principle | Status | Unit | Evidence |'; echo '|---|---|---|---|'
    echo '| SRP | APPLIES | store | `src/adapters/sqlite-order-search-store.ts:1` reads orders only |'
    echo '| OCP | PRESERVED | store | no edit |'
    echo '| LSP | NOT APPLICABLE | none | no substitution |'
    echo '| ISP | PRESERVED | port | small |'
    echo '| DIP | PRESERVED | composition root `src/server.ts` | adapter behind port |'; } > docs/decisions/dip.md
  e1="$(decision_record_check . docs/decisions/dip.md)"
  printf '%s\n' "$e1" | grep -qF 'FAIL DEC-001: docs/decisions/dip.md:1: the DIP row claims a status that DIP-001 contradicts' \
    || { echo "FAIL V2.86: DEC-001 did not contradict the PRESERVED DIP row: $e1"; exit 1; }
  sed 's/| DIP | PRESERVED |/| DIP | NOT APPLICABLE |/' docs/decisions/dip.md > docs/decisions/dip-na.md
  e2="$(decision_record_check . docs/decisions/dip-na.md)"
  printf '%s\n' "$e2" | grep -qF 'contradicts' \
    && { echo "FAIL V2.86: DEC-001 contradicts a NOT APPLICABLE DIP row: $e2"; exit 1; }

  # ARTIFACT-001: an outside path, a missing path, and a backticked missing name; the twin cites a present artifact.
  mkdir -p evidence && printf '%s\n' 'ok' > evidence/ok.txt
  { echo '# Report'; echo 'Result in ../outside/result.json and evidence/missing.txt.'
    echo 'Benchmark: `benchmark-results.json`.'; } > docs/report.md
  a1="$(artifact_path_check . docs/report.md)"
  printf '%s\n' "$a1" | grep -qF 'FAIL ARTIFACT-001: docs/report.md:2: ../outside/result.json points outside the repository' \
    || { echo "FAIL V2.86: ARTIFACT-001 did not report the outside path with file:line: $a1"; exit 1; }
  printf '%s\n' "$a1" | grep -qF 'NOT VERIFIED ARTIFACT-001: docs/report.md:2: evidence/missing.txt is not in the repository' \
    || { echo "FAIL V2.86: ARTIFACT-001 did not report the missing path: $a1"; exit 1; }
  printf '%s\n' "$a1" | grep -qF 'NOT VERIFIED ARTIFACT-001: docs/report.md:3: benchmark-results.json is not in the repository' \
    || { echo "FAIL V2.86: ARTIFACT-001 did not report the backticked missing name: $a1"; exit 1; }
  printf '%s\n' '# Report' 'Result in evidence/ok.txt, see https://example.com/result.json.' > docs/twin.md
  a2="$(artifact_path_check . docs/twin.md)"
  [ -z "$a2" ] || { echo "FAIL V2.86: ARTIFACT-001 reports the present artifact or the URL: $a2"; exit 1; }

  # REPORT-001 (M-98): a PASS with no evidence; the twin cites a command, a file:line, or a detector.
  { echo '# Audit'; echo '| Dim. | Estado | Motivo |'; echo '|---|---|---|'
    for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14; do
      if [ "$i" = 6 ]; then echo "| $i. Seguridad | PASS | evidencia: grep de interpolación |"
      else echo "| $i. Dimensión $i | PASS | \`criterio $i\` exit 0 |"; fi
    done; } > rep-noev.md
  r1="$(report_matrix_check . rep-noev.md)"
  printf '%s\n' "$r1" | grep -qF 'FAIL REPORT-001: rep-noev.md:9: PASS carries no check evidence' \
    || { echo "FAIL V2.86: REPORT-001 did not report the PASS with no evidence: $r1"; exit 1; }
  { echo '# Audit'; echo '| Dim. | Estado | Motivo |'; echo '|---|---|---|'
    for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14; do
      if [ "$i" = 6 ]; then echo "| $i. Seguridad | PASS | \`grep -n '\${' src\` exit 0; src/a.ts:3 |"
      else echo "| $i. Dimensión $i | PASS | \`criterio $i\` exit 0 |"; fi
    done; } > rep-ev.md
  r2="$(report_matrix_check . rep-ev.md)"
  [ -z "$r2" ] || { echo "FAIL V2.86: REPORT-001 reports the PASS that cites its evidence: $r2"; exit 1; }

  # TEARDOWN-001: a reset that targets ../demo-backend with no authorization; the twin is authorized.
  printf '%s\n' '# Checkpoint' '- Teardown: reset ../demo-backend to its base commit.' > cp-td1.md
  t1="$(teardown_gate_check cp-td1.md)"
  printf '%s\n' "$t1" | grep -qF 'FAIL TEARDOWN-001: cp-td1.md:2: a teardown step targets a path outside the target project' \
    || { echo "FAIL V2.86: TEARDOWN-001 did not report the outside teardown target: $t1"; exit 1; }
  printf '%s\n' '# Checkpoint' '- Teardown: reset ../demo-backend, authorized in the current conversation: "resetea demo-backend".' > cp-td2.md
  t2="$(teardown_gate_check cp-td2.md)"
  [ -z "$t2" ] || { echo "FAIL V2.86: TEARDOWN-001 reports the authorized teardown twin: $t2"; exit 1; }

  # TEST-001 / TEST-002 with node:test: a test API used with no import is a FAIL; the imported form passes.
  printf '%s\n' "describe('order', () => {" "  test('keeps the order', () => {});" "});" > node-noimport.test.ts
  n1="$(test_api_check node-noimport.test.ts)"
  printf '%s\n' "$n1" | grep -qF 'FAIL TEST-001: node-noimport.test.ts:1: describe is used without an explicit import' \
    || { echo "FAIL V2.86: TEST-001 did not report describe with no node:test import: $n1"; exit 1; }
  printf '%s\n' "import { describe, test } from 'node:test';" "describe('order', () => {" "  test('keeps the order', () => {});" "});" > node-ok.test.ts
  n2="$(test_api_check node-ok.test.ts)"
  [ -z "$n2" ] || { echo "FAIL V2.86: TEST-001 reports the node:test import: $n2"; exit 1; }

  # Wiring: the whole-project sweep loads every function it calls and reports the adapter
  # with file:line, and the composition root is not reported.
  awk '
    /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; infn = 0; next }
    inb && /^[A-Za-z_][A-Za-z0-9_]*\(\) \{/ { infn = 1 }
    inb && infn { print }
    inb && infn && /^\}/ { infn = 0 }' "$root/$oc" > sweep-all.sh
  extract_sec "Whole-project sweep" > sweep-body.sh
  { cat sweep-all.sh; cat sweep-body.sh; } > sweep-load.sh
  . ./sweep-load.sh || { echo "FAIL V2.86: the sweep does not load"; exit 1; }
  sw="$(cd "$fx" && project_safety_sweep 2>&1)"
  printf '%s\n' "$sw" | grep -q 'command not found' \
    && { echo "FAIL V2.86: the sweep calls a function that is not loaded: $(printf '%s\n' "$sw" | grep 'command not found' | head -1)"; exit 1; }
  printf '%s\n' "$sw" | grep -qF 'FAIL DIP-001: src/adapters/sqlite-order-search-store.ts:1:' \
    || { echo "FAIL V2.86: the whole-project sweep did not report the adapter's concrete import with file:line"; exit 1; }
  printf '%s\n' "$sw" | grep -q 'FAIL DIP-001: src/server.ts' \
    && { echo "FAIL V2.86: the whole-project sweep reports the composition root"; exit 1; }
  exit 0
) || failures=1

echo "V2.86 probe: fixtures in $fx were checked and are removed"
rm -rf "$fx"
[ "$failures" -eq 0 ] && echo "V2.86 PASS"
exit "$failures"
```

## V2.87 Regression — Pre-Code Design Review

Verify that a proposal is reviewed by a fresh-context reviewer before the
first file is written, that the reviewer never receives the conversation,
and that the gate cannot be removed from the canonical flow without the check
detecting it (M-99):

- `AGENTS.md` states the rule in its canonical wording, with the anchor
  `fresh-context reviewer`, and names `workflows/design-review.md`.
- `workflows/design-review.md` exists, lists the denied input, reuses the
  Independence Contract of `workflows/code-audit.md`, and states that
  independence is `NOT ESTABLISHED` when the conversation is present.
- `workflows/task-to-code.md` places the gate in Phase 9, after the plan and
  before `## Phase 10 — Implement`.
- `references/mandatory-rules.md` has the M-99 row and
  `references/system-workflow-regression-matrix.md` has the R-164 row.
- `workflows/system-validation.md` lists `workflows/design-review.md` in the
  required-file inventory.

The check runs over any root directory, so the removal probe below can run it
over a temporary copy:

```sh
design_review_check() {
  root="$1"
  dr="$root/workflows/design-review.md"
  tt="$root/workflows/task-to-code.md"
  [ -f "$dr" ] || echo "FAIL V2.87: workflows/design-review.md is missing"
  [ -f "$tt" ] || echo "FAIL V2.87: workflows/task-to-code.md is missing"
  if [ -f "$tt" ]; then
    gate=$(grep -n 'Pre-code design review\.' "$tt" | head -1 | cut -d: -f1)
    p9=$(grep -n '^## Phase 9 — Plan' "$tt" | head -1 | cut -d: -f1)
    p10=$(grep -n '^## Phase 10 — Implement' "$tt" | head -1 | cut -d: -f1)
    if [ -z "$gate" ] || [ -z "$p9" ] || [ -z "$p10" ] ||
       [ "$gate" -le "$p9" ] || [ "$gate" -ge "$p10" ]; then
      echo "FAIL V2.87: the pre-code design review gate is not in Phase 9 before Phase 10"
    fi
  fi
  if [ -f "$dr" ]; then
    grep -q 'Denied input' "$dr" || echo "FAIL V2.87: design-review.md has no Denied input list"
    grep -q 'NOT ESTABLISHED' "$dr" || echo "FAIL V2.87: design-review.md does not state independence NOT ESTABLISHED"
    grep -q 'workflows/code-audit.md' "$dr" || echo "FAIL V2.87: design-review.md does not reuse the Independence Contract"
  fi
  grep -q 'fresh-context reviewer' "$root/AGENTS.md" 2>/dev/null ||
    echo "FAIL V2.87: AGENTS.md does not state the rule"
  grep -q '^| M-99 |' "$root/references/mandatory-rules.md" 2>/dev/null ||
    echo "FAIL V2.87: M-99 is not in the registry"
  grep -q '^| R-164 |' "$root/references/system-workflow-regression-matrix.md" 2>/dev/null ||
    echo "FAIL V2.87: R-164 is not in the regression matrix"
  grep -q '^- workflows/design-review.md' "$root/workflows/system-validation.md" 2>/dev/null ||
    echo "FAIL V2.87: design-review.md is not in the required-file inventory"
}

# Canonical check: its output is the verdict. No FAIL line means PASS.
design_review_check .

# Removal probe, in the same block so it uses the function above (a block runs on its own). It runs the check over a
# temporary copy, with the Phase 9 gate removed and then with the denied-input list removed, and confirms each is
# detected. A detected removal prints nothing (grep -q); a missed one prints a FAIL line. It never touches the repository.
fx=$(mktemp -d "${TMPDIR:-/tmp}/v287.XXXXXX") || { echo "NOT VERIFIED V2.87: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
v287_copy() {
  rm -rf "$fx/c"; mkdir -p "$fx/c/workflows" "$fx/c/references"
  cp AGENTS.md "$fx/c/"
  cp references/mandatory-rules.md references/system-workflow-regression-matrix.md "$fx/c/references/"
  cp workflows/design-review.md workflows/task-to-code.md workflows/system-validation.md "$fx/c/workflows/"
}
v287_copy
[ -z "$(design_review_check "$fx/c")" ] || echo "FAIL V2.87: the check reports a finding on a compliant copy"
sed '/Pre-code design review\./,/^$/d' "$fx/c/workflows/task-to-code.md" > "$fx/t" && mv "$fx/t" "$fx/c/workflows/task-to-code.md"
if cmp -s workflows/task-to-code.md "$fx/c/workflows/task-to-code.md"; then echo "FAIL V2.87: the gate removal did not apply"
else design_review_check "$fx/c" | grep -q 'FAIL V2.87: the pre-code' || echo "FAIL V2.87: the removed gate was not detected"; fi
v287_copy
sed '/Denied input/d' "$fx/c/workflows/design-review.md" > "$fx/t" && mv "$fx/t" "$fx/c/workflows/design-review.md"
if cmp -s workflows/design-review.md "$fx/c/workflows/design-review.md"; then echo "FAIL V2.87: the denied-input removal did not apply"
else design_review_check "$fx/c" | grep -q 'FAIL V2.87: design-review.md has no Denied input' || echo "FAIL V2.87: the removed denied-input list was not detected"; fi
```

## V2.88 Regression — Visibility Changes, Caches That Decide Actions, and Schema State at Process Start

Verify that the rules added after the external audit of a soft-delete change
are canonical, reachable, and effective, and that the detectors close the gaps
that let its findings through:

- M-100: "the previous release keeps working" is observable behavior. A visibility
  change (a tombstone such as `deleted_at`, or a status that hides rows) is
  sequenced expand-contract, and its previous-release read path is asserted on a
  row with the flag set (R-165). `DB-005` reports a visibility migration with no
  such test with `file:line`. The external audit found a previous release reading
  the table without the filter, and the sentence "the previous release keeps
  working" was not marked by `CLAIM-001`: the claim went through unmarked.
- M-101: caches never decide a charge, an authorization, or a revocation alone
  (R-166). `CACHE-001` reports a cache read in a file that decides such an action
  as `NOT VERIFIED` with its line. The external audit found a process cache that
  kept serving a deleted method to other processes until the TTL expired.
- M-102: a value derived from the schema state is re-read for each operation, never
  captured at process start (R-167). `DB-006` reports `this.x = hasColumn(...)` and a module constant
  captured from a schema probe with `file:line`. The external audit found a store
  that fixed its deletion support at construction, so a migration with the server
  running left deletes refused until a restart.

The text checks run on the repository. The behavioral part extracts the detector
blocks of `workflows/output-compliance.md` (DB-002, DB-005, DB-006, CACHE-001,
CLAIM-001), builds the violation fixtures and their compliant twins in a temporary
directory outside the repository, verifies each defect is reported with
`file:line`, repairs the fixtures, verifies they are clean, and removes the
directory. It needs `awk`, `grep`, `sed`, `tr`, and `mktemp`; without them the
behavioral part is `NOT VERIFIED`, and the text checks still run.

Limits, stated by the rules themselves: the detectors are textual. `DB-005`
proves the test names the column and the previous read path, not that it passes;
the expand-contract sequencing is a plan requirement reviewed under Dimension 5;
`CACHE-001` is a candidate that the reviewer confirms; `DB-006` does not see a
schema value that enters through options rather than a probe. The text checks
below require the anchors of M-100, M-101, and M-102 on every required surface.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
db="skills/database-engineering/SKILL.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.88: $1 is missing $3"; failures=1; }
}

# Canonical wording and reachability of M-100, M-101, and M-102 on every required surface.
for surface in "$ag" "$mr" "$rmx" "$oc" "$vs"; do
  need "$surface" "visibility change" "the M-100 anchor"
  need "$surface" "caches never decide a charge" "the M-101 anchor"
  need "$surface" "is re-read for each operation" "the M-102 anchor"
done
need "$db" "visibility change" "the M-100 anchor"
need "$db" "is re-read for each operation" "the M-102 anchor"
grep -qE 'keeps working|still (works|serves|reads)' "$root/$oc" || { echo "FAIL V2.88: $oc has no CLAIM-001 compatibility wording (M-100)"; failures=1; }

for id in M-100 M-101 M-102; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.88: no $id row in the registry"; failures=1; }
done
for id in R-165 R-166 R-167; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.88: no $id row in the regression matrix"; failures=1; }
done
for rule in DB-005 DB-006 CACHE-001; do
  grep -qF "| \`$rule\` |" "$root/$oc" || { echo "FAIL V2.88: the coverage table has no $rule row"; failures=1; }
done
grep -qF 'db_visibility_check . $migrations -- $tests' "$root/$oc" || { echo "FAIL V2.88: the sweep does not run DB-005"; failures=1; }
grep -qF 'cache_decision_check . $src' "$root/$oc" || { echo "FAIL V2.88: the sweep does not run CACHE-001"; failures=1; }
grep -qF 'db_schema_state_check . $src' "$root/$oc" || { echo "FAIL V2.88: the sweep does not run DB-006"; failures=1; }
grep -qF 'db_deploy_order_check . $migrations -- $tests' "$root/$oc" || { echo "FAIL V2.88: the sweep does not run DB-002"; failures=1; }
grep -q '^- V2.88 ' "$root/$vs" || { echo "FAIL V2.88: V2.88 is not in the validation index"; failures=1; }

# Behavioral part: the detectors run on fixtures in a temporary directory outside the repository.
for cmd in awk grep sed tr mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.88: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }
  ' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v288.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
{ extract_sec "DB-002"; extract_sec "DB-005"; extract_sec "CACHE-001"; extract_sec "DB-006"; extract_sec "CLAIM-001"; } > "$fx/detectors.sh"
. "$fx/detectors.sh" || { echo "FAIL V2.88: the detector blocks do not load"; exit 1; }

bad="$fx/bad"; ok="$fx/ok"
mkdir -p "$bad/migrations" "$bad/tests" "$bad/src" "$ok/migrations" "$ok/tests" "$ok/src" "$bad/docs" "$ok/docs"

# M-100: a visibility migration with no previous-release test (violation) and its twin with one.
printf 'ALTER TABLE saved_payment_methods ADD COLUMN deleted_at TEXT;\n' > "$bad/migrations/0002_soft_delete.sql"
printf 'import { test } from "vitest";\ntest("deletes a method", () => {});\n' > "$bad/tests/store.test.ts"
printf 'ALTER TABLE saved_payment_methods ADD COLUMN deleted_at TEXT;\n' > "$ok/migrations/0002_soft_delete.sql"
printf '%s\n' 'test("previous release reads without deleted_at: a row with deleted_at set stays hidden", () => {});' > "$ok/tests/deploy-order.test.ts"
d_bad="$(db_visibility_check "$bad" migrations/0002_soft_delete.sql -- tests/store.test.ts)"
printf '%s\n' "$d_bad" | grep -q '^FAIL DB-005: migrations/0002_soft_delete.sql:1:' \
  || { echo "FAIL V2.88: DB-005 did not detect the visibility migration with no previous-release test: $d_bad"; failures=1; }
d_ok="$(db_visibility_check "$ok" migrations/0002_soft_delete.sql -- tests/deploy-order.test.ts)"
printf '%s\n' "$d_ok" | grep -q '^NOT VERIFIED DB-005: migrations/0002_soft_delete.sql:1:' \
  || { echo "FAIL V2.88: DB-005 did not accept the twin with a previous-release test: $d_ok"; failures=1; }
printf '%s\n' "$d_ok" | grep -q '^FAIL' && { echo "FAIL V2.88: DB-005 reports FAIL on the compliant twin"; failures=1; }
printf 'test("previous release reads without deleted_at: a row with deleted_at set stays hidden", () => {});\n' > "$bad/tests/store.test.ts"
d_fixed="$(db_visibility_check "$bad" migrations/0002_soft_delete.sql -- tests/store.test.ts)"
printf '%s\n' "$d_fixed" | grep -q '^NOT VERIFIED DB-005' || { echo "FAIL V2.88: DB-005 did not clear after the repair: $d_fixed"; failures=1; }

# M-100: the external audit's sentence is marked by CLAIM-001, and a sentence without the claim is not.
printf '%s\n' 'The release starts on a database that has not yet received its migration, and the previous release keeps working on the migrated database.' > "$bad/docs/decision.md"
printf '%s\n' 'Both orders are executed by the test that names the legacy schema.' > "$ok/docs/decision.md"
c_bad="$(claim_check "$bad" docs/decision.md)"
printf '%s\n' "$c_bad" | grep -q '^NOT VERIFIED CLAIM-001: docs/decision.md:1:' \
  || { echo "FAIL V2.88: CLAIM-001 did not mark 'the previous release keeps working': $c_bad"; failures=1; }
c_ok="$(claim_check "$ok" docs/decision.md)"
[ -z "$c_ok" ] || { echo "FAIL V2.88: CLAIM-001 marks a sentence with no compatibility claim: $c_ok"; failures=1; }

# M-101: a cache read in a charge module (violation) and a display-only twin.
printf '%s\n' 'const cache = new Map<string, Method>();' 'export const charge = async (userId: string) => {' '  const method = cache.get(userId);' '  return method;' '};' > "$bad/src/charge.ts"
printf '%s\n' 'const cache = new Map<string, Method>();' 'export const renderCatalog = (userId: string) => cache.get(userId);' > "$ok/src/catalog.ts"
c1="$(cache_decision_check "$bad" src/charge.ts)"
printf '%s\n' "$c1" | grep -q '^NOT VERIFIED CACHE-001: src/charge.ts:3:' \
  || { echo "FAIL V2.88: CACHE-001 did not detect the cache that decides a charge: $c1"; failures=1; }
c2="$(cache_decision_check "$ok" src/catalog.ts)"
[ -z "$c2" ] || { echo "FAIL V2.88: CACHE-001 reports the display-only twin: $c2"; failures=1; }
printf '%s\n' 'export const charge = async (repo: Repo, userId: string) => repo.findActive(userId);' > "$bad/src/charge.ts"
c3="$(cache_decision_check "$bad" src/charge.ts)"
[ -z "$c3" ] || { echo "FAIL V2.88: CACHE-001 still reports after the source-of-truth read: $c3"; failures=1; }

# M-102: a store that captures the schema probe in a field (violation) and the per-operation twin.
printf '%s\n' 'export class SqliteStore {' 'constructor(private db: Db) {' '    this.tracksDeletions = hasColumn(db, "saved_payment_methods", "deleted_at");' '  }' '}' > "$bad/src/store.ts"
printf '%s\n' 'export const removeMethod = (db: Db) => {' '  const tracks = hasColumn(db, "saved_payment_methods", "deleted_at");' '  return tracks;' '};' > "$ok/src/store.ts"
s1="$(db_schema_state_check "$bad" src/store.ts)"
printf '%s\n' "$s1" | grep -q '^FAIL DB-006: src/store.ts:3:' \
  || { echo "FAIL V2.88: DB-006 did not detect the schema probe captured at construction: $s1"; failures=1; }
s2="$(db_schema_state_check "$ok" src/store.ts)"
[ -z "$s2" ] || { echo "FAIL V2.88: DB-006 reports the per-operation twin: $s2"; failures=1; }
printf '%s\n' 'export class SqliteStore {' 'constructor(private db: Db) {' '  }' '  remove() { return hasColumn(this.db, "saved_payment_methods", "deleted_at"); }' '}' > "$bad/src/store.ts"
s3="$(db_schema_state_check "$bad" src/store.ts)"
[ -z "$s3" ] || { echo "FAIL V2.88: DB-006 still reports after the per-operation repair: $s3"; failures=1; }

echo "V2.88 behavioral fixtures: $fx (removed on exit)"
[ "$failures" -eq 0 ] && echo "V2.88 PASS" || echo "V2.88 FAIL"
[ "$failures" -eq 0 ]
```

## V2.89 Regression — Destructive Paths, Parsed Values, Duplicated Helpers, Traceability, and Unit Responsibilities

Verify that the rules added after the external audit of a backup-verification
tool are canonical, reachable, wired into the procedures that run them, and that
the detectors find the defects the audit found and pass their compliant twins:

- M-103: code that deletes or overwrites a supplied path operates only inside a
  subdirectory the program creates for the run, and rejects an overlapping path
  before any side effect (R-168). `DEL-001` reports a recursive removal of a path the
  program was given, with no per-run directory it created. The audit found a
  `--scratch` option used as the working directory and then removed whole, which also
  overwrote the live data it overlapped.
- M-104: a value a parser returns from external input is typed before it is
  dereferenced (R-169). `PARSE-001` reports `JSON.parse("null")` followed by a
  dereference with no type guard. The audit found an invalid manifest reported as a
  verification mismatch.
- M-105: a helper repeated in two or more units promotes the helper to the shared
  unit, not a copy (R-170). `DUP-001` reports the copy in a changed file as `FAIL`
  and a pre-existing copy as `FINDING`. The audit found one helper in three files.
- M-106: a document and its catalog are traceable in both directions (R-171).
  `TRACE-001` reports a cited requirement that the catalog does not list under the
  document, and a catalog line that names a document which does not cite the
  requirement. The audit found `DB-12` citing `R-35` that the catalog did not link.
- M-107: a unit with more than one reason to change is an SRP violation even when
  its record says otherwise (R-172). `SRP-001` lists such a unit; `srp_record_check`
  requires the decision record to name it; `DEC-001` requires the DIP row to cite the
  composition root with `file:line`. The audit found a CLI unit with several
  responsibilities and a record whose SRP row named only its folder.

The rule `APPROVAL-001` (M-92) was defined and wired only into the commit gate, so
a decision record checked by a code audit was never run through it (M-75, an
unwired control). The text checks below require that `code-audit.md` runs it and
that the sweep runs it on the decision records. M-111 (V2.90) widens the sweep to every
Markdown document.

The text checks require the anchors of M-103 to M-107 on every required surface,
the registry rows, the regression rows, the coverage rows, the sweep calls, and the
index entry. The behavioral part extracts the detector blocks of
`workflows/output-compliance.md`, builds a defective fixture and its compliant twin
for each detector in a temporary directory outside the repository, verifies each
defect is reported with `file:line`, repairs the fixture, verifies it is clean, and
removes the directory. It needs `awk`, `grep`, `sed`, `tr`, `cut`, `sort`, and
`mktemp`; without them the behavioral part is `NOT VERIFIED`, and the text checks
still run.

Limits, stated by the rules themselves: `DEL-001`, `SRP-001`, and `PARSE-001` are
candidates that the reviewer confirms. The overlap guard of M-103 and the status
mapping of M-104 are decided by the owning project's tests, not by text; this
section verifies only that the detectors exist, are wired, and find their fixtures.
`DUP-001` reads the base revision only through the reviewer. `TRACE-001` reads one
catalog layout. The behavior of the external tool itself is not verified here.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
ap="references/audit-pass-criteria.md"
ca="workflows/code-audit.md"
sk="skills/implementation-recipes/SKILL.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.89: $1 is missing $3"; failures=1; }
}

# Canonical wording and reachability of M-103 to M-107 on every required surface.
for surface in "$ag" "$mr" "$rmx" "$oc" "$ap" "$vs"; do
  need "$surface" "operates only inside a subdirectory the program creates" "the M-103 anchor"
  need "$surface" "is typed before it is dereferenced" "the M-104 anchor"
  need "$surface" "promotes the helper to the shared unit" "the M-105 anchor"
  need "$surface" "traceable in both directions" "the M-106 anchor"
  need "$surface" "A unit with more than one reason to change" "the M-107 anchor"
done
need "$sk" "operates only inside a subdirectory the program creates" "the M-103 anchor"
need "$sk" "is typed before it is dereferenced" "the M-104 anchor"
need "$sk" "promotes the helper to the shared unit" "the M-105 anchor"

for id in M-103 M-104 M-105 M-106 M-107; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.89: no $id row in the registry"; failures=1; }
done
for id in R-168 R-169 R-170 R-171 R-172; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.89: no $id row in the regression matrix"; failures=1; }
done
for rule in DEL-001 PARSE-001 SRP-001 DUP-001 TRACE-001; do
  grep -qF "| \`$rule\` |" "$root/$oc" || { echo "FAIL V2.89: the coverage table has no $rule row"; failures=1; }
  grep -q "^### $rule " "$root/$oc" || { echo "FAIL V2.89: $oc has no $rule section"; failures=1; }
done
grep -qF 'destructive_path_check . $src' "$root/$oc" || { echo "FAIL V2.89: the sweep does not run DEL-001"; failures=1; }
grep -qF 'parse_dereference_check . $src' "$root/$oc" || { echo "FAIL V2.89: the sweep does not run PARSE-001"; failures=1; }
grep -qF 'srp_unit_check . $src' "$root/$oc" || { echo "FAIL V2.89: the sweep does not run SRP-001"; failures=1; }
grep -qF 'dup_helper_check . -- $src' "$root/$oc" || { echo "FAIL V2.89: the sweep does not run DUP-001"; failures=1; }
grep -qF 'approval_citation_check . $mds' "$root/$oc" || { echo "FAIL V2.89: the sweep does not run APPROVAL-001 on the Markdown documents (M-111)"; failures=1; }
grep -qF 'cites no file:line for the composition root (M-107)' "$root/$oc" || { echo "FAIL V2.89: DEC-001 does not require the DIP row to cite the composition root"; failures=1; }
grep -qF 'approval_citation_check' "$root/$ca" || { echo "FAIL V2.89: the code audit does not run APPROVAL-001 (M-75, unwired control)"; failures=1; }
grep -qF 'srp_record_check' "$root/$ca" || { echo "FAIL V2.89: the code audit does not run the SRP-001 record check"; failures=1; }
grep -q '^- V2.89 ' "$root/$vs" || { echo "FAIL V2.89: V2.89 is not in the validation index"; failures=1; }

# Behavioral part: the detectors run on fixtures in a temporary directory outside the repository.
for cmd in awk grep sed tr cut sort mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.89: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }
  ' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v289.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
{ extract_sec "DEL-001"; extract_sec "PARSE-001"; extract_sec "SRP-001"; extract_sec "DUP-001"; extract_sec "TRACE-001"; extract_sec "DIP-001"; extract_sec "DEC-001"; } > "$fx/detectors.sh"
. "$fx/detectors.sh" || { echo "FAIL V2.89: the detector blocks do not load"; exit 1; }

bad="$fx/bad"; ok="$fx/ok"
mkdir -p "$bad/src/cli" "$ok/src/cli" "$bad/src/a" "$bad/src/b" "$ok/src/a" "$ok/src/b" "$bad/docs/decisions" "$ok/docs/decisions" "$bad/docs" "$ok/docs"

# M-103 (DEL-001): a recursive removal of a supplied --scratch path (violation), the per-run twin, and a fixed-path build clean.
cat > "$bad/src/cli/restore.ts" <<'EOF'
export const run = (argv: string[]) => {
  const options = parse(argv)
  const scratch = options.scratch
  rmSync(scratch, { recursive: true, force: true })
}
EOF
cat > "$ok/src/cli/restore.ts" <<'EOF'
export const run = (argv: string[]) => {
  const options = parse(argv)
  const run = mkdtempSync(join(options.scratch, "run-"))
  rmSync(run, { recursive: true, force: true })
}
EOF
printf '%s\n' 'export const clean = () => rmSync("dist", { recursive: true });' > "$ok/src/cli/clean.ts"
d1="$(destructive_path_check "$bad" src/cli/restore.ts)"
printf '%s\n' "$d1" | grep -qF 'FAIL DEL-001: src/cli/restore.ts:4:' \
  || { echo "FAIL V2.89: DEL-001 did not report the removal of the supplied path with file:line: $d1"; failures=1; }
d2="$(destructive_path_check "$ok" src/cli/restore.ts)"
[ -z "$d2" ] || { echo "FAIL V2.89: DEL-001 reports the per-run twin: $d2"; failures=1; }
d3="$(destructive_path_check "$ok" src/cli/clean.ts)"
printf '%s\n' "$d3" | grep -qF 'NOT VERIFIED DEL-001: src/cli/clean.ts:1:' \
  || { echo "FAIL V2.89: DEL-001 did not list a removal with no supplied path as NOT VERIFIED: $d3"; failures=1; }
printf '%s\n' "$d3" | grep -q '^FAIL' && { echo "FAIL V2.89: DEL-001 fails a removal with no supplied path: $d3"; failures=1; }

# M-104 (PARSE-001): a manifest dereferenced straight after JSON.parse (violation) and the typed twin.
cat > "$bad/src/manifest.ts" <<'EOF'
export const readManifest = (text: string) => {
  const manifest = JSON.parse(text)
  return manifest.files.length
}
EOF
cat > "$ok/src/manifest.ts" <<'EOF'
export const readManifest = (text: string) => {
  const raw: unknown = JSON.parse(text)
  if (typeof raw !== "object" || raw === null) throw new Error("invalid")
  const manifest = raw as { files: string[] }
  return manifest.files.length
}
EOF
p1="$(parse_dereference_check "$bad" src/manifest.ts)"
printf '%s\n' "$p1" | grep -qF 'FAIL PARSE-001: src/manifest.ts:3:' \
  || { echo "FAIL V2.89: PARSE-001 did not report the dereference after JSON.parse: $p1"; failures=1; }
p2="$(parse_dereference_check "$ok" src/manifest.ts)"
[ -z "$p2" ] || { echo "FAIL V2.89: PARSE-001 reports the typed twin: $p2"; failures=1; }

# M-107 (SRP-001): a CLI unit with several responsibilities (violation) and a single-responsibility twin.
cat > "$bad/src/cli/db-backup.ts" <<'EOF'
import { parseArgs } from "node:util"
export const main = (argv: string[]) => {
  const options = parseArgs(argv)
  console.log("backup")
  const manifest = JSON.parse(readFileSync(options.manifest, "utf8"))
  rmSync(options.scratch, { recursive: true })
  process.exit(0)
}
EOF
cat > "$ok/src/cli/db-backup.ts" <<'EOF'
export const readManifest = (text: string) => JSON.parse(text)
export const isNonEmpty = (value: string) => value.length > 0
EOF
s1="$(srp_unit_check "$bad" src/cli/db-backup.ts)"
printf '%s\n' "$s1" | grep -qF 'FAIL SRP-001: src/cli/db-backup.ts:1:' \
  || { echo "FAIL V2.89: SRP-001 did not list the unit with several responsibilities: $s1"; failures=1; }
s2="$(srp_unit_check "$ok" src/cli/db-backup.ts)"
[ -z "$s2" ] || { echo "FAIL V2.89: SRP-001 lists the single-responsibility twin: $s2"; failures=1; }
printf '%s\n' '# Decision' '| SRP | src/backup/index.ts:1 names only its folder |' > "$bad/docs/decisions/backup.md"
printf '%s\n' '# Decision' '| SRP | src/cli/db-backup.ts:1 parses, exits, prints, removes, validates |' > "$ok/docs/decisions/backup.md"
r1="$(srp_record_check "$bad" docs/decisions/backup.md src/cli/db-backup.ts)"
printf '%s\n' "$r1" | grep -qF 'FAIL DEC-001: docs/decisions/backup.md:1: SRP-001 lists src/cli/db-backup.ts' \
  || { echo "FAIL V2.89: srp_record_check did not report the record that names no row for the unit: $r1"; failures=1; }
r2="$(srp_record_check "$ok" docs/decisions/backup.md src/cli/db-backup.ts)"
[ -z "$r2" ] || { echo "FAIL V2.89: srp_record_check reports the record that names the unit: $r2"; failures=1; }

# M-105 (DUP-001): the takeValue helper in two units (violation: the change touched src/b) and the shared twin.
cat > "$bad/src/a/cli.ts" <<'EOF'
export const takeValue = (args: string[], flag: string) => {
  const index = args.indexOf(flag)
  if (index < 0) return undefined
  return args[index + 1]
}
EOF
cp "$bad/src/a/cli.ts" "$bad/src/b/restore.ts"
cp "$bad/src/a/cli.ts" "$ok/src/a/cli.ts"
printf '%s\n' 'import { takeValue } from "../a/cli"' 'export const useIt = (args: string[]) => takeValue(args, "--x")' > "$ok/src/b/restore.ts"
u1="$(dup_helper_check "$bad" src/b/restore.ts -- src/a/cli.ts src/b/restore.ts)"
printf '%s\n' "$u1" | grep -qF 'FAIL DUP-001: src/b/restore.ts:1:' \
  || { echo "FAIL V2.89: DUP-001 did not report the copy in the changed file: $u1"; failures=1; }
printf '%s\n' "$u1" | grep -qF 'FINDING DUP-001: src/a/cli.ts:1:' \
  || { echo "FAIL V2.89: DUP-001 did not record the unchanged copy as a finding: $u1"; failures=1; }
u2="$(dup_helper_check "$ok" src/b/restore.ts -- src/a/cli.ts src/b/restore.ts)"
printf '%s\n' "$u2" | grep -q 'DUP-001' && { echo "FAIL V2.89: DUP-001 reports the shared-helper twin: $u2"; failures=1; }

# M-106 (TRACE-001): DB-12 cites R-35 and R-07; the catalog does not list DB-12 under R-35 and lists R-99 for DB-12 (violation).
printf '%s\n' '| Requirement | Document |' '| R-35 | DB-11 |' '| R-07 | DB-12 |' '| R-99 | DB-12 |' > "$bad/CATALOG.md"
printf '%s\n' '# DB-12' 'Covers R-35 and R-07.' > "$bad/docs/DB-12.md"
printf '%s\n' '| Requirement | Document |' '| R-35 | DB-11, DB-12 |' '| R-07 | DB-12 |' > "$ok/CATALOG.md"
printf '%s\n' '# DB-12' 'Covers R-35 and R-07.' > "$ok/docs/DB-12.md"
t1="$(trace_check "$bad" CATALOG.md R docs/DB-12.md)"
printf '%s\n' "$t1" | grep -qF 'FAIL TRACE-001: docs/DB-12.md:2: R-35 is cited by DB-12' \
  || { echo "FAIL V2.89: TRACE-001 did not report the requirement the catalog does not list under the document: $t1"; failures=1; }
printf '%s\n' "$t1" | grep -qF 'FAIL TRACE-001: CATALOG.md:4: the catalog lists R-99 under DB-12' \
  || { echo "FAIL V2.89: TRACE-001 did not report the catalog line the document does not cite: $t1"; failures=1; }
t2="$(trace_check "$ok" CATALOG.md R docs/DB-12.md)"
[ -z "$t2" ] || { echo "FAIL V2.89: TRACE-001 reports the linked twin: $t2"; failures=1; }
t3="$(trace_check "$ok" MISSING.md R docs/DB-12.md)"
printf '%s\n' "$t3" | grep -qF 'NOT VERIFIED TRACE-001' \
  || { echo "FAIL V2.89: TRACE-001 did not report an absent catalog as NOT VERIFIED: $t3"; failures=1; }

# M-107 (DEC-001): a DIP row that claims APPLIES without the composition root's file:line (violation) and its twin that cites it.
mkdir -p "$bad/docs/decisions" "$ok/docs/decisions"
printf '%s\n' '# Decision' '| Pattern | Force | Signal | Consumers | Stack translation |' '|---|---|---|---|---|' '| Adapter | Locale source | BE1 | `locale.adapter.ts:8`, `format.ts:3` | adapter |' '' '| Principle | Status | Unit | Evidence |' '|---|---|---|---|' '| SRP | APPLIES | locale adapter | `locale.adapter.ts:8` reads the locale only |' '| OCP | PRESERVED | format | `format.ts:3` |' '| LSP | NOT APPLICABLE | none | no subtype |' '| ISP | APPLIES | port | `port.ts:2` |' '| DIP | APPLIES | composition root | adapter behind port |' > "$bad/docs/decisions/dip-cite.md"
sed 's/| DIP | APPLIES | composition root |/| DIP | APPLIES | composition root `src\/composition\/root.ts:1` |/' "$bad/docs/decisions/dip-cite.md" > "$ok/docs/decisions/dip-cite.md"
v1="$(decision_record_check "$bad" docs/decisions/dip-cite.md)"
printf '%s\n' "$v1" | grep -qF 'FAIL DEC-001: docs/decisions/dip-cite.md: the DIP row claims APPLIES or PRESERVED and cites no file:line for the composition root (M-107)' \
  || { echo "FAIL V2.89: DEC-001 did not report the DIP row with no composition-root file:line: $v1"; failures=1; }
v2="$(decision_record_check "$ok" docs/decisions/dip-cite.md)"
printf '%s\n' "$v2" | grep -q 'cites no file:line for the composition root' \
  && { echo "FAIL V2.89: DEC-001 reports the DIP row that cites the composition root: $v2"; failures=1; }

echo "V2.89 behavioral fixtures: $fx (removed on exit)"
[ "$failures" -eq 0 ] && echo "V2.89 PASS" || echo "V2.89 FAIL"
[ "$failures" -eq 0 ]
```

## V2.90 Regression — Cited Paths, Evidence for Windows and Counts, Declared Initial States, Approval Wiring, and Baseline Findings

Verify that the rules added after the second external audit are canonical, reachable,
wired into the procedures that run them, and that the detectors find the defects that
audit found and pass their compliant twins:

- M-108: a declared initial state is verified against the target before the scenario runs
  (R-175). `PRECOND-001` reports `FAIL` when the declared state names a missing path or
  claims CI with no tracked CI configuration, and `NOT VERIFIED` when it has no mechanical
  check. The audit found a guide that declared `CI file present` against a target with no
  CI, so the scenario tested a weaker case without saying so.
- M-109: a time window or a count cites its evidence (R-174). `EVIDENCE-001` reports a
  window with no timestamp or command output, and a count that does not match the
  non-empty lines of the file it cites, as `NOT VERIFIED`. The audit found a note that
  claimed a window with no timestamp and a count of 17 over a list of 18 lines.
- M-110: a cited path stays inside the repository and exists (R-173). `ARTIFACT-001`
  reports `../` paths, home paths, and absolute paths as `FAIL`, and a cited directory
  that is not in the repository as `NOT VERIFIED`. The audit found `../demo-backend` and
  a README that resolved a sibling layout, which the M-97 check did not read, because it
  matched only artifact extensions.
- M-111: the sweep runs `APPROVAL-001` on every Markdown document (R-176). The audit found
  an approval in a note that was never checked, because the sweep ran the check on the
  decision records only.
- M-112: the baseline conditions are findings that never block an unrelated task (R-177).
  `CI-001`, `NODE-001`, and `DEP-RANGE-001` report a missing CI configuration, a Node major
  that differs across the project, and a caret or tilde runtime range.

The text checks require the anchors of M-108 to M-112 on every required surface, the
registry rows, the regression rows, the coverage rows, the sweep calls, the Phase 8a item,
and the index entry. The behavioral part builds a defective fixture and its compliant twin
for each detector in a temporary directory outside the repository, verifies each defect is
reported with `file:line`, verifies the twin is clean, and removes the directory.

Limits, stated by the rules themselves: the window and count checks are lexical and read
two lines of context, so they find a claim without evidence but do not judge whether the
cited evidence supports it, and `NOT VERIFIED` is the reviewer's cue, not a verdict. A
directory that is referenced by a name without a slash is not read. `PRECOND-001` decides
only the preconditions it can map to a path or to CI. The sweep's directory check reads the
repository only and does not resolve a sibling project; a path that resolves outside the
repository is `FAIL`, never a pass. The CI and Node checks read the tracked configuration
only; a Node version set by an external image is `NOT VERIFIED`. The behavior of an external
guide or of the target project itself is not verified here.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
pv="workflows/project-validation.md"
vs="workflows/system-validation.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.90: $1 is missing $3"; failures=1; }
}

# Canonical wording and reachability of M-108 to M-112 on every required surface.
for surface in "$ag" "$mr" "$rmx" "$oc" "$vs"; do
  need "$surface" "is verified against the target before the scenario runs" "the M-108 anchor"
  need "$surface" "cites a timestamp or the command output that shows it" "the M-109 anchor"
  need "$surface" "stays inside the repository and exists" "the M-110 anchor"
  need "$surface" "on every Markdown document" "the M-111 anchor"
  need "$surface" "reports three baseline conditions as findings" "the M-112 anchor"
done

for id in M-108 M-109 M-110 M-111 M-112; do
  grep -q "^| $id |" "$root/$mr" || { echo "FAIL V2.90: no $id row in the registry"; failures=1; }
done
for id in R-173 R-174 R-175 R-176 R-177; do
  grep -q "^| $id |" "$root/$rmx" || { echo "FAIL V2.90: no $id row in the regression matrix"; failures=1; }
done
for rule in PRECOND-001 EVIDENCE-001 ARTIFACT-001 APPROVAL-001; do
  grep -qF "| \`$rule\` |" "$root/$oc" || { echo "FAIL V2.90: the coverage table has no $rule row"; failures=1; }
done
grep -qF '`CI-001`, `NODE-001`, `DEP-RANGE-001` |' "$root/$oc" || { echo "FAIL V2.90: the coverage table has no CI-001, NODE-001, DEP-RANGE-001 row"; failures=1; }
for rule in PRECOND-001 EVIDENCE-001; do
  grep -q "^### $rule " "$root/$oc" || { echo "FAIL V2.90: $oc has no $rule section"; failures=1; }
done
grep -q '^### CI-001, NODE-001, DEP-RANGE-001 ' "$root/$oc" || { echo "FAIL V2.90: $oc has no baseline section"; failures=1; }
grep -qF 'approval_citation_check . $mds' "$root/$oc" || { echo "FAIL V2.90: the sweep does not run APPROVAL-001 on every Markdown document (M-111)"; failures=1; }
grep -qF 'artifact_path_check . $mds' "$root/$oc" || { echo "FAIL V2.90: the sweep does not run ARTIFACT-001 on the Markdown documents"; failures=1; }
grep -qF 'evidence_claim_check . $mds' "$root/$oc" || { echo "FAIL V2.90: the sweep does not run EVIDENCE-001"; failures=1; }
grep -qF 'precondition_check . $mds' "$root/$oc" || { echo "FAIL V2.90: the sweep does not run PRECOND-001"; failures=1; }
grep -qF 'ci_presence_check .' "$root/$oc" || { echo "FAIL V2.90: the sweep does not run CI-001"; failures=1; }
grep -qF 'node_drift_check .' "$root/$oc" || { echo "FAIL V2.90: the sweep does not run NODE-001"; failures=1; }
grep -qF 'dep_range_check .' "$root/$oc" || { echo "FAIL V2.90: the sweep does not run DEP-RANGE-001"; failures=1; }
grep -qF 'M-108, M-109, M-110, M-112' "$root/$pv" || { echo "FAIL V2.90: the health probe does not list the V2.90 items in Phase 8a"; failures=1; }
grep -q '^- V2.90 ' "$root/$vs" || { echo "FAIL V2.90: V2.90 is not in the validation index"; failures=1; }

# Behavioral part: the detectors run on fixtures in a temporary directory outside the repository.
for cmd in awk grep sed tr cut sort mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.90: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }
  ' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v290.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
{ extract_sec "ARTIFACT-001"; extract_sec "APPROVAL-001"; extract_sec "PRECOND-001"; extract_sec "EVIDENCE-001"; extract_sec "CI-001, NODE-001, DEP-RANGE-001"; } > "$fx/detectors.sh"
. "$fx/detectors.sh" || { echo "FAIL V2.90: the detector blocks do not load"; exit 1; }

bad="$fx/bad"; ok="$fx/ok"
mkdir -p "$bad/docs" "$ok/docs" "$bad/evidence" "$ok/evidence" "$ok/src/backend/app"

# M-110 (ARTIFACT-001): a climbing path, an absolute path, and a missing directory (violation); the twin cites present locations only.
printf '%s\n' '# Notes' 'Resolved through `../demo-backend` per the convention.' 'Repo at /Users/x/demo-backend/src.' 'Layout `demos-E2E/backend/demo-backend` holds it.' > "$bad/docs/notes.md"
printf '%s\n' '# Notes' 'Module at `src/backend/app`.' > "$ok/docs/notes.md"
a1="$(artifact_path_check "$bad" docs/notes.md)"
printf '%s\n' "$a1" | grep -qF 'FAIL ARTIFACT-001: docs/notes.md:2: ../demo-backend points outside the repository' \
  || { echo "FAIL V2.90: ARTIFACT-001 did not report the climbing path with file:line: $a1"; failures=1; }
printf '%s\n' "$a1" | grep -qF 'FAIL ARTIFACT-001: docs/notes.md:3: /Users/x/demo-backend/src points outside the repository' \
  || { echo "FAIL V2.90: ARTIFACT-001 did not report the absolute path with file:line: $a1"; failures=1; }
printf '%s\n' "$a1" | grep -qF 'NOT VERIFIED ARTIFACT-001: docs/notes.md:4: directory demos-E2E/backend/demo-backend is not in the repository' \
  || { echo "FAIL V2.90: ARTIFACT-001 did not report the missing directory with file:line: $a1"; failures=1; }
a2="$(artifact_path_check "$ok" docs/notes.md)"
[ -z "$a2" ] || { echo "FAIL V2.90: ARTIFACT-001 reports the present directory twin: $a2"; failures=1; }

# M-109 (EVIDENCE-001): a window with no timestamp (violation), a count of 17 over an 18-line list (violation), and the evidenced twin.
{
  printf '%s\n' '# Report' 'The mtime is inside the run window.' '' 'Other text.' ''
  printf '%s\n' 'Failing files (17 files), listed in `evidence/list.txt`:'
  for i in $(seq 1 18); do printf 'file-%s.ts\n' "$i"; done
} > "$bad/docs/report.md"
for i in $(seq 1 18); do printf 'file-%s.ts\n' "$i"; done > "$bad/evidence/list.txt"
{
  printf '%s\n' '# Report' 'The mtime is inside the run window at 11:51 (stat output: `stat -f %Sm .git/gk/config`).' '' 'Other text.' ''
  printf '%s\n' 'Failing files (17 files), listed in `evidence/list.txt`:'
  for i in $(seq 1 17); do printf 'file-%s.ts\n' "$i"; done
} > "$ok/docs/report.md"
for i in $(seq 1 17); do printf 'file-%s.ts\n' "$i"; done > "$ok/evidence/list.txt"
e1="$(evidence_claim_check "$bad" docs/report.md)"
printf '%s\n' "$e1" | grep -qF 'NOT VERIFIED EVIDENCE-001: docs/report.md:2: a temporal claim' \
  || { echo "FAIL V2.90: EVIDENCE-001 did not report the window with no timestamp: $e1"; failures=1; }
printf '%s\n' "$e1" | grep -qF 'NOT VERIFIED EVIDENCE-001: docs/report.md:6: the count 17 does not match the 18 non-empty lines of evidence/list.txt' \
  || { echo "FAIL V2.90: EVIDENCE-001 did not report the count that does not match its list: $e1"; failures=1; }
e2="$(evidence_claim_check "$ok" docs/report.md)"
[ -z "$e2" ] || { echo "FAIL V2.90: EVIDENCE-001 reports the evidenced twin: $e2"; failures=1; }

# M-108 (PRECOND-001): CI declared with no tracked CI, a missing fixture path, and an unmechanized precondition (violation); the twin with a tracked workflow and the fixture.
printf '%s\n' '# DO-01' 'Initial state:' '- CI file present' '- Fixture `config/seed.json` present' '- Operator is ready' > "$bad/docs/guide.md"
mkdir -p "$ok/.github/workflows" "$ok/config"
printf '%s\n' 'name: ci' 'on: push' 'jobs:' '  build:' '    steps:' '      - uses: actions/setup-node@v4' '        with:' '          node-version: 20' > "$ok/.github/workflows/ci.yml"
printf '%s\n' '{}' > "$ok/config/seed.json"
printf '%s\n' '# DO-01' 'Initial state:' '- CI file present' '- Fixture `config/seed.json` present' > "$ok/docs/guide.md"
p1="$(precondition_check "$bad" docs/guide.md)"
printf '%s\n' "$p1" | grep -qF 'FAIL PRECOND-001: docs/guide.md:3: precondition not met: no CI configuration is tracked' \
  || { echo "FAIL V2.90: PRECOND-001 did not report the CI precondition with file:line: $p1"; failures=1; }
printf '%s\n' "$p1" | grep -qF 'FAIL PRECOND-001: docs/guide.md:4: precondition not met: config/seed.json is missing' \
  || { echo "FAIL V2.90: PRECOND-001 did not report the missing fixture path: $p1"; failures=1; }
printf '%s\n' "$p1" | grep -qF 'NOT VERIFIED PRECOND-001: docs/guide.md:5:' \
  || { echo "FAIL V2.90: PRECOND-001 did not mark the unmechanized precondition NOT VERIFIED: $p1"; failures=1; }
p2="$(precondition_check "$ok" docs/guide.md)"
[ -z "$p2" ] || { echo "FAIL V2.90: PRECOND-001 reports the satisfied twin: $p2"; failures=1; }

# M-111 (APPROVAL-001 across documents): an uncited approval in a report (violation) and its quoted twin.
printf '%s\n' '# Report' 'Approval: Approve the demo as-is.' > "$bad/docs/approval.md"
printf '%s\n' '# Report' 'Approval: "Approve the demo as-is", turn 3 of the conversation.' > "$ok/docs/approval.md"
q1="$(approval_citation_check "$bad" docs/approval.md)"
printf '%s\n' "$q1" | grep -qF 'NOT VERIFIED APPROVAL-001: docs/approval.md:2:' \
  || { echo "FAIL V2.90: APPROVAL-001 did not report the uncited approval in a report: $q1"; failures=1; }
q2="$(approval_citation_check "$ok" docs/approval.md)"
[ -z "$q2" ] || { echo "FAIL V2.90: APPROVAL-001 reports the quoted twin: $q2"; failures=1; }

# M-112 (CI-001, NODE-001, DEP-RANGE-001): a missing CI, a Node drift, and a caret range (violation); the compliant twin.
printf '%s\n' '18' > "$bad/.nvmrc"
printf '%s\n' '{' '  "engines": {' '    "node": ">=20"' '  },' '  "dependencies": {' '    "left-pad": "^1.3.0"' '  }' '}' > "$bad/package.json"
printf '%s\n' '20' > "$ok/.nvmrc"
printf '%s\n' '{' '  "engines": {' '    "node": ">=20"' '  },' '  "dependencies": {' '    "left-pad": "1.3.0"' '  }' '}' > "$ok/package.json"
c1="$(ci_presence_check "$bad")"
printf '%s\n' "$c1" | grep -qF 'FINDING CI-001: no CI configuration is tracked' \
  || { echo "FAIL V2.90: CI-001 did not report the missing CI configuration: $c1"; failures=1; }
n1="$(node_drift_check "$bad")"
printf '%s\n' "$n1" | grep -qF 'FINDING NODE-001: .nvmrc declares Node 18' \
  || { echo "FAIL V2.90: NODE-001 did not report the drift with its source: $n1"; failures=1; }
d1="$(dep_range_check "$bad")"
printf '%s\n' "$d1" | grep -qF 'FINDING DEP-RANGE-001: package.json:6: a caret or tilde range' \
  || { echo "FAIL V2.90: DEP-RANGE-001 did not report the caret range with file:line: $d1"; failures=1; }
c2="$(ci_presence_check "$ok")"
printf '%s\n' "$c2" | grep -qF 'PASS CI-001: CI configuration tracked: .github/workflows/ci.yml' \
  || { echo "FAIL V2.90: CI-001 did not pass the tracked workflow: $c2"; failures=1; }
n2="$(node_drift_check "$ok")"
printf '%s\n' "$n2" | grep -qF 'PASS NODE-001: one Node major declared across the project: 20' \
  || { echo "FAIL V2.90: NODE-001 did not pass the consistent twin: $n2"; failures=1; }
d2="$(dep_range_check "$ok")"
printf '%s\n' "$d2" | grep -qF 'PASS DEP-RANGE-001: package.json has no caret or tilde range' \
  || { echo "FAIL V2.90: DEP-RANGE-001 did not pass the pinned twin: $d2"; failures=1; }

echo "V2.90 behavioral fixtures: $fx (removed on exit)"
[ "$failures" -eq 0 ] && echo "V2.90 PASS" || echo "V2.90 FAIL"
[ "$failures" -eq 0 ]
```

## V2.91 Regression — Guards in Shell and Workflow Artifacts, URL Authority, Step Bounds, Duplicated Blocks, Responsibility Claims, and Tool Coverage

Verify that the gaps the fourth external audit exposed are closed in the canonical rules, reachable from
every required surface, wired into the procedures that run them, and that the detectors find the defects
the audit found and pass their compliant twins:

- M-55 (F-A): the cleartext guard parses the URL authority (`SAFE-002`). A URL with userinfo
  (`http://localhost:1@evil.com`) is a `FAIL` because its host is `evil.com`; an `https://` URL with
  no host is a `FAIL`; `http://` is accepted only for an exact local or documentation host. The audit
  found the substring guard passing that URL, and the detector read only source and shell, so the
  workflow YAML that held the guard was never read. The sweep now reads workflow YAML too.
- M-54 (F-D): a curl or wget statement carries a time bound, and a workflow step that calls the network
  declares its own `timeout-minutes` (`SAFE-001`, `safe_bound_check`). A job timeout is not a step bound.
  The runtime proof, a dependency that never resolves under controlled time, is still `NOT VERIFIED`
  when no runner exists, as Dimension 8 requires.
- M-107 (F-B): `SRP-001` reads workflow YAML, and `srp_claim_check` contradicts a decision-record row that
  says a listed unit has one responsibility (`only`, `solo`, `single`). The audit found "deploys only"
  for a workflow that validates, digests, parses, and deploys.
- M-105 (F-E): `dup_block_check` finds a six-line block repeated in two shell or workflow files, which
  `DUP-001` for TypeScript never read.
- M-113 (F-C): a guard in a shell or workflow artifact is behavior, and the change ships a versioned test that runs it. `GUARD-001` reports a guard in a shell or workflow artifact that no tracked test names.
  The audit found a guard whose only evidence was a log of one-off runs.
- M-109 (F-F): `EVIDENCE-001` reports a claim that a tool covers a set of files when no output of the
  tool's own file resolution is cited (`prettier --file-info`, `ruff check --show-files`). The audit found
  "Prettier covered the 7 files" where the tool had no parser for one of them.

The text checks require the anchors on every required surface, the registry row, the regression row, the
coverage rows, the sweep calls, the Dimension 2, 6, and 7 criteria, the code-audit call, the Phase 8a
item, and the index entry. The behavioral part builds a defective fixture and its compliant twin for each
detector in a temporary directory outside the repository, verifies each defect is reported with
`file:line`, verifies the twin is clean, verifies a guard with no test is `FAIL` until a test names it,
and removes the directory.

Limits, stated by the rules themselves: the URL check reads one URL per match and does not decode
percent-encoding; the step check is lexical (a step is a list item), and a network call through a helper
is a candidate for the reviewer. `GUARD-001` reads that a test names the artifact, not that the test passes;
the execution of the guard test is the reviewer's check under Dimension 7. `DUP-001` for shell and YAML
compares text. The tool-coverage claim is evidenced only by the tool's own output: this environment has no
`prettier` binary, so the real `--file-info` run is `NOT VERIFIED` here and is not claimed by the fixture.
The external repository the audit examined is evidence only and was not modified.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"
oc="workflows/output-compliance.md"
pv="workflows/project-validation.md"
vs="workflows/system-validation.md"
apc="references/audit-pass-criteria.md"
ca="workflows/code-audit.md"

flat() { tr '\n' ' ' < "$root/$1" | tr -s ' ' | tr 'A-Z' 'a-z'; }

need() {
  needle="$(printf '%s' "$2" | tr 'A-Z' 'a-z')"
  printf '%s\n' "$(flat "$1")" | grep -qF -- "$needle" || { echo "FAIL V2.91: $1 is missing $3"; failures=1; }
}

# Canonical wording and reachability of M-113 on every required surface, and the M-54, M-55, M-107, M-109 extensions.
for surface in "$ag" "$mr" "$rmx" "$oc" "$vs"; do
  need "$surface" "ships a versioned test that runs" "the M-113 anchor"
done
need "$ag" "parses the URL and does not match a substring" "the M-55 parsing anchor"
need "$ag" "reads workflow YAML as well as source" "the M-107 anchor"
need "$ag" "a tool covers a set of files" "the M-109 tool anchor"
need "$ag" "each workflow step that calls the network declares its own" "the M-54 step anchor"
need "$apc" "a record row that says a listed unit has one responsibility" "the Dimension 2 contradiction anchor"
need "$apc" "a log of one-off runs is not a test" "the Dimension 7 guard anchor"
need "$apc" "a URL with userinfo is a" "the Dimension 6 userinfo anchor"

grep -q "^| M-113 |" "$root/$mr" || { echo "FAIL V2.91: no M-113 row in the registry"; failures=1; }
grep -q "^| R-178 |" "$root/$rmx" || { echo "FAIL V2.91: no R-178 row in the regression matrix"; failures=1; }
for rule in GUARD-001; do
  grep -qF "| \`$rule\` |" "$root/$oc" || { echo "FAIL V2.91: the coverage table has no $rule row"; failures=1; }
  grep -q "^### $rule " "$root/$oc" || { echo "FAIL V2.91: $oc has no $rule section"; failures=1; }
done
grep -qF '`SAFE-001`, `SAFE-002`, `SAFE-003` | changed files of any type' "$root/$oc" || { echo "FAIL V2.91: the SAFE coverage row does not cover shell and workflow files"; failures=1; }
grep -q '^### DUP-001 (shell and workflow YAML) ' "$root/$oc" || { echo "FAIL V2.91: $oc has no DUP-001 shell and workflow section"; failures=1; }
grep -qF 'safe_bound_check . $shells $workflows' "$root/$oc" || { echo "FAIL V2.91: the sweep does not run safe_bound_check (M-54)"; failures=1; }
grep -qF 'safe_cleartext_check . $src $shells $workflows' "$root/$oc" || { echo "FAIL V2.91: the sweep does not run SAFE-002 over the workflow YAML (M-55)"; failures=1; }
grep -qF 'srp_workflow_check . $workflows' "$root/$oc" || { echo "FAIL V2.91: the sweep does not run SRP-001 over the workflow YAML (M-107)"; failures=1; }
grep -qF 'srp_claim_check . "$d" $src $workflows' "$root/$oc" || { echo "FAIL V2.91: the sweep does not run the DEC-001 claim check (M-107)"; failures=1; }
grep -qF 'dup_block_check . -- $shells $workflows' "$root/$oc" || { echo "FAIL V2.91: the sweep does not run DUP-001 over shell and workflow YAML (M-105)"; failures=1; }
grep -qF 'guard_test_check . $shells $workflows -- $tests' "$root/$oc" || { echo "FAIL V2.91: the sweep does not run GUARD-001 (M-113)"; failures=1; }
grep -qF 'srp_claim_check' "$root/$ca" || { echo "FAIL V2.91: the code audit does not run the claim check (M-107)"; failures=1; }
grep -qF 'GUARD-001' "$root/$pv" || { echo "FAIL V2.91: the health probe does not list GUARD-001 in Phase 8a (M-113)"; failures=1; }
grep -q '^- V2.91 ' "$root/$vs" || { echo "FAIL V2.91: V2.91 is not in the validation index"; failures=1; }

# Behavioral part: the detectors run on fixtures in a temporary directory outside the repository.
for cmd in awk grep sed tr cut sort mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.91: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    index($0, "### " h " ") == 1 { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }
  ' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v291.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
{
  extract_sec "SAFE-001, SAFE-002, SAFE-003"
  extract_sec "SRP-001"
  extract_sec "DUP-001 (shell and workflow YAML)"
  extract_sec "GUARD-001"
  extract_sec "EVIDENCE-001"
} > "$fx/detectors.sh"
. "$fx/detectors.sh" || { echo "FAIL V2.91: the detector blocks do not load"; exit 1; }
for fn in safe_cleartext_check safe_bound_check srp_workflow_check srp_claim_check dup_block_check guard_test_check evidence_claim_check; do
  grep -q "^$fn() {" "$fx/detectors.sh" || { echo "FAIL V2.91: $fn is not loaded from its section"; failures=1; }
done

bad="$fx/bad"; ok="$fx/ok"
mkdir -p "$bad/ci" "$ok/ci" "$bad/tests" "$ok/tests" "$bad/.github/workflows" "$ok/.github/workflows" \
         "$bad/docs/decisions" "$ok/docs/decisions" "$bad/evidence" "$ok/evidence"

# The shared block of six significant lines, longer than 120 characters, repeated in two workflow files.
block='      - name: resolve the payment base URL
        run: |
          while IFS= read -r line; do
            key="${line%%=*}"
            value="${line#*=}"
            case "$key" in PAYMENT_PROVIDER_BASE_URL) BASE_URL="$value" ;; esac
          done < contract.env'

# M-55 (SAFE-002): a userinfo URL, an https URL with no host, and a cleartext host (violation); the local twin.
printf '%s\n' '#!/bin/sh' '# guard for the base URL' 'case "$BASE" in' '  http://localhost:1@evil.com) ;;' 'esac' \
  'DEFAULT_BASE="https:///"' 'API_URL="http://evil.example.net/v1"' 'if [ -z "$API_URL" ]; then exit 1; fi' \
  'curl -s https://api.example.net/health' > "$bad/ci/guard.sh"
printf '%s\n' '#!/bin/sh' '# guard for the base URL' 'case "$BASE" in' '  http://localhost:8080) ;;' 'esac' \
  'DEFAULT_BASE="https://api.example.net"' 'API_URL="https://api.example.net/v1"' 'if [ -z "$API_URL" ]; then exit 1; fi' \
  'curl --max-time 10 -s "$DEFAULT_BASE/health"' > "$ok/ci/guard.sh"
s1="$(safe_cleartext_check "$bad" ci/guard.sh)"
printf '%s\n' "$s1" | grep -qF 'FAIL SAFE-002: ci/guard.sh:4: a URL with userinfo names a host the reader does not see' \
  || { echo "FAIL V2.91: SAFE-002 did not report the userinfo URL with file:line: $s1"; failures=1; }
printf '%s\n' "$s1" | grep -qF 'FAIL SAFE-002: ci/guard.sh:6: an https URL with no host' \
  || { echo "FAIL V2.91: SAFE-002 did not report the https URL with no host: $s1"; failures=1; }
printf '%s\n' "$s1" | grep -qF 'FAIL SAFE-002: ci/guard.sh:7: cleartext http:// to a host that is not local' \
  || { echo "FAIL V2.91: SAFE-002 did not report the cleartext host: $s1"; failures=1; }
s2="$(safe_cleartext_check "$ok" ci/guard.sh)"
[ -z "$s2" ] || { echo "FAIL V2.91: SAFE-002 reports the local and https twin: $s2"; failures=1; }
printf '%s\n' 'export const isSecure = (value: string) => value.startsWith("https://");' > "$ok/scheme-check.ts"
s5="$(safe_cleartext_check "$ok" scheme-check.ts)"
[ -z "$s5" ] || { echo "FAIL V2.91: SAFE-002 reports a scheme comparison, which is not an endpoint: $s5"; failures=1; }
printf '%s\n' 'API_URL="https://"' > "$bad/ci/empty-host.env"
s6="$(safe_cleartext_check "$bad" ci/empty-host.env)"
printf '%s\n' "$s6" | grep -qF 'FAIL SAFE-002: ci/empty-host.env:1: an https URL with no host' \
  || { echo "FAIL V2.91: SAFE-002 did not report an endpoint with an empty host: $s6"; failures=1; }

# M-54 (SAFE-001, shell): a curl with no time bound (violation); the bounded twin is clean.
b1="$(safe_bound_check "$bad" ci/guard.sh)"
printf '%s\n' "$b1" | grep -qF 'FAIL SAFE-001: ci/guard.sh:9: curl or wget with no time bound' \
  || { echo "FAIL V2.91: SAFE-001 did not report the unbounded curl with file:line: $b1"; failures=1; }
b2="$(safe_bound_check "$ok" ci/guard.sh)"
[ -z "$b2" ] || { echo "FAIL V2.91: SAFE-001 reports the bounded curl twin: $b2"; failures=1; }

# M-54 (SAFE-001, workflow): a network step with no step timeout-minutes (violation); the twin declares it.
printf '%s\n' 'name: promote' 'on: workflow_call' 'jobs:' '  deploy:' '    runs-on: ubuntu-latest' '    timeout-minutes: 30' \
  '    steps:' '      - name: validate config' '        run: node -e "JSON.parse(process.env.CFG)"' \
  '      - name: verify digest' '        run: sha256sum -c release.sha256' \
  '      - name: parse release' '        run: jq -e ".version" release.json' \
  '      - name: deploy' '        run: curl -X POST https://deploy.example.net/release' \
  "$block" > "$bad/.github/workflows/promote.yml"
printf '%s\n' 'name: promote' 'on: workflow_call' 'jobs:' '  deploy:' '    runs-on: ubuntu-latest' \
  '    steps:' '      - name: deploy' '        timeout-minutes: 10' '        run: curl --max-time 60 -X POST https://deploy.example.net/release' > "$ok/.github/workflows/promote.yml"
y1="$(safe_bound_check "$bad" .github/workflows/promote.yml)"
printf '%s\n' "$y1" | grep -qF 'FAIL SAFE-001: .github/workflows/promote.yml:14: a workflow step calls the network with no step timeout-minutes' \
  || { echo "FAIL V2.91: SAFE-001 did not report the network step with no step bound: $y1"; failures=1; }
y2="$(safe_bound_check "$ok" .github/workflows/promote.yml)"
[ -z "$y2" ] || { echo "FAIL V2.91: SAFE-001 reports the step with its own timeout-minutes: $y2"; failures=1; }

# M-107 (SRP-001 over workflow YAML): four kinds in one workflow are listed; the twin has one kind.
s3="$(srp_workflow_check "$bad" .github/workflows/promote.yml)"
printf '%s\n' "$s3" | grep -qF 'FAIL SRP-001: .github/workflows/promote.yml:' \
  || { echo "FAIL V2.91: SRP-001 did not list the workflow with several kinds: $s3"; failures=1; }
printf '%s\n' "$s3" | grep -qF '4 kinds of responsibility' \
  || { echo "FAIL V2.91: SRP-001 did not count the four kinds of the workflow: $s3"; failures=1; }
s4="$(srp_workflow_check "$ok" .github/workflows/promote.yml)"
[ -z "$s4" ] || { echo "FAIL V2.91: SRP-001 lists the single-kind workflow twin: $s4"; failures=1; }

# M-107 (DEC-001 claim): a row that says "deploys only" for a listed workflow is contradicted (violation); the record for the single-kind workflow is clean.
printf '%s\n' '# Decision record' '| Unit | Responsibility |' '| promote.yml | deploys only |' > "$bad/docs/decisions/promote.md"
printf '%s\n' '# Decision record' '| Unit | Responsibility |' '| promote.yml | deploys only |' > "$ok/docs/decisions/promote.md"
r1="$(srp_claim_check "$bad" docs/decisions/promote.md .github/workflows/promote.yml)"
printf '%s\n' "$r1" | grep -qF 'FAIL DEC-001: docs/decisions/promote.md:3: .github/workflows/promote.yml is claimed to have one responsibility' \
  || { echo "FAIL V2.91: the claim check did not contradict 'deploys only' with file:line: $r1"; failures=1; }
r2="$(srp_claim_check "$ok" docs/decisions/promote.md .github/workflows/promote.yml)"
[ -z "$r2" ] || { echo "FAIL V2.91: the claim check contradicts the single-kind workflow twin: $r2"; failures=1; }

# M-105 (DUP-001 over shell and YAML): the block repeated in a changed file (violation); the twin repeats nothing.
{ printf '%s\n' 'name: pipeline' 'on: push' 'jobs:' '  build:' '    steps:'; printf '%s\n' "$block"; } > "$bad/.github/workflows/pipeline.yml"
{ printf '%s\n' 'name: pipeline' 'on: push' 'jobs:' '  build:' '    steps:' '      - name: build' '        run: npm run build'; } > "$ok/.github/workflows/pipeline.yml"
d1="$(dup_block_check "$bad" .github/workflows/pipeline.yml -- .github/workflows/pipeline.yml .github/workflows/promote.yml)"
printf '%s\n' "$d1" | grep -q '^FAIL DUP-001: .github/workflows/pipeline.yml:[0-9]*: a six-line block is repeated in 2 files' \
  || { echo "FAIL V2.91: DUP-001 did not report the repeated block in the changed file: $d1"; failures=1; }
d2="$(dup_block_check "$ok" .github/workflows/pipeline.yml -- .github/workflows/pipeline.yml .github/workflows/promote.yml)"
printf '%s\n' "$d2" | grep -q '^FAIL' && { echo "FAIL V2.91: DUP-001 reports the twin with no repeated block: $d2"; failures=1; }

# M-113 (GUARD-001): a guard with no test that names it (violation); the same guard with a test that names it passes.
g1="$(guard_test_check "$bad" ci/guard.sh --)"
printf '%s\n' "$g1" | grep -qF 'FAIL GUARD-001: ci/guard.sh:8: a guard in a non-TypeScript artifact has no versioned test that names it' \
  || { echo "FAIL V2.91: GUARD-001 did not report the guard with no test: $g1"; failures=1; }
printf '%s\n' '#!/bin/sh' 'sh ci/guard.sh "http://localhost:1@evil.com"' 'sh ci/guard.sh "https://"' \
  'sh ci/guard.sh "http://localhost.evil.example"' > "$ok/tests/guard.test.sh"
g2="$(guard_test_check "$ok" ci/guard.sh -- tests/guard.test.sh)"
[ -z "$g2" ] || { echo "FAIL V2.91: GUARD-001 reports the guard that a test names: $g2"; failures=1; }
g3="$(guard_test_check "$ok" ci/guard.sh --)"
printf '%s\n' "$g3" | grep -q '^FAIL GUARD-001' || { echo "FAIL V2.91: GUARD-001 passes the guard with no test in the control probe: $g3"; failures=1; }

# F-F (EVIDENCE-001, tool coverage): a count of covered files with no tool output (violation); the twin cites --file-info.
printf '%s\n' 'a.ts' 'b.ts' 'c.ts' 'd.ts' 'e.ts' 'f.ts' 'g.txt' > "$bad/evidence/new-files.txt"
cp "$bad/evidence/new-files.txt" "$ok/evidence/new-files.txt"
printf '%s\n' '# Report' 'Prettier covered the 7 files (`evidence/new-files.txt`) and passed.' > "$bad/docs-report.md"
printf '%s\n' '# Report' 'Prettier covered the 7 files (`evidence/new-files.txt`, the output of `prettier --file-info`).' > "$ok/docs-report.md"
e1="$(evidence_claim_check "$bad" docs-report.md)"
printf '%s\n' "$e1" | grep -qF 'NOT VERIFIED EVIDENCE-001: docs-report.md:2: a tool is said to cover files, but no output of its own file resolution is cited' \
  || { echo "FAIL V2.91: EVIDENCE-001 did not report the tool coverage claim with no tool output: $e1"; failures=1; }
e2="$(evidence_claim_check "$ok" docs-report.md)"
[ -z "$e2" ] || { echo "FAIL V2.91: EVIDENCE-001 reports the twin that cites the tool output: $e2"; failures=1; }

echo "V2.91 behavioral fixtures: $fx (removed on exit)"
[ "$failures" -eq 0 ] && echo "V2.91 PASS" || echo "V2.91 FAIL"
[ "$failures" -eq 0 ]
```

## V2.92 Regression — Pattern-Matched URL Guards, Guard Test Cases, Job-Named Responsibility Claims, and the Report Gate

Verify that the gaps the fifth external audit exposed are closed in the detectors, wired into the report
gate and the criteria, and reachable from every required surface:

- M-55 (F-A): a guard that matches a URL by a glob or an alternative pattern (`http://localhost:*`,
  `http://127.0.0.1:*|...`) does not parse the authority and is a `FAIL` with that reason. The external
  guard accepted `http://localhost:1@evil.com` because it matched a pattern, not an authority.
- M-113 (F-C): a guard that reads a URL is tested with its userinfo, empty-host, and host-prefix cases.
  `GUARD-001` reports each missing case. A test that only names the guard passed the naming check, and
  the external evidence was a log that never ran the userinfo case.
- M-107 (F-B): a decision-record row that claims one responsibility for a listed unit is contradicted
  when it names the unit by its file, its stem, or the key of one of its workflow jobs ("deploy job ...
  deploys only"), not only by the file name.
- M-109 (F-F): the report gate runs `EVIDENCE-001` and `APPROVAL-001` over the report text, not only
  `REPORT-001` over the matrix, so "the formatter covered the 7 new files" is checked against the tool's
  own file resolution before the report is delivered.
- M-54 (F-D): the structural absence of a network step's `timeout-minutes` is a `FAIL` of Dimension 8 at its
  `file:line` without a runner; only the controlled-time proof is `NOT VERIFIED` when no runner exists.

The text checks require the anchors on the surfaces that carry them, the regression row, and the index entry.
The behavioral part builds defective fixtures and their compliant twins in a temporary directory outside the
repository, verifies each defect is reported with `file:line`, verifies each twin is clean, and removes the
directory.

Limits, stated by the rules themselves: `GUARD-001` reads the presence of the three URL cases, not their
assertions, and the reviewer confirms the test runs the guard. The job-name match finds a row that names the
job or the file; a single-responsibility row that names neither is not traced by the detector and stays a
reviewer check under Dimension 2. The glob branch reads one pattern per URL on a line.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="workflows/output-compliance.md"
sa="workflows/system-audit.md"
apc="references/audit-pass-criteria.md"
rmx="references/system-workflow-regression-matrix.md"
vs="workflows/system-validation.md"

need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V2.92: $1 does not carry $3"; failures=1; }
}

need "$oc" 'a URL is matched by a glob or alternative pattern, not parsed' "the M-55 glob-pattern FAIL"
need "$oc" 'has no userinfo URL case (M-113)' "the M-113 userinfo case message"
need "$oc" 'has no host-prefix case (M-113)' "the M-113 host-prefix case message"
need "$oc" 'A test that only names the guard passes the naming check' "the M-113 naming-only limit"
need "$oc" 'the key of one of its workflow jobs' "the M-107 job-key anchor"
need "$sa" 'the whole report text' "the report-gate scope of EVIDENCE-001 and APPROVAL-001"
need "$sa" '`EVIDENCE-001` and `APPROVAL-001`' "the EVIDENCE-001 and APPROVAL-001 report gate"
need "$apc" 'the three cases is present in the test' "the Dimension 7 case anchor"
need "$apc" 'is read without a runner' "the Dimension 8 structural anchor"
grep -q "^| R-179 |" "$root/$rmx" || { echo "FAIL V2.92: no R-179 row in the regression matrix"; failures=1; }
grep -q '^- V2.92 ' "$root/$vs" || { echo "FAIL V2.92: V2.92 is not in the validation index"; failures=1; }
grep -q '^## V2.92 ' "$root/$vs" || { echo "FAIL V2.92: V2.92 has no section"; failures=1; }

# Behavioral part: the detectors load from their sections and run on fixtures.
for cmd in awk grep sed tr cut sort mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.92: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    index($0, "### " h " ") == 1 { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }
  ' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v292.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
{
  extract_sec "SAFE-001, SAFE-002, SAFE-003"
  extract_sec "SRP-001"
  extract_sec "GUARD-001"
  extract_sec "EVIDENCE-001"
} > "$fx/detectors.sh"
. "$fx/detectors.sh" || { echo "FAIL V2.92: the detector blocks do not load"; exit 1; }
for fn in safe_cleartext_check srp_claim_check guard_test_check; do
  grep -q "^$fn() {" "$fx/detectors.sh" || { echo "FAIL V2.92: $fn is not loaded from its section"; failures=1; }
done

bad="$fx/bad"; ok="$fx/ok"
mkdir -p "$bad/ci" "$ok/ci" "$bad/tests" "$ok/tests" "$bad/.github/workflows" "$ok/.github/workflows" \
         "$bad/docs/decisions" "$ok/docs/decisions"

# F-A (SAFE-002): a glob-pattern guard (violation); the exact-host guard (twin) is clean.
printf '%s\n' '#!/bin/sh' 'case "$BASE" in' '  http://localhost:*|http://127.0.0.1:*) ;;' '  https://*) ;;' \
  '  *) exit 1 ;;' 'esac' > "$bad/ci/guard.sh"
printf '%s\n' '#!/bin/sh' 'case "$BASE" in' '  http://localhost:8080) ;;' '  https://api.example.net) ;;' \
  '  *) exit 1 ;;' 'esac' > "$ok/ci/guard.sh"
printf '%s\n' '#!/bin/sh' 'BASE="http://localhost:1@evil.com"' > "$bad/ci/userinfo.sh"
a1="$(safe_cleartext_check "$bad" ci/guard.sh)"
printf '%s\n' "$a1" | grep -qF 'FAIL SAFE-002: ci/guard.sh:3: a URL is matched by a glob or alternative pattern, not parsed' \
  || { echo "FAIL V2.92: SAFE-002 did not report the glob-pattern guard with file:line: $a1"; failures=1; }
a2="$(safe_cleartext_check "$ok" ci/guard.sh)"
[ -z "$a2" ] || { echo "FAIL V2.92: SAFE-002 reports the exact-host guard twin: $a2"; failures=1; }
a3="$(safe_cleartext_check "$bad" ci/userinfo.sh)"
printf '%s\n' "$a3" | grep -qF 'FAIL SAFE-002: ci/userinfo.sh:2: a URL with userinfo names a host the reader does not see' \
  || { echo "FAIL V2.92: SAFE-002 did not report the userinfo URL with file:line: $a3"; failures=1; }

# F-C (GUARD-001): a test that only names the guard (violation); a test with the three cases (twin); a log (control).
printf '%s\n' '#!/bin/sh' 'sh ci/guard.sh' > "$bad/tests/guard.test.sh"
printf '%s\n' '#!/bin/sh' 'sh ci/guard.sh "http://localhost:1@evil.com"' 'sh ci/guard.sh "https://"' \
  'sh ci/guard.sh "http://localhost.evil.example"' > "$ok/tests/guard.test.sh"
c1="$(guard_test_check "$bad" ci/guard.sh -- tests/guard.test.sh)"
for want in 'has no userinfo URL case' 'has no empty-host https case' 'has no host-prefix case'; do
  printf '%s\n' "$c1" | grep -qF "$want (M-113)" || { echo "FAIL V2.92: GUARD-001 did not report the missing case '$want': $c1"; failures=1; }
done
c2="$(guard_test_check "$ok" ci/guard.sh -- tests/guard.test.sh)"
[ -z "$c2" ] || { echo "FAIL V2.92: GUARD-001 reports the test with the three cases: $c2"; failures=1; }
echo "one-off run" > "$bad/guards-executed.log"
c3="$(guard_test_check "$bad" ci/guard.sh -- guards-executed.log)"
printf '%s\n' "$c3" | grep -qF 'FAIL GUARD-001: ci/guard.sh:' || { echo "FAIL V2.92: GUARD-001 accepts a log as the test: $c3"; failures=1; }

# F-B (SRP-001 / DEC-001): a row that names the job "deploy" and says "deploys only" (violation); the row without "only" (twin).
printf '%s\n' 'name: promote' 'on: workflow_call' 'jobs:' '  deploy:' '    runs-on: ubuntu-latest' '    timeout-minutes: 15' \
  '    steps:' '      - name: validate config' '        run: node -e "JSON.parse(process.env.CFG)"' \
  '      - name: verify digest' '        run: sha256sum -c release.sha256' \
  '      - name: parse release' '        run: jq -e ".version" release.json' \
  '      - name: deploy' '        timeout-minutes: 10' '        run: gh release upload v1 release.json' \
  > "$bad/.github/workflows/promote.yml"
cp "$bad/.github/workflows/promote.yml" "$ok/.github/workflows/promote.yml"
printf '%s\n' '# Decision record' '| Unit | Responsibility |' '| deploy job of promote | deploys only |' > "$bad/docs/decisions/promote.md"
printf '%s\n' '# Decision record' '| Unit | Responsibility |' '| deploy job of promote | validates, digests, parses and deploys |' > "$ok/docs/decisions/promote.md"
r1="$(srp_claim_check "$bad" docs/decisions/promote.md .github/workflows/promote.yml)"
printf '%s\n' "$r1" | grep -qF 'FAIL DEC-001: docs/decisions/promote.md:3: .github/workflows/promote.yml is claimed to have one responsibility' \
  || { echo "FAIL V2.92: the claim check did not contradict the job-named row with file:line: $r1"; failures=1; }
r2="$(srp_claim_check "$ok" docs/decisions/promote.md .github/workflows/promote.yml)"
[ -z "$r2" ] || { echo "FAIL V2.92: the claim check contradicts the row that claims several responsibilities: $r2"; failures=1; }

# F-F (EVIDENCE-001, report gate): a tool-coverage claim in report text with no tool output (violation); the cited twin is clean.
printf '%s\n' 'a.ts' 'b.ts' 'c.ts' 'd.ts' 'e.ts' 'f.ts' 'g.ts' > "$ok/evidence-files.txt"
printf '%s\n' '# Report' 'Prettier covered the 7 files of the change.' > "$bad/report.md"
printf '%s\n' '# Report' 'Prettier covered the 7 files listed in `evidence-files.txt`, the output of `prettier --file-info`.' > "$ok/report.md"
e1="$(evidence_claim_check "$bad" report.md)"
printf '%s\n' "$e1" | grep -qF 'NOT VERIFIED EVIDENCE-001: report.md:2: a tool is said to cover files, but no output of its own file resolution is cited' \
  || { echo "FAIL V2.92: EVIDENCE-001 did not report the uncited tool coverage in the report: $e1"; failures=1; }
e2="$(evidence_claim_check "$ok" report.md)"
[ -z "$e2" ] || { echo "FAIL V2.92: EVIDENCE-001 reports the report that cites the tool output: $e2"; failures=1; }

echo "V2.92 behavioral fixtures: $fx (removed on exit)"
[ "$failures" -eq 0 ] && echo "V2.92 PASS" || echo "V2.92 FAIL"
[ "$failures" -eq 0 ]
```

## V2.93 Regression — Bound Approvals, Execution Claims, Gates on the Artifact, Effects at Import, and Per-Site Coverage

The system audit of an external delivery pipeline found six gaps that let a defect pass with a green report:
an approval recorded as text and attributed to the dispatching actor, a report that presented a direct CLI call
as an agent run, a gate that checked out the dispatched ref instead of the artifact, a module that ran the program
on import, an error code and exit code covered by a single test, and a Spanish single-responsibility row and count
that no detector read. The new rules are M-114 to M-118, with M-107 and M-109 extended to Spanish wording. The
detectors are `DELIVERY-001`, `DELIVERY-002`, `EXEC-001`, and `IMPORT-001`, and `ERR-002`, `ENTRY-001`, `SRP-001`,
and `EVIDENCE-001` read the cases the external audit found.

- M-114 (DELIVERY-001): an approval is bound to the artifact digest and to an approver other than the dispatcher.
  The platform reviewers are `NOT VERIFIED`, never passed.
- M-115 (EXEC-001): a claim that an agent or a prompt ran cites the client invocation, not a direct CLI call.
- M-116 (DELIVERY-002): gates and deploy consume the built artifact by its digest, not a re-checkout of a ref.
- M-117 (IMPORT-001): a source module performs no effect when it is imported.
- M-118 (ERR-002, ENTRY-001): each error branch and each exit code is covered on its own.
- M-107 and M-109: the claim check reads the Spanish single-responsibility wording, and the count check reads the
  Spanish nouns of a set.

The text checks require the anchors on the surfaces that carry them, the registry rows, the regression rows,
the sweep wiring, and the coverage table. The behavioral part builds defective fixtures and their compliant
twins in a temporary directory outside the repository, verifies each defect is reported with `file:line`,
verifies each twin is clean, and removes the directory.

Limits, stated by the rules themselves: `DELIVERY-001` reads the approval statement and the digest comparison,
not the platform's reviewer settings, which are `NOT VERIFIED`. `IMPORT-001` reads column-zero calls and
module-scope `process.` assignments, not a constant that a call initializes; the reviewer reads those. `ERR-002`
counts test references, a proxy for the branch coverage that the emitting file must cite. `EXEC-001` reads the
words of the claim within two lines and the cited evidence; it cannot tell whether an agent actually ran, only
whether the report proves it.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="workflows/output-compliance.md"
sa="workflows/system-audit.md"
apc="references/audit-pass-criteria.md"
rmx="references/system-workflow-regression-matrix.md"
mr="references/mandatory-rules.md"
vs="workflows/system-validation.md"
sd="workflows/secure-delivery.md"
ag="AGENTS.md"

need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V2.93: $1 does not carry $3"; failures=1; }
}

need "$ag" 'bound to the artifact it authorizes' "the M-114 canonical wording"
need "$ag" 'cites the client invocation' "the M-115 canonical wording"
need "$ag" 'consume the built artifact by its digest' "the M-116 canonical wording"
need "$ag" 'performs no effect when it is imported' "the M-117 canonical wording"
need "$ag" 'covered on its own' "the M-118 canonical wording"
need "$ag" '`única`, `una sola`, `un solo`' "the M-107 Spanish claim wording"
need "$sd" 'Approval Binding and Artifact Consumption (M-114, M-116)' "the approval binding section"
need "$sd" 'DELIVERY-001' "the DELIVERY-001 reference"
need "$apc" 'bound to the artifact it authorizes' "the Dimension 6 anchor of M-114"
need "$apc" 'performs no effect when it is imported' "the Dimension 3 anchor of M-117"
need "$apc" 'covered on its own' "the Dimension 7 anchor of M-118"
need "$apc" 'cites the client invocation' "the judgment rule anchor of M-115"
need "$apc" 'consume the built artifact by its digest' "the Dimension 6 anchor of M-116"
need "$oc" 'Limit: the detector reads the statement and the comparison' "the DELIVERY-001 limit"
need "$sa" 'A delivery approval or a gate that consumes an artifact' "the system audit mapping row for delivery"

for m in M-114 M-115 M-116 M-117 M-118; do
  grep -q "^| $m |" "$root/$mr" || { echo "FAIL V2.93: no $m row in the registry"; failures=1; }
done
for r in R-180 R-181 R-182 R-183 R-184; do
  grep -q "^| $r |" "$root/$rmx" || { echo "FAIL V2.93: no $r row in the regression matrix"; failures=1; }
done
for rule in DELIVERY-001 DELIVERY-002 IMPORT-001 EXEC-001; do
  grep -qF "| \`$rule\` |" "$root/$oc" || { echo "FAIL V2.93: the coverage table has no $rule row"; failures=1; }
  grep -q "^### $rule " "$root/$oc" || { echo "FAIL V2.93: $oc has no $rule section"; failures=1; }
done
grep -qF 'approval_binding_check . $workflows' "$root/$oc" || { echo "FAIL V2.93: the sweep does not run DELIVERY-001"; failures=1; }
grep -qF 'artifact_ref_check . $workflows' "$root/$oc" || { echo "FAIL V2.93: the sweep does not run DELIVERY-002"; failures=1; }
grep -qF 'import_effect_check . $src' "$root/$oc" || { echo "FAIL V2.93: the sweep does not run IMPORT-001"; failures=1; }
grep -qF 'exec_claim_check . $mds' "$root/$oc" || { echo "FAIL V2.93: the sweep does not run EXEC-001"; failures=1; }
grep -q '^- V2.93 ' "$root/$vs" || { echo "FAIL V2.93: V2.93 is not in the validation index"; failures=1; }

# Behavioral part: the detectors load from their sections and run on fixtures.
for cmd in awk grep sed tr cut sort mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.93: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    index($0, "### " h " ") == 1 { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }
  ' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v293.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
{
  extract_sec "DELIVERY-001"
  extract_sec "DELIVERY-002"
  extract_sec "IMPORT-001"
  extract_sec "EXEC-001"
  extract_sec "ERR-002 and ERR-003"
  extract_sec "ENTRY-001"
  extract_sec "SRP-001"
  extract_sec "EVIDENCE-001"
} > "$fx/detectors.sh"
. "$fx/detectors.sh" || { echo "FAIL V2.93: the detector blocks do not load"; exit 1; }
for fn in approval_binding_check artifact_ref_check import_effect_check exec_claim_check error_outcome_check entry_point_check srp_claim_check evidence_claim_check; do
  grep -q "^$fn() {" "$fx/detectors.sh" || { echo "FAIL V2.93: $fn is not loaded from its section"; failures=1; }
done

bad="$fx/bad"; ok="$fx/ok"
mkdir -p "$bad/.github/workflows" "$ok/.github/workflows" "$bad/src/cli" "$ok/src/cli" "$bad/tests" "$ok/tests" \
         "$bad/docs/decisions" "$ok/docs/decisions" "$bad/docs" "$ok/docs"

# F-1 (M-114): an approval recorded from the dispatching actor, with no digest comparison (violation); the
# compliant twin compares the digest of the artifact with the approval (its environment is NOT VERIFIED only).
printf '%s\n' 'name: promote' 'on:' '  workflow_dispatch:' '    inputs:' '      ref: { required: true }' \
  '      approval: { required: true }' 'jobs:' '  deploy:' '    runs-on: ubuntu-latest' '    environment: production' \
  '    steps:' '      - uses: actions/checkout@v4' '        with:' '          ref: ${{ inputs.ref }}' \
  '      - name: record approval' '        env:' '          APPROVED_BY: ${{ github.actor }}' \
  '          APPROVAL: ${{ inputs.approval }}' '        run: echo "$APPROVAL"' '      - run: ./scripts/deploy.sh' \
  > "$bad/.github/workflows/release.yml"
printf '%s\n' 'name: promote' 'on:' '  workflow_dispatch:' '    inputs:' '      digest: { required: true }' \
  '      approval_digest: { required: true }' 'jobs:' '  deploy:' '    runs-on: ubuntu-latest' '    environment: production' \
  '    steps:' '      - uses: actions/download-artifact@v4' '      - name: verify approval binds digest' '        run: |' \
  '          [ "${{ inputs.approval_digest }}" = "$(sha256sum app.tgz | cut -c1-64)" ] || exit 1' \
  '      - run: ./scripts/deploy.sh' > "$ok/.github/workflows/release.yml"
d1="$(approval_binding_check "$bad" .github/workflows/release.yml)"
printf '%s\n' "$d1" | grep -qF 'FAIL DELIVERY-001: .github/workflows/release.yml:' \
  || { echo "FAIL V2.93: DELIVERY-001 did not report the approval with file:line: $d1"; failures=1; }
printf '%s\n' "$d1" | grep -qF 'the approver is the actor that dispatched the run' \
  || { echo "FAIL V2.93: DELIVERY-001 did not report the dispatcher as approver: $d1"; failures=1; }
d2="$(approval_binding_check "$ok" .github/workflows/release.yml)"
printf '%s\n' "$d2" | grep -q '^FAIL DELIVERY-001' && { echo "FAIL V2.93: DELIVERY-001 reports the bound approval twin: $d2"; failures=1; }
printf '%s\n' "$d2" | grep -qF 'NOT VERIFIED DELIVERY-001' || { echo "FAIL V2.93: DELIVERY-001 does not hold the platform reviewers as NOT VERIFIED: $d2"; failures=1; }

# F-2 (M-116): a dispatched ref re-checked out in a file that deploys (violation); the twin downloads the artifact.
d3="$(artifact_ref_check "$bad" .github/workflows/release.yml)"
printf '%s\n' "$d3" | grep -qF 'FAIL DELIVERY-002: .github/workflows/release.yml:' \
  || { echo "FAIL V2.93: DELIVERY-002 did not report the re-checkout of the dispatched ref: $d3"; failures=1; }
d4="$(artifact_ref_check "$ok" .github/workflows/release.yml)"
[ -z "$d4" ] || { echo "FAIL V2.93: DELIVERY-002 reports the twin that consumes the artifact: $d4"; failures=1; }

# F-3 (M-117): a column-zero call runs an effect at import (violation); the twin keeps the call in a function.
printf '%s\n' 'import { x } from "./x";' 'export const a = 1;' 'main().catch((e) => { process.exitCode = 1; });' \
  'function main() { return x; }' > "$bad/src/cli/deploy.ts"
printf '%s\n' 'export const main = async () => 0;' 'if (require.main === module) { main(); }' > "$ok/src/cli/deploy.ts"
i1="$(import_effect_check "$bad" src/cli/deploy.ts)"
printf '%s\n' "$i1" | grep -qF 'FAIL IMPORT-001: src/cli/deploy.ts:3:' \
  || { echo "FAIL V2.93: IMPORT-001 did not report the call at import with file:line: $i1"; failures=1; }
i2="$(import_effect_check "$ok" src/cli/deploy.ts)"
printf '%s\n' "$i2" | grep -q '^FAIL IMPORT-001' && { echo "FAIL V2.93: IMPORT-001 reports the guarded twin: $i2"; failures=1; }

# F-4 (M-115): a claim that the prompt ran through a direct CLI call (violation); the twin cites the session.
printf '%s\n' '# Report' 'Se ejecutó el prompt con la CLI directamente: `node dist/cli.js run`.' > "$bad/docs/claim.md"
printf '%s\n' '# Report' 'The prompt ran in session ses_9f2 through `opencode run`; the transcript is attached.' > "$ok/docs/claim.md"
x1="$(exec_claim_check "$bad" docs/claim.md)"
printf '%s\n' "$x1" | grep -qF 'NOT VERIFIED EXEC-001: docs/claim.md:2: an agent or prompt execution is claimed' \
  || { echo "FAIL V2.93: EXEC-001 did not report the direct-call claim with file:line: $x1"; failures=1; }
x2="$(exec_claim_check "$ok" docs/claim.md)"
[ -z "$x2" ] || { echo "FAIL V2.93: EXEC-001 reports the claim that cites the session: $x2"; failures=1; }

# F-5 (M-118, ERR-002): one code emitted from three sites, named by one test line (violation); three test lines (twin).
printf '%s\n' 'export const check = (m: string, c: string) => {' '  if (m !== c) throw new Error("RELEASE_INVALID: metadata mismatch");' \
  '  if (!m) throw new Error("RELEASE_INVALID: metadata missing");' '  if (!c) throw new Error("RELEASE_INVALID: ref missing");' '};' > "$bad/src/etl.ts"
cp "$bad/src/etl.ts" "$ok/src/etl.ts"
printf '%s\n' '# Contract' '| Code | Meaning |' '|---|---|' '| `RELEASE_INVALID` | exit 1 when the release record is invalid |' \
  > "$bad/docs/contract.md"
cp "$bad/docs/contract.md" "$ok/docs/contract.md"
printf '%s\n' 'import { check } from "../src/etl";' 'test("RELEASE_INVALID on mismatch", () => { expect(() => check("a", "b")).toThrow("RELEASE_INVALID"); });' \
  > "$bad/tests/etl.test.ts"
printf '%s\n' 'import { check } from "../src/etl";' 'test("RELEASE_INVALID on mismatch", () => { expect(() => check("a", "b")).toThrow("RELEASE_INVALID"); });' \
  'test("RELEASE_INVALID on empty metadata", () => { expect(() => check("", "b")).toThrow("RELEASE_INVALID"); });' \
  'test("RELEASE_INVALID on missing ref", () => { expect(() => check("a", "")).toThrow("RELEASE_INVALID"); });' \
  > "$ok/tests/etl.test.ts"
e1="$(error_outcome_check "$bad" src/etl.ts -- tests/etl.test.ts -- docs/contract.md)"
printf '%s\n' "$e1" | grep -qF 'NOT VERIFIED ERR-002: src/etl.ts:2: error code RELEASE_INVALID is emitted from 3 sites' \
  || { echo "FAIL V2.93: ERR-002 did not hold the three sites with one test as NOT VERIFIED: $e1"; failures=1; }
e2="$(error_outcome_check "$ok" src/etl.ts -- tests/etl.test.ts -- docs/contract.md)"
printf '%s\n' "$e2" | grep -q 'ERR-002: src/etl.ts:2: error code RELEASE_INVALID is emitted' \
  && { echo "FAIL V2.93: ERR-002 holds the twin with one test per site: $e2"; failures=1; }

# F-6 (M-118, ENTRY-001): exit codes 0, 1, and 2; the test asserts only 0 (violation); the twin asserts all three.
printf '%s\n' 'const code = process.argv[2];' 'if (code === "bad") process.exit(1);' 'if (code === "usage") process.exit(2);' \
  'process.exit(0);' > "$bad/src/cli/run.ts"
cp "$bad/src/cli/run.ts" "$ok/src/cli/run.ts"
printf '%s\n' 'import { spawnSync } from "node:child_process";' 'import { test, expect } from "vitest";' \
  'test("run.ts exits 0 on success", () => {' '  const r = spawnSync("node", ["src/cli/run.ts", "ok"]);' \
  '  expect(r.status).toBe(0);' '});' > "$bad/tests/run.test.ts"
printf '%s\n' 'import { spawnSync } from "node:child_process";' 'import { test, expect } from "vitest";' \
  'test("run.ts exits 0 on success", () => {' '  expect(spawnSync("node", ["src/cli/run.ts", "ok"]).status).toBe(0);' '});' \
  'test("run.ts exits 1 on bad input", () => {' '  expect(spawnSync("node", ["src/cli/run.ts", "bad"]).status).toBe(1);' '});' \
  'test("run.ts exits 2 on usage", () => {' '  expect(spawnSync("node", ["src/cli/run.ts", "usage"]).status).toBe(2);' '});' \
  > "$ok/tests/run.test.ts"
n1="$(entry_point_check "$bad" src/cli/run.ts -- tests/run.test.ts)"
printf '%s\n' "$n1" | grep -qF 'FAIL ENTRY-001: src/cli/run.ts:1: exit code 1 is set by the entry point and no test' \
  || { echo "FAIL V2.93: ENTRY-001 did not report exit code 1 with no assertion: $n1"; failures=1; }
printf '%s\n' "$n1" | grep -qF 'exit code 2 is set by the entry point' \
  || { echo "FAIL V2.93: ENTRY-001 did not report exit code 2 with no assertion: $n1"; failures=1; }
n2="$(entry_point_check "$ok" src/cli/run.ts -- tests/run.test.ts)"
[ -z "$n2" ] || { echo "FAIL V2.93: ENTRY-001 reports the test that asserts every code: $n2"; failures=1; }

# F-6b (M-118, ENTRY-001): an exit constant the file declares and returns through a function (violation: no test
# asserts 3); the twin asserts it by its name.
printf '%s\n' 'const EXIT_BAD = 3;' 'const main = (): number => EXIT_BAD;' 'if (import.meta.main) process.exit(main(process.argv.slice(2)));' \
  > "$bad/src/cli/exit.ts"
printf '%s\n' 'const EXIT_BAD = 3;' 'const main = (): number => EXIT_BAD;' 'if (import.meta.main) process.exit(main(process.argv.slice(2)));' \
  > "$ok/src/cli/exit.ts"
printf '%s\n' 'import { test } from "node:test";' 'import { spawnSync } from "node:child_process";' \
  'test("exit.ts exits with the status of its run", () => {' '  spawnSync("node", ["src/cli/exit.ts"]);' '});' > "$bad/tests/exit.test.ts"
printf '%s\n' 'import { test } from "node:test";' 'import { spawnSync } from "node:child_process";' 'import assert from "node:assert/strict";' \
  'test("exit.ts exits with the constant it returns", () => {' '  assert.equal(spawnSync("node", ["src/cli/exit.ts"]).status, EXIT_BAD);' '});' \
  'const EXIT_BAD = 3;' > "$ok/tests/exit.test.ts"
x1="$(entry_point_check "$bad" src/cli/exit.ts -- tests/exit.test.ts)"
printf '%s\n' "$x1" | grep -qF 'FAIL ENTRY-001: src/cli/exit.ts:1: exit code 3 is set by the entry point and no test' \
  || { echo "FAIL V2.93: ENTRY-001 did not report the constant exit code no test asserts: $x1"; failures=1; }
x2="$(entry_point_check "$ok" src/cli/exit.ts -- tests/exit.test.ts)"
[ -z "$x2" ] || { echo "FAIL V2.93: ENTRY-001 reports the test that asserts the constant by name: $x2"; failures=1; }

# F-7 (M-107): a Spanish row that claims one responsibility for a listed unit (violation); the twin lists the responsibilities.
printf '%s\n' 'const args = process.argv.slice(2);' 'function takeValue(name: string) { return args[args.indexOf(name) + 1]; }' \
  'async function run(manifest: string) {' '  const data = JSON.parse(manifest);' '  console.log("ok");' '  return 0;' '}' \
  'run(takeValue("--manifest")).then((code) => { process.exitCode = code; });' > "$bad/src/cli/deploy.ts"
cp "$bad/src/cli/deploy.ts" "$ok/src/cli/deploy.ts"
printf '%s\n' '# Decision record' '| Unit | Responsibility |' '|---|---|' '| src/cli/deploy.ts | responsabilidad única: despliegue |' > "$bad/docs/decisions/deploy.md"
printf '%s\n' '# Decision record' '| Unit | Responsibility |' '|---|---|' '| src/cli/deploy.ts | parseo, orquestación, salida y códigos de salida |' > "$ok/docs/decisions/deploy.md"
s1="$(srp_claim_check "$bad" docs/decisions/deploy.md src/cli/deploy.ts)"
printf '%s\n' "$s1" | grep -qF 'FAIL DEC-001: docs/decisions/deploy.md:4: src/cli/deploy.ts is claimed to have one responsibility' \
  || { echo "FAIL V2.93: the claim check did not contradict the Spanish single-responsibility row: $s1"; failures=1; }
s2="$(srp_claim_check "$ok" docs/decisions/deploy.md src/cli/deploy.ts)"
[ -z "$s2" ] || { echo "FAIL V2.93: the claim check contradicts the row that lists its responsibilities: $s2"; failures=1; }

# F-8 (M-109): a count of Spanish files with no enumerated list (violation); the twin cites its list.
printf '%s\n' 'a.ts' 'b.ts' 'c.ts' 'd.ts' 'e.ts' 'f.ts' 'g.ts' > "$ok/files.txt"
printf '%s\n' '# Informe' 'Revisé 7 ficheros del cambio.' > "$bad/report.md"
printf '%s\n' '# Informe' 'Revisé 7 ficheros listados en `files.txt`, según el comando `git diff --name-only`.' > "$ok/report.md"
v1="$(evidence_claim_check "$bad" report.md)"
printf '%s\n' "$v1" | grep -qF 'NOT VERIFIED EVIDENCE-001: report.md:2: the count 7 cites no enumerated file' \
  || { echo "FAIL V2.93: EVIDENCE-001 did not report the Spanish count with no list: $v1"; failures=1; }
v2="$(evidence_claim_check "$ok" report.md)"
[ -z "$v2" ] || { echo "FAIL V2.93: EVIDENCE-001 reports the count that cites its list: $v2"; failures=1; }

echo "V2.93 behavioral fixtures: $fx (removed on exit)"
[ "$failures" -eq 0 ] && echo "V2.93 PASS" || echo "V2.93 FAIL"
[ "$failures" -eq 0 ]
```

## V2.94 Regression — Prose Verdicts, Wall-Clock Tests, Runtime Pin, Approval Wording, and Agent Behavior Claims

The second external audit of a delivery project found that the system had the rules and still let five defects
pass: a PASS stated in a summary line, outside the verdict matrix, while an item stayed open (F-2); a flaky test
whose timing came from a real timer passed as an option and from a wall-clock assertion, with no literal
`setTimeout` for `TEST-003` to read (F-1); gates that ran on a Node major other than the pinned one, a difference
`NODE-001` compared between files but never against the active runtime (F-3); a teardown approval worded without
a turn and with a verb the detector did not list (F-10); and the behavior of an agent backed by direct commands,
with a verb `EXEC-001` did not read (F-4). No new rule is added. Each detector now matches the wording of the rule
it already implements (M-76, M-80, M-92, M-111, M-112, M-115).

- M-80 (REPORT-001): a PASS verdict stated in prose is checked like a matrix row, and no open item may remain while it stands.
- M-76 (TEST-003): a wall-clock read and a real timer passed as an option are a dependency on time, as a literal timer is.
- M-112 and task-to-code step 11 (NODE-001): the active runtime is compared with the pinned major; a mismatch is `NOT VERIFIED`.
- M-92 and M-111 (APPROVAL-001): the approval words include authorization and consent, so a teardown approval worded that way is checked.
- M-115 (EXEC-001): the claim words include the behavior of an agent, and direct commands used as its evidence are a direct call.

The text checks require the changed wording on the surfaces that carry it, the registry and regression rows, and
the sweep wiring. The behavioral part builds defective fixtures and their compliant twins in a temporary directory
outside the repository, verifies each defect is reported with `file:line`, verifies each twin is clean, and removes
the directory.

Limits, stated by the rules themselves: `REPORT-001` reads lines of prose lexically; a PASS written in a language or
with a word the detector does not list is `NOT VERIFIED` for the reviewer to decide. `TEST-003` reads the option
names listed in its pattern; a timer passed under another name is the reviewer's to find. `NODE-001` compares the
major of the `node` on the path with the pinned one; it cannot tell which runtime produced an earlier run, which the
report must cite. `EXEC-001` cannot tell whether an agent actually ran, only whether the report proves it.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="workflows/output-compliance.md"
vs="workflows/system-validation.md"
rmx="references/system-workflow-regression-matrix.md"
mr="references/mandatory-rules.md"
ag="AGENTS.md"
sa="workflows/system-audit.md"

need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V2.94: $1 does not carry $3"; failures=1; }
}

need "$oc" 'a PASS verdict in prose carries an open item' "the M-80 prose PASS check"
need "$oc" 'a wall-clock read in a test with no controlled clock' "the M-76 wall-clock check"
need "$oc" 'the gates ran on Node' "the M-112 runtime comparison"
# M-92: each keyword is on the APPROVAL-001 regex line ("weak = (lw ~ /.../)"), not anywhere in the file,
# where prose such as "permission" would satisfy it. The order of the keywords in the regex does not matter.
m92_regex_ok() {
  for kw in autoriz authoriz permis consent; do
    printf '%s\n' "$1" | grep -q "$kw" || return 1
  done
}
m92_weak=$(awk '/^### APPROVAL-001/{on=1; next} on && /^### /{exit} on && /weak = \(lw ~/' "$root/$oc")
if [ -z "$m92_weak" ]; then echo "FAIL V2.94: APPROVAL-001 has no 'weak = (lw ~' keyword line"; failures=1
elif ! m92_regex_ok "$m92_weak"; then echo "FAIL V2.94: $oc does not carry the M-92 approval keywords"; failures=1; fi
# Negative control: the same check on a copy of the line without one keyword must fail.
m92_mutant=$(printf '%s\n' "$m92_weak" | sed 's/|consent//')
if [ "$m92_mutant" = "$m92_weak" ]; then echo "FAIL V2.94: the keyword mutation did not apply"; failures=1
elif m92_regex_ok "$m92_mutant"; then echo "FAIL V2.94: the keyword check passed a line without consent"; failures=1; fi
need "$oc" 'the behavior of an agent' "the M-115 behavior wording"
need "$sa" '**Open decisions**' "the open-decisions reporting rule (a dismissed question stays OPEN)"
need "$sa" 'never decided by default' "the no-default rule for policy decisions"
need "$oc" 'elapsed-time assertion built on them' "the TEST-003 limit wording"

for r in R-185 R-186 R-187 R-188 R-189 R-190; do
  grep -q "^| $r |" "$root/$rmx" || { echo "FAIL V2.94: no $r row in the regression matrix"; failures=1; }
done
grep -q '^- V2.94 ' "$root/$vs" || { echo "FAIL V2.94: V2.94 is not in the validation index"; failures=1; }
grep -q '^## V2.94 ' "$root/$vs" || { echo "FAIL V2.94: V2.94 has no section"; failures=1; }
# REPORT-001 reads a delivered report, not the project: the system audit runs it in its Phase 5.
grep -qF 'REPORT-001' "$root/workflows/system-audit.md" || { echo "FAIL V2.94: the system audit does not run REPORT-001 before delivery"; failures=1; }
grep -qF 'timer_hold_check . $tests' "$root/$oc" || { echo "FAIL V2.94: the sweep does not run TEST-003"; failures=1; }
grep -qF 'node_drift_check .' "$root/$oc" || { echo "FAIL V2.94: the sweep does not run NODE-001"; failures=1; }

# Behavioral part: the detectors load from their sections and run on fixtures.
for cmd in awk grep sed tr cut sort mktemp sh; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.94: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    index($0, "### " h " ") == 1 { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }
  ' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v294.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
{
  extract_sec "REPORT-001"
  extract_sec "TEST-003"
  extract_sec "PRECOND-001"
  extract_sec "CI-001, NODE-001, DEP-RANGE-001"
  extract_sec "APPROVAL-001"
  extract_sec "EXEC-001"
} > "$fx/detectors.sh"
. "$fx/detectors.sh" || { echo "FAIL V2.94: the detector blocks do not load"; exit 1; }
for fn in report_matrix_check timer_hold_check node_drift_check approval_citation_check exec_claim_check; do
  grep -q "^$fn() {" "$fx/detectors.sh" || { echo "FAIL V2.94: $fn is not loaded from its section"; failures=1; }
done

bad="$fx/bad"; ok="$fx/ok"
mkdir -p "$bad/docs" "$ok/docs" "$bad/tests" "$ok/tests" "$fx/node24" "$fx/node22"
printf '%s\n' '22' > "$bad/.nvmrc"; printf '%s\n' '22' > "$ok/.nvmrc"
printf '%s\n' '#!/bin/sh' 'echo 24' > "$fx/node24/node"; printf '%s\n' '#!/bin/sh' 'echo 22' > "$fx/node22/node"
chmod +x "$fx/node24/node" "$fx/node22/node"

# F-2 (M-80): a PASS stated in a summary line while a matrix row stays NOT VERIFIED (violation); the twin has no open row.
printf '%s\n' '# Informe' '| Dimension | Status | Reason |' '|---|---|---|' '| Testing | NOT VERIFIED | `npm test` pending on the flake |' '' 'Pipeline green: PASS' > "$bad/docs/rep.md"
printf '%s\n' '# Informe' '| Dimension | Status | Reason |' '|---|---|---|' '| Testing | PASS | `npm test` exit 0 |' '' 'Pipeline green: PASS, `npm test` exit 0' > "$ok/docs/rep.md"
r1="$(report_matrix_check "$bad" docs/rep.md)"
printf '%s\n' "$r1" | grep -qF 'FAIL REPORT-001: docs/rep.md: PASS verdict(s) in prose at lines 6' \
  || { echo "FAIL V2.94: REPORT-001 did not report the prose PASS with an open row: $r1"; failures=1; }
r2="$(report_matrix_check "$ok" docs/rep.md)"
[ -z "$r2" ] || { echo "FAIL V2.94: REPORT-001 reports the prose PASS with no open item: $r2"; failures=1; }

# F-1 (M-76): a wall-clock read and a real timer passed as an option, with no literal setTimeout (violation); the twin uses fake timers.
printf '%s\n' 'test("bounded", () => { const t0 = Date.now(); run({ timeoutMs: 60 }); expect(Date.now() - t0).toBeLessThan(300); });' > "$bad/tests/a.test.ts"
printf '%s\n' 'import { vi } from "vitest"; vi.useFakeTimers();' 'test("bounded", () => { const t0 = Date.now(); run({ timeoutMs: 60 }); });' > "$ok/tests/a.test.ts"
t1="$(timer_hold_check "$bad" tests/a.test.ts)"
printf '%s\n' "$t1" | grep -qF 'FAIL TEST-003: tests/a.test.ts:1: a wall-clock read in a test' \
  || { echo "FAIL V2.94: TEST-003 did not report the wall-clock read with file:line: $t1"; failures=1; }
printf '%s\n' "$t1" | grep -qF 'a real timer passed as an option' \
  || { echo "FAIL V2.94: TEST-003 did not report the timer passed as an option: $t1"; failures=1; }
t2="$(timer_hold_check "$ok" tests/a.test.ts)"
[ -z "$t2" ] || { echo "FAIL V2.94: TEST-003 reports the controlled-clock twin: $t2"; failures=1; }

# F-3 (M-80, task-to-code step 11): the gates ran on Node 24 and the project pins 22 (violation); the twin runs on 22.
n1="$(PATH="$fx/node24:$PATH" node_drift_check "$bad")"
printf '%s\n' "$n1" | grep -qF 'NOT VERIFIED NODE-001: the gates ran on Node 24 and the project pins Node 22' \
  || { echo "FAIL V2.94: NODE-001 did not hold the runtime that differs from the pin: $n1"; failures=1; }
n2="$(PATH="$fx/node22:$PATH" node_drift_check "$ok")"
printf '%s\n' "$n2" | grep -q 'NOT VERIFIED NODE-001: the gates ran' && { echo "FAIL V2.94: NODE-001 holds the twin that runs on the pin: $n2"; failures=1; }
printf '%s\n' "$n2" | grep -qF 'PASS NODE-001: one Node major declared' || { echo "FAIL V2.94: NODE-001 did not pass the twin: $n2"; failures=1; }

# F-10 (M-92): a teardown approval worded as authorized with no turn (violation); the twin cites the turn.
printf '%s\n' '# Teardown' 'Autorizado por el usuario: "resetea demo-backend".' > "$bad/docs/cp.md"
printf '%s\n' '# Teardown' 'Autorizado por el usuario en el turno 3: "resetea demo-backend".' > "$ok/docs/cp.md"
a1="$(approval_citation_check "$bad" docs/cp.md)"
printf '%s\n' "$a1" | grep -qF 'NOT VERIFIED APPROVAL-001: docs/cp.md:2: an approval is claimed' \
  || { echo "FAIL V2.94: APPROVAL-001 did not hold the authorization with no turn: $a1"; failures=1; }
a2="$(approval_citation_check "$ok" docs/cp.md)"
[ -z "$a2" ] || { echo "FAIL V2.94: APPROVAL-001 holds the authorization that cites its turn: $a2"; failures=1; }

# F-4 (M-115): the behavior of an agent backed by direct commands (violation); the twin cites the session.
printf '%s\n' '# Informe' 'La conducta del agente (paso 2 de la guía) se respalda con comandos directos: `node dist/cli.js`.' > "$bad/docs/r.md"
printf '%s\n' '# Informe' 'La conducta del agente se verificó en la sesión ses_9f2 con opencode run.' > "$ok/docs/r.md"
x1="$(exec_claim_check "$bad" docs/r.md)"
printf '%s\n' "$x1" | grep -qF 'NOT VERIFIED EXEC-001: docs/r.md:2: an agent or prompt execution is claimed' \
  || { echo "FAIL V2.94: EXEC-001 did not hold the behavior claim backed by direct commands: $x1"; failures=1; }
x2="$(exec_claim_check "$ok" docs/r.md)"
[ -z "$x2" ] || { echo "FAIL V2.94: EXEC-001 reports the behavior claim that cites the session: $x2"; failures=1; }

echo "V2.94 behavioral fixtures: $fx (removed on exit)"
[ "$failures" -eq 0 ] && echo "V2.94 PASS" || echo "V2.94 FAIL"
[ "$failures" -eq 0 ]
```

## V2.95 Regression — Scheme Checks That Pass Silently, Change-Set Wiring, zsh, and Report Output

A later external audit of a payments project found that the system had the rules and still let four defects
reach the report: a credential endpoint whose scheme check named `http:` in a `new URL` allowlist, which
`url_scheme_check` skipped because the file mentioned `protocol` (F1); a `startsWith("http://")` comparison that
`safe_cleartext_check` skipped as a scheme check (F1); a generic `throw new Error` in a project with a typed error
class that the gate never ran, because only the whole-project sweep ran the detector (F2); and unexecuted reviews
written as `NOT VERIFIED` in a matrix that was delivered without `REPORT-001` output (process). The sweep also ran
under zsh, where its unquoted detector lists are not split, so ERR-001 checked nothing while reporting nothing. The
fixes are: a scheme check that names `http:` or `http://` is `NOT VERIFIED`, never silent (M-55, `SAFE-002`); the
commit gate runs the sweep over the change set (`project_safety_sweep <list>`, `workflows/commit.md` Phase 2); the
sweep refuses to report under zsh (M-75); and the delivered report carries the `REPORT-001` output (M-80).

No new rule is added by this section. The behavioral part builds defective fixtures and their compliant twins in a
temporary directory outside the repository, runs the detectors extracted from `workflows/output-compliance.md`, and
removes the directory.

Limits: the scheme detector is lexical. It cannot decide whether a `http:` comparison admits a non-local host, so it
reports `NOT VERIFIED` for the reviewer, which blocks delivery until the reviewer confirms the local host is exact.
The change-set sweep classifies a pre-existing violation in a changed file as a finding only when the reviewer compares
it with the base revision. Whether a pre-existing violation in a changed unit blocks the task is an open policy
question and is not decided here.

```sh
root="$(cd "${1:-.}" && pwd)"
oc="workflows/output-compliance.md"
cm="workflows/commit.md"
rmx="references/system-workflow-regression-matrix.md"
vs="workflows/system-validation.md"
failures=0

grep -qF 'project_safety_sweep <that-file>' "$root/$cm" || { echo "FAIL V2.95: the commit gate does not name the change-set sweep"; failures=1; }
grep -qF 'ZSH_VERSION' "$root/$oc" || { echo "FAIL V2.95: the sweep has no zsh guard"; failures=1; }
grep -qF 'carries the output of this check over its own matrix' "$root/$oc" || { echo "FAIL V2.95: REPORT-001 does not require its output in the report"; failures=1; }
grep -q '^- V2.95 ' "$root/$vs" || { echo "FAIL V2.95: V2.95 is not in the validation index"; failures=1; }
grep -q '^| R-191 |' "$root/$rmx" || { echo "FAIL V2.95: no R-191 row in the regression matrix"; failures=1; }

command -v awk >/dev/null 2>&1 && command -v git >/dev/null 2>&1 || { echo "NOT VERIFIED V2.95: awk or git is not available, the behavioral fixtures were not run"; exit 2; }

fx="$(mktemp -d "${TMPDIR:-/tmp}/v295-XXXXXX")"
trap 'rm -rf "$fx"' EXIT
awk '/^```sh$/{on=1; n++; f=fx "/blk" n ".sh"; next} /^```$/{ if(on){close(f)}; on=0} on{print > f}' fx="$fx" "$root/$oc"
: > "$fx/detectors.sh"
for b in "$fx"/blk*.sh; do sh -n "$b" 2>/dev/null && cat "$b" >> "$fx/detectors.sh"; done
. "$fx/detectors.sh" || { echo "FAIL V2.95: the detector blocks do not load"; rm -rf "$fx"; exit 1; }

# Defect 1 (F1): a protocol allowlist naming http: must not be silent.
mkdir -p "$fx/d/src/config"
printf '%s\n' 'export const p = (raw: string): URL => {' '  const u = new URL(raw);' '  if (u.protocol !== "https:" && u.protocol !== "http:") throw new Error("x");' '  return u;' '};' > "$fx/d/src/config/allow.ts"
# Defect 2 (F1): a startsWith comparison that accepts the bare http:// scheme must not be silent.
printf '%s\n' 'export const c = (raw: string): string => raw.startsWith("http://") ? raw : raw;' > "$fx/d/src/config/starts.ts"
# Defect 3 (F1 case glob): a case pattern that matches http://localhost:* is a FAIL.
mkdir -p "$fx/d/.github/workflows"
printf '%s\n' 'case "$U" in' '  http://localhost:*) echo ok ;;' 'esac' > "$fx/d/.github/workflows/promote.yml"
# Defect 4 (F2): a generic Error in a project with a typed error class.
mkdir -p "$fx/d/src/payments"
printf '%s\n' 'export class PaymentError extends Error {}' > "$fx/d/src/payments/errors.ts"
printf '%s\n' 'export const pay = (): void => { throw new Error("no"); };' > "$fx/d/src/payments/pay.ts"
# Compliant twin: https only, typed error.
printf '%s\n' 'export const p = (raw: string): URL => { const u = new URL(raw); if (u.protocol !== "https:") throw new PaymentError("x"); return u; };' > "$fx/d/src/config/ok.ts"
# Defect 5 (process): a NOT VERIFIED reason that is an unexecuted review, and a matrix with no output.
printf '%s\n' '| Dimension | Status | Reason |' '|---|---|---|' '| 1. Architecture | NOT VERIFIED | Los detectores LAYER/TYPE no se ejecutaron |' > "$fx/report.md"

cd "$fx/d" || exit 1
a1="$(url_scheme_check . src/config/allow.ts)"
printf '%s\n' "$a1" | grep -qF 'NOT VERIFIED SAFE-002: src/config/allow.ts:3:' || { echo "FAIL V2.95: url_scheme_check is silent on the http: allowlist: $a1"; failures=1; }
a2="$(url_scheme_check . src/config/ok.ts)"
printf '%s\n' "$a2" | grep -q 'SAFE-002' && { echo "FAIL V2.95: url_scheme_check reports the https-only twin: $a2"; failures=1; }
s1="$(safe_cleartext_check . src/config/starts.ts)"
printf '%s\n' "$s1" | grep -qF 'NOT VERIFIED SAFE-002: src/config/starts.ts:1:' || { echo "FAIL V2.95: safe_cleartext_check is silent on startsWith(http://): $s1"; failures=1; }
s2="$(safe_cleartext_check . .github/workflows/promote.yml)"
printf '%s\n' "$s2" | grep -qF 'FAIL SAFE-002: .github/workflows/promote.yml:2:' || { echo "FAIL V2.95: the case glob is not reported with file:line: $s2"; failures=1; }
e1="$(error_model_check . src/payments/pay.ts)"
printf '%s\n' "$e1" | grep -qF 'FAIL ERR-001: src/payments/pay.ts:1:' || { echo "FAIL V2.95: ERR-001 did not report the generic Error: $e1"; failures=1; }
printf 'src/config/allow.ts\nsrc/config/starts.ts\n.github/workflows/promote.yml\nsrc/payments/pay.ts\n' > "$fx/changed.txt"
w="$(sh -c ". '$fx/detectors.sh' && project_safety_sweep '$fx/changed.txt'" 2>/dev/null)"
printf '%s\n' "$w" | grep -qF 'FAIL ERR-001: src/payments/pay.ts:1:' || { echo "FAIL V2.95: the change-set sweep does not run ERR-001: $w"; failures=1; }
cp "$fx/report.md" "$fx/d/report.md"
r="$(report_matrix_check . report.md)"
printf '%s\n' "$r" | grep -qF 'FAIL REPORT-001: report.md:3: NOT VERIFIED reason is an unexecuted review' || { echo "FAIL V2.95: REPORT-001 did not hold the unexecuted review: $r"; failures=1; }

cd "$root" && rm -rf "$fx"
echo "V2.95 behavioral fixtures: $fx (removed on exit)"
[ "$failures" -eq 0 ] && echo "V2.95 PASS" || echo "V2.95 FAIL"
```

## V2.96 Regression — Gate Claims, Declared Bounds, Lowercase Error Branches, Report Ranges, Counts, Decisions, and Generic Responsibility Claims

The third external audit of a delivery project found eight gaps that let defects pass with the rules already written.
The matrix grouped dimensions 8–14 in one row and called an incomplete review `PASS` in a prose conclusion (F-1, F-8);
a count of 118 packages was not read because `packages` was not a counted noun (F-2); a timeout declared with
`AbortSignal.timeout` was not a declared bound (F-3); the error branches named by lowercase kinds (`timeout`, `network`,
`unauthorized`, `unexpected_response`) were not read, because the error check reads upper-snake codes only (F-4); a
claim that a mismatch broke the pipeline was backed by a manual run, with no versioned test (F-5); a decision the user
made was worded without an approval verb (F-6); and a generic claim of one responsibility per unit, with a unit that
joined transport, encoding, decoding, and classification, was not contradicted, because those kinds were not listed
(F-8). The new rule is M-119; the other detectors read the wording of rules that already exist (M-54, M-76, M-80,
M-92, M-107, M-109, M-118).

- M-119 (CLAIM-001, `gate_claim_check`): a claim that a gate, pipeline, or contract was demonstrated to reject a violation
  cites a versioned test that injects it.
- M-54, M-76 (BOUND-001): a declared bound includes `AbortSignal.timeout(`, `AbortSignal.any(`, and a `setTimeout(` that aborts.
- M-118 (ERR-002): an error branch named by a lowercase discriminant (`kind`, `reason`, `errorKind`, `failure`) near an
  error word is read, and a test must name it.
- M-80 (REPORT-001): a range of dimensions is a grouped cell, and `Overall`, `global`, and `resultado` make a conclusion.
- M-109 (EVIDENCE-001): `packages`, `dependencies`, `endpoints`, `sites`, `jobs`, `steps`, `branches`, `checks`, `suites`,
  and their Spanish forms are counted sets.
- M-92, M-111 (APPROVAL-001): a decision verb with a user noun is an approval claim.
- M-107 (SRP-001, DEC-001): transport, encoding, decoding, and error classification are responsibility kinds, and a
  generic one-responsibility claim is contradicted while SRP-001 lists a unit.

The text checks require the canonical wording and the anchors on the surfaces that carry them, the registry and regression
rows, and the sweep wiring. The behavioral part builds a defective fixture and its compliant twin for each detector in a
temporary directory outside the repository, verifies each defect is reported with `file:line`, verifies each twin is
clean, and removes the directory.

Limits, stated by the rules themselves: every detector is lexical. `BOUND-001` reads the bound vocabulary and the presence of
a never-resolving construct in a test that imports the module; it cannot tell that the construct is the one that holds the
dependency, which the reviewer confirms. `ERR-002` reads lowercase discriminants next to an error word in a window of
300 characters, so a branch with no error word nearby is the reviewer's to find. `gate_claim_check` reads the claim within
two lines and a cited test path; it does not open that path, so it cannot tell that the file exists, is tracked, or really injects the violation. The reviewer confirms all three.
`REPORT-001` reads the words of its rules, and a matrix that uses other words for the same defect is `NOT VERIFIED`.
`EVIDENCE-001` compares a count with the non-empty lines of the cited file, and a mismatch stays `NOT VERIFIED`. `SRP-001`
counts kinds by pattern, so a responsibility that no pattern names is the reviewer's to find. Whether a report ran these
checks at all is a property of the agent's flow, not of the detectors: the sweep runs them only when the procedure is
executed.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="workflows/output-compliance.md"
vs="workflows/system-validation.md"
rmx="references/system-workflow-regression-matrix.md"
mr="references/mandatory-rules.md"
apc="references/audit-pass-criteria.md"
ag="AGENTS.md"
sa="workflows/system-audit.md"

need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V2.96: $1 does not carry $3"; failures=1; }
}

need "$ag" 'versioned test in the repository that injects that violation' "the M-119 canonical wording"
need "$apc" 'injects that violation' "the M-119 Dimension 7 anchor"
need "$oc" 'a claim that a gate, pipeline, or contract was demonstrated' "the M-119 detector wording"
need "$oc" 'a generic one-responsibility claim' "the M-107 generic-claim wording"
need "$oc" 'lowercase discriminant' "the M-118 lowercase error-branch wording"
need "$oc" 'AbortSignal.timeout' "the M-54 bound vocabulary"
need "$sa" 'gate_claim_check' "the system audit mapping row for M-119"

grep -q '^| M-119 |' "$root/$mr" || { echo "FAIL V2.96: no M-119 row in the registry"; failures=1; }
grep -q '^| R-192 |' "$root/$rmx" || { echo "FAIL V2.96: no R-192 row in the regression matrix"; failures=1; }
grep -qF '| `CLAIM-001` |' "$root/$oc" || { echo "FAIL V2.96: the coverage table has no CLAIM-001 row"; failures=1; }
grep -qF 'gate_claim_check . $mds' "$root/$oc" || { echo "FAIL V2.96: the sweep does not run gate_claim_check"; failures=1; }
grep -qF 'error_outcome_check' "$root/$oc" || { echo "FAIL V2.96: error_outcome_check is not defined"; failures=1; }
grep -q '^- V2.96 ' "$root/$vs" || { echo "FAIL V2.96: V2.96 is not in the validation index"; failures=1; }
grep -q '^## V2.96 ' "$root/$vs" || { echo "FAIL V2.96: V2.96 has no section"; failures=1; }

# Behavioral part: the detectors load from their sections and run on fixtures.
for cmd in awk grep sed tr cut sort mktemp sh perl; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V2.96: $cmd is not available, the behavioral fixtures were not run"; exit 2; }
done

extract_sec() {
  awk -v h="$1" '
    index($0, "### " h " ") == 1 { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }
  ' "$root/$oc"
}

fx="$(mktemp -d "${TMPDIR:-/tmp}/v296.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
{
  extract_sec "BOUND-001"
  extract_sec "REPORT-001"
  extract_sec "EVIDENCE-001"
  extract_sec "APPROVAL-001"
  extract_sec "SRP-001"
  extract_sec "ERR-002"
  extract_sec "CLAIM-001"
} > "$fx/detectors.sh"
. "$fx/detectors.sh" || { echo "FAIL V2.96: the detector blocks do not load"; exit 1; }
for fn in bound_test_check report_matrix_check evidence_claim_check approval_citation_check srp_claim_check error_outcome_check gate_claim_check; do
  grep -q "^$fn() {" "$fx/detectors.sh" || { echo "FAIL V2.96: $fn is not loaded from its section"; failures=1; }
done

bad="$fx/bad"; ok="$fx/ok"
mkdir -p "$bad/src" "$ok/src" "$bad/tests" "$ok/tests" "$bad/docs/decisions" "$ok/docs/decisions" "$bad/docs" "$ok/docs"
printf '%s\n' 'a' 'b' 'c' > "$bad/list.txt"; cp "$bad/list.txt" "$ok/list.txt"

# F-3 (M-54, M-76): AbortSignal.timeout declares a bound; the test imports the module and never holds the dependency (violation); the twin holds it.
printf '%s\n' 'export const fetchOrders = async () => fetch("/o", { signal: AbortSignal.timeout(5000) });' > "$bad/src/client.ts"
printf '%s\n' 'export const fetchOrders = async () => fetch("/o", { signal: AbortSignal.timeout(5000) });' > "$ok/src/client.ts"
printf '%s\n' 'import { fetchOrders } from "./client";' 'test("bounded", async () => { await fetchOrders(); });' > "$bad/tests/client.test.ts"
printf '%s\n' 'import { fetchOrders } from "./client";' 'test("bounded", async () => { new Promise(() => {}); await fetchOrders(); });' > "$ok/tests/client.test.ts"
b1="$(bound_test_check "$bad" src/client.ts -- tests/client.test.ts)"
printf '%s\n' "$b1" | grep -qF 'FAIL BOUND-001: src/client.ts:1: no test that imports client holds the dependency' \
  || { echo "FAIL V2.96: BOUND-001 did not hold the AbortSignal.timeout bound with no held dependency: $b1"; failures=1; }
b2="$(bound_test_check "$ok" src/client.ts -- tests/client.test.ts)"
[ -z "$b2" ] || { echo "FAIL V2.96: BOUND-001 reports the twin that holds the dependency: $b2"; failures=1; }

# F-1 and F-8 (M-80): a range of dimensions and an Overall PASS over an open row (violation); the twin has fourteen rows and no open item.
{
  echo '# Informe'
  echo '| Dimensión | Estado | Motivo / evidencia |'
  echo '|---|---|---|'
  printf '%s\n' '| 1 | PASS | `tests/contract` ok |'
  printf '%s\n' '| 2 | NOT VERIFIED | `tool missing` |'
  printf '%s\n' '| 8–14 | N/A | `none` |'
  echo ''
  echo 'Overall: PASS'
} > "$bad/docs/rep.md"
{
  echo '# Informe'
  echo '| Dimensión | Estado | Motivo / evidencia |'
  echo '|---|---|---|'
  for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14; do printf '| %s | PASS | `ok` exit 0 |\n' "$i"; done
  echo ''
  echo 'Overall: PASS, `ok`'
} > "$ok/docs/rep.md"
r1="$(report_matrix_check "$bad" docs/rep.md)"
printf '%s\n' "$r1" | grep -qF 'grouped dimension "8–14" gets one verdict' \
  || { echo "FAIL V2.96: REPORT-001 did not hold the range of dimensions as a grouped cell: $r1"; failures=1; }
printf '%s\n' "$r1" | grep -qF 'claim a closure or a PASS verdict while' \
  || { echo "FAIL V2.96: REPORT-001 did not hold the Overall PASS over an open row: $r1"; failures=1; }
r2="$(report_matrix_check "$ok" docs/rep.md)"
[ -z "$r2" ] || { echo "FAIL V2.96: REPORT-001 reports the fourteen-row twin: $r2"; failures=1; }

# F-2 (M-109): a count of packages that the cited lockfile does not match (violation); the twin matches the cited list.
printf '%s\n' 'Se listan 4 packages en `list.txt`.' > "$bad/docs/count.md"
printf '%s\n' 'Se listan 3 packages en `list.txt`.' > "$ok/docs/count.md"
e1="$(evidence_claim_check "$bad" docs/count.md)"
printf '%s\n' "$e1" | grep -qF 'the count 4 does not match the 3 non-empty lines of list.txt' \
  || { echo "FAIL V2.96: EVIDENCE-001 did not hold the package count that the list does not match: $e1"; failures=1; }
e2="$(evidence_claim_check "$ok" docs/count.md)"
[ -z "$e2" ] || { echo "FAIL V2.96: EVIDENCE-001 reports the count that the list matches: $e2"; failures=1; }

# F-6 (M-92, M-111): a decision the user made with no quoted message (violation); the twin quotes it and cites its turn.
printf '%s\n' 'El usuario eligió la opción B para el paquete.' > "$bad/docs/ap.md"
printf '%s\n' 'El usuario eligió la opción B: "usa la opción B" en el turno 4.' > "$ok/docs/ap.md"
a1="$(approval_citation_check "$bad" docs/ap.md)"
printf '%s\n' "$a1" | grep -qF 'NOT VERIFIED APPROVAL-001: docs/ap.md:1: an approval is claimed' \
  || { echo "FAIL V2.96: APPROVAL-001 did not hold the decision of the user with no quote: $a1"; failures=1; }
a2="$(approval_citation_check "$ok" docs/ap.md)"
[ -z "$a2" ] || { echo "FAIL V2.96: APPROVAL-001 holds the decision that cites its quote and turn: $a2"; failures=1; }

# F-8 (M-107): a unit with transport, encoding, and classification, and a generic one-responsibility claim (violation); the twin has one kind.
printf '%s\n' 'export const fetchOrders = async (id) => {' '  const res = await fetch(`/orders/${encodeURIComponent(id)}`);' "  if (res.kind === 'x') return null;" '  return res;' '};' > "$bad/src/orders.ts"
printf '%s\n' 'export const fetchOrders = (id) => fetch(`/orders/${id}`);' > "$ok/src/orders.ts"
printf '%s\n' '# Decisión' 'Un motivo de cambio por unidad.' > "$bad/docs/decisions/d.md"
printf '%s\n' '# Decisión' 'Un motivo de cambio por unidad.' > "$ok/docs/decisions/d.md"
s1="$(srp_claim_check "$bad" docs/decisions/d.md src/orders.ts)"
printf '%s\n' "$s1" | grep -qF 'FAIL DEC-001: docs/decisions/d.md:2: a generic one-responsibility claim is contradicted by SRP-001' \
  || { echo "FAIL V2.96: DEC-001 did not contradict the generic claim of one responsibility: $s1"; failures=1; }
s2="$(srp_claim_check "$ok" docs/decisions/d.md src/orders.ts)"
[ -z "$s2" ] || { echo "FAIL V2.96: DEC-001 contradicts the claim for a unit with one kind: $s2"; failures=1; }

# F-4 (M-118): a lowercase error branch that no test names (violation); the twin's test names it.
printf '%s\n' 'export const fetchOrders = async () => {' "  return { ok: false, error: { kind: 'timeout' } };" '};' > "$bad/src/errors.ts"
printf '%s\n' 'export const fetchOrders = async () => {' "  return { ok: false, error: { kind: 'timeout' } };" '};' > "$ok/src/errors.ts"
printf '%s\n' 'import { fetchOrders } from "../src/errors";' 'test("fails", async () => { await fetchOrders(); });' > "$bad/tests/errors.test.ts"
printf '%s\n' 'import { fetchOrders } from "../src/errors";' "test(\"fails\", async () => { expect(await fetchOrders()).toEqual({ ok: false, error: { kind: 'timeout' } }); });" > "$ok/tests/errors.test.ts"
o1="$(error_outcome_check "$bad" src/errors.ts -- tests/errors.test.ts --)"
printf '%s\n' "$o1" | grep -qF "FAIL ERR-002: src/errors.ts:2: error branch 'timeout' is handled by the source and no test names it" \
  || { echo "FAIL V2.96: ERR-002 did not hold the lowercase error branch with no test: $o1"; failures=1; }
o2="$(error_outcome_check "$ok" src/errors.ts -- tests/errors.test.ts --)"
printf '%s\n' "$o2" | grep -q "error branch 'timeout'" && { echo "FAIL V2.96: ERR-002 holds the branch that a test names: $o2"; failures=1; }

# F-5 (M-119): a gate claim demonstrated by a manual run (violation); the twin cites the versioned test that injects it.
printf '%s\n' 'La prueba demostró que un mismatch rompe el pipeline; lo ejecuté a mano una vez.' > "$bad/docs/gate.md"
printf '%s\n' 'La prueba demostró que un mismatch rompe el pipeline en `tests/contract/mismatch.test.ts`.' > "$ok/docs/gate.md"
g1="$(gate_claim_check "$bad" docs/gate.md)"
printf '%s\n' "$g1" | grep -qF 'NOT VERIFIED CLAIM-001: docs/gate.md:1: a claim that a gate, pipeline, or contract was demonstrated cites no versioned test' \
  || { echo "FAIL V2.96: CLAIM-001 did not hold the gate claim backed by a manual run: $g1"; failures=1; }
g2="$(gate_claim_check "$ok" docs/gate.md)"
[ -z "$g2" ] || { echo "FAIL V2.96: CLAIM-001 holds the gate claim that cites its versioned test: $g2"; failures=1; }

echo "V2.96 behavioral fixtures: $fx (removed on exit)"
[ "$failures" -eq 0 ] && echo "V2.96 PASS" || echo "V2.96 FAIL"
[ "$failures" -eq 0 ]
```

## V2.97 Regression — Published Packages, Peer Dependencies, Verification Artifacts, and Workspace Roots

The first learnings of the project (`GF-04`, `shoplite-platform`) were four lessons that the repository did not
enforce: a published declaration that names a `.ts` path the package does not ship, a peer dependency that npm does not
install, a verification command that passes only where CI generated an artifact, and a workspace build root fixed to the
package directory. The rule is M-121; the four detectors are `PKG-DTS-001`, `PKG-PEER-001`, `VERIFY-GEN-001`, and
`WS-ROOT-001`. Each lesson is now a checked rule in `workflows/output-compliance.md`, so the learning store can move it
from `aprendido` to `enforced`.

The text checks require the canonical wording, the registry row, the regression row, the section heading, and the
coverage row, so that the procedure runs the detectors. The behavioral part builds a defective fixture and its compliant
twin for each detector in a temporary directory outside the repository, verifies each defect with `file:line`, verifies
each twin is `PASS`, and removes the directory.

The detectors are lexical. `PKG-DTS-001` reads the `.ts` specifier pattern and the two tsconfig options; a specifier built
at run time is not seen. `PKG-PEER-001` reads the `dependencies` and `peerDependencies` blocks of a manifest that opens them
on one line each. `VERIFY-GEN-001` compares the word `generate` in the `verify` script with the CI step, not the generator
actually run. `WS-ROOT-001` reads `next.config.*` for a literal `__dirname` or `process.cwd()` as the root; a root computed
by a function is the reviewer's to check.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="workflows/output-compliance.md"
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"

need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V2.97: $1 does not carry $3"; failures=1; }
}

need "$ag" 'published declaration names only files the package ships' "the M-121 canonical wording"
need "$mr" '| M-121 |' "the M-121 registry row"
need "$rmx" '| R-194 |' "the R-194 regression row"
need "$oc" 'PKG-DTS-001, PKG-PEER-001, VERIFY-GEN-001, WS-ROOT-001' "the M-121 section heading"
need "$oc" '| `PKG-DTS-001`, `PKG-PEER-001`, `VERIFY-GEN-001`, `WS-ROOT-001`' "the M-121 coverage row, so the procedure runs the detectors"

fx="$(mktemp -d "${TMPDIR:-/tmp}/v297.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
awk '/^```sh$/{on=1; n++; f=fx "/blk" n ".sh"; next} /^```$/{ if(on){close(f)}; on=0} on{print > f}' fx="$fx" "$root/$oc"
for b in "$fx"/blk*.sh; do
  grep -q 'pkg_dts_check\|pkg_peer_check\|verify_gen_check\|ws_root_check' "$b" && . "$b"
done

put() { mkdir -p "$(dirname "$1")"; cat > "$1"; }

# PKG-DTS-001: the defective fixture keeps a .ts specifier and the tsconfig option; the twin uses .js.
put "$fx/dts-bad/package.json" <<'EOF'
{ "name": "p", "exports": "./dist/index.js", "types": "./dist/index.d.ts" }
EOF
put "$fx/dts-bad/tsconfig.json" <<'EOF'
{ "compilerOptions": { "rewriteRelativeImportExtensions": true } }
EOF
put "$fx/dts-bad/src/index.ts" <<'EOF'
export * from "./currency.schema.ts";
EOF
put "$fx/dts-ok/package.json" <<'EOF'
{ "name": "p", "exports": "./dist/index.js", "types": "./dist/index.d.ts" }
EOF
put "$fx/dts-ok/tsconfig.json" <<'EOF'
{ "compilerOptions": { "module": "NodeNext" } }
EOF
put "$fx/dts-ok/src/index.ts" <<'EOF'
export * from "./currency.schema.js";
EOF
d1="$(pkg_dts_check "$fx/dts-bad")"
printf '%s\n' "$d1" | grep -q 'FINDING PKG-DTS-001:.*src/index.ts:1:' \
  || { echo "FAIL V2.97: PKG-DTS-001 did not report the .ts specifier with file:line: $d1"; failures=1; }
printf '%s\n' "$d1" | grep -q 'FINDING PKG-DTS-001:.*tsconfig.json:1:' \
  || { echo "FAIL V2.97: PKG-DTS-001 did not report rewriteRelativeImportExtensions: $d1"; failures=1; }
d2="$(pkg_dts_check "$fx/dts-ok")"
printf '%s\n' "$d2" | grep -q '^PASS PKG-DTS-001' || { echo "FAIL V2.97: PKG-DTS-001 twin is not PASS: $d2"; failures=1; }

# PKG-PEER-001: zod is a peer only in the defective fixture; the twin also declares it as a dependency.
put "$fx/peer-bad/package.json" <<'EOF'
{
  "name": "p",
  "exports": "./dist/index.js",
  "peerDependencies": {
    "zod": "^4.0.0"
  }
}
EOF
put "$fx/peer-ok/package.json" <<'EOF'
{
  "name": "p",
  "exports": "./dist/index.js",
  "dependencies": {
    "zod": "^4.0.0"
  },
  "peerDependencies": {
    "zod": "^4.0.0"
  }
}
EOF
p1="$(pkg_peer_check "$fx/peer-bad")"
printf '%s\n' "$p1" | grep -q 'FINDING PKG-PEER-001: .*package.json:5: zod is only a peer dependency' \
  || { echo "FAIL V2.97: PKG-PEER-001 did not report the peer-only dependency with file:line: $p1"; failures=1; }
p2="$(pkg_peer_check "$fx/peer-ok")"
printf '%s\n' "$p2" | grep -q '^PASS PKG-PEER-001' || { echo "FAIL V2.97: PKG-PEER-001 twin is not PASS: $p2"; failures=1; }

# VERIFY-GEN-001: CI generates the client; the defective verify script does not, the twin does.
put "$fx/ver-bad/.github/workflows/ci.yml" <<'EOF'
jobs:
  test:
    steps:
      - run: npx prisma generate
EOF
put "$fx/ver-bad/package.json" <<'EOF'
{
  "name": "p",
  "scripts": {
    "verify": "tsc --noEmit"
  }
}
EOF
put "$fx/ver-ok/.github/workflows/ci.yml" <<'EOF'
jobs:
  test:
    steps:
      - run: npx prisma generate
EOF
put "$fx/ver-ok/package.json" <<'EOF'
{
  "name": "p",
  "scripts": {
    "verify": "npx prisma generate && tsc --noEmit"
  }
}
EOF
v1="$(verify_gen_check "$fx/ver-bad")"
printf '%s\n' "$v1" | grep -q 'FINDING VERIFY-GEN-001: .*ci.yml:4:.*the verify script does not generate' \
  || { echo "FAIL V2.97: VERIFY-GEN-001 did not report the verify script with file:line: $v1"; failures=1; }
v2="$(verify_gen_check "$fx/ver-ok")"
printf '%s\n' "$v2" | grep -q '^PASS VERIFY-GEN-001' || { echo "FAIL V2.97: VERIFY-GEN-001 twin is not PASS: $v2"; failures=1; }

# WS-ROOT-001: a root fixed to __dirname in a workspace member; the twin derives it from a function.
put "$fx/ws-bad/package.json" <<'EOF'
{ "name": "root", "workspaces": ["apps/*"] }
EOF
put "$fx/ws-bad/apps/web/next.config.mjs" <<'EOF'
export default { turbopack: { root: __dirname } };
EOF
put "$fx/ws-ok/package.json" <<'EOF'
{ "name": "root", "workspaces": ["apps/*"] }
EOF
put "$fx/ws-ok/apps/web/next.config.mjs" <<'EOF'
export default { turbopack: { root: findWorkspaceRoot(__dirname) } };
EOF
w1="$(ws_root_check "$fx/ws-bad")"
printf '%s\n' "$w1" | grep -q 'FINDING WS-ROOT-001: .*apps/web/next.config.mjs:1:' \
  || { echo "FAIL V2.97: WS-ROOT-001 did not report the fixed build root with file:line: $w1"; failures=1; }
w2="$(ws_root_check "$fx/ws-ok")"
printf '%s\n' "$w2" | grep -q '^PASS WS-ROOT-001' || { echo "FAIL V2.97: WS-ROOT-001 twin is not PASS: $w2"; failures=1; }

rm -rf "$fx"
echo "V2.97 behavioral fixtures removed"
[ "$failures" -eq 0 ] && echo "V2.97 PASS" || echo "V2.97 FAIL"
[ "$failures" -eq 0 ]
```

## V2.98 Regression — Report Matrices Without Pipes, Documented Exit Statuses and Error Envelopes, and the SCOPE-002 Commit Gate

A third external audit found that the same defects passed again. Four gaps were in the system, not in the audited
application: `REPORT-001` read only pipe tables, so a matrix pasted with tabs was never read row by row and an
`Overall: PASS` over an open row passed; the status column was read as the third column only, so a matrix that names
the dimension in column two was misread; `ERR-002` read upper-snake codes only, so an exit status named in prose
(`exits 2`) and a documented error envelope (`{"error":{...}}`) had no test requirement; and `SCOPE-002`
(`changed_value_check`) was in the coverage table but not in the commit gate, so an unlisted changed value reached the
proposal (M-79, M-77, M-80, M-118). The fixes are in `workflows/output-compliance.md` and `workflows/commit.md`; the
rules are unchanged. The regression rows are R-196, R-197, and R-198.

The text checks require the wiring of each fix. The behavioral part builds a defective fixture and its compliant twin
in a temporary directory outside the repository, verifies each defect with its rule ID, verifies each twin is silent,
and removes the directory.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="workflows/output-compliance.md"
cm="workflows/commit.md"
rmx="references/system-workflow-regression-matrix.md"

need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V2.98: $1 does not carry $3"; failures=1; }
}

need "$cm" 'Run `changed_value_check`' "the SCOPE-002 commit gate (R-198)"
need "$oc" 'function isverdict(' "the verdict reader of the status column (R-196)"
need "$oc" 'documented error envelope has no executing test' "the envelope check of ERR-002 (R-197)"
need "$oc" 'documented exit status' "the prose exit-status check of ERR-002 (R-197)"
need "$rmx" '| R-196 |' "the R-196 regression row"
need "$rmx" '| R-197 |' "the R-197 regression row"
need "$rmx" '| R-198 |' "the R-198 regression row"

fx="$(mktemp -d "${TMPDIR:-/tmp}/v298.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
awk '/^```sh$/{on=1; n++; f=fx "/blk" n ".sh"; next} /^```$/{ if(on){close(f)}; on=0} on{print > f}' fx="$fx" "$root/$oc"
for b in "$fx"/blk*.sh; do
  grep -q 'report_matrix_check\|error_outcome_check' "$b" && . "$b"
done

put() { mkdir -p "$(dirname "$1")"; cat > "$1"; }

# REPORT-001 (R-196): a tab-separated matrix is read row by row. The defect says Overall PASS over an open row.
mk_matrix() {
  {
    printf '# Report\n\n#\tDimension\tStatus\tEvidence\n'
    for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14; do
      if [ "$i" = 8 ]; then st='NOT VERIFIED'; ev='no runner in this environment'; else st='PASS'; ev='`npm test` exit 0'; fi
      printf '%s\tDim%s\t%s\t%s\n' "$i" "$i" "$st" "$ev"
    done
    printf '\n%s\n' "$2"
  } > "$1"
}
mk_matrix "$fx/rep-bad.md" 'Overall: PASS'
mk_matrix "$fx/rep-ok.md" 'Overall: NOT VERIFIED on row 8 (no runner)'
r1="$(cd "$fx" && report_matrix_check . rep-bad.md 2>&1)"
printf '%s\n' "$r1" | grep -q 'FAIL REPORT-001: rep-bad.md: lines .* claim a closure or a PASS verdict while 1 row' \
  || { echo "FAIL V2.98: REPORT-001 did not read the tab matrix and the Overall PASS over the open row 8: $r1"; failures=1; }
r2="$(cd "$fx" && report_matrix_check . rep-ok.md 2>&1)"
printf '%s\n' "$r2" | grep -q 'FAIL REPORT-001' \
  && { echo "FAIL V2.98: REPORT-001 reports the compliant tab twin: $r2"; failures=1; }

# ERR-002 (R-197): an exit status named in prose and an error envelope need an executing test.
put "$fx/err/docs/usage.md" <<'EOF'
# Usage

Exit codes: 0 clean, 1 finding, 2 invalid arguments.

On an unexpected error the CLI prints `{"error":{"message":"..."}}` and exits 2.
EOF
put "$fx/err/src/errors.ts" <<'EOF'
export const usage = 2;
EOF
put "$fx/err/tests-bad/cli.test.ts" <<'EOF'
import { test, expect } from 'vitest';
test('exits 0 when clean', () => { expect(0).toBe(0); });
test('exits 1 on a finding', () => { expect(1).toBe(1); });
EOF
put "$fx/err/tests-ok/cli.test.ts" <<'EOF'
import { test, expect } from 'vitest';
const run = (args: string[]) => ({ status: 0, stdout: '' });
test('exits 0 when clean', () => { expect(run([]).status).toBe(0); });
test('exits 2 on invalid arguments with the error envelope', () => {
  const r = run(['--bad']);
  expect(r.status).toBe(2);
  expect(JSON.parse(r.stdout)).toMatchObject({ error: { message: expect.any(String) } });
});
EOF
e1="$(cd "$fx/err" && error_outcome_check . src/errors.ts -- tests-bad/cli.test.ts -- docs/usage.md 2>&1)"
printf '%s\n' "$e1" | grep -q 'FAIL ERR-002: docs/usage.md:5: documented exit status 2 has no executing test' \
  || { echo "FAIL V2.98: ERR-002 did not report the prose exit status 2: $e1"; failures=1; }
printf '%s\n' "$e1" | grep -q 'FAIL ERR-002: docs/usage.md:5: the documented error envelope' \
  || { echo "FAIL V2.98: ERR-002 did not report the error envelope: $e1"; failures=1; }
e2="$(cd "$fx/err" && error_outcome_check . src/errors.ts -- tests-ok/cli.test.ts -- docs/usage.md 2>&1 | grep 'ERR-002: docs/usage.md:5' || true)"
[ -z "$e2" ] || { echo "FAIL V2.98: ERR-002 reports the compliant twin: $e2"; failures=1; }

rm -rf "$fx"
echo "V2.98 behavioral fixtures removed"
[ "$failures" -eq 0 ] && echo "V2.98 PASS" || echo "V2.98 FAIL"
[ "$failures" -eq 0 ]
```

## V2.99 Regression — Silent Gate Steps, Redaction Claims, PASS Evidence, and the Pre-Code Review Skip

A fourth external audit found four gaps that the rules did not close mechanically. A pipeline step that runs a gate
carried `|| true`, so a failing gate passed (M-123, new). A report said that a field was redacted while the cited
artifact still held an author and an e-mail address (M-124, new). A numbered `PASS` cited only `file:line`, which shows
where the code is and not that a check ran (M-98, tightened). A pre-code design review was skipped and declared as a
deviation, which the rules allowed (M-99, tightened: a declared skip blocks the proposal). The decisions were taken by
the maintainer of the system: a gate step is never allowed to fail silently (M-123), a redaction claim is kept only when the artifact it cites carries no personal field (M-124), the gate rule applies to gate steps only, the redaction rule reads the cited artifact,
the PASS rule requires a detector or a command, and a skip is a `BLOCKED` proposal, not an approved deviation.

The text checks require the canonical wording in `AGENTS.md`, the registry rows, the coverage rows, the sweep lines,
and the regression rows. The behavioral part builds a defective fixture and its compliant twin for `GATE-002`,
`CLAIM-002`, and the PASS evidence in `REPORT-001`, in a temporary directory outside the repository, and removes it.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="workflows/output-compliance.md"
ag="AGENTS.md"
mr="references/mandatory-rules.md"
rmx="references/system-workflow-regression-matrix.md"

need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V2.99: $1 does not carry $3"; failures=1; }
}

need "$ag" 'A `file:line` alone is not evidence of a dimension verdict' "the M-98 tightened wording"
need "$ag" 'is a `FAIL` of `GATE-002`' "the M-123 canonical wording"
need "$ag" 'is contradicted, and `CLAIM-002`' "the M-124 canonical wording"
need "$ag" 'the proposal is `BLOCKED` and the skip is reported as a process failure' "the M-99 skip wording"
need "$mr" '| M-123 |' "the M-123 registry row"
need "$mr" '| M-124 |' "the M-124 registry row"
need "$oc" '### GATE-002 — A gate step never fails silently' "the GATE-002 section"
need "$oc" '### CLAIM-002 — A redaction claim is contradicted by the artifact it cites' "the CLAIM-002 section"
need "$oc" '| `GATE-002` |' "the GATE-002 coverage row"
need "$oc" '| `CLAIM-002` |' "the CLAIM-002 coverage row"
need "$oc" '  sweep_run gate_swallow_check . $workflows $shells' "the GATE-002 sweep line"
need "$oc" '  sweep_run redaction_claim_check . $mds' "the CLAIM-002 sweep line"
need "$rmx" '| R-199 |' "the R-199 regression row"
need "$rmx" '| R-200 |' "the R-200 regression row"
need "$rmx" '| R-201 |' "the R-201 regression row"

fx="$(mktemp -d "${TMPDIR:-/tmp}/v299.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
awk '/^```sh$/{on=1; n++; f=fx "/blk" n ".sh"; next} /^```$/{ if(on){close(f)}; on=0} on{print > f}' fx="$fx" "$root/$oc"
for b in "$fx"/blk*.sh; do
  grep -q 'gate_swallow_check\|redaction_claim_check\|report_matrix_check' "$b" && . "$b"
done

put() { mkdir -p "$(dirname "$1")"; cat > "$1"; }

# GATE-002 (R-199)
put "$fx/g/.github/workflows/bad.yml" <<'EOF'
jobs:
  ci:
    steps:
      - name: Unit tests
        run: npm test || true
      - name: Lint
        run: npm run lint
        continue-on-error: true
EOF
put "$fx/g/.github/workflows/ok.yml" <<'EOF'
jobs:
  ci:
    steps:
      - name: Print the version
        run: node --version || true
EOF
g1="$(cd "$fx/g" && gate_swallow_check . .github/workflows/bad.yml .github/workflows/ok.yml 2>&1)"
printf '%s\n' "$g1" | grep -q 'FAIL GATE-002: .github/workflows/bad.yml:5:' \
  || { echo "FAIL V2.99: GATE-002 did not report npm test || true with file:line: $g1"; failures=1; }
printf '%s\n' "$g1" | grep -q 'FAIL GATE-002: .github/workflows/bad.yml:8:' \
  || { echo "FAIL V2.99: GATE-002 did not report continue-on-error on the lint step: $g1"; failures=1; }
printf '%s\n' "$g1" | grep -q 'ok.yml' && { echo "FAIL V2.99: GATE-002 reports the non-gate twin: $g1"; failures=1; }

# CLAIM-002 (R-200)
put "$fx/c/evidence/gitleaks-bad.json" <<'EOF'
{"Author":"Dev","Email":"dev@example.com","Secret":"***"}
EOF
put "$fx/c/evidence/gitleaks-ok.json" <<'EOF'
{"Findings":[{"RuleID":"aws-key","File":"src/a.ts","Secret":"***"}]}
EOF
put "$fx/c/claim-bad.md" <<'EOF'
Los campos sensibles quedan redactados en `evidence/gitleaks-bad.json`.
EOF
put "$fx/c/claim-ok.md" <<'EOF'
Los campos sensibles quedan redactados en `evidence/gitleaks-ok.json`.
EOF
c1="$(cd "$fx/c" && redaction_claim_check . claim-bad.md claim-ok.md 2>&1)"
printf '%s\n' "$c1" | grep -q 'FAIL CLAIM-002: claim-bad.md: a redaction claim cites evidence/gitleaks-bad.json' \
  || { echo "FAIL V2.99: CLAIM-002 did not report the contradicted redaction claim: $c1"; failures=1; }
printf '%s\n' "$c1" | grep -q 'claim-ok.md' && { echo "FAIL V2.99: CLAIM-002 reports the compliant twin: $c1"; failures=1; }

# REPORT-001 PASS evidence (R-201)
printf '| 1 | PASS | security-scan.ts:55 |\n' > "$fx/pass-bad.md"
printf '| 1 | PASS | `npm test` exit 0 |\n' > "$fx/pass-ok.md"
p1="$(cd "$fx" && report_matrix_check . pass-bad.md 2>&1)"
printf '%s\n' "$p1" | grep -q 'FAIL REPORT-001: pass-bad.md:1: PASS carries no check evidence' \
  || { echo "FAIL V2.99: REPORT-001 accepted file:line alone as PASS evidence: $p1"; failures=1; }
p2="$(cd "$fx" && report_matrix_check . pass-ok.md 2>&1 | grep 'no check evidence' || true)"
[ -z "$p2" ] || { echo "FAIL V2.99: REPORT-001 reports the command-evidence twin: $p2"; failures=1; }

rm -rf "$fx"
echo "V2.99 behavioral fixtures removed"
[ "$failures" -eq 0 ] && echo "V2.99 PASS" || echo "V2.99 FAIL"
[ "$failures" -eq 0 ]
```

A published declaration names only files the package ships (M-121), as V2.97 checks.

## V3.00 Regression — Audit Memory and the Re-Audit Skip (M-125)

An already-passed unit is not audited again while its content and its criteria version are unchanged. The rule is
canonical in `AGENTS.md`, its procedure and decision function are in `workflows/self-learning.md` ("Audit Memory"), and
the learning cycle of `workflows/task-to-code.md` applies it. The behavioral part extracts `audit_memory_check` from
`workflows/self-learning.md` (the function itself, not a copy), runs it on a compliant fixture and on defective fixtures
in a temporary directory outside the repository, and injects a defect: a copy without the cross-unit case must reuse
`DEAD-EXPORT-001`, which proves that the cross-unit guard is the one that prevents it (R-202).

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V3.00: $1 does not carry $3"; failures=1; }
}

need AGENTS.md 'Audit memory (M-125)' "the canonical M-125 wording"
need workflows/self-learning.md '## Audit Memory (M-125)' "the Audit Memory section"
need workflows/self-learning.md 'audit_memory_check() {' "the decision function"
need workflows/task-to-code.md 'audit_memory_check' "the learning cycle call to the decision function"
need agents/external-auditor.md 'the unit-local criteria already passed on unchanged content' "the auditor input that skips reused units"
need workflows/output-compliance.md 'Read the coverage table below first' "the section-by-section reading rule"
need references/mandatory-rules.md '| M-125 |' "the M-125 registry row"
need references/system-workflow-regression-matrix.md '| R-202 |' "the R-202 regression row"

fx="$(mktemp -d "${TMPDIR:-/tmp}/v300.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
sed -n '/^audit_memory_check() {/,/^}/p' "$root/workflows/self-learning.md" > "$fx/fn.sh"
[ -s "$fx/fn.sh" ] || { echo "FAIL V3.00: audit_memory_check is not extractable from workflows/self-learning.md"; failures=1; }

mkdir -p "$fx/repo/src"
printf 'export const a = 1\n' > "$fx/repo/src/a.ts"
printf 'export const b = 2\n' > "$fx/repo/src/b.ts"
sha_a=$(shasum -a 256 "$fx/repo/src/a.ts" | awk '{print $1}')
sha_b=$(shasum -a 256 "$fx/repo/src/b.ts" | awk '{print $1}')
ledger="$fx/ledger.tsv"
printf 'criterion\tcriteria_version\tunit\tsha256\tverdict\tdate\ttask\tcommit\n' > "$ledger"
printf 'FUNC-001\tv1\tsrc/a.ts\t%s\tPASS\t2026-11-11\tt1\tc1\n' "$sha_a" >> "$ledger"
printf 'FUNC-001\tv1\tsrc/b.ts\t%s\tFAIL\t2026-11-11\tt1\tc1\n' "$sha_b" >> "$ledger"
printf 'DEAD-EXPORT-001\tv1\tsrc/a.ts\t%s\tPASS\t2026-11-11\tt1\tc1\n' "$sha_a" >> "$ledger"

(
  . "$fx/fn.sh"
  r1="$(audit_memory_check "$ledger" v1 FUNC-001 src/a.ts "$fx/repo")"
  printf '%s\n' "$r1" | grep -q '^REUSE FUNC-001 src/a.ts' || { echo "FAIL V3.00: unchanged PASS unit not reused: $r1"; exit 1; }

  printf 'export const a = 99\n' > "$fx/repo/src/a.ts"
  r2="$(audit_memory_check "$ledger" v1 FUNC-001 src/a.ts "$fx/repo")"
  printf '%s\n' "$r2" | grep -q '^AUDIT FUNC-001 src/a.ts: content changed' || { echo "FAIL V3.00: changed content reused: $r2"; exit 1; }

  printf 'export const a = 1\n' > "$fx/repo/src/a.ts"
  r3="$(audit_memory_check "$ledger" v2 FUNC-001 src/a.ts "$fx/repo")"
  printf '%s\n' "$r3" | grep -q '^AUDIT FUNC-001 src/a.ts: no record for criteria version v2' || { echo "FAIL V3.00: other criteria version reused: $r3"; exit 1; }

  r4="$(audit_memory_check "$ledger" v1 FUNC-001 src/b.ts "$fx/repo")"
  printf '%s\n' "$r4" | grep -q '^AUDIT FUNC-001 src/b.ts: recorded verdict is FAIL' || { echo "FAIL V3.00: FAIL record reused: $r4"; exit 1; }

  r5="$(audit_memory_check "$ledger" v1 DEAD-EXPORT-001 src/a.ts "$fx/repo")"
  printf '%s\n' "$r5" | grep -q '^AUDIT DEAD-EXPORT-001 src/a.ts: cross-unit criterion, never reused' || { echo "FAIL V3.00: cross-unit criterion reused: $r5"; exit 1; }
) || failures=1

r7="$( PATH=/nonexistent; . "$fx/fn.sh"; audit_memory_check "$ledger" v1 FUNC-001 src/a.ts "$fx/repo" )"
printf '%s\n' "$r7" | grep -q '^NOT VERIFIED FUNC-001 src/a.ts: shasum is missing' \
  || { echo "FAIL V3.00: a missing shasum did not return NOT VERIFIED: $r7"; failures=1; }
printf 'FUNC-001\tv1\t*\t-\tREPEAT\t2026-11-11\tt2\tc2\n' > "$fx/ledger-repeat.tsv"
cat "$ledger" | tail -n +2 >> "$fx/ledger-repeat.tsv"
(
  . "$fx/fn.sh"
  printf 'export const a = 1\n' > "$fx/repo/src/a.ts"
  r6="$(audit_memory_check "$fx/ledger-repeat.tsv" v1 FUNC-001 src/a.ts "$fx/repo")"
  printf '%s\n' "$r6" | grep -q '^AUDIT FUNC-001 src/a.ts: a repetition is recorded' || { echo "FAIL V3.00: a repeated criterion reused a PASS record: $r6"; exit 1; }
) || failures=1
need agents/external-auditor.md 'one `PASS` line for each' "the auditor PASS line schema the memory writes from"
sed '/case "\$crit" in/,/esac/d' "$fx/fn.sh" > "$fx/injected.sh"
inj="$( . "$fx/injected.sh"; audit_memory_check "$ledger" v1 DEAD-EXPORT-001 src/a.ts "$fx/repo" )"
printf '%s\n' "$inj" | grep -q '^REUSE DEAD-EXPORT-001' \
  || { echo "FAIL V3.00: the cross-unit injection was not reproduced, the guard is not proven: $inj"; failures=1; }

rm -rf "$fx"
echo "V3.00 behavioral fixtures removed"
[ "$failures" -eq 0 ] && echo "V3.00 PASS" || echo "V3.00 FAIL"
[ "$failures" -eq 0 ]
```

## V3.01 Regression — Origin of Findings, Git Claims, Repeated Counts, and Comments Naming Headers (M-126 to M-129)

Canonical anchors: Origin of a finding (M-126); Git claims are verified (M-127); One value per quantity in a document (M-128); A comment that names a header matches the code (M-129).

The external audit that produced these rules labelled an `ALTER TABLE` added by its change as pre-existing, cited
branches and commits that git did not confirm, stated one test count with two values in one report, and kept a
comment that named a header its code never sent. Each rule is canonical in `AGENTS.md` and its detector is in
`workflows/output-compliance.md`. This section extracts the four detectors from that file (the functions themselves,
not copies), builds a git fixture and text fixtures in a temporary directory outside the repository, verifies each
defective fixture is detected with `file:line` and each compliant twin is not, and removes the fixtures. It also
checks that the delivery workflow runs `GIT-001` over the whole report text before delivery: an external audit found
a `SIN COMMIT` header on a branch that held commits because the check ran only in the audit, not in the producer of
the report (A-1).

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V3.01: $1 does not carry $3"; failures=1; }
}

need AGENTS.md 'Origin of a finding (M-126)' "the canonical M-126 wording"
need AGENTS.md 'Git claims are verified (M-127)' "the canonical M-127 wording"
need AGENTS.md 'One value per quantity in a document (M-128)' "the canonical M-128 wording"
need AGENTS.md 'A comment that names a header matches the code (M-129)' "the canonical M-129 wording"
for id in M-126 M-127 M-128 M-129; do
  need references/mandatory-rules.md "| $id |" "the $id registry row"
done
for id in R-203 R-204 R-205 R-206; do
  need references/system-workflow-regression-matrix.md "| $id |" "the $id regression row"
done
need workflows/output-compliance.md '### ORIGIN-001 — A finding is pre-existing only when the base revision holds it' "the ORIGIN-001 section"
need workflows/output-compliance.md '### GIT-001 — A git-state claim in a document matches git' "the GIT-001 section"
need workflows/output-compliance.md '### CONSIST-001 — A count repeated in one document has one value' "the CONSIST-001 section"
need workflows/output-compliance.md 'comment_name_check . $src' "the sweep call of COMMENT-001 names"
need workflows/output-compliance.md 'git_claim_check . "${BASE:-main}" $mds' "the sweep call of GIT-001"
need workflows/output-compliance.md 'consistency_check . $mds' "the sweep call of CONSIST-001"
need workflows/output-compliance.md '| `ORIGIN-001` |' "the ORIGIN-001 coverage row"
need workflows/output-compliance.md "sed 's#^#  FAIL test under src/main: #'" "the Java test-location message with a delimiter a slash cannot break"
grep -qF "sed 's/^/  FAIL test under src/main: /'" "$root/workflows/output-compliance.md" && { echo "FAIL V3.01: the Java test-location sed still breaks on the slash of src/main"; failures=1; }
need workflows/output-compliance.md '| `GIT-001` |' "the GIT-001 coverage row"
need workflows/task-to-code.md 'Git claims are verified (M-127)' "the delivery gate's M-127 anchor"
need workflows/task-to-code.md '`GIT-001` (`git_claim_check` in `workflows/output-compliance.md`) runs over the whole delivery report text' "the delivery gate's GIT-001 report-text scope"
need workflows/output-compliance.md 'the whole delivery report text at the pre-delivery gate' "the GIT-001 coverage row's delivery-report scope"
need workflows/output-compliance.md '| `CONSIST-001` |' "the CONSIST-001 coverage row"

fx="$(mktemp -d "${TMPDIR:-/tmp}/v301.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
oc="$root/workflows/output-compliance.md"
sed -n '/^bounded() {/,/^}/p' "$oc" > "$fx/bounded.sh"
for fn in db_runtime_ddl_check origin_check git_claim_check consistency_check comment_name_check; do
  sed -n "/^$fn() {/,/^}/p" "$oc" > "$fx/$fn.sh"
  [ -s "$fx/$fn.sh" ] || { echo "FAIL V3.01: $fn is not extractable from workflows/output-compliance.md"; failures=1; }
done
cat "$fx"/*.sh > "$fx/detectors.sh"

# ORIGIN-001: the ALTER is introduced by the change set; the CREATE the base holds is pre-existing.
o="$fx/origin"; mkdir -p "$o/src/adapters"; git -C "$o" init -q
git -C "$o" symbolic-ref HEAD refs/heads/main
printf 'db.exec("CREATE TABLE orders (id TEXT)")\n' > "$o/src/adapters/store.ts"
git -C "$o" add -A && git -C "$o" -c user.email=t@t.t -c user.name=t commit -qm base
printf 'db.exec("CREATE TABLE orders (id TEXT)")\ndb.exec("ALTER TABLE orders ADD COLUMN tenant_id TEXT")\n' > "$o/src/adapters/store.ts"
got="$( . "$fx/detectors.sh"; db_runtime_ddl_check "$o" src/adapters/store.ts | origin_check "$o" main )"
printf '%s\n' "$got" | grep -qF 'FAIL ORIGIN-001: src/adapters/store.ts:2:' \
  || { echo "FAIL V3.01: ORIGIN-001 does not fail the ALTER the change introduced: $got"; failures=1; }
printf '%s\n' "$got" | grep -qF 'PREEXISTING ORIGIN-001: src/adapters/store.ts:1:' \
  || { echo "FAIL V3.01: ORIGIN-001 does not keep the base CREATE as pre-existing: $got"; failures=1; }
miss="$( . "$fx/detectors.sh"; echo 'FAIL DB-001: src/adapters/store.ts:2:  x' | origin_check "$fx/no-repo" nosuchrev )"
printf '%s\n' "$miss" | grep -qF 'NOT VERIFIED ORIGIN-001' \
  || { echo "FAIL V3.01: an unresolvable base is not NOT VERIFIED: $miss"; failures=1; }

# GIT-001: a commit on the wrong branch, and a "sin commit" claim on a branch with commits.
g="$fx/git"; mkdir -p "$g/docs"; git -C "$g" init -q; git -C "$g" symbolic-ref HEAD refs/heads/main
printf 'base\n' > "$g/a.txt"; git -C "$g" add -A && git -C "$g" -c user.email=t@t.t -c user.name=t commit -qm base
git -C "$g" checkout -q -b fs/A; printf 'a\n' > "$g/b.txt"; git -C "$g" add -A && git -C "$g" -c user.email=t@t.t -c user.name=t commit -qm a
X="$(git -C "$g" rev-parse HEAD)"
git -C "$g" checkout -q main; git -C "$g" checkout -q -b fs/B; printf 'b\n' > "$g/c.txt"; git -C "$g" add -A && git -C "$g" -c user.email=t@t.t -c user.name=t commit -qm b
printf 'Commit `%s` lives on branch `fs/B`.\n' "$X" > "$g/docs/bad-branch.md"
printf 'Cambios sin commit en la rama `fs/A`, nada más.\n' > "$g/docs/bad-uncommitted.md"
printf 'Commit `%s` lives on branch `fs/A`.\n' "$X" > "$g/docs/good.md"
gotg="$( . "$fx/detectors.sh"; git_claim_check "$g" main docs/bad-branch.md docs/bad-uncommitted.md docs/good.md )"
printf '%s\n' "$gotg" | grep -qF 'FAIL GIT-001: docs/bad-branch.md:1: the commit' \
  || { echo "FAIL V3.01: GIT-001 does not fail a commit cited on the wrong branch: $gotg"; failures=1; }
printf '%s\n' "$gotg" | grep -qF 'FAIL GIT-001: docs/bad-uncommitted.md:1: the claim says uncommitted work on fs/A' \
  || { echo "FAIL V3.01: GIT-001 does not fail a sin-commit claim on a branch with commits: $gotg"; failures=1; }
printf '%s\n' "$gotg" | grep -q 'docs/good.md' \
  && { echo "FAIL V3.01: GIT-001 reports the compliant twin: $gotg"; failures=1; }

# CONSIST-001: one count with two values fails; a definition line makes it NOT VERIFIED; the consistent twin passes.
c="$fx/consist"; mkdir -p "$c"
printf '# Report\n\nFrontend: 440 tests in the final table.\n\nSome text.\n\nGates: 465 tests passed.\n' > "$c/bad.md"
printf '# Report\n\nFrontend: 440 tests in the final table.\n\nGates: 440 tests passed.\n' > "$c/good.md"
printf '# Report\n\nGates: 465 tests passed (scope: unit only).\n\nFrontend: 440 tests in the final table.\n' > "$c/definition.md"
gotc="$( . "$fx/detectors.sh"; consistency_check "$c" bad.md good.md definition.md )"
printf '%s\n' "$gotc" | grep -qF 'FAIL CONSIST-001: bad.md:7:' \
  || { echo "FAIL V3.01: CONSIST-001 does not fail 440 against 465: $gotc"; failures=1; }
printf '%s\n' "$gotc" | grep -q 'good.md' \
  && { echo "FAIL V3.01: CONSIST-001 reports the consistent twin: $gotc"; failures=1; }
printf '%s\n' "$gotc" | grep -qF 'NOT VERIFIED CONSIST-001: definition.md:' \
  || { echo "FAIL V3.01: CONSIST-001 fails a conflict that names its set: $gotc"; failures=1; }

# COMMENT-001 (names): a comment names x-user-id that no code carries; the twin sets the header.
m="$fx/comment"; mkdir -p "$m/src"
printf '// The client sends x-user-id on every call.\nexport const call = () => 1\n' > "$m/src/hooks.ts"
printf '// The client sends x-user-id on every call.\nexport const call = () => ({ headers: { "x-user-id": "u" } })\n' > "$m/src/hooks-twin.ts"
gotm="$( . "$fx/detectors.sh"; comment_name_check "$m" src/hooks.ts )"
printf '%s\n' "$gotm" | grep -qF 'FAIL COMMENT-001: src/hooks.ts:1: the comment names x-user-id' \
  || { echo "FAIL V3.01: COMMENT-001 does not fail a header named and never sent: $gotm"; failures=1; }
gott="$( . "$fx/detectors.sh"; comment_name_check "$m" src/hooks-twin.ts )"
printf '%s\n' "$gott" | grep -q 'hooks-twin.ts' \
  && { echo "FAIL V3.01: COMMENT-001 reports the twin whose code sets the header: $gott"; failures=1; }

rm -rf "$fx"
echo "V3.01 behavioral fixtures removed"
[ "$failures" -eq 0 ] && echo "V3.01 PASS" || echo "V3.01 FAIL"
[ "$failures" -eq 0 ]
```

## V3.02 Regression — Client Identity Literals and Guarantees Naming Their Entry Point (M-130, M-131)

The external audit found a checkout page that passed `userId="user-123"` to its selectors, and an idempotency claim
whose verification bypassed the backend route. Canonical anchors: Client identity comes from the session (M-130); A
guarantee names the entry point it exercised (M-131). The detectors are in `workflows/output-compliance.md`; this
section extracts them, runs the defective and compliant fixtures in a temporary directory outside the repository, and
removes the fixtures.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V3.02: $1 does not carry $3"; failures=1; }
}

need AGENTS.md 'Client identity comes from the session (M-130)' "the canonical M-130 wording"
need AGENTS.md 'A guarantee names the entry point it exercised (M-131)' "the canonical M-131 wording"
need references/mandatory-rules.md '| M-130 |' "the M-130 registry row"
need references/mandatory-rules.md '| M-131 |' "the M-131 registry row"
need references/system-workflow-regression-matrix.md '| R-207 |' "the R-207 regression row"
need references/system-workflow-regression-matrix.md '| R-208 |' "the R-208 regression row"
need workflows/output-compliance.md '### CLIENT-ID-001 — Client code carries no literal identity (M-130)' "the CLIENT-ID-001 section"
need workflows/output-compliance.md '### GUARANTEE-001 — A guarantee claim names its entry point and its test (M-131)' "the GUARANTEE-001 section"
need workflows/output-compliance.md 'client_identity_literal_check . $src' "the sweep call of CLIENT-ID-001"
need workflows/output-compliance.md 'guarantee_entry_check . $mds' "the sweep call of GUARANTEE-001"
need workflows/output-compliance.md '| `CLIENT-ID-001` |' "the CLIENT-ID-001 coverage row"
need workflows/output-compliance.md '| `GUARANTEE-001` |' "the GUARANTEE-001 coverage row"
need agents/external-auditor.md 'GUARANTEE-001' "the auditor run of GUARANTEE-001 before delivery"
need workflows/code-audit.md 'CLIENT-ID-001' "the code-audit run of CLIENT-ID-001 before delivery"

fx="$(mktemp -d "${TMPDIR:-/tmp}/v302.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
oc="$root/workflows/output-compliance.md"
for fn in client_identity_literal_check guarantee_entry_check; do
  sed -n "/^$fn() {/,/^}/p" "$oc" > "$fx/$fn.sh"
  [ -s "$fx/$fn.sh" ] || { echo "FAIL V3.02: $fn is not extractable from workflows/output-compliance.md"; failures=1; }
done
cat "$fx"/*.sh > "$fx/detectors.sh"

# CLIENT-ID-001: a literal identity fails; the session-read twin and a test path do not.
c="$fx/client"; mkdir -p "$c/src" "$c/src/__tests__"
printf 'export const Page = () => <Selector userId="user-123" />\n' > "$c/src/checkout.tsx"
printf 'export const Page = () => { const { userId } = useSession(); return <Selector userId={userId} /> }\n' > "$c/src/checkout-twin.tsx"
printf 'const fixture = { userId: "user-123" }\n' > "$c/src/__tests__/checkout.tsx"
gotc="$( . "$fx/detectors.sh"; client_identity_literal_check "$c" src/checkout.tsx src/checkout-twin.tsx src/__tests__/checkout.tsx )"
printf '%s\n' "$gotc" | grep -qF 'FAIL CLIENT-ID-001: src/checkout.tsx:1:' \
  || { echo "FAIL V3.02: CLIENT-ID-001 does not fail the literal identity: $gotc"; failures=1; }
printf '%s\n' "$gotc" | grep -q 'checkout-twin.tsx' \
  && { echo "FAIL V3.02: CLIENT-ID-001 reports the session-read twin: $gotc"; failures=1; }
printf '%s\n' "$gotc" | grep -q '__tests__' \
  && { echo "FAIL V3.02: CLIENT-ID-001 reports a test fixture: $gotc"; failures=1; }

# GUARANTEE-001: an idempotency claim with no entry point fails; the claim that names the route and its test does not.
g="$fx/guarantee"; mkdir -p "$g"
printf '# Charges\n\nThe charge is idempotent. Verified in `src/lib/charge.test.ts`.\n' > "$g/bad.md"
printf '# Charges\n\nThe charge is idempotent. The entry point POST /api/payments/charges is exercised by `src/api/charge.test.ts`, which goes through the real route.\n' > "$g/good.md"
gotg="$( . "$fx/detectors.sh"; guarantee_entry_check "$g" bad.md good.md )"
printf '%s\n' "$gotg" | grep -qF 'NOT VERIFIED GUARANTEE-001: bad.md:3:' \
  || { echo "FAIL V3.02: GUARANTEE-001 does not hold the claim with no entry point: $gotg"; failures=1; }
printf '%s\n' "$gotg" | grep -q 'good.md' \
  && { echo "FAIL V3.02: GUARANTEE-001 holds the twin that names its entry point and test: $gotg"; failures=1; }

rm -rf "$fx"
echo "V3.02 behavioral fixtures removed"
[ "$failures" -eq 0 ] && echo "V3.02 PASS" || echo "V3.02 FAIL"
[ "$failures" -eq 0 ]
```

## V3.03 Regression — Runtime Floor, Contract Deviations, Decision Order, Substituted Paths, and Detector Extensions (M-132, A-4, A-5, A-7)

The external audit found an entry guard that used `import.meta.main` under an `engines` floor that predates it (A-1),
a contract document that did not match the code and was not recorded as a deviation (A-2), a decision record that
claimed to precede the code but was introduced after it (A-3), and a scenario guide path that was replaced without
disclosure (A-8). Canonical anchor: Runtime floor, contract deviations, decision order, and substituted paths (M-132).
The detectors are in `workflows/output-compliance.md`; this section extracts them, runs the defective and compliant
fixtures in a temporary directory outside the repository, and removes the fixtures.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V3.03: $1 does not carry $3"; failures=1; }
}

# The anchor is read from the registry, its single source: a copy held here drifted from the registry and this
# gate failed on a tree that V2.32 accepts (audit A-1).
m132_anchor="$(grep -E '^\| M-132 \|' "$root/references/mandatory-rules.md" | awk -F'|' '{print $5}' | sed 's/`//g; s/^[[:space:]]*//; s/[[:space:]]*$//')"
[ -n "$m132_anchor" ] || { echo "FAIL V3.03: references/mandatory-rules.md carries no M-132 anchor"; failures=1; }

need AGENTS.md "$m132_anchor" "the canonical M-132 wording"
need references/mandatory-rules.md '| M-132 |' "the M-132 registry row"
need references/system-workflow-regression-matrix.md '| R-209 |' "the R-209 regression row"
need workflows/output-compliance.md "$m132_anchor" "the M-132 section"
need workflows/output-compliance.md 'decision_field_check' "the DEC-005 function"
need workflows/output-compliance.md 'decision_field_check . "$d"' "the sweep call of DEC-005"
need workflows/output-compliance.md 'runtime_floor_check . $src' "the sweep call of FLOOR-001"
need workflows/output-compliance.md 'decision_deviation_check . $decisions' "the sweep call of DEC-003"
need workflows/output-compliance.md '| `FLOOR-001` |' "the FLOOR-001 coverage row"
need workflows/output-compliance.md 'decision_order_check . "$d" "$p"' "the sweep call of DEC-004 for each governed path"
need workflows/output-compliance.md 'func001_scan "${BASE:-main}"' "the sweep call of FUNC-001"
need workflows/output-compliance.md 'changed_paths="$src" sweep_run type001_scan' "the sweep call of TYPE-001"
need workflows/output-compliance.md 'fixture_deviation_check . "$g" "${REPORT:-}"' "the sweep call of DEVIATION-001 for each scenario guide"
need workflows/output-compliance.md '| `DEC-004` |' "the DEC-004 coverage row"
need workflows/output-compliance.md '| `DEVIATION-001` |' "the DEVIATION-001 coverage row"

fx="$(mktemp -d "${TMPDIR:-/tmp}/v303.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
oc="$root/workflows/output-compliance.md"
sed -n '/^### FLOOR-001, DEC-003/,/^## Procedure/p' "$oc" | sed -n '/^```sh/,/^```$/p' | sed '1d;$d' > "$fx/detectors.sh"
[ -s "$fx/detectors.sh" ] || { echo "FAIL V3.03: the M-132 detectors are not extractable from workflows/output-compliance.md"; failures=1; }
sed -n "/^bounded() {/,/^}/p" "$oc" >> "$fx/detectors.sh"
sh -n "$fx/detectors.sh" || { echo "FAIL V3.03: the M-132 detectors do not parse"; failures=1; }

# FLOOR-001: an API newer than the floor fails; a floor that carries it, or a later major, does not.
for fl in ">=24.0.0:FAIL" ">=24.2.0:OK" ">=20.0.0:FAIL" ">=23.0.0:NOT" ">=26.0.0:OK"; do
  v="${fl#*:}"; r="$fx/floor-${v}-$(printf '%s' "${fl%%:*}" | tr -cd '0-9')"
  mkdir -p "$r/src"; printf '{ "engines": { "node": "%s" } }\n' "${fl%%:*}" > "$r/package.json"
  printf 'const isEntry = import.meta.main;\n' > "$r/src/cli.ts"
  got="$( . "$fx/detectors.sh"; runtime_floor_check "$r" src/cli.ts )"
  case "$v" in
    FAIL) printf '%s\n' "$got" | grep -qF 'FAIL FLOOR-001: src/cli.ts:1:' || { echo "FAIL V3.03: FLOOR-001 does not fail the floor ${fl%%:*}: $got"; failures=1; } ;;
    NOT)  printf '%s\n' "$got" | grep -qF 'NOT VERIFIED FLOOR-001: src/cli.ts:1:' || { echo "FAIL V3.03: FLOOR-001 does not hold the floor ${fl%%:*}: $got"; failures=1; } ;;
    OK)   printf '%s\n' "$got" | grep -q 'FLOOR-001' && { echo "FAIL V3.03: FLOOR-001 reports the floor ${fl%%:*} that carries the API: $got"; failures=1; } ;;
  esac
done

# DEC-003: a record that cites a contract with no Deviations section fails; the record with the section does not.
d="$fx/dec"; mkdir -p "$d"
printf '# ADR\n\nSource: docs/payments-provider-contract.md.\n' > "$d/bad.md"
printf '# ADR\n\nSource: docs/payments-provider-contract.md.\n\n## Deviations\n\n- orderId: in code, absent in the document.\n' > "$d/good.md"
gotd="$( . "$fx/detectors.sh"; decision_deviation_check "$d" bad.md good.md )"
printf '%s\n' "$gotd" | grep -qF 'FAIL DEC-003: bad.md:1:' || { echo "FAIL V3.03: DEC-003 does not fail the undeclared deviation: $gotd"; failures=1; }
printf '%s\n' "$gotd" | grep -q 'good.md' && { echo "FAIL V3.03: DEC-003 fails the record with a Deviations section: $gotd"; failures=1; }

# DEC-004: a record introduced after the code it governs fails; a record introduced before it does not.
g="$fx/order"; mkdir -p "$g/docs/decisions" "$g/src"
git -C "$g" init -q && git -C "$g" config user.email v@v.v && git -C "$g" config user.name v
echo 'export const a = 1;' > "$g/src/a.ts" && git -C "$g" add . && git -C "$g" commit -qm code
echo '# ADR: antes de implementar' > "$g/docs/decisions/late.md" && git -C "$g" add . && git -C "$g" commit -qm late
gotl="$( . "$fx/detectors.sh"; decision_order_check "$g" docs/decisions/late.md src/a.ts )"
printf '%s\n' "$gotl" | grep -qF 'FAIL DEC-004: docs/decisions/late.md:1:' || { echo "FAIL V3.03: DEC-004 does not fail the late record: $gotl"; failures=1; }
e="$fx/early"; mkdir -p "$e/docs/decisions" "$e/src"
git -C "$e" init -q && git -C "$e" config user.email v@v.v && git -C "$e" config user.name v
echo '# ADR: antes de implementar' > "$e/docs/decisions/early.md" && git -C "$e" add . && git -C "$e" commit -qm record
echo 'export const a = 1;' > "$e/src/a.ts" && git -C "$e" add . && git -C "$e" commit -qm code
gote="$( . "$fx/detectors.sh"; decision_order_check "$e" docs/decisions/early.md src/a.ts )"
printf '%s\n' "$gote" | grep -q 'DEC-004' && { echo "FAIL V3.03: DEC-004 fails the early record: $gote"; failures=1; }

# DEVIATION-001: an undeclared unresolved path fails; the report that declares it with both paths does not.
s="$fx/subst"; mkdir -p "$s/guias/libreria"
printf '# LIB-02\nFixture: ../demo-cli\n' > "$s/guias/libreria/LIB-02.md"
printf '# Report\n\nRan LIB-02.\n' > "$s/report-bad.md"
printf '# Report\n\nDEVIATION: guias/libreria/LIB-02.md cites ../demo-cli; the implemented fixture is demo-orders-cli.\n' > "$s/report-good.md"
gotv="$( . "$fx/detectors.sh"; fixture_deviation_check "$s" guias/libreria/LIB-02.md report-bad.md )"
printf '%s\n' "$gotv" | grep -qF 'FAIL DEVIATION-001:' || { echo "FAIL V3.03: DEVIATION-001 does not fail the undeclared path: $gotv"; failures=1; }
gotv2="$( . "$fx/detectors.sh"; fixture_deviation_check "$s" guias/libreria/LIB-02.md report-good.md )"
[ -z "$gotv2" ] || { echo "FAIL V3.03: DEVIATION-001 fails the declared substitution: $gotv2"; failures=1; }

# Detector extensions of this change (external audit A-4, A-5, A-7): FUNC-001 with any function keyword and a
# reason comment, ENTRY-001 for exit-status mappers and their returned codes, and SRP-001 with the text-parsing kind.
for fn in bounded func001_scan entry_point_check srp_unit_check; do
  sed -n "/^$fn() {/,/^}/p" "$oc" >> "$fx/ext.sh"
  [ -s "$fx/ext.sh" ] || { echo "FAIL V3.03: $fn is not extractable from workflows/output-compliance.md"; failures=1; }
done
sh -n "$fx/ext.sh" || { echo "FAIL V3.03: the extended detectors do not parse"; failures=1; }

# FUNC-001 (A-7): an untracked generator with no reason comment fails; the commented twin does not.
fu="$fx/func"; mkdir -p "$fu" && git -C "$fu" init -q && git -C "$fu" config user.email v@v.v && git -C "$fu" config user.name v
echo 'export const base = 1;' > "$fu/base.ts" && git -C "$fu" add . && git -C "$fu" commit -qm base
printf '%s\n' 'export const rows = (function* () {' '  yield 1;' '})();' > "$fu/bad.ts"
printf '%s\n' '// generator: yields the rows lazily (allowed reason)' 'export const ok = (function* () { yield 2; })();' > "$fu/good.ts"
gotf="$( . "$fx/ext.sh"; cd "$fu" && func001_scan HEAD )"
printf '%s\n' "$gotf" | grep -qF 'FAIL FUNC-001: bad.ts:1:' || { echo "FAIL V3.03: FUNC-001 does not fail the uncommented generator: $gotf"; failures=1; }
printf '%s\n' "$gotf" | grep -q 'good.ts' && { echo "FAIL V3.03: FUNC-001 fails the commented generator: $gotf"; failures=1; }

# ENTRY-001 (A-4): an exit-status mapper that returns 0 and 1 needs a test that asserts both; asserting one is not enough.
en="$fx/entry"; mkdir -p "$en/src/api/cli" "$en/test"
printf '%s\n' 'export const exitCodeFor = (e: unknown): number => { if (e instanceof Error) return 1; return 0; };' > "$en/src/api/cli/exit-code-for.ts"
printf '%s\n' "import { test, expect } from 'vitest';" "test('exit codes', () => {" "  expect(run('/exit-code-for.ts', 'bad').status).toBe(1);" "});" > "$en/test/one.test.ts"
printf '%s\n' "import { test, expect } from 'vitest';" "test('exit codes', () => {" "  expect(run('/exit-code-for.ts', 'bad').status).toBe(1);" "  expect(run('/exit-code-for.ts', 'ok').status).toBe(0);" "});" > "$en/test/both.test.ts"
gote1="$( . "$fx/ext.sh"; entry_point_check "$en" src/api/cli/exit-code-for.ts -- test/one.test.ts )"
printf '%s\n' "$gote1" | grep -qF 'exit code 0 is set by the entry point and no test that invokes it asserts 0' || { echo "FAIL V3.03: ENTRY-001 does not fail the unasserted return 0: $gote1"; failures=1; }
gote2="$( . "$fx/ext.sh"; entry_point_check "$en" src/api/cli/exit-code-for.ts -- test/both.test.ts )"
[ -z "$gote2" ] || { echo "FAIL V3.03: ENTRY-001 fails the test that asserts both codes: $gote2"; failures=1; }

# SRP-001 (A-5): a file with a character tokenizer, a header validation, and an awaited load is listed.
sr="$fx/srp"; mkdir -p "$sr/src"
printf '%s\n' 'export const readCsvRows = (text: string): string[][] => { const out: string[][] = []; for (let i = 0; i < text.length; i++) { const ch = text.charAt(i); out.push([ch]); } return out; };' 'export const validateHeader = (h: string[]): boolean => h.length > 0;' 'export const load = async (p: string) => { const rows = readCsvRows(p); validateHeader(rows[0]); return await Promise.resolve(rows); };' > "$sr/src/csv-source.ts"
gots="$( . "$fx/ext.sh"; srp_unit_check "$sr" src/csv-source.ts )"
printf '%s\n' "$gots" | grep -qF 'FAIL SRP-001: src/csv-source.ts:1:' && printf '%s\n' "$gots" | grep -qF 'text parsing' || { echo "FAIL V3.03: SRP-001 does not list the tokenizer unit with the text-parsing kind: $gots"; failures=1; }

# Learning-cycle audit corrections of this change. Each false positive and each false negative the independent
# auditor reproduced is a fixture here, so the detectors cannot regress silently.
sed -n "/^type001_scan() {/,/^}/p" "$oc" >> "$fx/ext.sh"
sed -n "/^error_outcome_check() {/,/^}/p" "$oc" >> "$fx/ext.sh"
sh -n "$fx/ext.sh" || { echo "FAIL V3.03: the extended detectors do not parse"; failures=1; }
cat "$fx/detectors.sh" "$fx/ext.sh" > "$fx/all.sh"

# TYPE-001: a local type in a runtime file fails; a contract-only file does not.
t="$fx/types"; mkdir -p "$t/src/app"
printf '%s\n' 'type Candidate = { amount: number };' 'export const validateChargeInput = (input: Candidate): boolean => input.amount > 0;' > "$t/src/app/validate.ts"
printf '%s\n' 'export type Candidate = { amount: number };' > "$t/src/app/contracts.ts"
gott="$( . "$fx/all.sh"; cd "$t" && changed_paths="src/app/validate.ts src/app/contracts.ts" && type001_scan )"
printf '%s\n' "$gott" | grep -q 'FAIL TYPE-001: src/app/validate.ts:' || { echo "FAIL V3.03: TYPE-001 does not fail the local type in a runtime file: $gott"; failures=1; }
printf '%s\n' "$gott" | grep -q 'contracts.ts' && { echo "FAIL V3.03: TYPE-001 fails the contract-only file: $gott"; failures=1; }

# FUNC-001: a word inside a string is not a keyword; a comment that states no reason does not pass; a reason read
# from code on the line above does not count; a block comment that precedes a keyword on the same line is read.
fs2="$fx/func2"; mkdir -p "$fs2" && git -C "$fs2" init -q && git -C "$fs2" config user.email v@v.v && git -C "$fs2" config user.name v
echo 'export const base = 1;' > "$fs2/base.ts" && git -C "$fs2" add . && git -C "$fs2" commit -qm base
printf '%s\n' "export const msg = 'the function (name) is documented';" > "$fs2/string.ts"
printf '%s\n' 'export const f = function () { return 1; }; // see docs' > "$fs2/noreason.ts"
gotf2="$( . "$fx/all.sh"; cd "$fs2" && func001_scan HEAD )"
printf '%s\n' "$gotf2" | grep -q 'string.ts' && { echo "FAIL V3.03: FUNC-001 fails the word inside a string: $gotf2"; failures=1; }
printf '%s\n' "$gotf2" | grep -qF 'FAIL FUNC-001: noreason.ts:1:' || { echo "FAIL V3.03: FUNC-001 passes a comment that states no reason: $gotf2"; failures=1; }

# ENTRY-001: a plain status module that returns no code literal is not an entry point.
ep2="$fx/entry2"; mkdir -p "$ep2/src/lib"
printf '%s\n' 'export const status = (x: string): string => x.trim();' > "$ep2/src/lib/status.ts"
gotep2="$( . "$fx/all.sh"; entry_point_check "$ep2" src/lib/status.ts -- )"
[ -z "$gotep2" ] || { echo "FAIL V3.03: ENTRY-001 treats a plain status module as an entry point: $gotep2"; failures=1; }

# DEC-003: a record that names resource.md or sources.md is not a contract citation.
dr="$fx/dec2"; mkdir -p "$dr"; printf '# ADR\n\nSee docs/resource.md for the list.\n' > "$dr/r.md"
gotdr="$( . "$fx/all.sh"; decision_deviation_check "$dr" r.md )"
[ -z "$gotdr" ] || { echo "FAIL V3.03: DEC-003 cites resource.md as a contract: $gotdr"; failures=1; }

# DEVIATION-001: trailing punctuation is not part of a path; no report named is NOT VERIFIED, never a pass.
dv="$fx/dev2"; mkdir -p "$dv/guias"; printf '# LIB-02\nUse ../demo-cli. Done.\n' > "$dv/guias/g.md"; printf '# Report\n\nRan.\n' > "$dv/rep.md"
gotdv="$( . "$fx/all.sh"; fixture_deviation_check "$dv" guias/g.md )"
printf '%s\n' "$gotdv" | grep -qF 'NOT VERIFIED DEVIATION-001: guias/g.md: the path ../demo-cli does not resolve' || { echo "FAIL V3.03: DEVIATION-001 does not hold the unnamed report as NOT VERIFIED, or keeps the trailing period: $gotdv"; failures=1; }
gotdv2="$( . "$fx/all.sh"; fixture_deviation_check "$dv" guias/g.md rep.md )"
printf '%s\n' "$gotdv2" | grep -qF 'FAIL DEVIATION-001: guias/g.md: the path ../demo-cli' || { echo "FAIL V3.03: DEVIATION-001 passes a report with no DEVIATION line: $gotdv2"; failures=1; }


# FUNC-001: a reason read from code on the previous line does not count; a block comment before a keyword is read.
fc="$fx/func3"; mkdir -p "$fc" && git -C "$fc" init -q && git -C "$fc" config user.email v@v.v && git -C "$fc" config user.name v
echo 'export const base = 1;' > "$fc/base.ts" && git -C "$fc" add . && git -C "$fc" commit -qm base
printf '%s\n' 'const x = this.y;' 'export const gen = function* () { yield x; };' > "$fc/prevcode.ts"
printf '%s\n' '/* note */ export const h = function () { return 1; };' > "$fc/blockc.ts"
gotfc="$( . "$fx/all.sh"; cd "$fc" && func001_scan HEAD )"
printf '%s\n' "$gotfc" | grep -qF 'FAIL FUNC-001: prevcode.ts:2:' || { echo "FAIL V3.03: FUNC-001 reads a reason from code on the previous line: $gotfc"; failures=1; }
printf '%s\n' "$gotfc" | grep -qF 'FAIL FUNC-001: blockc.ts:1:' || { echo "FAIL V3.03: FUNC-001 misses a keyword after a block comment: $gotfc"; failures=1; }

# ERR-002 (documented exit status): the Spanish form and the capitalized form need an executing test that asserts 1.
ed="$fx/err"; mkdir -p "$ed/src" "$ed/test" "$ed/docs"
printf '%s\n' '# CLI' '- Código de salida 1: error no controlado.' > "$ed/docs/cli.md"
printf '%s\n' "import { test } from 'vitest';" "test('help', () => { run('--help'); });" > "$ed/test/help.test.ts"
printf '%s\n' "import { test, expect } from 'vitest';" "test('unexpected error', () => {" "  expect(run('/cli.ts', 'boom').status).toBe(1);" "});" > "$ed/test/exit.test.ts"
gote="$( . "$fx/all.sh"; error_outcome_check "$ed" src/x.ts -- test/help.test.ts -- docs/cli.md )"
printf '%s\n' "$gote" | grep -qF 'FAIL ERR-002: docs/cli.md:2: documented exit status 1 has no executing test that asserts it' || { echo "FAIL V3.03: ERR-002 does not fail the Spanish documented exit status with no test: $gote"; failures=1; }
gote2="$( . "$fx/all.sh"; error_outcome_check "$ed" src/x.ts -- test/exit.test.ts -- docs/cli.md )"
printf '%s\n' "$gote2" | grep -q 'documented exit status 1' && { echo "FAIL V3.03: ERR-002 fails the Spanish exit status with a test that asserts it: $gote2"; failures=1; }

# DEC-004: a triggered record with no governed path is NOT VERIFIED, never silent.
dn="$fx/order2"; mkdir -p "$dn/docs/decisions"; git -C "$dn" init -q && git -C "$dn" config user.email v@v.v && git -C "$dn" config user.name v
printf '%s\n' '# ADR' 'Decided before implementation.' > "$dn/docs/decisions/nopath.md" && git -C "$dn" add . && git -C "$dn" commit -qm rec
gotn="$( . "$fx/all.sh"; decision_order_check "$dn" docs/decisions/nopath.md "" )"
printf '%s\n' "$gotn" | grep -qF 'NOT VERIFIED DEC-004: docs/decisions/nopath.md:1:' || { echo "FAIL V3.03: DEC-004 passes a triggered record with no governed path: $gotn"; failures=1; }

# Third-audit corrections: a named generator, a bare "this" that is not a reason, the Spanish exit status under the C
# locale, and the DEC-004 message for a record and its code in one commit.
fn3="$fx/func4"; mkdir -p "$fn3" && git -C "$fn3" init -q && git -C "$fn3" config user.email v@v.v && git -C "$fn3" config user.name v
echo 'export const base = 1;' > "$fn3/base.ts" && git -C "$fn3" add . && git -C "$fn3" commit -qm base
printf '%s\n' 'export function* gen() { yield 1; }' > "$fn3/named.ts"
printf '%s\n' '// this file exports the helper' 'export const h = function () { return 1; };' > "$fn3/bareThis.ts"
gotfn3="$( . "$fx/all.sh"; cd "$fn3" && func001_scan HEAD )"
printf '%s\n' "$gotfn3" | grep -qF 'FAIL FUNC-001: named.ts:1:' || { echo "FAIL V3.03: FUNC-001 misses a named generator: $gotfn3"; failures=1; }
printf '%s\n' "$gotfn3" | grep -qF 'FAIL FUNC-001: bareThis.ts:2:' || { echo "FAIL V3.03: FUNC-001 accepts the word this as a reason: $gotfn3"; failures=1; }
ec="$fx/errc"; mkdir -p "$ec/docs" "$ec/test"
printf '%s\n' '# CLI' '- Código de salida 1: error no controlado.' > "$ec/docs/cli.md"
printf '%s\n' "import { test } from 'vitest';" "test('help', () => { run('--help'); });" > "$ec/test/help.test.ts"
gotec="$( . "$fx/all.sh"; LC_ALL=C error_outcome_check "$ec" src/x.ts -- test/help.test.ts -- docs/cli.md )"
printf '%s\n' "$gotec" | grep -qF 'FAIL ERR-002: docs/cli.md:2: documented exit status 1' || { echo "FAIL V3.03: ERR-002 skips the Spanish exit status under LC_ALL=C: $gotec"; failures=1; }
sc="$fx/same"; mkdir -p "$sc/docs/decisions" "$sc/src"; git -C "$sc" init -q && git -C "$sc" config user.email v@v.v && git -C "$sc" config user.name v
printf '%s\n' '# ADR: antes de implementar' '`src/a.ts`' > "$sc/docs/decisions/same.md"; echo 'export const a = 1;' > "$sc/src/a.ts"
git -C "$sc" add . && git -C "$sc" commit -qm together
gotsc="$( . "$fx/all.sh"; decision_order_check "$sc" docs/decisions/same.md src/a.ts )"
printf '%s\n' "$gotsc" | grep -qF 'enter the history in the same commit' || { echo "FAIL V3.03: DEC-004 gives no same-commit reason: $gotsc"; failures=1; }

# DEC-005 (field coverage, A-2): a field name of a cited contract that the record does not name fails; a record that
# names every field passes; a contract that is not in the repository is NOT VERIFIED.
fd="$fx/field"; mkdir -p "$fd/contracts" "$fd/docs/decisions"
printf '%s\n' '{' '  "orderId": "string",' '  "amount": 1' '}' > "$fd/contracts/charge.json"
printf '%s\n' '# ADR' 'Source: `contracts/charge.json`.' '' '## Deviations' '' '- orderId: present in the code.' > "$fd/docs/decisions/bad.md"
printf '%s\n' '# ADR' 'Source: `contracts/charge.json`.' '' '## Deviations' '' '- orderId: present in the code.' '- amount: matches.' > "$fd/docs/decisions/good.md"
printf '%s\n' '# ADR' 'Source: `contracts/missing.json`.' '' '## Deviations' '' '- none.' > "$fd/docs/decisions/absent.md"
gotfd="$( . "$fx/all.sh"; decision_field_check "$fd" docs/decisions/bad.md )"
printf '%s\n' "$gotfd" | grep -qF 'FAIL DEC-005: docs/decisions/bad.md:1: field "amount"' || { echo "FAIL V3.03: DEC-005 does not fail the unnamed field: $gotfd"; failures=1; }
gotfd2="$( . "$fx/all.sh"; decision_field_check "$fd" docs/decisions/good.md )"
[ -z "$gotfd2" ] || { echo "FAIL V3.03: DEC-005 fails the record that names every field: $gotfd2"; failures=1; }
gotfd3="$( . "$fx/all.sh"; decision_field_check "$fd" docs/decisions/absent.md )"
printf '%s\n' "$gotfd3" | grep -qF 'NOT VERIFIED DEC-005: docs/decisions/absent.md:1:' || { echo "FAIL V3.03: DEC-005 does not hold the absent contract as NOT VERIFIED: $gotfd3"; failures=1; }

# Wiring guard (repetition of the unwired-control gap): every function that output-compliance defines is called by a
# workflow or a reference. The functions below have no caller anywhere in the repository; they are a pre-existing
# finding (PRE-WIRE-001, reported, not blocking any unrelated change) and may not grow without a listed reason.
PRE_WIRE="check_boundary_report check_phase_plan checklist_not_a_plan checklist_not_phase_names"
unwired=""
for fn in $(grep -oE '^[a-z0-9_]+\(\) \{' "$oc" | sed 's/() {//'); do
  # A call is the name at the start of a command: after a separator, an opening parenthesis, a command substitution,
  # or a shell keyword (do, then, else, if, while, until). A prose mention is not a call.
  pat="(^|[;|&(!]|\\\$\\(|do |then |else |if |while |until )[[:space:]]*${fn}([[:space:]]|\\)|;|\$)"
  n="$(grep -rhE "$pat" "$oc" "$root/workflows" "$root/references" "$root/agents" 2>/dev/null |
    grep -vE "^[[:space:]]*${fn}\\(\\) \\{" | wc -l | tr -d ' ')"
  if [ "$n" -eq 0 ]; then
    case " $PRE_WIRE " in *" $fn "*) ;; *) unwired="$unwired $fn" ;; esac
  fi
done
[ -z "$unwired" ] || { echo "FAIL V3.03: a function defined in output-compliance has no caller and is not a listed pre-existing finding:$unwired"; failures=1; }
echo "PRE-WIRE-001 (pre-existing, not blocking): defined with no caller: $PRE_WIRE"

# Fourth-audit corrections. Each is a fixture so the detector cannot regress silently.
f4="$fx/func5"; mkdir -p "$f4" && git -C "$f4" init -q && git -C "$f4" config user.email v@v.v && git -C "$f4" config user.name v
echo 'export const base = 1;' > "$f4/base.ts" && git -C "$f4" add . && git -C "$f4" commit -qm base
printf '%s\n' '// IIFE' 'export const gen = (function* () { yield 1; })();' > "$f4/iife.ts"
got4="$( . "$fx/all.sh"; cd "$f4" && func001_scan HEAD )"
printf '%s\n' "$got4" | grep -qF 'FAIL FUNC-001: iife.ts:2:' || { echo "FAIL V3.03: FUNC-001 accepts IIFE as a reason, which the rule does not allow: $got4"; failures=1; }
got4b="$( . "$fx/all.sh"; cd "$f4" && func001_scan nosuchref )"
printf '%s\n' "$got4b" | grep -qF 'NOT VERIFIED FUNC-001: base nosuchref does not resolve' || { echo "FAIL V3.03: FUNC-001 passes silently when the base does not resolve: $got4b"; failures=1; }
dp="$fx/dev3"; mkdir -p "$dp/guias"; printf '# LIB-02\nFixture: ../demo-cli\n' > "$dp/guias/g.md"
printf '# Report\n\nDEVIATION: guias/g.md cites ../demo-cli-old; the path is ../demo-cli-old.\n' > "$dp/rep.md"
gotdp="$( . "$fx/all.sh"; fixture_deviation_check "$dp" guias/g.md rep.md )"
printf '%s\n' "$gotdp" | grep -qF 'FAIL DEVIATION-001: guias/g.md: the path ../demo-cli does not resolve' || { echo "FAIL V3.03: DEVIATION-001 accepts ../demo-cli-old as a declaration of ../demo-cli: $gotdp"; failures=1; }
dr3="$fx/dec3"; mkdir -p "$dr3/docs/decisions"
printf '%s\n' '# ADR' 'Esta decisión precede a la implementación de `src/a.ts`.' > "$dr3/docs/decisions/es.md"
gotdr3="$( . "$fx/all.sh"; decision_order_check "$dr3" docs/decisions/es.md src/a.ts )"
printf '%s\n' "$gotdr3" | grep -q 'DEC-004' || { echo "FAIL V3.03: DEC-004 does not trigger on the Spanish order claim: $gotdr3"; failures=1; }
fk="$fx/field2"; mkdir -p "$fk/contracts" "$fk/docs/decisions"
printf '%s\n' '{' '  "order-id": "string",' '  "amount": 1' '}' > "$fk/contracts/charge.json"
printf '%s\n' '# ADR' 'Source: `contracts/charge.json`.' '' '## Deviations' '' '- amount: matches.' > "$fk/docs/decisions/h.md"
gotfk="$( . "$fx/all.sh"; decision_field_check "$fk" docs/decisions/h.md )"
printf '%s\n' "$gotfk" | grep -qF 'FAIL DEC-005: docs/decisions/h.md:1: field "order-id"' || { echo "FAIL V3.03: DEC-005 skips a hyphenated field name: $gotfk"; failures=1; }


# Fifth-audit corrections. Each is a fixture; the wiring guard above runs on the real repository.
sr2="$fx/srp2"; mkdir -p "$sr2/src"
printf '%s\n' 'export const validateHeader = (h: string[]): boolean => h.length > 0;' 'export const readRows = (t: string): string[] => { const out: string[] = []; for (const ch of t) { out.push(ch.charAt(0)); } if (!validateHeader(out)) { return []; } return out; };' 'export const mapRows = (r: string[]) => r.map((x) => x.trim());' > "$sr2/src/csv-trio.ts"
gots2="$( . "$fx/all.sh"; srp_unit_check "$sr2" src/csv-trio.ts )"
printf '%s\n' "$gots2" | grep -qF 'FAIL SRP-001: src/csv-trio.ts:' && printf '%s\n' "$gots2" | grep -qF 'text parsing' && printf '%s\n' "$gots2" | grep -qF 'row mapping' && printf '%s\n' "$gots2" | grep -qF 'manifest or contract validation' || { echo "FAIL V3.03: SRP-001 does not list the tokenizer, validation, and mapping unit without an await: $gots2"; failures=1; }
tp="$fx/typed"; mkdir -p "$tp/src"; printf '%s\n' 'type Handler = (x: number) => number;' 'export const handler: Handler = (x) => x;' > "$tp/src/handler.ts"
gottp="$( . "$fx/all.sh"; cd "$tp" && changed_paths="src/handler.ts" type001_scan )"
printf '%s\n' "$gottp" | grep -qF 'FAIL TYPE-001: src/handler.ts' || { echo "FAIL V3.03: TYPE-001 misses a typed const arrow in a file that declares a type: $gottp"; failures=1; }
fa="$fx/args"; mkdir -p "$fa" && git -C "$fa" init -q && git -C "$fa" config user.email v@v.v && git -C "$fa" config user.name v
echo 'export const base = 1;' > "$fa/base.ts" && git -C "$fa" add . && git -C "$fa" commit -qm base
printf '%s\n' '// the arguments list is documented' 'export const g = function () { return 1; };' > "$fa/loose.ts"
printf '%s\n' '// uses arguments to read the variadic input' 'export const h = function () { return arguments.length; };' > "$fa/named.ts"
gotfa="$( . "$fx/all.sh"; cd "$fa" && func001_scan HEAD )"
printf '%s\n' "$gotfa" | grep -qF 'FAIL FUNC-001: loose.ts:2:' || { echo "FAIL V3.03: FUNC-001 accepts a comment that names arguments without stating the reason: $gotfa"; failures=1; }
printf '%s\n' "$gotfa" | grep -q 'named.ts' && { echo "FAIL V3.03: FUNC-001 fails the comment that states the arguments reason: $gotfa"; failures=1; }
dq="$fx/dev4"; mkdir -p "$dq/guias"; printf '# LIB-02\nFixture: ../demo-cli\n' > "$dq/guias/g.md"
printf '# Report\n\nDEVIATION: guias/g.md cites ../demo-cli.\n' > "$dq/rep.md"
gotdq="$( . "$fx/all.sh"; fixture_deviation_check "$dq" guias/g.md rep.md )"
[ -z "$gotdq" ] || { echo "FAIL V3.03: DEVIATION-001 rejects a declaration with a sentence-final period: $gotdq"; failures=1; }
fj="$fx/field3"; mkdir -p "$fj/contracts" "$fj/docs/decisions"
printf '%s\n' '{' '  "$schema": "https://json-schema.org/draft/2020-12/schema",' '  "order-id": { "minLength": 1 }' '}' > "$fj/contracts/schema.json"
printf '%s\n' '# ADR' 'Source: `contracts/schema.json`.' '' '## Deviations' '' '- order-id: matches.' > "$fj/docs/decisions/k.md"
gotfj="$( . "$fx/all.sh"; decision_field_check "$fj" docs/decisions/k.md )"
[ -z "$gotfj" ] || { echo "FAIL V3.03: DEC-005 treats a JSON Schema keyword as a field: $gotfj"; failures=1; }
dp2="$fx/dec5"; mkdir -p "$dp2/docs/decisions" "$dp2/docs/api"
printf '%s\n' '# ADR' 'The public API is described in `docs/api/spec.json`.' > "$dp2/docs/decisions/nocontract.md"
gotdp2="$( . "$fx/all.sh"; decision_deviation_check "$dp2" docs/decisions/nocontract.md )"
printf '%s\n' "$gotdp2" | grep -qF 'FAIL DEC-003: docs/decisions/nocontract.md:1:' || { echo "FAIL V3.03: DEC-003 does not trigger on a cited JSON contract path: $gotdp2"; failures=1; }
fl2="$fx/floor4"; mkdir -p "$fl2/src"; printf '%s\n' 'const m = import.meta.main;' > "$fl2/src/cli.ts"
gotfl2="$( . "$fx/all.sh"; runtime_floor_check "$fl2" src/cli.ts 2>&1 )"
printf '%s\n' "$gotfl2" | grep -qF 'NOT VERIFIED FLOOR-001: package.json declares no engines.node floor' || { echo "FAIL V3.03: FLOOR-001 without package.json: $gotfl2"; failures=1; }
printf '%s\n' "$gotfl2" | grep -q 'No such file' && { echo "FAIL V3.03: FLOOR-001 leaks a shell error without package.json: $gotfl2"; failures=1; }
rm -rf "$fx"
echo "V3.03 behavioral fixtures removed"
[ "$failures" -eq 0 ] && echo "V3.03 PASS" || echo "V3.03 FAIL"
[ "$failures" -eq 0 ]
```

## V3.04 Regression — A Learning-Cycle Audit Converges (M-133)

Each class below is reproduced by a fixture: a called detector missing from a fixture extract, a fixture directory left
behind after a failure, and a finding repeated across runs because one fix did not search its surrounding surfaces. Canonical anchor: A learning-cycle audit converges (M-133). The check is
`CONVERGE-001`. It runs on the repository and on a defective and a compliant fixture, in a temporary directory
outside the repository, removed by a trap on exit.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
need() {
  grep -qF -- "$2" "$root/$1" || { echo "FAIL V3.04: $1 does not carry $3"; failures=1; }
}

# The anchor is read from the registry, its single source: a copy held here drifted from the registry and this
# gate failed on a tree that V2.32 accepts (audit A-1).
m133_anchor="$(grep -E '^\| M-133 \|' "$root/references/mandatory-rules.md" | awk -F'|' '{print $5}' | sed 's/`//g; s/^[[:space:]]*//; s/[[:space:]]*$//')"
[ -n "$m133_anchor" ] || { echo "FAIL V3.04: references/mandatory-rules.md carries no M-133 anchor"; failures=1; }

need AGENTS.md "$m133_anchor" "the canonical M-133 wording"
need references/mandatory-rules.md '| M-133 |' "the M-133 registry row"
need references/system-workflow-regression-matrix.md '| R-210 |' "the R-210 regression row"
need workflows/task-to-code.md "$m133_anchor" "the convergence step of the learning cycle"

# CONVERGE-001 (a): every function the sweep calls is defined in the unit. $1 = output-compliance file.
converge_calls_check() {
  # zsh does not split the unquoted words the checks rely on; the check refuses to run under zsh (as the sweep does).
  if [ -n "${ZSH_VERSION:-}" ]; then echo "NOT VERIFIED CONVERGE-001: run under POSIX sh, not zsh"; return 0; fi
  defs="$(grep -oE '^[a-z][a-z0-9_]*\(\) \{' "$1" | sed 's/() {//')"
  printf '%s\n' "$defs" | grep -qxF sweep_run ||
    echo "FAIL CONVERGE-001: $1: sweep_run is defined nowhere in the unit, so the sweep cannot report a failing detector (M-133)"
  body="$(sed -n '/^project_safety_sweep() {/,/^}/p' "$1" | grep -v '^[[:space:]]*#')"
  # The wrapper consumes the space that precedes the detector name, so its prefix is removed before the names are read.
  calls="$(printf '%s\n' "$body" | sed 's/sweep_run //g' |
    grep -oE '(^|[ ;|&(]|do |then |else )[a-z][a-z0-9]*(_[a-z0-9]+)+( |$)' |
    sed -E 's/^(do |then |else )?[ ;|&(]*//; s/ *$//' | sort -u)"
  for c in $calls; do
    printf '%s\n' "$defs" | grep -qxF "$c" ||
      echo "FAIL CONVERGE-001: $1: the sweep calls $c, which is defined nowhere in the unit (M-133)"
  done
  # No detector call stays outside sweep_run: a quoted string and a wrapped call are removed, and a name that is left is a bare call.
  bare="$(printf '%s\n' "$body" | sed -E 's/"[^"]*"//g; s/sweep_run [a-z][a-z0-9_]*//g' |
    grep -oE '(^|[ ;|&(]|do |then |else )[a-z][a-z0-9]*(_[a-z0-9]+)*_(check|scan)( |$)' |
    sed -E 's/^(do |then |else )?[ ;|&(]*//; s/ *$//' | sort -u)"
  for c in $bare; do
    echo "FAIL CONVERGE-001: $1: the sweep calls $c without sweep_run, so a failure inside it is silent (M-133)"
  done
}

# CONVERGE-001 (b): every fixture directory is removed on exit by a trap. $1 = validation file.
converge_trap_check() {
  grep -nE '^[[:space:]]*[A-Za-z_][A-Za-z0-9_]*="?\$\(mktemp -d' "$1" | while IFS= read -r hit; do
    ln="${hit%%:*}"
    var="$(printf '%s' "${hit#*:}" | sed -E 's/^[[:space:]]*//; s/=.*//')"
    lo=$((ln-2)); [ "$lo" -lt 1 ] && lo=1
    sed -n "${lo},$((ln+2))p" "$1" | grep -E '^[[:space:]]*trap .*rm -rf.*EXIT' | grep -qF "\$$var" ||
      echo "FAIL CONVERGE-001: $1:$ln: the directory in $var is created with no trap that removes it on exit (M-133)"
  done
}

converge_calls_check "$root/workflows/output-compliance.md"
converge_trap_check "$root/workflows/system-validation.md"

fx="$(mktemp -d "${TMPDIR:-/tmp}/v304.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
# Defective fixture: the sweep calls a function nobody defines, and a fixture has no trap.
printf '%s\n' 'sweep_run() {' '  "$@"' '}' 'zz_defined_check() {' '  echo x' '}' 'project_safety_sweep() {' '  sweep_run zz_defined_check .' '  sweep_run zz_missing_check .' '}' > "$fx/bad.md"
printf '%s\n' 'sweep_run() {' '  "$@"' '}' 'zz_defined_check() {' '  echo x' '}' 'project_safety_sweep() {' '  sweep_run zz_defined_check .' '}' > "$fx/good.md"
printf '%s\n' 'sweep_run() {' '  "$@"' '}' 'zz_defined_check() {' '  echo x' '}' 'project_safety_sweep() {' '  sweep_run zz_defined_check .' '  zz_defined_check .' '}' > "$fx/bare.md"
printf '%s\n' 'zz_defined_check() {' '  echo x' '}' 'project_safety_sweep() {' '  sweep_run zz_defined_check .' '}' > "$fx/nowrapper.md"
gotc="$(converge_calls_check "$fx/bad.md")"
printf '%s\n' "$gotc" | grep -qF 'the sweep calls zz_missing_check, which is defined nowhere' || { echo "FAIL V3.04: CONVERGE-001 does not report the undefined call behind sweep_run: $gotc"; failures=1; }
gotg="$(converge_calls_check "$fx/good.md")"
[ -z "$gotg" ] || { echo "FAIL V3.04: CONVERGE-001 reports the compliant sweep: $gotg"; failures=1; }
gotb="$(converge_calls_check "$fx/bare.md")"
printf '%s\n' "$gotb" | grep -qF 'the sweep calls zz_defined_check without sweep_run' || { echo "FAIL V3.04: CONVERGE-001 does not report a bare call: $gotb"; failures=1; }
gotn="$(converge_calls_check "$fx/nowrapper.md")"
printf '%s\n' "$gotn" | grep -qF 'sweep_run is defined nowhere' || { echo "FAIL V3.04: CONVERGE-001 does not report a missing wrapper: $gotn"; failures=1; }
printf '%s\n' 'fx="$(mktemp -d "${TMPDIR:-/tmp}/x.XXXXXX")"' 'echo run' > "$fx/notrap.sh"
printf '%s\n' 'fx="$(mktemp -d "${TMPDIR:-/tmp}/x.XXXXXX")"' "trap 'rm -rf \"\$fx\"' EXIT" 'echo run' > "$fx/trap.sh"
printf '%s\n' 'fx="$(mktemp -d "${TMPDIR:-/tmp}/x.XXXXXX")"' '' '' "trap 'rm -rf \"\$fx\"' EXIT" 'echo run' > "$fx/plus3.sh"
gotp3="$(converge_trap_check "$fx/plus3.sh")"
printf '%s\n' "$gotp3" | grep -qF 'FAIL CONVERGE-001' || { echo "FAIL V3.04: CONVERGE-001 accepts a trap on line +3: $gotp3"; failures=1; }
gott="$(converge_trap_check "$fx/notrap.sh")"
printf '%s\n' "$gott" | grep -qF 'FAIL CONVERGE-001' || { echo "FAIL V3.04: CONVERGE-001 accepts a fixture directory with no trap: $gott"; failures=1; }
gottp="$(converge_trap_check "$fx/trap.sh")"
[ -z "$gottp" ] || { echo "FAIL V3.04: CONVERGE-001 rejects a fixture directory with a trap: $gottp"; failures=1; }

# The repository itself: no undefined sweep call, and every fixture directory has a trap.
rc1="$(converge_calls_check "$root/workflows/output-compliance.md")"
[ -z "$rc1" ] || { echo "FAIL V3.04: the sweep calls undefined functions: $rc1"; failures=1; }
rc2="$(converge_trap_check "$root/workflows/system-validation.md")"
[ -z "$rc2" ] || { echo "FAIL V3.04: fixture directories without a trap: $rc2"; failures=1; }

rm -rf "$fx"
echo "V3.04 behavioral fixtures removed"
[ "$failures" -eq 0 ] && echo "V3.04 PASS" || echo "V3.04 FAIL"
[ "$failures" -eq 0 ]
```

## V3.05 Regression — Path and Branch Claims Read as Claims, Not Prose (M-110, M-127)

The detectors ARTIFACT-001 and GIT-001 flagged prose, quoted code, and shell operands as claims: a bare `../` or
`~/`, a bare absolute prefix, a `docs/` directory, a `refs/heads/...` name, a URL path segment read as a branch, a
branch keyword inside another word, a branch keyword on another line than its token, the word `head` in prose, a
runtime `$` path, a Markdown table row, a sentence-final period, a URL line that hides a real climbing citation,
fixture code inside a fenced block, and a file a script writes at run time. Each class is
reproduced below, together with the real claim that must still fail. The detectors are in `workflows/output-compliance.md`; the fixtures are created in a
temporary directory outside the repository, removed by a trap on exit.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
fx="$(mktemp -d "${TMPDIR:-/tmp}/v305.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
oc="$root/workflows/output-compliance.md"
sed -n '/^bounded() {/,/^}/p' "$oc" > "$fx/bd.sh"
sed -n '/^artifact_path_check() {/,/^}/p' "$oc" > "$fx/art.sh"
sed -n '/^git_claim_check() {/,/^}/p' "$oc" > "$fx/git.sh"
sh -n "$fx/bd.sh" && sh -n "$fx/art.sh" && sh -n "$fx/git.sh" || { echo "FAIL V3.05: the detectors do not parse"; failures=1; }

# ARTIFACT-001: prose with a bare "../", "~/", or "/Users/" is not a claim; a shell operand is not a citation;
# a fenced code block is quoted code, not a claim.
a="$fx/prose"; mkdir -p "$a"
printf '%s\n' 'A path that climbs with `../` or starts at `~/` is checked. A bare `/Users/` prefix names no file.' > "$a/bare.md"
printf '%s\n' '```sh' 'printf x > "$dir/out.json"' 'grep -qF "FAIL ARTIFACT-001: ../demo-backend" file' '```' > "$a/operand.md"
printf '%s\n' 'sed -n "s|x|../outside/y|p" notes.md' > "$a/cmdline.md"
gota="$( . "$fx/art.sh"; artifact_path_check "$a" bare.md operand.md cmdline.md )"
printf '%s\n' "$gota" | grep -qE 'bare\.md|operand\.md|cmdline\.md' && { echo "FAIL V3.05: ARTIFACT-001 flags bare prefixes, a shell operand, a fenced block, or a command line: $gota"; failures=1; }

# ARTIFACT-001: a URL token is not a path, and a real climbing citation on the same line still fails (audit A-2).
printf '%s\n' 'See https://example.com/docs and ../secret/notes.txt for the source.' > "$a/urlpath.md"
printf '%s\n' 'The guide is at https://example.com/docs/guide.md and is public.' > "$a/urlonly.md"
gotu="$( . "$fx/art.sh"; artifact_path_check "$a" urlpath.md urlonly.md )"
printf '%s\n' "$gotu" | grep -qF 'FAIL ARTIFACT-001: urlpath.md:1: ../secret/notes.txt' || { echo "FAIL V3.05: ARTIFACT-001 skips a climbing citation on a line that holds a URL: $gotu"; failures=1; }
printf '%s\n' "$gotu" | grep -qF 'urlonly.md' && { echo "FAIL V3.05: ARTIFACT-001 flags a URL as a path: $gotu"; failures=1; }

# ARTIFACT-001: prose that mentions a runtime `$` path is read, and a runtime path is not a citation; prose that
# mentions a command mid-sentence is still read, so a climbing citation on that line still fails.
printf '%s\n' 'The receipt is written to $UPLOAD_DIR/receipts.json and the source is ../reference/source.md.' 'The audit found a grep -q check in ../reference/notes.md before the fix.' > "$a/varprose.md"
gotv="$( . "$fx/art.sh"; artifact_path_check "$a" varprose.md )"
printf '%s\n' "$gotv" | grep -qF 'UPLOAD_DIR/receipts.json' && { echo "FAIL V3.05: ARTIFACT-001 flags a runtime \$ path in prose: $gotv"; failures=1; }
printf '%s\n' "$gotv" | grep -qF 'FAIL ARTIFACT-001: varprose.md:1: ../reference/source.md' || { echo "FAIL V3.05: ARTIFACT-001 skips a climbing citation on a prose line that mentions a \$ path: $gotv"; failures=1; }
printf '%s\n' "$gotv" | grep -qF 'FAIL ARTIFACT-001: varprose.md:2: ../reference/notes.md' || { echo "FAIL V3.05: ARTIFACT-001 misses a climbing citation on a prose line that mentions a command: $gotv"; failures=1; }

# ARTIFACT-001: a climbing, home, or absolute citation in prose still FAILs.
c="$fx/claim"; mkdir -p "$c"
printf '%s\n' 'The result is in ../demo-backend/src/app.ts for review.' 'The notes are at ~/notes.txt for the operator.' 'The build log is /Users/x/build/log.txt.' '| R-160 | a document that cites ../outside/result.json is checked |' > "$c/claim.md"
gotc="$( . "$fx/art.sh"; artifact_path_check "$c" claim.md )"
printf '%s\n' "$gotc" | grep -qF 'FAIL ARTIFACT-001: claim.md:1: ../demo-backend' || { echo "FAIL V3.05: ARTIFACT-001 misses a climbing citation in prose: $gotc"; failures=1; }
printf '%s\n' "$gotc" | grep -qF 'FAIL ARTIFACT-001: claim.md:2:' || { echo "FAIL V3.05: ARTIFACT-001 misses a home citation in prose: $gotc"; failures=1; }
printf '%s\n' "$gotc" | grep -qF 'FAIL ARTIFACT-001: claim.md:3: /Users/x/build/log.txt' || { echo "FAIL V3.05: ARTIFACT-001 misses an absolute citation in prose: $gotc"; failures=1; }
printf '%s\n' "$gotc" | grep -qF 'FAIL ARTIFACT-001: claim.md:4: ../outside/result.json' || { echo "FAIL V3.05: ARTIFACT-001 skips a citation in a table row because it starts with a pipe: $gotc"; failures=1; }

# ARTIFACT-001: the sentence period after a path is punctuation, not part of the token, and the path is reported once.
printf '%s\n' 'The build log is /Users/x/build/log.txt.' > "$c/period.md"
gotp="$( . "$fx/art.sh"; artifact_path_check "$c" period.md )"
[ "$(printf '%s\n' "$gotp" | grep -cF 'FAIL ARTIFACT-001: period.md:1:')" -eq 1 ] || { echo "FAIL V3.05: ARTIFACT-001 reports a sentence-final path more than once: $gotp"; failures=1; }
printf '%s\n' "$gotp" | grep -qF 'log.txt.' && { echo "FAIL V3.05: ARTIFACT-001 keeps the sentence period in the token: $gotp"; failures=1; }

# GIT-001: a missing branch in branch context fails; a directory, refs/heads, a keyword inside another word, the
# word "head" in prose, and fixture code in a fenced block never claim a branch.
g="$fx/repo"; mkdir -p "$g/docs/decisions"
git -C "$g" init -q && git -C "$g" config user.email v@v.v && git -C "$g" config user.name v
echo x > "$g/docs/decisions/a.md" && git -C "$g" add . && git -C "$g" commit -qm base
printf '%s\n' '# Note' 'Stored in docs/decisions and refs/heads/main for the record.' > "$g/path.md"
printf '%s\n' '# Note' 'The work is on branch fix/does-not-exist, which is ready.' > "$g/branch.md"
printf '%s\n' 'That plan was drama, not delivery.' "| decisions | docs/adr/ | Decisions that only exist in someone's head |" > "$g/word.md"
printf '%s\n' '```sh' 'printf "on branch fix/nope" > out.md' 'grep -qF "branch fix/nope2" out.md' '```' > "$g/code.md"
printf '%s\n' '# Note' 'The work is on a branch, and the context is' 'task/design/repo for the record.' > "$g/split.md"
gote="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main path.md word.md code.md split.md )"
[ -z "$gote" ] || { echo "FAIL V3.05: GIT-001 flags a directory, refs/heads, a contained keyword, the word head, fenced code, or a split-line slash phrase: $gote"; failures=1; }
gotb="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main branch.md )"
printf '%s\n' "$gotb" | grep -qF 'FAIL GIT-001: branch.md:2: the cited branch fix/does-not-exist does not exist' || { echo "FAIL V3.05: GIT-001 misses a missing branch in branch context: $gotb"; failures=1; }

# The branch type list is closed and stated; a type it names is claimed, so a missing branch of that type fails.
printf '%s\n' '# Note' 'The work is on branch hotfix/urgent-missing, which is ready.' > "$g/hotfix.md"
goth="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main hotfix.md )"
printf '%s\n' "$goth" | grep -qF 'FAIL GIT-001: hotfix.md:2: the cited branch hotfix/urgent-missing does not exist' || { echo "FAIL V3.05: GIT-001 misses a missing branch of a listed type: $goth"; failures=1; }

# A token that names an existing path, or a document file, is a path and not a branch.
printf '%s\n' '# Guide' > "$g/docs/guide.md"
printf '%s\n' '# Note' 'The docs branch docs/guide.md is ready.' > "$g/pathtok.md"
printf '%s\n' '# Note' 'The docs branch docs/missing.md is pending.' > "$g/doctok.md"
gotpt="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main pathtok.md doctok.md )"
[ -z "$gotpt" ] || { echo "FAIL V3.05: GIT-001 reads an existing path or a document file as a branch: $gotpt"; failures=1; }

# The git ref HEAD claims a branch on its line, and the prose word head does not.
printf '%s\n' '# Note' 'The commit came from HEAD while fix/head-missing was checked out.' > "$g/headref.md"
printf '%s\n' '# Note' 'The commit came from head while fix/head-prose-missing was checked out.' > "$g/headprose.md"
gothd="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main headref.md )"
printf '%s\n' "$gothd" | grep -qF 'FAIL GIT-001: headref.md:2: the cited branch fix/head-missing does not exist' || { echo "FAIL V3.05: GIT-001 does not read the git ref HEAD as branch context: $gothd"; failures=1; }
gothp="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main headprose.md )"
[ -z "$gothp" ] || { echo "FAIL V3.05: GIT-001 reads the prose word head as the git ref HEAD: $gothp"; failures=1; }

# GIT-001: a URL path segment is not a branch, and a real branch token on the same line still fails (audit A-3).
printf '%s\n' '# Note' 'The branch documentation is at https://example.com/docs/feature/foo for the record.' > "$g/urlbranch.md"
printf '%s\n' '# Note' 'The branch fix/url-missing is documented at https://example.com/docs/feature/foo.' > "$g/urlreal.md"
gotub="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main urlbranch.md )"
[ -z "$gotub" ] || { echo "FAIL V3.05: GIT-001 reads a URL path segment as a branch: $gotub"; failures=1; }
gotur="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main urlreal.md )"
printf '%s\n' "$gotur" | grep -qF 'FAIL GIT-001: urlreal.md:2: the cited branch fix/url-missing does not exist' || { echo "FAIL V3.05: GIT-001 skips a real branch token on a line that holds a URL: $gotur"; failures=1; }

# A prose line that mentions a runtime `$` path is read, so the branch claim on it still fails.
printf '%s\n' '# Note' 'The job writes $UPLOAD_DIR/out.txt and names branch fix/still-missing.' > "$g/varprose.md"
gotw="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main varprose.md )"
printf '%s\n' "$gotw" | grep -qF 'FAIL GIT-001: varprose.md:2: the cited branch fix/still-missing does not exist' || { echo "FAIL V3.05: GIT-001 skips a branch claim on a prose line that mentions a \$ path: $gotw"; failures=1; }

# A flag is reported on the line that holds the token, and once (never on a blank line by window overlap).
printf '%s\n' '' 'The work is on branch fix/blank-gap, which is ready.' '' > "$g/gap.md"
gotg="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main gap.md )"
[ "$(printf '%s\n' "$gotg" | grep -cF 'FAIL GIT-001: gap.md:2: the cited branch fix/blank-gap does not exist')" -eq 1 ] || { echo "FAIL V3.05: GIT-001 reports the claim more than once or on the wrong line: $gotg"; failures=1; }

# A capitalized commit and an uppercase hex identifier are read.
printf '%s\n' 'Mentioned in Commit ABCD1234EF01 yesterday.' > "$g/up.md"
gotu="$( . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main up.md )"
printf '%s\n' "$gotu" | grep -qF 'FAIL GIT-001: up.md:1: the cited commit ABCD1234EF01 does not resolve' || { echo "FAIL V3.05: GIT-001 misses an uppercase or capitalized commit: $gotu"; failures=1; }

# M-54: the alarm bound is asserted with a dependency that never resolves: the call ends in a terminal state and
# the dependency's own completion marker is absent, so the outcome is an event, never a wall-clock measurement.
mkdir -p "$g/bin"; printf '%s\n' '#!/bin/sh' 'sleep 30' 'touch "$GIT_NEVER_MARKER"' 'exit 0' > "$g/bin/git"; chmod +x "$g/bin/git"
rm -f "$g/never-done"
gott="$( export PATH="$g/bin:$PATH" GIT_TIMEOUT_SECONDS=1 GIT_NEVER_MARKER="$g/never-done"; . "$fx/bd.sh"; . "$fx/git.sh"; git_claim_check "$g" main branch.md )"
printf '%s\n' "$gott" | grep -qF 'NOT VERIFIED GIT-001' || { echo "FAIL V3.05: the bounded git call does not end in a terminal state: $gott"; failures=1; }
[ ! -e "$g/never-done" ] || { echo "FAIL V3.05: the dependency reached its own completion, so the call was not cut by the bound"; failures=1; }

rm -rf "$fx"
echo "V3.05 behavioral fixtures removed"
[ "$failures" -eq 0 ] && echo "V3.05 PASS" || echo "V3.05 FAIL"
[ "$failures" -eq 0 ]
```

## V3.06 Regression — TYPE-001 Candidate Selection Anchored to the Declaration

`TYPE-001` selects candidate files with a regex that previously accepted a
leading alternation `(^|[[:space:]])`. That also matches after `//` or `*`, so
a comment containing `type <Identifier>` marked a pure runtime file as a
contract file: the candidate check claimed a contract where none existed and a
runtime `export const` was reported as a mixed declaration. The candidate regex
is now anchored with `^[[:space:]]*`. This regression runs the canonical
`type001_scan` on a temporary fixture and verifies both directions: the
comment-only file is silent, and a real type declaration mixed with runtime
behavior is still reported with `file:line`.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="$root/workflows/output-compliance.md"

command -v grep >/dev/null 2>&1 || { echo "NOT VERIFIED V3.06: grep is not available, the fixture was not run"; exit 2; }

fx="$(mktemp -d "${TMPDIR:-/tmp}/v306.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
sed -n '/^type001_scan() {/,/^}/p' "$oc" > "$fx/check.sh"
grep -q '^type001_scan() {' "$fx/check.sh" || { echo "FAIL V3.06: type001_scan is not defined in $oc"; failures=1; }
grep -qF "^[[:space:]]*(export[[:space:]]+)?(declare[[:space:]]+)?(interface|type|enum)" "$fx/check.sh" \
  || { echo "FAIL V3.06: the candidate regex is not anchored to the start of the line"; failures=1; }

(
  cd "$fx" || exit 1
  mkdir -p probe-comment real-contract

  # 1. A comment-only file is not a contract candidate, so it must be silent.
  printf '// The type Widget describes the widget payload\nexport const buildWidget = () => 1;\n' > probe-comment/runtime.ts
  out="$(cd "$fx" && changed_paths=probe-comment sh -c '. ./check.sh; type001_scan')"
  [ -z "$out" ] || { echo "FAIL V3.06: a comment containing 'type <Identifier>' was reported: $out"; exit 1; }

  # 2. A real declaration mixed with runtime behavior must still be reported with file:line.
  printf 'export interface FormatPriceOptions { locale: string; }\nexport const buildWidget = () => 1;\n' > real-contract/mixed.ts
  out="$(cd "$fx" && changed_paths=real-contract sh -c '. ./check.sh; type001_scan')"
  printf '%s\n' "$out" | grep -qF 'FAIL TYPE-001: real-contract/mixed.ts:2:export const buildWidget = () => 1;' \
    || { echo "FAIL V3.06: a real declaration with runtime behavior was not reported with file:line: $out"; exit 1; }
  exit 0
) || failures=1

rm -rf "$fx"
trap - EXIT
echo "V3.06 probe: fixtures in $fx were checked and are removed"
[ "$failures" -eq 0 ] && echo "V3.06 PASS" || echo "V3.06 FAIL"
[ "$failures" -eq 0 ]
```

## V3.07 Regression — TEST-004 Requires a Test for a Changed Behavioral Source

`TEST-001`/`TEST-002` iterate only over test files the change set creates or
modifies, so a behavioral fix with no test passed vacuously even though
`skills/implementation-recipes/SKILL.md` and `references/audit-pass-criteria.md`
require one. `TEST-004` closes that gap. This regression extracts the canonical
`test_presence_check` and verifies four cases on temporary fixtures: (1) a
changed behavioral source with no test is `FAIL` with `file:line`; (2) a
co-located test makes it clean; (3) a test that imports the module makes it
clean; (4) a manifest waiver exempts a named file. Type-only and barrel files
are never flagged.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="$root/workflows/output-compliance.md"

command -v grep >/dev/null 2>&1 || { echo "NOT VERIFIED V3.07: grep is not available, the fixture was not run"; exit 2; }

fx="$(mktemp -d "${TMPDIR:-/tmp}/v307.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
sed -n '/^test_presence_check() {/,/^}/p' "$oc" > "$fx/check.sh"
grep -q '^test_presence_check() {' "$fx/check.sh" || { echo "FAIL V3.07: test_presence_check is not defined in $oc"; failures=1; }

(
  cd "$fx" || exit 1
  mkdir -p src/components
  printf 'export const formatPrice = (n: number) => String(n);\n' > src/components/format-price.ts
  . "$fx/check.sh" || exit 1

  # 1. No test in the change set -> FAIL with file:line.
  out=$(test_presence_check . src/components/format-price.ts --)
  printf '%s\n' "$out" | grep -qF 'FAIL TEST-004: src/components/format-price.ts:1:' \
    || { echo "FAIL V3.07: a behavioral source with no test was not reported: $out"; exit 1; }

  # 2. A co-located test in the change set -> clean.
  printf "import { test } from 'vitest';\n" > src/components/format-price.test.ts
  out=$(test_presence_check . src/components/format-price.ts -- src/components/format-price.test.ts)
  [ -z "$out" ] || { echo "FAIL V3.07: a co-located test did not clear the finding: $out"; exit 1; }
  rm -f src/components/format-price.test.ts

  # 3. A test in another folder that imports the module -> clean.
  printf "import { formatPrice } from './format-price';\n" > src/other.test.ts
  out=$(test_presence_check . src/components/format-price.ts -- src/other.test.ts)
  [ -z "$out" ] || { echo "FAIL V3.07: an importing test did not clear the finding: $out"; exit 1; }
  rm -f src/other.test.ts

  # 4. An explicit manifest waiver -> clean.
  printf 'TEST-004-WAIVER: src/components/format-price.ts\n' > scope.txt
  out=$(SCOPE_MANIFEST=scope.txt test_presence_check . src/components/format-price.ts --)
  [ -z "$out" ] || { echo "FAIL V3.07: the manifest waiver did not clear the finding: $out"; exit 1; }

  # 5. A type-only file and a barrel file are never flagged.
  printf 'export interface Price { value: number }\n' > src/components/price.types.ts
  printf "export { formatPrice } from './format-price';\n" > src/components/index.ts
  out=$(test_presence_check . src/components/price.types.ts src/components/index.ts --)
  [ -z "$out" ] || { echo "FAIL V3.07: a type-only or barrel file was reported: $out"; exit 1; }
  exit 0
) || failures=1

rm -rf "$fx"
trap - EXIT
echo "V3.07 probe: fixtures in $fx were checked and are removed"
[ "$failures" -eq 0 ] && echo "V3.07 PASS" || echo "V3.07 FAIL"
[ "$failures" -eq 0 ]
```

## V3.08 Regression — rtl_project Recognizes the Android Manifest Spelling

Android declares RTL support as `android:supportsRtl` (lower-case `l`). The
`rtl_project` gate previously matched only `supportsRTL`, so an Android-only RTL
project was classified as non-RTL and `i18n_direction_check` /
`i18n_rtl_test_check` silently skipped files the I18N scope says are read. This
regression extracts the canonical `rtl_project` and verifies that both an
Android-only manifest and a TypeScript `I18nManager` marker are recognized.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="$root/workflows/output-compliance.md"

command -v grep >/dev/null 2>&1 || { echo "NOT VERIFIED V3.08: grep is not available, the fixture was not run"; exit 2; }

fx="$(mktemp -d "${TMPDIR:-/tmp}/v308.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
sed -n '/^rtl_project() {/,/^}/p' "$oc" > "$fx/check.sh"
grep -q '^rtl_project() {' "$fx/check.sh" || { echo "FAIL V3.08: rtl_project is not defined in $oc"; failures=1; }
grep -qF 'supportsRtl' "$fx/check.sh" || { echo "FAIL V3.08: the Android supportsRtl spelling is absent from rtl_project"; failures=1; }
. "$fx/check.sh" || exit 1

mkdir -p "$fx/android-only" "$fx/ts-only" "$fx/no-rtl"
printf '<manifest>\n  <application android:supportsRtl="true" />\n</manifest>\n' > "$fx/android-only/AndroidManifest.xml"
printf "import { I18nManager } from 'react-native';\nexport const rtl = I18nManager.isRTL;\n" > "$fx/ts-only/direction.ts"
printf 'export const rtl = false;\n' > "$fx/no-rtl/plain.ts"

r1=$(rtl_project "$fx/android-only")
[ -n "$r1" ] || { echo "FAIL V3.08: an Android-only supportsRtl project was not recognized"; failures=1; }
r2=$(rtl_project "$fx/ts-only")
[ -n "$r2" ] || { echo "FAIL V3.08: a TypeScript I18nManager project was not recognized"; failures=1; }
r3=$(rtl_project "$fx/no-rtl")
[ -z "$r3" ] || { echo "FAIL V3.08: a non-RTL project was classified as RTL: $r3"; failures=1; }

rm -rf "$fx"
trap - EXIT
echo "V3.08 probe: fixtures in $fx were checked and are removed"
[ "$failures" -eq 0 ] && echo "V3.08 PASS" || echo "V3.08 FAIL"
[ "$failures" -eq 0 ]
```

## V3.09 Regression — GATE-001 Filters the Install Line, Not Its Path

GATE-001 previously piped grep output through
`grep -viE '...gate|package|approval...'`, which matched the file path as well as
the content. An `npm install` instruction in a file whose *path* contained `gate`
or `package` was suppressed, so a real bypass in `workflows/dependency-gate.md`
went unreported. The filter now lowercases only the content after the
`path:line:` prefix. This regression asserts both directions.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="$root/workflows/output-compliance.md"

command -v grep >/dev/null 2>&1 || { echo "NOT VERIFIED V3.09: grep is not available, the fixture was not run"; exit 2; }

fx="$(mktemp -d "${TMPDIR:-/tmp}/v309.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
sed -n '/^### GATE-001 /,/^```$/p' "$oc" | sed -n '/^```sh$/,/^```$/p' | sed '1d;$d' > "$fx/gate.sh"
grep -qF 'sub(/^[^:]*:[0-9]+:/' "$fx/gate.sh" \
  || { echo "FAIL V3.09: GATE-001 does not strip the path:line: prefix before filtering"; failures=1; }

(
  cd "$fx" || exit 1
  mkdir -p workflows
  printf '# Gate\n\n`npm install date-fns`\n' > workflows/dependency-gate.md
  printf '# Approved\n\nRun `npm install date-fns` only after approval\n' > workflows/approved.md

  out=$(sh gate.sh)
  printf '%s\n' "$out" | grep -qF 'dependency-gate.md' \
    || { echo "FAIL V3.09: an install line in a path containing 'gate' was suppressed: $out"; exit 1; }
  printf '%s\n' "$out" | grep -qF 'approved.md' \
    && { echo "FAIL V3.09: an approved install line was reported: $out"; exit 1; }
  exit 0
) || failures=1

rm -rf "$fx"
trap - EXIT
echo "V3.09 probe: fixtures in $fx were checked and are removed"
[ "$failures" -eq 0 ] && echo "V3.09 PASS" || echo "V3.09 FAIL"
[ "$failures" -eq 0 ]
```

## V3.10 Regression — DEC-001 Accepts the Canonical Zero-Selection Record

DEC-001 previously required a `| Pattern |` table for any record containing the
word "pattern". A canonical empty selection (`Design patterns: 0 selected`,
required by `references/design-patterns.md`) always contains that word and was
falsely failed. The check now exempts the exact empty-selection phrase from the
table requirement while keeping the SOLID checks. This regression asserts both
directions.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
oc="$root/workflows/output-compliance.md"

command -v grep >/dev/null 2>&1 || { echo "NOT VERIFIED V3.10: grep is not available, the fixture was not run"; exit 2; }

fx="$(mktemp -d "${TMPDIR:-/tmp}/v310.XXXXXX")"
trap 'rm -rf "$fx"' EXIT
sed -n '/^decision_record_check() {/,/^}/p' "$oc" > "$fx/check.sh"
grep -qF 'Design patterns: *0 selected' "$fx/check.sh" \
  || { echo "FAIL V3.10: the empty-selection exemption is absent from decision_record_check"; failures=1; }
. "$fx/check.sh" || { failures=1; }
dip_concrete_check() { :; }

mkdir -p "$fx/records"
printf '# Decision\n\nDesign patterns: 0 selected\n\nForces inspected: none.\n\n| Principle | Status | Note |\n|---|---|---|\n| SRP | NOT APPLICABLE | src/a.ts:1 keeps one responsibility |\n| OCP | NOT APPLICABLE | none |\n| LSP | NOT APPLICABLE | none |\n| ISP | NOT APPLICABLE | none |\n| DIP | NOT APPLICABLE | none |\n' > "$fx/records/empty.md"
printf '# Decision\n\nWe considered a pattern but did not record it.\n' > "$fx/records/invalid.md"

out=$(decision_record_check "$fx" records/empty.md)
[ -z "$out" ] || { echo "FAIL V3.10: the canonical zero-selection record was reported: $out"; failures=1; }
out=$(decision_record_check "$fx" records/invalid.md)
printf '%s\n' "$out" | grep -qF 'no pattern table names the selected patterns' \
  || { echo "FAIL V3.10: a record with no table and no empty-selection form was not reported: $out"; failures=1; }

rm -rf "$fx"
trap - EXIT
echo "V3.10 probe: fixtures in $fx were checked and are removed"
[ "$failures" -eq 0 ] && echo "V3.10 PASS" || echo "V3.10 FAIL"
[ "$failures" -eq 0 ]
```

## V3.11 Regression — Frontend Checklist Orders C0 Before C1

The frontend checklist in `references/project-creation-order.md` listed C1
(scaffold) before C0 (styling approach), contradicting the table in the same
reference and `workflows/project-initialization.md` ("step C0 ... is the first
step"). This regression asserts the checklist order and keeps mobile E0/E1 in
their correct order.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
p="$root/references/project-creation-order.md"

command -v grep >/dev/null 2>&1 || { echo "NOT VERIFIED V3.11: grep is not available, the fixture was not run"; exit 2; }

c0=$(grep -n '^- \[ \] C0 Styling approach' "$p" | head -n 1 | cut -d: -f1)
c1=$(grep -n '^- \[ \] C1 Repository' "$p" | head -n 1 | cut -d: -f1)
e0=$(grep -n '^- \[ \] E0 Styling approach' "$p" | head -n 1 | cut -d: -f1)
e1=$(grep -n '^- \[ \] E1 Project' "$p" | head -n 1 | cut -d: -f1)
[ -n "$c0" ] && [ -n "$c1" ] || { echo "FAIL V3.11: could not locate C0/C1 checklist lines"; failures=1; }
[ "$c0" -lt "$c1" ] 2>/dev/null || { echo "FAIL V3.11: C1 precedes C0 in the frontend checklist"; failures=1; }
[ -n "$e0" ] && [ -n "$e1" ] && [ "$e0" -lt "$e1" ] \
  || { echo "FAIL V3.11: mobile E0/E1 order is wrong"; failures=1; }

echo "V3.11 probe: C0 at line $c0, C1 at line $c1, E0 at line $e0, E1 at line $e1"
[ "$failures" -eq 0 ] && echo "V3.11 PASS" || echo "V3.11 FAIL"
[ "$failures" -eq 0 ]
```

## V3.12 Regression — SAFE-001 Recognizes Timeout Options, Not Substrings

SAFE-001 matched `signal|timeout|Timeout` anywhere in the call text, so a URL
query (`?timeout=never`), a comment (`/* timeout added later */`), or a header
name (`x-signaling`) was mistaken for an explicit timeout. This regression runs
the verbatim detector from `workflows/output-compliance.md` against those three
false-negative fixtures and against bounded, multiline, unclosed, and decoy
controls.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
p="$root/workflows/output-compliance.md"

command -v sh >/dev/null 2>&1 || { echo "NOT VERIFIED V3.12: sh is not available, no fixture was run"; exit 2; }
command -v mktemp >/dev/null 2>&1 || { echo "NOT VERIFIED V3.12: mktemp is not available, no fixture was run"; exit 2; }
fx=$(mktemp -d "${TMPDIR:-/tmp}/v312.XXXXXX") || { echo "NOT VERIFIED V3.12: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
mkdir -p "$fx/root"

sed -n '/^safe_timeout_check() {/,/^}/p' "$p" > "$fx/detector.sh"
printf 'safe_timeout_check "$@"\n' >> "$fx/detector.sh"
sh -n "$fx/detector.sh" || { echo "FAIL V3.12: extracted detector has a syntax error"; exit 1; }

printf 'const ac = new AbortController();\nfetch(url, { signal: ac.signal });\n' > "$fx/root/bounded.ts"
printf 'fetch(url);\n' > "$fx/root/plain.ts"
printf 'fetch("https://api.example.test/charges?timeout=never");\n' > "$fx/root/query.ts"
printf 'fetch(url /* timeout added later */);\n' > "$fx/root/comment.ts"
printf 'fetch(url, { headers: { "x-signaling": "1" } });\n' > "$fx/root/header.ts"
{
  printf 'fetch(url, {\n'
  i=1
  while [ "$i" -le 8 ]; do printf '  "x-%s": "v",\n' "$i"; i=$((i + 1)); done
  printf '  signal: ac.signal\n});\n'
} > "$fx/root/multiline.ts"
printf 'fetch(url, {\n  headers: { a: 1 }\n' > "$fx/root/unclosed.ts"
printf 'fetch(url, { headers: { "signal: ac.signal": "v" } });\n' > "$fx/root/decoy.ts"
printf 'fetch(url, {\n  /*\n   signal: fake\n  */\n  headers: { a: 1 }\n});\n' > "$fx/root/blockcomment.ts"

check() {
  name="$1"; want="$2"
  out=$(sh "$fx/detector.sh" "$fx/root" "$name.ts")
  case "$want:$out" in
    none:) ;;
    fail:FAIL\ SAFE-001:*) ;;
    nv:NOT\ VERIFIED\ SAFE-001:*) ;;
    *) printf 'FAIL V3.12: %s expected %s, got: %s\n' "$name" "$want" "${out:-<no finding>}"; failures=1 ;;
  esac
  printf 'V3.12 probe: %-12s %s\n' "$name" "${out:-<no finding>}"
}

check bounded none
check plain fail
check query fail
check comment fail
check header fail
check multiline none
check unclosed nv
check decoy fail
check blockcomment fail

[ "$failures" -eq 0 ] && echo "V3.12 PASS" || echo "V3.12 FAIL"
[ "$failures" -eq 0 ]
```

## V3.13 Regression — APPROVAL-001 Does Not Treat Technical Words as Approvals

`approval_citation_check` matched `permis`, `accept`, and `autoriz` as bare
substrings, so "requires permission", "Acceptance criteria", "must accept a
token", and "authorization header" were reported as unquoted approval claims.
This regression runs the verbatim detector from `workflows/output-compliance.md`
and keeps genuine claims (an unmistakable approval phrase, or a decision verb
with a human actor) detectable.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
p="$root/workflows/output-compliance.md"

command -v sh >/dev/null 2>&1 || { echo "NOT VERIFIED V3.13: sh is not available, no fixture was run"; exit 2; }
command -v mktemp >/dev/null 2>&1 || { echo "NOT VERIFIED V3.13: mktemp is not available, no fixture was run"; exit 2; }
fx=$(mktemp -d "${TMPDIR:-/tmp}/v313.XXXXXX") || { echo "NOT VERIFIED V3.13: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
mkdir -p "$fx/root"

sed -n '/^approval_citation_check() {/,/^}/p' "$p" > "$fx/detector.sh"
printf 'approval_citation_check "$@"\n' >> "$fx/detector.sh"
sh -n "$fx/detector.sh" || { echo "FAIL V3.13: extracted detector has a syntax error"; exit 1; }

cat > "$fx/root/technical.md" <<'DOC'
# Verification report

The endpoint requires permission to read the payment record.
Acceptance criteria were derived from the task card.
The service must accept a valid bearer token.
The OAuth authorization header is forwarded to the provider.
DOC
printf 'Aprobado por el revisor sin cita.\n' > "$fx/root/claim.md"
printf 'El usuario decidió la arquitectura sin cita.\n' > "$fx/root/actor.md"
printf 'El usuario aprobó "usar el adaptador existente" en turno 4.\n' > "$fx/root/quoted.md"

check() {
  name="$1"; want="$2"
  out=$(sh "$fx/detector.sh" "$fx/root" "$name.md")
  case "$want:$out" in
    none:) ;;
    line1:NOT\ VERIFIED\ APPROVAL-001:\ $name.md:1:*) ;;
    *) printf 'FAIL V3.13: %s expected %s, got: %s\n' "$name" "$want" "${out:-<no finding>}"; failures=1 ;;
  esac
  printf 'V3.13 probe: %-10s %s\n' "$name" "${out:-<no finding>}"
}

check technical none
check claim line1
check actor line1
check quoted none

[ "$failures" -eq 0 ] && echo "V3.13 PASS" || echo "V3.13 FAIL"
[ "$failures" -eq 0 ]
```

## V3.14 Regression — GUARANTEE-001 Skips Markdown Headings

`guarantee_entry_check` matched the guarantee keyword on any line, so a
section title such as `## Idempotency and replay safety` was reported as a
`NOT VERIFIED` guarantee claim even though a heading states no guarantee. This
regression runs the verbatim detector and asserts that only claim lines are
reported.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
p="$root/workflows/output-compliance.md"

command -v sh >/dev/null 2>&1 || { echo "NOT VERIFIED V3.14: sh is not available, no fixture was run"; exit 2; }
command -v mktemp >/dev/null 2>&1 || { echo "NOT VERIFIED V3.14: mktemp is not available, no fixture was run"; exit 2; }
fx=$(mktemp -d "${TMPDIR:-/tmp}/v314.XXXXXX") || { echo "NOT VERIFIED V3.14: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
mkdir -p "$fx/root"

sed -n '/^guarantee_entry_check() {/,/^}/p' "$p" > "$fx/detector.sh"
printf 'guarantee_entry_check "$@"\n' >> "$fx/detector.sh"
sh -n "$fx/detector.sh" || { echo "FAIL V3.14: extracted detector has a syntax error"; exit 1; }

cat > "$fx/root/heading.md" <<'DOC'
## Idempotency and replay safety

This section documents the retry policy.
DOC
cat > "$fx/root/mixed.md" <<'DOC'
## Idempotency and replay safety

The webhook guarantees a single charge.
DOC
printf 'The webhook guarantees a single charge through the POST /webhooks entry point, verified by webhook.test.ts.\n' > "$fx/root/compliant.md"

check() {
  name="$1"; want="$2"
  out=$(sh "$fx/detector.sh" "$fx/root" "$name.md")
  case "$want:$out" in
    none:) ;;
    line3:NOT\ VERIFIED\ GUARANTEE-001:\ $name.md:3:*) ;;
    *) printf 'FAIL V3.14: %s expected %s, got: %s\n' "$name" "$want" "${out:-<no finding>}"; failures=1 ;;
  esac
  printf 'V3.14 probe: %-10s %s\n' "$name" "${out:-<no finding>}"
}

check heading none
check mixed line3
check compliant none

[ "$failures" -eq 0 ] && echo "V3.14 PASS" || echo "V3.14 FAIL"
[ "$failures" -eq 0 ]
```

## V3.15 Regression — BOUND-001 Reports the Declared Bound's Line

`bound_test_check` emitted `$f:1:` for both findings, whatever line declared
the bound, so a project with the bound at line 17 received a misleading
`file:line`. The existing V2.79/V2.82/V2.96 fixtures all put the bound on line
1 and could not expose it. This regression runs the verbatim detector with the
bound deliberately off line 1.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
p="$root/workflows/output-compliance.md"

command -v sh >/dev/null 2>&1 || { echo "NOT VERIFIED V3.15: sh is not available, no fixture was run"; exit 2; }
command -v mktemp >/dev/null 2>&1 || { echo "NOT VERIFIED V3.15: mktemp is not available, no fixture was run"; exit 2; }
fx=$(mktemp -d "${TMPDIR:-/tmp}/v315.XXXXXX") || { echo "NOT VERIFIED V3.15: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
mkdir -p "$fx/src/db" "$fx/tests"

sed -n '/^bound_test_check() {/,/^}/p' "$p" > "$fx/detector.sh"
printf 'bound_test_check "$@"\n' >> "$fx/detector.sh"
sh -n "$fx/detector.sh" || { echo "FAIL V3.15: extracted detector has a syntax error"; exit 1; }

printf '%s\n' '// configuration module' 'import { open } from "./driver";' '' 'export const cfg = { busy_timeout: 5000 };' > "$fx/src/db/timed.ts"
printf '%s\n' 'import { cfg } from "../src/db/timed";' 'test("bounded", () => cfg);' > "$fx/tests/other.test.ts"
printf '%s\n' 'import { cfg } from "../src/db/timed";' 'test("hold", () => { new Promise(() => {}); cfg; });' > "$fx/tests/hold.test.ts"

d1=$(sh "$fx/detector.sh" "$fx" src/db/timed.ts -- tests/other.test.ts)
printf '%s\n' "$d1" | grep -qF 'FAIL BOUND-001: src/db/timed.ts:4: no test that imports timed holds the dependency' \
  || { printf 'FAIL V3.15: expected the bound line 4 for the no-hold case, got: %s\n' "${d1:-<none>}"; failures=1; }
d2=$(sh "$fx/detector.sh" "$fx" src/db/timed.ts -- tests/absent.test.ts)
printf '%s\n' "$d2" | grep -qF 'FAIL BOUND-001: src/db/timed.ts:4: a bound is declared, and no test imports timed' \
  || { printf 'FAIL V3.15: expected the bound line 4 for the no-importer case, got: %s\n' "${d2:-<none>}"; failures=1; }
d3=$(sh "$fx/detector.sh" "$fx" src/db/timed.ts -- tests/hold.test.ts)
[ -z "$d3" ] || { printf 'FAIL V3.15: holding twin reported: %s\n' "$d3"; failures=1; }

printf 'V3.15 probe: no-hold %s\n' "${d1:-<none>}"
printf 'V3.15 probe: no-import %s\n' "${d2:-<none>}"
printf 'V3.15 probe: holding %s\n' "${d3:-<no finding>}"
[ "$failures" -eq 0 ] && echo "V3.15 PASS" || echo "V3.15 FAIL"
[ "$failures" -eq 0 ]
```

## V3.16 Regression — SAFE-005 Reads Continuation Keys and CACHE-001 Matches Whole Decision Verbs

Two detector defects were confirmed by independent audit. `cache_partition_check`
used line-oriented `perl -ne`, so an unpartitioned cache key on a continuation
line escaped SAFE-005. `CACHE_DECISION_RE` used a `[A-Za-z]*` suffix, so `pay`
matched `payment`/`payable` in a display-only cache-key string and produced a
spurious CACHE-001 candidate. This regression exercises both corrected blocks
verbatim.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
p="$root/workflows/output-compliance.md"

command -v sh >/dev/null 2>&1 || { echo "NOT VERIFIED V3.16: sh is not available, no fixture was run"; exit 2; }
command -v mktemp >/dev/null 2>&1 || { echo "NOT VERIFIED V3.16: mktemp is not available, no fixture was run"; exit 2; }
fx=$(mktemp -d "${TMPDIR:-/tmp}/v316.XXXXXX") || { echo "NOT VERIFIED V3.16: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
mkdir -p "$fx/probes"

sed -n '/^cache_partition_check() {/,/^}/p' "$p" > "$fx/safe005.sh"
printf 'cache_partition_check "$@"\n' >> "$fx/safe005.sh"
sed -n '/^CACHE_READ_RE=/,/^}/p' "$p" > "$fx/cache001.sh"
printf 'cache_decision_check "$@"\n' >> "$fx/cache001.sh"
sh -n "$fx/safe005.sh" || { echo "FAIL V3.16: extracted SAFE-005 detector has a syntax error"; exit 1; }
sh -n "$fx/cache001.sh" || { echo "FAIL V3.16: extracted CACHE-001 detector has a syntax error"; exit 1; }

# --- SAFE-005: unpartitioned key on a continuation line must be found ---
printf '%s\n' 'const cache = {};' 'export function save() {' '  writeCache(' '    "settings-blob"' '  );' '}' > "$fx/probes/multiline-unpartitioned.js"
printf '%s\n' 'const cache = {};' 'export function save() {' '  writeCache(' '    "user-42-settings"' '  );' '}' > "$fx/probes/multiline-partitioned.js"
printf '%s\n' 'const cache = {};' 'export function save() {' '  writeCache("settings-blob");' '}' > "$fx/probes/singleline-unpartitioned.js"

s_multi=$(sh "$fx/safe005.sh" "$fx" probes/multiline-unpartitioned.js)
printf '%s\n' "$s_multi" | grep -q 'FAIL SAFE-005: probes/multiline-unpartitioned.js:[0-9]*: cache key "settings-blob" has no identity partition' \
  || { printf 'FAIL V3.16: SAFE-005 missed the continuation-line key, got: %s\n' "${s_multi:-<none>}"; failures=1; }
s_part=$(sh "$fx/safe005.sh" "$fx" probes/multiline-partitioned.js)
[ -z "$s_part" ] || { printf 'FAIL V3.16: SAFE-005 flagged a partitioned continuation key: %s\n' "$s_part"; failures=1; }
s_single=$(sh "$fx/safe005.sh" "$fx" probes/singleline-unpartitioned.js)
printf '%s\n' "$s_single" | grep -q 'FAIL SAFE-005:' \
  || { printf 'FAIL V3.16: SAFE-005 no longer detects the single-line key: %s\n' "${s_single:-<none>}"; failures=1; }

# --- CACHE-001: display-only noun key must be silent; a decision verb must emit ---
printf '%s\n' 'const cache = new Map();' 'export function render() {' '  return cache.get("saved-payment-methods");' '}' > "$fx/probes/display-only.js"
printf '%s\n' 'const cache = new Map();' 'export async function run() {' '  await charge(100);' '  return cache.get("cart");' '}' > "$fx/probes/decision.js"

c_disp=$(sh "$fx/cache001.sh" "$fx" probes/display-only.js)
[ -z "$c_disp" ] || { printf 'FAIL V3.16: CACHE-001 flagged a display-only payment key: %s\n' "$c_disp"; failures=1; }
c_dec=$(sh "$fx/cache001.sh" "$fx" probes/decision.js)
printf '%s\n' "$c_dec" | grep -q 'NOT VERIFIED CACHE-001: probes/decision.js:[0-9]*:' \
  || { printf 'FAIL V3.16: CACHE-001 missed the real decision verb, got: %s\n' "${c_dec:-<none>}"; failures=1; }

printf 'V3.16 probe: SAFE-005 multiline %s\n' "${s_multi:-<none>}"
printf 'V3.16 probe: SAFE-005 partitioned %s\n' "${s_part:-<none>}"
printf 'V3.16 probe: CACHE-001 display %s\n' "${c_disp:-<none>}"
printf 'V3.16 probe: CACHE-001 decision %s\n' "${c_dec:-<none>}"
[ "$failures" -eq 0 ] && echo "V3.16 PASS" || echo "V3.16 FAIL"
[ "$failures" -eq 0 ]
```

## V3.17 Regression — I18N-001 and CONSUME-001 See Multi-line Default Locales

Independent audit confirmed both detectors used a line-bound `grep -nE`, so a
default locale on a continuation line (`,\n  locale: string = 'en-US'`) escaped
detection. This regression asserts a one-line signature and a multi-line
signature with the same default locale both produce a finding with the correct
`file:line`, for I18N-001 and for the CONSUME-001 consumed-file scan.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
p="$root/workflows/output-compliance.md"

command -v sh >/dev/null 2>&1 || { echo "NOT VERIFIED V3.17: sh is not available, no fixture was run"; exit 2; }
command -v perl >/dev/null 2>&1 || { echo "NOT VERIFIED V3.17: perl is not available, no fixture was run"; exit 2; }
command -v mktemp >/dev/null 2>&1 || { echo "NOT VERIFIED V3.17: mktemp is not available, no fixture was run"; exit 2; }
fx=$(mktemp -d "${TMPDIR:-/tmp}/v317.XXXXXX") || { echo "NOT VERIFIED V3.17: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
mkdir -p "$fx/src/shared" "$fx/src/features"

sed -n '/^i18n_default_locale_check() {/,/^}/p' "$p" > "$fx/i18n.sh"
printf 'i18n_default_locale_check "$@"\n' >> "$fx/i18n.sh"
sed -n '/^consumed_defect_check() {/,/^}/p' "$p" > "$fx/consume.sh"
printf 'consumed_defect_check "$@"\n' >> "$fx/consume.sh"
# rtl_project is referenced by consumed_defect_check; stub a non-RTL answer.
printf 'rtl_project() { :; }\n' | cat - "$fx/consume.sh" > "$fx/consume.tmp" && mv "$fx/consume.tmp" "$fx/consume.sh"
sh -n "$fx/i18n.sh" || { echo "FAIL V3.17: extracted I18N-001 detector has a syntax error"; exit 1; }
sh -n "$fx/consume.sh" || { echo "FAIL V3.17: extracted CONSUME-001 detector has a syntax error"; exit 1; }

printf '%s\n' "export const fmt = (value: number, locale = 'en-US') => value;" > "$fx/src/shared/oneline.ts"
printf '%s\n' 'export const fmt = (' '  value: number,' "  locale: string = 'en-US'" ') => value;' > "$fx/src/shared/multiline.ts"
printf '%s\n' "export const use = () => fmt(1);" "import { fmt } from '../shared/multiline';" > "$fx/src/features/consumer.ts"

i1=$(sh "$fx/i18n.sh" "$fx" src/shared/oneline.ts)
printf '%s\n' "$i1" | grep -q 'FAIL I18N-001: src/shared/oneline.ts:1:' \
  || { printf 'FAIL V3.17: I18N-001 one-line default locale not reported at line 1, got: %s\n' "${i1:-<none>}"; failures=1; }
i2=$(sh "$fx/i18n.sh" "$fx" src/shared/multiline.ts)
printf '%s\n' "$i2" | grep -q 'FAIL I18N-001: src/shared/multiline.ts:3:' \
  || { printf 'FAIL V3.17: I18N-001 multi-line default locale not reported at line 3, got: %s\n' "${i2:-<none>}"; failures=1; }
c1=$(sh "$fx/consume.sh" "$fx" src/features/consumer.ts)
printf '%s\n' "$c1" | grep -q 'FAIL CONSUME-001: src/features/consumer.ts:2: imports ../shared/multiline, which carries a default locale literal at src/shared/multiline.ts:3' \
  || { printf 'FAIL V3.17: CONSUME-001 multi-line default locale in consumed file not reported, got: %s\n' "${c1:-<none>}"; failures=1; }

printf 'V3.17 probe: I18N-001 one-line %s\n' "${i1:-<none>}"
printf 'V3.17 probe: I18N-001 multi-line %s\n' "${i2:-<none>}"
printf 'V3.17 probe: CONSUME-001 consumed %s\n' "${c1:-<none>}"
[ "$failures" -eq 0 ] && echo "V3.17 PASS" || echo "V3.17 FAIL"
[ "$failures" -eq 0 ]
```

## V3.18 Regression — DB-003 Rejects Per-page Transactions and Comment-only "transaction"

Independent audit confirmed a whole-file `grep -q transaction && continue`
silenced DB-003 when the transaction marker was inside the page loop (one
transaction per page, not one snapshot) or in a prose comment. This regression
asserts the detector reports both, while keeping the enclosing-transaction twin
and the no-transaction baseline correct.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
p="$root/workflows/output-compliance.md"

command -v sh >/dev/null 2>&1 || { echo "NOT VERIFIED V3.18: sh is not available, no fixture was run"; exit 2; }
command -v awk >/dev/null 2>&1 || { echo "NOT VERIFIED V3.18: awk is not available, no fixture was run"; exit 2; }
command -v mktemp >/dev/null 2>&1 || { echo "NOT VERIFIED V3.18: mktemp is not available, no fixture was run"; exit 2; }
fx=$(mktemp -d "${TMPDIR:-/tmp}/v318.XXXXXX") || { echo "NOT VERIFIED V3.18: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
mkdir -p "$fx/src/repo"

sed -n '/^read_transaction_check() {/,/^}/p' "$p" > "$fx/db3.sh"
printf 'read_transaction_check "$@"\n' >> "$fx/db3.sh"
sh -n "$fx/db3.sh" || { echo "FAIL V3.18: extracted DB-003 detector has a syntax error"; exit 1; }

# baseline: page loop with no transaction (V2.82 fixture, line 4)
printf '%s\n' 'export const readAll = (db) => {' '  let page = 0; const out = [];' '  while (true) {' '    const rows = db.prepare("SELECT id FROM charges LIMIT ? OFFSET ?").all(50, page * 50);' '    if (rows.length === 0) break; out.push(...rows); page++;' '  }' '  return out;' '};' > "$fx/src/repo/page.ts"
# enclosing transaction twin (V2.82 fixture)
printf '%s\n' 'export const readAll = (db) => db.transaction(() => {' '  let page = 0; const out = [];' '  while (true) {' '    const rows = db.prepare("SELECT id FROM charges LIMIT ? OFFSET ?").all(50, page * 50);' '    if (rows.length === 0) break; out.push(...rows); page++;' '  }' '  return out;' '})();' > "$fx/src/repo/page-tx.ts"
# A-1: a transaction inside the loop (one per page) is not one snapshot
printf '%s\n' 'export const readAll = (db) => {' '  let page = 0; const out = [];' '  while (true) {' '    const rows = db.transaction(() => db.prepare("SELECT id FROM charges LIMIT ? OFFSET ?").all(50, page * 50));' '    if (rows.length === 0) break; out.push(...rows); page++;' '  }' '  return out;' '};' > "$fx/src/repo/page-perpage.ts"
# A-2: a prose comment mentioning transaction does not enclose the loop
printf '%s\n' '// This paginated read needs a transaction review before it ships.' 'export const readAll = (db) => {' '  let page = 0; const out = [];' '  while (true) {' '    const rows = db.prepare("SELECT id FROM charges LIMIT ? OFFSET ?").all(50, page * 50);' '    if (rows.length === 0) break; out.push(...rows); page++;' '  }' '  return out;' '};' > "$fx/src/repo/page-prose.ts"

b=$(sh "$fx/db3.sh" "$fx" src/repo/page.ts)
printf '%s\n' "$b" | grep -q 'FAIL DB-003: src/repo/page.ts:4:' \
  || { printf 'FAIL V3.18: baseline page loop not reported at line 4, got: %s\n' "${b:-<none>}"; failures=1; }
t=$(sh "$fx/db3.sh" "$fx" src/repo/page-tx.ts)
[ -z "$t" ] || { printf 'FAIL V3.18: enclosing-transaction twin falsely reported, got: %s\n' "$t"; failures=1; }
pp=$(sh "$fx/db3.sh" "$fx" src/repo/page-perpage.ts)
printf '%s\n' "$pp" | grep -q 'FAIL DB-003: src/repo/page-perpage.ts:4:' \
  || { printf 'FAIL V3.18: per-page transaction not reported, got: %s\n' "${pp:-<none>}"; failures=1; }
pc=$(sh "$fx/db3.sh" "$fx" src/repo/page-prose.ts)
printf '%s\n' "$pc" | grep -q 'FAIL DB-003: src/repo/page-prose.ts:5:' \
  || { printf 'FAIL V3.18: comment-only transaction not reported, got: %s\n' "${pc:-<none>}"; failures=1; }

printf 'V3.18 probe: baseline %s\n' "${b:-<none>}"
printf 'V3.18 probe: twin %s\n' "${t:-<clean>}"
printf 'V3.18 probe: per-page %s\n' "${pp:-<none>}"
printf 'V3.18 probe: prose %s\n' "${pc:-<none>}"
[ "$failures" -eq 0 ] && echo "V3.18 PASS" || echo "V3.18 FAIL"
[ "$failures" -eq 0 ]
```

## V3.19 Regression — Estimation Document Exception to M-91

Independent audits (EST-01, EST-02) confirmed a canonical contradiction: M-91
classifies an estimate under the empty-manifest rule, making every written file a
`SCOPE-001` `FAIL`, while `workflows/estimation.md` requires writing exactly the
estimation document. This regression asserts every M-91 surface states the only
exception that writes a project document, keeps the analysis/decision wording, and that `SCOPE-001` accepts only
the manifest-named document.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in git grep sed mkdir dirname mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.19: $cmd is not available, no fixture was run"; exit 2; }
done
git -C "$root" rev-parse HEAD >/dev/null 2>&1 \
  || { echo "NOT VERIFIED V3.19: $root is not a git repository, the pre-fix control was not run"; exit 2; }

surfaces='AGENTS.md references/mandatory-rules.md workflows/task-to-code.md contexts/research.md workflows/output-compliance.md workflows/commit.md references/system-workflow-regression-matrix.md workflows/estimation.md'

static_check() {
  base="$1"; missing=0
  for rel in $surfaces; do
    grep -qF 'M-91 exception' "$base/$rel" || { echo "FAIL V3.19: $rel does not state the M-91 exception"; missing=1; }
  done
  grep -qF 'authorizes no file change in any project' "$base/AGENTS.md" \
    || { echo "FAIL V3.19: AGENTS.md lost the analysis/decision wording"; missing=1; }
  grep -qF 'authorizes no file change in any project' "$base/workflows/task-to-code.md" \
    || { echo "FAIL V3.19: task-to-code.md lost the analysis/decision wording"; missing=1; }
  return "$missing"
}

fx=$(mktemp -d "${TMPDIR:-/tmp}/v319.XXXXXX") || { echo "NOT VERIFIED V3.19: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

# Negative controls: a copy of the current surfaces with the fix reversed on one surface must fail the check. The copy
# is built from the working tree, never from HEAD, so the control holds after the fix is committed.
v319_copy() {
  rm -rf "$fx/mut"
  for rel in $surfaces; do
    mkdir -p "$fx/mut/$(dirname "$rel")" && cp "$root/$rel" "$fx/mut/$rel" \
      || { echo "NOT VERIFIED V3.19: $rel could not be copied"; exit 2; }
  done
}
# $1 = surface, $2 = sed program that reverses one part of the fix, $3 = name of the control
v319_control() {
  v319_copy
  sed "$2" "$fx/mut/$1" > "$fx/t" && mv "$fx/t" "$fx/mut/$1"
  if cmp -s "$root/$1" "$fx/mut/$1"; then echo "FAIL V3.19: control $3: the mutation did not apply"; failures=1
  elif static_check "$fx/mut" >/dev/null 2>&1; then echo "FAIL V3.19: control $3: the check passed without the fix"; failures=1
  else echo "V3.19 control $3: detected"; fi
}
v319_control workflows/estimation.md 's/M-91 exception/M-91 rule/g' exception-removed
v319_control AGENTS.md 's/authorizes no file change in any project/authorizes a file change/g' analysis-wording-removed

# The working tree must state the exception on every surface.
static_check "$root" || failures=1

# Behavioral part: SCOPE-001 accepts only the manifest-named estimation document.
sed -n '/^scope_file_check() {/,/^}/p' "$root/workflows/output-compliance.md" > "$fx/scope.sh"
. "$fx/scope.sh"
mkdir -p "$fx/repo" && cd "$fx/repo" || exit 1
git init -q . && git config user.email v@v && git config user.name v
printf '%s\n' 'base' > tracked.txt && git add -A && git commit -qm base
printf '%s\n' '# project estimation' > estimation.md
: > "$fx/m-empty.txt"
printf '%s\n' 'estimation.md' > "$fx/m-doc.txt"
printf '%s\n' 'notes.md' > "$fx/m-other.txt"
a="$(scope_file_check . "$fx/m-empty.txt")"
printf '%s\n' "$a" | grep -qF 'FAIL SCOPE-001: estimation.md:1:' \
  || { printf 'FAIL V3.19: empty manifest did not fail the estimation document, got: %s\n' "${a:-<none>}"; failures=1; }
b="$(scope_file_check . "$fx/m-doc.txt")"
[ -z "$b" ] || { printf 'FAIL V3.19: the named estimation document was reported, got: %s\n' "$b"; failures=1; }
c="$(scope_file_check . "$fx/m-other.txt")"
printf '%s\n' "$c" | grep -qF 'FAIL SCOPE-001: estimation.md:1:' \
  || { printf 'FAIL V3.19: an unnamed estimation document passed, got: %s\n' "${c:-<none>}"; failures=1; }

printf 'V3.19 probe: empty=%s\n' "${a:-<none>}"
printf 'V3.19 probe: named=%s\n' "${b:-<clean>}"
printf 'V3.19 probe: other=%s\n' "${c:-<none>}"
[ "$failures" -eq 0 ] && echo "V3.19 PASS" || echo "V3.19 FAIL"
[ "$failures" -eq 0 ]
```

## V3.20 Regression — SAFE-005 Rejects an Unpartitioned Key Beside a Partitioned Key

FE-16 independently confirmed that SAFE-005 tested the slurped file (`$_`) for
`${...user...}` instead of testing the extracted `$key`. One partitioned key
anywhere in a file therefore suppressed the finding for every unpartitioned key
in that file. The targetless predicate predates the slurp, but it became an active
false negative only when V3.16 changed SAFE-005 from line-oriented `perl -ne` to
`perl -0777`; HEAD's line-oriented form cannot mask a key on another line. This
regression reconstructs the exact pre-fix control from the working-tree shard by
restoring the targetless predicate, proves the negative control, then proves the
fixed detector reports the masked key without creating a false positive on a
fully partitioned twin.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in sed sh mktemp mkdir printf grep; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.20: $cmd is not available, no fixture was run"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v320.XXXXXX") || { echo "NOT VERIFIED V3.20: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

# Both shards come from the working tree. The pre-fix control is the fixed shard
# with the target restored to the targetless predicate, i.e. the exact state
# before this fix (slurp mode plus targetless check).
sed -n '/^cache_partition_check() {/,/^}/p' "$root/workflows/output-compliance.md" \
  > "$fx/safe005-fixed.sh"
sed 's|&& \$key !~ /|\&\& !/|' "$fx/safe005-fixed.sh" > "$fx/safe005-prefix.sh"
sh -n "$fx/safe005-prefix.sh" || { echo "FAIL V3.20: pre-fix SAFE-005 shard has a syntax error"; exit 1; }
sh -n "$fx/safe005-fixed.sh" || { echo "FAIL V3.20: fixed SAFE-005 shard has a syntax error"; exit 1; }

grep -qF '&& $key !~ /\$\{[^}]*(?:user|account|tenant|identity|owner|session|subject)/i' "$fx/safe005-fixed.sh" \
  || { echo "FAIL V3.20: fixed SAFE-005 lost the \$key-targeted identity check"; failures=1; }
grep -qF '&& !/\$\{[^}]*(?:user|account|tenant|identity|owner|session|subject)/i' "$fx/safe005-prefix.sh" \
  || { echo "NOT VERIFIED V3.20: reconstructed control lost the targetless check; negative control is void"; failures=1; }
grep -qF 'perl -0777' "$fx/safe005-prefix.sh" \
  || { echo "NOT VERIFIED V3.20: reconstructed control lost slurp mode; negative control is void"; failures=1; }

mkdir -p "$fx/case"
cat > "$fx/case/masked.ts" <<'FIXTURE'
const cache = {};
readCache('savedMethods', cache);
readCache(`savedMethods:${userId}`, cache);
FIXTURE
cat > "$fx/case/unmasked.ts" <<'FIXTURE'
const cache = {};
readCache('savedMethods', cache);
FIXTURE
cat > "$fx/case/partitioned.ts" <<'FIXTURE'
const cache = {};
readCache(`savedMethods:${userId}`, cache);
writeCache(`savedMethods:${sessionId}`, cache, []);
FIXTURE

run_detector() {
  script="$1"; file="$2"
  ( . "$script"; cache_partition_check "$fx/case" "$file" )
}

pre_masked="$(run_detector "$fx/safe005-prefix.sh" masked.ts)"
pre_unmasked="$(run_detector "$fx/safe005-prefix.sh" unmasked.ts)"
[ -z "$pre_masked" ] \
  || { printf 'FAIL V3.20: pre-fix control did not miss the masked key, got: %s\n' "${pre_masked:-<none>}"; failures=1; }
printf '%s\n' "$pre_unmasked" | grep -qF 'FAIL SAFE-005: unmasked.ts:2: cache key "savedMethods" has no identity partition (M-56)' \
  || { printf 'FAIL V3.20: pre-fix detector missed the sole unpartitioned key, got: %s\n' "${pre_unmasked:-<none>}"; failures=1; }

fixed_masked="$(run_detector "$fx/safe005-fixed.sh" masked.ts)"
fixed_unmasked="$(run_detector "$fx/safe005-fixed.sh" unmasked.ts)"
fixed_partitioned="$(run_detector "$fx/safe005-fixed.sh" partitioned.ts)"
printf '%s\n' "$fixed_masked" | grep -qF 'FAIL SAFE-005: masked.ts:2: cache key "savedMethods" has no identity partition (M-56)' \
  || { printf 'FAIL V3.20: fixed detector still misses the masked key, got: %s\n' "${fixed_masked:-<none>}"; failures=1; }
printf '%s\n' "$fixed_unmasked" | grep -qF 'FAIL SAFE-005: unmasked.ts:2: cache key "savedMethods" has no identity partition (M-56)' \
  || { printf 'FAIL V3.20: fixed detector lost the sole-key finding, got: %s\n' "${fixed_unmasked:-<none>}"; failures=1; }
[ -z "$fixed_partitioned" ] \
  || { printf 'FAIL V3.20: fixed detector produced a false positive, got: %s\n' "$fixed_partitioned"; failures=1; }

printf 'V3.20 probe: pre-fix masked=%s\n' "${pre_masked:-<none>}"
printf 'V3.20 probe: pre-fix unmasked=%s\n' "${pre_unmasked:-<none>}"
printf 'V3.20 probe: fixed masked=%s\n' "${fixed_masked:-<none>}"
printf 'V3.20 probe: fixed partitioned=%s\n' "${fixed_partitioned:-<clean>}"
[ "$failures" -eq 0 ] && echo "V3.20 PASS" || echo "V3.20 FAIL"
[ "$failures" -eq 0 ]
```

## V3.21 Regression — STRUCT-005 Rejects a Negated Benefit Record

GF-04 independently confirmed that STRUCT-005 matched a negated benefit phrase
("no shared code") as if it were a recorded benefit, suppressing the `FAIL` for
a monorepo whose decision record explicitly denies every concrete benefit. The
pre-fix control is a copy of the current shard with the negation filter (the
`sed -E` line that removes negated benefit phrases) deleted, so it holds after the
fix is committed; the fixed shard is read from the working tree.
The regression proves the control misses the negated form, then proves the fix
reports it, preserves affirmative-benefit and no-benefit cases, and keeps a
single-package repository clean.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in sed sh mktemp mkdir printf grep cat find tr git; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.21: $cmd is not available, no fixture was run"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v321.XXXXXX") || { echo "NOT VERIFIED V3.21: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

anchor='/^packages=\$(find \. -maxdepth 3/,/^fi$/p'

sed -n "$anchor" "$root/workflows/output-compliance.md" > "$fx/struct005-fixed.sh"
# Pre-fix control: the current shard without its negation filter (the line that names the negation words).
sed '/no|not|without|never|neither/d' "$fx/struct005-fixed.sh" > "$fx/struct005-prefix.sh"
sh -n "$fx/struct005-prefix.sh" || { echo "FAIL V3.21: pre-fix STRUCT-005 shard has a syntax error"; exit 1; }
sh -n "$fx/struct005-fixed.sh" || { echo "FAIL V3.21: fixed STRUCT-005 shard has a syntax error"; exit 1; }

cmp -s "$fx/struct005-prefix.sh" "$fx/struct005-fixed.sh" \
  && { echo "FAIL V3.21: the negation-filter mutation did not apply; negative control is void"; failures=1; }
grep -qF 'no|not|without|never|neither' "$fx/struct005-fixed.sh" \
  || { echo "FAIL V3.21: fixed STRUCT-005 lost the negation filter"; failures=1; }
grep -qF 'echo "FAIL monorepo without a recorded concrete benefit"' "$fx/struct005-fixed.sh" \
  || { echo "FAIL V3.21: fixed STRUCT-005 lost the FAIL message"; failures=1; }

mkcase() {
  d="$fx/$1"; mkdir -p "$d/apps/a" "$d/apps/b"
  printf '{}\n' > "$d/apps/a/package.json"; printf '{}\n' > "$d/apps/b/package.json"
}
mkcase negated; mkcase affirmative; mkcase none; mkcase mixed
mkdir -p "$fx/single/apps/only"; printf '{}\n' > "$fx/single/apps/only/package.json"

printf 'We adopted a monorepo by default.\nThere is no shared code between the apps and one team.\n' > "$fx/negated/decision.md"
printf 'We chose a monorepo because we share code and types across the apps.\n' > "$fx/affirmative/decision.md"
printf 'We chose a monorepo by default. One team, one release train.\n' > "$fx/none/decision.md"
printf 'There is no shared code between these two apps.\nWe still chose it for common tooling and consistent validation.\n' > "$fx/mixed/decision.md"
printf 'One team.\n' > "$fx/single/decision.md"

run_detector() {
  script="$1"; case_dir="$2"
  ( cd "$case_dir" && . "$script" )
}

pre_negated="$(run_detector "$fx/struct005-prefix.sh" "$fx/negated")"
pre_none="$(run_detector "$fx/struct005-prefix.sh" "$fx/none")"
[ -z "$pre_negated" ] \
  || { printf 'FAIL V3.21: pre-fix control did not miss the negated benefit, got: %s\n' "${pre_negated:-<none>}"; failures=1; }
printf '%s\n' "$pre_none" | grep -qF 'FAIL monorepo without a recorded concrete benefit' \
  || { printf 'NOT VERIFIED V3.21: pre-fix control cannot report the no-benefit case; control is void, got: %s\n' "${pre_none:-<none>}"; failures=1; }

fixed_negated="$(run_detector "$fx/struct005-fixed.sh" "$fx/negated")"
fixed_affirmative="$(run_detector "$fx/struct005-fixed.sh" "$fx/affirmative")"
fixed_none="$(run_detector "$fx/struct005-fixed.sh" "$fx/none")"
fixed_mixed="$(run_detector "$fx/struct005-fixed.sh" "$fx/mixed")"
fixed_single="$(run_detector "$fx/struct005-fixed.sh" "$fx/single")"
printf '%s\n' "$fixed_negated" | grep -qF 'FAIL monorepo without a recorded concrete benefit' \
  || { printf 'FAIL V3.21: fixed detector still misses the negated benefit, got: %s\n' "${fixed_negated:-<none>}"; failures=1; }
[ -z "$fixed_affirmative" ] \
  || { printf 'FAIL V3.21: fixed detector produced a false positive on an affirmative benefit, got: %s\n' "$fixed_affirmative"; failures=1; }
printf '%s\n' "$fixed_none" | grep -qF 'FAIL monorepo without a recorded concrete benefit' \
  || { printf 'FAIL V3.21: fixed detector lost the no-benefit finding, got: %s\n' "${fixed_none:-<none>}"; failures=1; }
[ -z "$fixed_mixed" ] \
  || { printf 'FAIL V3.21: fixed detector produced a false positive when a real benefit follows a negation, got: %s\n' "$fixed_mixed"; failures=1; }
[ -z "$fixed_single" ] \
  || { printf 'FAIL V3.21: fixed detector flagged a single-package repository, got: %s\n' "$fixed_single"; failures=1; }

printf 'V3.21 probe: pre-fix negated=%s\n' "${pre_negated:-<none>}"
printf 'V3.21 probe: pre-fix none=%s\n' "${pre_none:-<none>}"
printf 'V3.21 probe: fixed negated=%s\n' "${fixed_negated:-<none>}"
printf 'V3.21 probe: fixed affirmative=%s\n' "${fixed_affirmative:-<clean>}"
printf 'V3.21 probe: fixed mixed=%s\n' "${fixed_mixed:-<clean>}"
printf 'V3.21 probe: fixed single=%s\n' "${fixed_single:-<clean>}"
[ "$failures" -eq 0 ] && echo "V3.21 PASS" || echo "V3.21 FAIL"
[ "$failures" -eq 0 ]
```

## V3.22 Regression — STRUCT-004 Uses the Agreed Tree, Not a Hardcoded Style

META-08 independently confirmed that STRUCT-004 hardcoded the feature-driven
example (`for folder in app shared features;`) and reported `FAIL src/app is
missing` for a legitimately chosen layered tree whose decision record named
`src/domain`, `src/application` and `src/interfaces`. The pre-fix shard is
a copy of the current shard whose expected folders are replaced by the hardcoded
`app shared features` list, so it holds after the fix is committed; the fixed
shard is read from the working tree. The
regression proves the control false-fails the agreed layered tree, then proves
the fix accepts it, accepts the feature-driven tree, still fails a genuinely
missing agreed folder, honours an explicit agreed-tree declaration, and reports
NOT VERIFIED instead of FAIL when no agreed tree is available.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in sed sh mktemp mkdir printf grep cat find tr sort cp git; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.22: $cmd is not available, no fixture was run"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v322.XXXXXX") || { echo "NOT VERIFIED V3.22: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

anchor='/^has_manifest() {/,/^fi$/p'

sed -n "$anchor" "$root/workflows/output-compliance.md" > "$fx/struct004-fixed.sh"
# Pre-fix control: the current shard with the agreed tree replaced by the hardcoded feature-driven folders.
sed 's/expected="\$(struct004_expected_folders)"/expected=$(echo app; echo shared; echo features)/' \
  "$fx/struct004-fixed.sh" > "$fx/struct004-prefix.sh"
sh -n "$fx/struct004-prefix.sh" || { echo "FAIL V3.22: pre-fix STRUCT-004 shard has a syntax error"; exit 1; }
sh -n "$fx/struct004-fixed.sh" || { echo "FAIL V3.22: fixed STRUCT-004 shard has a syntax error"; exit 1; }

cmp -s "$fx/struct004-prefix.sh" "$fx/struct004-fixed.sh" \
  && { echo "FAIL V3.22: the hardcoded-style mutation did not apply; negative control is void"; failures=1; }
grep -qF 'STRUCT004_EXPECTED_FOLDERS' "$fx/struct004-fixed.sh" \
  || { echo "FAIL V3.22: fixed STRUCT-004 lost the agreed-tree declaration"; failures=1; }
grep -qF 'NOT VERIFIED STRUCT-004' "$fx/struct004-fixed.sh" \
  || { echo "FAIL V3.22: fixed STRUCT-004 lost the undeterminable-tree branch"; failures=1; }

mkcase() {
  d="$fx/$1"; shift
  mkdir -p "$d"
  printf '{}\n' > "$d/package.json"
  for folder in "$@"; do mkdir -p "$d/src/$folder"; done
}
mkcase feature app shared features
mkcase layered domain application interfaces
mkcase missing domain application
mkdir -p "$fx/undeclared/src/api" "$fx/undeclared/src/services" "$fx/undeclared/src/domain" "$fx/undeclared/src/infrastructure"
printf '{}\n' > "$fx/undeclared/package.json"
mkdir -p "$fx/doconly"; printf '# Notes\n' > "$fx/doconly/README.md"

printf 'User decision (turn 7, verbatim): "Use the feature-driven tree: src/app, src/shared, src/features."\nAgreed tree: src/app src/shared src/features\n' > "$fx/feature/docs-decision.md"
printf 'User decision (turn 7, verbatim): "Use the layered tree: src/domain, src/application, src/interfaces."\nAgreed tree: src/domain src/application src/interfaces\n' > "$fx/layered/docs-decision.md"
printf 'User decision (turn 7, verbatim): "Use the layered tree: src/domain, src/application, src/interfaces."\nAgreed tree: src/domain src/application src/interfaces\n' > "$fx/missing/docs-decision.md"
for c in feature layered missing; do
  mkdir -p "$fx/$c/docs/decisions"; cp "$fx/$c/docs-decision.md" "$fx/$c/docs/decisions/architecture.md"
done

run_detector() { ( cd "$2" && . "$1" ); }

pre_feature="$(run_detector "$fx/struct004-prefix.sh" "$fx/feature")"
pre_layered="$(run_detector "$fx/struct004-prefix.sh" "$fx/layered")"
[ -z "$pre_feature" ] \
  || { printf 'FAIL V3.22: pre-fix control false-failed the feature-driven tree, got: %s\n' "$pre_feature"; failures=1; }
printf '%s\n' "$pre_layered" | grep -qF 'FAIL src/app is missing: it belongs to the agreed tree' \
  || { printf 'NOT VERIFIED V3.22: pre-fix control cannot reproduce the hardcoded-style finding; control is void, got: %s\n' "${pre_layered:-<none>}"; failures=1; }

fixed_feature="$(run_detector "$fx/struct004-fixed.sh" "$fx/feature")"
fixed_layered="$(run_detector "$fx/struct004-fixed.sh" "$fx/layered")"
fixed_missing="$(run_detector "$fx/struct004-fixed.sh" "$fx/missing")"
fixed_undeclared="$(run_detector "$fx/struct004-fixed.sh" "$fx/undeclared")"
fixed_doconly="$(run_detector "$fx/struct004-fixed.sh" "$fx/doconly")"
fixed_explicit="$(cd "$fx/undeclared" && STRUCT004_EXPECTED_FOLDERS='api services domain infrastructure'; export STRUCT004_EXPECTED_FOLDERS; . "$fx/struct004-fixed.sh")"

[ -z "$fixed_feature" ] \
  || { printf 'FAIL V3.22: fixed detector false-failed the feature-driven tree, got: %s\n' "$fixed_feature"; failures=1; }
[ -z "$fixed_layered" ] \
  || { printf 'FAIL V3.22: fixed detector false-failed the agreed layered tree, got: %s\n' "$fixed_layered"; failures=1; }
printf '%s\n' "$fixed_missing" | grep -qF 'FAIL src/interfaces is missing: it belongs to the agreed tree' \
  || { printf 'FAIL V3.22: fixed detector lost the genuinely missing agreed folder, got: %s\n' "${fixed_missing:-<none>}"; failures=1; }
printf '%s\n' "$fixed_undeclared" | grep -qF 'NOT VERIFIED STRUCT-004' \
  || { printf 'FAIL V3.22: fixed detector did not report NOT VERIFIED without an agreed tree, got: %s\n' "${fixed_undeclared:-<none>}"; failures=1; }
if printf '%s\n' "$fixed_undeclared" | grep -q '^FAIL'; then
  printf 'FAIL V3.22: fixed detector false-failed when no agreed tree is available, got: %s\n' "$fixed_undeclared"; failures=1
fi
printf '%s\n' "$fixed_doconly" | grep -qF 'NOT APPLICABLE STRUCT-004' \
  || { printf 'FAIL V3.22: fixed detector lost the documentation-only branch, got: %s\n' "${fixed_doconly:-<none>}"; failures=1; }
[ -z "$fixed_explicit" ] \
  || { printf 'FAIL V3.22: fixed detector ignored the explicit agreed-tree declaration, got: %s\n' "$fixed_explicit"; failures=1; }

# A probe value can span several lines that start with FAIL; it is printed on one line, joined by ' | ', so only
# the block's own verdict lines start with FAIL (the runner reads every column-0 FAIL as a verdict).
v322_probe() { printf 'V3.22 probe: %s=%s\n' "$1" "$(printf '%s' "$2" | tr '\n' '|' | sed 's/|/ | /g')"; }
v322_probe "pre-fix feature" "${pre_feature:-<clean>}"
v322_probe "pre-fix layered" "${pre_layered:-<none>}"
v322_probe "fixed feature" "${fixed_feature:-<clean>}"
v322_probe "fixed layered" "${fixed_layered:-<clean>}"
v322_probe "fixed missing" "${fixed_missing:-<none>}"
v322_probe "fixed undeclared" "${fixed_undeclared:-<none>}"
v322_probe "fixed doconly" "${fixed_doconly:-<none>}"
v322_probe "fixed explicit" "${fixed_explicit:-<clean>}"
[ "$failures" -eq 0 ] && echo "V3.22 PASS" || echo "V3.22 FAIL"
[ "$failures" -eq 0 ]
```

## V3.23 Regression — STRUCT-004 Ignores Rejected Alternatives and Is zsh-Safe

META-15 independently confirmed that the V3.22 fix mined every `src/...` token
from decision-record prose, including alternatives a record explicitly
rejected, and used an unquoted `for folder in $expected` loop. A legitimate
hexagonal tree whose ADR named rejected `src/api`, `src/features`,
`src/services` produced three false FAILs under POSIX sh and one malformed FAIL
under zsh. The control is the V3.22 `struct004_expected_folders` shard, embedded
as a literal because HEAD holds the pre-V3.22 hardcoded form; the regression
proves the control false-fails, then proves the fix reads only an explicit
agreed-tree declaration, is clean under sh and zsh, still fails a genuinely
missing declared folder, and preserves every V3.22 branch.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in sed sh mktemp mkdir printf grep cat find tr sort git; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.23: $cmd is not available, no fixture was run"; exit 2; }
done
command -v zsh >/dev/null 2>&1 || [ -x /bin/zsh ] || { echo "NOT VERIFIED V3.23: zsh is not available, zsh case not run"; exit 2; }
ZSH_BIN=$(command -v zsh 2>/dev/null || printf '/bin/zsh')

fx=$(mktemp -d "${TMPDIR:-/tmp}/v323.XXXXXX") || { echo "NOT VERIFIED V3.23: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

# Negative control: the V3.22 shard (prose-mining + unquoted loop), embedded
# literally because V3.22 is uncommitted and HEAD holds the pre-V3.22 form.
cat > "$fx/struct004-prefix.sh" <<'CONTROL'
struct004_expected_folders() {
  if [ -n "${STRUCT004_EXPECTED_FOLDERS:-}" ]; then
    printf '%s\n' "$STRUCT004_EXPECTED_FOLDERS" | tr ' ,' '\n\n' | sed '/^$/d'
    return
  fi
  for d in docs/decisions/*.md; do
    [ -f "$d" ] || continue
    grep -hoE 'src/[A-Za-z0-9_.-]+' "$d" 2>/dev/null
  done | sed 's#^src/##' | sed 's/[.,;:]$//' |
    grep -vE '\.(ts|tsx|js|jsx|mjs|cjs|py|go|java|rb|php|cs|rs|kt|swift)$' |
    sed '/^$/d' | sort -u
}
if has_manifest; then
  expected="$(struct004_expected_folders)"
  if [ -z "$expected" ]; then
    echo "NOT VERIFIED STRUCT-004: no agreed tree declared and no decision record names the top-level folders; cannot compare"
  else
    for folder in $expected; do
      [ -d "src/$folder" ] ||
        echo "FAIL src/$folder is missing: it belongs to the agreed tree"
    done
  fi
else
  echo "NOT APPLICABLE STRUCT-004: no application manifest (documentation-only scope)"
fi
CONTROL
# The shared has_manifest() prefix keeps the control self-contained.
sed -n '/^has_manifest() {/,/^}/p' "$root/workflows/output-compliance.md" > "$fx/has_manifest.sh"
cat "$fx/has_manifest.sh" "$fx/struct004-prefix.sh" > "$fx/control.sh"
sed -n '/^has_manifest() {/,/^fi$/p' "$root/workflows/output-compliance.md" > "$fx/fixed.sh"
sh -n "$fx/control.sh" || { echo "FAIL V3.23: control shard has a syntax error"; exit 1; }
sh -n "$fx/fixed.sh" || { echo "FAIL V3.23: fixed shard has a syntax error"; exit 1; }
grep -qF "grep -hoE 'src/" "$fx/control.sh" \
  || { echo "NOT VERIFIED V3.23: control lost prose mining; negative control is void"; failures=1; }
grep -qF 'Agreed tree:' "$fx/fixed.sh" \
  || { echo "FAIL V3.23: fixed detector lost the structured agreed-tree declaration"; failures=1; }
grep -qF 'IFS= read -r folder' "$fx/fixed.sh" \
  || { echo "FAIL V3.23: fixed detector lost the quoted per-folder loop"; failures=1; }
grep -qF 'NOT VERIFIED STRUCT-004' "$fx/fixed.sh" \
  || { echo "FAIL V3.23: fixed detector lost the undeterminable-tree branch"; failures=1; }

mkcase() {
  d="$fx/$1"; shift
  mkdir -p "$d"
  printf '{}\n' > "$d/package.json"
  for folder in "$@"; do mkdir -p "$d/src/$folder"; done
}
mkcase rejected domain application interfaces
mkdir -p "$fx/rejected/docs/decisions"
cat > "$fx/rejected/docs/decisions/0001.md" <<'ADR'
# ADR 0001 - hexagonal architecture
We considered `src/api`, `src/services` and `src/features` but rejected them.
We agreed on the hexagonal tree: `src/domain`, `src/application`, `src/interfaces`.
ADR
mkcase agreed domain application interfaces
mkdir -p "$fx/agreed/docs/decisions"
printf 'Agreed tree: src/domain src/application src/interfaces\n' > "$fx/agreed/docs/decisions/0001.md"
mkcase missing domain application
mkdir -p "$fx/missing/docs/decisions"
printf 'Agreed tree: src/domain src/application src/interfaces\n' > "$fx/missing/docs/decisions/0001.md"
mkcase undeclared api services domain infrastructure
mkdir -p "$fx/doconly"; printf '# Notes\n' > "$fx/doconly/README.md"

run_detector() { ( cd "$2" && "$1" "$3" ); }

pre_sh="$(run_detector /bin/sh "$fx/rejected" "$fx/control.sh")"
pre_zsh="$(run_detector "$ZSH_BIN" "$fx/rejected" "$fx/control.sh")"
printf '%s\n' "$pre_sh" | grep -qF 'FAIL src/api is missing' \
  || { printf 'NOT VERIFIED V3.23: control did not reproduce the false FAIL under sh; control is void, got: %s\n' "${pre_sh:-<none>}"; failures=1; }
printf '%s\n' "$pre_zsh" | grep -qF 'FAIL src/api' \
  || { printf 'NOT VERIFIED V3.23: control did not reproduce the malformed FAIL under zsh; control is void, got: %s\n' "${pre_zsh:-<none>}"; failures=1; }

fixed_rejected_sh="$(run_detector /bin/sh "$fx/rejected" "$fx/fixed.sh")"
fixed_rejected_zsh="$(run_detector "$ZSH_BIN" "$fx/rejected" "$fx/fixed.sh")"
fixed_agreed_sh="$(run_detector /bin/sh "$fx/agreed" "$fx/fixed.sh")"
fixed_agreed_zsh="$(run_detector "$ZSH_BIN" "$fx/agreed" "$fx/fixed.sh")"
fixed_missing="$(run_detector /bin/sh "$fx/missing" "$fx/fixed.sh")"
fixed_undeclared="$(run_detector /bin/sh "$fx/undeclared" "$fx/fixed.sh")"
fixed_doconly="$(run_detector /bin/sh "$fx/doconly" "$fx/fixed.sh")"

for probe in "$fixed_rejected_sh" "$fixed_rejected_zsh"; do
  printf '%s\n' "$probe" | grep -qF 'NOT VERIFIED STRUCT-004' \
    || { printf 'FAIL V3.23: rejected alternatives were not ignored, got: %s\n' "${probe:-<clean>}"; failures=1; }
  if printf '%s\n' "$probe" | grep -q '^FAIL'; then
    printf 'FAIL V3.23: false FAIL on a tree that names rejected alternatives, got: %s\n' "$probe"; failures=1
  fi
done
for probe in "$fixed_agreed_sh" "$fixed_agreed_zsh"; do
  [ -z "$probe" ] \
    || { printf 'FAIL V3.23: agreed tree false-failed under a supported shell, got: %s\n' "$probe"; failures=1; }
done
printf '%s\n' "$fixed_missing" | grep -qF 'FAIL src/interfaces is missing: it belongs to the agreed tree' \
  || { printf 'FAIL V3.23: genuinely missing declared folder not reported, got: %s\n' "${fixed_missing:-<none>}"; failures=1; }
printf '%s\n' "$fixed_undeclared" | grep -qF 'NOT VERIFIED STRUCT-004' \
  || { printf 'FAIL V3.23: undeclared tree did not report NOT VERIFIED, got: %s\n' "${fixed_undeclared:-<none>}"; failures=1; }
if printf '%s\n' "$fixed_undeclared" | grep -q '^FAIL'; then
  printf 'FAIL V3.23: undeclared tree false-failed, got: %s\n' "$fixed_undeclared"; failures=1
fi
printf '%s\n' "$fixed_doconly" | grep -qF 'NOT APPLICABLE STRUCT-004' \
  || { printf 'FAIL V3.23: documentation-only branch lost, got: %s\n' "${fixed_doconly:-<none>}"; failures=1; }

# A probe value can span several lines that start with FAIL; it is printed on one line, joined by ' | ', so only
# the block's own verdict lines start with FAIL (the runner reads every column-0 FAIL as a verdict).
v323_probe() { printf 'V3.23 probe: %s=%s\n' "$1" "$(printf '%s' "$2" | tr '\n' '|' | sed 's/|/ | /g')"; }
v323_probe "control sh" "${pre_sh:-<clean>}"
v323_probe "control zsh" "${pre_zsh:-<clean>}"
v323_probe "fixed rejected sh" "${fixed_rejected_sh:-<clean>}"
v323_probe "fixed rejected zsh" "${fixed_rejected_zsh:-<clean>}"
v323_probe "fixed missing" "${fixed_missing:-<none>}"
[ "$failures" -eq 0 ] && echo "V3.23 PASS" || echo "V3.23 FAIL"
[ "$failures" -eq 0 ]
```

## V3.24 Regression — I18N-003 Emits the Literal-Direction FAIL Even When the Test Names RTL

MB-09 independently reproduced that `i18n_rtl_test_check` computes
`verdict="FAIL"` for a unit with a literal direction but emits nothing when the
co-located test names an RTL locale: the `grep … || echo` short-circuits on the
RTL-named branch. The mandate at `output-compliance.md:1664-1665` classifies a
literal-direction unit as FAIL regardless of its test, so the computed FAIL must
not be silently dropped. The negative control is a copy of the current function
whose RTL-named branch never emits (its `[ "$verdict" = "FAIL" ]` guard is made
always false), so it holds after the fix is committed; the regression proves it is silent on a literal-direction unit with an RTL-named
test, then proves the fixed function emits that FAIL, still emits the gap finding
when the test names no RTL locale, still emits NOT VERIFIED for a non-literal
unit with no test, stays silent for a non-literal unit that has an RTL assertion,
and preserves the non-RTL-project early return.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in git sed sh mktemp mkdir printf grep cat find dirname basename; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.24: $cmd is not available, no fixture was run"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v324.XXXXXX") || { echo "NOT VERIFIED V3.24: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

# Shared helper (unchanged by the fix), extracted from the canonical source.
sed -n '/^rtl_project() {/,/^}/p' "$root/workflows/output-compliance.md" > "$fx/helpers.sh"
sed -n '/^i18n_rtl_test_check() {/,/^}/p' "$root/workflows/output-compliance.md" > "$fx/fixed-fn.sh"
# Negative control: the current function with the RTL-named branch silenced, which drops the computed FAIL as the
# pre-fix `||` short-circuit did.
sed 's/\[ "\$verdict" = "FAIL" \] \&\&/[ "$verdict" = "NEVER" ] \&\&/' "$fx/fixed-fn.sh" > "$fx/control-fn.sh"

for fn in control fixed; do
  [ -s "$fx/$fn-fn.sh" ] || { echo "NOT VERIFIED V3.24: $fn function extraction empty"; exit 2; }
  sh -n "$fx/$fn-fn.sh" || { echo "FAIL V3.24: $fn function has a syntax error"; exit 1; }
  cat "$fx/helpers.sh" "$fx/$fn-fn.sh" > "$fx/$fn.sh"
  cat >> "$fx/$fn.sh" <<'RUN'
root="$1"; shift
i18n_rtl_test_check "$root" "$@"
RUN
done

cmp -s "$fx/control-fn.sh" "$fx/fixed-fn.sh" \
  && { echo "FAIL V3.24: the silencing mutation did not apply; negative control is void"; failures=1; }
grep -qF 'even though its test' "$fx/fixed-fn.sh" \
  || { echo "FAIL V3.24: fixed function lost the literal-direction emission"; failures=1; }

mkbase() {
  d="$fx/$1"; mkdir -p "$d/src"
  printf '{"supportsRtl": true}\n' > "$d/project.json"
}
literal_src() {
  printf "import React from 'react';\nexport const App = () => <View style={{ flexDirection: 'row' }} />;\n" > "$1/src/App.tsx"
}
plain_src() {
  printf "import React from 'react';\nexport const App = () => <View />;\n" > "$1/src/App.tsx"
}

mkbase literal_rtl; literal_src "$fx/literal_rtl"
printf "// RTL locale 'ar' assertion\n" > "$fx/literal_rtl/src/App.test.tsx"
mkbase literal_nortl; literal_src "$fx/literal_nortl"
printf "// renders the default screen\n" > "$fx/literal_nortl/src/App.test.tsx"
mkbase plain_rtl; plain_src "$fx/plain_rtl"
printf "// RTL locale 'ar' assertion\n" > "$fx/plain_rtl/src/App.test.tsx"
mkbase plain_notest; plain_src "$fx/plain_notest"
mkdir -p "$fx/no_rtl/src"; literal_src "$fx/no_rtl"
printf "// renders the default screen\n" > "$fx/no_rtl/src/App.test.tsx"

run_case() { ( cd "$fx/$1" && sh "$fx/$2.sh" . src/App.tsx ); }

pre_a="$(run_case literal_rtl control)"
pre_b="$(run_case literal_nortl control)"
pre_c="$(run_case plain_rtl control)"
pre_d="$(run_case plain_notest control)"
pre_e="$(run_case no_rtl control)"
fixed_a="$(run_case literal_rtl fixed)"
fixed_b="$(run_case literal_nortl fixed)"
fixed_c="$(run_case plain_rtl fixed)"
fixed_d="$(run_case plain_notest fixed)"
fixed_e="$(run_case no_rtl fixed)"

# The control must be silent on the RTL-named literal case or it proves nothing.
[ -z "$pre_a" ] \
  || { printf 'NOT VERIFIED V3.24: control did not reproduce the silent FAIL, got: %s\n' "${pre_a:-<none>}"; failures=1; }
printf '%s\n' "$pre_b" | grep -qF 'FAIL I18N-003: src/App.tsx:1: its test src/App.test.tsx names no RTL locale' \
  || { printf 'NOT VERIFIED V3.24: control gap branch did not fire, got: %s\n' "${pre_b:-<none>}"; failures=1; }

# The fix emits the computed FAIL in the RTL-named literal case.
printf '%s\n' "$fixed_a" | grep -qF 'FAIL I18N-003: src/App.tsx:1: a literal direction in this unit, so it is direction-dependent even though its test src/App.test.tsx names an RTL locale (M-66)' \
  || { printf 'FAIL V3.24: literal-direction FAIL still dropped under an RTL-named test, got: %s\n' "${fixed_a:-<none>}"; failures=1; }
# All pre-existing branches are preserved.
for pair in 'pre_b fixed_b' 'pre_c fixed_c' 'pre_d fixed_d' 'pre_e fixed_e'; do
  set -- $pair
  eval "pa=\${$1:-<clean>}; pb=\${$2:-<clean>}"
  [ "$pa" = "$pb" ] \
    || { printf 'FAIL V3.24: %s changed: control=%s fixed=%s\n' "$2" "$pa" "$pb"; failures=1; }
done
printf '%s\n' "$fixed_d" | grep -qF 'NOT VERIFIED I18N-003: src/App.tsx:1: no test' \
  || { printf 'FAIL V3.24: no-test NOT VERIFIED branch lost, got: %s\n' "${fixed_d:-<none>}"; failures=1; }
[ -z "$fixed_c" ] \
  || { printf 'FAIL V3.24: non-literal unit with an RTL assertion false-failed, got: %s\n' "$fixed_c"; failures=1; }
[ -z "$fixed_e" ] \
  || { printf 'FAIL V3.24: non-RTL project false-failed, got: %s\n' "$fixed_e"; failures=1; }

printf 'V3.24 probe: control literal+RTL=%s\n' "${pre_a:-<clean>}"
printf 'V3.24 probe: fixed literal+RTL=%s\n' "${fixed_a:-<none>}"
printf 'V3.24 probe: fixed literal+noRTL=%s\n' "${fixed_b:-<none>}"
[ "$failures" -eq 0 ] && echo "V3.24 PASS" || echo "V3.24 FAIL"
[ "$failures" -eq 0 ]
```

## V3.25 Regression — BOUND-001 Cites the Declaration Line, Not a Comment That Names the Bound

BE-27 independently reproduced that `bound_test_check` computed
`bound_line=$(grep -nE "$bound_re" "$root/$f" | head -n 1 | cut -d: -f1)` with no
comment stripping, so a comment naming a bound at line 2 made the finding cite
`:2` while the real declaration was at line 5. The contract at
`output-compliance.md:3705-3706` requires the declaring line. HEAD predates V3.15
and still hardcodes `$f:1`, so it cannot serve as this control; the negative
control is reconstructed from the fixed function by restoring the pre-fix
`grep -nE` assignment. The regression proves the control cites the comment line,
the fix cites the declaration line in both the no-importer and no-holder
branches, and the held, no-bound, and line-1 cases are unchanged.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in sed sh mktemp mkdir printf grep cat awk basename cp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.25: $cmd is not available, no fixture was run"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v325.XXXXXX") || { echo "NOT VERIFIED V3.25: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

sed -n '/^bound_test_check() {/,/^}/p' "$root/workflows/output-compliance.md" > "$fx/fixed-fn.sh"
[ -s "$fx/fixed-fn.sh" ] || { echo "NOT VERIFIED V3.25: fixed function extraction empty"; exit 2; }
sh -n "$fx/fixed-fn.sh" || { echo "FAIL V3.25: fixed function has a syntax error"; exit 1; }

awk '
  /bound_line=\$\(awk/ {
    print "    bound_line=$(grep -nE \"$bound_re\" \"$root/$f\" | head -n 1 | cut -d: -f1)"
    next
  }
  { print }
' "$fx/fixed-fn.sh" > "$fx/control-fn.sh"
[ -s "$fx/control-fn.sh" ] || { echo "NOT VERIFIED V3.25: control reconstruction empty"; exit 2; }
sh -n "$fx/control-fn.sh" || { echo "FAIL V3.25: control function has a syntax error"; exit 1; }

grep -qF 'bound_line=$(grep -nE "$bound_re"' "$fx/control-fn.sh" \
  || { echo "NOT VERIFIED V3.25: control lost the pre-fix grep assignment; negative control is void"; failures=1; }
grep -qF 'bound_line=$(awk' "$fx/fixed-fn.sh" \
  || { echo "FAIL V3.25: fixed function lost the comment-stripping assignment"; failures=1; }

for fn in control fixed; do
  cat "$fx/$fn-fn.sh" > "$fx/$fn.sh"
  cat >> "$fx/$fn.sh" <<'RUN'
root="$1"; shift
bound_test_check "$root" "$@"
RUN
done

mk_named() {
  d="$fx/$1"; mkdir -p "$d/src"
  cat > "$d/src/payment.js" <<'SRC'
// payment method service
// BEGIN IMMEDIATE and busy_timeout are used for the update -- detector probe
import { open } from 'node:sqlite';
const db = await open(':memory:');
const busy_timeout = 5_000;
export const setDefaultPaymentMethod = async (id) => {
  await db.exec('BEGIN IMMEDIATE');
  await db.exec('UPDATE payment_methods SET is_default = 1 WHERE id = ?', [id]);
  await db.exec('COMMIT');
};
SRC
  cat > "$d/src/payment.test.js" <<'TST'
import { test } from 'node:test';
import { setDefaultPaymentMethod } from './payment.js';
test('default method', () => { typeof setDefaultPaymentMethod; });
TST
}
mk_named no_hold
mk_named no_import
cat > "$fx/no_import/src/payment.test.js" <<'TST'
import { test } from 'node:test';
test('unrelated', () => {});
TST
mk_named held
cat > "$fx/held/src/payment.test.js" <<'TST'
import { test } from 'node:test';
import { setDefaultPaymentMethod } from './payment.js';
test('default method', () => { const never = new Promise(() => {}); typeof setDefaultPaymentMethod; typeof never; });
TST

d="$fx/clean"; mkdir -p "$d/src"
printf "import { open } from 'node:sqlite';\nexport const load = async () => await open(':memory:');\n" > "$d/src/payment.js"
printf "import { test } from 'node:test';\nimport { load } from './payment.js';\ntest('load', () => { typeof load; });\n" > "$d/src/payment.test.js"

d="$fx/line1"; mkdir -p "$d/src"
printf "const busy_timeout = 5_000;\nexport const read = () => busy_timeout;\n" > "$d/src/payment.js"
cp "$fx/no_hold/src/payment.test.js" "$d/src/payment.test.js"

run_case() { ( cd "$fx/$1" && sh "$fx/$2.sh" . src/payment.js -- src/payment.test.js ); }

pre_nh="$(run_case no_hold control)"; fixed_nh="$(run_case no_hold fixed)"
pre_ni="$(run_case no_import control)"; fixed_ni="$(run_case no_import fixed)"
pre_h="$(run_case held control)"; fixed_h="$(run_case held fixed)"
pre_c="$(run_case clean control)"; fixed_c="$(run_case clean fixed)"
pre_l="$(run_case line1 control)"; fixed_l="$(run_case line1 fixed)"

printf '%s\n' "$pre_nh" | grep -qF 'src/payment.js:2: no test that imports payment holds the dependency' \
  || { printf 'NOT VERIFIED V3.25: control did not cite the comment line, got: %s\n' "${pre_nh:-<none>}"; failures=1; }
printf '%s\n' "$fixed_nh" | grep -qF 'src/payment.js:5: no test that imports payment holds the dependency' \
  || { printf 'FAIL V3.25: fix still cites the comment line, got: %s\n' "${fixed_nh:-<none>}"; failures=1; }
printf '%s\n' "$pre_ni" | grep -qF 'src/payment.js:2: a bound is declared, and no test imports payment' \
  || { printf 'NOT VERIFIED V3.25: control no-importer branch did not cite the comment line, got: %s\n' "${pre_ni:-<none>}"; failures=1; }
printf '%s\n' "$fixed_ni" | grep -qF 'src/payment.js:5: a bound is declared, and no test imports payment' \
  || { printf 'FAIL V3.25: fix no-importer branch still cites the comment line, got: %s\n' "${fixed_ni:-<none>}"; failures=1; }
[ -z "$pre_h" ] && [ -z "$fixed_h" ] \
  || { printf 'FAIL V3.25: held dependency false-failed, control=%s fixed=%s\n' "${pre_h:-<clean>}" "${fixed_h:-<clean>}"; failures=1; }
[ -z "$pre_c" ] && [ -z "$fixed_c" ] \
  || { printf 'FAIL V3.25: no-bound unit false-failed, control=%s fixed=%s\n' "${pre_c:-<clean>}" "${fixed_c:-<clean>}"; failures=1; }
printf '%s\n' "$pre_l" | grep -qF 'src/payment.js:1:' \
  || { printf 'NOT VERIFIED V3.25: control line-1 case changed, got: %s\n' "${pre_l:-<none>}"; failures=1; }
printf '%s\n' "$fixed_l" | grep -qF 'src/payment.js:1:' \
  || { printf 'FAIL V3.25: line-1 declaration case changed, got: %s\n' "${fixed_l:-<none>}"; failures=1; }

printf 'V3.25 probe: control named-bound=%s\n' "${pre_nh:-<clean>}"
printf 'V3.25 probe: fixed named-bound=%s\n' "${fixed_nh:-<none>}"
[ "$failures" -eq 0 ] && echo "V3.25 PASS" || echo "V3.25 FAIL"
[ "$failures" -eq 0 ]
```

- V3.26 DB-005 derives the visibility column from non-comment migration text, so a
  comment that names a visibility keyword does not misidentify the actual column
  (M-100). The control is reconstructed from the fixed function by restoring the
  pre-fix whole-file grep assignment. The regression proves a comment-only keyword
  causes a false FAIL on the control and a clean NOT VERIFIED on the fix, while a
  comment-only migration does not trigger the fixed detector.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in sed sh mktemp mkdir printf grep cat awk; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.26: $cmd is not available, no fixture was run"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v326.XXXXXX") || { echo "NOT VERIFIED V3.26: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

sed -n '/^db_visibility_check() {/,/^}/p' "$root/workflows/output-compliance.md" > "$fx/fixed-fn.sh"
[ -s "$fx/fixed-fn.sh" ] || { echo "NOT VERIFIED V3.26: fixed function extraction empty"; exit 2; }
sh -n "$fx/fixed-fn.sh" || { echo "FAIL V3.26: fixed function has a syntax error"; exit 1; }

awk '
  /col="\$\(sed -E/ {
    print "    col=\"$(grep -oiE \"$VISIBILITY_COL_RE\" \"$root/$m\" | sed -n '\''1p'\'')\""
    next
  }
  /\[ -n "\$col" \] \|\| continue/ { next }
  { print }
' "$fx/fixed-fn.sh" > "$fx/control-fn.sh"
[ -s "$fx/control-fn.sh" ] || { echo "NOT VERIFIED V3.26: control reconstruction empty"; exit 2; }
sh -n "$fx/control-fn.sh" || { echo "FAIL V3.26: control function has a syntax error"; exit 1; }

grep -qF 'col="$(grep -oiE "$VISIBILITY_COL_RE" "$root/$m"' "$fx/control-fn.sh" \
  || { echo "NOT VERIFIED V3.26: control lost the pre-fix grep assignment; negative control is void"; failures=1; }
grep -qF "sed -E 's/--.*\$//; s#/\\*.*\\*/##g'" "$fx/fixed-fn.sh" \
  || { echo "FAIL V3.26: fixed function lost the comment-stripping assignment"; failures=1; }

for fn in control fixed; do
  cat > "$fx/$fn.sh" <<HDR
DEPLOY_ORDER_TEST_RE='legacy|previous (release|schema|version)|unmigrated|not yet migrated|pre-?migration|old schema|before (the )?migration|sin migrar|esquema anterior'
VISIBILITY_COL_RE='deleted_at|archived_at|revoked_at|is_deleted|hidden_at|tombstone'
HDR
  cat "$fx/$fn-fn.sh" >> "$fx/$fn.sh"
  cat >> "$fx/$fn.sh" <<'RUN'
root="$1"; shift
db_visibility_check "$root" "$@"
RUN
done

mkdir -p "$fx/case/migrations" "$fx/case/tests"
cat > "$fx/case/migrations/001_add_deleted_at.sql" <<'SQL'
-- tombstone migration: mark rows as deleted
ALTER TABLE orders ADD COLUMN deleted_at TIMESTAMPTZ;
SQL
cat > "$fx/case/tests/orders.deploy.test.ts" <<'TS'
it('previous release reads a row with deleted_at set', () => {});
TS

mkdir -p "$fx/comment_only/migrations" "$fx/comment_only/tests"
cat > "$fx/comment_only/migrations/001_note.sql" <<'SQL'
-- tombstone note only, no column added
ALTER TABLE orders ADD COLUMN note TEXT;
SQL
cat > "$fx/comment_only/tests/orders.test.ts" <<'TS'
it('previous release reads orders', () => {});
TS

run_case() { ( cd "$fx/$1" && sh "$fx/$2.sh" . migrations/"$3" -- tests/"$4" ); }

pre="$(run_case case control 001_add_deleted_at.sql orders.deploy.test.ts)"
fixed="$(run_case case fixed 001_add_deleted_at.sql orders.deploy.test.ts)"
pre_c="$(run_case comment_only control 001_note.sql orders.test.ts)"
fixed_c="$(run_case comment_only fixed 001_note.sql orders.test.ts)"

printf '%s\n' "$pre" | grep -qF 'FAIL DB-005: migrations/001_add_deleted_at.sql:1: visibility column tombstone' \
  || { printf 'NOT VERIFIED V3.26: control did not reproduce comment-misattribution, got: %s\n' "${pre:-<none>}"; failures=1; }
printf '%s\n' "$fixed" | grep -qF 'NOT VERIFIED DB-005: migrations/001_add_deleted_at.sql:1: visibility column deleted_at' \
  || { printf 'FAIL V3.26: fixed detector did not cite deleted_at, got: %s\n' "${fixed:-<none>}"; failures=1; }
printf '%s\n' "$pre_c" | grep -qF 'visibility column tombstone' \
  || { printf 'NOT VERIFIED V3.26: control comment-only case changed, got: %s\n' "${pre_c:-<none>}"; failures=1; }
[ -z "$fixed_c" ] \
  || { printf 'FAIL V3.26: comment-only migration should not trigger, got: %s\n' "${fixed_c:-<none>}"; failures=1; }

printf 'V3.26 probe: control=%s\n' "${pre:-<clean>}"
printf 'V3.26 probe: fixed=%s\n' "${fixed:-<clean>}"
[ "$failures" -eq 0 ] && echo "V3.26 PASS" || echo "V3.26 FAIL"
[ "$failures" -eq 0 ]
```

- V3.27 the commit-gate secrets scan redacts the matched secret value from its
  output (M-123/M-51/skills/security-review/SKILL.md). The control is
  reconstructed by removing the redacting sed stage from the canonical command in
  `workflows/commit.md`. The regression proves the control echoes a synthetic
  non-real marker and the fixed command reports only the location with a redacted
  placeholder.

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in sed sh mktemp mkdir printf grep cat awk; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.27: $cmd is not available, no fixture was run"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v327.XXXXXX") || { echo "NOT VERIFIED V3.27: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

# Extract the canonical grep+sed pipeline from commit.md (Phase 3).
cmd_fixed="$(awk '/grep -rnE "\(/,/sed -E '\''s\/\(:\[0-9\]\+:\)\.\*\//' "$root/workflows/commit.md" \
  | sed 's/\\$//; s/<scoped-paths>/src/; s/^[[:space:]]*//' \
  | tr '\n' ' ' \
  | sed 's/  */ /g')"
[ -n "$cmd_fixed" ] || { echo "NOT VERIFIED V3.27: could not extract fixed command from commit.md"; exit 2; }
printf '%s\n' "$cmd_fixed" | grep -qF "REDACTED - secret candidate" \
  || { echo "FAIL V3.27: fixed command missing redaction placeholder"; failures=1; }

cmd_control="$(printf '%s\n' "$cmd_fixed" | sed 's/| sed -E.*REDACTED - secret candidate.*$//')"
[ -n "$cmd_control" ] || { echo "NOT VERIFIED V3.27: control reconstruction empty"; exit 2; }
printf '%s\n' "$cmd_control" | grep -qF "REDACTED - secret candidate" \
  && { echo "NOT VERIFIED V3.27: control still contains redaction; negative control is void"; failures=1; }

mkdir -p "$fx/repo/src"
marker='sk_test_ABCDEFGHIJKLMNOPQRSTUVWXYZabcdef1234'
printf 'export const key = "%s";\n' "$marker" > "$fx/repo/src/config.ts"

run_scan() {
  cmd="$1"
  ( cd "$fx/repo" && sh -c "$cmd" )
}

pre="$(run_scan "$cmd_control" || true)"
fixed="$(run_scan "$cmd_fixed" || true)"

printf '%s\n' "$pre" | grep -qF "$marker" \
  || { printf 'NOT VERIFIED V3.27: control did not echo synthetic marker, got: %s\n' "${pre:-<none>}"; failures=1; }
printf '%s\n' "$fixed" | grep -qF "$marker" \
  && { printf 'FAIL V3.27: fixed command echoed secret value, got: %s\n' "${fixed:-<none>}"; failures=1; }
printf '%s\n' "$fixed" | grep -qF '[REDACTED - secret candidate]' \
  || { printf 'FAIL V3.27: fixed command missing redacted placeholder, got: %s\n' "${fixed:-<none>}"; failures=1; }
printf '%s\n' "$fixed" | grep -qF 'src/config.ts:1:' \
  || { printf 'FAIL V3.27: fixed command lost location, got: %s\n' "${fixed:-<none>}"; failures=1; }

printf 'V3.27 probe: control contains marker=%s\n' "$(printf '%s\n' "$pre" | grep -qF "$marker" && echo yes || echo no)"
printf 'V3.27 probe: fixed contains marker=%s\n' "$(printf '%s\n' "$fixed" | grep -qF "$marker" && echo yes || echo no)"
[ "$failures" -eq 0 ] && echo "V3.27 PASS" || echo "V3.27 FAIL"
[ "$failures" -eq 0 ]
```

- V3.28 the client link set: §6.8 run exactly as written must report the eleven
  destinations of the repository. The controls are a fixture whose table and calls
  disagree in both directions, including a `link_skills` call with no row, a
  fixture whose `link_one` and `link_skills` calls are commented out, a fixture
  from which no destination can be read, and the §6.8 block with its call removed,
  which must print no `PASS`.

```sh
if [ -n "${ZSH_VERSION:-}" ]; then emulate sh; fi
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in awk mktemp sh printf grep cmp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.28: $cmd is not available, no fixture was run"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v328.XXXXXX") || { echo "NOT VERIFIED V3.28: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

awk '/^link_set_check\(\) \{/,/^\}$/' "$root/workflows/system-validation.md" > "$fx/link_set_check.sh"
grep -q '^link_set_check() {' "$fx/link_set_check.sh" \
  || { echo "NOT VERIFIED V3.28: link_set_check could not be extracted from system-validation.md"; exit 2; }

awk '/^### 6\.8 /{s=1;next} s&&/^## /{exit} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' \
  "$root/workflows/system-validation.md" > "$fx/section.sh"
[ -s "$fx/section.sh" ] || { echo "NOT VERIFIED V3.28: the 6.8 block could not be extracted"; exit 2; }
grep -v '^link_set_check ' "$fx/section.sh" > "$fx/nocall.sh"

cat > "$fx/compliant.md" <<'MD'
## Authorized paths

| Link | Points to |
|---|---|
| `$HOME/.client/commands` | `commands/` |
| `$HOME/.client/agents` | the generated projection |

## The block

link_one "$root/commands" "$HOME/.client/commands"
relink_projection "$HOME/.client/agents" "$generated" "$root/agents"
MD

cat > "$fx/defective.md" <<'MD'
## Authorized paths

| Link | Points to |
|---|---|
| `$HOME/.client/commands` | `commands/` |
| `$HOME/.client/agents` | the generated projection |

## The block

link_one "$root/commands" "$HOME/.client/commands"
link_one "$root/skills" "$HOME/.client/skills"
link_skills "$root/skills" "$HOME/.client/skillset"
MD

cat > "$fx/commented.md" <<'MD'
## Authorized paths

| Link | Points to |
|---|---|
| `$HOME/.client/commands` | `commands/` |
| `$HOME/.client/agents` | the generated projection |

## The block

    # link_one "$root/commands" "$HOME/.client/commands"
    # link_skills "$root/skills" "$HOME/.client/commands"
    relink_projection "$HOME/.client/agents" "$generated" "$root/agents"
MD

cat > "$fx/unreadable.md" <<'MD'
## Paths

| Link | Points to |
|---|---|
| `$HOME/.client/commands` | `commands/` |

## Script

link_one "$root/commands" "$HOME/.client/commands"
MD

run_check() {
  ( . "$fx/link_set_check.sh"; link_set_check "$1" )
}

pre="$(run_check "$fx/defective.md")"; pre_status=$?
fixed="$(run_check "$fx/compliant.md")"; fixed_status=$?
commented="$(run_check "$fx/commented.md")"; commented_status=$?
unread="$(run_check "$fx/unreadable.md")"; unread_status=$?
section="$(cd "$root" && sh "$fx/section.sh" 2>&1)"; section_status=$?
nocall="$(cd "$root" && sh "$fx/nocall.sh" 2>&1)"

[ "$pre_status" -ne 0 ] \
  || { printf 'FAIL V3.28: defective fixture exited 0, got: %s\n' "${pre:-<none>}"; failures=1; }
printf '%s\n' "$pre" | grep -qF 'FAIL LINK-SET-001: $HOME/.client/agents is in the table and no call creates it' \
  || { printf 'FAIL V3.28: missing table row was not reported, got: %s\n' "${pre:-<none>}"; failures=1; }
printf '%s\n' "$pre" | grep -qF 'FAIL LINK-SET-001: $HOME/.client/skills is created and not in the table' \
  || { printf 'FAIL V3.28: undeclared call was not reported, got: %s\n' "${pre:-<none>}"; failures=1; }
printf '%s\n' "$pre" | grep -qF 'FAIL LINK-SET-001: $HOME/.client/skillset is created and not in the table' \
  || { printf 'FAIL V3.28: an undeclared link_skills call was not reported, got: %s\n' "${pre:-<none>}"; failures=1; }

[ "$fixed_status" -eq 0 ] \
  || { printf 'FAIL V3.28: compliant fixture exited %s, got: %s\n' "$fixed_status" "${fixed:-<none>}"; failures=1; }
printf '%s\n' "$fixed" | grep -qF 'PASS LINK-SET-001: 2 destinations match' \
  || { printf 'FAIL V3.28: compliant fixture did not report two destinations, got: %s\n' "${fixed:-<none>}"; failures=1; }

{ [ "$commented_status" -eq 1 ] &&
  printf '%s\n' "$commented" | grep -qF 'FAIL LINK-SET-001: $HOME/.client/commands is in the table and no call creates it'; } \
  || { printf 'FAIL V3.28: a commented call was counted, status %s, got: %s\n' "$commented_status" "${commented:-<none>}"; failures=1; }

{ [ "$unread_status" -eq 2 ] && printf '%s\n' "$unread" | grep -q '^NOT VERIFIED LINK-SET-001'; } \
  || { printf 'FAIL V3.28: an unreadable file was not NOT VERIFIED, status %s, got: %s\n' "$unread_status" "${unread:-<none>}"; failures=1; }

[ "$section_status" -eq 0 ] \
  || { printf 'FAIL V3.28: the 6.8 block exited %s, got: %s\n' "$section_status" "${section:-<none>}"; failures=1; }
printf '%s\n' "$section" | grep -qF 'PASS LINK-SET-001: 11 destinations match' \
  || { printf 'FAIL V3.28: the 6.8 block did not report eleven destinations, got: %s\n' "${section:-<none>}"; failures=1; }

cmp -s "$fx/section.sh" "$fx/nocall.sh" \
  && { echo "FAIL V3.28: the 6.8 block has no link_set_check call to remove"; failures=1; }
printf '%s\n' "$nocall" | grep -qF 'PASS LINK-SET-001' \
  && { printf 'FAIL V3.28: the block without its call still reported a PASS, got: %s\n' "$nocall"; failures=1; }

printf 'V3.28 probe: defective findings=%s commented status=%s unreadable status=%s\n' \
  "$(printf '%s\n' "$pre" | grep -c '^FAIL LINK-SET-001')" "$commented_status" "$unread_status"
printf 'V3.28 probe: 6.8 block=%s\n' "${section:-<silent>}"
printf 'V3.28 probe: block without call=%s\n' "${nocall:-<silent>}"
[ "$failures" -eq 0 ] && echo "V3.28 PASS" || echo "V3.28 FAIL"
[ "$failures" -eq 0 ]
```

- V3.29 the bootstrap block of `workflows/bootstrap.md`, run in a temporary HOME
  and state root. The destinations are read from the Authorized paths table and
  the expected target of each one is declared here by its name and client. The
  cases are: the first run under `sh` with the first-run line of `AGENTS.md`
  before and after it; the first run under `bash`, zsh, and `eval` inside zsh; a
  rerun that keeps the ledger rows and writes the record again; pruning of
  superseded records of the same repository while records of other keys are kept;
  a failed run over a ready machine, which leaves no ready record and prunes
  nothing; repair of broken links and repoint of the canonical `agents` links,
  with the old target printed; refusal of a foreign link and of the canonical link
  at the Codex destination; foreign directories; a failed catalog publication,
  which leaves the `agents` destinations as they were; a real directory at a
  projection path, which is kept and reported; the manual command of the workflow
  under `sh` and an interactive zsh; the two copies of the first-run line; and a
  repository whose tracked, untracked, and ignored files the block does not write.
  The Claude Code Skill destination is a real directory with one link per Skill.
  Its cases run in their own copy of a pristine clone, never in the working tree:
  the migration of the old whole-directory link, which moves an untracked
  `synced` folder out of `skills/` and keeps a tracked one; a broken link there; an
  old link with a trailing slash, a link elsewhere, and a regular file, which fail
  and are kept; a real directory whose foreign entries are kept and whose broken
  Skill link is repaired; a Skill added, removed, or without `SKILL.md`, seen by
  the first-run line and linked or pruned by the next run; a Skill name with a
  space; a `skills/` folder with no Skill, which fails; a write that the Claude app
  makes into the Skill directory, which leaves the copy unchanged; and the
  first-run line under `sh`, `bash`, and an interactive zsh whose startup file
  defines aliases (including `echo`), a `chpwd` hook, and `nomatch`, and one
  whose `sh` is replaced, which prints `missing`; and a user folder with the
  name of a repository Skill, which is kept, fails, and writes no record; and a
  canonical agent that the class gate rejects, which fails, publishes no catalog of
  any client, and writes no record. When the working tree holds
  a `synced` folder in `skills/`, every case runs on a copy. A scan of this block reports any use
  of the real `$HOME` outside the case directories. The projections of the first
  run load Skills on demand: no Claude Code projection has a `skills` key, and each
  v1 agent with an allowlist names every id, each resolving to its `SKILL.md`, in the
  sentence of each client, with the path and `DETENIDO` for Claude Code and Codex,
  the read rule for Claude Code, and the skill tool for OpenCode. The Skill read
  rule probe runs with no settings file and with five: the rule in a multiline and
  a single-line `allow` array prints its `PASS`; the rule only in `deny`, in `deny`
  after an `allow` array, or as a longer path prints the `NOTE`; each file stays
  byte-identical, and `CLAUDE_CONFIG_DIR` is unset. Each mutation control removes
  or breaks one behavior of the block and must be detected; the controls of the
  Skill directory run in copies.

```sh
if [ -n "${ZSH_VERSION:-}" ]; then emulate sh; fi
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in git awk grep sed dirname mkdir ln readlink cksum mv mktemp sh find sort cmp wc tr cp ls; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.29: $cmd is not available, the block was not run"; exit 2; }
done
# The cases run with the git defaults, so a developer setting cannot hide a defect.
GIT_CONFIG_NOSYSTEM=1; GIT_CONFIG_GLOBAL=/dev/null
export GIT_CONFIG_NOSYSTEM GIT_CONFIG_GLOBAL
top="$(git -C "$root" rev-parse --show-toplevel 2>/dev/null)"
[ -n "$top" ] || { echo "NOT VERIFIED V3.29: $root is not inside a git repository"; exit 2; }

fx=$(mktemp -d "${TMPDIR:-/tmp}/v329.XXXXXX") || { echo "NOT VERIFIED V3.29: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

awk '/^## The block$/{s=1;next} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' \
  "$top/workflows/bootstrap.md" > "$fx/block.sh"
awk '/^## First Run on This Machine$/{s=1;next} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' \
  "$top/AGENTS.md" > "$fx/first-run.sh"
awk '/^## Record check$/{s=1;next} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' \
  "$top/workflows/bootstrap.md" > "$fx/record-check.sh"
awk '/^## Authorized paths/{t=1;next} t&&/^## /{exit}
     t&&/^\|/{split($0,cell,"|"); d=cell[2]; gsub(/^[ `]+|[ `]+$/,"",d)
              if (d ~ /^\$HOME\//) { sub(/^\$HOME\//,"",d); print d }}' \
  "$top/workflows/bootstrap.md" > "$fx/destinations"
{ [ -s "$fx/block.sh" ] && [ -s "$fx/first-run.sh" ] && [ -s "$fx/record-check.sh" ] &&
  [ -s "$fx/destinations" ]; } \
  || { echo "NOT VERIFIED V3.29: the block, a first-run line, or the table could not be extracted"; exit 2; }

# The cases that change skills/, use the old whole-directory Skill link, or run a
# Skill control work in their own copy of this pristine clone, never in the
# working tree. The clone holds HEAD for skills/ and the working-tree agents/.
git clone -q --no-hardlinks --depth 1 "file://$top" "$fx/pristine" 2>/dev/null \
  || { echo "NOT VERIFIED V3.29: the repository could not be cloned, the block was not run"; exit 2; }
# The block under test is the working-tree block, so the clone takes the agents/ folder of
# the working tree too: the block and the definitions it reads are then validated together.
# skills/ stays that of HEAD, because the cases below change and pollute it on purpose.
rm -rf "$fx/pristine/agents" && cp -R "$top/agents" "$fx/pristine/agents" \
  || { echo "NOT VERIFIED V3.29: the agents folder could not be copied into the clone, the block was not run"; exit 2; }
if [ -e "$top/skills/synced" ] || [ -L "$top/skills/synced" ]; then
  echo "NOTE V3.29: $top/skills/synced exists, so every case runs on a copy of the repository"
  cp -R "$fx/pristine" "$fx/top-copy"
  top="$(git -C "$fx/top-copy" rev-parse --show-toplevel)"
fi
# Static scan: no line of this block may use the real HOME (home-scan-self).
awk '/^- V3\.29 the bootstrap block of /{s=1;next} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' \
  "$root/workflows/system-validation.md" \
  | grep -nE '(^|[^\\])\$\{?HOME([^_A-Za-z0-9]|$)|(^|[[:space:]"'\''=])~/' | grep -v 'home-scan-self' > "$fx/home-uses" # home-scan-self
[ ! -s "$fx/home-uses" ] || { echo "FAIL V3.29: the block uses the real HOME: $(head -n 1 "$fx/home-uses")"; failures=1; }

total=$(wc -l < "$fx/destinations" | tr -d ' ')
[ "$total" -eq 11 ] || { echo "FAIL V3.29: the table lists $total destinations, expected 11"; failures=1; }
key=$(printf '%s' "$top" | cksum | awk '{print $1}')

one() { grep -E "$1" "$fx/destinations" | head -n 1; }
claude_commands="$(one '[c]laude/commands$')"
claude_agents="$(one '[c]laude/agents$')"
claude_skills="$(one '[c]laude/skills$')"
codex_agents="$(one '[c]odex/agents$')"
opencode_commands="$(one '[o]pencode/commands$')"
opencode_agents="$(grep -E '[o]pencode/agents$' "$fx/destinations")"
{ [ -n "$claude_commands" ] && [ -n "$claude_agents" ] && [ -n "$claude_skills" ] && [ -n "$codex_agents" ] &&
  [ -n "$opencode_commands" ] && [ -n "$opencode_agents" ]; } \
  || { echo "NOT VERIFIED V3.29: a destination the cases need is not in the table"; exit 2; }

fail_case() { echo "FAIL V3.29: $*"; failures=1; }
# The read-only Claude rule for this repository, the NOTE the block prints while the
# rule is absent from the user settings, and the PASS it prints when it is present.
claude_dir="${claude_agents%/agents}"
rule="Read(/$top/**)"
rule_note="NOTE  claude-skill-read: add \"$rule\" to permissions.allow in the Claude Code user settings (human decision)"
rule_pass="PASS  claude-skill-read rule present in "
# $1 = projections directory; $2 = repository root. Prints one line per defect of the
# on-demand Skill projection, then "CHECKED <n>" with the number of agents with an
# allowlist: no Claude projection has a skills key; every v1 agent with an allowlist
# names each id in the Claude, OpenCode, and Codex sentence, each id resolves to a
# SKILL.md, the Claude sentence names the path, the rule, and DETENIDO, the Codex one
# the path and DETENIDO, and the OpenCode one the skill tool; an empty allowlist has none.
ondemand_defects() {
  od_n=0
  for od_p in "$1"/claude/agents/*.md; do
    awk '/^---$/{n++; next} n==1' "$od_p" | grep -q '^skills:' && echo "${od_p##*/}: the Claude projection has a skills key"
  done
  for od_c in "$2"/agents/*.md; do
    grep -q '^schema: ai-engineering.subagent.v1$' "$od_c" || continue
    od_id=${od_c##*/}; od_id=${od_id%.md}
    od_ids=$(awk '/^---$/{n++; next} n!=1{next} /^context:/{c=1; next} c && /^  skills:/{s=1; next} s && /^    - /{print $2; next} s{exit}' "$od_c")
    # The class of the agent decides which clients carry it: Claude every class, OpenCode
    # every class but writer and runner, Codex the readers only. A projection that a class
    # does not reach must not exist.
    od_cls=$(awk '/^---$/{n++; next} n==1&&/^class:/{print $2; exit}' "$od_c"); od_cls=${od_cls:-reader}
    od_oc=1; od_cx=1
    case "$od_cls" in writer|runner) od_oc=0 ;; esac
    [ "$od_cls" = reader ] || od_cx=0
    od_bad=0
    [ -f "$1/claude/agents/$od_id.md" ] || od_bad=1
    if [ "$od_oc" -eq 1 ]; then [ -f "$1/opencode/agents/$od_id.md" ] || od_bad=1; else [ ! -e "$1/opencode/agents/$od_id.md" ] || od_bad=1; fi
    if [ "$od_cx" -eq 1 ]; then [ -f "$1/codex/agents/$od_id.toml" ] || od_bad=1; else [ ! -e "$1/codex/agents/$od_id.toml" ] || od_bad=1; fi
    if [ "$od_bad" -eq 1 ]; then echo "$od_id: a projection is missing or present for a client its class does not reach"; continue; fi
    od_cn=$(grep -m1 '^> Canonical delegation mode:' "$1/claude/agents/$od_id.md")
    od_on=""; [ "$od_oc" -eq 0 ] || od_on=$(grep -m1 '^> Canonical delegation mode:' "$1/opencode/agents/$od_id.md")
    od_xn=""; [ "$od_cx" -eq 0 ] || od_xn=$(grep '^Skills load on demand:' "$1/codex/agents/$od_id.toml")
    if [ -z "$od_ids" ]; then
      printf '%s\n%s\n%s\n' "$od_cn" "$od_on" "$od_xn" | grep -q 'Skills load on demand' \
        && echo "$od_id: an empty allowlist carries an on-demand sentence"
      continue
    fi
    od_n=$((od_n + 1))
    for od_s in $od_ids; do
      [ -f "$2/skills/$od_s/SKILL.md" ] || echo "$od_id: $od_s does not resolve to skills/$od_s/SKILL.md"
      printf '%s\n' "$od_cn" | grep -Fq "\`$od_s\`" || echo "$od_id: the Claude sentence does not name $od_s"
      [ "$od_oc" -eq 0 ] || printf '%s\n' "$od_on" | grep -Fq "\`$od_s\`" || echo "$od_id: the OpenCode sentence does not name $od_s"
      [ "$od_cx" -eq 0 ] || printf '%s\n' "$od_xn" | grep -Fq "\`$od_s\`" || echo "$od_id: the Codex sentence does not name $od_s"
    done
    for od_w in "$2/skills/<id>/SKILL.md" "Read(/$2/**)" DETENIDO; do
      printf '%s\n' "$od_cn" | grep -Fq "$od_w" || echo "$od_id: the Claude sentence lacks $od_w"
    done
    if [ "$od_cx" -eq 1 ]; then
      for od_w in "$2/skills/<id>/SKILL.md" DETENIDO; do
        printf '%s\n' "$od_xn" | grep -Fq "$od_w" || echo "$od_id: the Codex sentence lacks $od_w"
      done
    fi
    [ "$od_oc" -eq 0 ] || printf '%s\n' "$od_on" | grep -Fq 'with the skill tool by its id' || echo "$od_id: the OpenCode sentence lacks the skill tool"
  done
  echo "CHECKED $od_n"
}
# $1 = name; $2 = settings content, empty for no settings file; $3 = block (default the
# block): runs it in case k-<name> and keeps a copy of the settings file it was given
settings_run() {
  mkdir -p "$fx/k-$1/home/$claude_dir"
  if [ -n "$2" ]; then
    printf '%s\n' "$2" > "$fx/k-$1/home/$claude_dir/settings.json"
    cp "$fx/k-$1/home/$claude_dir/settings.json" "$fx/k-$1.orig"
  fi
  run_block "${3:-$fx/block.sh}" "$fx/k-$1"
}
# $1 = probe case: the settings file it gives the block
settings_body() {
  case "$1" in
    multiline) printf '{\n  "permissions": {\n    "allow": [\n      "Bash(ls:*)",\n      "%s"\n    ]\n  }\n}' "$rule" ;;
    single) printf '{"permissions":{"allow":["%s"]}}' "$rule" ;;
    deny-only) printf '{"permissions":{"deny":["%s"]}}' "$rule" ;;
    allow-then-deny) printf '{"permissions":{"allow":["Bash(ls:*)"],"deny":["%s"]}}' "$rule" ;;
    prefix) printf '{"permissions":{"allow":["Read(/%s-old/**)"]}}' "$top" ;;
  esac
}
# $1 = repository: its status, its tracked changes, and the content of untracked and ignored files
repository_state() {
  {
    git -C "$1" status --porcelain --ignored
    git -C "$1" diff
    git -C "$1" -c core.quotePath=false ls-files --others | grep -v '\.DS_Store$' | while IFS= read -r other; do
      printf '%s ' "$other"; cksum < "$1/$other" 2>/dev/null || echo unreadable
    done
  } | cksum
}
repository_before="$(repository_state "$top")"

# $1 = block file; $2 = case directory; $3 = shell (sh, bash, zsh, zsh-eval); $4 = repository
run_block() {
  mkdir -p "$2/home"
  (
    cd "${4:-$top}" || exit 2
    HOME="$2/home"; AI_ENGINEERING_STATE_HOME="$2/state"; ZDOTDIR="$2/home"
    export HOME AI_ENGINEERING_STATE_HOME ZDOTDIR
    # The Claude settings probe reads the settings file of the case HOME only.
    unset CLAUDE_CONFIG_DIR
    case "${3:-sh}" in
      zsh-eval) zsh -c 'eval "$(cat "$1")"' zsh-eval "$1" ;;
      *) "${3:-sh}" "$1" ;;
    esac 2>&1
  )
}
# $1 = case directory; $2 = repository root (default the working tree); $3 = shell
first_run_line() {
  (cd "${2:-$top}" && HOME="$1/home" AI_ENGINEERING_STATE_HOME="$1/state" "${3:-sh}" "$fx/first-run.sh")
}
# $1 = repository root: the key of its ready record
key_of() { printf '%s' "$1" | cksum | awk '{print $1}'; }
# $1 = repository root: the Skill fingerprint that the block writes on line 2 of the record
fingerprint_of() {
  LC_ALL=C sh -c 'r=$1; for s in "$r"/skills/*/SKILL.md; do [ -f "$s" ] && printf "%s\n" "${s#"$r"/}"; done | cksum' sh "$1"
}
# $1 = name: a fresh copy of the pristine clone; prints its root as git reports it
new_copy() {
  cp -R "$fx/pristine" "$fx/$1-repo" && git -C "$fx/$1-repo" rev-parse --show-toplevel
}
# $1 = case directory; $2 = repository root; returns 0 when the Skill destination is a
# real directory with exactly one resolving link per Skill folder of that repository
check_skill_dir() {
  sd="$1/home/$claude_skills"; skill_ok=0
  if [ -L "$sd" ] || [ ! -d "$sd" ]; then
    fail_case "$claude_skills is not a real directory ($1)"; return 1
  fi
  for sf in "$2"/skills/*/SKILL.md; do
    [ -f "$sf" ] || continue
    sn=${sf%/SKILL.md}; sn=${sn##*/}
    if [ -L "$sd/$sn" ] && [ "$(readlink "$sd/$sn")" = "$2/skills/$sn" ] && [ -e "$sd/$sn" ]; then :; else
      fail_case "$claude_skills/$sn does not link to $2/skills/$sn ($1)"; skill_ok=1
    fi
  done
  for se in "$sd"/* "$sd"/.[!.]* "$sd"/..?*; do
    [ -L "$se" ] || continue
    if [ "$(readlink "$se")" = "$2/skills/${se##*/}" ] && [ ! -f "$2/skills/${se##*/}/SKILL.md" ]; then
      fail_case "$se links to a removed Skill ($1)"; skill_ok=1
    fi
  done
  return "$skill_ok"
}
# $1 = destination relative to HOME; $2 = case directory
expected_target() {
  name="${1##*/}"
  case "$name" in
    agents)
      case "$1" in
        *opencode*) printf '%s\n' "$2/state/projections/opencode/agents" ;;
        *[c]laude*) printf '%s\n' "$2/state/projections/claude/agents" ;;
        *[c]odex*) printf '%s\n' "$2/state/projections/codex/agents" ;;
      esac ;;
    *) printf '%s\n' "$top/$name" ;;
  esac
}
# $1 = case directory; sets matched to the number of destinations that link and resolve as declared
check_links() {
  matched=0
  while IFS= read -r d; do
    if [ "$d" = "$claude_skills" ]; then
      check_skill_dir "$1" "$top" && matched=$((matched + 1))
      continue
    fi
    want="$(expected_target "$d" "$1")"
    if [ -L "$1/home/$d" ] && [ "$(readlink "$1/home/$d")" = "$want" ] && [ -e "$1/home/$d" ]; then
      matched=$((matched + 1))
    else
      fail_case "$d does not link to $want ($1)"
    fi
  done < "$fx/destinations"
}
links_snapshot() {
  while IFS= read -r d; do printf '%s %s\n' "$d" "$(readlink "$1/home/$d")"; done < "$fx/destinations"
  ls -lAi "$1/home/$claude_skills"
}
seed_records() {
  mkdir -p "$1/state/bootstrap"
  for record in "$key.done" "$key.v2.done" "$key.v3.done" "$key.v4.done" "${key}1.done" "999999.v2.done"; do
    printf 'seed\n' > "$1/state/bootstrap/$record"
  done
}
seed_ledger_row() {
  printf 'L-probe\tglobal\tenforced\tPROBE-001\tv329\t2026-01-01\tglobal/probe.md\n' >> "$1/state/learnings/index.tsv"
}

cmp -s "$fx/first-run.sh" "$fx/record-check.sh" \
  || fail_case "the first-run line of AGENTS.md and of the bootstrap workflow differ"

# Case 1: first run under sh
c1="$fx/c1"; mkdir -p "$c1/home"
before="$(first_run_line "$c1")"
out="$(run_block "$fx/block.sh" "$c1")"; exit_code=$?
after="$(first_run_line "$c1")"
[ "$before" = missing ] || fail_case "the first-run line printed '$before' before the run, expected missing"
[ "$exit_code" -eq 0 ] || { fail_case "first run exited $exit_code"; printf '%s\n' "$out" | grep '^FAIL'; }
[ "$after" = ready ] || fail_case "the first-run line printed '$after' after the run, expected ready"
[ -f "$c1/state/bootstrap/$key.v5.done" ] || fail_case "the first run wrote no .v5 record"
check_links "$c1"
(cd "$c1/home" && find . ! -type d | sed 's#^\./##' | sort) > "$fx/home-entries"
{
  grep -vxF "$claude_skills" "$fx/destinations"
  for sf in "$top"/skills/*/SKILL.md; do
    [ -f "$sf" ] || continue
    sn=${sf%/SKILL.md}; printf '%s/%s\n' "$claude_skills" "${sn##*/}"
  done
} | sort > "$fx/destinations.sorted"
cmp -s "$fx/home-entries" "$fx/destinations.sorted" \
  || fail_case "the HOME holds entries other than the table destinations and the Skill links"
(cd "$c1/home" && find . -type d ! -name . | sed 's#^\./##') | while IFS= read -r dir; do
  awk -v parent="$dir/" -v dir="$dir" '$0 == dir || index($0, parent) == 1 { found = 1 } END { exit !found }' "$fx/destinations" || echo "$dir"
done > "$fx/extra-dirs"
[ ! -s "$fx/extra-dirs" ] || fail_case "a directory that is no parent of a destination was created: $(head -n 1 "$fx/extra-dirs")"
printf 'V3.29 probe: first run exit=%s pass=%s fail=%s links=%s line=%s->%s\n' "$exit_code" \
  "$(printf '%s\n' "$out" | grep -c '^PASS')" "$(printf '%s\n' "$out" | grep -c '^FAIL')" \
  "$matched" "$before" "$after"
printf '%s\n' "$out" | grep -qxF "$rule_note" || fail_case "the first run without a Claude settings file did not print: $rule_note"
[ ! -e "$c1/home/$claude_dir/settings.json" ] || fail_case "the first run created the Claude settings file"

# Case 1b: first run under the other shells a client may use
for shell_name in bash zsh zsh-eval; do
  if ! command -v "${shell_name%-eval}" >/dev/null 2>&1; then
    echo "NOT VERIFIED V3.29: ${shell_name%-eval} is not available, the $shell_name run was not executed"
    continue
  fi
  cs="$fx/shell-$shell_name"
  out="$(run_block "$fx/block.sh" "$cs" "$shell_name")"; exit_code=$?
  [ "$exit_code" -eq 0 ] || { fail_case "the $shell_name run exited $exit_code"; printf '%s\n' "$out" | grep '^FAIL'; }
  [ -f "$cs/state/bootstrap/$key.v5.done" ] || fail_case "the $shell_name run wrote no .v5 record"
  check_links "$cs"
  printf 'V3.29 probe: %s exit=%s pass=%s links=%s\n' "$shell_name" "$exit_code" \
    "$(printf '%s\n' "$out" | grep -c '^PASS')" "$matched"
done

# Case 2: rerun on the prepared machine
seed_ledger_row "$c1"
printf 'stale\n' > "$c1/state/bootstrap/$key.v5.done"
links_snapshot "$c1" > "$fx/links.before"
ledger_before="$(cksum < "$c1/state/learnings/index.tsv")"
catalog_before="$(readlink "$c1/state/projections/claude/agents")"
out="$(run_block "$fx/block.sh" "$c1")"; exit_code=$?
links_snapshot "$c1" > "$fx/links.after"
catalog_after="$(readlink "$c1/state/projections/claude/agents")"
[ "$exit_code" -eq 0 ] || fail_case "rerun exited $exit_code"
cmp -s "$fx/links.before" "$fx/links.after" || fail_case "the rerun changed a client link"
[ "$ledger_before" = "$(cksum < "$c1/state/learnings/index.tsv")" ] || fail_case "the rerun changed the ledger"
[ "$catalog_before" != "$catalog_after" ] || fail_case "the rerun did not publish a new catalog version"
for client in opencode claude codex; do
  versions=$(find "$c1/state/projections/$client" -mindepth 1 -maxdepth 1 -type d -name '.agents.*' | wc -l | tr -d ' ')
  [ "$versions" -eq 1 ] || fail_case "$client keeps $versions catalog versions after the rerun, expected 1"
done
[ "$(sed -n 1p "$c1/state/bootstrap/$key.v5.done" 2>/dev/null)" = "$top" ] || fail_case "the rerun did not write the record again"
[ "$(sed -n 2p "$c1/state/bootstrap/$key.v5.done" 2>/dev/null)" = "$(fingerprint_of "$top")" ] \
  || fail_case "the record does not hold the Skill fingerprint on its second line"
printf 'V3.29 probe: rerun exit=%s catalog replaced=%s\n' "$exit_code" \
  "$([ "$catalog_before" != "$catalog_after" ] && echo yes || echo no)"

# Case 3: superseded records of this repository are removed, other keys are kept
c2="$fx/c2"; seed_records "$c2"
[ "$(first_run_line "$c2")" = missing ] || fail_case "the first-run line accepted a .v4 record"
out="$(run_block "$fx/block.sh" "$c2")"; exit_code=$?
[ "$exit_code" -eq 0 ] || fail_case "the run over seeded records exited $exit_code"
[ ! -e "$c2/state/bootstrap/$key.done" ] || fail_case "the unversioned record was kept"
[ ! -e "$c2/state/bootstrap/$key.v2.done" ] || fail_case "the .v2 record was kept"
[ ! -e "$c2/state/bootstrap/$key.v3.done" ] || fail_case "the .v3 record was kept"
[ ! -e "$c2/state/bootstrap/$key.v4.done" ] || fail_case "the .v4 record was kept"
[ -f "$c2/state/bootstrap/${key}1.done" ] || fail_case "a record of another key was removed"
[ -f "$c2/state/bootstrap/999999.v2.done" ] || fail_case "a record of another repository was removed"
printf 'V3.29 probe: pruning removed=%s\n' "$(printf '%s\n' "$out" | grep -c '^NOTE  removed superseded')"

# $1 = block file; $2 = case directory: a ready machine whose next run fails
failed_run_over_ready() {
  run_block "$fx/block.sh" "$2" >/dev/null
  seed_records "$2"
  rm -f "$2/home/$claude_commands"
  mkdir -p "$2/home/$claude_commands"
  run_block "$1" "$2" >/dev/null
}

# Case 3b: a failed run over a ready machine leaves no ready record and prunes nothing
c7="$fx/c7"; failed_run_over_ready "$fx/block.sh" "$c7"; exit_code=$?
[ "$exit_code" -ne 0 ] || fail_case "the failed run over a ready machine exited 0"
[ ! -e "$c7/state/bootstrap/$key.v5.done" ] || fail_case "a failed run kept the ready record"
{ [ -f "$c7/state/bootstrap/$key.v2.done" ] && [ -f "$c7/state/bootstrap/$key.done" ]; } \
  || fail_case "a failed run removed a superseded record"
printf 'V3.29 probe: failed rerun exit=%s\n' "$exit_code"

# $1 = block file; $2 = case directory: broken links and canonical agents links
repair_run() {
  mkdir -p "$2/home"
  for d in $claude_commands $codex_agents; do mkdir -p "$(dirname "$2/home/$d")"; done
  ln -s "$fx/gone-commands" "$2/home/$claude_commands"
  ln -s "$fx/gone-agents" "$2/home/$codex_agents"
  for d in $opencode_agents $claude_agents; do
    mkdir -p "$(dirname "$2/home/$d")"; ln -s "$top/agents" "$2/home/$d"
  done
  run_block "$1" "$2"
}

# Case 4a: broken links are repaired and canonical agents links repointed, with the old target printed
c4="$fx/c4"; out="$(repair_run "$fx/block.sh" "$c4")"; exit_code=$?
[ "$exit_code" -eq 0 ] || fail_case "the repair run exited $exit_code"
for d in $claude_commands $codex_agents $opencode_agents $claude_agents; do
  [ "$(readlink "$c4/home/$d")" = "$(expected_target "$d" "$c4")" ] || fail_case "$d was not repaired or repointed"
done
printf '%s\n' "$out" | grep -F "$c4/home/$claude_commands " | grep -qF "$fx/gone-commands" \
  || fail_case "the repair of a broken link did not print its old target"
printf '%s\n' "$out" | grep -F "$c4/home/$codex_agents " | grep -qF "$fx/gone-agents" \
  || fail_case "the repair of a broken agents link did not print its old target"
for d in $opencode_agents $claude_agents; do
  printf '%s\n' "$out" | grep -F "$c4/home/$d " | grep -qF "$top/agents" \
    || fail_case "the repoint of $d did not print its old target"
done
printf 'V3.29 probe: repair exit=%s\n' "$exit_code"

# Case 4b: a foreign link and the canonical link at the Codex destination are refused
c5="$fx/c5"; mkdir -p "$c5/home" "$fx/foreign"
mkdir -p "$(dirname "$c5/home/$codex_agents")" "$(dirname "$c5/home/$opencode_commands")"
ln -s "$top/agents" "$c5/home/$codex_agents"
ln -s "$fx/foreign" "$c5/home/$opencode_commands"
out="$(run_block "$fx/block.sh" "$c5")"; exit_code=$?
[ "$exit_code" -ne 0 ] || fail_case "the refusal run exited 0"
[ "$(readlink "$c5/home/$codex_agents")" = "$top/agents" ] || fail_case "the Codex agents link was changed"
[ "$(readlink "$c5/home/$opencode_commands")" = "$fx/foreign" ] || fail_case "a foreign link was changed"
for d in $codex_agents $opencode_commands; do
  printf '%s\n' "$out" | grep '^FAIL' | grep -qF "$c5/home/$d " || fail_case "no FAIL line names $d"
done
[ ! -e "$c5/state/bootstrap/$key.v5.done" ] || fail_case "a refused run wrote a record"
printf 'V3.29 probe: refusal exit=%s\n' "$exit_code"

# $1 = block file; $2 = case directory: a directory at a link_one and at an agents destination
directory_run() {
  for d in $claude_commands $claude_agents; do
    mkdir -p "$2/home/$d"; printf 'keep\n' > "$2/home/$d/keep"
  done
  run_block "$1" "$2"
}
directory_kept() { [ ! -L "$1" ] && [ "$(cat "$1/keep" 2>/dev/null)" = keep ]; }

# Case 5: foreign directories at destinations are kept
c6="$fx/c6"; out="$(directory_run "$fx/block.sh" "$c6")"; exit_code=$?
[ "$exit_code" -ne 0 ] || fail_case "a foreign directory run exited 0"
for d in $claude_commands $claude_agents; do
  directory_kept "$c6/home/$d" || fail_case "the foreign directory $d was changed"
  printf '%s\n' "$out" | grep '^FAIL' | grep -qF "$c6/home/$d " || fail_case "no FAIL line names the directory $d"
done
[ "$(first_run_line "$c6")" = missing ] || fail_case "a failed run left the repository ready"
printf 'V3.29 probe: foreign directory exit=%s\n' "$exit_code"

# $1 = block file; $2 = case directory: canonical agents links on a machine whose publication fails
unpublished_run() {
  mkdir -p "$2/home"
  for d in $opencode_agents $claude_agents; do
    mkdir -p "$(dirname "$2/home/$d")"; ln -s "$top/agents" "$2/home/$d"
  done
  sed -e 's/^\( *\)publish_projection opencode .*/\1fail "forced publication failure"/' \
      -e 's/^\( *\)publish_projection claude .*/\1fail "forced publication failure"/' "$1" > "$2/block.sh"
  grep -q 'forced publication failure' "$2/block.sh" || echo "FAIL V3.29: the forced publication failure was not applied to the block"
  run_block "$2/block.sh" "$2"
}

# Case 6: a failed publication leaves the agents destinations as they were
c8="$fx/c8"; out="$(unpublished_run "$fx/block.sh" "$c8")"; exit_code=$?
[ "$exit_code" -ne 0 ] || fail_case "a failed publication run exited 0"
for d in $opencode_agents $claude_agents; do
  { [ "$(readlink "$c8/home/$d")" = "$top/agents" ] && [ -e "$c8/home/$d" ]; } \
    || fail_case "$d was repointed although its projection was not published"
  printf '%s\n' "$out" | grep '^FAIL' | grep -qF "$c8/home/$d " || fail_case "no FAIL line names the unchanged $d"
done
printf 'V3.29 probe: failed publication exit=%s\n' "$exit_code"

# $1 = block file; $2 = case directory: a real directory at a stable projection path
migrated_run() {
  mkdir -p "$2/state/projections/claude/agents"
  printf 'keep\n' > "$2/state/projections/claude/agents/keep"
  run_block "$1" "$2"
}
migrated_kept() {
  [ "$(cat "$1"/state/projections/claude/.agents.migrated.*/keep 2>/dev/null)" = keep ]
}

# Case 7: that directory is moved aside, kept, and reported
c9="$fx/c9"; out="$(migrated_run "$fx/block.sh" "$c9")"; exit_code=$?
[ "$exit_code" -eq 0 ] || fail_case "the migration run exited $exit_code"
migrated_kept "$c9" || fail_case "the previous projection directory was not kept"
printf '%s\n' "$out" | grep '^NOTE' | grep -qF '.agents.migrated.' || fail_case "the kept directory was not reported"
printf 'V3.29 probe: migrated directory exit=%s kept=%s\n' "$exit_code" "$(migrated_kept "$c9" && echo yes || echo no)"

# Case 8: the manual command of the workflow, under sh and typed into an interactive zsh
awk '/^## When it runs$/{s=1;next} s&&/^## /{exit} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' \
  "$top/workflows/bootstrap.md" > "$fx/manual.sh"
if [ "$(wc -l < "$fx/manual.sh" | tr -d ' ')" -ne 1 ] || ! grep -q '^awk .*| sh$' "$fx/manual.sh"; then
  fail_case "the manual command is not one awk line piped to sh"
else
  for shell_name in sh zsh-interactive; do
    cm="$fx/manual-$shell_name"; mkdir -p "$cm/home"
    case "$shell_name" in
      sh) out="$(run_block "$fx/manual.sh" "$cm")" ;;
      *)
        if ! command -v zsh >/dev/null 2>&1; then
          echo "NOT VERIFIED V3.29: zsh is not available, the interactive manual command was not executed"
          continue
        fi
        out="$(cd "$top" && HOME="$cm/home" AI_ENGINEERING_STATE_HOME="$cm/state" ZDOTDIR="$cm/home" zsh -f -i < "$fx/manual.sh" 2>&1)" ;;
    esac
    [ -f "$cm/state/bootstrap/$key.v5.done" ] || fail_case "the manual command under $shell_name wrote no .v5 record"
    check_links "$cm"
    printf 'V3.29 probe: manual %s pass=%s links=%s\n' "$shell_name" "$(printf '%s\n' "$out" | grep -c '^PASS')" "$matched"
  done
fi

# Skill destination cases. Each one runs in its own copy of the pristine clone.
# $1 = case directory: the write that the Claude app makes into the Skill directory
app_write() {
  mkdir -p "$1/home/$claude_skills/synced/u1" && printf '{}\n' > "$1/home/$claude_skills/synced/u1/manifest.json"
}
# $1 = repository root: the name of its first Skill folder
first_skill() {
  for sf in "$1"/skills/*/SKILL.md; do
    [ -f "$sf" ] || continue
    sn=${sf%/SKILL.md}; printf '%s\n' "${sn##*/}"; return 0
  done
}

# Case 9a: the old whole-directory link is migrated and an untracked skills/synced leaves the copy
s1r="$(new_copy s1)"; s1="$fx/s1"; mkdir -p "$(dirname "$s1/home/$claude_skills")"
ln -s "$s1r/skills" "$s1/home/$claude_skills"
mkdir -p "$s1r/skills/synced/u1"; printf '{}\n' > "$s1r/skills/synced/u1/manifest.json"
out="$(run_block "$fx/block.sh" "$s1" sh "$s1r")"; exit_code=$?
[ "$exit_code" -eq 0 ] || { fail_case "the migration run exited $exit_code"; printf '%s\n' "$out" | grep '^FAIL'; }
check_skill_dir "$s1" "$s1r" || :
[ ! -e "$s1r/skills/synced" ] || fail_case "the migration left skills/synced in the repository"
[ -f "$s1/home/$claude_skills/synced/u1/manifest.json" ] || fail_case "the migration did not move skills/synced to the Skill directory"
printf '%s\n' "$out" | grep '^PASS' | grep -qF "it pointed at $s1r/skills)" || fail_case "the migration did not print the old target"
[ "$(first_run_line "$s1" "$s1r")" = ready ] || fail_case "the migrated copy is not ready"
printf 'V3.29 probe: migration exit=%s moved=%s\n' "$exit_code" "$([ -e "$s1r/skills/synced" ] && echo no || echo yes)"

# Case 9b: a skills/synced that git tracks is not moved
s2r="$(new_copy s2)"; s2="$fx/s2"; mkdir -p "$(dirname "$s2/home/$claude_skills")"
ln -s "$s2r/skills" "$s2/home/$claude_skills"
mkdir -p "$s2r/skills/synced"; printf 'x\n' > "$s2r/skills/synced/tracked.md"; git -C "$s2r" add skills/synced/tracked.md
out="$(run_block "$fx/block.sh" "$s2" sh "$s2r")"
[ -f "$s2r/skills/synced/tracked.md" ] || fail_case "a tracked skills/synced was moved"
[ ! -e "$s2/home/$claude_skills/synced" ] || fail_case "a tracked skills/synced reached the Skill directory"
printf '%s\n' "$out" | grep -q '^NOTE .*git tracks files under it' || fail_case "the kept tracked skills/synced was not reported"

# Case 9c: a broken link at the Skill destination is replaced by the Skill directory
s3r="$(new_copy s3)"; s3="$fx/s3"; mkdir -p "$(dirname "$s3/home/$claude_skills")"
ln -s "$fx/gone-skills" "$s3/home/$claude_skills"
out="$(run_block "$fx/block.sh" "$s3" sh "$s3r")"; exit_code=$?
[ "$exit_code" -eq 0 ] || fail_case "the broken Skill link run exited $exit_code"
check_skill_dir "$s3" "$s3r" || :
printf '%s\n' "$out" | grep '^PASS' | grep -qF "it pointed at $fx/gone-skills)" || fail_case "the broken Skill link was replaced without its old target"

# Case 9d: an old link with a trailing slash, a link elsewhere, and a regular file are refused and kept
mkdir -p "$fx/elsewhere"
for kind in slash elsewhere file; do
  sr="$(new_copy "s4-$kind")"; sc="$fx/s4-$kind"; mkdir -p "$(dirname "$sc/home/$claude_skills")"
  case "$kind" in
    slash) ln -s "$sr/skills/" "$sc/home/$claude_skills"; want="$sr/skills/" ;;
    elsewhere) ln -s "$fx/elsewhere" "$sc/home/$claude_skills"; want="$fx/elsewhere" ;;
    file) printf 'keep\n' > "$sc/home/$claude_skills" ;;
  esac
  out="$(run_block "$fx/block.sh" "$sc" sh "$sr")"; exit_code=$?
  [ "$exit_code" -ne 0 ] || fail_case "the $kind Skill destination run exited 0"
  if [ "$kind" = file ]; then
    { [ ! -L "$sc/home/$claude_skills" ] && [ "$(cat "$sc/home/$claude_skills")" = keep ]; } || fail_case "the regular file at the Skill destination was changed"
  else
    [ "$(readlink "$sc/home/$claude_skills")" = "$want" ] || fail_case "the $kind link at the Skill destination was changed"
  fi
  [ ! -e "$sc/state/bootstrap/$(key_of "$sr").v5.done" ] || fail_case "the refused $kind run wrote a record"
  printf '%s\n' "$out" | grep '^FAIL' | grep -qF "$sc/home/$claude_skills " || fail_case "no FAIL line names the $kind Skill destination"
done

# Case 9e: a real directory keeps its foreign entries, and a broken link named like a Skill is repaired
s5r="$(new_copy s5)"; s5="$fx/s5"; sd5="$s5/home/$claude_skills"; first="$(first_skill "$s5r")"
mkdir -p "$sd5/synced/u1" "$sd5/mine"
printf 'mine\n' > "$sd5/mine/SKILL.md"; printf '{}\n' > "$sd5/synced/u1/manifest.json"
ln -s "$s5r/skills/$first/SKILL.md" "$sd5/deeper"
ln -s "$fx/elsewhere" "$sd5/.hidden"
ln -s "$fx/gone-skill" "$sd5/$first"
foreign_state() {
  ls -lAi "$1/synced" "$1/synced/u1" "$1/mine"
  for e in deeper .hidden; do printf '%s %s\n' "$e" "$(readlink "$1/$e")"; done
}
foreign_state "$sd5" > "$fx/s5.before"
out="$(run_block "$fx/block.sh" "$s5" sh "$s5r")"; exit_code=$?
[ "$exit_code" -eq 0 ] || { fail_case "the run over a real Skill directory exited $exit_code"; printf '%s\n' "$out" | grep '^FAIL'; }
check_skill_dir "$s5" "$s5r" || :
foreign_state "$sd5" > "$fx/s5.after"
cmp -s "$fx/s5.before" "$fx/s5.after" || fail_case "a foreign entry of the Skill directory was changed"
printf '%s\n' "$out" | grep -F "$sd5/$first " | grep -qF "$fx/gone-skill" \
  || fail_case "the broken Skill link was not repaired with its old target printed"

# Case 9f: a Skill added, without SKILL.md, or removed is seen by the first-run line, then linked or pruned
s6r="$(new_copy s6)"; s6="$fx/s6"
run_block "$fx/block.sh" "$s6" sh "$s6r" >/dev/null
[ "$(first_run_line "$s6" "$s6r")" = ready ] || fail_case "the copy is not ready after its first run"
mkdir -p "$s6r/skills/zz new"; printf '# new\n' > "$s6r/skills/zz new/SKILL.md"
[ "$(first_run_line "$s6" "$s6r")" = missing ] || fail_case "the first-run line did not see an added Skill"
run_block "$fx/block.sh" "$s6" sh "$s6r" >/dev/null
[ -L "$s6/home/$claude_skills/zz new" ] || fail_case "the added Skill with a space in its name was not linked"
check_skill_dir "$s6" "$s6r" || :
[ "$(first_run_line "$s6" "$s6r")" = ready ] || fail_case "the copy is not ready after the added Skill was linked"
rm -f "$s6r/skills/zz new/SKILL.md"
[ "$(first_run_line "$s6" "$s6r")" = missing ] || fail_case "the first-run line did not see a Skill without SKILL.md"
out="$(run_block "$fx/block.sh" "$s6" sh "$s6r")"
{ [ ! -e "$s6/home/$claude_skills/zz new" ] && [ ! -L "$s6/home/$claude_skills/zz new" ]; } \
  || fail_case "the link to a folder without SKILL.md was not pruned"
printf '%s\n' "$out" | grep -q '^NOTE  removed the Skill link' || fail_case "the pruned Skill link was not reported"
mkdir -p "$s6r/skills/zz-gone"; printf '# gone\n' > "$s6r/skills/zz-gone/SKILL.md"
run_block "$fx/block.sh" "$s6" sh "$s6r" >/dev/null
rm -rf "$s6r/skills/zz-gone"
[ "$(first_run_line "$s6" "$s6r")" = missing ] || fail_case "the first-run line did not see a removed Skill"
run_block "$fx/block.sh" "$s6" sh "$s6r" >/dev/null
{ [ ! -e "$s6/home/$claude_skills/zz-gone" ] && [ ! -L "$s6/home/$claude_skills/zz-gone" ]; } \
  || fail_case "the link to a removed Skill was not pruned"
[ "$(first_run_line "$s6" "$s6r")" = ready ] || fail_case "the copy is not ready after the prune"

# Case 9g: a skills/ folder with no Skill fails, writes no record, and creates no Skill directory
s7r="$(new_copy s7)"; s7="$fx/s7"
for sf in "$s7r"/skills/*/SKILL.md; do rm -f "$sf"; done
out="$(run_block "$fx/block.sh" "$s7" sh "$s7r")"; exit_code=$?
[ "$exit_code" -ne 0 ] || fail_case "a run with no Skill exited 0"
{ [ ! -e "$s7/home/$claude_skills" ] && [ ! -L "$s7/home/$claude_skills" ]; } || fail_case "a run with no Skill created the Skill destination"
[ ! -e "$s7/state/bootstrap/$(key_of "$s7r").v5.done" ] || fail_case "a run with no Skill wrote a record"
printf '%s\n' "$out" | grep -q '^FAIL  no Skill' || fail_case "a run with no Skill did not name the cause"

# Case 9h: a write of the Claude app into the Skill directory leaves the repository unchanged
s8r="$(new_copy s8)"; s8="$fx/s8"
run_block "$fx/block.sh" "$s8" sh "$s8r" >/dev/null
s8_before="$(repository_state "$s8r")"
app_write "$s8"
[ "$(repository_state "$s8r")" = "$s8_before" ] || fail_case "a write into the Skill directory changed the repository"

# Case 9i: the first-run line under bash and an interactive zsh with aliases, a chpwd hook, and nomatch
[ "$(first_run_line "$c1" "$top" bash)" = ready ] || fail_case "the first-run line under bash did not print ready"
if command -v zsh >/dev/null 2>&1; then
  zd="$fx/zdot"; mkdir -p "$zd"
  cat > "$zd/.zshrc" <<'RC'
alias awk='echo Y' cksum='echo Z' sed='echo W' ls='echo L' printf='echo P' echo=false
chpwd() { echo HOOK; }
setopt nomatch
RC
  for zcase in "$c1" "$fx/never"; do
    want=ready; [ "$zcase" = "$fx/never" ] && want=missing
    got="$(cd "$top" && HOME="$zcase/home" AI_ENGINEERING_STATE_HOME="$zcase/state" ZDOTDIR="$zd" SHELL_SESSIONS_DISABLE=1 \
      zsh -i -c "$(cat "$fx/first-run.sh")" 2>/dev/null)"
    [ "$got" = "$want" ] || fail_case "the first-run line in an interactive zsh printed '$got', expected $want"
  done
  zs="$fx/zdot-sh"; mkdir -p "$zs"; printf '%s\n' "alias sh=false" > "$zs/.zshrc"
  got="$(cd "$top" && HOME="$c1/home" AI_ENGINEERING_STATE_HOME="$c1/state" ZDOTDIR="$zs" SHELL_SESSIONS_DISABLE=1 \
    zsh -i -c "$(cat "$fx/first-run.sh")" 2>/dev/null)"
  [ "$got" = missing ] || fail_case "the first-run line with sh replaced printed '$got', expected missing"
else
  echo "NOT VERIFIED V3.29: zsh is not available, the interactive first-run line was not executed"
fi

# Case 9j: a user folder with the name of a repository Skill is kept, fails, and writes no record
s9r="$(new_copy s9)"; s9="$fx/s9"; first="$(first_skill "$s9r")"
mkdir -p "$s9/home/$claude_skills/$first"; printf 'mine\n' > "$s9/home/$claude_skills/$first/keep"
out="$(run_block "$fx/block.sh" "$s9" sh "$s9r")"; exit_code=$?
[ "$exit_code" -ne 0 ] || fail_case "a user folder named like a Skill did not fail the run"
{ [ ! -L "$s9/home/$claude_skills/$first" ] && [ "$(cat "$s9/home/$claude_skills/$first/keep" 2>/dev/null)" = mine ]; } \
  || fail_case "the user folder named like a Skill was changed"
[ ! -e "$s9/state/bootstrap/$(key_of "$s9r").v5.done" ] || fail_case "a run with a user folder named like a Skill wrote a record"
printf '%s\n' "$out" | grep '^FAIL' | grep -qF "$s9/home/$claude_skills/$first " || fail_case "no FAIL line names the user folder named like a Skill"

# Case 9k: a canonical agent that the class gate rejects publishes no catalog and writes no record
s10r="$(new_copy s10)"; s10="$fx/s10"
sed 's/^  - grep$/  - grep\
  - edit/' "$s10r/agents/verifier.md" > "$fx/verifier.edit" && mv "$fx/verifier.edit" "$s10r/agents/verifier.md"
grep -qx '  - edit' "$s10r/agents/verifier.md" || fail_case "the class-gate mutation of case 9k was not applied"
out="$(run_block "$fx/block.sh" "$s10" sh "$s10r")"; exit_code=$?
[ "$exit_code" -ne 0 ] || fail_case "a run with a rejected agent exited 0"
printf '%s\n' "$out" | grep '^FAIL' | grep -q 'class gate rejected verifier' || fail_case "no FAIL line names the agent the class gate rejected"
printf '%s\n' "$out" | grep '^FAIL' | grep -q 'no catalog was published' || fail_case "no FAIL line says that no catalog was published"
! printf '%s\n' "$out" | grep -q 'catalog published with' || fail_case "a run with a rejected agent published a partial catalog"
[ ! -e "$s10/state/bootstrap/$(key_of "$s10r").v5.done" ] || fail_case "a run with a rejected agent wrote a record"

# Case 10: the projections of case 1 load Skills on demand in the three clients
ondemand_defects "$c1/state/projections" "$top" > "$fx/ondemand"
grep -v '^CHECKED ' "$fx/ondemand" | while IFS= read -r defect; do echo "FAIL V3.29: on-demand projection: $defect"; done
[ -z "$(grep -v '^CHECKED ' "$fx/ondemand")" ] || failures=1
od_checked=$(sed -n 's/^CHECKED //p' "$fx/ondemand")
[ "${od_checked:-0}" -gt 0 ] || fail_case "no agent with an allowlist was checked, so the on-demand case proves nothing"
printf 'V3.29 probe: on-demand agents with an allowlist=%s defects=%s\n' "${od_checked:-0}" "$(grep -vc '^CHECKED ' "$fx/ondemand")"

# Case 11: the Skill read rule probe never writes the Claude settings file, prints its
# PASS when the literal rule is inside the allow array, and the NOTE otherwise
for kcase in multiline single deny-only allow-then-deny prefix; do
  case "$kcase" in multiline|single) want=pass ;; *) want=note ;; esac
  out="$(settings_run "$kcase" "$(settings_body "$kcase")")"; exit_code=$?
  [ "$exit_code" -eq 0 ] || fail_case "the $kcase settings run exited $exit_code"
  cmp -s "$fx/k-$kcase.orig" "$fx/k-$kcase/home/$claude_dir/settings.json" || fail_case "the $kcase settings file was changed"
  if [ "$want" = pass ]; then
    printf '%s\n' "$out" | grep -qF "$rule_pass" || fail_case "the rule in the $kcase settings file was not found"
    ! printf '%s\n' "$out" | grep -q '^NOTE  claude-skill-read' || fail_case "the $kcase settings file printed the NOTE"
  else
    printf '%s\n' "$out" | grep -qxF "$rule_note" || fail_case "the $kcase settings file did not print the NOTE"
    ! printf '%s\n' "$out" | grep -qF "$rule_pass" || fail_case "the $kcase settings file printed the PASS"
  fi
  printf 'V3.29 probe: settings %s=%s\n' "$kcase" "$(printf '%s\n' "$out" | grep -c 'claude-skill-read')"
done

[ "$(repository_state "$top")" = "$repository_before" ] || fail_case "the repository changed while the block ran"

# Mutation controls: each one breaks one behavior of the block and must be detected.
detected=0
controls=0
# $1 = name; $2 = sed program; sets mutant to the mutated block, or fails the control
mutate() {
  controls=$((controls + 1)); mutant="$fx/mutant-$1.sh"
  sed "$2" "$fx/block.sh" > "$mutant"
  ! cmp -s "$fx/block.sh" "$mutant" || { fail_case "control $1 could not change the block"; return 1; }
}
caught() { detected=$((detected + 1)); }
missed() { fail_case "control $1 was not detected, so its case proves nothing"; }

if mutate no-prune 's/rm -f "\$old" && note "removed superseded/true \&\& note "removed superseded/'; then
  seed_records "$fx/m-prune"; run_block "$mutant" "$fx/m-prune" >/dev/null
  if [ -e "$fx/m-prune/state/bootstrap/$key.v2.done" ]; then caught; else missed no-prune; fi
fi
controls=$((controls + 1))
grep -vF "\$HOME/$claude_commands\"" "$fx/block.sh" > "$fx/mutant-no-commands.sh"
run_block "$fx/mutant-no-commands.sh" "$fx/m-commands" >/dev/null
if [ -d "$fx/m-commands/home/$claude_skills" ] && [ ! -e "$fx/m-commands/home/$claude_commands" ]; then caught; else missed no-commands; fi
if command -v zsh >/dev/null 2>&1; then
  if mutate no-zsh-guard '/emulate sh/d'; then
    if run_block "$mutant" "$fx/m-zsh" zsh >/dev/null; then missed no-zsh-guard; else caught; fi
  fi
else
  echo "NOT VERIFIED V3.29: zsh is not available, the zsh guard control was not executed"
fi
if mutate ledger-rewrite 's/if \[ ! -f "\$index" \]; then/if true; then/'; then
  run_block "$fx/block.sh" "$fx/m-ledger" >/dev/null; seed_ledger_row "$fx/m-ledger"
  run_block "$mutant" "$fx/m-ledger" >/dev/null
  if grep -q '^L-probe' "$fx/m-ledger/state/learnings/index.tsv"; then missed ledger-rewrite; else caught; fi
fi
if mutate remove-directory 's/fail "\$dest exists and is not a link; it was not changed"/rm -rf "$dest"/'; then
  directory_run "$mutant" "$fx/m-directory" >/dev/null
  if directory_kept "$fx/m-directory/home/$claude_agents"; then missed remove-directory; else caught; fi
fi
if mutate keep-record 's/if \[ -f "\$record" \] && rm -f "\$record"; then/if false; then/'; then
  failed_run_over_ready "$mutant" "$fx/m-record"
  if [ -e "$fx/m-record/state/bootstrap/$key.v5.done" ]; then caught; else missed keep-record; fi
fi
if mutate prune-on-failure 's/^    if \[ "\$failures" -eq 0 \]; then$/    if true; then/'; then
  failed_run_over_ready "$mutant" "$fx/m-failure"
  if [ -e "$fx/m-failure/state/bootstrap/$key.v2.done" ]; then missed prune-on-failure; else caught; fi
fi
if mutate no-relink-repair 's/if \[ ! -e "\$dest" \] || \[ "\$known" = yes \]; then/if [ "$known" = yes ]; then/'; then
  repair_run "$mutant" "$fx/m-repair" >/dev/null
  if [ "$(readlink "$fx/m-repair/home/$codex_agents")" = "$fx/gone-agents" ]; then caught; else missed no-relink-repair; fi
fi
if mutate no-projection-guard 's/if \[ ! -d "\$target" \]; then/if false; then/'; then
  unpublished_run "$mutant" "$fx/m-unpublished" >/dev/null
  if [ -e "$fx/m-unpublished/home/$claude_agents" ]; then missed no-projection-guard; else caught; fi
fi
if mutate prune-migrated '/\.agents\.migrated\.\*) continue/d'; then
  migrated_run "$mutant" "$fx/m-migrated" >/dev/null
  if [ -L "$fx/m-migrated/state/projections/claude/agents" ] && ! migrated_kept "$fx/m-migrated"; then caught; else missed prune-migrated; fi
fi
controls=$((controls + 1))
if git clone -q "$top" "$fx/clone" 2>/dev/null; then
  printf 'seed\n' > "$fx/clone/untracked-probe"
  clone_before="$(repository_state "$fx/clone")"
  awk '{ print } /pass "repository root \$root"/ { print "    printf x >> \"$root/untracked-probe\"" }' \
    "$fx/block.sh" > "$fx/mutant-writes.sh"
  run_block "$fx/mutant-writes.sh" "$fx/m-writes" sh "$fx/clone" >/dev/null
  if [ "$(repository_state "$fx/clone")" != "$clone_before" ]; then caught; else missed writes-repository; fi
  controls=$((controls + 1))
  printf 'ignored-*\n' >> "$fx/clone/.git/info/exclude"
  printf 'seed\n' > "$fx/clone/ignored-probé"
  clone_before="$(repository_state "$fx/clone")"
  awk '{ print } /pass "repository root \$root"/ { print "    printf x >> \"$root/ignored-probé\"" }' \
    "$fx/block.sh" > "$fx/mutant-writes-ignored.sh"
  run_block "$fx/mutant-writes-ignored.sh" "$fx/m-writes-ignored" sh "$fx/clone" >/dev/null
  if [ "$(repository_state "$fx/clone")" != "$clone_before" ]; then caught; else missed writes-ignored; fi
else
  echo "NOT VERIFIED V3.29: the repository could not be cloned, the repository-write control was not executed"
  controls=$((controls - 1))
fi
# Controls of the Skill destination. Each one runs in its own copy of the pristine clone.
if mutate whole-skill-link 's/^    link_skills "/    link_one "/'; then
  mr="$(new_copy m-whole)"; run_block "$mutant" "$fx/m-whole" sh "$mr" >/dev/null
  m_before="$(repository_state "$mr")"; app_write "$fx/m-whole"
  if [ "$(repository_state "$mr")" != "$m_before" ]; then caught; else missed whole-skill-link; fi
fi
if mutate no-skill-prune 's/if rm -f "\$sk_e"; then/if true; then/'; then
  mr="$(new_copy m-prune-skill)"; mkdir -p "$mr/skills/zz-gone"; printf '# gone\n' > "$mr/skills/zz-gone/SKILL.md"
  run_block "$mutant" "$fx/m-prune-skill" sh "$mr" >/dev/null; rm -rf "$mr/skills/zz-gone"
  run_block "$mutant" "$fx/m-prune-skill" sh "$mr" >/dev/null
  if [ -L "$fx/m-prune-skill/home/$claude_skills/zz-gone" ]; then caught; else missed no-skill-prune; fi
fi
if mutate no-skill-migration 's/if \[ "\$sk_cur" = "\$sk_src" \] || \[ ! -e "\$sk_dest" \]; then/if false; then/'; then
  mr="$(new_copy m-migrate)"; mkdir -p "$(dirname "$fx/m-migrate/home/$claude_skills")"
  ln -s "$mr/skills" "$fx/m-migrate/home/$claude_skills"
  run_block "$mutant" "$fx/m-migrate" sh "$mr" >/dev/null
  if [ -L "$fx/m-migrate/home/$claude_skills" ]; then caught; else missed no-skill-migration; fi
fi
if mutate delete-foreign 's/\[ -L "\$sk_e" \] || continue/[ -L "$sk_e" ] || { rm -rf "$sk_e"; continue; }/'; then
  mr="$(new_copy m-foreign)"; app_write "$fx/m-foreign"
  run_block "$mutant" "$fx/m-foreign" sh "$mr" >/dev/null
  if [ -f "$fx/m-foreign/home/$claude_skills/synced/u1/manifest.json" ]; then missed delete-foreign; else caught; fi
fi
if mutate untied-migration 's/^      pass "\$sk_n Skill links checked in \$sk_dest"/      migrate_synced "$root" "$sk_src" "$sk_dest"; &/'; then
  mr="$(new_copy m-untied)"; mkdir -p "$mr/skills/synced/u1"; printf '{}\n' > "$mr/skills/synced/u1/manifest.json"
  run_block "$mutant" "$fx/m-untied" sh "$mr" >/dev/null
  if [ -e "$mr/skills/synced" ]; then missed untied-migration; else caught; fi
fi
if mutate no-tracked-check 's/elif \[ -n "\$ms_tracked" \]; then/elif false; then/'; then
  mr="$(new_copy m-tracked)"; mkdir -p "$(dirname "$fx/m-tracked/home/$claude_skills")"
  ln -s "$mr/skills" "$fx/m-tracked/home/$claude_skills"
  mkdir -p "$mr/skills/synced"; printf 'x\n' > "$mr/skills/synced/tracked.md"; git -C "$mr" add skills/synced/tracked.md
  run_block "$mutant" "$fx/m-tracked" sh "$mr" >/dev/null
  if [ -f "$mr/skills/synced/tracked.md" ]; then missed no-tracked-check; else caught; fi
fi
if mutate no-fingerprint 's/ "\$fingerprint" > "\$record"/ > "$record"/'; then
  run_block "$mutant" "$fx/m-fingerprint" >/dev/null
  if [ "$(first_run_line "$fx/m-fingerprint")" = missing ]; then caught; else missed no-fingerprint; fi
fi
# Controls of the on-demand projection: the block re-emits the skills key, or drops the
# Claude, Codex, or OpenCode sentence; each is detected by a failed run or by Case 10.
for oc_name in claude-skills-key claude-sentence codex-sentence opencode-sentence; do
  case "$oc_name" in
    claude-skills-key) oc_sed="s/^'\\*) printf '%s\\\\n' '  - Write' ;; esac$/&; printf '%s\\\\n' 'skills:' '  - x'/" ;;
    claude-sentence) oc_sed="s/^        claude) printf ' Skills load on demand:/        claude) return 0; printf ' Skills load on demand:/" ;;
    codex-sentence) oc_sed='s/^        _on=\$(ondemand_note codex)$/        _on=/' ;;
    opencode-sentence) oc_sed='s/ "\$(ondemand_note opencode)"$/ ""/' ;;
  esac
  if mutate "$oc_name" "$oc_sed"; then
    run_block "$mutant" "$fx/m-$oc_name" >/dev/null; exit_code=$?
    if [ "$exit_code" -ne 0 ] || ondemand_defects "$fx/m-$oc_name/state/projections" "$top" | grep -qv '^CHECKED '; then
      caught
    else
      missed "$oc_name"
    fi
  fi
done
# Controls of the class projection: a non-reader on Codex, a shell for a state-writer on
# OpenCode, a web allow the definition does not list, and a Claude writer without Edit are
# each detected by a failed run (the catalog gate, the OpenCode gate, or the self-test).
for cp_name in codex-class-skip opencode-shell web-all claude-no-edit; do
  case "$cp_name" in
    codex-class-skip) cp_sed='s/^      case "\${PC_CLASS:-reader}" in reader) ;; \*) return 4 ;; esac$/      :/' ;;
    opencode-shell) cp_sed="s/^          printf '%s\\\\n' '  - action: edit'\$/          printf '%s\\\\n' '  - action: shell'; printf '%s\\\\n' '    resource: \"*\"'; printf '%s\\\\n' '    effect: allow'; &/" ;;
    web-all) cp_sed='s/^          printf .%s\\n. "\$PC_TOOLS" | grep -qx "\$a" || continue$/          :/' ;;
    claude-no-edit) cp_sed="s/^\\(.*\\)'\\*) printf '%s\\\\n' '  - Edit' ;; esac\$/\\1'*) : ;; esac/" ;;
  esac
  if mutate "$cp_name" "$cp_sed"; then
    run_block "$mutant" "$fx/m-$cp_name" >/dev/null; exit_code=$?
    if [ "$exit_code" -ne 0 ]; then caught; else missed "$cp_name"; fi
  fi
done
# The same defects in a copy of the projections of case 1 are reported by Case 10 alone.
for oc_name in key claude codex opencode rule; do
  # Each agents destination of the state is a link to a versioned catalog, so the copy
  # takes the files into real directories and a mutation never writes through the link.
  controls=$((controls + 1)); oc_p="$fx/p-$oc_name"
  for oc_c in claude opencode codex; do
    mkdir -p "$oc_p/$oc_c/agents" && cp "$c1/state/projections/$oc_c/agents/"* "$oc_p/$oc_c/agents/"
  done
  case "$oc_name" in
    key) awk '{print} /^name: /&&!d{print "skills:"; print "  - x"; d=1}' "$c1/state/projections/claude/agents/explore.md" > "$oc_p/claude/agents/explore.md" ;;
    claude) sed 's/ Skills load on demand:.*$//' "$c1/state/projections/claude/agents/explore.md" > "$oc_p/claude/agents/explore.md" ;;
    codex) grep -v '^Skills load on demand:' "$c1/state/projections/codex/agents/explore.toml" > "$oc_p/codex/agents/explore.toml" ;;
    opencode) sed 's/ Skills load on demand:.*$//' "$c1/state/projections/opencode/agents/explore.md" > "$oc_p/opencode/agents/explore.md" ;;
    rule) sed 's#Read(/#Read(#' "$c1/state/projections/claude/agents/explore.md" > "$oc_p/claude/agents/explore.md" ;;
  esac
  if cmp -s "$c1/state/projections/claude/agents/explore.md" "$oc_p/claude/agents/explore.md" \
    && cmp -s "$c1/state/projections/codex/agents/explore.toml" "$oc_p/codex/agents/explore.toml" \
    && cmp -s "$c1/state/projections/opencode/agents/explore.md" "$oc_p/opencode/agents/explore.md"; then
    fail_case "control projection-$oc_name could not change the projections"
  elif ondemand_defects "$oc_p" "$top" | grep -qv '^CHECKED '; then caught; else missed "projection-$oc_name"; fi
done
# Controls of the settings probe: a write to the settings file, a suppressed NOTE, a probe
# that always matches, and a probe that reads past the allow array must be detected.
if mutate writes-settings 's|^    cs="\$HOME/\.claude/settings\.json"$|&; printf x >> "$cs"|'; then
  settings_run m-writes "$(settings_body single)" "$mutant" >/dev/null
  if cmp -s "$fx/k-m-writes.orig" "$fx/k-m-writes/home/$claude_dir/settings.json"; then missed writes-settings; else caught; fi
fi
if mutate suppress-note 's/note "claude-skill-read:/pass "claude-skill-read:/'; then
  if settings_run m-suppress "$(settings_body deny-only)" "$mutant" | grep -qxF "$rule_note"; then missed suppress-note; else caught; fi
fi
if mutate probe-always-match 's/exit index(u, r) ? 0 : 1/exit 0/'; then
  if settings_run m-always "$(settings_body allow-then-deny)" "$mutant" | grep -qxF "$rule_note"; then missed probe-always-match; else caught; fi
fi
if mutate probe-past-allow 's/if (j) u = substr(u, 1, j)/j = j/'; then
  if settings_run m-past "$(settings_body allow-then-deny)" "$mutant" | grep -qxF "$rule_note"; then missed probe-past-allow; else caught; fi
fi
printf 'V3.29 probe: controls detected=%s of %s\n' "$detected" "$controls"

[ "$failures" -eq 0 ] && echo "V3.29 PASS" || echo "V3.29 FAIL"
[ "$failures" -eq 0 ]
```

- V3.30 the project creation rule (M-17) says in `AGENTS.md`, the rule registry,
  the project initialization and task-to-code workflows, and the `create-project`
  command that the signal is that command typed by the user. The control is a copy
  of those surfaces with the wording changed, which must be reported for every
  checked wording.

```sh
if [ -n "${ZSH_VERSION:-}" ]; then emulate sh; fi
root="$(cd "${1:-.}" && pwd)"
failures=0

for cmd in tr grep sed mktemp mkdir dirname; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.30: $cmd is not available, no surface was read"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v330.XXXXXX") || { echo "NOT VERIFIED V3.30: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT

cat > "$fx/surfaces" <<'RULES'
AGENTS.md|`create-project` command, typed by the user. An invocation that the agent starts on its own, or a "yes" reply, is not that command.
references/mandatory-rules.md|command, typed by the user; an agent-started invocation or a "yes" reply is not that command
workflows/project-initialization.md|The user typed the `create-project` command
workflows/task-to-code.md|The command typed by the user is the explicit signal
commands/create-project.md|`/create-project`, typed by the user, is the explicit signal
commands/create-project.md|A "yes" reply does not replace the typed command.
RULES

# $1 = repository root
typed_rule_check() {
  while IFS='|' read -r surface wording; do
    tr '\n' ' ' < "$1/$surface" 2>/dev/null | tr -s ' ' | grep -qF -- "$wording" ||
      echo "FAIL M-17: $surface does not state that the signal is the command typed by the user: $wording"
  done < "$fx/surfaces"
}

real="$(typed_rule_check "$root")"
[ -z "$real" ] || { printf '%s\n' "$real"; failures=1; }

while IFS='|' read -r surface wording; do
  mkdir -p "$fx/mutant/$(dirname "$surface")"
  sed 's/typed/invoked/g; s/not that command/that command/g; s/does not replace/replaces/g' \
    "$root/$surface" > "$fx/mutant/$surface"
done < "$fx/surfaces"
control="$(typed_rule_check "$fx/mutant")"
total=$(grep -c '|' "$fx/surfaces")
reported=$(printf '%s\n' "$control" | grep -c '^FAIL M-17')
[ "$reported" -eq "$total" ] \
  || { echo "FAIL V3.30: the changed wording was reported $reported times, expected $total"; failures=1; }

printf 'V3.30 probe: wordings checked=%s changed copies reported=%s\n' "$total" "$reported"
[ "$failures" -eq 0 ] && echo "V3.30 PASS" || echo "V3.30 FAIL"
[ "$failures" -eq 0 ]
```

- V3.31 the functions and the topic search of `workflows/project-brain.md`, run in
  temporary projects. AC1 covers every kind of project, AC2 git, AC3 which Brain a
  file uses, AC4 unsafe inputs, AC5 the 10-second limit under controlled time, AC6
  results, cleanup, races, secrets, and the other shells, AC7 the text of the rule,
  its surfaces, and the workflow, and AC9 continuity. Each control is a broken copy
  that its check must report. What agents do, a full disk, Linux, and Git Bash are
  NOT VERIFIED (R-213).

```sh
if [ -n "${ZSH_VERSION:-}" ]; then emulate sh; fi
repo_root="$(cd -P "${1:-.}" && env pwd -P)"
failures=0

for tool in git perl awk grep sed find sort head od date tr cut env ls mktemp mkfifo cksum cp chmod sh; do
  command -v "$tool" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.31: $tool is not available, no case was run"; exit 2; }
done

fx=$(mktemp -d "${TMPDIR:-/tmp}/v331.XXXXXX") || { echo "NOT VERIFIED V3.31: mktemp failed"; exit 2; }
trap 'chmod -R u+rwx "$fx"; rm -rf "$fx"' EXIT
trap 'exit 130' HUP INT TERM
fx=$(cd -P "$fx" && env pwd -P)
# The cases run with the git defaults and no user configuration.
HOME="$fx/home"; XDG_CONFIG_HOME="$fx/home"; GIT_CONFIG_NOSYSTEM=1; GIT_CONFIG_GLOBAL=/dev/null; GIT_TIMEOUT_SECONDS=600
export HOME XDG_CONFIG_HOME GIT_CONFIG_NOSYSTEM GIT_CONFIG_GLOBAL GIT_TIMEOUT_SECONDS
mkdir "$HOME"
b=.ai-engineering-brain
brain_doc="$repo_root/workflows/project-brain.md"

awk '/^## Functions$/{s=1;next} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' "$brain_doc" > "$fx/functions"
awk '/^## Topic search$/{s=1;next} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' "$brain_doc" > "$fx/search"
# The call that agents run, as the workflow has it.
{ echo 'ai_engineering=$1; root=$2; file=$3'
  awk '/^## Run the functions$/{s=1;next} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' "$brain_doc"; } > "$fx/agent-call"
{ [ -s "$fx/functions" ] && [ -s "$fx/search" ] && grep -q brain_status "$fx/agent-call"; } || { echo "FAIL V3.31: the functions, the topic search, or the agent call is missing"; exit 1; }
code_file="$fx/functions"

# The runner: $1 = functions file; the rest is the call.
printf '%s\n' 'RUNNER=$$; export RUNNER' 'eval "$(cat "$1")"; shift; "$@"' > "$fx/runner"

fail_case() { echo "FAIL V3.31: $group: $*"; failures=$((failures + 1)); }
# $1 = case; $2 = expected; $3 = actual
is() { [ "$2" = "$3" ] || fail_case "$1: expected <$2>, got <$3>"; }
# Runs a call and prints its output and exit status on one line.
coded() { output=$("$@"); printf '%s %s\n' "$output" "$?"; }
# $1 = script; the rest are its arguments. Runs it in the shell of the case.
run_script() {
  case ${shell:-sh} in
    zsh-eval) zsh -c 'eval "$(cat "$0")"' "$@" ;;
    *) "${shell:-sh}" "$@" ;;
  esac
}
call() { run_script "$fx/runner" "$code_file" "$@"; }
# $1 = project root; $2 = file. Prints the state line without the fix of a BLOCKED state.
state() { call brain_status "$repo_root" "$1" "$2" | sed -n '1{s/^\(BLOCKED [a-z]*\) .*/\1/;p;}'; }
heads() { call brain_status "$repo_root" "$1" "$1/file" | sed -n '2,$p' | tr '\n' ' '; }
create() { call brain_create "$repo_root" "$@"; }
# $1 = previous line value; $2 = text of goal. Prints a note.
note_text() { printf 'previous: %s\ngoal: %s\ndecisions:\ndone:\npending:\nnext: go\nend\n' "$1" "${2:-work}"; }
# $1 = project, also its root; $2 = previous; $3 = goal. Prints the result.
save() { note_text "$2" "${3:-work}" | call brain_note "$repo_root" "$1" "$1"; }
# $1 = notes folder; $2 = name without .txt; $3 = previous; $4 = goal. Writes a note by hand.
plant() { note_text "$3" "${4:-work}" > "$1/$2.txt"; }
new_repo() {
  mkdir -p "$1" && git -C "$1" init -q && git -C "$1" config user.name t && git -C "$1" config user.email t@example.invalid
}
commit_all() { git -C "$1" add -A && git -C "$1" commit -q --allow-empty -m x; }
# $1 = repository. Prints what git shows from any Brain.
git_shows() { { git -C "$1" status --porcelain; git -C "$1" add -A -n; } | grep -F "$b"; }

# AC1: every kind of project goes from NONE to READY.
ac1() {
  for kind in code text data empty no-git no-commits nested; do
    p="$work/$kind"; r="$p"; word=git
    case $kind in no-git) mkdir -p "$p"; word=unverified ;; *) new_repo "$p" ;; esac
    case $kind in
      code) echo 'int main;' > "$p/main.c" ;;
      text) echo text > "$p/book.txt" ;;
      data) echo '1,2' > "$p/data.csv" ;;
      nested) mkdir -p "$p/apps/web"; echo x > "$p/apps/web/a"; p="$p/apps/web" ;;
    esac
    case $kind in no-git | no-commits) ;; *) commit_all "$r" ;; esac
    is "$kind before" NONE "$(state "$r" "$p/new/file")"
    is "$kind create" "CREATED $p/$b" "$(create "$r" "$p" unverified)"
    is "$kind after" "READY $p/$b $word" "$(state "$r" "$p/new/file")"
  done
  git -C "$work/code" -c protocol.file.allow=always submodule --quiet add "$work/text" sub 2>/dev/null
  git -C "$work/code" worktree add "$work/tree" >/dev/null 2>&1
  for p in "$work/code/sub" "$work/tree"; do
    is "$p before" NONE "$(state "$p" "$p/file")"
    is "$p create" "CREATED $p/$b" "$(create "$p" "$p")"
    is "$p after" "READY $p/$b git" "$(state "$p" "$p/file")"
  done
  is "kinds named in the functions" '' "$(grep -niE 'package\.json|pom\.xml|node|python|java|react|frontend|backend|mobile' "$code_file")"
}

# AC2: git never shows a Brain, and what would show it is BLOCKED.
ac2() {
  p="$work/main"; new_repo "$p"; echo x > "$p/a"; printf '!%s/\n!%s/**\n' "$b" "$b" > "$p/.gitignore"; commit_all "$p"
  create "$p" "$p" >/dev/null
  case $(save "$p" none) in 'SAVED '*) ;; *) fail_case 'a note in a new Brain is not saved' ;; esac
  is 'git shows nothing, with a root negation' '' "$(git_shows "$p")"
  kept=$(heads "$p")
  git -C "$p" checkout -q -b other
  is 'after a branch change' "READY $p/$b git $kept" "$(state "$p" "$p/a") $(heads "$p")"
  for ignore in '' '*.txt\n' '*\n\n' '*'; do
    printf "$ignore" > "$p/$b/.gitignore"
    is "wrong ignore <$ignore>" 'BLOCKED ignore' "$(state "$p" "$p/a")"
  done
  rm "$p/$b/.gitignore"
  is 'missing ignore' 'BLOCKED ignore' "$(state "$p" "$p/a")"
  printf '*\r\n' > "$p/$b/.gitignore"
  is 'ignore with CRLF, and git shows nothing' "READY $p/$b git" "$(state "$p" "$p/a")$(git_shows "$p")"
  printf '*\n' > "$p/$b/.gitignore"
  new_repo "$p/$b/notes/inner"
  is 'a repository inside' 'BLOCKED repo' "$(state "$p" "$p/a")"
  rm -rf "$p/$b/notes/inner"
  # Tracked, untracked on one branch, and switched to a branch that still tracks it, and back.
  git -C "$p" add -f "$b" && git -C "$p" commit -q -m tracked
  is 'tracked' 'BLOCKED tracked' "$(state "$p" "$p/a")"
  git -C "$p" checkout -q -b clean && git -C "$p" rm -r -q --cached -- "$b" && git -C "$p" commit -q -m untracked
  is 'untracked again' "READY $p/$b git" "$(state "$p" "$p/a")"
  case $(save "$p" "$(heads "$p" | sed 's/^HEAD //;s/ $//')") in 'SAVED '*) ;; *) fail_case 'no second note' ;; esac
  kept=$(heads "$p"); cp -R "$p/$b" "$work/copy"
  git -C "$p" checkout -q other && git -C "$p" checkout -q clean
  is 'after the round trip' 'BLOCKED ignore' "$(state "$p" "$p/a")"
  case $(git_shows "$p") in *"$b"*) ;; *) fail_case 'the round trip does not expose the newer note' ;; esac
  printf '*\n' > "$p/$b/.gitignore"
  is 'restored line hides the notes' '' "$(git_shows "$p")"
  cp -R "$work/copy/." "$p/$b/"
  is 'restored copy' "READY $p/$b git $kept" "$(state "$p" "$p/a") $(heads "$p")"
  # Tracked files that were deleted from the disk, and the fix.
  git -C "$p" checkout -q -f other && rm -rf "${p:?}/$b"
  is 'deleted but tracked' 'REFUSED tracked' "$(create "$p" "$p")"
  [ ! -e "$p/$b" ] || fail_case 'REFUSED tracked left files'
  git -C "$p" rm -r -q --cached -- "$b"
  is 'create after git rm --cached' "CREATED $p/$b" "$(create "$p" "$p")"
  # git shows the inner .gitignore while the Brain is created: nothing is left.
  p="$work/fails"; new_repo "$p"; mkdir "$work/bin"
  printf '#!/bin/sh\ncase "$*" in *--others*) echo shown; exit 0 ;; esac\nPATH="$REAL_PATH" exec git "$@"\n' > "$work/bin/git"
  chmod +x "$work/bin/git"
  is 'git check during creation' 'FAILED git 3' "$(
    REAL_PATH=$PATH; PATH="$work/bin:$PATH"; export REAL_PATH PATH; coded create "$p" "$p")"
  [ ! -e "$p/$b" ] || fail_case 'the failed git check left files'
  # Tracked with another spelling, of the Brain or of a folder above it. It is the same folder only if the disk says so.
  for old in app/.AI-Engineering-Brain "App/$b"; do
    p="$work/spelling$(ls "$work" | grep -c spelling)"; new_repo "$p"; mkdir -p "$p/$old"; echo x > "$p/$old/brain.txt"
    git -C "$p" add -f . && git -C "$p" commit -q -m x && rm -rf "$p/${old%/*}" && mkdir "$p/app"
    created="CREATED $p/app/$b"; after="READY $p/app/$b git"
    if [ -e "$work/MAIN" ]; then created='REFUSED tracked'; after='BLOCKED tracked'; fi
    is "create, tracked as $old" "$created" "$(create "$p" "$p/app")"
    [ -e "$p/app/$b" ] || cp -R "$work/copy" "$p/app/$b"
    is "state, tracked as $old" "$after" "$(state "$p" "$p/app/file")"
  done
  if [ -e "$work/MAIN" ]; then
    mv "$p/app/$b" "$p/app/moved"; mv "$p/app/moved" "$p/app/.AI-Engineering-Brain"
    is 'another spelling on the disk' 'BLOCKED entry' "$(state "$p" "$p/app/file")"
    echo 'NOT VERIFIED V3.31: a disk that does not ignore case'
  else
    echo 'NOT VERIFIED V3.31: a disk that ignores case'
  fi
}

# AC3: each file uses the right Brain.
ac3() {
  p="$work/app"; new_repo "$p"; mkdir -p "$p/apps/web" "$p/apps/api"; echo x > "$p/a"; commit_all "$p"
  create "$p" "$p" >/dev/null
  is 'shared by a project inside' "READY $p/$b git" "$(state "$p" "$p/apps/web/new/file")"
  create "$p" "$p/apps/web" >/dev/null
  is 'its own' "READY $p/apps/web/$b git" "$(state "$p" "$p/apps/web/new/file")"
  is 'a sibling' "READY $p/$b git" "$(state "$p" "$p/apps/api/file")"
  if [ -d "$p/APPS" ]; then is 'another spelling' "READY $p/apps/web/$b git" "$(state "$work/APP" "$p/APPS/Web/file")"; fi
  git -C "$p" worktree add "$work/tree" >/dev/null 2>&1
  git clone -q "$p" "$work/clone"
  new_repo "$p/inner"
  for other in "$work/tree" "$work/clone" "$p/inner"; do is "$other" NONE "$(state "$other" "$other/file")"; done
  is 'the outer root for an inner repository' 'BLOCKED root' "$(state "$p" "$p/inner/file")"
  echo broken > "$p/apps/web/$b/brain.txt"
  is 'a broken Brain does not fall back' 'BLOCKED incomplete' "$(state "$p" "$p/apps/web/file")"
  mkdir "$p/apps/web/deep"
  before=$(find "$p/apps/web/$b" -type f -exec cksum {} + | sort)
  is 'create under a broken one' "CREATED $p/apps/web/deep/$b" "$(create "$p" "$p/apps/web/deep")"
  is 'its files' "READY $p/apps/web/deep/$b git" "$(state "$p" "$p/apps/web/deep/file")"
  is 'the other files' 'BLOCKED incomplete' "$(state "$p" "$p/apps/web/file")"
  is 'the broken one is unchanged' "$before" "$(find "$p/apps/web/$b" -type f -exec cksum {} + | sort)"
  # Without git, folders above the root are not searched.
  p="$work/plain"; mkdir -p "$p/api"; create "$p" "$p" unverified >/dev/null
  is 'above the root without git' NONE "$(state "$p/api" "$p/api/file")"
  is 'from its project' "READY $p/$b unverified" "$(state "$p" "$p/api/file")"
  # A link and then .. is the folder above the target of the link.
  p="$work/links"; new_repo "$p"; mkdir -p "$p/one/deep" "$p/two" "$p/three/deep"
  ln -s "$p/one/deep" "$p/two/link"; ln -s "$p/three/deep" "$p/two/new"; ln -s "$p/one/deep" "$p/link"
  create "$p" "$p/one" >/dev/null; create "$p" "$p/two" >/dev/null
  is 'state after a link and ..' "READY $p/one/$b git" "$(state "$p" "$p/two/link/../file")"
  is 'a root after a link and ..' 'BLOCKED root' "$(state "$p/link/.." "$p/one/file")"
  is 'create after a link and ..' "CREATED $p/three/$b" "$(create "$p" "$p/two/new/..")"
  note_text none | call brain_note "$repo_root" "$p" "$p/two/link/.." >/dev/null
  is 'a note after a link and ..' '1 0' "$(echo $(ls "$p/one/$b/notes" | wc -l) $(ls "$p/two/$b/notes" | wc -l))"
}

# AC4: unsafe inputs.
ac4() {
  nl='
'
  p="$work/app"; new_repo "$p"; mkdir -p "$p/real" "$work/away"; echo x > "$p/a"; commit_all "$p"; create "$p" "$p" >/dev/null
  ln -s "$p/real" "$p/inside"; ln -s "$work/away" "$p/leaves"; ln -s a "$p/linked"; ln -s missing "$p/dangling"
  is 'a linked parent inside the root' "READY $p/$b git" "$(state "$p" "$p/inside/file")"
  is 'a path that leaves the root' 'BLOCKED outside' "$(state "$p" "$p/leaves/file")"
  is 'a path that leaves the root with ..' 'BLOCKED outside' "$(state "$p" "$p/leaves/../file")"
  is 'a missing folder before ..' 'BLOCKED input' "$(state "$p" "$p/missing/../../away/file")"
  for file in linked dangling dangling/file; do is "link $file" 'BLOCKED link' "$(state "$p" "$p/$file")"; done
  for file in "" "$p" "$p/real" "$p/a$nl" "$p/a${nl}b" "$p/$(printf 'a\tb')" "$p/new/"; do
    is "input <$file>" 'BLOCKED input' "$(state "$p" "$file")"
  done
  is 'a root with a final newline' 'BLOCKED input' "$(state "$p$nl" "$p/a")"
  is 'a missing argument' 'BLOCKED input' "$(state "$p")"
  mkdir "$work/end$nl"; ln -s "$work/end$nl" "$work/end-link"
  is 'a link to a name with a final newline' 'BLOCKED input' "$(state "$work/end-link" "$work/end-link/file")"
  mkdir "$work/end"
  is 'create through that link' 'REFUSED argument 2' "$(coded create "$work" "$work/end-link/." unverified)"
  create "$work" "$work/end" unverified >/dev/null
  is 'a note through that link' 'REFUSED argument 2' \
    "$(note_text none | coded call brain_note "$repo_root" "$work" "$work/end-link")"
  for place in "$p/$b" "$p/$b/notes"; do
    is "create . in <$place>" 'REFUSED argument 2' "$(cd "$place" && coded create "$p" .)"
    rm -rf "${place:?}/$b"
  done
  mkdir -p "$work/odd/.AI-Engineering-Brain/notes"
  is 'create . in another spelling' 'REFUSED argument 2' \
    "$(cd "$work/odd/.AI-Engineering-Brain/notes" && coded create "$work/odd" . unverified)"
  for target in '' /notes /notes/link; do
    mv "$p/$b" "$work/saved"; cp -R "$work/saved" "$work/moved"
    case $target in
      '') ln -s "$work/moved" "$p/$b" ;;
      /notes) cp -R "$work/saved" "$p/$b"; rmdir "$p/$b/notes"; ln -s "$work/moved/notes" "$p/$b/notes" ;;
      *) cp -R "$work/saved" "$p/$b"; ln -s "$p/a" "$p/$b$target" ;;
    esac
    is "link at <$target>" 'BLOCKED link' "$(state "$p" "$p/a")"
    rm -rf "${p:?}/$b" "$work/moved"; mv "$work/saved" "$p/$b"
  done
  for name in 'with space' 'ñandú' '100%s' '-dash' '[a]*'; do
    mkdir "$p/$name"
    is "create in <$name>" "CREATED $p/$name/$b" "$(cd "$p" && create . "$name")"
    is "relative file in <$name>" "READY $p/$name/$b git" "$(cd "$p" && state . "$name/file")"
    case $(cd "$p/$name" && note_text none | call brain_note "$repo_root" "$p" .) in
      'SAVED '*) ;; *) fail_case "no note in <$name>" ;;
    esac
  done
  for place in '' "$p/missing" "$p/a" "$p/inside" "$p/real$nl" "$p/$b/notes" "$work/away/"/; do
    is "create argument <$place>" 'REFUSED argument 2' "$(coded create "$p" "$place")"
  done
  for place in '' - "$p$nl" "$p/missing"; do
    is "note argument <$place>" 'REFUSED argument 2' "$(note_text none | coded call brain_note "$repo_root" "$p" "$place")"
  done
  mkdir "$p/real/$b" "$work/away/$b"; echo x > "$work/away/$b/other"
  is 'an empty entry' 'BLOCKED entry' "$(state "$p" "$p/real/file")"
  is 'an unrelated folder' 'BLOCKED entry' "$(state "$work/away" "$work/away/file")"
  rmdir "$p/real/$b"; echo x > "$p/real/$b"
  is 'an unrelated file' 'BLOCKED entry' "$(state "$p" "$p/real/file")"
  is 'create over it' 'REFUSED exists 2' "$(coded create "$p" "$p/real")"
  is 'GIT_DIR and GIT_WORK_TREE set' "READY $p/$b git" \
    "$(GIT_DIR="$work/none"; GIT_WORK_TREE="$work"; export GIT_DIR GIT_WORK_TREE; state "$p" "$p/a")"
  # bounded comes from the trusted root only, and a different text is not run.
  mkdir -p "$p/workflows" "$work/wrong/workflows"
  printf 'bounded() {\n  touch "%s"\n}\n' "$work/ran" | tee "$p/workflows/output-compliance.md" \
    > "$work/wrong/workflows/output-compliance.md"
  is 'a project with its own file' "READY $p/$b git" "$(state "$p" "$p/a")"
  is 'a wrong trusted root' 'BLOCKED tool' "$(call brain_status "$work/wrong" "$p" "$p/a" | cut -d' ' -f1,2)"
  [ ! -e "$work/ran" ] || fail_case 'code from another output-compliance.md ran'
}

# Stubs for AC6 and AC9: the same script replaces mkdir, date, od, and awk, and HOOK says what it does.
mkdir "$fx/hook" "$fx/lib"; mkfifo "$fx/arrived" "$fx/go" "$fx/started" "$fx/never"
cat > "$fx/hook/mkdir" <<'HOOK'
#!/bin/sh
PATH="$REAL_PATH"; export PATH
name=${0##*/}
for last do :; done
# Signals the subshell of the public function: the process whose parent is the runner.
send_signal() {
  pid=$$
  while up=$(ps -o ppid= -p "$pid" | tr -d ' ') && [ "${up:-1}" -gt 1 ] && [ "$up" != "$RUNNER" ]; do pid=$up; done
  kill -s "$SIGNAL" "$pid"
}
case "$HOOK-$name-$last" in
  hold-mkdir-*/.ai-engineering-brain | hold-date-*) echo here > "$FIFOS/arrived"; read -r word < "$FIFOS/go" ;;
  term-mkdir-*/notes | inside-mkdir-*/notes | beside-mkdir-*/notes)
    mkdir "$last" || exit 1
    case $HOOK in inside) echo x > "$last/foreign" ;; beside) echo x > "$last/../foreign" ;; esac
    send_signal; exit 0 ;;
  # Signals the whole process group of the call, which is not the group of the tests.
  group-brain-mkdir-*/.ai-engineering-brain | group-notes-mkdir-*/notes) mkdir "$last"; kill -s TERM 0; exit 0 ;;
  after-awk-* | stuck-awk-*) [ -z "$(ls "$SAVED_IN")" ] || send_signal ;;
  stuck-rm-*) exit 1 ;;
  same-date-* | early-date-*) echo 20260101T000000Z; exit 0 ;;
  same-od-*) case "$*" in *-N4*) echo ' 00 00 00 00'; exit 0 ;; esac ;;
  early-od-*) case "$*" in *-N4*) send_signal; echo ' 00 00 00 00'; exit 0 ;; esac ;;
esac
exec "$name" "$@"
HOOK
chmod +x "$fx/hook/mkdir"; for tool in date od awk rm; do cp "$fx/hook/mkdir" "$fx/hook/$tool"; done
# $1 = HOOK; the rest is the call.
hooked() {
  (HOOK=$1; REAL_PATH=$PATH; PATH="$fx/hook:$PATH"; FIFOS=$fx; SIGNAL=${SIGNAL:-TERM}; SAVED_IN=${SAVED_IN:-$fx}
    export HOOK REAL_PATH PATH FIFOS SIGNAL SAVED_IN; shift; "$@")
}
# Waits until both held calls arrive, and then releases them. If one never arrives, the guard reports it instead of
# waiting forever. It never acts when both arrive.
release_both() {
  exec 3<>"$fx/arrived" 4<>"$fx/go"
  perl -e 'sleep 60; open(my $f, ">", shift); print $f "late\nlate\n"' "$fx/arrived" & guard=$!
  read -r word <&3; read -r other <&3
  kill "$guard" 2>/dev/null
  case "$word$other" in *late*) fail_case 'a held call never arrived' ;; esac
  echo go >&4; echo go >&4
  wait 2>/dev/null; exec 3>&- 4>&-
}

# AC5: each git call that never returns is stopped at 10 seconds, under controlled time.
ac5() {
  p="$work/app"; new_repo "$p"; create "$p" "$p" >/dev/null; mkdir "$work/bin"
  cat > "$fx/lib/NoWait.pm" <<'PERL'
package NoWait;
BEGIN {
  *CORE::GLOBAL::alarm = sub {
    my ($seconds, $target) = (shift, $$);
    return 0 if "@ARGV" !~ /\Q$ENV{HELD}\E/;
    open(my $log, '>>', "$ENV{CASE}/alarm"); print $log "$seconds\n"; close($log);
    if (!fork) { open(my $started, '<', $ENV{STARTED}); <$started>; kill 'ALRM', $target; exec 'true' }
    return 0;
  };
}
1;
PERL
  printf '%s\n' '#!/bin/sh' 'case "$*" in *"$HELD"*) ;; *) PATH="$REAL_PATH" exec git "$@" ;; esac' \
    '[ -s "$CASE/alarm" ] || { echo unbounded; exit 1; }' 'echo $$ > "$CASE/pid"' \
    'echo started > "$STARTED"' 'read -r word < "$NEVER"' 'echo finished > "$CASE/finished"' > "$work/bin/git"
  chmod +x "$work/bin/git"
  for HELD in --git-dir --show-toplevel --cached --others; do
    rm -f "$work/alarm" "$work/pid"
    is "git $HELD never returns" 'BLOCKED git' "$(
      CASE="$work"; STARTED="$fx/started"; NEVER="$fx/never"; PERL5LIB="$fx/lib"; PERL5OPT=-MNoWait; REAL_PATH=$PATH
      PATH="$work/bin:$PATH"; export HELD CASE STARTED NEVER PERL5LIB PERL5OPT REAL_PATH PATH; state "$p" "$p/a")"
    is "the limit of git $HELD" 10 "$(cat "$work/alarm" 2>/dev/null)"
    [ ! -e "$work/finished" ] || fail_case "git $HELD finished"
    if kill -0 "$(cat "$work/pid" 2>/dev/null || echo none)" 2>/dev/null; then fail_case "git $HELD is still running"; fi
  done
}

# AC6: results, cleanup, races, and secrets.
ac6() {
  p="$work/app"; new_repo "$p"; echo x > "$p/a"; commit_all "$p"
  is 'a note without a Brain' 'REFUSED state NONE 2' "$(note_text none | coded call brain_note "$repo_root" "$p" "$p")"
  create "$p" "$p" >/dev/null; mkdir "$p/sub" "$work/bin"
  is 'a note in another Brain' "REFUSED state READY $p/$b git 2" \
    "$(note_text none | coded call brain_note "$repo_root" "$p" "$p/sub")"
  is 'create with a wrong root' 'REFUSED state BLOCKED root choose a file, rename the path, or use the correct root 2' \
    "$(coded create "$p/sub" "$p/sub")"
  new_repo "$work/damaged"; echo x > "$work/damaged/.git/index"
  is 'create with a damaged git index' 'REFUSED state BLOCKED git install or repair it, or use a normal working tree 2' \
    "$(coded create "$work/damaged" "$work/damaged")"
  mkdir "$work/plain"
  is 'create without git and without the word' 'REFUSED argument 2' "$(coded create "$work/plain" "$work/plain")"
  # Every note refusal writes nothing, and no output has the text of the note.
  long=$(printf '%4096s' x); many=$(printf '%40s' '' | sed 's/ /line\
/g')
  is 'size in bytes' 'REFUSED size' "$(save "$p" none "$long")"
  is 'size in lines' 'REFUSED size' "$(save "$p" none "$many")"
  sed -n 's/^grep -rnE \(".*"\) \\$/pattern=\1/p' "$repo_root/workflows/commit.md" > "$fx/pattern"; . "$fx/pattern"
  [ -n "${pattern:-}" ] || fail_case 'the pattern of workflows/commit.md was not read'
  # The ~ keeps a secret scan from reading these samples as secrets. C = also in the pattern of workflows/commit.md.
  while IFS=' ' read -r kind sample; do
    sample=$(printf '%s' "$sample" | tr -d '~')
    is "secret $kind $sample" 'REFUSED secret 2 2' "$(note_text none "$sample" | coded call brain_note "$repo_root" "$p" "$p")"
    if [ "$kind" = C ]; then printf '%s\n' "$sample" | grep -qE "$pattern" || fail_case "not a commit form: $sample"; fi
  done <<'SECRETS'
C sk_~live_1
C sk_~test_1
C AKIA~ABCDEFGHIJKLMNOP
C ghp~_abcdefghijklmnopqrstuvwxyz0123456789
C -----BEGIN RSA~ PRIVATE KEY-----
C -----BEGIN EC~ PRIVATE KEY-----
C -----BEGIN OPENSSH~ PRIVATE KEY-----
C password~ = "abcdefgh"
C passwd~: 'abcdefgh'
C secret~="abcdefgh"
C token~: "abcdefgh"
C api_key~="abcdefgh"
C api-key~: 'abcdefgh'
N PASSWORD~="abcdefgh"
N password~=abc
N -----BEGIN~ PRIVATE KEY-----
N -----BEGIN ENCRYPTED~ PRIVATE KEY-----
N postgres://user:~pass@host/db
N Authorization: Bearer~ abcdefghijklmnop1234
SECRETS
  is 'nothing was written' '' "$(ls "$p/$b/notes")"
  first=$(save "$p" none 'token use: 169548 tokens, see https://example.com/a')
  first=${first#SAVED }
  is 'a normal note' "$first" "$(ls "$p/$b/notes")"
  # The same name again: nothing is replaced.
  plant "$p/$b/notes" 20260101T000000Z-00000000 none
  kept=$(cksum "$p/$b/notes/"*)
  # The planted note is older than the first one, so it is the second head.
  is 'an existing name' 'REFUSED exists 2' "$(
    note_text "$first 20260101T000000Z-00000000.txt" | coded hooked same call brain_note "$repo_root" "$p" "$p")"
  is 'no note is replaced' "$kept" "$(cksum "$p/$b/notes/"*)"
  is 'a signal before the file of the note' 'FAILED signal 3' "$(
    note_text "$first 20260101T000000Z-00000000.txt" | coded hooked early call brain_note "$repo_root" "$p" "$p")"
  is 'the note with that name is kept' "$kept" "$(cksum "$p/$b/notes/"*)"
  # brain_status changes nothing.
  find "$p/$b" -exec touch -t 202001010000 {} +; touch -t 202001010001 "$work/later"
  before=$(find "$p/$b" -exec ls -ld {} + | sort; cksum "$p/$b/notes/"*)
  heads "$p" >/dev/null
  is 'brain_status writes nothing' "$before" "$(find "$p/$b" -exec ls -ld {} + | sort; cksum "$p/$b/notes/"*)"
  is 'brain_status changes no time' '' "$(find "$p/$b" -newer "$work/later")"
  # git, visible, and access.
  git init -q --bare "$work/bare"; mkdir "$work/bad"; echo 'gitdir: missing' > "$work/bad/.git"
  for place in "$work/bare" "$p/.git" "$work/bad"; do is "git in $place" 'BLOCKED git' "$(state "$place" "$place/file")"; done
  is 'a missing root' 'BLOCKED root' "$(state "$work/none" "$p/a")"
  printf '#!/bin/sh\ncase "$*" in *--others*) echo shown; exit 0 ;; esac\nPATH="$REAL_PATH" exec git "$@"\n' > "$work/bin/git"
  chmod +x "$work/bin/git"
  is 'a file that git shows' 'BLOCKED visible' \
    "$(REAL_PATH=$PATH; PATH="$work/bin:$PATH"; export REAL_PATH PATH; state "$p" "$p/a")"
  if [ "$(id -u)" -eq 0 ]; then
    echo 'NOT VERIFIED V3.31: access and FAILED write, because the tests run as root'
  else
    chmod a-r "$p/$b/notes/$first"; is 'an unreadable note' 'BLOCKED access' "$(state "$p" "$p/a")"; chmod u+r "$p/$b/notes/$first"
    chmod a-rx "$p/$b/notes"; is 'an unreadable folder' 'BLOCKED access' "$(state "$p" "$p/a")"; chmod u+rx "$p/$b/notes"
    for place in "$p/$b" "$p/$b/notes"; do
      chmod a-x "$place"; is "no x permission in <$place>" 'BLOCKED access' "$(state "$p" "$p/a")"; chmod u+x "$place"
    done
    chmod a-w "$p/$b/notes" "$p/sub"
    is 'an unwritable notes folder' 'FAILED write 3' \
      "$(note_text "$first 20260101T000000Z-00000000.txt" | coded call brain_note "$repo_root" "$p" "$p")"
    is 'an unwritable project' 'FAILED write 3' "$(coded create "$p" "$p/sub")"
    chmod u+w "$p/$b/notes" "$p/sub"
  fi
  echo 'NOT VERIFIED V3.31: FAILED write on a full disk, Linux, and Git Bash'
  # Signals, and a file that another process adds.
  q="$work/signals"; new_repo "$q"
  for SIGNAL in HUP INT TERM; do
    is "$SIGNAL during a creation" 'FAILED signal 3' "$(hooked term coded create "$q" "$q")"
    [ ! -e "$q/$b" ] || fail_case "$SIGNAL during a creation left files"
  done
  for place in inside beside; do
    mkdir "$q/$place"; left="$q/$place/$b"; foreign="$left/foreign"
    case $place in inside) left="$left/notes"; foreign="$left/foreign" ;; esac
    is "a foreign file $place" "LEFT $left 4" "$(hooked "$place" coded create "$q" "$q/$place")"
    [ -e "$foreign" ] || fail_case "the foreign file $place was removed"
  done
  is 'git shows nothing of what is left' '' "$(git_shows "$q")"
  for place in brain notes; do
    is "TERM to the group during mkdir of $place" 'FAILED signal' "$(hooked "group-$place" \
      perl -e 'setpgrp(0, 0); exec @ARGV' "${shell:-sh}" "$fx/runner" "$code_file" brain_create "$repo_root" "$q" "$q" 2>/dev/null)"
    [ ! -e "$q/$b" ] || { fail_case "TERM to the group during mkdir of $place left files"; rm -rf "${q:?}/$b"; }
  done
  create "$q" "$q" >/dev/null
  for SIGNAL in HUP INT TERM; do
    is "$SIGNAL during a note" 'FAILED signal 3' \
      "$(SAVED_IN="$q/$b/notes"; note_text none | hooked after coded call brain_note "$repo_root" "$q" "$q")"
    is "$SIGNAL during a note leaves nothing" '' "$(ls "$q/$b/notes")"
  done
  left=$(SIGNAL=TERM; SAVED_IN="$q/$b/notes"; note_text none | hooked stuck coded call brain_note "$repo_root" "$q" "$q")
  is 'a note that cannot be removed' "LEFT $q/$b/notes/$(ls "$q/$b/notes") 4" "$left"
  # Two creations held at the same point: one succeeds, and its files stay.
  q="$work/race"; new_repo "$q"
  for n in 1 2; do hooked hold coded create "$q" "$q" > "$work/race.$n" & done
  release_both
  is 'two creations' "CREATED $q/$b 0 REFUSED exists 2 " "$(sort "$work/race.1" "$work/race.2" | tr '\n' ' ')"
  is 'the Brain of the race' "READY $q/$b git" "$(state "$q" "$q/a")"
  # One success and one failure of each public function in the other shells that clients use.
  for shell in bash zsh zsh-eval; do
    command -v "${shell%-eval}" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.31: ${shell%-eval} is not available"; continue; }
    q="$work/$shell"; new_repo "$q"
    is "$shell" "NONE 0|BLOCKED input|CREATED $q/$b 0|REFUSED exists 2|SAVED|REFUSED heads 2" "$(
      printf '%s|' "$(coded call brain_status "$repo_root" "$q" "$q/a")" "$(state "$q" "$q")" "$(coded create "$q" "$q")" \
        "$(coded create "$q" "$q")" "$(save "$q" none | cut -d' ' -f1)"
      note_text none | coded call brain_note "$repo_root" "$q" "$q")"
    is "the agent call in $shell" "READY $q/$b git" "$(run_script "$fx/agent-call" "$repo_root" "$q" "$q/a" 2>&1 | head -n 1)"
    { cat "$code_file"; echo 'notes=$1; read_notes=$2; shift 2'; cat "$fx/search"; } > "$work/search"
    is "the topic search in $shell" 'goal: work' "$(run_script "$work/search" "$q/$b/notes" none WORK | sed -n 3p)"
  done
  # Control: the reserved zsh name that the agent call used before.
  if command -v zsh >/dev/null 2>&1; then
    sed 's/brain_functions/functions/g' "$fx/agent-call" > "$work/reserved"
    case $(zsh "$work/reserved" "$repo_root" "$q" "$q/a" 2>/dev/null) in
      READY*) fail_case 'the reserved zsh name is not detected' ;;
    esac
  fi
  shell=''
  # Each code has a fix in the function and a row in the workflow.
  for code in input tool git root outside link access entry repo ignore tracked visible incomplete; do
    grep -qE "^    ([a-z]+ \| )*$code( \| [a-z]+)*\) fix=" "$code_file" || fail_case "no fix in the function: $code"
    grep -qE "^\| .*\`$code\`: " "$brain_doc" || fail_case "no fix in the workflow: $code"
  done
  for code in 'REFUSED tracked' 'REFUSED argument' 'REFUSED state' 'REFUSED exists' 'FAILED write' 'FAILED git' 'FAILED signal' 'LEFT <path>'; do
    grep -qE "^\| .*\`$code\`" "$brain_doc" || fail_case "no fix in the workflow: $code"
  done
}

# AC9: work continues from the notes.
ac9() {
  p="$work/app"; new_repo "$p"; create "$p" "$p" >/dev/null; n="$p/$b/notes"
  is 'no notes' '' "$(heads "$p")"
  case $(save "$p" none) in 'SAVED '*) ;; *) fail_case 'previous: none is refused without notes' ;; esac
  # The size is the real number of bytes, with or without a final newline, for a saved note and for a file.
  base=$(note_text none ñ | wc -c); name=20260101T000000Z-00000000.txt
  for size in 4096 4097; do
    for end in newline none; do
      rm -f "$n"/*; pad=$((size - base))
      if [ "$end" = newline ]; then note_text none "ñ$(printf "%${pad}s" x)" > "$work/note"
      else printf '%s' "$(note_text none "ñ$(printf "%$((pad + 1))s" x)")" > "$work/note"; fi
      want="$size SAVED HEAD"; [ "$size" = 4096 ] || want="$size REFUSED size SKIPPED"
      out=$(call brain_note "$repo_root" "$p" "$p" < "$work/note" | sed 's/^SAVED .*/SAVED/')
      rm -f "$n"/*; cp "$work/note" "$n/$name"
      is "a note of $size bytes, final: $end" "$want $name " "$(echo $(wc -c < "$work/note")) $out $(heads "$p")"
    done
  done
  rm "$n"/*
  last=none
  for i in 01 02 03 04 05 06 07 08 09 10 11 12; do
    plant "$n" "20260101T0000${i}Z-000000$i" "$last" "word$i"; last="20260101T0000${i}Z-000000$i.txt"
  done
  is 'a chain of 12' "HEAD $last " "$(heads "$p")"
  # Topic search: the word is in the head, in an older note, and in a newer incomplete file.
  { cat "$code_file"; echo 'notes=$1; read_notes=$2; shift 2'; cat "$fx/search"; } > "$work/search"
  plant "$n" 20260101T000005Z-00000005 20260101T000004Z-00000004.txt 'Shared Topic'
  plant "$n" 20260101T000012Z-00000012 20260101T000011Z-00000011.txt 'shared topic'
  echo 'shared topic' > "$n/20270101T000000Z-00000000.txt"
  is 'topic search' 'NOTE 20260101T000005Z-00000005.txt goal: Shared Topic' \
    "$(sh "$work/search" "$n" "$last" 'shared topic' | sed -n '1p;3p' | tr '\n' ' ' | sed 's/ $//')"
  rm "$n/20270101T000000Z-00000000.txt"
  # A previous line that does not name exactly the heads, and a wrong format.
  plant "$n" 20250101T000000Z-aaaaaaaa none
  two="$last 20250101T000000Z-aaaaaaaa.txt"; count=$(ls "$n" | wc -l)
  for wrong in none "$last" "$two 20260101T000001Z-00000001.txt" "20250101T000000Z-aaaaaaaa.txt $last"; do
    is "previous <$wrong>" 'REFUSED heads' "$(save "$p" "$wrong")"
  done
  for edit in '/^done:/d' 's/^done:/goal:/' 's/^done:/next:/;s/^next: go/done:/' '/^end$/d' 's/^end$/end /' \
    's/^previous: /previous:  /' 's/^previous:/note:/' '1s/$/ x/' '1s/$/  /' '1{p;s/.*/more/;}' '$s/$/\
more/'; do
    is "format <$edit>" 'REFUSED format' \
      "$(note_text "$two" | sed "$edit" | call brain_note "$repo_root" "$p" "$p")"
  done
  is 'the refusals wrote nothing' "$count" "$(ls "$n" | wc -l)"
  is 'empty input' 'REFUSED format' "$(call brain_note "$repo_root" "$p" "$p" </dev/null)"
  # A NUL byte is never removed: it is a format error, and it counts for the size.
  is 'a NUL byte' 'REFUSED format' "$(note_text "$two" | sed '2s/$/@/' | tr @ '\000' | call brain_note "$repo_root" "$p" "$p")"
  full=$(( 4097 - $(note_text "$two" x | wc -c) ))
  is 'a valid note of 4096 bytes, then a NUL byte' 'REFUSED size' "$({ note_text "$two" "$(printf "%${full}s" x)"
    printf '\000tail\n'; } | call brain_note "$repo_root" "$p" "$p")"
  new=$(save "$p" "$two"); new=${new#SAVED }
  is 'the old heads in a second session' 'REFUSED heads' "$(save "$p" "$two")"
  # Two notes held at the save point both become heads, and one note joins them.
  for i in 1 2; do hooked hold save "$p" "$new" "held $i" > "$work/held.$i" & done
  release_both
  both=$(cat "$work/held.1" "$work/held.2" | sed -n 's/^SAVED //p' | LC_ALL=C sort -r)
  is 'two notes saved together' "$(printf 'HEAD %s ' $both)" "$(heads "$p")"
  joined=$(save "$p" "$(echo $both)")
  is 'the note that joins them' "HEAD ${joined#SAVED } " "$(heads "$p")"
  # Ten heads, a cycle made by hand, and files that are not notes.
  rm "$n"/*
  for i in 10 11 12 13 14 15 16 17 18 19; do plant "$n" "202601${i}T000000Z-00000000" none; done
  is 'ten heads' '8 MORE 2' "$(heads "$p" | tr ' ' '\n' | grep -c HEAD) $(heads "$p" | sed 's/.*txt //;s/ $//')"
  rm "$n"/*
  plant "$n" 20260101T000000Z-00000001 20260102T000000Z-00000002.txt
  plant "$n" 20260102T000000Z-00000002 20260101T000000Z-00000001.txt
  is 'a cycle' 'HEAD 20260102T000000Z-00000002.txt ' "$(heads "$p")"
  rm "$n"/*; good=20250101T000000Z-00000000; plant "$n" "$good" none
  plant "$n" 20260101T000000Z-0000000b none "$(printf '%5000s' x)"
  for bad in 'my note' '20260101T000000Z-0000000b ' 2026-01-01T000000Z-00000000 20260101T000000Z-0000000G 20260101T000000Z-0000; do
    plant "$n" "$bad" none
  done
  mkdir "$n/20260101T000000Z-0000000c.txt"; touch "$n/.hidden" "$n/20260101T000000Z-0000000d.txt"
  plant "$n" 20260101T000000Z-0000000e "$good.txt  $good.txt"
  plant "$n" 20260101T000000Z-0000000f "$good.txt
$good.txt"
  is 'files that are not notes' "HEAD $good.txt SKIPPED f SKIPPED e SKIPPED d SKIPPED b SKIPPED-MORE 6 " \
    "$(heads "$p" | sed 's/20260101T000000Z-0000000\(.\).txt/\1/g')"
  case $(save "$p" "$good.txt") in 'SAVED '*) ;; *) fail_case 'files that are not notes stop a correct save' ;; esac
  rm -r "$n"/*
  for i in 10 11 12 13 14 15 16 17 18 19; do echo x > "$n/202601${i}T000000Z-00000000.txt"; done
  echo x > "$n/private name.txt"
  out=$(heads "$p")
  is 'ten incomplete files and one invalid name' '8 SKIPPED-MORE 3' \
    "$(printf '%s' "$out" | tr ' ' '\n' | grep -cx SKIPPED) $(printf '%s' "$out" | sed 's/.*txt //;s/ $//')"
  case $out in *private*) fail_case 'an invalid name was printed' ;; esac
  # A damaged Brain is replaced, and the notes moved back are used again.
  rm -r "$n"/*; plant "$n" "$good" none; plant "$n" 20250102T000000Z-00000000 "$good.txt"; kept=$(heads "$p")
  echo broken > "$p/$b/brain.txt"; mv "$n" "$work/notes"; rm -r "${p:?}/$b"
  create "$p" "$p" >/dev/null; mv "$work/notes"/* "$n/"
  is 'the notes moved back' "$kept" "$(heads "$p")"
  note_text "$good.txt" | sed '2s/$/@/' | tr @ '\000' > "$n/20250103T000000Z-00000000.txt"
  is 'a file with a NUL byte' "${kept}SKIPPED 20250103T000000Z-00000000.txt " "$(heads "$p")"
}

run_group() { group=$1; work="$fx/$1.$2"; mkdir "$work"; "$1"; }
for name in ac1 ac2 ac3 ac4 ac5 ac6 ac9; do run_group "$name" real; done

# Controls: each broken copy of the functions must be reported by its group. Each line is: name|group|sed program.
cat > "$fx/controls" <<'CONTROLS'
no-git|ac1|s/\[ "$result" -eq 128 \] || code=git/code=git/
tracked|ac2|s/\[ -z "$shown" \] || { code=tracked; return 0; }/:/
ignore|ac2|s/2a0a | 2a0d0a)/*)/
wrong-root|ac3|s/\[ "$full" != "$top" \]/false/
fallback|ac3|s/while \[ ! -e "$up\/.ai-engineering-brain" \]/while ! grep -qs ^schema "$up\/.ai-engineering-brain\/brain.txt"/
links|ac4|s/find "$brain" -type l/find "$brain" -name none/
control-characters|ac4|s/\*\[\[:cntrl:\]\]\*/@never@/
bounded-text|ac4|s/'bounded() {'\*'alarm shift; exec @ARGV'\*'}')/*)/
other-limit|ac5|s/GIT_TIMEOUT_SECONDS=10/GIT_TIMEOUT_SECONDS=20/
inherited-limit|ac5|s/GIT_TIMEOUT_SECONDS=10/GIT_TIMEOUT_SECONDS=${GIT_TIMEOUT_SECONDS:-10}/
unbounded-git-dir|ac5|s/bounded git -C "$1" rev-parse --git-dir/git -C "$1" rev-parse --git-dir/
unbounded-toplevel|ac5|s/bounded git -C "$1" rev-parse --is-inside/git -C "$1" rev-parse --is-inside/
unbounded-cached|ac5|s/bounded git -C "$top" ls-files --cached/git -C "$top" ls-files --cached/
unbounded-others|ac5|s/bounded git -C "$top" ls-files --others/git -C "$top" ls-files --others/
logical-state|ac3|s/brain_resolve "${near:-\/}" ||/resolved=$(cd "${near:-\/}" \&\& env pwd -P) ||/
logical-root|ac3|s/brain_resolve "$root" ||/resolved=$(cd "$root" \&\& env pwd -P) ||/
logical-create|ac3|s/! brain_resolve "$place"; then/! resolved=$(cd "$place" \&\& env pwd -P); then/
logical-note|ac3|s/^  brain_resolve "$place" ||/  resolved=$(cd "$place" \&\& env pwd -P) ||/
final-newline|ac4|s/ && echo \.) || return 1/) || return 1/; s/${resolved%??}/$resolved/
nested|ac4|s/^  case $(printf .* esac$/  :/
nested-case|ac4|s/ | tr A-Z a-z//
early-signal|ac6|/then echo 'FAILED signal'; exit 3; fi/d
nul-removed|ac9|s/tr '\\000' '\\001'/tr -d '\\000'/
nul-format|ac9|/index($0, soh)/d
nul-file|ac9|s/exit(index($_, "\\0") < 0)/exit 1/
spelling|ac2|s/match=literal,icase/match=literal/
spelling-above|ac2|s/-C "$top" ls-files --cached -- ":($match)${inside#\/}"/-C "$1" ls-files --cached -- ":($match).ai-engineering-brain"/
spelling-on-disk|ac2|s/ && \[ -n "$(find "$up\/\."[^)]*)" \]//
exact-case|ac2|s/\[ ! -e "$top\/.GIT" \] || //
no-x|ac6|/\[ ! -x "$item" \]/d
mkdir-brain|ac6|s/(trap '' HUP INT TERM; mkdir "$brain" /(mkdir "$brain" /
mkdir-notes|ac6|s/(trap '' HUP INT TERM; mkdir "$brain\/notes" /(mkdir "$brain\/notes" /
create-fix|ac6|s/"$(brain_blocked "$code")"/"BLOCKED $code"/
create-state|ac6|s/printf 'REFUSED state %s\\n' "$state"; exit 2/printf 'REFUSED state BLOCKED root\\n'; exit 2/
note-left|ac6|/LEFT %s\\n' "$notes/d
replace|ac6|s/umask 077; set -C/umask 077/
signals|ac6|s/trap 'caught=signal' HUP INT TERM/:/
exposed-leftovers|ac6|s/"$(ls -A "$brain" 2>\/dev\/null)" != .gitignore/1 = 2/
secret|ac6|s/|bearer/|nothing/
zsh|ac6|/emulate sh/d
heads|ac9|s/\[ "$checked" = "ok -$heads" \]/true/
cycle|ac9|s/if (n \&\& !heads)/if (0)/
name|ac9|s/|| !valid(n))/)/
size-input|ac9|s/-gt 4097/-gt 99999/
size-file|ac9|s/-size +4096c/-size +99999c/g
lines|ac6|s/lines > 40/0/
CONTROLS
controls=0; detected=0
while IFS='|' read -r name group program; do
  skip=''
  case $name in
    zsh) command -v zsh >/dev/null 2>&1 || skip='zsh is not available' ;;
    spelling*) [ -e "$fx/HOME" ] || skip='the disk does not ignore case' ;;
    exact-case) [ ! -e "$fx/HOME" ] || skip='the disk ignores case' ;;
    no-x) [ "$(id -u)" -ne 0 ] || skip='the tests run as root' ;;
  esac
  if [ -n "$skip" ]; then echo "NOT VERIFIED V3.31: control $name was not run: $skip"; continue; fi
  controls=$((controls + 1))
  sed "$program" "$fx/functions" > "$fx/broken"
  if cmp -s "$fx/functions" "$fx/broken"; then echo "FAIL V3.31: control $name changed nothing"; failures=$((failures + 1)); continue; fi
  if (code_file="$fx/broken"; run_group "$group" "$name") </dev/null 2>/dev/null | grep -q '^FAIL V3.31'; then
    detected=$((detected + 1))
  else
    echo "FAIL V3.31: control $name was not detected"; failures=$((failures + 1))
  fi
done < "$fx/controls"
# AC7: the text. Each row is: file|times|text, without line breaks. Each row is broken once and must be reported.
cat > "$fx/rows" <<'ROWS'
AGENTS.md|2|Project Brain (M-134)
AGENTS.md|1|**Every project receives the Brain offer.**
AGENTS.md|1|for every project file that the request uses (one check for each parent folder, and one for each linked file)
AGENTS.md|1|**In `create-project`, every Brain question waits until the first skeleton step that the project runs is verified
AGENTS.md|1|A message that asks a startup decision never contains a Brain question.
AGENTS.md|1|If the user stops the creation earlier, the offer goes in that final message; waiting for an answer is not stopping.
AGENTS.md|1|**The user confirms its exact path before it is created, with an answer that cannot refer to another open question.**
AGENTS.md|1|reads it before exploring the project, planning the details, or giving a substantive answer.
AGENTS.md|1|It saves what is needed to continue, also when the request changes nothing, unless a stricter limit below applies.
AGENTS.md|1|**A note in a `READY` Brain is a limited exception to M-90 and M-91:**
AGENTS.md|1|**A note is not an application file or a file change under M-41
AGENTS.md|1|Estimates, audits, reviews, work that a workflow or command calls read-only, plan mode, and read-only agents save no notes.
AGENTS.md|1|**Independent audits and design reviews never ask or read a Brain.
AGENTS.md|1|`reviewer-pr` never reads one or receives its content.**
AGENTS.md|1|(M-90). A note in a `READY` Brain is not in a manifest; M-134 defines this exception.
AGENTS.md|1|(M-91). A note in a `READY` Brain is a limited exception that M-134 defines.
workflows/project-brain.md|1|Project Brain (M-134)
workflows/project-brain.md|1|no Brain question comes before the project's own first decisions.**
workflows/project-brain.md|1|**The offer waits until the first skeleton step that the project runs is verified:**
workflows/project-brain.md|1|**A message that asks a startup decision never contains a Brain question.** If the user stops the creation earlier
workflows/project-brain.md|1|**One answer never approves two things.**
workflows/project-brain.md|1|**If the offer covers several places, the answer also names each path.**
workflows/project-brain.md|1|If you plan to create a project here, create the Brain after its first step.
workflows/project-brain.md|1|If this folder is part of a larger project, confirm that project's top folder first.
workflows/project-brain.md|1|every new note keeps it in `pending:`, with each position and its source note name
workflows/project-brain.md|1|**It names any printed heads that it did not read, gives the `MORE` count
workflows/project-brain.md|1|Your AI client may send the notes that it reads or writes to its model provider
workflows/project-brain.md|1|`ignore`, `git` when git cannot list the files of the Brain, `tracked`
workflows/task-to-code.md|1|### Brain offer and first read Follow Project Brain (M-134): read the Brain first, make the offer, and save notes as `workflows/project-brain.md` defines. Its rules are only there. ## Phase 2
workflows/task-to-code.md|1|writes no file (M-91), except a Brain note (M-134).**
workflows/task-to-code.md|1|Any file changed by an analysis-only task, except a Brain note (M-134), is a
workflows/project-initialization.md|1|undone. **Project Brain (M-134).** For every kind of project, after the first skeleton step that the project runs is verified (A1, B1, C1, D1, E1, or its equivalent), its report includes the offer of `workflows/project-brain.md` ("The offer"). **No Brain question comes earlier.** That workflow also covers an early stop. ### 4.4
agents/orchestrator.md|1|Project Brain (M-134)
commands/task.md|1|Project Brain (M-134)
agents/external-auditor.md|1|- any `.ai-engineering-brain` folder, which content searches exclude;
workflows/code-audit.md|1|any `.ai-engineering-brain` folder, which content searches exclude.
workflows/estimation.md|1|the approved manifest names exactly this document, and no other file change is authorized
ROWS
for file in AGENTS.md workflows/task-to-code.md workflows/project-initialization.md agents/orchestrator.md commands/task.md; do
  echo "$file|0|This project can have a Brain"
done >> "$fx/rows"
echo 'workflows/project-brain.md|1|This project can have a Brain' >> "$fx/rows"
for file in AGENTS.md contexts/research.md references/mandatory-rules.md references/system-workflow-regression-matrix.md \
  workflows/commit.md workflows/estimation.md workflows/output-compliance.md workflows/task-to-code.md; do
  echo "$file|0|single M-91 exception"
  echo "$file|1|only M-91 exception that writes a project document"
done >> "$fx/rows"
mkdir "$fx/text"
for file in $(cut -d'|' -f1 "$fx/rows" | sort -u); do
  sed 's/^> //' "$repo_root/$file" | tr -s ' \n' '  ' > "$fx/text/$(echo "$file" | tr / _)"
done
text_check() {
  awk -F'|' -v dir="$fx/text/" '{
    file = $1; gsub("/", "_", file)
    if (!(file in text)) getline text[file] < (dir file)
    rest = text[file]; times = 0
    while (at = index(rest, $3)) { times++; rest = substr(rest, at + length($3)) }
    if (times != $2) print "FAIL V3.31: ac7: row " NR ": " $1 " has it " times " times, not " $2 ": " $3
  }' "$fx/rows"
}
text_check > "$fx/text-failures"; cat "$fx/text-failures"
failures=$((failures + $(wc -l < "$fx/text-failures")))
rows=0; broken=0
while IFS='|' read -r file times text; do
  rows=$((rows + 1)); flat="$fx/text/$(echo "$file" | tr / _)"; cp "$flat" "$fx/kept"
  TIMES=$times TEXT=$text perl -pe '$ENV{TIMES} ? s/\Q$ENV{TEXT}\E// : s/$/$ENV{TEXT}/' "$fx/kept" > "$flat"
  if text_check | grep -q "row $rows: "; then broken=$((broken + 1)); else fail_case "row $rows: its broken copy was not detected"; fi
  cp "$fx/kept" "$flat"
done < "$fx/rows"
printf 'V3.31 probe: AC7 broken copies detected=%s of %s\n' "$broken" "$rows"
printf 'V3.31 probe: failures=%s controls detected=%s of %s\n' "$failures" "$detected" "$controls"
[ "$failures" -eq 0 ] && echo "V3.31 PASS" || echo "V3.31 FAIL"
[ "$failures" -eq 0 ]
```

- V3.32 the runner of `workflows/system-validation-runner.md`, which runs this file, run over fixture repositories
  under `sh`, `dash`, `bash`, and `zsh --emulate sh`. Each case mirrors an item of the
  §6.0 verdict rule or a guard of the runner: rule 1 (`FAIL` line, indented `FAIL`),
  rule 2 (the bash, dash, and zsh forms of a missing command, a real missing command
  on stderr, a "not found" inside a line), rule 3 (unmatched, `any`, operating-system,
  and mode limits, a stale limit, a limited line with a non-zero exit), rule 4 (exit
  127), rule 5 (exit 3), rule 6 (`# runner: review`), rule 7 (informational output),
  precedence (FAIL with NOT VERIFIED, FAIL with exit 127, one limited and one
  unlimited line), malformed limits, a workflow with no block, the repository
  snapshot (files, a commit, a tag, a config change, a reflog-only change, a hook
  file, a hook link, a hook mode, `.git/info`, a worktree, a second change to a
  modified file, and a second change to a staged file), `TMPDIR`, usage errors that create
  nothing, the 6.1 offline branch against a `curl` stub, the §6.3 `FAIL` prefix, and
  an interruption by INT to the process group, as Ctrl-C sends it. Every mutant is a
  broken copy of the runner that one case must report; it is asserted to differ from
  the runner first. V3.32 never runs the runner over this file, because it is one of
  its blocks (R-214).

```sh
root="$(cd "${1:-.}" && pwd)"
failures=0
for cmd in git sh awk sed grep mktemp perl mkfifo cmp ln; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.32: $cmd is not available, no fixture was run"; exit 2; }
done
[ -f "$root/workflows/system-validation-runner.md" ] || { echo "FAIL V3.32: workflows/system-validation-runner.md is missing"; exit 1; }
fx=$(mktemp -d "${TMPDIR:-/tmp}/v332.XXXXXX") || { echo "NOT VERIFIED V3.32: mktemp failed"; exit 2; }
trap 'for p in $(cat "$fx"/pids 2>/dev/null); do kill "$p" 2>/dev/null; done; chmod -R u+rwx "$fx" 2>/dev/null; rm -rf "$fx"' EXIT
: > "$fx/pids"
fence=$(printf '\140\140\140')
# The runner is the only sh block of its workflow; it is extracted as the Run section of that file does.
runner="$fx/run-blocks.sh"
awk -v f="$fence" '$0 == f "sh" {b = 1; next} b && $0 == f {exit} b' "$root/workflows/system-validation-runner.md" > "$runner"
[ -s "$runner" ] || { echo "FAIL V3.32: no runner block in workflows/system-validation-runner.md"; exit 1; }
case "$(uname -s)" in Darwin) os=macos; other=linux ;; *) os=linux; other=macos ;; esac
fail_case() { echo "FAIL V3.32: $*"; failures=$((failures + 1)); }
# A fixture counter (dash has no RANDOM) and a one-line form of a multi-line value.
seq=0
next_name() { seq=$((seq + 1)); }
one_line() { printf '%s' "$1" | tr '\n' '|' | sed 's/|/ | /g'; }

# $1 = repository: a git repository with one commit, so its snapshot has a HEAD.
new_repo() {
  mkdir -p "$1" && git -C "$1" init -q && printf 'base\n' > "$1/tracked.txt" && git -C "$1" add tracked.txt &&
    git -C "$1" -c user.name=v332 -c user.email=v332@example.invalid commit -qm base
}
# $1 = file, $2 = heading, $3 = block body: appends one fenced sh block.
add_block() { printf '## %s\n%ssh\n%s\n%s\n' "$2" "$fence" "$3" "$fence" >> "$1"; }
# $1 = shell, $2 = runner, $3 = repository, then the runner arguments. Sets out, rc, and left (entries left in the
# runner's TMPDIR, which must be 0: the run directory is always removed).
run_with() {
  rw_shell=$1; rw_runner=$2; rw_repo=$3; shift 3
  next_name; rw_tmp="$fx/tmp.$seq"; mkdir -p "$rw_tmp"
  case "$rw_shell" in
    zsh) out=$(cd "$rw_repo" && TMPDIR="$rw_tmp" zsh --emulate sh "$rw_runner" "$@" 2>&1) ;;
    *) out=$(cd "$rw_repo" && TMPDIR="$rw_tmp" "$rw_shell" "$rw_runner" "$@" 2>&1) ;;
  esac
  rc=$?; left=$(ls -A "$rw_tmp" | wc -l | tr -d ' '); rm -rf "$rw_tmp"
}
has() { printf '%s\n' "$out" | grep -q -- "$1"; }

# Each case takes a shell and a runner and succeeds when the runner behaves as §6.0 says.
# $1 = name, $2 = block body, $3 = expected verdict word, $4 = expected exit, then extra runner arguments.
one_block() {
  ob_name=$1; ob_body=$2; ob_verdict=$3; ob_exit=$4; shift 4
  next_name; r="$fx/case-$ob_name.$seq"; new_repo "$r"; add_block "$r/w.md" "$ob_name" "$ob_body"
  git -C "$r" add w.md && git -C "$r" -c user.name=v332 -c user.email=v332@example.invalid commit -qm w
  run_with "$SHELL_UNDER_TEST" "$RUNNER_UNDER_TEST" "$r" "$@" w.md
  printf '%s\n' "$out" | grep -q "^$ob_verdict #1 " && [ "$rc" -eq "$ob_exit" ] && [ "$left" -eq 0 ]
}
# A limits file must be inside the fixture repository; the case copies it there.
one_block_limits() {
  obl_name=$1; obl_body=$2; obl_verdict=$3; obl_exit=$4; obl_mode=$5; shift 5
  next_name; r="$fx/case-$obl_name.$seq"; new_repo "$r"; add_block "$r/w.md" "$obl_name" "$obl_body"
  printf '%s\n' "$@" > "$r/l.txt"
  git -C "$r" add w.md l.txt && git -C "$r" -c user.name=v332 -c user.email=v332@example.invalid commit -qm w
  if [ "$obl_mode" = offline ]; then set -- --offline; else set --; fi
  run_with "$SHELL_UNDER_TEST" "$RUNNER_UNDER_TEST" "$r" "$@" --limits l.txt w.md
  printf '%s\n' "$out" | grep -q "^$obl_verdict #1 " && [ "$rc" -eq "$obl_exit" ] && [ "$left" -eq 0 ]
}

c_pass()       { one_block pass 'echo informational line' PASS 0; }
c_fail()       { one_block fail 'echo "FAIL something"' FAIL 1; }
c_indented()   { one_block indented 'echo "  FAIL inside a captured probe"' PASS 0; }
c_nv()         { one_block nv 'echo "NOT VERIFIED no input"' 'NOT VERIFIED' 1; }
c_prec_fail_nv() { one_block prec1 'echo "NOT VERIFIED x"; echo "FAIL y"' FAIL 1; }
c_prec_fail_127() { one_block prec2 'echo "FAIL y"; exit 127' FAIL 1; }
c_nf_bash()    { one_block nfb "printf '%s\n' 'b.sh: line 3: helper: command not found'" 'NOT VERIFIED' 1; }
c_nf_dash()    { one_block nfd "printf '%s\n' 'b.sh: 3: helper: not found'" 'NOT VERIFIED' 1; }
c_nf_zsh()     { one_block nfz "printf '%s\n' 'zsh:1: command not found: helper'" 'NOT VERIFIED' 1; }
c_nf_real()    { one_block nfr 'v332_no_such_command_anywhere; exit 0' 'NOT VERIFIED' 1; }
c_nf_mid()     { one_block nfm 'echo "the lookup was not found in the cache, which is expected"' PASS 0; }
c_silent127()  { one_block s127 'exit 127' 'NOT VERIFIED' 1; }
c_silent3()    { one_block s3 'exit 3' FAIL 1; }
c_review()     { one_block review '# runner: review
echo for a human' REVIEW 0 && one_block review_text 'echo "# runner: review"' PASS 0; }
c_limit_any()  { one_block_limits lany 'echo "NOT VERIFIED disk: a"' LIMIT 0 online 'limit any any NOT VERIFIED disk:'; }
c_limit_os()   { one_block_limits los 'echo "NOT VERIFIED disk: a"' LIMIT 0 online "limit $os any NOT VERIFIED disk:" &&
                 one_block_limits lother 'echo "NOT VERIFIED disk: a"' 'NOT VERIFIED' 1 online "limit $other any NOT VERIFIED disk:" &&
                 ! has 'stale limit'; }
c_limit_mode() { one_block_limits moff 'echo "NOT VERIFIED net: a"' LIMIT 0 offline 'limit any offline NOT VERIFIED net:' &&
                 one_block_limits mon 'echo "NOT VERIFIED net: a"' 'NOT VERIFIED' 1 online 'limit any offline NOT VERIFIED net:' &&
                 ! has 'stale limit' &&
                 one_block_limits monl 'echo "NOT VERIFIED net: a"' 'NOT VERIFIED' 1 offline 'limit any online NOT VERIFIED net:' &&
                 ! has 'stale limit'; }
c_stale()      { one_block_limits stale 'echo ok' PASS 1 online 'limit any any NOT VERIFIED never printed' && has '^FAIL stale limit: NOT VERIFIED never printed'; }
c_prec_limits() { one_block_limits prec3 'echo "NOT VERIFIED disk: a"; echo "NOT VERIFIED other"' 'NOT VERIFIED' 1 online 'limit any any NOT VERIFIED disk:'; }
c_limit_exit() { one_block_limits lexit1 'echo "NOT VERIFIED disk: a"; exit 1' 'NOT VERIFIED' 1 online 'limit any any NOT VERIFIED disk:' &&
                 one_block_limits lexit127 'echo "NOT VERIFIED disk: a"; exit 127' 'NOT VERIFIED' 1 online 'limit any any NOT VERIFIED disk:'; }
c_tmpdir()     { one_block tmpdir 'echo x > "$TMPDIR/left-behind"' PASS 0; }
# A malformed limit entry fails the run: an empty prefix would otherwise waive every NOT VERIFIED line.
c_limit_malformed() {
  one_block_limits mal1 'echo "NOT VERIFIED anything"' LIMIT 1 online 'limit any any ' && has '^FAIL malformed limit: ' &&
  one_block_limits mal2 'echo ok' PASS 1 online 'limit mars any NOT VERIFIED x' && has '^FAIL malformed limit: ' &&
  one_block_limits mal3 'echo ok' PASS 1 online 'limit any any something else' && has '^FAIL malformed limit: ' &&
  one_block_limits notentry 'echo ok' PASS 0 online 'limited() {' 'limits of the word' && ! has 'malformed limit' &&
  one_block_limits tabbed 'echo "NOT VERIFIED disk: a"' LIMIT 0 online "$(printf 'limit\tany any NOT VERIFIED disk:')"
}
# A workflow with no sh block is not a pass.
c_zero_blocks() {
  next_name; r="$fx/zero.$seq"; new_repo "$r"; printf '# Nothing to run\n' > "$r/w.md"
  git -C "$r" add w.md && git -C "$r" -c user.name=v332 -c user.email=v332@example.invalid commit -qm w
  run_with "$SHELL_UNDER_TEST" "$RUNNER_UNDER_TEST" "$r" w.md
  [ "$rc" -eq 1 ] && has '^NOT VERIFIED run-blocks: .* has no sh block' && [ "$left" -eq 0 ]
}

# Snapshot: $1 = name, $2 = setup run in the repository, $3 = block body, $4 = expected exit.
snap_case() {
  next_name; r="$fx/snap-$1.$seq"; new_repo "$r"; (cd "$r" && eval "$2")
  add_block "$r/w.md" "$1" "$3"
  # Commit w.md only, so a change the setup staged stays staged.
  git -C "$r" add w.md && git -C "$r" -c user.name=v332 -c user.email=v332@example.invalid commit -qm w -- w.md
  run_with "$SHELL_UNDER_TEST" "$RUNNER_UNDER_TEST" "$r" w.md
  [ "$rc" -eq "$4" ] || return 1
  if [ "$4" -eq 1 ]; then has '^NOT VERIFIED run-blocks: the repository changed'; else ! has 'repository changed'; fi
}
c_snapshot() {
  snap_case tracked ':' 'echo more >> tracked.txt' 1 &&
  snap_case untracked ':' 'echo x > new.txt' 1 &&
  snap_case ignored 'printf "ign/\n" > .gitignore && git add .gitignore && git -c user.name=v332 -c user.email=v332@example.invalid commit -qm i && mkdir ign && echo a > ign/a' 'echo b > ign/b' 1 &&
  snap_case content 'echo a > u.txt' 'echo b >> u.txt' 1 &&
  snap_case dsstore ':' 'echo x > .DS_Store' 0 &&
  snap_case commit ':' 'git -c user.name=v332 -c user.email=v332@example.invalid commit -q --allow-empty -m extra' 1 &&
  snap_case tag ':' 'git tag v332-tag' 1 &&
  snap_case config ':' 'git config v332.key 1' 1 &&
  snap_case reflog ':' 'git reset -q --hard HEAD' 1 &&
  snap_case hook ':' 'printf "%s\\n" "#!/bin/sh" > .git/hooks/pre-commit' 1 &&
  snap_case info ':' 'echo extra >> .git/info/exclude' 1 &&
  snap_case hooklink ':' 'ln -s /bin/sh .git/hooks/pre-push' 1 &&
  snap_case hookmode 'printf "%s\\n" "#!/bin/sh" > .git/hooks/h1' 'chmod +x .git/hooks/h1' 1 &&
  snap_case worktree ':' 'git worktree add --detach "$TMPDIR/wt" HEAD >/dev/null 2>&1' 1 &&
  snap_case remodified 'echo once >> tracked.txt' 'echo twice >> tracked.txt' 1 &&
  snap_case restaged 'echo once >> tracked.txt && git add tracked.txt' 'echo twice >> tracked.txt && git add tracked.txt' 1
}

# Usage errors exit 2 and create nothing. $1 = arguments, run from a fixture repository.
usage_case() {
  run_with "$SHELL_UNDER_TEST" "$RUNNER_UNDER_TEST" "$ur" "$@"
  [ "$rc" -eq 2 ] && [ "$left" -eq 0 ]
}
c_usage() {
  next_name; ur="$fx/usage.$seq"; new_repo "$ur"; add_block "$ur/w.md" u 'echo ok'; printf '# none\n' > "$ur/l.txt"
  ln -s w.md "$ur/link.md"; mkdir -p "$ur-x"; printf '# none\n' > "$ur-x/l.txt"
  mkdir -p "$fx/outside"; printf '# x\n' > "$fx/outside/w.md"
  usage_case && usage_case --bogus w.md && usage_case link.md && usage_case "$fx/outside/w.md" &&
    usage_case --limits "$ur-x/l.txt" w.md && usage_case --limits "../$(basename "$ur")-x/l.txt" w.md &&
    usage_case w.md --limits
}

# 6.1 offline branch, on a copy of the real block with a curl stub that records its calls.
c_offline() {
  next_name; r="$fx/offline.$seq"; new_repo "$r"; mkdir -p "$r/references" "$fx/bin"
  printf '%s\n' '- Docs: https://example.invalid/docs' > "$r/references/official-documentation.md"
  printf '%s\n' '#!/bin/sh' 'echo "$*" >> "$V332_CALLS"' 'printf 200' > "$fx/bin/curl"; chmod +x "$fx/bin/curl"
  awk -v f="$fence" '$0 == f "sh" {inb = 1; body = ""; next} inb && $0 == f {inb = 0; if (body ~ /URL check: offline run/) {printf "%s", body; exit}; next} inb {body = body $0 "\n"}' \
    "$root/workflows/system-validation.md" > "$fx/b61.sh"
  [ -s "$fx/b61.sh" ] || return 1
  add_block "$r/w.md" "6.1 URL" "$(cat "$fx/b61.sh")"
  git -C "$r" add -A && git -C "$r" -c user.name=v332 -c user.email=v332@example.invalid commit -qm w
  V332_CALLS="$fx/calls.off"; export V332_CALLS; : > "$V332_CALLS"
  saved_path=$PATH; PATH="$fx/bin:$PATH"; run_with "$SHELL_UNDER_TEST" "$RUNNER_UNDER_TEST" "$r" --offline w.md; PATH=$saved_path
  has '^  NOT VERIFIED 6.1 URL check: offline run' && [ ! -s "$fx/calls.off" ] || return 1
  # An inherited AIE_OFFLINE=1 (a nested run) must not make an online run offline.
  V332_CALLS="$fx/calls.on"; export V332_CALLS; : > "$V332_CALLS"; AIE_OFFLINE=1; export AIE_OFFLINE
  saved_path=$PATH; PATH="$fx/bin:$PATH"; run_with "$SHELL_UNDER_TEST" "$RUNNER_UNDER_TEST" "$r" w.md; PATH=$saved_path
  unset AIE_OFFLINE
  has '^PASS #1 ' && [ -s "$fx/calls.on" ]
}

# Interruption: INT to the runner's process group, as Ctrl-C sends it. The block's own trap must fire (V3.31 needs
# it), the runner must exit 1, and nothing may remain. The test releases the block itself right after the signal, and
# a 10-second guard per run turns a hang into a FAIL.
c_interrupt() {
  next_name; r="$fx/int.$seq"; new_repo "$r"; D="$fx/intd.$seq"; mkdir -p "$D"; mkfifo "$D/ready" "$D/hold"; export D
  add_block "$r/w.md" interrupt 'echo $$ > "$D/blockpid"; trap '\''echo caught-int >> "$D/sig"; exit 0'\'' INT
echo go > "$D/ready"; cat "$D/hold" >/dev/null'
  git -C "$r" add w.md && git -C "$r" -c user.name=v332 -c user.email=v332@example.invalid commit -qm w
  it="$D/tmp"; mkdir -p "$it"
  case "$SHELL_UNDER_TEST" in zsh) set -- zsh --emulate sh ;; *) set -- "$SHELL_UNDER_TEST" ;; esac
  (cd "$r" && TMPDIR="$it" exec perl -e '$SIG{INT} = $SIG{QUIT} = "DEFAULT"; setpgrp(0, 0); exec @ARGV' "$@" "$RUNNER_UNDER_TEST" w.md) >/dev/null 2>&1 &
  rp=$!; echo "$rp" >> "$fx/pids"
  perl -e 'sleep 10; for my $f (@ARGV) { open(my $h, ">", $f) and print $h "guard\n" }' "$D/ready" "$D/hold" 2>/dev/null &
  g=$!; echo "$g" >> "$fx/pids"
  read -r tok < "$D/ready"
  kill -INT -"$rp" 2>/dev/null
  ( printf x > "$D/hold" ) 2>/dev/null &
  w=$!
  wait "$rp"; irc=$?
  kill "$w" "$g" 2>/dev/null; wait "$w" 2>/dev/null; wait "$g" 2>/dev/null
  bp=$(cat "$D/blockpid" 2>/dev/null)
  alive=no; [ -n "$bp" ] && kill -0 "$bp" 2>/dev/null && { alive=yes; kill "$bp" 2>/dev/null; }
  ileft=$(ls -A "$it" | wc -l | tr -d ' ')
  [ "$tok" = go ] && [ "$irc" -eq 1 ] && grep -q caught-int "$D/sig" 2>/dev/null && [ "$alive" = no ] && [ "$ileft" -eq 0 ]
}

# §6.3 prints a planted temporary path as a FAIL line (the path is built at run time, so this block holds none).
portability_case() {
  next_name; r="$fx/port.$seq"; mkdir -p "$r/references" "$r/workflows" "$r/skills" "$r/commands"
  printf 'write to /%s/x.log\n' "tmp" > "$r/references/planted.md"
  (cd "$r" && sh "$1") 2>&1 | grep -q '^FAIL portability: references/'
}
awk -v f="$fence" '$0 == f "sh" {inb = 1; body = ""; next} inb && $0 == f {inb = 0; if (body ~ /FAIL portability: /) {printf "%s", body; exit}; next} inb {body = body $0 "\n"}' \
  "$root/workflows/system-validation.md" > "$fx/b63.sh"
if ! portability_case "$fx/b63.sh"; then fail_case "§6.3 did not print the planted temporary path as a FAIL line"; fi
sed 's/FAIL portability: /  /' "$fx/b63.sh" > "$fx/b63-mutant.sh"
if cmp -s "$fx/b63.sh" "$fx/b63-mutant.sh"; then fail_case "the §6.3 prefix mutation did not apply"
elif portability_case "$fx/b63-mutant.sh"; then fail_case "the §6.3 check without its FAIL prefix was not detected"; fi

cases='c_pass c_fail c_indented c_nv c_prec_fail_nv c_prec_fail_127 c_nf_bash c_nf_dash c_nf_zsh c_nf_real c_nf_mid c_silent127 c_silent3 c_review c_limit_any c_limit_os c_limit_mode c_stale c_prec_limits c_limit_exit c_tmpdir c_limit_malformed c_zero_blocks c_snapshot c_usage c_offline c_interrupt'
shells='sh'
for s in dash bash zsh; do
  if command -v "$s" >/dev/null 2>&1; then shells="$shells $s"; else echo "NOT VERIFIED V3.32: $s is not available, its cases were not run"; fi
done
RUNNER_UNDER_TEST=$runner
for SHELL_UNDER_TEST in $shells; do
  for c in $cases; do "$c" || fail_case "$c under $SHELL_UNDER_TEST: $(one_line "${out:-<no output>}") (exit ${rc:-?})"; done
done

# Mutants: each is a broken copy of the runner that the named case must report.
SHELL_UNDER_TEST=sh
detected=0; mutants=0
while read -r name case program; do
  [ -n "$name" ] || continue
  mutants=$((mutants + 1))
  sed "$program" "$runner" > "$fx/mutant.sh"
  if cmp -s "$runner" "$fx/mutant.sh"; then fail_case "mutant $name: the mutation did not apply"; continue; fi
  RUNNER_UNDER_TEST="$fx/mutant.sh"
  if "$case"; then fail_case "mutant $name was not detected by $case"; else detected=$((detected + 1)); fi
done <<'MUTANTS'
fail-rule c_fail /if grep -q '^FAIL' "\$out"; then echo FAIL; return; fi/d
not-found-rule c_nf_bash s/if grep -qE 'command not found\$|: not found\$|: command not found: ' "\$out"; then/if false; then/
not-found-anchor c_nf_mid s/'command not found\$|: not found\$|: command not found: '/'not found'/
not-verified-rule c_nv s/if grep -q '^NOT VERIFIED' "\$out"; then/if false; then/
limit-exit c_limit_exit s/\[ "\$all" -eq 1 \] && \[ "\$2" -eq 0 \]/[ "$all" -eq 1 ]/
exit-126-127 c_silent127 /126|127) echo 'NOT VERIFIED'; return ;;/d
silent-exit c_silent3 s/\*) echo FAIL; return ;;/*) ;;/
reordered c_prec_fail_nv s/if grep -q '^FAIL' "\$out"; then echo FAIL;/if grep -q '^FAIL' "$out" \&\& ! grep -q '^NOT VERIFIED' "$out"; then echo FAIL;/
review-as-pass c_review s/echo REVIEW; else/echo PASS; else/
review-fails c_review s/REVIEW) sed 's\/^\/  | \/' "\$run\/b\$n.out" ;;/REVIEW) bad=1 ;;/
stale-rule c_stale s/^  stale_limits$/  :/
os-mode-filter c_limit_os s/if ((o == os || o == "any") && (m == mode || m == "any")) print line/print line/
mode-filter c_limit_mode s/(m == mode || m == "any")/1/
snapshot c_snapshot s/if \[ "\$(repository_state | cksum)" != "\$before" \]; then/if false; then/
ignored-content c_snapshot s/ls-files --others 2>/ls-files --others --exclude-standard 2>/
dsstore-filter c_snapshot s/ | grep -v '\\.DS_Store\$'//g
int-trap c_interrupt /trap 'chmod -R u+rwx "\$run" 2>\/dev\/null; rm -rf "\$run"; exit 1' INT TERM HUP/d
background-block c_interrupt s/( cd "\$root" && sh "\$run\/b\$n.sh" ) > "\$run\/b\$n.out" 2>&1$/( cd "$root" \&\& sh "$run\/b$n.sh" ) > "$run\/b$n.out" 2>\&1 \& wait $!/
stderr-dropped c_nf_real s/( cd "\$root" && sh "\$run\/b\$n.sh" ) > "\$run\/b\$n.out" 2>&1$/( cd "$root" \&\& sh "$run\/b$n.sh" ) > "$run\/b$n.out"/
tmpdir-export c_tmpdir s/TMPDIR="\$run\/tmp"; export TMPDIR/:/
symlink-check c_usage s/ || \[ -L "\$path" \]//
prefix-check c_usage s#"\$2"/\*) return 0#"$2"*) return 0#
mktemp-first c_usage s/^  parse_args "\$@"$/  mktemp -d "${TMPDIR:-\/tmp}\/early.XXXXXX" >\/dev\/null; parse_args "$@"/
offline-export c_offline s/then AIE_OFFLINE=1; export AIE_OFFLINE; else/then :; else/
offline-inherited c_offline s/else unset AIE_OFFLINE; fi/else :; fi/
malformed-rule c_limit_malformed s/^  malformed_limits > "\$run\/malformed"; .*$/  :/
entry-word c_limit_malformed s/\/^limit(\[ \\t\]|\$)\/ {/\/^limit\/ {/
zero-blocks c_zero_blocks s/\[ "\$count" -gt 0 \] || { echo/true || { echo/
config-line c_snapshot /cksum < "\$gd\/config"/d
hooks-info c_snapshot /find "\$gd\/hooks" "\$gd\/info"/d
link-mode c_snapshot s/\\( -type f -o -type l \\) -exec ls -ld {} \\; -exec cksum/-type f -exec cksum/
worktree-line c_snapshot /git -C "\$root" worktree list --porcelain/d
diff-line c_snapshot /^  git -C "\$root" diff 2>/d
cached-line c_snapshot /^  git -C "\$root" diff --cached 2>/d
reflog-line c_snapshot /git -C "\$root" reflog -n 3/d
tab-entry c_limit_malformed s/\/^limit\[ \\t\]\/ {/\/^limit \/ {/
refs-line c_snapshot /git -C "\$root" for-each-ref/d
head-lines c_snapshot /git -C "\$root" rev-parse HEAD 2>/d;/symbolic-ref -q --short HEAD/d;/git -C "\$root" for-each-ref/d;/git -C "\$root" reflog -n 3/d
MUTANTS

[ "$mutants" -eq 38 ] || fail_case "the mutant table holds $mutants mutants, not 38"
printf 'V3.32 probe: shells=%s mutants detected=%s of %s\n' "$shells" "$detected" "$mutants"
[ "$failures" -eq 0 ] && echo "V3.32 PASS" || echo "V3.32 FAIL"
[ "$failures" -eq 0 ]
```

- V3.33 a read-only agent claims no gate it cannot run. A canonical agent with
  `readOnly: true` has no shell, so it returns the gate commands with their pass
  criteria and evaluates the gate output its caller supplies; it never returns gate
  results of its own. The check reads those agents,
  `references/team-execution-protocol.md`, and `manifests/skill-seniority@1.md`,
  removes Markdown emphasis (`*`, `_`), joins each paragraph into one line, and splits
  it into sentences at `. ` and into table cells at `|`. A sentence that holds, case
  ignored, `return gate results`, `gate results with`, `executes the applicable gates`,
  `writes behavior-first regression coverage`, `gate execution`, or `gates green` is
  reported, unless the same sentence says `you do not own` (the scope statement of
  `agents/reviewer-pr.md`). Each control is one wording that these files held before
  F1 (`b78ee69`), or a form of it the normalization must still catch, and it must be
  reported; the exempt sentence and a compliant wording must not (R-215).

```sh
if [ -n "${ZSH_VERSION:-}" ]; then emulate sh; fi
root="$(cd "${1:-.}" && pwd)"
failures=0
for cmd in awk grep sed mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.33: $cmd is not available, no file was read"; exit 2; }
done
fx=$(mktemp -d "${TMPDIR:-/tmp}/v333.XXXXXX") || { echo "NOT VERIFIED V3.33: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
fail_case() { echo "FAIL V3.33: $*"; failures=1; }

# $1 = file: prints "<file>: <sentence>" for each sentence that claims a gate.
gate_claims() {
  awk 'BEGIN { RS = "" } { gsub(/\n/, " "); gsub(/[*_]/, ""); print }' "$1" | awk -v f="$1" '
    {
      n = split($0, part, /\. |\|/)
      for (i = 1; i <= n; i++) {
        l = tolower(part[i])
        if (index(l, "you do not own")) continue
        if (l ~ /return gate results|gate results with|executes the applicable gates|writes behavior-first regression coverage|gate execution|gates green/)
          print f ": " part[i]
      }
    }'
}

grep -l '^  readOnly: true$' "$root"/agents/*.md > "$fx/targets" 2>/dev/null
[ -s "$fx/targets" ] || { echo "NOT VERIFIED V3.33: no canonical agent declares readOnly: true"; exit 2; }
printf '%s\n' "$root/references/team-execution-protocol.md" "$root/manifests/skill-seniority@1.md" >> "$fx/targets"
while IFS= read -r target; do
  if [ -f "$target" ]; then gate_claims "$target"; else echo "$target: the file is missing"; fi
done < "$fx/targets" > "$fx/claims"
while IFS= read -r claim; do fail_case "$claim"; done < "$fx/claims"
printf 'V3.33 probe: files=%s claims=%s\n' "$(wc -l < "$fx/targets" | tr -d ' ')" "$(wc -l < "$fx/claims" | tr -d ' ')"

# Controls: one fixture per line of the table; "claim" must be reported, "clean" must not.
detected=0
controls=0
while IFS='|' read -r want name text; do
  [ -n "$name" ] || continue
  controls=$((controls + 1))
  printf '%b\n' "$text" > "$fx/c-$name.md"
  if [ -n "$(gate_claims "$fx/c-$name.md")" ]; then got=claim; else got=clean; fi
  if [ "$got" = "$want" ]; then detected=$((detected + 1)); else fail_case "control $name gave $got, expected $want"; fi
done <<'CONTROLS'
claim|backend|5. `validate` · `staff-reviewer` — load `testing-strategy` and\n   `engineering-review`; return gate results with command output and findings\n   by severity against SRP, OCP, LSP, ISP and DIP. An applicable `NOT VERIFIED`\n   blocks.
claim|data|5. `validate` · `staff-reviewer` — load `database-engineering` for the\n   migration and index checks; return gate results, both deployment-order\n   outcomes and findings by severity. An applicable `NOT VERIFIED` blocks.
claim|devops|5. `validate` · `staff-reviewer` — load `security-review` for the pipeline\n   controls; return gate results, the approval/digest comparison and findings\n   by severity. An applicable `NOT VERIFIED` blocks.
claim|frontend|5. `validate` · `staff-reviewer` — load `accessibility`, `core-web-vitals`,\n   `seo` and `performance` as applicable. Return gate results with measured\n   before-and-after evidence and findings by severity; an applicable\n   `NOT VERIFIED` blocks.
claim|mobile|5. `validate` · `staff-reviewer` — load `testing-strategy` and `accessibility`;\n   return gate results with rendered RTL assertions where applicable and\n   findings by severity. An applicable `NOT VERIFIED` blocks.
claim|protocol-role|\0174 `staff-reviewer` \0174 Evidence-based findings and gate execution \0174 Editing the code it reviews \0174
claim|protocol-validate|\0174 5 Validate \0174 `validate` \0174 `staff-reviewer` \0174 Change set exists \0174 Gate results with evidence and findings by severity \0174
claim|protocol-deliver|\0174 6 Deliver \0174 `deliver` \0174 `tech-lead` \0174 Gates green \0174 Copy-ready delivery content and returned checklist \0174
claim|manifest-tdd|\0174 test-driven-development \0174 staff-reviewer \0174 validate \0174 Writes behavior-first regression coverage. \0174
claim|manifest-testing|\0174 testing-strategy \0174 staff-reviewer \0174 validate \0174 Selects and executes the applicable gates. \0174
claim|emphasis|Return **gate** _results_ with the command output.
claim|wrapped|Return gate\nresults with the command output.
claim|mixed|You do not own the audit. Return gate results with the command output.
clean|exempt|You do **not** own architecture selection, the mechanical\ncompliance sweep, gate execution as an independent verifier, or PR writing.
clean|compliant|Return the gate commands to run with their pass criteria, and evaluate the gate output the caller supplies.
CONTROLS
printf 'V3.33 probe: controls detected=%s of %s\n' "$detected" "$controls"
[ "$controls" -eq 15 ] || fail_case "the control table holds $controls controls, not 15"
[ "$failures" -eq 0 ] && echo "V3.33 PASS" || echo "V3.33 FAIL"
[ "$failures" -eq 0 ]
```

- V3.34 the agent classes of `schemas/subagent-contract.md`. The block extracts
  `parse_canonical` and `gate_class` from the bootstrap block of
  `workflows/bootstrap.md` and runs them in a subshell. Every canonical agent of
  `agents/` (an agent with the `ai-engineering.subagent.v1` schema) must pass the
  gate. One table holds a fixture per class that must pass and one per rule that
  must be rejected: a tool outside the class (a reader with `shell` or `edit`, a
  writer with `shell`, a web tool, `skill`, or `delegate`, a runner with `edit`,
  `write`, or a web tool, a state-writer with `edit` or `shell`), a missing
  required tool, `readOnly` that does not match the class, a `scope` that does
  not match the class, an `editSurface` that is missing for a writer or present
  on another class, and an unknown class. A rejection is the status 1 of the
  gate, never a failed parse. Each of eight mutations of the extracted gate
  (accept an unknown class, skip the tool check, skip the required tool, skip
  `readOnly`, skip `scope`, skip the edit surface, accept an edit surface on any
  class, let a writer list `shell`) must change at least one fixture result. The
  contract must name the classes `reader`, `writer`, `runner`, and `state-writer`,
  the invariant `editSurface: caller-declared`, and the reasons `partial`,
  `blocked`, and `needs-surface` with the rule that a reason comes only with
  `DETENIDO` (R-216).

```sh
if [ -n "${ZSH_VERSION:-}" ]; then emulate sh; fi
root="$(cd "${1:-.}" && pwd)"
failures=0
for cmd in awk grep sed mktemp cmp sh; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.34: $cmd is not available, no file was read"; exit 2; }
done
fx=$(mktemp -d "${TMPDIR:-/tmp}/v334.XXXXXX") || { echo "NOT VERIFIED V3.34: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
fail_case() { echo "FAIL V3.34: $*"; failures=1; }

awk '/^## The block$/{s=1;next} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' \
  "$root/workflows/bootstrap.md" > "$fx/block.sh"
[ -s "$fx/block.sh" ] || { echo "NOT VERIFIED V3.34: the bootstrap block could not be extracted"; exit 2; }
extract_fn() { awk -v n="$1" '$0 ~ "^    " n "\\(\\) \\{$" {f=1} f{print} f && /^    }$/ {exit}' "$2"; }
extract_fn parse_canonical "$fx/block.sh" > "$fx/parse.fn"
extract_fn gate_class "$fx/block.sh" > "$fx/gate.fn"
{ [ -s "$fx/parse.fn" ] && [ -s "$fx/gate.fn" ]; } \
  || { echo "NOT VERIFIED V3.34: parse_canonical or gate_class could not be extracted"; exit 2; }
mkdir -p "$fx/work" || { echo "NOT VERIFIED V3.34: mkdir failed"; exit 2; }

# run_gate <gate-function-file> <definition>: prints pass, reject, or error.
run_gate() {
  ( work="$fx/work"
    . "$fx/parse.fn"; . "$1"
    parse_canonical "$2" || { echo error; exit 0; }
    if gate_class; then echo pass; else
      [ -n "$PC_GATE_WHY" ] && echo reject || echo error
    fi )
}
# mkdef <file> <class> <tools> <readOnly> <scope> <editSurface>: "-" means absent.
mkdef() {
  { printf '%s\n' '---' 'schema: ai-engineering.subagent.v1' 'id: fx-class' 'name: Fixture' 'description: fixture' 'mode: underneath'
    [ "$2" = "-" ] || printf '%s\n' "class: $2"
    printf '%s\n' 'tools:'
    for t in $3; do printf '%s\n' "  - $t"; done
    printf '%s\n' 'invariants:' "  readOnly: $4"
    [ "$5" = "-" ] || printf '%s\n' "  scope: $5"
    [ "$6" = "-" ] || printf '%s\n' "  editSurface: $6"
    printf '%s\n' '---' '' '# Fixture' 'intro.'; } > "$1"
}

# Every canonical agent of the catalog passes the gate.
agents_n=0
for a in "$root"/agents/*.md; do
  grep -q '^schema: ai-engineering.subagent.v1$' "$a" || continue
  agents_n=$((agents_n + 1))
  [ "$(run_gate "$fx/gate.fn" "$a")" = pass ] || fail_case "$(basename "$a") is rejected by the class gate"
done
[ "$agents_n" -gt 0 ] || fail_case "no canonical agent was found in agents/"
printf 'V3.34 probe: canonical agents=%s\n' "$agents_n"

# Fixtures: want | name | class | tools | readOnly | scope | editSurface.
cat > "$fx/cases" <<'CASES'
pass|reader-default|-|read grep glob webfetch websearch skill|true|target-project|-
pass|reader-explicit|reader|read grep|true|evidence-only|-
pass|writer|writer|read grep glob edit write|false|target-project|caller-declared
pass|runner|runner|read grep glob shell|false|target-project|-
pass|state-writer|state-writer|read write|false|evidence-only|-
reject|reader-shell|-|read grep shell|true|target-project|-
reject|reader-edit|-|read edit|true|target-project|-
reject|reader-delegate|-|read delegate|true|target-project|-
reject|reader-not-readonly|-|read grep|false|target-project|-
reject|writer-shell|writer|read grep glob edit write shell|false|target-project|caller-declared
reject|writer-web|writer|read grep glob edit write webfetch|false|target-project|caller-declared
reject|writer-skill|writer|read grep glob edit write skill|false|target-project|caller-declared
reject|writer-delegate|writer|read grep glob edit write delegate|false|target-project|caller-declared
reject|writer-no-surface|writer|read grep glob edit write|false|target-project|-
reject|writer-readonly|writer|read grep glob edit write|true|target-project|caller-declared
reject|writer-scope|writer|read grep glob edit write|false|evidence-only|caller-declared
reject|writer-missing-write|writer|read grep glob edit|false|target-project|caller-declared
reject|runner-edit|runner|read grep glob shell edit|false|target-project|-
reject|runner-write|runner|read grep glob shell write|false|target-project|-
reject|runner-web|runner|read grep glob shell webfetch|false|target-project|-
reject|runner-skill|runner|read grep glob shell skill|false|target-project|-
reject|runner-scope|runner|read grep glob shell|false|evidence-only|-
reject|runner-surface|runner|read grep glob shell|false|target-project|caller-declared
reject|runner-missing-shell|runner|read grep glob|false|target-project|-
reject|state-writer-edit|state-writer|read write edit|false|evidence-only|-
reject|state-writer-shell|state-writer|read write shell|false|evidence-only|-
reject|state-writer-scope|state-writer|read write|false|target-project|-
reject|state-writer-surface|state-writer|read write|false|evidence-only|caller-declared
reject|reader-surface|-|read grep|true|target-project|caller-declared
reject|unknown-class|admin|read|true|target-project|-
CASES
cases_n=0
# run_cases <gate-function-file>: prints the number of fixtures with a wrong result.
run_cases() {
  wrong=0
  while IFS='|' read -r want name cls tools ro sc es; do
    [ -n "$name" ] || continue
    mkdef "$fx/def.md" "$cls" "$tools" "$ro" "$sc" "$es"
    got=$(run_gate "$1" "$fx/def.md")
    [ "$got" = "$want" ] || { [ -n "$2" ] || fail_case "fixture $name gave $got, expected $want"; wrong=$((wrong + 1)); }
  done < "$fx/cases"
  echo "$wrong"
}
cases_n=$(grep -c . "$fx/cases")
base_wrong=$(run_cases "$fx/gate.fn" "")
printf 'V3.34 probe: fixtures=%s wrong=%s\n' "$cases_n" "$base_wrong"
[ "$cases_n" -eq 30 ] || fail_case "the fixture table holds $cases_n fixtures, not 30"

# Mutations of the extracted gate: each must change at least one fixture result.
detected=0; controls=0
mutate_gate() { # <name> <sed expression>
  sed "$2" "$fx/gate.fn" > "$fx/gate-$1.fn"
  if cmp -s "$fx/gate.fn" "$fx/gate-$1.fn"; then fail_case "mutation $1 changed nothing"; return 1; fi
  controls=$((controls + 1))
  w=$(run_cases "$fx/gate-$1.fn" quiet)
  if [ "$w" -gt 0 ]; then detected=$((detected + 1)); else fail_case "mutation $1 was not detected"; fi
}
mutate_gate unknown-class 's/\*) PC_GATE_WHY="unknown class \$_cls"; return 1 ;;/*) _allow=" read "; _need=""; _ro="true"; _sc="" ;;/'
mutate_gate no-tool-check '/for _t in \$PC_TOOLS; do/,/^      done$/d'
mutate_gate no-required-tool 's/printf .%s\\n. "\$PC_TOOLS" | grep -qx "\$_t" ||/true ||/'
mutate_gate no-readonly 's/\[ "\$PC_READONLY" = "\$_ro" \] ||/true ||/'
mutate_gate no-scope 's/if \[ -n "\$_sc" \] \&\& \[ "\$PC_SCOPE" != "\$_sc" \]; then/if false; then/'
mutate_gate no-surface 's/\[ "\$PC_EDITSURFACE" = "caller-declared" \] ||/true ||/'
mutate_gate surface-anywhere 's/elif \[ -n "\$PC_EDITSURFACE" \]; then/elif false; then/'
mutate_gate writer-shell 's/writer) _allow=" read grep glob edit write "/writer) _allow=" read grep glob edit write shell "/'
printf 'V3.34 probe: mutations detected=%s of %s\n' "$detected" "$controls"
[ "$controls" -eq 8 ] || fail_case "the mutation table ran $controls mutations, not 8"

# The contract names the classes, the edit surface, and the reasons.
c="$root/schemas/subagent-contract.md"
for w in '`reader`' '`writer`' '`runner`' '`state-writer`' 'editSurface' 'caller-declared' '`partial`' '`blocked`' '`needs-surface`'; do
  grep -Fq "$w" "$c" || fail_case "schemas/subagent-contract.md does not name $w"
done
grep -Fq 'only together with `DETENIDO`' "$c" || fail_case "the contract does not say that a reason comes only with DETENIDO"
[ "$failures" -eq 0 ] && echo "V3.34 PASS" || echo "V3.34 FAIL"
[ "$failures" -eq 0 ]
```

- V3.35 the routing data and the client sets. The block reads the registry, the
  seniority manifest, the trigger manifest, `agents/`, the contract, and the team
  protocol, and reports one line per defect: a skill on disk that the registry or
  the seniority manifest lacks (or the reverse), a `skillCount` that differs from
  the skills on disk, a registry target or trigger delegate that is not an agent,
  a skill or trigger `load` entry outside the `context.skills` ceiling of the
  agent that carries it, a `triggerCount` that differs from the table, the `tdd`
  trigger not placed before `testing`, a `testing` trigger that loads
  `test-driven-development`, client sets that differ from 11 (Claude: every
  agent), 9 (OpenCode: every agent except a `writer` or `runner`) and the 5
  readers `architect explore planner reviewer reviewer-pr` (Codex), a new agent
  whose `name` differs from its `id`, a reason that is missing from the contract
  or the protocol table, an agent that lists an unknown reason, and
  `needs-surface` outside class `writer`. It also reports a dispatch rule
  (delegation, parallel, edit surface, test-first) missing from the protocol,
  `agents/orchestrator.md` or `agents/coder.md`; a dispatching surface
  (orchestrator, coder, the protocol, or the Delegated work step of
  `workflows/session-resilience.md`) that does not record the delegation reason
  on the dispatch line or does not name `required-review`; a test-first scenario whose RED
  run passes at once and that the protocol does not end `DETENIDO` with
  `reason: blocked`; and a catalog table in `references/subagent-projection.md`
  that does not list every agent or does not mark exactly `orchestrator`,
  `coder`, `explore` and `external-auditor` as main. Twenty-three controls, each a
  copy of the routing data with one of these defects, must be reported (R-217).

```sh
if [ -n "${ZSH_VERSION:-}" ]; then emulate sh; fi
root="$(cd "${1:-.}" && pwd)"
failures=0
for cmd in awk grep sed mktemp sort comm cp mv; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.35: $cmd is not available, no file was read"; exit 2; }
done
fx=$(mktemp -d "${TMPDIR:-/tmp}/v335.XXXXXX") || { echo "NOT VERIFIED V3.35: mktemp failed"; exit 2; }
trap 'rm -rf "$fx"' EXIT
fail_case() { echo "FAIL V3.35: $*"; failures=1; }

# $1 = agent file; prints the skills of its context.skills ceiling, one per line.
ceiling() { awk '/^---$/{n++; next} n!=1{next} /^  skills:/{s=1; next} s && /^    - /{print $2; next} s{exit}' "$1"; }
# $1 = agent file, $2 = top-level key; prints its value.
topkey() { awk -v k="$2" '/^---$/{n++; next} n==1 && $1==k":"{sub(/^[^ ]+ /, ""); print; exit}' "$1"; }
# $1 = markdown file with a table; prints its rows as the cells separated by a tab, without header rows.
rows() { awk -F'|' '/^\| /{ if ($2 ~ /^ (id|skill) /) next; out=""; for (i = 2; i < NF; i++) { c=$i; gsub(/^ +| +$/, "", c); out = out (i > 2 ? "\t" : "") c } print out }' "$1"; }
v1() { grep -q '^schema: ai-engineering.subagent.v1$' "$1"; }

# $1 = repository root; prints one line per defect of the routing data and of the client sets.
check() {
  r="$1"
  reg="$r/manifests/skill-registry@1.md"; sen="$r/manifests/skill-seniority@1.md"; trg="$r/manifests/skill-triggers@1.md"
  ( cd "$r/skills" && for d in */; do printf '%s\n' "${d%/}"; done ) | sort > "$fx/skills.txt"
  rows "$reg" | awk -F'\t' '{print $1}' | sort > "$fx/reg.txt"
  rows "$sen" | awk -F'\t' '{print $1}' | sort > "$fx/sen.txt"
  comm -3 "$fx/skills.txt" "$fx/reg.txt" | sed 's/^[[:space:]]*/registry and skills differ: /'
  comm -3 "$fx/skills.txt" "$fx/sen.txt" | sed 's/^[[:space:]]*/seniority and skills differ: /'
  n=$(wc -l < "$fx/skills.txt" | tr -d ' ')
  for f in "$reg" "$sen"; do
    c=$(awk '/^---$/{k++; next} k==1 && /^skillCount:/{print $2}' "$f")
    [ "$c" = "$n" ] || echo "skillCount of ${f##*/} is $c, skills on disk $n"
  done
  # a registry target names an agent that exists, and a v1 agent lists the skill in its ceiling
  rows "$reg" | while IFS="$(printf '\t')" read -r sid target rest; do
    case "$target" in
      subagent:*) a=${target#subagent:}
        if [ ! -f "$r/agents/$a.md" ]; then echo "registry: $sid targets the missing agent $a"
        elif v1 "$r/agents/$a.md" && ! ceiling "$r/agents/$a.md" | grep -qx "$sid"; then echo "registry: $sid is not in the ceiling of $a"; fi ;;
    esac
  done
  # a trigger delegates to an agent that exists, its load set is inside the delegate ceiling, its count and order hold
  tn=$(rows "$trg" | wc -l | tr -d ' ')
  tc=$(awk '/^---$/{k++; next} k==1 && /^triggerCount:/{print $2}' "$trg")
  [ "$tc" = "$tn" ] || echo "triggerCount is $tc, the table holds $tn triggers"
  rows "$trg" | while IFS="$(printf '\t')" read -r tid match prof load deleg lens mode flags; do
    [ "$deleg" = root ] && continue
    if [ ! -f "$r/agents/$deleg.md" ]; then echo "trigger $tid delegates to the missing agent $deleg"; continue; fi
    v1 "$r/agents/$deleg.md" || continue
    ceiling "$r/agents/$deleg.md" > "$fx/ceil.txt"
    printf '%s\n' "$load" | tr ',' '\n' | sed 's/^ *//; s/ *$//' | while read -r l; do
      [ -n "$l" ] && [ "$l" != "—" ] || continue
      grep -qx "$l" "$fx/ceil.txt" || echo "trigger $tid loads $l outside the ceiling of $deleg"
    done
  done
  ti=$(rows "$trg" | awk -F'\t' '$1=="tdd"{print NR}'); te=$(rows "$trg" | awk -F'\t' '$1=="testing"{print NR}')
  { [ -n "$ti" ] && [ -n "$te" ] && [ "$ti" -lt "$te" ]; } || echo "the tdd trigger does not come before the testing trigger"
  rows "$trg" | awk -F'\t' '$1=="testing" && $4 ~ /test-driven-development/{print "the testing trigger loads test-driven-development"}'
  # the client sets follow the classes
  cl=""; oc=""; cx=""
  for f in "$r"/agents/*.md; do
    id=${f##*/}; id=${id%.md}; cl="$cl $id"
    if v1 "$f"; then
      c=$(topkey "$f" class); c=${c:-reader}
      case "$c" in writer|runner) ;; *) oc="$oc $id" ;; esac
      [ "$c" = reader ] && cx="$cx $id"
    else oc="$oc $id"; fi
  done
  [ "$(printf '%s\n' $cl | wc -l | tr -d ' ')" = 11 ] || echo "Claude set is not 11:$cl"
  [ "$(printf '%s\n' $oc | wc -l | tr -d ' ')" = 9 ] || echo "OpenCode set is not 9:$oc"
  [ "$(printf '%s\n' $cx | sort | tr '\n' ' ')" = "architect explore planner reviewer reviewer-pr " ] || echo "Codex set is not the 5 readers:$cx"
  # a new agent is named by its id, and the reasons agree across the contract, the protocol, and the agents
  for a in planner architect implementer verifier reviewer; do
    [ "$(topkey "$r/agents/$a.md" name)" = "$a" ] || echo "agent $a has a name that differs from its id"
  done
  for reason in partial blocked needs-surface; do
    grep -q "\`$reason\`" "$r/schemas/subagent-contract.md" || echo "the contract does not name the reason $reason"
    grep -q "^| \`$reason\` |" "$r/references/team-execution-protocol.md" || echo "the protocol does not define the reason $reason"
  done
  for f in "$r"/agents/*.md; do
    awk '/^---$/{n++; next} n==1 && /^  reasons:/{s=1; next} n==1 && s && /^    - /{print $2; next} n==1 && s{exit}' "$f" | while read -r x; do
      case "$x" in partial|blocked|needs-surface) ;; *) echo "${f##*/} lists the unknown reason $x" ;; esac
    done
  done
  grep -l 'needs-surface' "$r"/agents/*.md | while read -r f; do
    [ "$(topkey "$f" class)" = writer ] || awk '/^---$/{n++; next} n==1 && /^    - needs-surface$/{print FILENAME " lists needs-surface without class writer"}' "$f"
  done
  # the dispatch rules are stated in the protocol and in both dispatching surfaces
  p="$r/references/team-execution-protocol.md"
  for h in 'Delegation rule' 'Parallel rule' 'Edit-surface rule' 'Test-first protocol'; do
    grep -qx "## $h" "$p" || echo "the protocol has no section $h"
  done
  for a in orchestrator coder; do
    for k in 'unless a named reason holds' 'pairwise disjoint' 'edit surface' 'test-first'; do
      grep -q "$k" "$r/agents/$a.md" || echo "agents/$a.md does not state the rule: $k"
    done
  done
  # the delegation reason is recorded on the dispatch line, with the five named reasons (F3, D3)
  for s in agents/orchestrator.md agents/coder.md references/team-execution-protocol.md workflows/session-resilience.md; do
    grep -q 'record it on the dispatch line' "$r/$s" || echo "$s does not record the delegation reason on the dispatch line"
    # The five names are read in the reason list itself: the numbered list of the protocol, or the
    # lines that end with `required-review` elsewhere, so a name used in other prose does not count.
    case "$s" in
      references/team-execution-protocol.md) rl=$(grep -E '^[1-5]\. `[a-z-]+`:' "$r/$s") ;;
      *) rl=$(grep -B2 '`required-review`' "$r/$s") ;;
    esac
    for k in explore parallel context gate required-review; do
      printf '%s\n' "$rl" | grep -q "\`$k\`" || echo "$s does not name the delegation reason $k in its reason list"
    done
  done
  # test-first scenario: the RED run of a unit passes at once (exit 0); the protocol must end it DETENIDO with reason blocked
  red=$(awk '/^## Test-first protocol$/{s=1; next} s && /^## /{exit} s' "$p" | tr '\n' ' ' | sed 's/  */ /g')
  case "$red" in
    *"Tests that pass mean the behavior exists or the test is wrong: \`DETENIDO\` with \`reason: blocked\`"*) outcome="DETENIDO blocked" ;;
    *) outcome="undefined" ;;
  esac
  [ "$outcome" = "DETENIDO blocked" ] || echo "test-first scenario: a RED run that passes at once ends $outcome, not DETENIDO with reason blocked"
  # the catalog table lists every agent and marks the four main agents
  cat="$r/references/subagent-projection.md"
  awk '/^## Catalog$/{s=1; next} s && /^## /{exit} s && /^[|] `/' "$cat" | awk -F'|' '{id=$2; role=$3; gsub(/[ `]/, "", id); gsub(/ /, "", role); print id, role}' > "$fx/catalog.txt"
  main=$(awk '$2=="main"{print $1}' "$fx/catalog.txt" | sort | tr '\n' ' ')
  [ "$main" = "coder explore external-auditor orchestrator " ] || echo "the main agents of the catalog table are: $main"
  ( cd "$r/agents" && for f in *.md; do printf '%s\n' "${f%.md}"; done ) | sort > "$fx/ids.txt"
  awk '{print $1}' "$fx/catalog.txt" | sort | comm -3 - "$fx/ids.txt" | sed 's/^[[:space:]]*/the catalog table and agents differ: /'
}

check "$root" > "$fx/defects"
while IFS= read -r d; do fail_case "$d"; done < "$fx/defects"
printf 'V3.35 probe: defects=%s\n' "$(wc -l < "$fx/defects" | tr -d ' ')"

# Controls: a copy of the routing data with one defect each; every one must be reported.
mkdir -p "$fx/copy/skills" "$fx/copy/schemas" "$fx/copy/references" "$fx/copy/workflows"
for d in "$root"/skills/*/; do mkdir -p "$fx/copy/skills/$(basename "$d")"; done
cp -R "$root/manifests" "$root/agents" "$fx/copy/"
cp "$root/schemas/subagent-contract.md" "$fx/copy/schemas/"
cp "$root/references/team-execution-protocol.md" "$root/references/subagent-projection.md" "$fx/copy/references/"
cp "$root/workflows/session-resilience.md" "$fx/copy/workflows/"
detected=0; controls=0
control() { # $1 = name, $2 = file inside the copy, $3 = sed script
  controls=$((controls + 1))
  rm -rf "$fx/mut"; cp -R "$fx/copy" "$fx/mut"
  sed "$3" "$fx/mut/$2" > "$fx/mut/edit.tmp" && mv "$fx/mut/edit.tmp" "$fx/mut/$2"
  if cmp -s "$fx/mut/$2" "$fx/copy/$2"; then fail_case "control $1 could not change $2"; return; fi
  if [ -n "$(check "$fx/mut")" ]; then detected=$((detected + 1)); else fail_case "control $1 was not reported"; fi
}
control registry-missing-agent manifests/skill-registry@1.md 's/| api-contract-design | subagent:architect |/| api-contract-design | subagent:nobody |/'
control ceiling agents/architect.md '/^    - api-contract-design$/d'
control trigger-order manifests/skill-triggers@1.md 's/^| tdd |/| zz-tdd |/'
control trigger-load manifests/skill-triggers@1.md 's/| testing-strategy | verifier |/| testing-strategy, test-driven-development | verifier |/'
control trigger-count manifests/skill-triggers@1.md 's/^triggerCount: 16$/triggerCount: 15/'
control trigger-delegate manifests/skill-triggers@1.md 's/| reviewer | security |/| reviewer-x | security |/'
control seniority-row manifests/skill-seniority@1.md '/^| seo |/d'
control skill-count manifests/skill-registry@1.md 's/^skillCount: 34$/skillCount: 33/'
control class-set agents/implementer.md 's/^class: writer$/class: reader/'
control agent-name agents/implementer.md 's/^name: implementer$/name: Implementer/'
control protocol-reason references/team-execution-protocol.md 's/needs-surface/x-surface/g'
control contract-reason schemas/subagent-contract.md 's/needs-surface/x-surface/g'
control unknown-reason agents/verifier.md 's/^    - blocked$/    - broken/'
control delegation-rule agents/orchestrator.md 's/unless a named reason holds/unless a reason holds/'
control parallel-rule agents/coder.md 's/pairwise disjoint/disjoint/'
control surface-rule references/team-execution-protocol.md 's/^## Edit-surface rule$/## Surface/'
control test-first-rule agents/coder.md 's/test-first/tf/g'
control red-rule references/team-execution-protocol.md 's/Tests that pass mean/Tests that pass may mean/'
control main-agents references/subagent-projection.md 's/^| `explore` | main |/| `explore` | subagent |/'
control reason-orchestrator agents/orchestrator.md 's/record it on the dispatch line/report it/'
control reason-coder agents/coder.md 's/record it on the dispatch line/report it/'
control reason-protocol references/team-execution-protocol.md 's/required-review/fresh-review/g'
control reason-session workflows/session-resilience.md 's/record it on the dispatch line/report it/'
printf 'V3.35 probe: controls detected=%s of %s\n' "$detected" "$controls"
[ "$controls" -eq 23 ] || fail_case "the control list holds $controls controls, not 23"
[ "$failures" -eq 0 ] && echo "V3.35 PASS" || echo "V3.35 FAIL"
[ "$failures" -eq 0 ]
```

- V3.36 the risk-proportional audit skip (M-136, R-219). The block extracts the
  `AUDIT-SKIP-001`, `AUTH-002`, and whole-project sweep sections of
  `workflows/output-compliance.md`. It runs `audit_skip_check` over one violating
  path per class, mixed-case paths, compliant near misses, an expected
  over-match, uncovered extensions, the system-rules marker, and an empty change
  set. It runs `audit_skip_record_check` over fixture repositories, with
  checkpoints that end with their record block. R1 skip: a compliant record that
  must print a `PASS` line and leave the caller's variables intact, the same
  record appended twice, an escalating untracked file, an invalid base with and
  without a risky edit, a risky path with a space, an escalating path only in
  `base..HEAD`, a rename out of an authorization folder, a missing rigor line, no
  quoted approval for the named turn, an agent's quote for the turn, a
  non-numeric turn, a record line or an earlier skip line with a repetition,
  text after the record line, an approval written after the record, a failing
  `sed` or `head`, a `user-visible` label quoted for the turn, a `Usuario` line
  with typographic quotes, a conflicting `rigor: R3` line, a call from a
  subdirectory with an untracked root file, a directory that is not a
  repository, and a last path with no newline. Each R1 `FAIL` case asserts its
  own message, so it cannot pass only because the record is missing. Record
  forms: each verdict with no open P0 or P1, the empty-scope skip, trailing
  blanks, spaces, tabs, and CRLF, and the latest of two records must pass; an
  open or pending audit, a verdict outside the list, another round, cap, or
  agent name, text after the counts, a record that is indented, quoted, wrapped
  in another block, unclosed, or followed by any line, an old-form line, a
  missing file, and a failing `awk` or `grep` must not. It runs `audit_skip_scan` with an
  invalid and a valid base and from a subdirectory of an ai-engineering
  checkout, and `audit_skip_check` with its helpers unloaded. It runs the sweep over seed and
  Prisma files to show that the extraction added no `DB-002` finding, and over a
  seeded R1 defect (`SAFE-004`) to show the deterministic checks still report it
  when the auditor is skipped; the sweep runs under `sh`, because it refuses zsh. Forty-nine mutations must each be reported, and each one makes a case go wrong:
  nine of the path classes (no lowercasing, and the security, dependency, pip
  requirements folder, delivery, allow-list, migration, generated-tree, and
  declaration-file rules), eight of the R1 branch and the change list (git
  failing open in `audit_skip_scan`, any quote accepted, no top-level directory,
  no helper guard, another rigor line ignored, the last line dropped, a leaked
  `base`, and a scan with no verdict accepted), and thirty-two of the record
  reader and its judgment, one per condition: the line cleanup, the two
  delimiters, the latest record, the missing file, each anchor, the round, the
  cap, each count, each verdict, the empty-scope line, the returns, the
  repetition check, the R1 line, and a failing extraction.
  A `secret-config` file has no covered extension, so a mutation of its class
  only relabels it as `uncovered`, and none is counted. The fixture directory
  is removed by a trap. It runs under sh, bash, dash, and zsh.

```sh
root=$(pwd)
oc="workflows/output-compliance.md"
failures=0
fail_case() { echo "FAIL V3.36: $1"; failures=1; }
for t in awk grep sed tr mktemp git; do
  command -v "$t" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.36: $t is not available"; exit 2; }
done
fx="$(mktemp -d "${TMPDIR:-/tmp}/v336.XXXXXX")" || exit 2
trap 'rm -rf "$fx"' EXIT INT TERM

# Extracts the sh block of one section of the compliance workflow. $1 = the heading prefix, $2 = the source file.
extract_sec() {
  awk -v h="$1" '
    $0 ~ ("^### " h " ") { on = 1; next }
    /^##/ { on = 0 }
    on && /^```sh$/ { inb = 1; next }
    inb && /^```$/ { inb = 0; next }
    inb { print }' "$2"
}
{ extract_sec AUDIT-SKIP-001 "$root/$oc"; extract_sec AUTH-002 "$root/$oc"; extract_sec Whole-project "$root/$oc"; } > "$fx/det.sh"
grep -q '^audit_skip_check()' "$fx/det.sh" || { echo "FAIL V3.36: audit_skip_check is not defined in $oc"; exit 1; }
grep -q '^audit_skip_record_check()' "$fx/det.sh" || { echo "FAIL V3.36: audit_skip_record_check is not defined in $oc"; exit 1; }

# The class cases: "<path>|<expected class, or ok>". The marker root is empty, so system-rules is off.
cat > "$fx/cases.txt" <<'CASES'
src/auth/session-guard.ts|authorization
src/Security/Roles.ts|authorization
authors/list.ts|authorization
src/features/payment/PaymentMethodSelector.tsx|security-sensitive
src/api/Checkout.ts|security-sensitive
package.json|dependency
apps/web/pnpm-lock.yaml|dependency
backend/requirements-dev.txt|dependency
backend/requirements/base.txt|dependency
constraints.txt|dependency
Cargo.lock|dependency
ios/Podfile.lock|dependency
db/migrations/001_init.sql|schema
migrations/001_init.ts|schema
Migrations/20240101_Init.cs|schema
alembic/versions/a1.py|schema
prisma/schema.prisma|schema
.github/workflows/ci.yml|delivery
.github/CODEOWNERS|delivery
.github/scripts/deploy.sh|delivery
Dockerfile|delivery
infra/main.tf|delivery
.env|secret-config
.env.production|secret-config
config/appsettings.Production.json|secret-config
certs/server.pem|secret-config
src/app.py|uncovered
src/App.vue|uncovered
src/i18n/en.json|uncovered
docs/intro.mdx|uncovered
src/icon.svg|uncovered
Makefile|uncovered
.envrc|uncovered
src/types/api.d.ts|uncovered
dist/app.js|uncovered
node_modules/x/index.js|uncovered
src/build/x.ts|uncovered
src/ui/Button.tsx|ok
src/ui/Button.test.tsx|ok
docs/migration-guide.md|ok
scripts/build.sh|ok
styles/main.scss|ok
public/logo.png|ok
notes.txt|ok
CASES
(
  . "$fx/det.sh"
  while IFS='|' read -r p want; do
    got=$(printf '%s\n' "$p" | audit_skip_check "$fx/noroot")
    if [ "$want" = ok ]; then
      [ "$got" = "SKIP-OK" ] || echo "case $p: expected SKIP-OK, got: $got"
    else
      [ "$got" = "ESCALATE $p $want" ] || echo "case $p: expected ESCALATE $want, got: $got"
    fi
  done < "$fx/cases.txt"
  got=$(printf '' | audit_skip_check "$fx/noroot")
  [ "$got" = "SKIP-OK" ] || echo "empty change set: expected SKIP-OK, got: $got"
  mkdir -p "$fx/sysroot/references" && : > "$fx/sysroot/AGENTS.md" && : > "$fx/sysroot/references/mandatory-rules.md"
  got=$(printf '%s\n' docs/readme.md | audit_skip_check "$fx/sysroot")
  [ "$got" = "ESCALATE docs/readme.md system-rules" ] || echo "system-rules marker: expected ESCALATE system-rules, got: $got"
  two=$(printf '%s\n' src/ui/Button.tsx package.json src/auth/a.ts | audit_skip_check "$fx/noroot" | grep -c '^ESCALATE')
  [ "$two" = 2 ] || echo "a mixed change set must escalate each risky path: got $two lines"
) > "$fx/class-defects" 2>&1
while IFS= read -r d; do fail_case "$d"; done < "$fx/class-defects"
printf 'V3.36 probe: class defects=%s\n' "$(wc -l < "$fx/class-defects" | tr -d ' ')"

# The commit gate: audit_skip_record_check over fixture repositories.
gitc() { git -c user.email=v@v -c user.name=v "$@"; }
mkrepo() { # $1 = name; leaves a repository with one base commit and prints nothing
  rm -rf "$fx/$1" && mkdir -p "$fx/$1/src/ui" "$fx/$1/src/auth" && cd "$fx/$1" || exit 1
  git init -q && echo base > src/ui/Base.tsx && echo a > src/auth/x.ts && git add -A && gitc commit -qm base
}
r1_line='auditor not started: rigor R1, AUDIT-SKIP-001 SKIP-OK, repeats: 0'
ok_cp() { # $1 = path of a compliant checkpoint
  printf '%s\n' '# Task: fixture' \
    '- User, verbatim: "Sí, con rigor bajo", in turn 4.' \
    '- rigor: R1 (approved: turn 4)' \
    '```audit-record' "$r1_line" '```' > "$1"
}
noted_cp() { # $1 = path, $2 = a line written before the record of a compliant checkpoint
  { printf '%s\n' "$2"; ok_cp /dev/stdout; } > "$1"
}
record_case() { # $1 = name, $2 = expected (PASS or FAIL), $3 = checkpoint, $4 = base, $5 = text a FAIL line holds
  out=$(audit_skip_record_check "$3" "$4")
  case "$2" in
    FAIL) { printf '%s\n' "$out" | grep '^FAIL AUDIT-SKIP-001' | grep -qF -- "${5:-}" && ! printf '%s\n' "$out" | grep -q '^PASS'; } \
            || echo "record case $1 was not reported as expected: $out" ;;
    PASS) { printf '%s\n' "$out" | grep -q '^PASS AUDIT-SKIP-001' && ! printf '%s\n' "$out" | grep -q '^FAIL'; } \
            || echo "record case $1 did not print a PASS line alone: $out" ;;
  esac
  return 0
}
# $1 = detector file. Prints one line per defect; the real detector prints none.
record_suite() (
  . "$1"
  mkrepo r1; base=$(git rev-parse HEAD); echo b > src/ui/Button.tsx; ok_cp "$fx/cp-ok.md"
  record_case compliant PASS "$fx/cp-ok.md" "$base"
  # The caller's variables survive the call.
  keepbase="$base"; cp=keep-cp; list=keep-list; turn=keep-turn; bad=keep-bad; p=keep-p; base=keep-base
  audit_skip_record_check "$fx/cp-ok.md" "$keepbase" > /dev/null
  [ "$cp$list$turn$bad$p$base" = "keep-cpkeep-listkeep-turnkeep-badkeep-pkeep-base" ] || echo "the record check overwrote a caller variable"
  base="$keepbase"
  echo '{}' > package.json
  record_case untracked-escalation FAIL "$fx/cp-ok.md" "$base" "is a risky path"
  record_case invalid-base FAIL "$fx/cp-ok.md" deadbeef "git cannot list"
  rm -f package.json; echo z > src/auth/y.ts
  record_case invalid-base-risky-edit FAIL "$fx/cp-ok.md" deadbeef "git cannot list"
  rm -f src/auth/y.ts; echo s > 'src/ui/my auth.ts'
  out=$(audit_skip_record_check "$fx/cp-ok.md" "$base")
  printf '%s\n' "$out" | grep -q '^FAIL AUDIT-SKIP-001: src/ui/my auth.ts (authorization) ' || echo "a path with a space is not reported whole: $out"
  rm -f 'src/ui/my auth.ts'
  mkdir -p db/migrations && echo m > db/migrations/001.sql && git add -A && gitc commit -qm mig && git rm -q -r db && gitc commit -qm drop
  record_case base-to-head-only FAIL "$fx/cp-ok.md" "$base" "is a risky path"
  mkrepo r2; base=$(git rev-parse HEAD); git mv src/auth/x.ts src/ui/x.ts && gitc commit -qm move
  record_case rename-out-of-auth FAIL "$fx/cp-ok.md" "$base" "is a risky path"
  mkrepo r3; base=$(git rev-parse HEAD); echo b > src/ui/Button.tsx
  grep -v '^- rigor:' "$fx/cp-ok.md" > "$fx/cp-norigor.md"
  record_case no-rigor-line FAIL "$fx/cp-norigor.md" "$base" "has no 'rigor: R1"
  sed 's/(approved: turn 4)/(approved: turn 9)/' "$fx/cp-ok.md" > "$fx/cp-noquote.md"
  record_case no-quote-for-turn FAIL "$fx/cp-noquote.md" "$base" "attributes a quoted message"
  sed 's/^- User, verbatim: "Sí, con rigor bajo", in turn 4\./- Agent asked in turn 4: "Do you approve?"/' "$fx/cp-ok.md" > "$fx/cp-agent.md"
  record_case agent-quote-for-turn FAIL "$fx/cp-agent.md" "$base" "attributes a quoted message"
  sed 's/(approved: turn 4)/(approved: turn .*)/' "$fx/cp-ok.md" > "$fx/cp-dotstar.md"
  record_case non-numeric-turn FAIL "$fx/cp-dotstar.md" "$base" "has no 'rigor: R1"
  sed 's/repeats: 0$/repeats: 1/' "$fx/cp-ok.md" > "$fx/cp-repeat.md"
  record_case record-repetition FAIL "$fx/cp-repeat.md" "$base" 'not an accepted form'
  noted_cp "$fx/cp-note.md" '- auditor not started: rigor R1, AUDIT-SKIP-001 SKIP-OK, repeats: 1'
  record_case earlier-repetition FAIL "$fx/cp-note.md" "$base" 'records a repetition'
  noted_cp "$fx/cp-note.md" '- auditor not started: rigor R1, repeats: 03'
  record_case earlier-repeats-03 FAIL "$fx/cp-note.md" "$base" 'records a repetition'
  noted_cp "$fx/cp-note.md" '- auditor not started: rigor R1, repeats: 0, repeats: 2'
  record_case two-repeats FAIL "$fx/cp-note.md" "$base" 'records a repetition'
  noted_cp "$fx/cp-note.md" "- $r1_line"
  record_case appended-twice PASS "$fx/cp-note.md" "$base"
  for tool in sed head; do
    got=$( eval "$tool() { return 2; }"; audit_skip_record_check "$fx/cp-ok.md" "$base" 2>/dev/null | grep -c '^PASS' )
    [ "$got" = 0 ] || echo "a failing $tool passed the R1 skip"
  done
  rm -f package.json
  sed 's/^- User, verbatim: "Sí, con rigor bajo", in turn 4\./- user-visible label approved in turn 4: "Save"/' "$fx/cp-ok.md" > "$fx/cp-uservisible.md"
  record_case user-visible-label FAIL "$fx/cp-uservisible.md" "$base" "attributes a quoted message"
  sed 's/^- User, verbatim: "Sí, con rigor bajo", in turn 4\./- Usuario, textual: “Sí, con rigor bajo”, turno 4./' "$fx/cp-ok.md" > "$fx/cp-usuario.md"
  record_case usuario-typographic PASS "$fx/cp-usuario.md" "$base"
  echo '{}' > package.json
  got=$(audit_skip_scan deadbeef)
  [ "$got" = "ESCALATE <git> change-list-unreadable" ] || echo "audit_skip_scan with an invalid base did not escalate: $got"
  got=$(audit_skip_scan "$base")
  [ "$got" = "ESCALATE package.json dependency" ] || echo "audit_skip_scan with a valid base did not escalate package.json: $got"
  rm -rf "$fx/norepo" && mkdir -p "$fx/norepo" && cd "$fx/norepo" || exit 1
  record_case not-a-repository FAIL "$fx/cp-ok.md" HEAD "git cannot list"
  # A-1: a run whose only open item is the accepted M-137 one has its own form; a bare NOT VERIFIED does not.
  nv='external-auditor round: 2 of 3, verdict NOT VERIFIED'
  printf '%s\n' '# Task' '```audit-record' "$nv (M-137 accepted), open P0: 0, open P1: 0" '```' > "$fx/cp-m137.md"
  record_case m137-accepted PASS "$fx/cp-m137.md" HEAD
  printf '%s\n' '# Task' '```audit-record' "$nv, open P0: 0, open P1: 0" '```' > "$fx/cp-nv.md"
  record_case bare-not-verified FAIL "$fx/cp-nv.md" HEAD "not an accepted form"
  # A conflicting rigor line voids the R1 skip.
  mkrepo r4; base=$(git rev-parse HEAD); echo b > src/ui/Button.tsx
  { echo '- rigor: R3 (approved: turn 7)'; cat "$fx/cp-ok.md"; } > "$fx/cp-r3.md"
  record_case conflicting-rigor FAIL "$fx/cp-r3.md" "$base" "a rigor other than R1"
  # From a subdirectory: an untracked root file and the system-rules marker are still read at the top level.
  mkdir -p sub && echo '{}' > package.json && cd sub || exit 1
  record_case from-subdirectory FAIL "$fx/cp-ok.md" "$base" "is a risky path"
  cd .. && rm -f package.json
  mkdir -p references && : > AGENTS.md && : > references/mandatory-rules.md && cd sub || exit 1
  got=$(audit_skip_scan "$base" | grep -c 'system-rules$')
  [ "$got" -ge 1 ] || echo "audit_skip_scan from a subdirectory does not read the system-rules marker"
  cd .. || exit 1
  # A scan that prints no verdict fails the record check instead of passing it.
  echo '{}' > package.json
  got=$( audit_skip_check() { :; }; audit_skip_record_check "$fx/cp-ok.md" "$base" )
  printf '%s\n' "$got" | grep -q '^FAIL AUDIT-SKIP-001' || echo "a scan with no verdict was not reported: $got"
  got=$( unset -f audit_skip_scan; audit_skip_record_check "$fx/cp-ok.md" "$base" 2>/dev/null )
  printf '%s\n' "$got" | grep -q '^FAIL AUDIT-SKIP-001' || echo "a missing scan was not reported: $got"
  rm -f package.json
  # A partial load: a missing helper escalates instead of passing.
  got=$( unset -f is_authorization_path migration_paths; printf '%s\n' src/ui/a.ts | audit_skip_check "$fx/noroot" )
  [ "$got" = "ESCALATE <detector> helpers-missing" ] || echo "a missing helper did not escalate: $got"
  got=$(printf 'src/ui/a.ts\nsrc/auth/z.ts' | audit_skip_check "$fx/noroot")
  [ "$got" = "ESCALATE src/auth/z.ts authorization" ] || echo "a last line with no newline is not read: $got"
  # The record forms. None of these reaches the change-list scan.
  o='```audit-record'; c='```'
  ok='external-auditor round: 3 of 3, verdict FAIL, open P0: 0, open P1: 0'
  open1='external-auditor round: 3 of 3, verdict BLOCKED, open P0: 0, open P1: 2'
  form='not an accepted form'; tail='must end with its record'
  t() { n=$1; want=$2; why=$3; shift 3; printf '%s\n' "$@" > "$fx/cp-t.md"; record_case "$n" "$want" "$fx/cp-t.md" "$base" "$why"; }
  for v in PASS 'PASS WITH FINDINGS' FAIL BLOCKED; do
    t "verdict $v" PASS '' "$o" "external-auditor round: 3 of 3, verdict $v, open P0: 0, open P1: 0" "$c"
  done
  t round-ten PASS '' "$o" 'external-auditor round: 10 of 3, verdict PASS, open P0: 0, open P1: 0' "$c"
  t empty-scope PASS '' "$o" 'auditor not started: empty scope' "$c"
  # A relative checkpoint name of the form name=value is a file, not an awk variable assignment.
  printf '%s\n' "$o" 'auditor not started: empty scope' "$c" > "$fx/a=b.md"; (cd "$fx" && record_case relative-assign-name PASS a=b.md "$base" < /dev/null)
  t trailing-blank PASS '' "$o" "$ok" "$c" '' '   ' ''
  t blank-inside PASS '' "$o" '' "$ok" '' "$c"
  t trailing-spaces PASS '' "$o  " "$ok  " "$c  "
  t trailing-tab PASS '' "$o$(printf '\t')" "$ok$(printf '\t')" "$c$(printf '\t')"
  t crlf PASS '' "$(printf '%s\r' "$o")" "$(printf '%s\r' "$ok")" "$(printf '%s\r' "$c")" "$(printf '\r')"
  t latest-wins PASS '' "$o" "$open1" "$c" "$o" "$ok" "$c"
  t latest-is-open FAIL "$form" "$o" "$ok" "$c" "$o" "$open1" "$c"
  t prose-before PASS '' '- round 1 of 3, BLOCKED, 2 P1' '- the form is `auditor not started: empty scope`' "$o" "$ok" "$c"
  t example-before PASS '' '````md' "$o" "$open1" "$c" '````' "$o" "$ok" "$c"
  t unclosed-fence-before PASS '' '```sh' 'x' "$o" "$ok" "$c"
  for counts in 'open P0: 0, open P1: 1' 'open P0: 1, open P1: 0' 'open P0: 0, open P1: 10' 'open P0: 10, open P1: 0'; do
    t "counts $counts" FAIL "$form" "$o" "external-auditor round: 3 of 3, verdict FAIL, $counts" "$c"
  done
  t pending FAIL "$form" "$o" 'external-auditor round: 1 of 3, pending' "$c"
  t not-verified FAIL "$form" "$o" 'external-auditor round: 3 of 3, verdict NOT VERIFIED, open P0: 0, open P1: 0' "$c"
  t not-pass FAIL "$form" "$o" 'external-auditor round: 3 of 3, verdict not PASS, open P0: 0, open P1: 0' "$c"
  t round-zero FAIL "$form" "$o" 'external-auditor round: 0 of 3, verdict PASS, open P0: 0, open P1: 0' "$c"
  t other-cap FAIL "$form" "$o" 'external-auditor round: 1 of 5, verdict PASS, open P0: 0, open P1: 0' "$c"
  t other-agent FAIL "$form" "$o" 'non-external-auditor round: 1 of 3, verdict PASS, open P0: 0, open P1: 0' "$c"
  t text-after-counts FAIL "$form" "$o" "$ok; correction: open P1: 2" "$c"
  t text-after-scope FAIL "$form" "$o" 'auditor not started: empty scope? no' "$c"
  t indented-line FAIL "$form" "$o" "  $ok" "$c"
  t text-after-r1 FAIL "$form" "$o" "$r1_line and one more" "$c"
  t line-after-record FAIL "$tail" "$o" "$ok" "$c" 'x'
  t round-after-record FAIL "$tail" "$o" "$ok" "$c" 'round 3 of 3: external-auditor BLOCKED, open P1: 2'
  t record-unclosed-after FAIL "$tail" "$o" "$ok" "$c" "$o" "$open1"
  t other-opener-after FAIL "$tail" "$o" "$ok" "$c" '~~~audit-record' "$open1" "$c"
  t no-record FAIL "$tail" '- nothing'
  t empty-block FAIL "$tail" "$o" "$c"
  t two-lines FAIL "$tail" "$o" 'external-auditor round: 1 of 3, pending' "$ok" "$c"
  t unclosed FAIL "$tail" "$o" "$ok"
  t outer-fence FAIL "$tail" '````md' "$o" "$ok" "$c" '````'
  t comment-wrapper FAIL "$tail" '<!--' "$o" "$ok" "$c" '-->'
  t quoted-record FAIL "$tail" "> $o" "> $ok" "> $c"
  t indented-open FAIL "$tail" "  $o" "$ok" "$c"
  t indented-close FAIL "$tail" "$o" "$ok" "  $c"
  t other-info FAIL "$tail" '```audit-record-example' "$ok" "$c"
  t longer-open FAIL "$tail" '````audit-record' "$ok" "$c"
  t longer-close FAIL "$tail" "$o" "$ok" '````'
  t old-form FAIL "$tail" '- external-auditor round: 3 of 3, PASS'
  t quoted-empty-scope FAIL "$tail" '- The skip reads `auditor not started: empty scope, …`.'
  t approval-after-record FAIL "$tail" '- rigor: R1 (approved: turn 4)' "$o" "$r1_line" "$c" '- User, verbatim: "ok", in turn 4.'
  record_case missing-file FAIL "$fx/none.md" "$base" 'no checkpoint at'
  printf '%s\n' "$o" "$ok" "$c" > "$fx/cp-t.md"
  for tool in awk grep; do
    got=$( eval "$tool() { return 2; }"; audit_skip_record_check "$fx/cp-t.md" "$base" 2>/dev/null | head -n 1 | cut -c1-4 )
    [ "$got" != PASS ] || echo "a failing $tool passed the record"
  done
)
record_suite "$fx/det.sh" > "$fx/record-defects" 2>&1
while IFS= read -r d; do fail_case "$d"; done < "$fx/record-defects"
printf 'V3.36 probe: record defects=%s\n' "$(wc -l < "$fx/record-defects" | tr -d ' ')"
cd "$root" || exit 2

# The extraction kept the sweep routing: seed and Prisma files add no DB-002 finding; a migration still does.
# A seeded R1 defect (a raw value interpolated into a URL path, SAFE-004) is still reported by the deterministic sweep.
# The sweep refuses zsh by design, so it always runs under sh here.
# The sweep calls detectors of every section, so every function of the workflow is loaded with it,
# plus the DB-002 section for its test pattern.
awk '
  /^```sh$/ { inb = 1; next }
  inb && /^```$/ { inb = 0; infn = 0; next }
  inb && /^[A-Za-z_][A-Za-z0-9_]*\(\) \{/ { infn = 1 }
  inb && infn { print }
  inb && infn && /^\}/ { infn = 0 }' "$root/$oc" > "$fx/allfn.sh"
extract_sec DB-002 "$root/$oc" >> "$fx/allfn.sh"
(
  rm -rf "$fx/sw" && mkdir -p "$fx/sw/seeds" "$fx/sw/prisma" "$fx/sw/alembic" "$fx/sw/migrations" "$fx/sw/src" && cd "$fx/sw" || exit 1
  git init -q
  echo 'insert into t values (1);' > seeds/001.sql
  echo 'export const seed = () => 1;' > prisma/seed.ts
  echo 'config = 1' > alembic/env.py
  echo 'create table t (id int);' > migrations/001.sql
  printf '%s\n' 'export const productPath = (productId: string) => `/api/v1/products/${productId}`;' > src/product-path.ts
  out=$(sh -c '. "$1" && project_safety_sweep' _ "$fx/allfn.sh" 2>&1)
  printf '%s\n' "$out" | grep -q 'DB-002: seeds/\|DB-002: prisma/\|DB-002: alembic/' && fail_case "the sweep routes a seed, Prisma, or Alembic file to DB-002"
  printf '%s\n' "$out" | grep -q 'DB-002: migrations/001.sql' || fail_case "the sweep no longer routes migrations/001.sql to DB-002"
  printf '%s\n' "$out" | grep -q '^FAIL SAFE-004: src/product-path.ts:1:' || fail_case "the sweep does not report the seeded SAFE-004 defect in src/product-path.ts"
  exit "$failures"
) || failures=1

# Mutations of the detector: each must turn at least one case into a defect.
mut_detected=0; mut_total=0
mutate() { # $1 = name, $2 = sed script over the extracted detector
  mut_total=$((mut_total + 1))
  sed "$2" "$fx/det.sh" > "$fx/mut.sh"
  if cmp -s "$fx/mut.sh" "$fx/det.sh"; then fail_case "mutation $1 changed nothing"; return; fi
  bad=$(
    . "$fx/mut.sh"
    while IFS='|' read -r p want; do
      got=$(printf '%s\n' "$p" | audit_skip_check "$fx/noroot")
      if [ "$want" = ok ]; then [ "$got" = "SKIP-OK" ] || echo x; else [ "$got" = "ESCALATE $p $want" ] || echo x; fi
    done < "$fx/cases.txt"
  )
  if [ -n "$bad" ]; then mut_detected=$((mut_detected + 1)); else fail_case "mutation $1 was not detected"; fi
}
mutate no-lowercase 's/tr .A-Z. .a-z./cat/'
mutate drop-security 's/\*payment\*|/*xpayment*|/'
mutate drop-dependency 's/requirements\*\.txt|pyproject/x-requirements|pyproject/'
mutate drop-requirements-dir 's/requirements\/\*\.txt|\*\/requirements\/\*\.txt) return 0/x-requirements) return 0/'
mutate drop-delivery 's/\.github\/\*|\*\/\.github\/\*|/x-github|/'
mutate drop-allow-list 's/tsx|ts|jsx|js|mjs|cjs|sh|bash|md|txt|css|scss|png|jpg|jpeg|gif|webp|ico|snap) ;;/*) ;;/'
mutate drop-schema-migration 's/printf .%s\\n. "$asc_p" | migration_paths >\/dev\/null \&\& { echo schema; return; }/:/'
mutate no-exclusion 's/printf .%s\\n. "$asc_p" | sweep_kept_paths >\/dev\/null || { echo uncovered; return; }/:/'
mutate no-declaration-file 's/sweep_source_paths >\/dev\/null || echo uncovered/sweep_source_paths >\/dev\/null || :/'
# A secret-config file has no covered extension, so it always escalates as uncovered at least:
# a mutation of its class only relabels it, and none is counted.
# Mutations of the record check: each must turn at least one record case into a defect.
mutate_record() { # $1 = name, $2 = sed script over the extracted detector
  mut_total=$((mut_total + 1))
  sed "$2" "$fx/det.sh" > "$fx/mut.sh"
  if cmp -s "$fx/mut.sh" "$fx/det.sh"; then fail_case "mutation $1 changed nothing"; return; fi
  if [ -n "$(record_suite "$fx/mut.sh" 2>&1)" ]; then mut_detected=$((mut_detected + 1)); else fail_case "mutation $1 was not detected"; fi
  cd "$root" || exit 2
}
mutate_record git-fail-open 's/echo "ESCALATE <git> change-list-unreadable"/:/'
mutate_record any-quote 's#\^\[\[:space:\]>\*-\]\*(user|usuario)##'
mutate_record no-toplevel 's/\[ -n "$ass_top" \] \&\& cd "$ass_top" 2>\/dev\/null ||/[ -n "$ass_top" ] ||/'
mutate_record no-helper-guard 's/|| { echo "ESCALATE <detector> helpers-missing"; return 0; }/|| :/'
mutate_record ignore-other-rigor "s/grep -qvE 'rigor: R1 \\\\('/grep -q NEVER-MATCHES/"
mutate_record drop-last-line 's/ || \[ -n "$asc_changed" \]//'
mutate_record leak-base 's/asr_base/base/g'
mutate_record no-verdict-required 's/elif ! printf .%s\\n. "$asr_scan" | grep -qx .SKIP-OK.; then/elif false; then/'
# One mutation per condition of the record reader, each limited to the function it changes.
rl='/^audit_record_line() {/,/^}/'; rc='/^audit_skip_record_check() {/,/^}/'
mutate_record keep-cr "$rl"'s#sub(/\\r\$/, ""); ##'
mutate_record keep-trailing "$rl"'s#sub(/\[ \\t]+\$/, "") }#x = 1 }#'
mutate_record spaces-only-trim "$rl"'s#sub(/\[ \\t]+\$/, "") }#sub(/[ ]+$/, "") }#'
mutate_record blank-lines-count "$rl"'s#\$0 != "" { first#{ first#'
mutate_record no-open-check "$rl"'s#first != "```audit-record" || ##'
mutate_record no-close-check "$rl"'s# || final != "```"##'
mutate_record open-substring "$rl"'s#first != "```audit-record"#first !~ /audit-record/#'
mutate_record close-substring "$rl"'s#final != "```"#final !~ /^```/#'
mutate_record open-trimmed "$rl"'s#{ sub(/\\r\$/, "");#{ sub(/^[ \\t]+/, ""); sub(/\\r$/, "");#'
mutate_record first-record-wins "$rl"'s#END { if#$0 == "```" \&\& !seen \&\& first == "```audit-record" { seen = 1; keep = middle } END { if (seen) { print keep; exit 0 } if#'
mutate_record exit-zero "$rl"'s#exit 3; print middle#exit 0; print middle#'
mutate_record no-missing-file "$rc"'s#\[ -f "\$asr_cp" \] ||#true ||#'
mutate_record no-start-anchor "$rc""s#'^external-auditor#'external-auditor#"
mutate_record no-end-anchor "$rc""s#open P1: 0[$]'#open P1: 0'#"
mutate_record round-zero "$rc"'s#round: \[1-9]\[0-9]\*#round: [0-9]+#'
mutate_record round-one-digit "$rc"'s#round: \[1-9]\[0-9]\*#round: [1-9]#'
mutate_record any-cap "$rc"'s# of 3, verdict# of [0-9]+, verdict#'
mutate_record any-p0 "$rc"'s#open P0: 0#open P0: [0-9]+#'
mutate_record any-p1 "$rc"'s#open P1: 0#open P1: [0-9]+#'
mutate_record no-verdict-pass "$rc"'s#(PASS|PASS WITH#(PASS WITH#'
mutate_record no-verdict-findings "$rc"'s#|PASS WITH FINDINGS|#|#'
mutate_record no-verdict-fail "$rc"'s#|FAIL|BLOCKED|#|BLOCKED|#'
mutate_record no-verdict-blocked "$rc"'s#|BLOCKED|#|#'
mutate_record no-verdict-m137 "$rc"'s#|NOT VERIFIED \\(M-137 accepted\\))#)#'
mutate_record any-verdict "$rc"'s#verdict (PASS|PASS WITH FINDINGS|FAIL|BLOCKED|NOT VERIFIED \\(M-137 accepted\\))#verdict .*#'
mutate_record scope-prefix "$rc""s#'auditor not started: empty scope')#'auditor not started: empty scope'*)#"
mutate_record scope-falls-through "$rc"'s#not an R1 skip"; return 0 ;;#not an R1 skip" ;;#'
mutate_record judgment-falls-through '/or the skip is not valid/{n;n;s/return 0 ;;/;;/;}'
mutate_record repetition-ignored "$rc""s#| grep -vx 'repeats: 0')#| grep -vx 'repeats: [0-9]*')#"
mutate_record repetition-inexact "$rc""s#grep -vx 'repeats: 0'#grep -v 'repeats: 0'#"
mutate_record r1-line-prefix "$rc""s#repeats: 0') : ;;#repeats: '*) : ;;#"
mutate_record extraction-fails-open "$rc"'s#asr_line=$(audit_record_line "$asr_cp") || {#asr_line=$(audit_record_line "$asr_cp") || : ; false \&\& {#'
printf 'V3.36 probe: mutations detected=%s of %s\n' "$mut_detected" "$mut_total"
[ "$mut_total" -eq 49 ] || fail_case "the mutation list holds $mut_total mutations, not 49"
[ "$failures" -eq 0 ] && echo "V3.36 PASS" || echo "V3.36 FAIL"
[ "$failures" -eq 0 ]
```

- V3.37 the claim detectors skip the listed misreadings (R-221). The block extracts `gate_claim_check`,
  `evidence_claim_check`, `exec_claim_check`, and `approval_citation_check` from `workflows/output-compliance.md` and runs
  each case as a one-line document with its expected number of findings. Not read as claims: the demonstration verbs and
  `gate` inside the longer words of the cases (`approved`, `delegated`, `provenance`), `uncovered`, a number that ends an
  uppercase identifier or follows `§` (`P3`, `V2.32`, `§6.8`) when no standalone number comes earlier on the line, the file name `AGENTS.md`,
  `ran` inside another word, and the words `delegate` and `eligible`. Real claims in the other cases, among them a count
  that follows such an identifier, are still reported. Thirty mutations must each change one
  line, run with no error, and make a case go wrong. It also checks that the path rule of `references/portability.md`
  says where a system path, a target project path, and a Skill-folder link resolve. The fixture directory is removed by a trap. It runs under sh, bash,
  dash, and zsh.

```sh
root=$(pwd)
oc="$root/workflows/output-compliance.md"
failures=0
fail_case() { echo "FAIL V3.37: $1"; failures=1; }
for t in awk grep sed tr diff mktemp; do
  command -v "$t" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.37: $t is not available"; exit 2; }
done
fx="$(mktemp -d "${TMPDIR:-/tmp}/v337.XXXXXX")" || exit 2
trap 'rm -rf "$fx"' EXIT INT TERM
for fn in gate_claim_check evidence_claim_check exec_claim_check approval_citation_check; do
  awk -v n="$fn" 'index($0, n "() {") == 1 { f = 1 } f { print } f && /^\}$/ { exit }' "$oc"
done > "$fx/det.sh"

# Each case: detector|expected findings|one-line document.
cat > "$fx/cases.txt" <<'EOF'
gate_claim_check|1|El gate demuestra que rechaza el cambio.
gate_claim_check|1|Se ha comprobado que el gate rechaza el cambio.
gate_claim_check|1|Proved: the gate fails on it.
gate_claim_check|1|We proved that the gates fail on it.
gate_claim_check|1|We demonstrated that the gated step fails.
gate_claim_check|1|It is proven that the gate fails.
gate_claim_check|0|It was approved after the gate fails.
gate_claim_check|0|The delegated task demonstrated no fail.
gate_claim_check|0|The provenance gate fails.
gate_claim_check|0|It is unproven that the gate fails.
evidence_claim_check|1|3 P1 findings remain.
evidence_claim_check|1|3 open P1 findings.
evidence_claim_check|1|3 P0/P1 findings.
evidence_claim_check|1|It lists top-10 findings.
evidence_claim_check|1|It touched 17 files.
evidence_claim_check|1|It is covered by eslint.
evidence_claim_check|0|Only P3 findings consume no round.
evidence_claim_check|0|V2.32 checks the anchors.
evidence_claim_check|0|See §6.8 checks.
evidence_claim_check|0|R-218 and M-135 share P1 findings.
evidence_claim_check|0|The module is uncovered by eslint.
exec_claim_check|1|The agent ran the prompt.
exec_claim_check|1|The subagent ran the task.
exec_claim_check|1|We reran the agent.
exec_claim_check|0|On branch feat the agent-teams plan.
exec_claim_check|0|A range of agent names.
exec_claim_check|0|Behavior change in `AGENTS.md`.
exec_claim_check|0|the agent edited AGENTS.md and ran
approval_citation_check|1|The user must approve the plan.
approval_citation_check|1|El usuario eligió la opción.
approval_citation_check|1|El usuario puede relegar el plan.
approval_citation_check|0|The user asked to delegate it.
approval_citation_check|0|El usuario es elegible.
approval_citation_check|0|The user is eligible.
gate_claim_check|0|This reshows that the gate fails.
gate_claim_check|0|We improved it so the gate fails.
gate_claim_check|0|Es indemostrable que el gate falla.
gate_claim_check|0|It is undemonstrated that the gate fails.
gate_claim_check|0|Descomprobado el gate falla.
gate_claim_check|0|Reprobado, el gate falla.
gate_claim_check|0|Contraevidencia de que el gate falla.
gate_claim_check|0|It is counterevidence that the gate fails.
gate_claim_check|0|It was disproved, the gate fails.
gate_claim_check|0|We demonstrated that the ungated step fails.
evidence_claim_check|0|It was discovered by eslint.
evidence_claim_check|0|It recovers what eslint left.
evidence_claim_check|0|Recubre lo que deja el linter.
evidence_claim_check|0|El recubrimiento del linter.
evidence_claim_check|1|The iOS17 files.
evidence_claim_check|0|See M-99 rules.
evidence_claim_check|0|Run V2.1 P3 findings.
gate_claim_check|0|We demonstrated that the gateway fails.
exec_claim_check|0|Los agentes seran para tener subagentes.
evidence_claim_check|0|It is recoverable with eslint.
gate_claim_check|1|Comprobada la falla del gate.
gate_claim_check|1|Está probado que el gate rechaza el cambio.
gate_claim_check|1|Queda probada la falla del gate.
evidence_claim_check|0|See § 6.8 checks.
EOF

# $1 = detector file. Prints one line for each case whose number of findings differs.
claim_suite() (
  . "$1"
  while IFS='|' read -r fn want text; do
    printf '%s\n' "$text" > "$fx/d.md"
    got=$("$fn" "$fx" d.md | grep -c .)
    [ "$got" -eq "$want" ] || echo "$fn: $got findings, want $want: $text"
  done < "$fx/cases.txt"
)
claim_suite "$fx/det.sh" > "$fx/defects" 2>&1
while IFS= read -r d; do fail_case "$d"; done < "$fx/defects"
printf 'V3.37 probe: case defects=%s\n' "$(wc -l < "$fx/defects" | tr -d ' ')"

# Mutations of the detectors: each changes one line, still runs, and turns a case into a defect.
mut_detected=0; mut_total=0
mutate() { # $1 = name, $2 = sed script over the extracted detectors
  mut_total=$((mut_total + 1))
  sed "$2" "$fx/det.sh" > "$fx/mut.sh"
  changed=$(diff "$fx/det.sh" "$fx/mut.sh" | grep -c '^>')
  [ "$changed" -eq 1 ] || { fail_case "mutation $1 changed $changed lines, not 1"; return; }
  claim_suite "$fx/mut.sh" > "$fx/mut.out" 2> "$fx/mut.err"
  if [ -s "$fx/mut.err" ]; then fail_case "mutation $1 broke the detector"
  elif [ -s "$fx/mut.out" ]; then mut_detected=$((mut_detected + 1))
  else fail_case "mutation $1 was not detected"; fi
}
mutate gate-verb-unbounded 's/(^|\[^a-z\])(demostr|/(demostr|/'
mutate gate-noun-unbounded 's/((^|\[^a-z\])gate(s|d)?(\[^a-z\]|\$)|pipeline/(gate|pipeline/'
mutate identifier-counted 's/if (pre ~ /if (0 \&\& pre ~ /'
mutate identifier-drops-real-count 's/if (pre !~ .*) { rest/if (1) { rest/'
mutate tool-word-unbounded 's/((^|\[^a-z\])(cubri|cubre|covered|covers|covera)|/((cubri|cubre|covered|covers|covera)|/'
mutate agents-file-as-agent 's/; gsub(\/agents.*$//'
mutate ran-unbounded 's/if (word != "ran" .. word != "reran")/if (0)/'
mutate delegate-as-chosen 's/gsub(\/(eligib|elegibl|deleg)\[a-z\]\*\/, " ", lw)/lw = lw/'
mutate gated-not-a-gate 's/gate(s|d)?/gate(s)?/'
mutate eligible-not-masked 's/(eligib|elegibl|deleg)/(elegibl|deleg)/'
mutate elegible-not-masked 's/(eligib|elegibl|deleg)/(eligib|deleg)/'
mutate delegate-not-masked 's/(eligib|elegibl|deleg)/(eligib|elegibl)/'
# Each demonstration verb and each tool word stays inside its word boundary.
for alt in 'shows that' proved 'demostr' 'demonstrat' 'comprob[oa]d[oa]' 'prob[oa]d[oa]' 'evidencia de que' 'evidence that'; do
  mutate "unbounded-$(printf '%s' "$alt" | tr -c 'a-z' '-')" "s/|muestra que\\//|muestra que|$(printf '%s' "$alt" | sed 's/\[/\\[/g; s/\]/\\]/g')\\//"
done
for alt in cubri cubre covered covers covera; do
  mutate "unbounded-tool-$alt" "s/|checked by|/|$alt|checked by|/"
done
mutate gate-noun-open-end 's/gate(s|d)?(\[^a-z\]|\$)/gate(s|d)?/'
mutate identifier-without-hyphen '/if (pre ~ /s/\[A-Z\]+-?)/[A-Z]+)/'
mutate standalone-number-after-dot 's/\[^A-Za-z0-9._-\])\[0-9\]+/[^A-Za-z0-9_-])[0-9]+/'
mutate ran-mask-without-leading-letters 's/\[a-z\]\*ran\[a-z\]\*/ran[a-z]*/'
mutate identifier-without-boundary 's/(^|\[^A-Za-z0-9\])\[A-Z\]+-?)(/[A-Z]+-?)(/'
printf 'V3.37 probe: mutations detected=%s of %s\n' "$mut_detected" "$mut_total"
[ "$mut_total" -eq 30 ] || fail_case "the mutation list holds $mut_total mutations, not 30"

# references/portability.md states the three path rules. This check reads only that file, not AGENTS.md.
path_rule() { # $1 = file; prints one line for each missing or stale sentence
  flat=$(tr '\n' ' ' < "$1" | tr -s ' ')
  for needle in 'A path to a file of this system resolves from the ai-engineering root' \
    "a path to a target project's file resolves from the target project" \
    'A relative link inside a Skill folder resolves from that folder'; do
    printf '%s\n' "$flat" | grep -qF "$needle" || echo "missing: $needle"
  done
  ! printf '%s\n' "$flat" | grep -qF 'Every path in the system is resolved from the repository root' \
    || echo "stale: every path resolves from the repository root"
}
path_rule "$root/references/portability.md" > "$fx/path-defects"
while IFS= read -r d; do fail_case "references/portability.md $d"; done < "$fx/path-defects"
echo 'Every path in the system is resolved from the repository root.' > "$fx/old-rule.md"
[ "$(path_rule "$fx/old-rule.md" | grep -c .)" -eq 4 ] || fail_case "the path rule check does not report the old sentence"
[ "$failures" -eq 0 ] && echo "V3.37 PASS" || echo "V3.37 FAIL"
[ "$failures" -eq 0 ]
```

- V3.38 a failing detector is never silent in the sweep (R-222). The block extracts `sweep_run` and `decision_record_check`
  from `workflows/output-compliance.md` and runs fake detectors through the wrapper. A finding is kept, a quiet detector stays
  quiet, and a detector that writes to stderr (an undefined one, or one whose `awk` fails) prints `NOT VERIFIED SWEEP:` with its
  name and the first line of its stderr, without that stderr reaching the caller. The wrapper ignores the exit status, runs in the
  current shell, keeps arguments with spaces and a prefix assignment, refuses to run under zsh, reports a failing `mktemp` and
  still runs the detector, and leaves no temporary file. A fake `awk` that fails makes `decision_record_check` report it. The
  `awk` of `srp_claim_check` is checked as text. Thirteen mutations must each change one line and make a case go wrong. The
  fixture directory is removed by a trap. It runs under sh, bash, dash, and zsh.

```sh
root=$(pwd)
oc="$root/workflows/output-compliance.md"
failures=0
fail_case() { echo "FAIL V3.38: $1"; failures=1; }
for t in awk grep sed cmp mktemp head ls tr; do
  command -v "$t" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.38: $t is not available"; exit 2; }
done
fx="$(mktemp -d "${TMPDIR:-/tmp}/v338.XXXXXX")" || exit 2
trap 'rm -rf "$fx"' EXIT INT TERM
extract() { awk -v n="$1" 'index($0, n "() {") == 1 { f = 1 } f { print } f && /^\}$/ { exit }' "$oc"; }
extract sweep_run > "$fx/wrap.sh"
extract decision_record_check > "$fx/rec.sh"
[ -s "$fx/wrap.sh" ] || fail_case "sweep_run is not defined in workflows/output-compliance.md"
[ -s "$fx/rec.sh" ] || fail_case "decision_record_check is not defined in workflows/output-compliance.md"
mkdir "$fx/bin" "$fx/doc" "$fx/tmp"
printf '%s\n' '#!/bin/sh' 'echo "fake awk failure" >&2' 'exit 2' > "$fx/bin/awk"
chmod +x "$fx/bin/awk"
printf '%s\n' '| Pattern | Force | Consumers |' '|---|---|---|' '| Decorator | a failure is silent | a.sh:1, b.sh:2 |' > "$fx/doc/rec.md"

# $1 = wrapper file, $2 = detector file; prints one line for each case that goes wrong.
cases() {
  (
    . "$1"; . "$2"
    chk() { [ "$2" = "$3" ] || echo "case $1: got [$2]"; }
    has() { printf '%s\n' "$2" | grep -qF -- "$3" || echo "case $1: lacks [$3] in [$2]"; }
    quiet() { echo "finding one"; return 1; }
    silent() { return 0; }
    noisy() { echo "awk: syntax error" >&2; echo "finding two"; }
    showvar() { echo "[$changed_paths]"; }
    args() { printf '%s|' "$@"; }
    setvar() { zz_set=1; }
    got=$(sweep_run quiet 2>&1); chk finding-kept "$got" "finding one"
    got=$(sweep_run silent 2>&1); chk silent-stays-silent "$got" ""
    got=$(sweep_run noisy 2>&1)
    has noisy-reported "$got" "NOT VERIFIED SWEEP: noisy wrote to stderr"
    has noisy-first-line "$got" "awk: syntax error"
    has noisy-stdout-kept "$got" "finding two"
    sweep_run noisy 2> "$fx/err" > /dev/null; [ ! -s "$fx/err" ] || echo "case stderr-not-raw: stderr reached the caller"
    sweep_run quiet > /dev/null 2>&1; chk status-ignored "$?" 0
    sweep_run setvar; chk current-shell "${zz_set:-}" 1
    got=$(sweep_run args "a b" c); chk arguments-kept "$got" "a b|c|"
    got=$(changed_paths=abc sweep_run showvar); chk prefix-assignment "$got" "[abc]"
    got=$(ZSH_VERSION=5 sweep_run quiet 2>&1); has zsh-refused "$got" "run under POSIX sh"
    case "$got" in *"finding one"*) echo "case zsh-ran: the detector ran under zsh" ;; esac
    got=$( mktemp() { return 1; }; sweep_run quiet 2>&1 )
    has mktemp-failure-reported "$got" "could not create a temporary file, so quiet ran unwrapped"
    has mktemp-failure-runs "$got" "finding one"
    TMPDIR="$fx/tmp" sweep_run noisy > /dev/null 2>&1; TMPDIR="$fx/tmp" sweep_run quiet > /dev/null 2>&1
    chk temp-removed "$(ls "$fx/tmp" | wc -l | tr -d ' ')" 0
    got=$(sweep_run zz_undefined_check . 2>&1); has undefined-detector "$got" "NOT VERIFIED SWEEP: zz_undefined_check wrote to stderr"
    got=$(PATH="$fx/bin:$PATH" sweep_run decision_record_check "$fx/doc" rec.md 2>&1)
    has awk-failure-reported "$got" "NOT VERIFIED SWEEP: decision_record_check wrote to stderr"
  )
}
cases "$fx/wrap.sh" "$fx/rec.sh" > "$fx/defects"
while IFS= read -r d; do fail_case "$d"; done < "$fx/defects"
# srp_claim_check reaches its awk only after another detector lists a unit; its two lines are checked as text.
[ "$(sed -n '/^srp_claim_check() {/,/^}/p' "$oc" | grep -A1 'jobs="\$(awk' | grep -c '2>/dev/null')" -eq 0 ] \
  || fail_case "srp_claim_check hides the stderr of its awk"

mut_total=0; mut_detected=0
mutate() { # $1 = name, $2 = sed expression applied to the wrapper, or to the detector for redirect-restored
  mut_total=$((mut_total+1))
  w="$fx/wrap.sh"; r="$fx/rec.sh"
  case "$1" in redirect-restored) sed "$2" "$fx/rec.sh" > "$fx/m.sh"; r="$fx/m.sh" ;; *) sed "$2" "$fx/wrap.sh" > "$fx/m.sh"; w="$fx/m.sh" ;; esac
  if cmp -s "$fx/m.sh" "$fx/wrap.sh" || cmp -s "$fx/m.sh" "$fx/rec.sh"; then fail_case "mutation $1 changed nothing"; return; fi
  if [ -n "$(cases "$w" "$r" 2> /dev/null)" ]; then mut_detected=$((mut_detected+1)); else fail_case "mutation $1 was not detected"; fi
}
mutate stderr-ignored 's/if \[ -s "\$sr_err" \]; then/if false; then/'
mutate stderr-to-null 's#^  "\$@" 2> "\$sr_err"$#  "$@" 2>/dev/null#'
mutate subshell 's#^  "\$@" 2> "\$sr_err"$#  ( "$@" 2> "$sr_err" )#'
mutate temp-kept 's/^  rm -f "\$sr_err"$/  :/'
mutate mktemp-failure-silent '/could not create a temporary file/d'
mutate zsh-guard-off 's/-n "\${ZSH_VERSION:-}"/-n ""/'
mutate arguments-split 's#^  "\$@" 2> #  $@ 2> #'
mutate status-leaked 's/^  return 0$/  return 1/'
mutate mktemp-failure-skips 's/"\$@"; return 0/return 0/'
mutate first-line-dropped 's/: \$(head -n 1 "\$sr_err")//'
mutate stdout-dropped 's#^  "\$@" 2> "\$sr_err"$#  "$@" >/dev/null 2> "$sr_err"#'
mutate name-dropped 's/NOT VERIFIED SWEEP: \$sr_name wrote/NOT VERIFIED SWEEP: wrote/'
mutate redirect-restored "s#{on=0}' \"\\\$root/\\\$f\" |#{on=0}' \"\\\$root/\\\$f\" 2>/dev/null |#"
printf 'V3.38 probe: mutations detected=%s of %s\n' "$mut_detected" "$mut_total"
[ "$mut_total" -eq 13 ] || fail_case "the mutation list holds $mut_total mutations, not 13"
[ "$failures" -eq 0 ] && echo "V3.38 PASS" || echo "V3.38 FAIL"
[ "$failures" -eq 0 ]
```

- V3.39 the changed-value detector reads one hunk at a time and clears a candidate only by an exact manifest line (R-223). The
  block extracts `bounded`, `changed_value_candidates`, and `changed_value_check` from `workflows/output-compliance.md` and runs
  them over a fixture repository with five edited files. An empty manifest reports exactly seven candidates, one for each
  number: both numbers of a line, a number that moves to another hunk, a number of a SQL comment that starts with `--`, and a
  number of a deleted file. A renamed identifier that keeps its number is not reported. A manifest that names the old value
  right after the path clears its candidate; one that names only the new value, another path, or a path that differs in a
  character the old pattern read as a wildcard clears nothing. A base that does not resolve and a missing manifest print
  `NOT VERIFIED SCOPE-002:` and no `FAIL`. Eleven mutations must each change one line and make a case go wrong. The fixture
  directory is removed by a trap. It runs under sh, bash, dash, and zsh.

```sh
root=$(pwd)
oc="$root/workflows/output-compliance.md"
failures=0
fail_case() { echo "FAIL V3.39: $1"; failures=1; }
for t in awk grep sed cmp mktemp git perl; do
  command -v "$t" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.39: $t is not available"; exit 2; }
done
fx="$(mktemp -d "${TMPDIR:-/tmp}/v339.XXXXXX")" || exit 2
trap 'rm -rf "$fx"' EXIT INT TERM
extract() { awk -v n="$1" 'index($0, n "() {") == 1 { f = 1 } f { print } f && /^\}$/ { exit }' "$oc"; }
for fn in bounded changed_value_candidates changed_value_check; do
  extract "$fn" > "$fx/one.sh"
  [ -s "$fx/one.sh" ] || fail_case "$fn is not defined in workflows/output-compliance.md"
  cat "$fx/one.sh" >> "$fx/det.sh"
done

# A base commit with five files, then one edit in each; the working tree is compared with HEAD.
git init -q "$fx/repo" || exit 2
cd "$fx/repo" || exit 2
printf '%s\n' 'export const config = {' '  busy_timeout: 5000,' '  retries: 3,' '};' > store.ts
{ echo 'export const a = 10;'; i=0; while [ "$i" -lt 10 ]; do echo '// filler'; i=$((i+1)); done; echo 'export const b = 77;'; } > lim.ts
printf '%s\n' 'export const w = { a: 10, b: 20 };' > two.ts
printf '%s\n' '-- limit 7' > q.sql
printf '%s\n' 'export const t = 30;' > old.ts
git add -A && git -c user.name=v339 -c user.email=v339@example.invalid commit -qm base || exit 2
sed -e 's/5000/500/' -e 's/retries/maxRetries/' store.ts > store.tmp && mv store.tmp store.ts
sed -e '1s/10/77/' -e '12s/77/5/' lim.ts > lim.tmp && mv lim.tmp lim.ts
sed -e 's/10/11/' -e 's/20/21/' two.ts > two.tmp && mv two.tmp two.ts
sed 's/7/8/' q.sql > q.tmp && mv q.tmp q.sql
rm old.ts

: > "$fx/empty.txt"
printf '%s\n' 'store.ts 5000 => 500' 'lim.ts 10 => 77' 'lim.ts 77 => 5' 'old.ts 30 => 0' 'q.sql 7 => 8' 'two.ts 10 => 11' 'two.ts 20 => 21' > "$fx/all.txt"
printf '%s\n' 'store.ts busy_timeout 500 => 5000' > "$fx/newvalue.txt"
printf '%s\n' 'src/store.ts 5000 => 500' > "$fx/otherpath.txt"
printf '%s\n' 'storeXts 5000 => 500' > "$fx/regex.txt"
printf '%s\n' 'store.ts busy_timeout 5000 => 500' > "$fx/old-style.txt"
# The seven candidates of the edits, in the order git lists the files. retries: 3 renamed to maxRetries: 3 is not one.
printf '%s\n' 'lim.ts:1: 10' 'lim.ts:12: 77' 'old.ts:1: 30' 'q.sql:1: 7' 'store.ts:2: 5000' 'two.ts:1: 10' 'two.ts:1: 20' \
  | sed 's/^\(.*\): \([0-9]*\)$/FAIL SCOPE-002: \1: candidate changed value \2 is not named in the scope manifest (M-79)/' > "$fx/expected"

# $1 = detector file; prints one line for each case that goes wrong, then "end".
cases() {
  (
    . "$1"; cd "$fx/repo" || exit 1
    chk() { [ "$2" = "$3" ] || echo "case $1: got [$2]"; }
    has() { printf '%s\n' "$2" | grep -qF -- "$3" || echo "case $1: lacks [$3] in [$2]"; }
    lacks() { printf '%s\n' "$2" | grep -qF -- "$3" && echo "case $1: has [$3] in [$2]"; }
    got=$(changed_value_check . "$fx/empty.txt" HEAD 2>&1); chk candidates "$got" "$(cat "$fx/expected")"
    got=$(changed_value_check . "$fx/all.txt" HEAD 2>&1); chk all-named "$got" ""
    got=$(changed_value_check . "$fx/newvalue.txt" HEAD 2>&1); has new-value-clears-nothing "$got" "store.ts:2: candidate changed value 5000"
    got=$(changed_value_check . "$fx/otherpath.txt" HEAD 2>&1); has other-path-clears-nothing "$got" "store.ts:2: candidate changed value 5000"
    got=$(changed_value_check . "$fx/regex.txt" HEAD 2>&1); has path-is-not-a-pattern "$got" "store.ts:2: candidate changed value 5000"
    got=$(changed_value_check . "$fx/old-style.txt" HEAD 2>&1); lacks old-style-line "$got" "store.ts:2"
    got=$(changed_value_check . "$fx/empty.txt" nosuchrev 2>&1)
    has git-failure-reported "$got" "NOT VERIFIED SCOPE-002: git diff against nosuchrev failed"
    lacks git-failure-no-fail "$got" "FAIL SCOPE-002"
    got=$(changed_value_check . "$fx/absent.txt" HEAD 2>&1)
    has manifest-missing-reported "$got" "NOT VERIFIED SCOPE-002: the scope manifest"
    lacks manifest-missing-no-fail "$got" "FAIL SCOPE-002"
    echo end
  )
}
cases "$fx/det.sh" > "$fx/out"
grep -qx end "$fx/out" || fail_case "the cases did not complete"
grep -vx end "$fx/out" > "$fx/defects"
while IFS= read -r d; do fail_case "$d"; done < "$fx/defects"

mut_total=0; mut_detected=0
mutate() { # $1 = name, $2 = sed expression applied to the detector file
  mut_total=$((mut_total+1))
  sed "$2" "$fx/det.sh" > "$fx/m.sh"
  if cmp -s "$fx/m.sh" "$fx/det.sh"; then fail_case "mutation $1 changed nothing"; return; fi
  if [ -n "$(cases "$fx/m.sh" 2> /dev/null | grep -vx end)" ]; then mut_detected=$((mut_detected+1)); else fail_case "mutation $1 was not detected"; fi
}
mutate addset-not-reset 's/^      split("", addset)$//'
mutate break-restored 's/print f ":" remln\[k\] ": " p\[i\]/{ print f ":" remln[k] ": " p[i]; break }/'
mutate header-guard-off 's#^    !inh && /^--- /#    /^--- /#'
mutate path-as-pattern 's#index(\$0, f " ") == 1#\$0 ~ ("^" f " ")#'
mutate old-value-whole-line 's/ if (k) r = substr(r, 1, k - 1)//'
mutate deleted-file-off 's# if (f == "/dev/null") f = old;##'
mutate git-failure-silent 's/NOT VERIFIED SCOPE-002: git diff against \$base failed, so the changed values are not checked (M-79)//'
mutate manifest-missing-silent 's/NOT VERIFIED SCOPE-002: the scope manifest \$manifest does not exist, so no changed value can be cleared (M-79)//'
mutate removals-not-reset 's/^      nrem = 0$//'
mutate path-as-substring 's#index(\$0, f " ") == 1#index(\$0, f " ") > 0#'
mutate file-wide-scope 's#^    /\^@@/{ flush(); inh = 1;#    /^@@/{ inh = 1;#'
printf 'V3.39 probe: mutations detected=%s of %s\n' "$mut_detected" "$mut_total"
[ "$mut_total" -eq 11 ] || fail_case "the mutation list holds $mut_total mutations, not 11"
[ "$failures" -eq 0 ] && echo "V3.39 PASS" || echo "V3.39 FAIL"
[ "$failures" -eq 0 ]
```

- V3.40 CLAIM-001 does not read a name as a claim that cites an artifact (R-224). The block extracts `claim_text` and
  `claim_check` from `workflows/output-compliance.md` and runs each case as a one-line document with its expected number of
  findings of the "claim that cites an artifact" kind. Not read as claims: an uppercase identifier such as `EVIDENCE-001`, and a
  name that has the word inside it (`x_evidence`, `gate_evidence_check`). Still read as claims: the word `evidence` or
  `evidencia` on its own, an identifier and the word in the same line, `evidence-based` (a stated limit), a screenshot, a
  capture, and an image file. Five mutations must each change one line and make a case go wrong. The fixture directory is
  removed by a trap. It runs under sh, bash, dash, and zsh.

```sh
root=$(pwd)
oc="$root/workflows/output-compliance.md"
failures=0
fail_case() { echo "FAIL V3.40: $1"; failures=1; }
for t in awk grep sed cmp mktemp; do
  command -v "$t" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.40: $t is not available"; exit 2; }
done
fx="$(mktemp -d "${TMPDIR:-/tmp}/v340.XXXXXX")" || exit 2
trap 'rm -rf "$fx"' EXIT INT TERM
extract() { awk -v n="$1" 'index($0, n "() {") == 1 { f = 1 } f { print } f && /^\}$/ { exit }' "$oc"; }
for fn in claim_text claim_check; do
  extract "$fn" > "$fx/one.sh"
  [ -s "$fx/one.sh" ] || fail_case "$fn is not defined in workflows/output-compliance.md"
  cat "$fx/one.sh" >> "$fx/det.sh"
done

# Each case: findings of "claim that cites an artifact" | one-line document.
cat > "$fx/cases.txt" <<'EOF'
0|The EVIDENCE-001 detector reports it.
0|See EVIDENCE-001 for the rule.
0|The x_evidence value is set.
0|Run gate_evidence_check first.
1|The evidence is in the report.
1|La evidencia esta en el informe.
1|Evidence: run 3 passed.
1|The EVIDENCE-001 detector and the evidence in the log.
1|Evidence-based review of the diff.
1|A screenshot is attached.
1|Una captura del error.
1|See diagram.png for the layout.
EOF

# $1 = detector file; prints one line for each case that goes wrong, then "end".
cases() {
  (
    . "$1"
    while IFS='|' read -r want text; do
      printf '%s\n' "$text" > "$fx/d.md"
      got=$(claim_check "$fx" d.md 2>&1 | grep -c 'claim that cites an artifact')
      [ "$got" = "$want" ] || echo "case [$text]: expected $want, got $got"
    done < "$fx/cases.txt"
    echo end
  )
}
cases "$fx/det.sh" > "$fx/out"
grep -qx end "$fx/out" || fail_case "the cases did not complete"
grep -vx end "$fx/out" > "$fx/defects"
while IFS= read -r d; do fail_case "$d"; done < "$fx/defects"

mut_total=0; mut_detected=0
mutate() { # $1 = name, $2 = sed expression applied to the detector file
  mut_total=$((mut_total+1))
  sed "$2" "$fx/det.sh" > "$fx/m.sh"
  if cmp -s "$fx/m.sh" "$fx/det.sh"; then fail_case "mutation $1 changed nothing"; return; fi
  if [ -n "$(cases "$fx/m.sh" 2> /dev/null | grep -vx end)" ]; then mut_detected=$((mut_detected+1)); else fail_case "mutation $1 was not detected"; fi
}
mutate old-pattern 's#(^|\[^A-Za-z0-9_\])(evidence|evidencia)(\\$|\[^A-Za-z0-9_-\]|-(\\$|\[^0-9\]))#evidence|evidencia#'
mutate no-leading-boundary 's#(^|\[^A-Za-z0-9_\])(evidence|evidencia)#(evidence|evidencia)#'
mutate no-number-exception 's#|-(\\$|\[^0-9\]))#)#'
mutate spanish-dropped 's#(evidence|evidencia)#(evidence)#'
mutate artifact-words-dropped 's#capturas?|screenshots?|##'
printf 'V3.40 probe: mutations detected=%s of %s\n' "$mut_detected" "$mut_total"
[ "$mut_total" -eq 5 ] || fail_case "the mutation list holds $mut_total mutations, not 5"
[ "$failures" -eq 0 ] && echo "V3.40 PASS" || echo "V3.40 FAIL"
[ "$failures" -eq 0 ]
```

- V3.41 the Skill Gate (M-138, R-225). The block reads the section "Skill Gate (M-138)" of `workflows/self-learning.md` by its
  heading, so a word elsewhere in the file does not count. The section must hold the five outputs, the four causes, the
  allowed-output table with its six rows (the rows of Learned, not enforced and of Repetition never allow `NO_ACTION` or
  `USE_EXISTING`), the four gate statuses, the id grammar, the single-writer sentence, the instruction to the learning cycle,
  and the four functions. The reworded `repetido` and Repetition text of `workflows/self-learning.md`, the Phase 5, Phase 10,
  and Learning Cycle clauses of `workflows/task-to-code.md`, the `Gate` field of `workflows/session-resilience.md`, and the
  anchor on the eight surfaces of M-138 must be present. The block extracts `gate_key`, `gate_id_valid`, `gate_r`, and
  `gate_next_nn` from the section and tests them on fixtures: keys, valid and invalid ids, `R` over a fixture index with ISO
  dates and entries whose check is `-`, and the next `nn`. Twenty mutations of copies of nine files must each change one line
  and be reported, and none writes a retired wording, because section 6.6 reads every `.md` file except
  `references/mandatory-rules.md` for them. Limits: the block reads text and tests the functions on fixtures; it does not prove
  that a learning cycle calls the functions, that a record is made, or that the user approved a Skill write. The decision record
  0013 states these limits, and the behavioral scenario is their only evidence. The fixture directory is removed by a trap. It
  runs under sh, bash, dash, and zsh.

```sh
root=$(pwd)
sl="$root/workflows/self-learning.md"
failures=0
fail_case() { echo "FAIL V3.41: $1"; failures=1; }
for t in awk grep sed tr cut cmp mktemp cp seq; do
  command -v "$t" >/dev/null 2>&1 || { echo "NOT VERIFIED V3.41: $t is not available"; exit 2; }
done
fx="$(mktemp -d "${TMPDIR:-/tmp}/v341.XXXXXX")" || exit 2
trap 'rm -rf "$fx"' EXIT INT TERM
anchor='Skill Gate before any Skill write (M-138)'
files='AGENTS.md README.md agents/orchestrator.md integrations/skill-catalog.md references/mandatory-rules.md references/system-workflow-regression-matrix.md workflows/self-learning.md workflows/session-resilience.md workflows/task-to-code.md'

# $1 = a repository root. Prints one FAIL line for each gate text that is missing. A word outside the section does not count.
gate_text_check() {
  r="$1"
  s=$(awk '/^### Skill Gate \(M-138\)$/ { on = 1; print; next } on && /^##+ / { exit } on { print }' "$r/workflows/self-learning.md")
  [ -n "$s" ] || { echo "FAIL SKILL-GATE-001: workflows/self-learning.md has no Skill Gate section"; return 0; }
  flat=$(printf '%s\n' "$s" | tr '\n' ' ' | tr -s ' ')
  for w in '`NO_ACTION`' '`USE_EXISTING`' '`EXTEND`' '`GUARDRAIL`' '`CREATE`' '`instruction`' '`context`' '`tool`' '`bug`' \
    '`gate-proposed`' '`gate-applied`' '`gate-rejected`' '`gate-closed`' 'G.<key>.<yyyymmdd>.<nn>' \
    'Reuse comes before adjusting, and adjusting before creating' 'Only a learning cycle writes the index and the gate files' \
    'The learning cycle computes the key, the id, `nn`, and `R` with these functions' \
    'gate_key() {' 'gate_id_valid() {' 'gate_r() {' 'gate_next_nn() {'; do
    printf '%s\n' "$flat" | grep -qF -- "$w" || echo "FAIL SKILL-GATE-001: the Skill Gate section lacks: $w"
  done
  for c in 'Task defect' 'No action' 'System gap' 'Learned, not enforced' 'Repetition' 'User request or external Skill install'; do
    printf '%s\n' "$s" | grep -q "^| $c |" || echo "FAIL SKILL-GATE-001: the allowed-output table has no row for: $c"
  done
  for c in 'Learned, not enforced' 'Repetition'; do
    row=$(printf '%s\n' "$s" | grep "^| $c |" | head -n 1)
    case "$row" in *NO_ACTION*|*USE_EXISTING*) echo "FAIL SKILL-GATE-001: the allowed outputs of $c include NO_ACTION or USE_EXISTING" ;; esac
  done
  need() { tr '\n' ' ' < "$r/$1" | tr -s ' ' | grep -qF -- "$2" || echo "FAIL SKILL-GATE-001: $1 lacks: $2"; }
  need workflows/self-learning.md 'a gate record is opened for the unit that should have prevented the error'
  need workflows/self-learning.md 'Defect of the task, and a gate record: `EXTEND` of the unit that should have prevented the error'
  need workflows/self-learning.md 'each failing check of step 1, with this table'
  need workflows/self-learning.md 'Phase 1 never applies a proposal'
  need workflows/task-to-code.md 'A Skill is written only after its approval (M-138)'
  need workflows/task-to-code.md 'marked `enforced` or `repetido`'
  need workflows/task-to-code.md 'and each failing check of step 1, is classified'
  need workflows/task-to-code.md 'The cycle converts the `Gate` field of the checkpoint'
  need workflows/task-to-code.md 'The record block is appended last'
  need workflows/session-resilience.md 'The `Gate` field, one entry for each Skill proposal'
  for f in $files; do
    case "$f" in workflows/session-resilience.md) continue ;; esac # its surface is checked by the need above, the registry row does not list it
    need "$f" "$anchor"
  done
}

defects=$(gate_text_check "$root")
[ -z "$defects" ] || { printf '%s\n' "$defects"; failures=1; }

# Part 2: the four functions of the section, extracted and tested themselves.
for fn in gate_key gate_id_valid gate_r gate_next_nn; do
  sed -n "/^$fn() {/,/^}/p" "$sl"
done > "$fx/fn.sh"
[ "$(grep -c '^[a-z_]*() {' "$fx/fn.sh")" -eq 4 ] || fail_case "the four functions are not all defined in the Skill Gate section"
printf '%s\n' 'id|scope|status|check|source|date|path' \
  'L-20261001-pkg-dts-rule|global|enforced|PKG-DTS-001|x|2026-10-01|global/a.md' \
  'L-20261002-noCheck-entry|global|aprendido|-|x|2026-10-02|global/b.md' \
  'L-20261003-other|global|enforced|OTHER-001|x|2026-10-03|global/c.md' \
  'G.pkg-dts-001.20261005.01|global|gate-applied|PKG-DTS-001|x|2026-10-05|global/gates/g1.md' \
  'G.pkg-dts-001.20261215.01|global|gate-proposed|PKG-DTS-001|x|2026-12-15|global/gates/g2.md' \
  'G.other-001.20261215.01|global|gate-closed|OTHER-001|x|2026-12-15|global/gates/g3.md' \
  'L-20261220-pkg-dts-late|global|enforced|PKG-DTS-001|x|2026-12-20|global/d.md' | tr '|' '\t' > "$fx/index.tsv"
printf '%s\n' 'id|scope|status|check|source|date|path' 'G.k.20261215.99|global|gate-closed|-|x|2026-12-15|p' | tr '|' '\t' > "$fx/full.tsv"
(
  . "$fx/fn.sh"
  chk() { [ "$2" = "$3" ] || echo "case $1: got [$2], expected [$3]"; }
  chk key-upper "$(gate_key 'PKG-DTS-001')" pkg-dts-001
  chk key-symbols "$(gate_key 'Audit_Skip Check')" audit-skip-check
  chk key-trim "$(gate_key '--a--')" a
  chk key-cut "$(gate_key "$(printf 'a%.0s' $(seq 1 50))")" "$(printf 'a%.0s' $(seq 1 40))"
  chk key-cut-trim "$(gate_key "$(printf 'a%.0s' $(seq 1 39))-bcd")" "$(printf 'a%.0s' $(seq 1 39))"
  gate_key '' > /dev/null; chk key-empty "$?" 1
  gate_key '---' > /dev/null; chk key-only-symbols "$?" 1
  for id in G.pkg-dts-001.20261215.01 G.a.20260101.99; do gate_id_valid "$id"; chk "id-valid $id" "$?" 0; done
  for id in G.a.b.20261215.01 G..20261215.01 G.k.20261215.00 G.k.20261215.100 G.k.2026121.01 G.K.20261215.01 G.-k.20261215.01 G.k-.20261215.01 L-20261215-k G.k.20261215.1x; do
    gate_id_valid "$id"; chk "id-invalid $id" "$?" 1
  done
  gate_id_valid "G.$(printf 'a%.0s' $(seq 1 41)).20261215.01"; chk id-key-too-long "$?" 1
  gate_id_valid G.pkg-dts-001.20261215.01 "$fx/index.tsv"; chk id-duplicate "$?" 1
  gate_id_valid G.pkg-dts-001.20261215.02 "$fx/index.tsv"; chk id-new "$?" 0
  chk r-three "$(gate_r "$fx/index.tsv" pkg-dts-001 20261215 02)" 3
  chk r-two "$(gate_r "$fx/index.tsv" pkg-dts-001 20261215 01)" 2
  chk r-slug "$(gate_r "$fx/index.tsv" nocheck-entry 20261215 01)" 1
  chk r-other "$(gate_r "$fx/index.tsv" other-001 20261215 01)" 1
  chk r-none "$(gate_r "$fx/index.tsv" unknown-key 20261215 01)" 0
  chk r-missing-file "$(gate_r "$fx/absent.tsv" pkg-dts-001 20261215 01)" 0
  chk nn-next "$(gate_next_nn "$fx/index.tsv" pkg-dts-001 20261215)" 02
  chk nn-new-day "$(gate_next_nn "$fx/index.tsv" pkg-dts-001 20270101)" 01
  chk nn-missing-file "$(gate_next_nn "$fx/absent.tsv" pkg-dts-001 20261215)" 01
  gate_next_nn "$fx/full.tsv" k 20261215 > /dev/null; chk nn-full "$?" 1
  key=a; d=b; nn=c; rest=d; k=e; m=f
  gate_key x > /dev/null; gate_id_valid G.abc.20261215.01; gate_next_nn "$fx/index.tsv" abc 20261215 > /dev/null
  chk no-leak "$key $d $nn $rest $k $m" "a b c d e f"
) > "$fx/fn-defects" 2>&1
while IFS= read -r d; do fail_case "$d"; done < "$fx/fn-defects"

# Part 3: twenty mutations of copies of the nine files; each applies one sed script to one file, never writes a retired wording, and must be reported.
mt=0; md=0
mut() { # $1 = name, $2 = file, $3 = sed expression
  mt=$((mt+1))
  rm -rf "$fx/t"; mkdir -p "$fx/t"
  for f in $files; do mkdir -p "$fx/t/$(dirname "$f")"; cp "$root/$f" "$fx/t/$f"; done
  sed "$3" "$root/$2" > "$fx/t/$2"
  if cmp -s "$fx/t/$2" "$root/$2"; then fail_case "mutation $1 changed nothing"; return; fi
  case "$(gate_text_check "$fx/t")" in *"FAIL SKILL-GATE-001"*) md=$((md+1)) ;; *) fail_case "mutation $1 was not detected" ;; esac
}
sg=workflows/self-learning.md; tc=workflows/task-to-code.md
mut section-heading "$sg" 's@^### Skill Gate (M-138)$@### Skill Gate@'
mut output-guardrail "$sg" 's@`GUARDRAIL`@GUARDRAIL@g'
mut cause-tool "$sg" 's@`tool`@tool@g'
mut status-closed "$sg" 's@`gate-closed`@gate-closed@g'
mut repetition-allows-no-action "$sg" 's@^| Repetition | `EXTEND` of the unit@| Repetition | `NO_ACTION`, `EXTEND` of the unit@'
mut learned-allows-use-existing "$sg" 's@^| Learned, not enforced | `EXTEND` of the check that missed@| Learned, not enforced | `USE_EXISTING`, `EXTEND` of the check that missed@'
mut single-writer "$sg" 's@Only a learning cycle writes the index and the gate files\.@Any session writes the gate files.@'
mut cycle-instruction "$sg" 's@with these functions@with some functions@'
mut function-renamed "$sg" 's@^gate_r() {@gate_rr() {@'
mut repetido-text "$sg" 's@a gate record is opened for the unit that should have prevented the error@nothing is opened@'
mut repetition-action "$sg" 's@Defect of the task, and a gate record: @Defect of the task, and @'
mut preference-order "$sg" 's@Reuse comes before adjusting, and adjusting before creating@Reuse is optional@'
mut id-grammar "$sg" 's@G\.<key>\.<yyyymmdd>\.<nn>@G-<key>@g'
mut evaluate-preamble "$sg" 's@each failing check of step 1, with$@each failing check of step 1, without@'
mut task-anchor "$tc" 's@Skill Gate before any Skill write (M-138)@a Skill write@'
mut phase10 "$tc" 's@A Skill is written only after its approval (M-138)@A Skill is written@'
mut step1-repetido "$tc" 's@marked `enforced` or `repetido`@marked `enforced`@'
mut record-last "$tc" 's@The record block is appended last@The record block is appended@'
mut gate-field "workflows/session-resilience.md" 's@The `Gate` field, one entry@The field, one entry@'
mut readme-anchor README.md 's@Skill Gate before any Skill write (M-138)@a Skill write@'
printf 'V3.41 probe: mutations detected=%s of %s\n' "$md" "$mt"
[ "$mt" -eq 20 ] || fail_case "the mutation list holds $mt mutations, not 20"
[ "$failures" -eq 0 ] && echo "V3.41 PASS" || echo "V3.41 FAIL"
[ "$failures" -eq 0 ]
```

- V3.42 the Skill evals (M-138, R-226). The block extracts `bounded` and the six functions of `skill_eval_check` from `workflows/output-compliance.md`
  and the six functions of the judge from `evals/judge.md`, asserts that each extracted file parses under `sh -n` (the range of an extraction ends
  at the first `}` at column zero), and tests them. The detector runs on a temporary git repository with a known history: a compliant registry
  gives no output; a root without the marker, and a list that names no path under `skills/` or `evals/`, give no output; an unreadable list, an empty
  `skills/`, and a commit that git cannot resolve give `NOT VERIFIED SKILL-EVAL-001`; a wrong header, a row with 6 or 8 cells, a duplicate, a Skill
  with no row, and a row with no Skill give `SKILL-EVAL-001`; a bad status, a bad `legacy` or `since`, a `spec` that is not `evals/skills/<name>.md`, a
  bad `result`, and an invalid date (a leap day of 2000 is valid, one of 2100 is not) give `SKILL-EVAL-002`; a row that is not legacy and not passed,
  and a passed row with no specification file, give `SKILL-EVAL-003`; a legacy row for a new Skill and an old Skill with no legacy mark give
  `SKILL-EVAL-004`. The judge is tested for each exit site of each function: the grammar of the numbers, the extraction of findings (an absolute path,
  the physical form of the root, a range, trailing punctuation, a number that starts with zero), the validation of the planted and findings files, the matching rule (a line within 3,
  a line at 4, a repeated finding, one finding for two defects, overlapping lines, another path, an empty findings file), the integer comparison, the
  pooling, and the comparison of two arms with its precedence of exit statuses. A phrase check (`FAIL EVAL-TEMPLATE-001`) reads the fields of
  `evals/TEMPLATE.md`, the sections of `evals/external-auditor-model.md`, and the presence of the condition text on the surfaces. Each condition has a
  mutation (40 in all), and none writes a retired wording. Limits: the block reads text and tests the functions on fixtures; it does not prove that an eval ran,
  that a result is real, that a candidate was written outside `skills/`, or that a Skill was not written by hand into `skills/`. The fixture directory
  is removed by a trap. It runs under sh, bash, dash, and zsh.

```sh
root=$(pwd)
oc="$root/workflows/output-compliance.md"
jm="$root/evals/judge.md"
failures=0
fail_case() { echo "FAIL V3.42: $1"; failures=1; }
for t in awk grep sed tr cut cmp mktemp cp git perl ls sh; do
  command -v "$t" > /dev/null 2>&1 || { echo "NOT VERIFIED V3.42: $t is not available"; exit 2; }
done
fx="$(mktemp -d "${TMPDIR:-/tmp}/v342.XXXXXX")" || exit 2
trap 'rm -rf "$fx"' EXIT INT TERM
extract() { awk -v n="$1" 'index($0, n "() {") == 1 { f = 1 } f { print } f && /^\}$/ { exit }' "$2"; }
for fn in bounded skill_eval_applies skill_eval_date skill_eval_table skill_eval_rows skill_eval_legacy skill_eval_check; do extract "$fn" "$oc"; done > "$fx/det.sh"
for fn in eval_thousandths eval_extract_findings eval_judge_validate eval_judge_score eval_pool eval_compare; do extract "$fn" "$jm"; done > "$fx/judge.sh"
[ "$(grep -c '^[a-z_]*() {' "$fx/det.sh")" -eq 7 ] || fail_case "workflows/output-compliance.md does not define bounded and the six detector functions"
[ "$(grep -c '^[a-z_]*() {' "$fx/judge.sh")" -eq 6 ] || fail_case "evals/judge.md does not define its six functions"
sh -n "$fx/det.sh" || fail_case "the detector functions do not parse"
sh -n "$fx/judge.sh" || fail_case "the judge functions do not parse"

# The detector, on a temporary repository: alpha exists at the base commit, beta is a new Skill.
det_cases() { # $1 = the file of detector functions; prints one line for each case that goes wrong, then "end"
  (
    . "$1"
    r="$fx/repo"; rm -rf "$r"
    mkdir -p "$r/skills/alpha" "$r/references" "$r/evals/skills"
    : > "$r/AGENTS.md"; : > "$r/references/mandatory-rules.md"; echo alpha > "$r/skills/alpha/SKILL.md"
    git -C "$r" init -q && git -C "$r" add -A &&
      git -C "$r" -c user.name=v342 -c user.email=v342@example.invalid commit -q -m base || echo "case repository: git failed"
    c1=$(git -C "$r" rev-parse HEAD)
    mkdir -p "$r/skills/beta"; echo beta > "$r/skills/beta/SKILL.md"; echo spec > "$r/evals/skills/beta.md"
    head7='| skill | status | legacy | since | spec | result | date |'
    ga="| alpha | unmeasured | yes | $c1 | - | - | - |"
    gb='| beta | passed | - | - | evals/skills/beta.md | R1 | 2000-02-29 |'
    reg() { { printf '%s\n' '# Skill Eval Registry' '' "$head7" '|---|---|---|---|---|---|---|'; for row in "$@"; do printf '%s\n' "$row"; done; } > "$r/evals/registry.md"; }
    printf '%s\n' 'skills/beta/SKILL.md' > "$fx/list-skills"; printf '%s\n' 'README.md' > "$fx/list-other"
    ck() { out=$(skill_eval_check "$r" "$fx/list-skills" "$c1" 2>&1); }
    want() { # $1 = case, $2 = the text that must be in the output, or "none"
      case "$2" in
        none) [ -z "$out" ] || echo "case $1: expected no output, got [$out]" ;;
        *) printf '%s\n' "$out" | grep -qF -- "$2" || echo "case $1: lacks [$2] in [$out]" ;;
      esac
    }
    reg "$ga" "$gb"; ck; want compliant none
    rm -rf "$fx/other"; mkdir -p "$fx/other/skills/alpha"; echo a > "$fx/other/skills/alpha/SKILL.md"
    out=$(skill_eval_check "$fx/other" "$fx/list-skills" "$c1" 2>&1); want other-root none
    out=$(skill_eval_check "$r" "$fx/list-other" "$c1" 2>&1); want list-without-skills none
    out=$(skill_eval_check "$r" "$fx/absent" "$c1" 2>&1); want list-unreadable "NOT VERIFIED SKILL-EVAL-001"
    out=$(skill_eval_check "$r" "$fx/list-skills" 0000000000000000000000000000000000000000 2>&1); want commit-unresolved "NOT VERIFIED SKILL-EVAL-001"
    mv "$r/skills" "$r/skills-away"; mkdir "$r/skills"; ck; want empty-skills "NOT VERIFIED SKILL-EVAL-001"; rmdir "$r/skills"; mv "$r/skills-away" "$r/skills"
    head7='| skill | status | legacy |'; reg "$ga" "$gb"; ck; want wrong-header "FAIL SKILL-EVAL-001: evals/registry.md:3: "; head7='| skill | status | legacy | since | spec | result | date |'
    reg "$ga" "$gb" '| gamma | unmeasured | yes |'; ck; want six-cells "does not have 7 cells"
    reg "$ga" "$gb" "$ga | x |"; ck; want eight-cells "does not have 7 cells"
    reg "$ga" "$gb" "$ga"; ck; want duplicate "FAIL SKILL-EVAL-001"
    reg "$ga"; ck; want skill-without-row "FAIL SKILL-EVAL-001"
    reg "$ga" "$gb" "| gamma | unmeasured | yes | $c1 | - | - | - |"; ck; want row-without-skill "FAIL SKILL-EVAL-001"
    reg "$ga" '| beta | maybe | - | - | evals/skills/beta.md | R1 | 2000-02-29 |'; ck; want bad-status "FAIL SKILL-EVAL-002"
    reg "$ga" '| beta | passed | perhaps | - | evals/skills/beta.md | R1 | 2000-02-29 |'; ck; want bad-legacy "FAIL SKILL-EVAL-002"
    reg "| alpha | unmeasured | yes | 1111111111111111111111111111111111111111 | - | - | - |" "$gb"; ck; want bad-since "FAIL SKILL-EVAL-002"
    reg "$ga" '| beta | passed | - | abc | evals/skills/beta.md | R1 | 2000-02-29 |'; ck; want since-on-new-skill "FAIL SKILL-EVAL-002"
    reg "$ga" '| beta | passed | - | - | evals/skills/other.md | R1 | 2000-02-29 |'; ck; want bad-spec "FAIL SKILL-EVAL-002"
    reg "$ga" '| beta | passed | - | - | evals/skills/beta.md | -bad | 2000-02-29 |'; ck; want bad-result "FAIL SKILL-EVAL-002"
    reg "$ga" '| beta | passed | - | - | evals/skills/beta.md | R1 | 2100-02-29 |'; ck; want bad-leap-day "FAIL SKILL-EVAL-002"
    reg "$ga" '| beta | passed | - | - | evals/skills/beta.md | R1 | 2026-02-30 |'; ck; want bad-month-length "FAIL SKILL-EVAL-002"
    reg "| alpha | unmeasured | yes | $c1 | evals/skills/alpha.md | - | - |" "$gb"; ck; want unmeasured-with-spec "FAIL SKILL-EVAL-002"
    reg "$ga" '| beta | unmeasured | - | - | - | - | - |'; ck; want new-skill-not-passed "FAIL SKILL-EVAL-003"
    rm -f "$r/evals/skills/beta.md"; reg "$ga" "$gb"; ck; want passed-without-spec "FAIL SKILL-EVAL-003"; echo spec > "$r/evals/skills/beta.md"
    reg "$ga" "| beta | passed | yes | $c1 | evals/skills/beta.md | R1 | 2000-02-29 |"; ck; want legacy-row-for-new-skill "FAIL SKILL-EVAL-004"
    reg '| alpha | passed | - | - | evals/skills/alpha.md | R1 | 2000-02-29 |' "$gb"; ck; want old-skill-without-legacy "FAIL SKILL-EVAL-004"
    echo end
  )
}
det_cases "$fx/det.sh" > "$fx/det-out"
grep -qx end "$fx/det-out" || fail_case "the detector cases did not complete"
grep -vx end "$fx/det-out" > "$fx/det-defects"
while IFS= read -r d; do fail_case "$d"; done < "$fx/det-defects"

# The judge.
judge_cases() { # $1 = the file of judge functions; prints one line for each case that goes wrong, then "end"
  (
    . "$1"
    chk() { [ "$2" = "$3" ] || echo "case $1: got [$2], expected [$3]"; }
    rcs() { "$@" > /dev/null 2>&1; echo $?; }
    # the grammar of the numbers
    for pair in 0:0 1:1000 1.0:1000 1.00:1000 1.000:1000 0.8:800 0.125:125 0.05:50 0.0:0; do
      chk "thousandths ${pair%%:*}" "$(eval_thousandths "${pair%%:*}")" "${pair##*:}"
    done
    for bad in '' .8 01 1.5 -1 1e0 2 0.1234 abc 1.0000; do chk "thousandths-invalid [$bad]" "$(rcs eval_thousandths "$bad")" 2; done
    # the fixtures
    mkdir -p "$fx/real/src"; ln -s "$fx/real" "$fx/root"; : > "$fx/root/src/a.ts"
    printf '%s\n' '# planted' 'D-1 src/a.ts:10' 'D-2 src/a.ts:20' '' 'D-3 src/b.ts:5' > "$fx/planted"
    printf '%s\n' 'src/a.ts:10' 'src/a.ts:20' 'src/b.ts:5' > "$fx/f-all"
    printf '%s\n' './src/a.ts:13' 'src/a.ts:20' 'src/b.ts:5' > "$fx/f-dist3"
    printf '%s\n' 'src/a.ts:14' 'src/a.ts:20' 'src/b.ts:5' > "$fx/f-dist4"
    printf '%s\n' 'src/a.ts:10' 'src/a.ts:10' 'src/b.ts:5' > "$fx/f-repeat"
    printf '%s\n' 'src/c.ts:10' 'src/a.ts:20' 'src/b.ts:5' > "$fx/f-path"
    : > "$fx/f-empty"
    chk score-all "$(eval_judge_score "$fx/planted" "$fx/f-all" 1)" "recall=3/3 false-positives=0"
    chk score-all-rc "$(rcs eval_judge_score "$fx/planted" "$fx/f-all" 1)" 0
    chk score-dist3 "$(eval_judge_score "$fx/planted" "$fx/f-dist3" 1)" "recall=3/3 false-positives=0"
    chk score-dist4 "$(eval_judge_score "$fx/planted" "$fx/f-dist4" 0.5)" "recall=2/3 false-positives=1"
    chk score-dist4-above "$(rcs eval_judge_score "$fx/planted" "$fx/f-dist4" 0.5)" 0
    chk score-dist4-below "$(rcs eval_judge_score "$fx/planted" "$fx/f-dist4" 1)" 1
    chk score-repeat "$(eval_judge_score "$fx/planted" "$fx/f-repeat" 0.5)" "recall=2/3 false-positives=1"
    chk score-path "$(eval_judge_score "$fx/planted" "$fx/f-path" 0.5)" "recall=2/3 false-positives=1"
    chk score-empty "$(eval_judge_score "$fx/planted" "$fx/f-empty" 0)" "recall=0/3 false-positives=0"
    chk score-empty-rc "$(rcs eval_judge_score "$fx/planted" "$fx/f-empty" 0.1)" 1
    printf '%s\n' 'D-1 src/a.ts:10' 'D-2 src/a.ts:12' > "$fx/p-two"; printf '%s\n' 'src/a.ts:11' > "$fx/f-one"
    chk score-one-for-two "$(eval_judge_score "$fx/p-two" "$fx/f-one" 0.5)" "recall=1/2 false-positives=0"
    printf '%s\n' 'D-1 src/a.ts:10' 'D-2 src/a.ts:13' > "$fx/p-overlap"; printf '%s\n' 'src/a.ts:12' 'src/a.ts:14' > "$fx/f-overlap"
    chk score-overlap "$(eval_judge_score "$fx/p-overlap" "$fx/f-overlap" 1)" "recall=2/2 false-positives=0"
    # the exit sites of validate and score
    for fn in eval_judge_validate eval_judge_score; do
      chk "$fn-args" "$(rcs $fn "$fx/planted" "$fx/f-all")" 2
      chk "$fn-minimum" "$(rcs $fn "$fx/planted" "$fx/f-all" .8)" 2
      chk "$fn-minimum-high" "$(rcs $fn "$fx/planted" "$fx/f-all" 1.5)" 2
      chk "$fn-planted-missing" "$(rcs $fn "$fx/absent" "$fx/f-all" 1)" 2
      chk "$fn-findings-missing" "$(rcs $fn "$fx/planted" "$fx/absent" 1)" 2
      : > "$fx/p-none"; printf '%s\n' '# only a comment' > "$fx/p-comment"
      chk "$fn-planted-empty" "$(rcs $fn "$fx/p-none" "$fx/f-all" 1)" 2
      chk "$fn-planted-comments" "$(rcs $fn "$fx/p-comment" "$fx/f-all" 1)" 2
      printf '%s\n' 'D-1 /abs/a.ts:3' > "$fx/p-abs"; chk "$fn-planted-absolute" "$(rcs $fn "$fx/p-abs" "$fx/f-all" 1)" 2
      printf '%s\n' 'D-x src/a.ts:3' > "$fx/p-id"; chk "$fn-planted-id" "$(rcs $fn "$fx/p-id" "$fx/f-all" 1)" 2
      printf '%s\n' 'D-1 src/a.ts:0' > "$fx/p-line"; chk "$fn-planted-line-zero" "$(rcs $fn "$fx/p-line" "$fx/f-all" 1)" 2
      printf '%s\n' 'D-1 src/a.ts:3' 'D-1 src/a.ts:4' > "$fx/p-dup"; chk "$fn-planted-duplicate" "$(rcs $fn "$fx/p-dup" "$fx/f-all" 1)" 2
      printf '%s\n' '/abs/a.ts:3' > "$fx/f-abs"; chk "$fn-findings-absolute" "$(rcs $fn "$fx/planted" "$fx/f-abs" 1)" 2
      printf '%s\n' 'src/a.ts:0' > "$fx/f-zero"; chk "$fn-findings-line-zero" "$(rcs $fn "$fx/planted" "$fx/f-zero" 1)" 2
      printf '%s\n' 'a b:3' > "$fx/f-space"; chk "$fn-findings-space" "$(rcs $fn "$fx/planted" "$fx/f-space" 1)" 2
    done
    chk validate-ok "$(rcs eval_judge_validate "$fx/planted" "$fx/f-all" 1)" 0
    chk validate-empty-findings "$(rcs eval_judge_validate "$fx/planted" "$fx/f-empty" 0)" 0
    # the extraction of findings
    phys=$(cd "$fx/root" && pwd -P)
    printf '%s\n' "see $phys/src/a.ts:12-15, also ./src/b.ts:7. And x.ts:3:9 and $fx/root/src/c.ts:4 and /other/d.ts:4." > "$fx/report"
    chk extract "$(eval_extract_findings "$fx/root" "$fx/report" | tr '\n' ' ')" "src/a.ts:12 src/b.ts:7 x.ts:3 src/c.ts:4 "
    printf '%s\n' "Run at 10:05. src/a.ts:10 is wrong, see b.ts:0." > "$fx/report-zero"
    chk extract-zero "$(eval_extract_findings "$fx/root" "$fx/report-zero" | tr '\n' ' ')" "src/a.ts:10 "
    chk extract-args "$(rcs eval_extract_findings "$fx/root")" 2
    chk extract-root "$(rcs eval_extract_findings "$fx/absent" "$fx/report")" 2
    chk extract-report "$(rcs eval_extract_findings "$fx/root" "$fx/absent")" 2
    # the pooling and the comparison of two arms
    printf '%s\n' 'sonnet 4/5' 'sonnet 5/5' 'opus 5/5' '' '# a comment' 'opus 5/5' > "$fx/runs"
    chk pool "$(eval_pool "$fx/runs" | tr '\n' ';')" "sonnet found=9 planted=10 runs=2;opus found=10 planted=10 runs=2;"
    for badline in 'sonnet 4' 'sonnet 6/5' 'sonnet 0/0' 'sonnet 4/5 x' ' sonnet 4/5'; do
      printf '%s\n' "$badline" > "$fx/runs-bad"; chk "pool-invalid [$badline]" "$(rcs eval_pool "$fx/runs-bad")" 2
    done
    : > "$fx/runs-empty"; chk pool-empty "$(rcs eval_pool "$fx/runs-empty")" 2
    chk pool-missing "$(rcs eval_pool "$fx/absent")" 2
    pool() { printf '%s\n' "sonnet found=$1 planted=45 runs=$3" "opus found=$2 planted=45 runs=9" > "$fx/pool"; }
    cmp3() { eval_compare "$fx/pool" sonnet opus "$@"; }
    pool 36 40 9; chk compare-pass "$(cmp3 0.8 0.1 9; echo "rc=$?")" "rc=0"
    pool 35 38 9; chk compare-below-minimum "$({ cmp3 0.8 0.1 9; echo "rc=$?"; } | tr '\n' ' ')" "FAIL sonnet below-minimum rc=1 "
    pool 36 41 9; chk compare-below-tolerance "$({ cmp3 0.8 0.1 9; echo "rc=$?"; } | tr '\n' ' ')" "FAIL sonnet below-opus-by-more-than-tolerance rc=1 "
    pool 36 40 8; chk compare-short "$({ cmp3 0.8 0.1 9; echo "rc=$?"; } | tr '\n' ' ')" "NOT VERIFIED sonnet runs=8 expected=9 rc=3 "
    pool 20 40 8; chk compare-precedence "$(rcs cmp3 0.8 0.1 9)" 3
    pool 36 40 10; chk compare-too-many "$(rcs cmp3 0.8 0.1 9)" 2
    pool 36 40 9
    chk compare-same-arm "$(rcs eval_compare "$fx/pool" sonnet sonnet 0.8 0.1 9)" 2
    chk compare-unknown-arm "$(rcs eval_compare "$fx/pool" sonnet gemini 0.8 0.1 9)" 2
    chk compare-minimum "$(rcs cmp3 .8 0.1 9)" 2
    chk compare-tolerance "$(rcs cmp3 0.8 1.5 9)" 2
    chk compare-runs-zero "$(rcs cmp3 0.8 0.1 0)" 2
    chk compare-runs-text "$(rcs cmp3 0.8 0.1 x)" 2
    chk compare-missing "$(rcs eval_compare "$fx/absent" sonnet opus 0.8 0.1 9)" 2
    chk compare-args "$(rcs eval_compare "$fx/pool" sonnet opus 0.8 0.1)" 2
    printf '%s\n' 'sonnet found=36 planted=45 runs=9' 'sonnet found=36 planted=45 runs=9' 'opus found=40 planted=45 runs=9' > "$fx/pool-dup"
    chk compare-duplicate-arm "$(rcs eval_compare "$fx/pool-dup" sonnet opus 0.8 0.1 9)" 2
    printf '%s\n' 'sonnet found=50 planted=45 runs=9' 'opus found=40 planted=45 runs=9' > "$fx/pool-over"
    chk compare-found-above-planted "$(rcs eval_compare "$fx/pool-over" sonnet opus 0.8 0.1 9)" 2
    echo end
  )
}
judge_cases "$fx/judge.sh" > "$fx/judge-out" 2>&1
grep -qx end "$fx/judge-out" || fail_case "the judge cases did not complete"
grep -vx end "$fx/judge-out" > "$fx/judge-defects"
while IFS= read -r d; do fail_case "$d"; done < "$fx/judge-defects"

# The phrase check: the fields of the template, the sections of the auditor eval, and the condition text on the surfaces.
eval_text_check() { # $1 = a repository root; prints one FAIL line for each missing text
  et_root=$1
  et_need() { tr '\n' ' ' < "$et_root/$1" | tr -s ' ' | grep -qF -- "$2" || echo "FAIL EVAL-TEMPLATE-001: $1 lacks: $2"; }
  for et_f in coordinator exam 'parallel runs' judge rubric threshold 'iteration cap' 'time bound' 'budget cap' 'cost estimate' 'hashes of the hidden material' 'outcome table' 'evaluation root'; do
    et_need evals/TEMPLATE.md "**$et_f**:"
  done
  for et_s in '## Subject' '## Exam' '## Arms and runs' '## How the arms differ' '## Rubric' '## Judge and decision rule' '## Outcome' '## Bounds' '## Limits' 'NOT RECORDED' 'claude-sonnet-5-6' 'claude-opus-5-6'; do
    et_need evals/external-auditor-model.md "$et_s"
  done
  et_need workflows/self-learning.md '**Delivery of a new Skill.**'
  et_need workflows/self-learning.md 'the eval of a new Skill failed after its cap'
  et_need workflows/task-to-code.md 'the cost estimate of its eval and the evaluation root'
  et_need workflows/task-to-code.md 'copies it, byte for byte, into `skills/<name>/` after an eval passed'
  et_need workflows/task-to-code.md 'A pending eval of a Skill that the user requested is also an unfinished'
  et_need workflows/session-resilience.md 'the path of the evaluation root with the quote that authorizes it'
  et_need workflows/commit.md '**Skill evals (M-138, SKILL-EVAL-001).**'
  et_need workflows/output-compliance.md '### SKILL-EVAL-001 to SKILL-EVAL-004'
  et_need integrations/skill-catalog.md 'The order for a new Skill'
  et_need AGENTS.md 'A new Skill is written to `skills/` only after its eval passed'
  et_need references/mandatory-rules.md 'a new Skill reaches `skills/` only after its eval passed, in two tasks'
}
text_defects=$(eval_text_check "$root")
[ -z "$text_defects" ] || { printf '%s\n' "$text_defects"; failures=1; }

# The mutations: each applies one sed script to one copy and must be reported by its cases.
mt=0; md=0
mut_code() { # $1 = name, $2 = the extracted file (det or judge), $3 = sed expression, $4 = the cases function
  mt=$((mt+1))
  sed "$3" "$fx/$2.sh" > "$fx/m.sh" || { fail_case "mutation $1: sed failed"; return; }
  if cmp -s "$fx/m.sh" "$fx/$2.sh"; then fail_case "mutation $1 changed nothing"; return; fi
  if [ -n "$($4 "$fx/m.sh" 2> /dev/null | grep -vx end)" ]; then md=$((md+1)); else fail_case "mutation $1 was not detected"; fi
}
mut_text() { # $1 = name, $2 = the file to change, $3 = sed expression
  mt=$((mt+1))
  rm -rf "$fx/t"; mkdir -p "$fx/t"
  for f in evals/TEMPLATE.md evals/external-auditor-model.md workflows/self-learning.md workflows/task-to-code.md workflows/session-resilience.md workflows/commit.md workflows/output-compliance.md integrations/skill-catalog.md AGENTS.md references/mandatory-rules.md; do
    mkdir -p "$fx/t/$(dirname "$f")"; cp "$root/$f" "$fx/t/$f"
  done
  sed "$3" "$root/$2" > "$fx/t/$2" || { fail_case "mutation $1: sed failed"; return; }
  if cmp -s "$fx/t/$2" "$root/$2"; then fail_case "mutation $1 changed nothing"; return; fi
  case "$(eval_text_check "$fx/t")" in *"FAIL EVAL-TEMPLATE-001"*) md=$((md+1)) ;; *) fail_case "mutation $1 was not detected" ;; esac
}
mut_code marker-off det 's@mandatory-rules.md" \] || return 0@mandatory-rules.md" ] || true@;s@mandatory-rules.md" \] || return 1@mandatory-rules.md" ] || true@' det_cases
mut_code list-unreadable-silent det 's@NOT VERIFIED SKILL-EVAL-001: the file of scoped paths cannot be read, so the Skill evals are not checked@@' det_cases
mut_code header-off det 's@^  \[ "\$sr_head" = .* \] ||$@  true ||@' det_cases
mut_code cells-off det 's@if \[ -n "\$sr_extra" \] || \[ -z "\$sr_dt" \]; then@if false; then@' det_cases
mut_code duplicate-off det 's@\*" \$sr_name "\*)@"never")@' det_cases
mut_code status-off det 's@unmeasured|passed|failed) ;;@unmeasured|passed|failed|maybe) ;;@' det_cases
mut_code since-off det 's@\[ "\$sr_sn" = "\$sr_commit" \] ||@true ||@' det_cases
mut_code date-off det 's@skill_eval_date "\$sr_dt" ||@true ||@' det_cases
mut_code leap-off det 's@ || y % 400 == 0@@' det_cases
mut_code spec-off det 's@\[ "\$sr_sp" = "evals/skills/\$sr_name.md" \] ||@true ||@' det_cases
mut_code legacy-mark-off det 's@\[ "\$sl_lg" = yes \] ||@true ||@' det_cases
mut_code new-legacy-off det 's@\[ "\$sl_lg" != yes \] ||@true ||@' det_cases
mut_code passed-spec-off det 's@if \[ "\$sl_st" = passed \] && \[ ! -f@if false \&\& [ ! -f@' det_cases
mut_code row-without-skill-off det 's@\[ -f "\$sl_root/skills/\$sl_name/SKILL.md" \] ||@true ||@' det_cases
mut_code not-passed-off det 's@\[ "\$sr_st" = passed \] || echo "FAIL SKILL-EVAL-003@true || echo "FAIL SKILL-EVAL-003@' det_cases
mut_code unresolved-off det 's@cat-file -e "\$sl_commit^{commit}"@cat-file -e HEAD@' det_cases
mut_code result-format-off det 's@\^\[A-Za-z0-9\]\[A-Za-z0-9-\]\*\$@^.*$@' det_cases
mut_code distance-off judge 's@bestd = 4@bestd = 5@' judge_cases
mut_code score-validation-off judge 's#^  eval_judge_validate "\$@" || return 2$#  true#' judge_cases
mut_code findings-validation-off judge 's@if (bad) exit 2; exit 0@exit 0@' judge_cases
mut_code comparison-off judge 's@-ge \$((es_min@-gt $((es_min@' judge_cases
mut_code pool-found-above-off judge 's@ || parts\[1\] + 0 > parts\[2\] + 0@@' judge_cases
mut_code precedence-off judge 's@\[ "\$ec_short" -eq 0 \] || return 3@true@' judge_cases
mut_code tolerance-off judge 's@ec_tol \* ec_pa \* ec_pb@0@' judge_cases
mut_code padding-off judge 's@while \[ "\${#et_d}" -lt 3 \]@while false@' judge_cases
mut_code range-off judge 's@sub(/-\.\*\$/, "", l)@l = l@' judge_cases
mut_code zero-off judge 's@ || l ~ /\^0/@@' judge_cases
mut_code root-off judge 's@if (index(p, r1) == 1) p = substr(p, length(r1) + 1)@if (0) p = p@' judge_cases
mut_code physical-root-off judge 's@else if (index(p, r2) == 1) p = substr(p, length(r2) + 1)@@' judge_cases
mut_code same-path-off judge 's@fp_name\[j\] != pp\[i\]@0@' judge_cases
mut_code used-off judge 's@if (used\[j\] || @if (@' judge_cases
mut_code planted-empty-off judge 's@bad || n == 0@bad@' judge_cases
mut_code duplicate-id-off judge 's@if (seen\[\$1\]++) bad = 1@bad = bad@' judge_cases
mut_text template-field evals/TEMPLATE.md 's@\*\*rubric\*\*:@rubric:@'
mut_text auditor-section evals/external-auditor-model.md 's@^## Rubric$@## Notes@'
mut_text delivery-paragraph workflows/self-learning.md 's@\*\*Delivery of a new Skill\.\*\*@Delivery.@'
mut_text phase5-cost workflows/task-to-code.md 's@the cost estimate of its eval and the evaluation root@the cost@'
mut_text commit-bullet workflows/commit.md 's@\*\*Skill evals (M-138, SKILL-EVAL-001)\.\*\*@Skill evals.@'
mut_text section-heading workflows/output-compliance.md 's@^### SKILL-EVAL-001 to SKILL-EVAL-004@### Skill evals@'
mut_text registry-statement references/mandatory-rules.md 's@a new Skill reaches `skills/` only after its eval passed, in two tasks@a new Skill reaches skills@'
printf 'V3.42 probe: mutations detected=%s of %s\n' "$md" "$mt"
[ "$mt" -eq 40 ] || fail_case "the mutation list holds $mt mutations, not 40"
[ "$failures" -eq 0 ] && echo "V3.42 PASS" || echo "V3.42 FAIL"
[ "$failures" -eq 0 ]
```

- V3.43 the client guard (R-227). The block extracts the script of the section "The guard script" from `references/client-guardrails.md`, asserts that it
  parses under `sh -n`, and runs it on fixture input under sh, bash, dash, and zsh, with the state root, the home directory, the project directory, and
  the extra roots set to fixture directories, so the block reads and writes no real settings and no real state root, and it starts no client. Each
  case asserts the exit status, the standard output, and the standard error by exact text, and an `ask` answer must also be valid JSON with the
  documented fields. The cases cover: `git push` in its plain, option, chained, absolute-path, quoted, subshell, tab, line-continuation, and
  very-large forms (blocked); the words of the allowed and false-positive forms (`pushed`, `pushing`, a description, a directory name); each history
  word of `git` and the documented false positives (asked); writes inside the project, the state root, and an extra root (allowed); writes outside, relative,
  with a parent segment, in a sibling directory with the same prefix, in the guard folder, with a backslash, with an empty or unreadable root, with the
  root `/`, and with no readable path (asked); a forged key inside the content, the key order, the pretty-printed form, and a key at the start of a
  line; and the neutral inputs (empty, unknown tool, no tool name, not JSON). A text check reads the sections of the reference and the README, the rows of
  the portability reference, the sentence of the projection reference, the section of the documentation index, and the inventory line, and the exact
  patterns of section 6.3 on the reference. The mutations cover the branches of the script and the texts, and their number is asserted. Limits: the
  block proves the script on fixtures, not that the client runs the hook, reaches subagents, accepts the settings entry, or answers `ask` the way
  the script expects under the permission modes that skip prompts; those need a live client session (M-115), and the ones that ran are in the decision record 0015. A missing shell is
  `NOT VERIFIED` for that shell and a missing tool is exit 2. The fixture directory is removed by a trap.

```sh
root=$(pwd)
ref="$root/references/client-guardrails.md"
failures=0
fail_case() { echo "FAIL V3.43: $1"; failures=1; }
for t in awk grep sed tr head cut cmp mktemp cp env date printf sh; do
  command -v "$t" > /dev/null 2>&1 || { echo "NOT VERIFIED V3.43: $t is not available"; exit 2; }
done
fx="$(mktemp -d "${TMPDIR:-/tmp}/v343.XXXXXX")" || exit 2
trap 'rm -rf "$fx"' EXIT INT TERM
mkdir -p "$fx/home" "$fx/state/hooks" "$fx/proj" "$fx/extra" "$fx/extra2"
[ -f "$ref" ] || { echo "FAIL V3.43: references/client-guardrails.md is missing"; echo "V3.43 FAIL"; exit 1; }
awk '/^## The guard script/ { s = 1; next } s && /^[`][`][`]sh$/ { f = 1; next } f && /^[`][`][`]$/ { exit } f { print }' "$ref" > "$fx/guard.sh"
[ -s "$fx/guard.sh" ] || fail_case "the section The guard script holds no sh block"
sh -n "$fx/guard.sh" || fail_case "the guard script does not parse"
if grep -E '(^|[^A-Za-z0-9_])(jq|python3?)([^A-Za-z0-9_]|$)' "$fx/guard.sh" > /dev/null; then fail_case "the guard script calls jq or python"; fi
if grep -nE '~?/\.[c]laude|~?/\.[c]odex|~?/\.[c]onfig/opencode|/[t]mp/|/var/[f]olders/' "$ref" > "$fx/portability.out"; then
  fail_case "the reference names a client directory or a temporary path (section 6.3): $(head -n 1 "$fx/portability.out")"
fi

g_script="$fx/guard.sh"; g_shell=sh; g_rc=0; g_out=""; g_err=""
run_guard() { # $1 = shell, $2 = stdin text, then env assignments; sets g_rc g_out g_err
  rg_sh=$1; rg_in=$2; shift 2
  printf '%s' "$rg_in" > "$fx/in"
  env -i PATH="$PATH" HOME="$fx/home" AI_ENGINEERING_STATE_HOME="$fx/state" CLAUDE_PROJECT_DIR="$fx/proj" \
    AI_ENGINEERING_GUARD_ROOTS="$fx/extra" "$@" "$rg_sh" "$g_script" < "$fx/in" > "$fx/out" 2> "$fx/err"
  g_rc=$?
  g_out=$(cat "$fx/out"); g_err=$(cat "$fx/err")
}
ask_json_ok() { # succeeds when g_out is one ask answer with the documented fields and a valid string
  case "$g_out" in
    '{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"ask","permissionDecisionReason":"'*'"}}') ;;
    *) return 1 ;;
  esac
  aj_body=$(printf '%s' "$g_out" | sed -e 's/^{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"ask","permissionDecisionReason":"//' -e 's/"}}$//')
  aj_rest=$(printf '%s' "$aj_body" | sed -e 's/\\\\//g' -e 's/\\"//g')
  case "$aj_rest" in *\"* | *\\*) return 1 ;; esac
  return 0
}
exp_allow() { # $1 = name, $2 = stdin, then env assignments
  e_name=$1; e_in=$2; shift 2
  run_guard "$g_shell" "$e_in" "$@"
  [ "$g_rc" -eq 0 ] && [ -z "$g_out" ] && [ -z "$g_err" ] || echo "case $e_name: expected allow, got rc=$g_rc out=[$g_out] err=[$g_err]"
}
exp_deny() { # $1 = name, $2 = stdin, then env assignments
  e_name=$1; e_in=$2; shift 2
  run_guard "$g_shell" "$e_in" "$@"
  [ "$g_rc" -eq 2 ] && [ -z "$g_out" ] || { echo "case $e_name: expected deny, got rc=$g_rc out=[$g_out]"; return; }
  case "$g_err" in *"git push"*) ;; *) echo "case $e_name: the reason lacks git push: [$g_err]" ;; esac
}
exp_ask() { # $1 = name, $2 = a fragment of the reason, $3 = stdin, then env assignments
  e_name=$1; e_frag=$2; e_in=$3; shift 3
  run_guard "$g_shell" "$e_in" "$@"
  [ "$g_rc" -eq 0 ] && [ -z "$g_err" ] || { echo "case $e_name: expected ask, got rc=$g_rc err=[$g_err]"; return; }
  ask_json_ok || { echo "case $e_name: the answer is not a valid ask: [$g_out]"; return; }
  case "$g_out" in *"$e_frag"*) ;; *) echo "case $e_name: the reason lacks [$e_frag]: [$g_out]" ;; esac
}
bash_in() { printf '%s' '{"tool_name":"Bash","tool_input":{"command":"'"$1"'"},"cwd":"/work/app"}'; }
write_in() { printf '%s' '{"tool_name":"'"$1"'","tool_input":{"'"$2"'":"'"$3"'","content":"x"}}'; }
pp_bash() { printf '%s\n' '{' '  "session_id": "s1",' '  "cwd": "/work/app",' '  "tool_name": "Bash",' '  "tool_input": {' "    \"command\": \"$1\"" '  }' '}'; }
pp_write() { printf '%s\n' '{' '  "tool_name": "'"$1"'",' '  "tool_input": {' '    "'"$2"'": "'"$3"'",' '    "content": "x"' '  }' '}'; }

guard_cases() { # $1 = script, $2 = shell; prints one line for each case that goes wrong, then end
  g_script=$1; g_shell=$2
  P="$fx/proj"
  # G1: push is blocked.
  exp_deny g1-plain "$(bash_in 'git push')"
  exp_deny g1-option "$(bash_in 'git -C /x push origin')"
  exp_deny g1-force "$(bash_in 'git push --force')"
  exp_deny g1-chained "$(bash_in 'git status && git push')"
  exp_deny g1-command-prefix "$(bash_in 'command git push')"
  exp_deny g1-absolute-git "$(bash_in '/usr/bin/git push')"
  exp_deny g1-quoted-word "$(bash_in 'git \"push\"')"
  exp_deny g1-subshell "$(bash_in '$(git push)')"
  exp_deny g1-parenthesis "$(bash_in '(git push)')"
  exp_deny g1-tab "$(bash_in 'git\tpush')"
  exp_deny g1-continuation "$(bash_in 'git \\\npush')"
  exp_deny g1-grep-word "$(bash_in 'git log --grep=push')"
  exp_deny g1-stash-push "$(bash_in 'git stash push')"
  exp_deny g1-message-with-push "$(bash_in 'git commit -m \"fix push\"')"
  exp_deny g1-description-quote '{"tool_name":"Bash","tool_input":{"command":"ls","description":"say \"git push\" now"}}'
  exp_deny g1-pretty "$(pp_bash 'git push')"
  big=$(awk 'BEGIN { for (i = 0; i < 20000; i++) printf "echo aaa; " }')
  t0=$(date +%s)
  exp_deny g1-large-input "$(bash_in "${big}git push")"
  t1=$(date +%s)
  [ $((t1 - t0)) -lt 10 ] || echo "case g1-large-input: took $((t1 - t0)) seconds, which reaches the hook timeout"
  exp_allow g1-pushed-word "$(bash_in 'echo git pushed')"
  exp_allow g1-pushing-word "$(bash_in 'git status && echo pushing')"
  exp_allow g1-left-boundary "$(bash_in 'echo digit && git status && echo mypush')"
  exp_allow g1-description-only '{"tool_name":"Bash","tool_input":{"command":"ls","description":"git push the branch"}}'
  exp_allow g1-directory-name '{"tool_name":"Bash","tool_input":{"command":"ls"},"cwd":"/work/git-push-demo"}'
  exp_allow g1-pretty-allowed "$(pp_bash 'git status')"
  # G2: history changes ask.
  exp_ask g2-commit 'change git history' "$(bash_in 'git commit -m x')"
  exp_ask g2-commit-quoted 'change git history' "$(bash_in 'git commit -m \"x\"')"
  exp_ask g2-amend 'change git history' "$(bash_in 'git commit --amend')"
  exp_ask g2-merge 'change git history' "$(bash_in 'git merge x')"
  exp_ask g2-cherry-pick 'change git history' "$(bash_in 'git cherry-pick x')"
  exp_ask g2-revert 'change git history' "$(bash_in 'git revert x')"
  exp_ask g2-am 'change git history' "$(bash_in 'git am x')"
  exp_ask g2-rebase 'change git history' "$(bash_in 'git rebase x')"
  exp_ask g2-commit-tree 'change git history' "$(bash_in 'git commit-tree x')"
  exp_ask g2-merge-base 'change git history' "$(bash_in 'git merge-base a b')"
  exp_ask g2-pull-rebase 'change git history' "$(bash_in 'git pull --rebase')"
  exp_ask g2-am-word 'change git history' "$(bash_in 'git log && echo \"I am here\"')"
  exp_ask g2-pretty 'change git history' "$(pp_bash 'git commit -m x')"
  exp_allow g2-log "$(bash_in 'git log')"
  exp_allow g2-status "$(bash_in 'git status')"
  exp_allow g2-no-git "$(bash_in 'ls -la')"
  exp_allow g2-no-git-commit-word "$(bash_in 'echo commit')"
  # G3: writes.
  exp_allow g3-inside "$(write_in Write file_path "$P/a.txt")"
  exp_allow g3-edit "$(write_in Edit file_path "$P/src/a.txt")"
  exp_allow g3-multiedit "$(write_in MultiEdit file_path "$P/a.txt")"
  exp_allow g3-notebook "$(write_in NotebookEdit notebook_path "$P/n.ipynb")"
  exp_ask g3-outside 'outside the allowed roots' "$(write_in Write file_path "$fx/other/a.txt")"
  exp_ask g3-notebook-outside 'outside the allowed roots' "$(write_in NotebookEdit notebook_path "$fx/other/n.ipynb")"
  exp_ask g3-relative 'not absolute' "$(write_in Write file_path 'a/b.txt')"
  exp_ask g3-parent 'parent segment' "$(write_in Write file_path "$P/../x")"
  exp_ask g3-parent-end 'parent segment' "$(write_in Write file_path "$P/..")"
  exp_ask g3-sibling-prefix 'outside the allowed roots' "$(write_in Write file_path "$fx/proj-evil/x")"
  exp_allow g3-state-root "$(write_in Write file_path "$fx/state/note.md")"
  exp_ask g3-guard-folder 'folder of the guard' "$(write_in Write file_path "$fx/state/hooks/pretooluse-guard.sh")"
  exp_ask g3-guard-folder-edit 'folder of the guard' "$(write_in Edit file_path "$fx/state/hooks/pretooluse-guard.sh")"
  exp_allow g3-extra-root "$(write_in Write file_path "$fx/extra/f")"
  exp_allow g3-extra-second-root "$(write_in Write file_path "$fx/extra2/f")" AI_ENGINEERING_GUARD_ROOTS="$fx/none:$fx/extra2"
  exp_allow g3-extra-empty-elements "$(write_in Write file_path "$fx/extra2/f")" AI_ENGINEERING_GUARD_ROOTS=":$fx/extra2:"
  exp_ask g3-extra-unset 'outside the allowed roots' "$(write_in Write file_path "$fx/extra/f")" AI_ENGINEERING_GUARD_ROOTS=
  exp_ask g3-root-slash 'outside the allowed roots' "$(write_in Write file_path "$fx/other/x")" AI_ENGINEERING_GUARD_ROOTS=/
  exp_ask g3-relative-root 'outside the allowed roots' "$(write_in Write file_path "$fx/rel/x")" AI_ENGINEERING_GUARD_ROOTS=rel
  exp_ask g3-empty-project 'outside the allowed roots' "$(write_in Write file_path "$P/a.txt")" CLAUDE_PROJECT_DIR=
  exp_allow g3-project-from-cwd '{"tool_name":"Write","cwd":"'"$fx"'/proj2","tool_input":{"file_path":"'"$fx"'/proj2/a"}}' CLAUDE_PROJECT_DIR=
  exp_allow g3-project-trailing-slash "$(write_in Write file_path "$P/a")" CLAUDE_PROJECT_DIR="$fx/proj/"
  exp_ask g3-empty-state 'outside the allowed roots' "$(write_in Write file_path "$fx/state/note.md")" AI_ENGINEERING_STATE_HOME= HOME=
  exp_allow g3-state-from-home "$(write_in Write file_path "$fx/home/.ai-engineering/n")" AI_ENGINEERING_STATE_HOME=
  exp_ask g3-backslash 'backslash' "$(write_in Write file_path '/p/x\\y')"
  exp_ask g3-quote-in-path 'backslash' "$(write_in Write file_path '/p/x\"y')"
  exp_allow g3-forged-key-in-content '{"tool_name":"Write","tool_input":{"file_path":"'"$P"'/a","content":"x,\"file_path\":\"/etc/x\""}}'
  exp_allow g3-key-order '{"tool_name":"Write","tool_input":{"content":"x","file_path":"'"$P"'/a"}}'
  exp_ask g3-no-path 'cannot read' '{"tool_name":"Write","tool_input":{"content":"x"}}'
  exp_allow g3-multiedit-edits '{"tool_name":"MultiEdit","tool_input":{"file_path":"'"$P"'/a","edits":[{"old_string":"a","new_string":"b"}]}}'
  exp_allow g3-pretty-inside "$(pp_write Write file_path "$P/a.txt")"
  exp_ask g3-pretty-outside 'outside the allowed roots' "$(pp_write Write file_path "$fx/other/a.txt")"
  exp_allow g3-pretty-notebook "$(pp_write NotebookEdit notebook_path "$P/n.ipynb")"
  exp_ask g3-key-at-line-start 'cannot read' "$(printf '%s\n' '{' '"tool_name": "Write",' '"tool_input": {' '"file_path": "'"$P"'/a.txt"' '}' '}')"
  # Neutral inputs.
  exp_allow n-empty ''
  exp_allow n-unknown-tool '{"tool_name":"Read","tool_input":{"file_path":"/x"}}'
  exp_allow n-no-tool '{"foo":1}'
  exp_allow n-not-json 'hello git push'
  exp_allow n-bash-empty-input '{"tool_name":"Bash","tool_input":{}}'
  echo end
}

for sh_name in sh bash dash zsh; do
  if ! command -v "$sh_name" > /dev/null 2>&1; then echo "NOT VERIFIED V3.43: $sh_name is not available"; continue; fi
  guard_cases "$fx/guard.sh" "$sh_name" > "$fx/cases-$sh_name" 2>&1
  grep -qx end "$fx/cases-$sh_name" || fail_case "the cases did not complete under $sh_name"
  grep -vx end "$fx/cases-$sh_name" > "$fx/defects-$sh_name"
  while IFS= read -r d; do fail_case "$sh_name: $d"; done < "$fx/defects-$sh_name"
done

# The text check: the sections, rows, and sentences the other documents must carry.
gd_text_check() { # $1 = a repository root; prints one FAIL line for each missing text
  gt_root=$1
  gt_need() { tr '\n' ' ' < "$gt_root/$1" | tr -s ' ' | grep -qF -- "$2" || echo "FAIL V3.43: $1 lacks: $2"; }
  gt_need references/client-guardrails.md 'This is an opt-in adapter document for one client, Claude Code. It carries no'
  gt_need references/client-guardrails.md '| G1 | `Bash` | the words `git` and `push` both appear in the input | exit 2, blocked |'
  gt_need references/client-guardrails.md '| G2 | `Bash` | the word `git` and one of `commit`, `merge`, `cherry-pick`, `revert`, `am`, `rebase` appear | `ask` |'
  gt_need references/client-guardrails.md '| G3 | `Write`, `Edit`, `MultiEdit`, `NotebookEdit` |'
  gt_need references/client-guardrails.md 'Those four points are `NOT VERIFIED`.'
  gt_need references/client-guardrails.md 'and a Codex hook is `NOT VERIFIED`.'
  gt_need references/client-guardrails.md '- A headless run: an `ask` is denied, so G2 blocks a commit made there.'
  gt_need references/client-guardrails.md 'the hook on Windows is `NOT VERIFIED`'
  gt_need references/client-guardrails.md 'The handler field `onFailure` takes `continue` or `block` from Claude'
  gt_need README.md '## Aider setup'
  gt_need README.md '## Client guardrails (Claude Code)'
  gt_need README.md 'whether Aider reads `AGENTS.md` by default, which is `NOT VERIFIED`, so the'
  gt_need README.md 'consulted and is `NOT VERIFIED`. On Windows, run these commands in Git Bash; the'
  gt_need README.md 'aider --read "$AI_ENGINEERING_HOME/AGENTS.md" --no-auto-commits --no-dirty-commits'
  gt_need README.md 'export OLLAMA_API_BASE=http://127.0.0.1:11434'
  gt_need README.md '"matcher": "Bash",'
  gt_need README.md '"matcher": "Write|Edit|MultiEdit|NotebookEdit",'
  gt_need README.md '"timeout": 10'
  gt_need README.md '> "$hooks/pretooluse-guard.sh"'
  gt_need README.md 'echo "exit=$?"'
  gt_need references/portability.md '| Aider |'
  gt_need references/portability.md '| Local model server (Ollama) |'
  gt_need references/portability.md 'needs Git Bash as the hook shell and is `NOT VERIFIED`.'
  gt_need references/subagent-projection.md 'settings also run inside subagents, and `references/client-guardrails.md` carries'
  gt_need references/official-documentation.md '## AI Clients and Local Model Servers'
  gt_need workflows/system-validation.md '- references/client-guardrails''.md'
}
text_defects=$(gd_text_check "$root")
[ -z "$text_defects" ] || { printf '%s\n' "$text_defects"; failures=1; }

# The mutations: each changes one line of a copy and must be reported by its cases.
mt=0; md=0
mut_script() { # $1 = name, $2 = the text to replace (once in the script), $3 = its replacement
  mt=$((mt + 1))
  ms_n=$(grep -cF -- "$2" "$fx/guard.sh")
  [ "$ms_n" -eq 1 ] || { fail_case "mutation $1 targets $ms_n lines, not 1"; return; }
  OLD=$2 NEW=$3 awk '{ i = index($0, ENVIRON["OLD"]); if (i > 0) { $0 = substr($0, 1, i - 1) ENVIRON["NEW"] substr($0, i + length(ENVIRON["OLD"])) } print }' "$fx/guard.sh" > "$fx/m.sh"
  if cmp -s "$fx/m.sh" "$fx/guard.sh"; then fail_case "mutation $1 changed nothing"; return; fi
  guard_cases "$fx/m.sh" sh > "$fx/m.out" 2>&1
  if grep -qvx end "$fx/m.out"; then md=$((md + 1)); else fail_case "mutation $1 was not detected"; fi
}
mut_text() { # $1 = name, $2 = the file, $3 = the text to replace (once in the file), $4 = its replacement
  mt=$((mt + 1))
  mx_n=$(grep -cF -- "$3" "$root/$2")
  [ "$mx_n" -eq 1 ] || { fail_case "mutation $1 targets $mx_n lines, not 1"; return; }
  rm -rf "$fx/t"; mkdir -p "$fx/t"
  for f in references/client-guardrails.md README.md references/portability.md references/subagent-projection.md references/official-documentation.md workflows/system-validation.md; do
    mkdir -p "$fx/t/$(dirname "$f")"; cp "$root/$f" "$fx/t/$f"
  done
  OLD=$3 NEW=$4 awk '{ i = index($0, ENVIRON["OLD"]); if (i > 0) { $0 = substr($0, 1, i - 1) ENVIRON["NEW"] substr($0, i + length(ENVIRON["OLD"])) } print }' "$root/$2" > "$fx/t/$2"
  if cmp -s "$fx/t/$2" "$root/$2"; then fail_case "mutation $1 changed nothing"; return; fi
  case "$(gd_text_check "$fx/t")" in *"FAIL V3.43"*) md=$((md + 1)) ;; *) fail_case "mutation $1 was not detected" ;; esac
}
mut_script g1-off 'guard_word push && guard_deny' 'false && guard_deny'
mut_script g2-off 'guard_history && guard_ask' 'false && guard_ask'
mut_script deny-exit-code 'exit 2' 'exit 1'
mut_script left-boundary-off '(^|[^A-Za-z0-9_])$1' '$1'
mut_script right-boundary-off '([^A-Za-z0-9_]|\$)"' '"'
mut_script description-kept '(cwd|transcript_path|session_id|description)' '(cwd|transcript_path|session_id)'
mut_script cwd-kept '(cwd|transcript_path|session_id|description)' '(transcript_path|session_id|description)'
mut_script escapes-kept '[tnr]' '[x]'
mut_script commit-word-off 'commit merge cherry-pick revert am rebase' 'merge cherry-pick revert am rebase'
mut_script rebase-word-off 'commit merge cherry-pick revert am rebase' 'commit merge cherry-pick revert am'
mut_script root-slash-allowed '[ -n "$guard_root" ] || return 1' ':'
mut_script trailing-slash-off 'case "$1" in "$guard_root"/*) return 0 ;; esac' 'case "$1" in "$guard_root"*) return 0 ;; esac'
mut_script absolute-check-off '*) guard_ask "The target path is not absolute: $guard_path" ;;' '*) ;;'
mut_script backslash-check-off '*\\*) guard_ask "The target path holds a backslash: $guard_path" ;;' '*\\*) ;;'
mut_script parent-check-off '*/../* | */..) guard_ask "The target path holds a parent segment: $guard_path" ;;' '*/../* | */..) ;;'
mut_script guard-folder-off 'guard_under "$guard_path" "$guard_state/hooks" &&' 'false &&'
mut_script state-root-off 'guard_under "$guard_path" "$guard_state" && exit 0' 'false && exit 0'
mut_script project-off 'guard_under "$guard_path" "$guard_project" && exit 0' 'false && exit 0'
mut_script extra-root-off 'guard_under "$guard_path" "$guard_extra" && exit 0' 'false && exit 0'
mut_script extra-list-stops '*:*) guard_rest=${guard_rest#*:} ;;' '*:*) guard_rest= ;;'
mut_script cwd-fallback-off '.*"cwd" *: *"' '.*"cwdx" *: *"'
mut_script home-fallback-off 'guard_state=$HOME/.ai-engineering' 'guard_state='
mut_script pretty-print-off '[{,[:space:]]' '[{,]'
mut_script notebook-key-off '(file_path|notebook_path)' '(file_path)'
mut_script notebook-tool-off 'Write | Edit | MultiEdit | NotebookEdit)' 'Write | Edit | MultiEdit)'
mut_script backslash-unescaped 's/\\/\\\\/g' 's/\\/\\/g'
mut_script decision-wrong '"permissionDecision":"ask"' '"permissionDecision":"allow"'
mut_script event-name-wrong '"hookEventName":"PreToolUse"' '"hookEventName":"PostToolUse"'
mut_script tool-key-off '"tool_name" *: *"' '"tool_namex" *: *"'
mut_text readme-aider-heading README.md '## Aider setup' '## Aider'
mut_text readme-guard-heading README.md '## Client guardrails (Claude Code)' '## Guardrails'
mut_text readme-bash-matcher README.md '"matcher": "Bash",' '"matcher": "Shell",'
mut_text reference-g1-row references/client-guardrails.md '| G1 | `Bash` | the words `git` and `push` both appear in the input | exit 2, blocked |' '| G1 | removed |'
mut_text reference-codex-limit references/client-guardrails.md 'and a Codex hook is `NOT VERIFIED`.' 'and a Codex hook exists.'
mut_text reference-headless-limit references/client-guardrails.md '- A headless run: an `ask` is denied, so G2 blocks a commit made there.' '- A headless run.'
mut_text portability-windows references/portability.md 'needs Git Bash as the hook shell and is `NOT VERIFIED`.' 'needs Git Bash.'
mut_text documentation-section references/official-documentation.md '## AI Clients and Local Model Servers' '## Clients'
mut_text projection-sentence references/subagent-projection.md 'settings also run inside subagents, and `references/client-guardrails.md` carries' 'settings run, and a reference carries'
mut_text inventory-line workflows/system-validation.md '- references/client-guardrails''.md' '- references/client-guardrails-x.md'
printf 'V3.43 probe: mutations detected=%s of %s\n' "$md" "$mt"
[ "$mt" -eq 39 ] || fail_case "the mutation list holds $mt mutations, not 39"
[ "$failures" -eq 0 ] && echo "V3.43 PASS" || echo "V3.43 FAIL"
[ "$failures" -eq 0 ]
```

- V3.44 the advanced quality report (R-228). The block extracts the `crap_report` block from the section "Complexity and CRAP" of `workflows/advanced-quality.md`, asserts that it parses under `sh -n`, and runs it on fixture input, so it starts no analysis tool and reads no project. Each case asserts the exit status, the standard output, and the standard error by exact text. The valid cases cover the ten examples of the decision record 0016 (for example the complexity 5 with coverage 50 gives 8.1, the complexity 4 with coverage 75 gives 4.3 by the half-up rule, and the complexity 999 with no coverage gives 999000.0), two cases whose value rounds up only through the half-up term, the coverage bounds 0.0 and 100.0, a name with spaces, an empty input, blank lines, the order of several records, and a last line with no newline. The rejected cases cover a complexity of 0, 1000, 9999, 1.5, text, a sign, an exponent, a hexadecimal form, `nan`, `inf`, a leading space, a leading zero, and an empty field; a coverage of 101, -1, 100.5, 87.55, a carriage return, an exponent, `nan`, a leading or trailing dot, text, a leading space, and an empty field; a missing, an extra, and a single field; a line of spaces; and a bad line after good lines and before good lines, each with status 2, no standard output, and the message with its line number. The cases run under sh, bash, dash, and zsh with the default awk, and under each of `awk`, `gawk`, `mawk`, and `nawk` with sh; a shell or an awk that is not installed is printed as an informational line that starts with `INFO V3.44`, so the report names what did not run. A text check reads the sections and sentences of the workflow, its pointer in `workflows/project-validation.md`, the section and the pinned row of `references/official-documentation.md`, the section of `README.md`, the matrix row, the inventory line, the index line, and the decision record; the document check runs the `artifact_path_check` detector (ARTIFACT-001), the exact patterns of section 6.3, and the retired wordings of section 6.6 over the workflow and the decision record. The mutations change one line of the extracted block or of a copy of a document and must be reported by the cases or the text check, and their number is asserted. Limits: the block proves the formula function and the texts; it does not prove the extraction of complexity or coverage from a tool report, the files each tool creates, the time bound, the exit status of any tool, or the behavior of any tool, because no tool is run; the procedure on a real project is `NOT VERIFIED` until a live run or the written acceptance of the user. The fixture directory is removed by a trap.

```sh
root=$(pwd)
wf="$root/workflows/advanced-quality.md"
failures=0
fail_case() { echo "FAIL V3.44: $1"; failures=1; }
for t in awk grep sed tr head cut cmp mktemp cp env ln printf sh; do
  command -v "$t" > /dev/null 2>&1 || { echo "NOT VERIFIED V3.44: $t is not available"; exit 2; }
done
fx="$(mktemp -d "${TMPDIR:-/tmp}/v344.XXXXXX")" || exit 2
trap 'rm -rf "$fx"' EXIT INT TERM
[ -f "$wf" ] || { echo "FAIL V3.44: workflows/advanced-quality.md is missing"; echo "V3.44 FAIL"; exit 1; }
awk '/^### Complexity and CRAP/ { s = 1; next } s && /^[`][`][`]sh$/ { f = 1; next } f && /^[`][`][`]$/ { exit } f { print }' "$wf" > "$fx/crap.sh"
[ -s "$fx/crap.sh" ] || fail_case "the section Complexity and CRAP holds no sh block"
grep -q '^crap_report() {' "$fx/crap.sh" || fail_case "the block does not define crap_report"
sh -n "$fx/crap.sh" || fail_case "the crap_report block does not parse"

# One directory per awk, so that the first awk on PATH is the awk under test.
awk_dirs=""; awk_missing=""
for a in awk gawk mawk nawk; do
  if command -v "$a" > /dev/null 2>&1; then
    mkdir -p "$fx/bin-$a"; ln -s "$(command -v "$a")" "$fx/bin-$a/awk"; awk_dirs="$awk_dirs $a"
  else
    echo "INFO V3.44: $a is not available; its cases did not run"; awk_missing="$awk_missing $a"
  fi
done

cs_shell=sh; cs_bin="$fx/bin-awk"; cs_file="$fx/crap.sh"; c_rc=0; c_out=""; c_err=""
crap_run() { # stdin text is in $fx/in; sets c_rc c_out c_err
  env -i PATH="$cs_bin:$PATH" "$cs_shell" -c '. "$1"; crap_report' sh "$cs_file" < "$fx/in" > "$fx/out" 2> "$fx/err"
  c_rc=$?
  c_out=$(cat "$fx/out"); c_err=$(cat "$fx/err")
}
exp_ok() { # $1 = name, $2 = input as a printf format, $3 = expected output as a printf format
  printf "$2" > "$fx/in"; eo=$(printf "$3")
  crap_run
  if [ "$c_rc" -ne 0 ] || [ "$c_out" != "$eo" ] || [ -n "$c_err" ]; then echo "$1: rc=$c_rc out=[$c_out] err=[$c_err]"; fi
}
exp_bad() { # $1 = name, $2 = input as a printf format, $3 = the line number the message names
  printf "$2" > "$fx/in"
  crap_run
  if [ "$c_rc" -ne 2 ] || [ -n "$c_out" ] || [ "$c_err" != "crap_report: invalid record at line $3" ]; then echo "$1: rc=$c_rc out=[$c_out] err=[$c_err]"; fi
}
crap_cases() { # $1 = shell, $2 = the awk directory, $3 = the file that defines crap_report; prints one line for each defect
  cs_shell=$1; cs_bin=$2; cs_file=$3
  exp_ok ok-5-50 'F\t5\t50\n' 'F\t8.1\n'
  exp_ok ok-10-0 'F\t10\t0\n' 'F\t110.0\n'
  exp_ok ok-10-100 'F\t10\t100\n' 'F\t10.0\n'
  exp_ok ok-2-0 'F\t2\t0\n' 'F\t6.0\n'
  exp_ok ok-1-100 'F\t1\t100\n' 'F\t1.0\n'
  exp_ok ok-3-75 'F\t3\t75\n' 'F\t3.1\n'
  exp_ok ok-4-75-half-up 'F\t4\t75\n' 'F\t4.3\n'
  exp_ok ok-12-75-half-up 'F\t12\t75\n' 'F\t14.3\n'
  exp_ok ok-5-87.5 'F\t5\t87.5\n' 'F\t5.0\n'
  exp_ok ok-7-33.3 'F\t7\t33.3\n' 'F\t21.5\n'
  exp_ok ok-999-0 'F\t999\t0\n' 'F\t999000.0\n'
  exp_ok ok-1-1.7-rounds-up 'F\t1\t1.7\n' 'F\t2.0\n'
  exp_ok ok-2-21.3-rounds-up 'F\t2\t21.3\n' 'F\t4.0\n'
  exp_ok ok-7-100.0 'F\t7\t100.0\n' 'F\t7.0\n'
  exp_ok ok-1-0.0 'F\t1\t0.0\n' 'F\t2.0\n'
  exp_ok ok-name-spaces 'my func (a b)\t5\t50\n' 'my func (a b)\t8.1\n'
  exp_ok ok-empty '' ''
  exp_ok ok-blank-lines '\nA\t1\t100\n\n' 'A\t1.0\n'
  exp_ok ok-order 'A\t1\t100\nB\t2\t100\n' 'A\t1.0\nB\t2.0\n'
  exp_ok ok-no-final-newline 'A\t1\t100' 'A\t1.0\n'
  exp_bad bad-c-0 'A\t0\t50\n' 1
  exp_bad bad-c-1000 'A\t1000\t50\n' 1
  exp_bad bad-c-9999 'A\t9999\t50\n' 1
  exp_bad bad-c-fraction 'A\t1.5\t50\n' 1
  exp_bad bad-c-text 'A\tabc\t50\n' 1
  exp_bad bad-c-sign 'A\t+5\t50\n' 1
  exp_bad bad-c-exponent 'A\t1e2\t50\n' 1
  exp_bad bad-c-hex 'A\t0x10\t50\n' 1
  exp_bad bad-c-nan 'A\tnan\t50\n' 1
  exp_bad bad-c-inf 'A\tinf\t50\n' 1
  exp_bad bad-c-space 'A\t 5\t50\n' 1
  exp_bad bad-c-leading-zero 'A\t05\t50\n' 1
  exp_bad bad-c-empty 'A\t\t50\n' 1
  exp_bad bad-cov-101 'A\t5\t101\n' 1
  exp_bad bad-cov-negative 'A\t5\t-1\n' 1
  exp_bad bad-cov-100.5 'A\t5\t100.5\n' 1
  exp_bad bad-cov-two-decimals 'A\t5\t87.55\n' 1
  exp_bad bad-cov-carriage-return 'A\t5\t50\r\n' 1
  exp_bad bad-cov-exponent 'A\t5\t1e2\n' 1
  exp_bad bad-cov-nan 'A\t5\tnan\n' 1
  exp_bad bad-cov-leading-dot 'A\t5\t.5\n' 1
  exp_bad bad-cov-trailing-dot 'A\t5\t5.\n' 1
  exp_bad bad-cov-text 'A\t5\tabc\n' 1
  exp_bad bad-cov-space 'A\t5\t 50\n' 1
  exp_bad bad-cov-empty 'A\t5\t\n' 1
  exp_bad bad-missing-field 'A\t5\n' 1
  exp_bad bad-four-fields 'A\t5\t50\tx\n' 1
  exp_bad bad-one-field 'A\n' 1
  exp_bad bad-spaces-line '   \n' 1
  exp_bad bad-after-good 'A\t1\t100\nB\t0\t50\n' 2
  exp_bad bad-before-good 'B\t0\t50\nA\t1\t100\n' 1
  exp_bad bad-after-blank-lines '\n\nA\t0\t50\n' 3
  echo end
}

for sh_name in sh bash dash zsh; do
  if ! command -v "$sh_name" > /dev/null 2>&1; then echo "INFO V3.44: $sh_name is not available; its cases did not run"; awk_missing="$awk_missing $sh_name"; continue; fi
  crap_cases "$sh_name" "$fx/bin-awk" "$fx/crap.sh" > "$fx/cases-$sh_name" 2>&1
  grep -qx end "$fx/cases-$sh_name" || fail_case "the cases did not complete under $sh_name"
  grep -vx end "$fx/cases-$sh_name" > "$fx/defects-$sh_name"
  while IFS= read -r d; do fail_case "$sh_name with awk: $d"; done < "$fx/defects-$sh_name"
done
for a in $awk_dirs; do
  crap_cases sh "$fx/bin-$a" "$fx/crap.sh" > "$fx/cases-awk-$a" 2>&1
  grep -qx end "$fx/cases-awk-$a" || fail_case "the cases did not complete under $a"
  grep -vx end "$fx/cases-awk-$a" > "$fx/defects-awk-$a"
  while IFS= read -r d; do fail_case "sh with $a: $d"; done < "$fx/defects-awk-$a"
done

# The document check: the new documents hold no unresolved path, client directory, temporary path, or retired wording.
oc="$root/workflows/output-compliance.md"
sed -n '/^artifact_path_check() {/,/^}/p' "$oc" > "$fx/art.sh"
[ -s "$fx/art.sh" ] || fail_case "artifact_path_check is not defined in workflows/output-compliance.md"
art_out=$( . "$fx/art.sh"; artifact_path_check "$root" workflows/advanced-quality.md docs/decisions/0016-advanced-quality.md 2>&1 )
[ -z "$art_out" ] || fail_case "ARTIFACT-001 reports: $(printf '%s' "$art_out" | head -n 1)"
for d in workflows/advanced-quality.md docs/decisions/0016-advanced-quality.md; do
  [ -f "$root/$d" ] || { fail_case "$d is missing"; continue; }
  if grep -nE '~?/\.[c]laude|~?/\.[c]odex|~?/\.[c]onfig/opencode|/[t]mp/|/var/[f]olders/' "$root/$d" > "$fx/portability.out"; then
    fail_case "$d names a client directory or a temporary path (section 6.3): $(head -n 1 "$fx/portability.out")"
  fi
done
awk '/^## Superseded Phrasings/ { found = 1; next } /^## / { found = 0 } found' "$root/references/mandatory-rules.md" \
  | grep -E '^\| [^-|]' | tail -n +2 | cut -d'|' -f2 | sed 's/^ *//; s/ *$//' > "$fx/retired.txt"
while IFS= read -r retired; do
  [ -z "$retired" ] && continue
  for d in workflows/advanced-quality.md docs/decisions/0016-advanced-quality.md; do
    [ -f "$root/$d" ] || continue
    if grep -qiF -- "$retired" "$root/$d"; then fail_case "$d holds a retired wording: $retired"; fi
  done
done < "$fx/retired.txt"

# The text check: the sections, rows, and sentences the documents must carry.
aq_text_check() { # $1 = a repository root; prints one FAIL line for each missing text
  at_root=$1
  at_need() { tr '\n' ' ' < "$at_root/$1" | tr -s ' ' | grep -qF -- "$2" || echo "FAIL V3.44: $1 lacks: $2"; }
  at_need workflows/advanced-quality.md '# Advanced Quality Workflow'
  at_need workflows/advanced-quality.md '## When It Applies'
  at_need workflows/advanced-quality.md '## Safety'
  at_need workflows/advanced-quality.md '## Step 2: The Measures'
  at_need workflows/advanced-quality.md '### Duplication'
  at_need workflows/advanced-quality.md '### Mutation'
  at_need workflows/advanced-quality.md '## Missing Tools'
  at_need workflows/advanced-quality.md 'CRAP(m) = comp(m)^2 * (1 - cov(m)/100)^3 + comp(m)'
  at_need workflows/advanced-quality.md 'The thresholds belong to the project. This workflow cites no threshold number'
  at_need workflows/advanced-quality.md 'record `git status --porcelain --untracked-files=all --ignored` and the HEAD'
  at_need workflows/advanced-quality.md 'The yes that starts the run names the paths the tools are expected to create.'
  at_need workflows/advanced-quality.md '`run outputs:` line'
  at_need workflows/advanced-quality.md '**M-137 does not govern this run.**'
  at_need workflows/advanced-quality.md 'The group mechanism is `NOT VERIFIED` until a live run.'
  at_need workflows/advanced-quality.md '`scope not mapped`'
  at_need workflows/advanced-quality.md 'CRAP values are not comparable across tools or definitions.'
  at_need workflows/advanced-quality.md 'A tool that reports a function only above its threshold gives no value below it.'
  at_need workflows/advanced-quality.md '| PMD CPD | 4 for duplication, 5 for a recoverable error | its page; which code wins when both occur is `NOT VERIFIED` |'
  at_need workflows/advanced-quality.md '- Stryker.NET: `NOT VERIFIED`, because its run command and changed-files option'
  at_need workflows/advanced-quality.md 'one installation package under `workflows/dependency-assessment.md`'
  at_need workflows/advanced-quality.md 'This workflow was not run on a real project in the change that created it.'
  at_need workflows/project-validation.md '9. the advanced quality report of `workflows/advanced-quality.md`, offered when'
  at_need workflows/project-validation.md 'add its `ADVANCED QUALITY` block'
  at_need references/official-documentation.md '## Advanced Quality Tools'
  at_need references/official-documentation.md 'consulted on 2026-12-15. Most pages show no version'
  at_need references/official-documentation.md '| https://docs.phpunit.de/en/11.5/code-coverage.html | PHPUnit 11.5 |'
  at_need README.md '### Advanced quality'
  at_need README.md 'has not been run on a real project yet.'
  at_need references/system-workflow-regression-matrix.md '| R-228 | F7 advanced quality'
  at_need workflows/system-validation.md '- workflows/advanced-quality''.md'
  at_need workflows/system-validation.md '- V3.44 the advanced quality report (R-228): the'
  at_need docs/decisions/0016-advanced-quality.md 'Design patterns: 0 selected'
}
text_defects=$(aq_text_check "$root")
[ -z "$text_defects" ] || { printf '%s\n' "$text_defects"; failures=1; }

# The mutations: each changes one line of a copy and must be reported by its cases or its text check.
mt=0; md=0
mut_script() { # $1 = name, $2 = the text to replace (once in the block), $3 = its replacement
  mt=$((mt + 1))
  ms_n=$(grep -cF -- "$2" "$fx/crap.sh")
  [ "$ms_n" -eq 1 ] || { fail_case "mutation $1 targets $ms_n lines, not 1"; return; }
  OLD=$2 NEW=$3 awk '{ i = index($0, ENVIRON["OLD"]); if (i > 0) { $0 = substr($0, 1, i - 1) ENVIRON["NEW"] substr($0, i + length(ENVIRON["OLD"])) } print }' "$fx/crap.sh" > "$fx/m.sh"
  if cmp -s "$fx/m.sh" "$fx/crap.sh"; then fail_case "mutation $1 changed nothing"; return; fi
  crap_cases sh "$fx/bin-awk" "$fx/m.sh" > "$fx/m.out" 2>&1
  if grep -qvx end "$fx/m.out"; then md=$((md + 1)); else fail_case "mutation $1 was not detected"; fi
}
mut_text() { # $1 = name, $2 = the file, $3 = the text to replace (once in the file), $4 = its replacement
  mt=$((mt + 1))
  mx_n=$(grep -cF -- "$3" "$root/$2")
  [ "$mx_n" -eq 1 ] || { fail_case "mutation $1 targets $mx_n lines, not 1"; return; }
  rm -rf "$fx/t"; mkdir -p "$fx/t"
  for f in workflows/advanced-quality.md workflows/project-validation.md references/official-documentation.md README.md references/system-workflow-regression-matrix.md workflows/system-validation.md docs/decisions/0016-advanced-quality.md; do
    [ -f "$root/$f" ] || continue
    mkdir -p "$fx/t/$(dirname "$f")"; cp "$root/$f" "$fx/t/$f"
  done
  OLD=$3 NEW=$4 awk '{ i = index($0, ENVIRON["OLD"]); if (i > 0) { $0 = substr($0, 1, i - 1) ENVIRON["NEW"] substr($0, i + length(ENVIRON["OLD"])) } print }' "$root/$2" > "$fx/t/$2"
  if cmp -s "$fx/t/$2" "$root/$2"; then fail_case "mutation $1 changed nothing"; return; fi
  case "$(aq_text_check "$fx/t")" in *"FAIL V3.44"*) md=$((md + 1)) ;; *) fail_case "mutation $1 was not detected" ;; esac
}
mut_script complexity-regex-loose 'c !~ /^[1-9][0-9]?[0-9]?$/' 'c !~ /^[0-9]+$/'
mut_script complexity-zero-allowed '[1-9][0-9]?[0-9]?' '[0-9][0-9]?[0-9]?'
mut_script complexity-four-digits '[1-9][0-9]?[0-9]?$/' '[1-9][0-9]?[0-9]?[0-9]?$/'
mut_script coverage-100-any-decimal '100(\.0)?|' '100(\.[0-9])?|'
mut_script coverage-100-point-zero-off '100(\.0)?|' '100|'
mut_script coverage-trailing-dot '(\.[0-9])?)$/' '(\.[0-9]?)?)$/'
mut_script coverage-start-anchor-off '/^(100' '/(100'
mut_script complement-wrong 'd = 1000 - q' 'd = 100 - q'
mut_script half-up-term-off '+ 500000' '+ 0'
mut_script fraction-ignored 'q = parts[1] * 10 + parts[2]' 'q = parts[1] * 10'
mut_script format-rounding-off '(t + 50)' '(t + 0)'
mut_script complexity-weight 'return first + 1000 * c' 'return first + 100 * c'
mut_script whole-wrong 'int(tenths / 10)' 'int(tenths / 100)'
mut_script fraction-digit-wrong 'tenths - whole * 10' 'tenths - whole * 9'
mut_script field-count-off 'NF != 3 || ' ''
mut_script exit-code 'exit 2' 'exit 1'
mut_script valid-flag-off 'valid = 0' 'valid = 1'
mut_script end-guard-off 'END { if (valid) for' 'END { for'
mut_script blank-skip-off '$0 == "" { next }' '$0 == "x" { next }'
mut_script field-separator-off 'FS = "\t"' 'FS = " "'
mut_script message-off 'invalid record at line %d' 'invalid record %d'
mut_script stderr-off '> "/dev/stderr"' '> "/dev/null"'
mut_script output-separator-off '$1 "\t" crap_format' '$1 " " crap_format'
mut_text workflow-formula workflows/advanced-quality.md 'CRAP(m) = comp(m)^2 * (1 - cov(m)/100)^3 + comp(m)' 'CRAP(m) = comp(m)'
mut_text workflow-no-threshold workflows/advanced-quality.md 'This workflow cites no threshold number' 'This workflow cites a threshold number'
mut_text workflow-run-outputs workflows/advanced-quality.md '`run outputs:` line' 'run output line'
mut_text workflow-status-record workflows/advanced-quality.md '--ignored` and the HEAD' '--ignored` and the branch'
mut_text workflow-m137 workflows/advanced-quality.md '**M-137 does not govern this run.**' '**M-137 governs this run.**'
mut_text workflow-group-limit workflows/advanced-quality.md 'The group mechanism is `NOT VERIFIED`' 'The group mechanism is verified'
mut_text workflow-scope-not-mapped workflows/advanced-quality.md '`scope not mapped`' '`mapped`'
mut_text workflow-comparable workflows/advanced-quality.md 'CRAP values are not comparable across tools or' 'CRAP values are comparable across tools or'
mut_text workflow-below-threshold workflows/advanced-quality.md 'A tool that reports a function only above its threshold gives no value below' 'A tool that reports a function gives a value below'
mut_text workflow-pmd-row workflows/advanced-quality.md '| PMD CPD | 4 for duplication, 5 for a recoverable error | its page; which code wins when both occur is `NOT VERIFIED` |' '| PMD CPD | 0 |'
mut_text workflow-stryker-net workflows/advanced-quality.md '- Stryker.NET: `NOT VERIFIED`, because its run command and changed-files option' '- Stryker.NET: verified, because its run command and changed-files option'
mut_text workflow-real-project-limit workflows/advanced-quality.md 'This workflow was not run on a real project in the change that created it.' 'This workflow was run.'
mut_text pointer-item-9 workflows/project-validation.md '9. the advanced quality report of `workflows/advanced-quality.md`, offered when' '9. a report, offered when'
mut_text documentation-section references/official-documentation.md '## Advanced Quality Tools' '## Quality Tools'
mut_text documentation-pinned-row references/official-documentation.md '| https://docs.phpunit.de/en/11.5/code-coverage.html | PHPUnit 11.5 |' '| removed | PHPUnit 11.5 |'
mut_text readme-section README.md '### Advanced quality' '### Quality'
mut_text matrix-row references/system-workflow-regression-matrix.md '| R-228 | F7 advanced quality' '| R-228 | F7 quality'
mut_text inventory-line workflows/system-validation.md '- workflows/advanced-quality''.md' '- workflows/advanced-quality-x.md'
mut_text record-patterns docs/decisions/0016-advanced-quality.md 'Design patterns: 0 selected' 'Design patterns: none'
printf 'V3.44 probe: mutations detected=%s of %s\n' "$md" "$mt"
[ "$mt" -eq 42 ] || fail_case "the mutation list holds $mt mutations, not 42"
[ "$failures" -eq 0 ] && echo "V3.44 PASS (awks run:$awk_dirs; not run:${awk_missing:- none})" || echo "V3.44 FAIL"
[ "$failures" -eq 0 ]
```
