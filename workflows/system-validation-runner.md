# System Validation Runner

## Purpose

This workflow holds the runner of the executable checks of
`workflows/system-validation.md` and the limits it accepts. The runner is the
only `sh` block of this file; it is extracted to a temporary file and run, as the
bootstrap block of `workflows/bootstrap.md` is. The verdict rule it applies is
the text of record in `workflows/system-validation.md` §6.0. The decision is
`docs/decisions/0008-executable-checks.md`, and V3.32 is its regression (R-214).

## Run

From the repository root:

```text
(f=$(mktemp "${TMPDIR:-/tmp}/run-blocks.XXXXXX") &&
  awk '/^```sh$/{b=1; next} b && /^```$/{exit} b' workflows/system-validation-runner.md > "$f" &&
  sh "$f" --offline --limits workflows/system-validation-runner.md workflows/system-validation.md; s=$?; rm -f "$f"; exit $s)
```

- Start the runner in the foreground of a shell, or with SIGINT at its default
  action: a background job of a script starts with SIGINT ignored, which its
  blocks inherit, and V3.31's interruption cases then fail.
- `--offline` runs no network call: the 6.1 URL check then prints a declared
  limit, and is run online by reading its block, as `commands/system-check.md`
  says.
- `--limits` names this file: the runner reads only its lines that begin with
  the word `limit`, which are in the Known limits block below.
- The exit status is 0 when every block is `PASS`, `LIMIT`, or `REVIEW` and the
  repository is unchanged, 1 otherwise, and 2 for a usage error, which creates
  nothing.
- `/system-check` runs this command (`commands/system-check.md`). Nothing runs
  it automatically.
- V3.32 in `workflows/system-validation.md` extracts the runner the same way and
  tests it against fixture repositories and mutants.

## Runner

```sh
#!/bin/sh
# Runs every fenced `sh` block of a workflow file, each in its own `sh` process from the repository root, and gives
# each block the verdict of the §6.0 rule in workflows/system-validation.md. Design: docs/decisions/0008-executable-checks.md.
#
# Usage (after extraction, see workflows/system-validation-runner.md): sh run-blocks.sh [--offline] [--limits <file>] <workflow.md>
# Exit: 0 when every block is PASS, LIMIT, or REVIEW and the repository is unchanged; 1 otherwise; 2 on a usage error.

usage() {
  echo "usage: sh run-blocks.sh [--offline] [--limits <file>] <workflow.md>" >&2
  exit 2
}

# $1 = path; prints the physical path of its directory joined with its name, or nothing when the directory is missing.
physical_path() {
  ( cd "$(dirname "$1")" 2>/dev/null && printf '%s/%s\n' "$(pwd -P)" "$(basename "$1")" )
}

# $1 = path, $2 = root: succeeds when the physical path is the root or lies under it.
inside_root() {
  case "$1" in
    "$2"/*) return 0 ;;
    *) return 1 ;;
  esac
}

# Reads the arguments and sets offline, limits, and file. Nothing is created before they are valid.
parse_args() {
  offline=0; limits=''; file=''
  while [ "$#" -gt 0 ]; do
    case "$1" in
      --offline) offline=1 ;;
      --limits) [ "$#" -ge 2 ] || usage; limits="$2"; shift ;;
      --*) echo "run-blocks: unknown option $1" >&2; usage ;;
      *) [ -z "$file" ] || usage; file="$1" ;;
    esac
    shift
  done
  [ -n "$file" ] || usage
}

# Validates the file and the limits file, and sets root. A violation exits 2 before any side effect (M-83).
validate_paths() {
  for path in "$file" ${limits:+"$limits"}; do
    if [ ! -f "$path" ] || [ -L "$path" ]; then
      echo "run-blocks: $path is not a regular file (a symbolic link is refused)" >&2; exit 2
    fi
  done
  top=$(git -C "$(dirname "$file")" rev-parse --show-toplevel 2>/dev/null) ||
    { echo "run-blocks: $file is not inside a git repository" >&2; exit 2; }
  root=$(cd "$top" && pwd -P)
  for path in "$file" ${limits:+"$limits"}; do
    physical=$(physical_path "$path")
    inside_root "$physical" "$root" ||
      { echo "run-blocks: $path is outside the repository root $root" >&2; exit 2; }
  done
  file=$(physical_path "$file")
  [ -z "$limits" ] || limits=$(physical_path "$limits")
}

require_tools() {
  for tool in awk git mktemp cksum sed grep date uname diff cat chmod rm mkdir dirname basename find sort; do
    command -v "$tool" >/dev/null 2>&1 ||
      { echo "NOT VERIFIED run-blocks: $tool is not available, no block was run"; exit 1; }
  done
}

# Prints the repository state that a read-only run must leave unchanged: HEAD, branch, refs, config, hooks, info,
# worktrees, reflog tail, status with ignored files, tracked and staged changes, and the content of every untracked or ignored
# file (`git ls-files --others` without `--exclude-standard` lists the files inside untracked and ignored directories).
repository_state() {
  gd=$(git -C "$root" rev-parse --git-common-dir 2>/dev/null | sed "s#^\([^/]\)#$root/\1#")
  git -C "$root" rev-parse HEAD 2>/dev/null
  git -C "$root" symbolic-ref -q --short HEAD 2>/dev/null || echo detached
  git -C "$root" for-each-ref 2>/dev/null
  cksum < "$gd/config" 2>/dev/null
  # Regular files and symbolic links, with their mode and link target: a link or an executable bit can enable a hook.
  # The date is left out: `ls` writes it in another form when the clock is behind the file, with nothing changed.
  find "$gd/hooks" "$gd/info" \( -type f -o -type l \) -exec sh -c 'printf "%s %s %s\n" "$(ls -ld "$1" | cut -c1-10)" "$1" "$(readlink "$1")"' sh {} \; -exec cksum {} \; 2>/dev/null | sort
  git -C "$root" worktree list --porcelain 2>/dev/null
  git -C "$root" reflog -n 3 2>/dev/null
  # The status line is a readable summary; every change it shows is also seen by the diff lines or the content list.
  git -C "$root" status --porcelain --ignored 2>/dev/null | grep -v '\.DS_Store$'
  git -C "$root" diff 2>/dev/null
  git -C "$root" diff --cached 2>/dev/null
  git -C "$root" -c core.quotePath=false ls-files --others 2>/dev/null | grep -v '\.DS_Store$' |
    while IFS= read -r other; do
      printf '%s ' "$other"; cksum < "$root/$other" 2>/dev/null || echo unreadable
    done
}

# Splits the workflow into numbered block files and a heading file per block. Only `sh` fences outside other fences
# are blocks; the nearest heading outside a fence names each block.
split_blocks() {
  awk -v d="$run" '
    /^```sh[ \t]*$/ && !fence { n++; printf "%s\n", heading > (d "/b" n ".h"); close(d "/b" n ".h"); inb = 1; fence = 1; next }
    /^```/ && inb { inb = 0; fence = 0; close(d "/b" n ".sh"); next }
    /^```/ && !inb { fence = !fence; next }
    inb { print > (d "/b" n ".sh"); next }
    !fence && /^#{2,4} / { heading = $0 }
    END { print n + 0 > (d "/count") }' "$file"
}

# Sets os and mode from the operating system and the arguments.
detect_platform() {
  case "$(uname -s)" in Darwin) os=macos ;; Linux) os=linux ;; *) os=other ;; esac
  if [ "$offline" -eq 1 ]; then mode=offline; else mode=online; fi
}

# Reports every limit entry that is malformed: an unknown operating system or mode, or a prefix that does not begin
# with "NOT VERIFIED " (an empty prefix would match every NOT VERIFIED line).
malformed_limits() {
  [ -n "$limits" ] || return 0
  awk '
    /^limit([ \t]|$)/ {
      n = split($0, f, /[ \t]+/); prefix = $0
      sub(/^limit[ \t]+[^ \t]*[ \t]+[^ \t]*[ \t]*/, "", prefix)
      if (f[1] != "limit" || n < 4 || f[2] !~ /^(macos|linux|any)$/ || f[3] !~ /^(offline|online|any)$/ ||
          prefix !~ /^NOT VERIFIED [^ \t]/) print "FAIL malformed limit: " $0
    }' "$limits"
}

# Prints the limit prefixes that apply to this operating system and mode, one per line.
active_limits() {
  [ -n "$limits" ] || return 0
  awk -v os="$os" -v mode="$mode" '
    /^limit[ \t]/ {
      line = $0; sub(/^limit[ \t]+/, "", line)
      o = line; sub(/[ \t].*$/, "", o); sub(/^[^ \t]+[ \t]+/, "", line)
      m = line; sub(/[ \t].*$/, "", m); sub(/^[^ \t]+[ \t]+/, "", line)
      if ((o == os || o == "any") && (m == mode || m == "any")) print line
    }' "$limits"
}

# $1 = a NOT VERIFIED line; succeeds when an active limit is a prefix of it, and records that the limit matched.
limited() {
  while IFS= read -r prefix; do
    case "$1" in
      "$prefix"*) printf '%s\n' "$prefix" >> "$run/matched"; return 0 ;;
    esac
  done < "$run/limits"
  return 1
}

# $1 = block number. Prints each identifier whose `<ID> PASS` line the block declares and did not print.
missing_result() {
  sed -n 's/.*echo "\(V[0-9][0-9.]*\) PASS.*/\1/p' "$run/b$1.sh" | sort -u | while IFS= read -r id; do
    grep -q "^$id PASS" "$run/b$1.out" || printf '%s\n' "$id"
  done
}

# $1 = block number, $2 = exit status. Prints the verdict of the block (the §6.0 rule, in this order).
verdict() {
  out="$run/b$1.out"
  if grep -q '^FAIL' "$out"; then echo FAIL; return; fi
  if grep -qE 'command not found$|: not found$|: command not found: ' "$out"; then echo 'NOT VERIFIED'; return; fi
  if grep -q '^NOT VERIFIED' "$out"; then
    all=1
    while IFS= read -r line; do limited "$line" || all=0; done <<EOF
$(grep '^NOT VERIFIED' "$out")
EOF
    if [ "$all" -eq 1 ] && [ "$2" -eq 0 ] && [ -z "$(missing_result "$1")" ]; then echo LIMIT; else echo 'NOT VERIFIED'; fi
    return
  fi
  case "$2" in
    0) ;;
    126|127) echo 'NOT VERIFIED'; return ;;
    *) echo FAIL; return ;;
  esac
  [ -z "$(missing_result "$1")" ] || { echo FAIL; return; }
  if [ "$(sed -n 1p "$run/b$1.sh")" = '# runner: review' ]; then echo REVIEW; else echo PASS; fi
}

# Runs every block in the foreground (a background block would start with SIGINT ignored) and reports each verdict.
run_blocks() {
  count=$(cat "$run/count"); n=1
  [ "$count" -gt 0 ] || { echo "NOT VERIFIED run-blocks: $file has no sh block"; bad=1; }
  while [ "$n" -le "$count" ]; do
    ( cd "$root" && sh "$run/b$n.sh" ) > "$run/b$n.out" 2>&1
    status=$?
    v=$(verdict "$n" "$status")
    printf '%s #%s %s\n' "$v" "$n" "$(cat "$run/b$n.h")"
    case "$v" in
      PASS|LIMIT) ;;
      REVIEW) sed 's/^/  | /' "$run/b$n.out" ;;
      *)
        bad=1
        grep -E '^(FAIL|NOT VERIFIED)|command not found|: not found$' "$run/b$n.out" | sed 's/^/  /'
        [ "$v" = FAIL ] && ! grep -q '^FAIL' "$run/b$n.out" && echo "  exited $status with no verdict line"
        grep -q '^FAIL' "$run/b$n.out" || for id in $(missing_result "$n"); do echo "  no '$id PASS' line: the block ended before its result"; done
        [ "$v" = 'NOT VERIFIED' ] && [ "$status" -ge 126 ] && [ "$status" -le 127 ] && echo "  a command was not found (exit $status)"
        ;;
    esac
    n=$((n + 1))
  done
}

# Reports every active limit that matched no line as a stale limit.
stale_limits() {
  while IFS= read -r prefix; do
    [ -n "$prefix" ] || continue
    grep -qxF -- "$prefix" "$run/matched" 2>/dev/null || { echo "FAIL stale limit: $prefix"; bad=1; }
  done < "$run/limits"
}

# Compares the repository state with the state recorded before the run, and prints the difference when it changed.
compare_state() {
  repository_state > "$run/state.after"
  if [ "$(cksum < "$run/state.after")" != "$before" ]; then
    echo "NOT VERIFIED run-blocks: the repository changed between $started and $ended"
    diff "$run/state.before" "$run/state.after" | sed 's/^/  /'
    bad=1
  fi
}

main() {
  parse_args "$@"
  require_tools
  validate_paths
  detect_platform
  bad=0
  # A template is required: without one, macOS mktemp ignores TMPDIR.
  run=$(mktemp -d "${TMPDIR:-/tmp}/run-blocks.XXXXXX") || { echo "NOT VERIFIED run-blocks: mktemp failed"; exit 1; }
  trap 'chmod -R u+rwx "$run" 2>/dev/null; rm -rf "$run"' EXIT
  trap 'chmod -R u+rwx "$run" 2>/dev/null; rm -rf "$run"; exit 1' INT TERM HUP
  mkdir "$run/tmp"; TMPDIR="$run/tmp"; export TMPDIR
  # The mode comes from the arguments only: an inherited AIE_OFFLINE (a nested run) is removed when online.
  if [ "$offline" -eq 1 ]; then AIE_OFFLINE=1; export AIE_OFFLINE; else unset AIE_OFFLINE; fi
  : > "$run/matched"; active_limits > "$run/limits"
  malformed_limits > "$run/malformed"; [ -s "$run/malformed" ] && { cat "$run/malformed"; bad=1; }
  started=$(date -u +%Y-%m-%dT%H:%M:%SZ)
  repository_state > "$run/state.before"
  before=$(cksum < "$run/state.before")
  split_blocks
  run_blocks
  stale_limits
  ended=$(date -u +%Y-%m-%dT%H:%M:%SZ)
  compare_state
  echo "run-blocks: $count blocks, $os, $mode, $started to $ended"
  exit "$bad"
}

main "$@"
```

## Known limits

Each entry has the form `limit <macos|linux|any> <offline|online|any> <exact
prefix of a NOT VERIFIED line>`. A `NOT VERIFIED` line that starts with an
active prefix is reported as `LIMIT` when its block exits 0. An active entry that
matches no line is a `FAIL` (a stale limit), so this list cannot keep an entry
that no longer applies, and an entry with an unknown operating system or mode, or a
prefix that does not begin with `NOT VERIFIED `, is a `FAIL` (a malformed limit).
Each entry states its reason.

```text
# 6.1: an offline run does not call the network; the URLs are checked by reading and running the 6.1 block online.
limit any offline NOT VERIFIED 6.1 URL check: offline run

# V3.31: one line names the case sensitivity of the disk, which depends on the volume, not on the operating system.
limit any any NOT VERIFIED V3.31: a disk that
# V3.31: a write on a full disk, Linux, and Git Bash are not exercised by the block on any runner.
limit any any NOT VERIFIED V3.31: FAILED write on a full disk, Linux, and Git Bash
# V3.31: a case-insensitive disk skips the exact-case control and a case-sensitive disk skips the spelling controls,
# so one control line is always printed. The prefix also covers the zsh and root skips, which a run with zsh
# installed and not as root does not hit.
limit any any NOT VERIFIED V3.31: control 
```
