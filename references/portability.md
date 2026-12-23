# Portability Contract

## Purpose

`ai-engineering` is the source of truth and must work for every client and
every machine where it is installed. This reference defines what that means
in practice, and it is the reference the system consults before assuming
anything about the environment.

## The contract

1. **The repository is the source of truth, not the installation.** Any
   client can be pointed at the canonical path. Linking the repository into
   a client's discovery directory is a convenience for clients that only
   look in a fixed location; it is never a requirement for the rules to
   apply.
2. **The knowledge is client-neutral.** No rule, workflow, or reference
   depends on a specific client's feature. `commands/` and `agents/` are
   adapters for clients that support them; every workflow is also reachable
   without them.
3. **The procedures assume a POSIX shell.** `grep`, `sed`, `tr`, `awk`,
   `printf`, and `git` are the baseline. They are native on macOS and
   Linux, and available on Windows through Git Bash, WSL, or a POSIX layer.
   When a required tool is missing, the check reports `NOT VERIFIED` with the
   reason. It never reports a passed check it could not run.
4. **No operating-system assumption is baked into the rules.** No hardcoded
   `/tmp`, no macOS-only utilities in a shared procedure, no absolute
   system path.
5. **The learning store is resolved by the client**, not assumed:
   `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}`. A client that
   cannot resolve `$HOME` sets the variable explicitly.

## Path resolution

A path to a file of this system resolves from the ai-engineering root; a path to
a target project's file resolves from the target project. A relative link inside
a Skill folder resolves from that folder. Inside the ai-engineering repository the
root is the repository root being worked in. From another project, the root is
`$AI_ENGINEERING_HOME`, verified before use as "Setup per environment" shows,
else the directory of the `AGENTS.md` that the client's global link points to, or
of the `CLAUDE.md` in Claude Code
(`workflows/bootstrap.md`, "Relative references"). In Claude Code, the "Skill
read rule (Claude Code)" section of that workflow grants those reads from another
project; the user adds the rule, and that section states what happens without it.

| Consumer | How it reaches the knowledge |
|---|---|
| Any client, any OS | Read `$AI_ENGINEERING_HOME/AGENTS.md` and follow the workflows by path |
| OpenCode | Global configuration directory, with `AGENTS.md` and `commands/` linked to the canonical repository and the agent destinations linked to the generated projection under the state root; its Skills arrive through the global Skill directory that Claude Code also reads, so one Skill directory serves both clients |
| Claude Code | `CLAUDE.md` with `@AGENTS.md`, the canonical `commands/` directory exposed in its global directory, a global Skill directory with one link per canonical Skill, and the generated agent projection, which preloads no Skill: a subagent reads a Skill on demand from `<root>/skills/<id>/SKILL.md`, and from a target project that read needs the user's read rule of the "Skill read rule (Claude Code)" section of `workflows/bootstrap.md`. Their `agent` frontmatter applies there only with `context: fork`, which no command sets, and `permission` is not a recognized field, so a command runs in the current session |
| Codex CLI | `AGENTS.md` read from the repository root or through its global link, and the generated `.toml` agent projection, which names each allowed Skill by its repository path for an on-demand read. Codex custom prompts are deprecated in favor of Skills, so `commands/` is not linked there, and no Codex Skill directory is linked either |
| Codex agent catalogue | the 5 reader `.toml` projections generated at bootstrap into `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/projections/codex/agents/`, outside the repository |
| Aider | `AGENTS.md` loaded read-only with the option `--read` or the key `read` of its configuration, and the workflows read by path with the in-chat command `/read`. Aider documents no skills, subagents, or hooks, and does not document whether it reads `AGENTS.md` by default, which is `NOT VERIFIED`. Its automatic commits are on by default and are turned off in the setup of `README.md`. |
| Local model server (Ollama) | A model server that Aider can use, not a client; the Codex `--oss` and `oss_provider` facts are `NOT VERIFIED`. The setup is in `README.md`. OpenCode with Ollama was not consulted and is `NOT VERIFIED`. The Aider page documents a default window of 2k tokens, and `AGENTS.md` is much larger than that window, so a local model needs a larger window before the rules reach it; the page states that Aider sets one for each request by default. Following the rules with a small local model is not claimed. |
| Any client without Skills support | The canonical wording in `AGENTS.md` is enough; the Skills add operational detail |

The last row is why the canonical wording of every mandatory rule lives in
`AGENTS.md` and not in a Skill.

## Setup per environment

The setup is performed by `workflows/bootstrap.md`: after a clone, one shell
block detects the operating system and prepares the machine. On Windows the same
block runs in Git Bash, which Git for Windows provides. The steps below set the
root variable and describe what a client needs when it is set up by hand.

Setting the root:

```sh
# macOS
export AI_ENGINEERING_HOME="$HOME/Documents/ai-engineering"

# Linux
export AI_ENGINEERING_HOME="$HOME/ai-engineering"

# Windows PowerShell
$env:AI_ENGINEERING_HOME = "$HOME\ai-engineering"
```

The path is whatever the repository actually is. Verify it before use:

```sh
git -C "$AI_ENGINEERING_HOME" status --short --branch
```

### Linking, when a client only looks in a fixed directory

Inspect every destination before writing to it. A manual setup does not overwrite
an existing file or link. The bootstrap block follows the same rule with two
exceptions that the Authorized paths section of `workflows/bootstrap.md` states:
it repairs a broken link, and it moves an OpenCode or Claude Code `agents` link
that targets the canonical `agents/` directory to the generated projection. It
does not change an `agents` destination whose projection does not exist.

The link set is defined once, in the Authorized paths table of
`workflows/bootstrap.md`, and the fenced block of that workflow creates it.
This reference does not repeat the list. When it runs, `link_set_check` in
`workflows/system-validation.md` compares the destinations of that table with the
destinations the block links; it does not compare their targets.

On Windows, a symbolic link needs Developer Mode or an elevated shell. When
it is unavailable, point the client at the canonical path instead of
linking; the rules do not depend on the link. The opt-in guard of
`references/client-guardrails.md` is a POSIX shell script, so its hook on Windows
needs Git Bash as the hook shell and is `NOT VERIFIED`.

### Codex agent projections

Codex reads `.toml` agent files, not the canonical Markdown definitions. The
single POSIX bootstrap block in `workflows/bootstrap.md` generates one thin
`.toml` per canonical `agents/<id>.md` carrying
`schema: ai-engineering.subagent.v1` whose class is `reader` (`explore`,
`planner`, `architect`, `reviewer`, `reviewer-pr`): Codex's sandbox is read-only,
so an agent of class `writer`, `runner` or `state-writer` (`implementer`,
`verifier`, `writer-pr`) is skipped and its work is done inline by the surface
that runs the workflow (the PR content is delivered as text). The output directory is
`${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/projections/codex/agents/`:
outside the repository, created at first run, and the target of the
`$HOME/.codex/agents` link. No `.toml` is stored in the repository, so a fresh
checkout carries no generated artifact. Legacy canonical files without that
schema are skipped. The generator uses only POSIX tools (`awk`, `grep`, `sed`,
`mv`, `mktemp`) and never installs a TOML parser; its self-test temp directory
is removed on exit, including on failure. `mktemp` on Windows Git Bash is
`NOT VERIFIED`.

### Skill directory

The canonical Skills live in the repository's `skills/` directory. When the
client expects them in a global directory, expose each canonical Skill there.
The bootstrap keeps that directory a real directory with one link per Skill,
because a client can write into the directory it reads: the Claude app syncs
account Skills into `synced/` there. It replaces the old whole-directory link,
keeps a correct per-Skill link, repairs a broken one, removes its links to a
removed Skill, and keeps other entries ("Skill directory" in
`workflows/bootstrap.md`). OpenCode reads the same global Skill directory as
Claude Code, so one directory serves both clients. Codex's skill directory is never linked, because Codex writes its
built-in skills into the directory it reads. The Codex documentation also names a
user Skill directory; this system does not link it, a deviation recorded in
`docs/decisions/0005-client-link-bootstrap.md`.

### Client prerequisites for the native task surface

The "first action of every prompt" rule in `AGENTS.md` reaches every client
through its instruction file. The client also needs its task tool enabled:

| Client | Instruction file | Task tool | Prerequisite |
|---|---|---|---|
| OpenCode | `AGENTS.md` via the global config link | `todowrite` | the client's global configuration: `experimental.todo` and `permission.todowrite` |
| Claude Code | `CLAUDE.md` importing `@AGENTS.md` | the client's todo tool | verify in the client's tool list |
| Codex CLI | `AGENTS.md` from the repository root | the client's plan tool | verify in the client's tool list |

When a client has no equivalent tool, the rule still applies: the agent says
so instead of skipping the list silently. The prerequisites are verified
with the client's own config inspection (`opencode debug config` for
OpenCode), never assumed.

## Degradation rules

- A tool the environment does not have makes its check `NOT VERIFIED`, with
  the tool named. It is never a pass and never a silent skip.
- A client that cannot discover Skills still receives every mandatory rule,
  because the canonical wording is in `AGENTS.md`.
- A client that cannot read a file by path is pointed at the file with an
  absolute path, not a relative one.
- A procedure that assumes a POSIX shell states the assumption, so a Windows
  user knows to run it through Git Bash or WSL.

## Non-portable constructs

The following are not portable and must not appear in a shared procedure.
This list is the single source the audit check reads.

| Construct | Why | Portable alternative |
|---|---|---|
| An absolute temporary path such as `/tmp/` | Does not exist on every system | Pipe the data instead of writing a temporary file |
| A macOS-only hashing utility | macOS only | Use a command that exists on both, or state the assumption |
| The macOS-only form of an in-place edit | macOS only | Use the portable form, or state the assumption |
| The macOS-only form of a file-stat call | macOS only | Use the portable form, or state the assumption |
| The GNU-only form of a path resolver | Linux only | Use the portable form, or state the assumption |
| A client configuration directory | Client-specific | Resolve the client path at setup time |
| A home-relative absolute path in a shared procedure | Assumes one layout | Resolve it from the repository root or an environment variable |

## What the system must never do

- Assume a client's discovery directory, or that a link exists.
- Hardcode an operating-system path in a shared procedure.
- Report a check that did not execute as passed.
- Depend on a client-specific feature for a rule to apply.

The first-run rule is First Run on This Machine in AGENTS.md (M-120).
