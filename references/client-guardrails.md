# Client Guardrails

## Purpose

This is an opt-in adapter document for one client, Claude Code. It carries no
rule: the mandatory rules stay in `AGENTS.md`, and this document gives a user a
guard that blocks or asks before a tool call that would break three of them.
The system does not install the guard: the bootstrap does not write the user
settings, and the user copies the script and adds the settings entry by hand.

The guard is a guardrail and not an enforcement boundary. It reads the input of
a tool call, so a command that reaches git through a path the script does not
read (an alias, a script, a word split by quotes) is not seen. The agent rules
and the user's own review stay in force.

## What the client documents

Consulted on 2026-12-15 in the official pages of Claude Code
(`https://code.claude.com/docs/en/hooks` and
`https://code.claude.com/docs/en/settings`). The pages show no version.

- A hook in the user settings runs for the main session and inside subagents.
  A hook declared in an agent definition did not run in the probe recorded in
  `references/subagent-projection.md`, so the guard lives in the user settings.
- A PreToolUse hook receives JSON on stdin with the fields `session_id`,
  `transcript_path`, `cwd`, `permission_mode`, `hook_event_name`, `tool_name`,
  `tool_input`, and `tool_use_id`.
- Exit code 2 blocks the call and stderr is the reason shown to the model. Exit
  code 0 with no output leaves the normal permission flow. Exit code 0 with the
  JSON object `hookSpecificOutput` (fields `hookEventName`, `permissionDecision`
  with the values `allow`, `deny`, `ask`, `defer`, and `permissionDecisionReason`)
  decides. When hooks disagree the order is deny, defer, ask, allow.
- Another non-zero exit code, a missing script, and a timeout let the call
  proceed. The handler field `onFailure` takes `continue` or `block` from Claude
  Code 2.1.295; with `block`, a crash, a timeout, an exit code other than 0 and
  2, or invalid output blocks a PreToolUse call. The entry in the README does
  not set it, because a broken script would then block Bash calls until it is
  fixed. A user may add it, and it was not tested here.
- A handler has `type`, `command`, `timeout` in seconds, and `if`.
  `CLAUDE_PROJECT_DIR` is exported to command hooks and holds the directory where
  the session started.
- The documentation does not say whether stdin is compact or pretty-printed, what
  the input fields of `MultiEdit` and `NotebookEdit` are, how `ask` behaves under
  the permission modes that skip prompts, or whether user hooks need a trust step.
  Those four points are `NOT VERIFIED`.
- In a headless run with nobody to answer a prompt, a call that would ask is
  denied.

## The three guardrails

| Id | Tool | Condition | Answer |
|---|---|---|---|
| G1 | `Bash` | the words `git` and `push` both appear in the input | exit 2, blocked |
| G2 | `Bash` | the word `git` and one of `commit`, `merge`, `cherry-pick`, `revert`, `am`, `rebase` appear | `ask` |
| G3 | `Write`, `Edit`, `MultiEdit`, `NotebookEdit` | the target path is not inside an allowed root, or cannot be read | `ask` |

A word is a run of letters, digits, and the underscore, bounded by any other
character or by the edge of the text. Before the scan, the values of the keys
`cwd`, `transcript_path`, `session_id`, and `description` are deleted and the JSON
escapes of tab, newline, and carriage return become spaces, so a directory named
after a command, a description, a tab, or a line continuation does not change the
result.

G3 allows a path that is absolute, has no backslash, has no `..` segment, and
starts with an allowed root followed by a slash. The allowed roots are the
session directory (`CLAUDE_PROJECT_DIR`, else the field `cwd`), the state root
(`AI_ENGINEERING_STATE_HOME`, else the folder `.ai-engineering` of `HOME`), and
each root in `AI_ENGINEERING_GUARD_ROOTS`, a colon-separated list the user sets in
the hook command. The hooks folder of the state root, where the script lives, is
checked first and asks, so a Write or Edit of that folder, spelled as the script compares it, asks.
Another spelling of the same path is not matched; whether the client normalizes the path before the hook
is `NOT VERIFIED`. An empty root allows nothing. The session directory is not
necessarily the target project, so the guard can ask more often and allows no
extra path.

A path that is allowed is not approved: the script prints nothing and exits 0,
and the normal permission flow still applies.

False positives are expected and fail toward blocking or asking: `git stash push`,
`git config push.default`, `git log --grep=push`, a commit message that names
push, `git commit-tree`, `git merge-base`, `git pull --rebase`, and a command
with the word `git` and a word such as `am`, for example
`git log && echo "I am here"`. A description with an escaped quote around the
words can leave a fragment that is scanned. An agent does not create commits
itself under the commit policy, so these cost little.

## The guard script

The user creates this script in the hooks folder of the state root and does not
make it executable, because the settings entry runs it with `sh`. The script is the
one copy; the test block V3.43 of `workflows/system-validation.md` extracts it
from this section.

```sh
#!/bin/sh
# pretooluse-guard.sh: opt-in PreToolUse guard (G1 push, G2 history, G3 writes).
# Reads the hook JSON on stdin. Exit 2 blocks, JSON on stdout asks, exit 0 with no
# output leaves the normal permission flow. It reads stdin and prints its answer; it opens no file.
LC_ALL=C
export LC_ALL

guard_in=$(cat 2> /dev/null) || exit 0
[ -n "$guard_in" ] || exit 0

guard_json_escape() { # $1 = text; prints it escaped for a JSON string value
  printf '%s' "$1" | sed -e 's/\\/\\\\/g' -e 's/"/\\"/g' | tr -d '\n\r'
}

guard_ask() { # $1 = reason; answers ask and ends
  printf '%s' '{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"ask","permissionDecisionReason":"'"$(guard_json_escape "$1")"'"}}'
  exit 0
}

guard_deny() { # $1 = reason; blocks and ends
  printf '%s\n' "$1" >&2
  exit 2
}

guard_word() { # $1 = word; succeeds when the scanned text holds it as a word
  printf '%s' "$guard_text" | grep -Eq "(^|[^A-Za-z0-9_])$1([^A-Za-z0-9_]|\$)"
}

guard_history() { # succeeds when the scanned text names a history-changing subcommand
  for guard_w in commit merge cherry-pick revert am rebase; do
    guard_word "$guard_w" && return 0
  done
  return 1
}

guard_under() { # $1 = path, $2 = root; succeeds when the path is inside the root
  guard_root=${2%/}
  [ -n "$guard_root" ] || return 1
  case "$1" in "$guard_root"/*) return 0 ;; esac
  return 1
}

guard_tool=$(printf '%s' "$guard_in" | sed -nE 's/.*"tool_name" *: *"([^"]*)".*/\1/p' | head -n 1)

case "$guard_tool" in
  Bash)
    guard_text=$(printf '%s' "$guard_in" | sed -E \
      -e 's/"(cwd|transcript_path|session_id|description)" *: *"[^"]*"//g' \
      -e 's/\\[tnr]/ /g')
    if guard_word git; then
      guard_word push && guard_deny "Blocked by the guard: an agent never runs git push. Run it yourself."
      guard_history && guard_ask "The command can change git history. Confirm it."
    fi
    exit 0
    ;;
  Write | Edit | MultiEdit | NotebookEdit)
    guard_path=$(printf '%s' "$guard_in" |
      sed -nE 's/.*[{,[:space:]]"(file_path|notebook_path)" *: *"([^"]*)".*/\2/p' | head -n 1)
    [ -n "$guard_path" ] || guard_ask "The guard cannot read the target path. Confirm the write."
    case "$guard_path" in
      /*) ;;
      *) guard_ask "The target path is not absolute: $guard_path" ;;
    esac
    case "$guard_path" in
      *\\*) guard_ask "The target path holds a backslash: $guard_path" ;;
      */../* | */..) guard_ask "The target path holds a parent segment: $guard_path" ;;
    esac
    guard_state=${AI_ENGINEERING_STATE_HOME:-}
    if [ -z "$guard_state" ] && [ -n "${HOME:-}" ]; then
      guard_state=$HOME/.ai-engineering
    fi
    if [ -n "$guard_state" ]; then
      guard_under "$guard_path" "$guard_state/hooks" &&
        guard_ask "The target is the folder of the guard: $guard_path"
    fi
    guard_project=${CLAUDE_PROJECT_DIR:-}
    if [ -z "$guard_project" ]; then
      guard_project=$(printf '%s' "$guard_in" |
        sed -nE 's/.*"cwd" *: *"([^"]*)".*/\1/p' | head -n 1)
    fi
    guard_under "$guard_path" "$guard_project" && exit 0
    guard_under "$guard_path" "$guard_state" && exit 0
    guard_rest=${AI_ENGINEERING_GUARD_ROOTS:-}
    while [ -n "$guard_rest" ]; do
      guard_extra=${guard_rest%%:*}
      case "$guard_rest" in
        *:*) guard_rest=${guard_rest#*:} ;;
        *) guard_rest= ;;
      esac
      guard_under "$guard_path" "$guard_extra" && exit 0
    done
    guard_ask "The target is outside the allowed roots: $guard_path"
    ;;
esac
exit 0
```

## Install, test, and remove

The install steps, the settings entry with its two matcher groups, the example of
`AI_ENGINEERING_GUARD_ROOTS`, and the removal steps are in the section "Client
guardrails (Claude Code)" of `README.md`, which names the client directories. The
test block V3.43 of `workflows/system-validation.md` runs the script above on
fixtures, and the live sessions are in `docs/decisions/0015-client-guardrails.md`.

## Codex

Codex has hooks, documented at `https://learn.chatgpt.com/docs/hooks`: a hook file
or a `[hooks]` table in the Codex configuration, a handler with `type`, `command`,
`timeout`, and `matcher`, a PreToolUse deny with `permissionDecision` set to
`deny` or exit code 2, and a trust step with `/hooks` bound to the hash of the
hook. The page does not support `ask`, and calls tool hooks a useful guardrail and
not a complete enforcement boundary. The input schema and the file layout were not
read, so this system ships no Codex hook, and a Codex hook is `NOT VERIFIED`.

## Not covered

- The `PowerShell` tool, MCP tools that write or push, and writes made through
  `Bash` (redirections, `tee`, `cp`, `mv`, `rm`, `sed -i`). The rule that writes stay
  inside the target project rests on the agent rules and on the permission
  prompts for those calls.
- `git reset`, `filter-branch`, `update-ref`, `branch -D`, and other commands that move or delete refs.
- Another spelling of the hooks folder path (`./`, `//`, or another letter case on a case-insensitive volume).
- `git pull`, symbolic links inside a root that point outside it, and word
  evasions such as `g''it` and `g\it`.
- A very large input: the guard reads it as it is, and a timeout of 10 seconds
  lets the call proceed, so a shell too slow for the input is not covered.
- A headless run: an `ask` is denied, so G2 blocks a commit made there.
- Windows: the script needs a POSIX shell as the hook shell, as in Git Bash, and
  the hook on Windows is `NOT VERIFIED`; the documentation shows PowerShell
  examples.
- The four points listed under "What the client documents" as `NOT VERIFIED`, and
  how the prompt of an `ask` looks in an interactive session: the live sessions of
  2026-12-22 were headless.
