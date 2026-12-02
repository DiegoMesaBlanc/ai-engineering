# Bootstrap Workflow

## Purpose

Prepare this machine so every agent can use the system from any project. It runs
without a hook and without any manual step: the first time an agent opens this
repository, `AGENTS.md` makes the agent run the block below once. The block
creates the global links that make the agents, commands, Skills, and workflows
discoverable, then records that this repository is ready here.

The logic is one POSIX shell block. It runs on macOS, Linux, and Windows through
Git Bash, and it is the only copy of the procedure.

## Authorized paths

The block links no client destination outside this table. It also creates the
missing parent directories of those destinations. A free destination is linked,
and one that already points at its target passes. An existing destination that
points elsewhere or is not a link is a `FAIL` and is left unchanged, with two
exceptions:

- a broken symbolic link is pointed at its target in this table, except at an
  `agents` destination whose projection does not exist;
- the OpenCode and Claude Code `agents` destinations are also repointed when
  they link to the canonical `agents/` directory of this repository;
- the Claude Code Skill destination is a real directory that holds one link per
  Skill (see "Skill directory" below). The old link from that destination to the
  whole `skills/` directory, or a broken link there, is replaced by that
  directory, and the links to a Skill that no longer exists are removed.

The decisions behind this set are quoted in `docs/decisions/0005-client-link-bootstrap.md`:

| Link | Points to |
|---|---|
| `$HOME/.config/opencode/AGENTS.md` | `AGENTS.md` of the repository |
| `$HOME/.config/opencode/commands` | `commands/` |
| `$HOME/.config/opencode/agents` | `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/projections/opencode/agents/` (generated at bootstrap) |
| `$HOME/.opencode/agents` | the same generated OpenCode projection; kept for compatibility with older clients, and its discovery is `NOT VERIFIED` |
| `$HOME/.claude/AGENTS.md` | `AGENTS.md` |
| `$HOME/.claude/CLAUDE.md` | `CLAUDE.md`, which imports `@AGENTS.md` |
| `$HOME/.claude/skills` | a real directory with one link per Skill of `skills/` (`<name>` points to `skills/<name>`) |
| `$HOME/.claude/commands` | `commands/` |
| `$HOME/.claude/agents` | `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/projections/claude/agents/` (generated at bootstrap) |
| `$HOME/.codex/AGENTS.md` | `AGENTS.md` |
| `$HOME/.codex/agents` | `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/projections/codex/agents/` (generated at bootstrap) |

Codex's own skill directory is never linked to the repository. It was observed
that Codex writes its built-in system skills into the directory it reads, and a
link from that directory to `skills/` made it write them into the repository.
Codex reads the shared instructions through its `AGENTS.md` link, and reaches
the Skills of this repository as the README's Codex CLI setup describes.

Claude and OpenCode read generated projections through `$HOME/.claude/agents`
and `$HOME/.config/opencode/agents`; Codex reads its `.toml` projections through
`$HOME/.codex/agents`. Every projection is generated at bootstrap from the
canonical `agents/<id>.md` definitions into
`${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/projections/<client>/agents/`;
no generated file is stored in the repository. The links let each client
discover the same subagent catalogue from one canonical source.

`$HOME/.claude/commands` makes the command files discoverable in Claude Code.
The command files declare `description` and `agent`, and one declares
`permission`. Claude Code applies `agent` only together with `context: fork`,
which no command sets, it ignores `permission` because it is not a field it
recognizes, and no command declares `model` (Claude Code skills documentation,
consulted 2026-11-30). A command therefore runs in the current session, and
Claude Code can also invoke it on its own. OpenCode reads the Skills through the
global Skill directory that Claude Code also reads (`$HOME/.claude/skills`), so
one Skill directory serves both clients.

### Skill directory

`$HOME/.claude/skills` is a real directory, not a link to the repository. The
Claude app syncs the Skills of the user's account into `synced/` inside it, and
while the destination was a link to `skills/`, those files landed in the
repository. The block therefore:

- creates the directory and one link `<name>` to `skills/<name>` for each folder
  of `skills/` that holds a `SKILL.md`, and leaves a link that already points
  there untouched;
- replaces the old link to the whole `skills/` directory, or a broken link, with
  that directory. An old link written with a relative path or a trailing slash
  is not recognized, and it is a `FAIL` that is kept;
- in the run that replaces the old link, moves the `synced` folder that the
  Claude app wrote into `skills/` through it to `$HOME/.claude/skills/synced`. It moves the folder only
  when git tracks no file under it and the destination does not exist; otherwise
  it prints a `NOTE` and moves nothing;
- removes only its own links: a link named `<name>` that points to
  `skills/<name>` when that folder no longer holds a `SKILL.md`;
- keeps every other entry (`synced/`, the user's own Skills, links elsewhere);
  an entry named like a repository Skill is a `FAIL`, as is a link elsewhere or
  a file at the destination itself, or a `skills/` folder with no Skill.

The second line of the ready record is a fingerprint of the Skill folders. When a
Skill is added or removed, for example by `git pull`, the first-run line prints
`missing`, and the next session runs the block, which links or removes it.

The block prints the old target of a client link that it repairs or repoints.

An `agents` destination is changed only when its projection exists.

A broken link is repaired: a symbolic link whose target no longer exists, for
example after the repository was moved, is pointed at its current target. A
symbolic link to an existing path elsewhere is not repaired, because that path
belongs to someone else; the exception is the `agents` repoint that the table
preamble states. Any other existing destination that does not point at its target
is never changed. It is a `FAIL`: the client cannot discover the system through
it, so the repository is not recorded as ready until the user moves or removes
it. A link that cannot be created (for example on Windows without Developer
Mode) is also a `FAIL`, for the same reason.

## When it runs

- **Agent (automatic):** `AGENTS.md`, the first action of a session in this
  repository, checks the record. If it is missing, the agent runs the block once
  with one shell call, reports one line, and continues with the request.
- **Person (manual, optional):** from the repository root, run the block with
  `sh` through this one line. Do not paste the block into an interactive shell,
  which can read its comments as commands.

```sh
awk '/^## The block$/{s=1;next} s&&/^```sh$/{f=1;next} f&&/^```$/{exit} f' workflows/bootstrap.md | sh
```

Links that the first session creates apply to the next session of each client, so
restart the client once after the first run.

## The block

```sh
(
  # zsh does not split unquoted parameters and rejects an unmatched glob, and the
  # block is POSIX shell: zsh runs this subshell in sh emulation.
  if [ -n "${ZSH_VERSION:-}" ]; then emulate sh; fi
  os=$(uname -s 2>/dev/null)
  case "$os" in
    Darwin) os=macos ;;
    Linux) os=linux ;;
    MINGW*|MSYS*|CYGWIN*) os=windows ;;
    *) os=unknown ;;
  esac
  failures=0
  pass() { echo "PASS  $*"; }
  fail() { echo "FAIL  $*"; failures=$((failures + 1)); }
  note() { echo "NOTE  $*"; }
  echo "AI Engineering System bootstrap (os: $os)"

  for tool in git awk grep sed dirname mkdir ln readlink cksum mv mktemp; do
    if command -v "$tool" >/dev/null 2>&1; then
      pass "$tool found"
    else
      fail "$tool missing: macOS 'xcode-select --install' or 'brew install $tool'; Linux your package manager; Windows 'winget install --id Git.Git -e'"
    fi
  done

  root=""
  if command -v git >/dev/null 2>&1; then
    root=$(git rev-parse --show-toplevel 2>/dev/null)
  fi
  if ! command -v git >/dev/null 2>&1; then
    fail "repository root not checked: git is missing"
  elif [ -z "$root" ]; then
    fail "run this block from inside the repository"
  else
    pass "repository root $root"
    for required in AGENTS.md CLAUDE.md workflows/self-learning.md workflows/system-validation.md workflows/bootstrap.md; do
      if [ -f "$root/$required" ]; then pass "$required present"; else fail "$required missing"; fi
    done

    state="${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}"
    if mkdir -p "$state/learnings/global" "$state/handoffs" "$state/bootstrap"; then
      pass "state root $state"
    else
      fail "cannot create the state root $state"
    fi

    # Fail-closed ready record: invalidate it at the start of every run and write
    # it back only when all checks pass, so a failed or interrupted run leaves the
    # repository "missing" and the first-run gate retries on the next session.
    key=$(printf '%s' "$root" | cksum | awk '{print $1}')
    base_key="$key"
    key="$base_key.v4"
    record="$state/bootstrap/$key.done"
    if [ -f "$record" ] && rm -f "$record"; then
      note "invalidated ready record for this run (key $key)"
    fi

    index="$state/learnings/index.tsv"
    if [ ! -f "$index" ]; then
      printf 'id\tscope\tstatus\tcheck\tsource\tdate\tpath\n' > "$index"
      pass "ledger index created"
    else
      pass "ledger index kept as it is"
    fi
    if awk -F '\t' 'NR == 1 { exit ($1 == "id" && NF == 7) ? 0 : 1 }' "$index"; then
      pass "ledger header valid"
    else
      fail "ledger header is not the expected one: $index"
    fi

    # The three client catalogs are generated under the neutral state root and
    # published through stable symlinks. Canonical agents/<id>.md stay in the
    # repository. A run first stages a COMPLETE catalog in a private temp
    # directory and only then swaps the symlinks, so a client never observes a
    # partial catalogue: that was the failure that cached a broken agent list.
    runid="$(date +%Y%m%d%H%M%S).$$"
    generated="$state/projections/codex/agents"
    generated_oc="$state/projections/opencode/agents"
    generated_cl="$state/projections/claude/agents"
    for d in "$state/projections/codex" "$state/projections/opencode" "$state/projections/claude"; do
      if mkdir -p "$d"; then
        pass "projection parent $d"
      else
        fail "cannot create the projection parent $d"
      fi
    done

    # A private work directory holds the staged catalogs, the parser record and
    # the self-test fixtures. It is removed on subshell exit, including on
    # failure; nothing persistent is written outside the state root.
    work=$(mktemp -d "$state/projections/.bootstrap.XXXXXX")
    if [ -n "$work" ] && [ -d "$work" ]; then
      trap 'rm -rf "$work"' EXIT
      pass "projection work directory $work"
    else
      fail "cannot create the projection work directory under $state/projections"
    fi
    stage="$work/stage"
    if mkdir -p "$stage/oc" "$stage/cl" "$stage/codex"; then
      pass "staged catalogs $stage"
    else
      fail "cannot create the staged catalogs under $work"
    fi

    # parse_canonical is ONE awk pass over the source. It exports tagged records
    # into $work/parse.rec and sets PC_* globals for the three thin writers.
    # Status: 0 = parsed, 2 = quote/backslash guard, 3 = legacy (no schema).
    parse_canonical() {
      _src="$1"
      _rec="$work/parse.rec"
      awk '
        NR==1 && $0=="---" { fm=1; next }
        fm && /^---$/ { fm=0; seen=1; next }
        fm {
          if (sk && /^    - /) { sub(/^    -[ \t]*/, ""); print "S\t" $0; next }
          if (sk) sk=0
          if (tl && /^  - /) { sub(/^  -[ \t]*/, ""); print "T\t" $0; next }
          if (tl) tl=0
          if ($0 ~ /^schema:[ \t]*/)           { sub(/^schema:[ \t]*/, ""); print "F\tschema\t" $0 }
          else if ($0 ~ /^id:[ \t]*/)          { sub(/^id:[ \t]*/, ""); print "F\tid\t" $0 }
          else if ($0 ~ /^name:[ \t]*/)        { sub(/^name:[ \t]*/, ""); print "F\tname\t" $0 }
          else if ($0 ~ /^description:[ \t]*/) { sub(/^description:[ \t]*/, ""); print "F\tdescription\t" $0 }
          else if ($0 ~ /^mode:[ \t]*/)        { sub(/^mode:[ \t]*/, ""); print "F\tmode\t" $0 }
          else if ($0 ~ /^model:[ \t]*/)       { sub(/^model:[ \t]*/, ""); print "F\tmodel\t" $0 }
          else if ($0 ~ /^  profile:[ \t]*/)   { sub(/^  profile:[ \t]*/, ""); print "F\tprofile\t" $0 }
          else if ($0 ~ /^  readOnly:[ \t]*/)  { sub(/^  readOnly:[ \t]*/, ""); print "F\treadOnly\t" $0 }
          else if ($0 ~ /^  skills:[ \t]*/)    { sk=1 }
          else if ($0 ~ /^tools:[ \t]*/)       { tl=1 }
          next
        }
        seen { if (!body) { print "BODY"; body=1 }; print }
      ' "$_src" > "$_rec" || return 2
      PC_SCHEMA=$(awk -F '\t' '$1=="F" && $2=="schema"{print $3;exit}' "$_rec")
      [ "$PC_SCHEMA" = "ai-engineering.subagent.v1" ] || return 3
      PC_BODY=$(awk -F '\t' '$1=="BODY"{b=1;next} b{print}' "$_rec")
      case "$PC_BODY" in *'"""'*|*'\'*) return 2;; esac
      PC_ID=$(awk -F '\t' '$1=="F" && $2=="id"{print $3;exit}' "$_rec")
      PC_NAME=$(awk -F '\t' '$1=="F" && $2=="name"{print $3;exit}' "$_rec")
      PC_DESCRIPTION=$(awk -F '\t' '$1=="F" && $2=="description"{print $3;exit}' "$_rec")
      PC_MODE=$(awk -F '\t' '$1=="F" && $2=="mode"{print $3;exit}' "$_rec")
      PC_MODEL=$(awk -F '\t' '$1=="F" && $2=="model"{print $3;exit}' "$_rec")
      PC_PROFILE=$(awk -F '\t' '$1=="F" && $2=="profile"{print $3;exit}' "$_rec")
      PC_READONLY=$(awk -F '\t' '$1=="F" && $2=="readOnly"{print $3;exit}' "$_rec")
      PC_TOOLS=$(awk -F '\t' '$1=="T"{print $2}' "$_rec")
      PC_SKILLS=$(awk -F '\t' '$1=="S"{print $2}' "$_rec")
      return 0
    }

    # A leading ~ or $HOME in the state root is expanded so emitted resources
    # are absolute paths, as the OpenCode permissions reference requires.
    abs_state="$state"
    case "$abs_state" in
      '~/'*) abs_state="$HOME/${abs_state#\~/}" ;;
      '$HOME/'*) abs_state="$HOME/${abs_state#\$HOME/}" ;;
    esac

    # emit_projection (Codex) keeps the existing post-parse transformation
    # pipeline byte-for-byte; only frontmatter extraction moved to parse_canonical.
    # Statuses are the same: 0 emitted, 2 guard, 3 legacy.
    emit_projection() {
      src="$1"; dest_dir="$2"
      parse_canonical "$src" || return $?
      id="$PC_ID"; name="$PC_NAME"; description="$PC_DESCRIPTION"
      mode="$PC_MODE"; profile="$PC_PROFILE"
      tools=$(printf '%s\n' "$PC_TOOLS" | awk 'NF{printf "%s%s",sep,$0;sep=", "}')
      # The Codex pipeline starts at the first "## " heading and cuts before
      # "## Result" when present; this is derived from the full parsed body.
      body=$(printf '%s\n' "$PC_BODY" | awk 'BEGIN{sec=0} !sec&&/^## /{sec=1} sec&&/^## Result/{exit} sec{print}')
      out="$dest_dir/$id.toml"
      tmp="$dest_dir/.${id}.tmp.$$"
      {
        printf '# Thin projection - DO NOT EDIT. Canonical source: agents/%s.md\n' "$id"
        printf '# Contract: schemas/subagent-contract.md (ai-engineering.subagent.v1)\n'
        printf '# Delegation mode: %s. Profile: %s. Tools: %s.\n' "$mode" "$profile" "$tools"
        printf '# Model: client default; not pinned (no authoritative Codex version source consulted).\n'
        printf '%s\n' 'sandbox_mode = "read-only"'
        printf '%s\n' 'model_reasoning_effort = "medium"'
        printf '\n'
        printf '%s\n' 'developer_instructions = """'
        printf '# %s (id: %s)\n\n' "$name" "$id"
        printf '%s\n\n' "$description"
        if [ "$mode" = parallel ]; then tail='may continue in parallel'; else tail='waits for your result'; fi
        printf 'Delegation mode: %s — the orchestrator %s. If this instruction conflicts with\n' "$mode" "$tail"
        printf 'agents/%s.md, that canonical file wins.\n\n' "$id"
        # Inject the two invariant lines immediately before "## Steps".
        printf '%s\n' "$body" | awk '
          /^## Steps$/ && !done {
            print "- No enforced dispatch timeout is available here; boundedness is NOT VERIFIED."
            print "- Do not emit lifecycle status in prose. The orchestrator owns the client"
            print "  status bar; never claim a terminal state in your message."
            print ""
            done=1
          }
          { print }
        '
        printf '%s\n' '"""'
      } > "$tmp"
      mv "$tmp" "$out"
      return 0
    }

    # Legacy agents already carry client-native frontmatter. They are passed
    # through to both Markdown clients so the full catalogue stays discoverable;
    # a canonical v1 agent never takes this path. The OpenCode pass-through
    # drops the semantic model hint because OpenCode binds a provider-qualified
    # model id, not the `opus`/`sonnet`/`haiku` aliases; the binding is reported
    # NOT VERIFIED there. The Claude pass-through keeps the hint and adds the
    # read-only tool list the independent auditor needs, because Claude does not
    # read the OpenCode permission block.
    emit_legacy() {
      src="$1"; dest_dir="$2"; client="$3"
      id=$(basename "$src" .md)
      schema=$(awk 'NR==1&&$0=="---"{fm=1;next} fm&&/^---$/{exit} fm&&/^schema:/{print $2}' "$src")
      [ "$schema" != "ai-engineering.subagent.v1" ] || return 3
      if [ "$client" = opencode ]; then
        awk '
          NR==1 && $0=="---" { fm=1; print; next }
          fm && /^---$/ { fm=0; print; next }
          fm && /^model:[ \t]*/ { next }
          { print }
        ' "$src" > "$dest_dir/$id.md" || return 2
      elif [ "$client" = claude ] && [ "$id" = external-auditor ]; then
        awk '
          NR==1 && $0=="---" { fm=1; print; next }
          fm && /^---$/ {
            if (!done) { print "disallowedTools: Write, Edit, NotebookEdit, Agent"; done=1 }
            fm=0; print; next
          }
          { print }
        ' "$src" > "$dest_dir/$id.md" || return 2
      else
        cp "$src" "$dest_dir/$id.md" || return 2
      fi
      return 0
    }

    # emit_opencode: native Markdown, deny-first permissions, one skill allow
    # per canonical id, absolute external_directory/edit boundaries for writers.
    emit_opencode() {
      src="$1"; dest_dir="$2"
      parse_canonical "$src" || return $?
      out="$dest_dir/$PC_ID.md"
      tmp="$dest_dir/.${PC_ID}.tmp.$$"
      {
        printf '%s\n' '---'
        printf 'description: %s\n' "$PC_DESCRIPTION"
        printf '%s\n' 'mode: subagent'
        printf '%s\n' 'permissions:'
        printf '%s\n' '  - action: "*"'
        printf '%s\n' '    resource: "*"'
        printf '%s\n' '    effect: deny'
        if [ "$PC_READONLY" != true ]; then
          printf '%s\n' '  - action: external_directory'
          printf '    resource: %s/*\n' "$abs_state"
          printf '%s\n' '    effect: allow'
        fi
        printf '%s\n' "$PC_SKILLS" | awk 'NF{print "  - action: skill"; print "    resource: " $0; print "    effect: allow"}'
        for a in read grep glob webfetch websearch; do
          printf '  - action: %s\n    resource: "*"\n    effect: allow\n' "$a"
        done
        if [ "$PC_READONLY" != true ]; then
          printf '%s\n' '  - action: shell'
          printf '%s\n' '    resource: "*"'
          printf '%s\n' '    effect: allow'
          printf '%s\n' '  - action: edit'
          printf '    resource: %s/*\n' "$abs_state"
          printf '%s\n' '    effect: allow'
        fi
        printf '%s\n' '---'
        printf '> Canonical delegation mode: %s. The canonical file in agents/ wins on conflict.\n' "$PC_MODE"
        printf '%s\n' "$PC_BODY"
      } > "$tmp"
      mv "$tmp" "$out"
      return 0
    }

    # emit_claude: native name/description/tools/skills frontmatter. Readers
    # never receive Bash or Write even when the canonical file lists shell.
    emit_claude() {
      src="$1"; dest_dir="$2"
      parse_canonical "$src" || return $?
      out="$dest_dir/$PC_ID.md"
      tmp="$dest_dir/.${PC_ID}.tmp.$$"
      {
        printf '%s\n' '---'
        printf 'name: %s\n' "$(claude_name)"
        printf 'description: %s\n' "$PC_DESCRIPTION"
        if [ -n "$PC_MODEL" ]; then printf 'model: %s\n' "$PC_MODEL"; fi
        printf '%s\n' 'tools:'
        case "
$PC_TOOLS
" in *'
read
'*) printf '%s\n' '  - Read' ;; esac
        case "
$PC_TOOLS
" in *'
grep
'*) printf '%s\n' '  - Grep' ;; esac
        case "
$PC_TOOLS
" in *'
glob
'*) printf '%s\n' '  - Glob' ;; esac
        case "
$PC_TOOLS
" in *'
webfetch
'*) printf '%s\n' '  - WebFetch' ;; esac
        case "
$PC_TOOLS
" in *'
websearch
'*) printf '%s\n' '  - WebSearch' ;; esac
        case "
$PC_TOOLS
" in *'
skill
'*) printf '%s\n' '  - Skill' ;; esac
        if [ "$PC_READONLY" != true ]; then
          case "
$PC_TOOLS
" in *'
shell
'*) printf '%s\n' '  - Bash' ;; esac
          case "
$PC_TOOLS
" in *'
write
'*) printf '%s\n' '  - Write' ;; esac
        fi
        if printf '%s\n' "$PC_SKILLS" | grep -q .; then
          printf '%s\n' 'skills:'
          printf '%s\n' "$PC_SKILLS" | awk 'NF{print "  - " $0}'
        else
          printf '%s\n' 'skills: []'
        fi
        printf '%s\n' '---'
        printf '> Canonical delegation mode: %s. The canonical file in agents/ wins on conflict.\n' "$PC_MODE"
        printf '%s\n' "$PC_BODY"
      } > "$tmp"
      mv "$tmp" "$out"
      return 0
    }

    # Structural gate: awk/grep only, no TOML parser and no new dependency.
    structural_gate() {
      f="$1"; id="$2"
      [ "$(grep -c '^#' "$f")" -ge 4 ] || return 1
      grep -q '^sandbox_mode = "read-only"$' "$f" || return 1
      grep -q '^model_reasoning_effort = "medium"$' "$f" || return 1
      [ "$(grep -c '^developer_instructions = """$' "$f")" -eq 1 ] || return 1
      [ "$(grep -c "(id: $id)" "$f")" -eq 1 ] || return 1
      ! grep -q '^## Result' "$f" || return 1
      [ "$(grep -c 'No enforced dispatch timeout' "$f")" -eq 1 ] || return 1
      [ "$(grep -c '^Delegation mode:' "$f")" -eq 1 ] || return 1
      return 0
    }


    # Frontmatter/body helpers used by the Markdown gates. Each gate is
    # status-returning; the caller owns the failure counter.
    fm_region() { awk 'NR==1&&$0=="---"{f=1;print;next} f&&/^---$/{print;exit} f{print}' "$1"; }
    body_md() { awk 'NR==1&&$0=="---"{f=1;next} f&&/^---$/{f=0;s=1;next} s&&!n&&/^> Canonical delegation mode:/{n=1;next} s&&n{print}' "$1"; }
    intro_line() { printf '%s\n' "$PC_BODY" | awk 'NF && !/^#/ {print; exit}'; }

    # A single-token canonical name is a valid Claude name; a multi-word display
    # name falls back to the id. "Explore" keeps its name so it overrides the
    # built-in Explore and keeps model: haiku.
    claude_name() {
      case "$PC_NAME" in
        ''|*[!A-Za-z0-9_-]*) printf '%s\n' "$PC_ID" ;;
        *) printf '%s\n' "$PC_NAME" ;;
      esac
    }

    # Only the canonical capability vocabulary may reach a writer. A capability
    # outside it fails closed; todowrite/delegate are known but unmapped here.
    gate_vocabulary() {
      printf '%s\n' "$PC_TOOLS" | awk 'NF && $0 !~ /^(read|grep|glob|shell|webfetch|websearch|skill|edit|write|todowrite|delegate)$/{bad=1} END{exit bad?1:0}'
    }

    # gate_opencode verifies the deny-first order, per-id skill grants with no
    # wildcard, reader/writer separation, absolute /* boundaries, and verbatim
    # body (including TERMINADO and the intro). "## Result" is asserted only
    # when the canonical source has it, never as a universal rule.
    gate_opencode() {
      f="$1"
      fr=$(fm_region "$f")
      printf '%s\n' "$fr" | grep -q '^mode: subagent$' || return 1
      printf '%s\n' "$fr" | grep -q '^  - action: "\*"$' || return 1
      first=$(printf '%s\n' "$fr" | grep -n '^  - action:' | head -1 | cut -d: -f1)
      [ "$first" = "5" ] || return 1
      ! printf '%s\n' "$fr" | grep -q '^tools:' || return 1
      for v in schema: 'id:' 'context:' 'invariants:' 'profile:'; do
        ! printf '%s\n' "$fr" | grep -q "^$v" || return 1
      done
      nsk=$(printf '%s\n' "$PC_SKILLS" | awk 'NF{n++} END{print n+0}')
      [ "$(printf '%s\n' "$fr" | grep -c '^  - action: skill$')" -eq "$nsk" ] || return 1
      ! printf '%s\n' "$fr" | grep -A1 '^  - action: skill$' | grep -q 'resource: "\*"' || return 1
      if [ "$PC_READONLY" = true ]; then
        ! printf '%s\n' "$fr" | grep -q 'external_directory' || return 1
        ! printf '%s\n' "$fr" | grep -q '^  - action: shell$' || return 1
        ! printf '%s\n' "$fr" | grep -q '^  - action: edit$' || return 1
      else
        printf '%s\n' "$fr" | grep -q '^  - action: external_directory$' || return 1
        printf '%s\n' "$fr" | grep -q '^  - action: shell$' || return 1
        er=$(printf '%s\n' "$fr" | grep -A1 '^  - action: edit$' | grep 'resource:' | sed 's/^ *resource: //')
        case "$er" in "$abs_state"/*) ;; *) return 1;; esac
        case "$er" in */\*) ;; *) return 1;; esac
        xr=$(printf '%s\n' "$fr" | grep -A1 '^  - action: external_directory$' | grep 'resource:' | sed 's/^ *resource: //')
        [ "$xr" = "$er" ] || return 1
      fi
      b=$(body_md "$f")
      printf '%s\n' "$b" | grep -q 'TERMINADO' || return 1
      printf '%s\n' "$b" | grep -Fq "$(intro_line)" || return 1
      if printf '%s\n' "$PC_BODY" | grep -q '^## Result'; then
        printf '%s\n' "$b" | grep -q '^## Result' || return 1
      fi
      return 0
    }

    # gate_claude verifies name/description, the tool map, reader omission of
    # Bash/Write, the skills list, and the same verbatim-body assertions.
    gate_claude() {
      f="$1"
      fr=$(fm_region "$f")
      printf '%s\n' "$fr" | grep -q "^name: $(claude_name)$" || return 1
      printf '%s\n' "$fr" | grep -q '^description: .' || return 1
      if [ "$PC_READONLY" = true ]; then
        ! printf '%s\n' "$fr" | grep -q '^  - Bash$' || return 1
        ! printf '%s\n' "$fr" | grep -q '^  - Write$' || return 1
      fi
      nsk=$(printf '%s\n' "$PC_SKILLS" | awk 'NF{n++} END{print n+0}')
      [ "$(printf '%s\n' "$fr" | awk '/^skills:/{s=1;next} /^  - /&&s{n++} /^---$/&&s{exit} END{print n+0}')" -eq "$nsk" ] || return 1
      b=$(body_md "$f")
      printf '%s\n' "$b" | grep -q 'TERMINADO' || return 1
      printf '%s\n' "$b" | grep -Fq "$(intro_line)" || return 1
      if printf '%s\n' "$PC_BODY" | grep -q '^## Result'; then
        printf '%s\n' "$b" | grep -q '^## Result' || return 1
      fi
      return 0
    }
    projected=0
    legacy_projected=0
    expected_md=""
    expected_toml=""
    for src in "$root"/agents/*.md; do
      parse_canonical "$src"; rc=$?
      if [ "$rc" -eq 3 ]; then
        lid=$(basename "$src" .md)
        emit_legacy "$src" "$stage/oc" opencode || fail "legacy pass-through failed for $lid (OpenCode)"
        emit_legacy "$src" "$stage/cl" claude || fail "legacy pass-through failed for $lid (Claude)"
        expected_md="$expected_md $lid"
        legacy_projected=$((legacy_projected + 1))
        continue
      fi
      if [ "$rc" -ne 0 ]; then
        fail "parse guard rejected $(basename "$src") (status $rc)"
        continue
      fi
      id="$PC_ID"
      gate_vocabulary || { fail "unknown capability in $id"; continue; }
      emit_projection "$src" "$stage/codex" || { fail "Codex emitter rejected $id"; continue; }
      emit_opencode "$src" "$stage/oc" || { fail "OpenCode emitter rejected $id"; continue; }
      emit_claude "$src" "$stage/cl" || { fail "Claude emitter rejected $id"; continue; }
      structural_gate "$stage/codex/$id.toml" "$id" || fail "structural gate failed for $id.toml"
      gate_opencode "$stage/oc/$id.md" || fail "OpenCode gate failed for $id.md"
      gate_claude "$stage/cl/$id.md" || fail "Claude gate failed for $id.md"
      expected_md="$expected_md $id"
      expected_toml="$expected_toml $id"
      projected=$((projected + 1))
    done
    pass "generated $projected projections and $legacy_projected legacy pass-throughs"

    # gate_catalog checks the EXACT id set and file count of a catalog. It runs
    # on the staged catalog BEFORE publishing, so a missing agent can never be
    # published as a partial catalog and cached by a client on startup.
    gate_catalog() {
      d="$1"; suffix="$2"; expected="$3"; count="$4"
      [ "$(ls -A "$d" 2>/dev/null | wc -l | tr -d ' ')" = "$count" ] || return 1
      actual=$(ls "$d" 2>/dev/null | grep "\\.$suffix\$" | sed "s/\\.$suffix\$//" | sort)
      want=$(printf '%s\n' $expected | sort)
      [ "$actual" = "$want" ] || return 1
      return 0
    }

    # Executing self-tests, in a subshell so deliberate failures cannot touch
    # the global counter. The temp dir is removed on exit, including on failure.
    projection_selftest() (
      t=$(mktemp -d "$work/.selftest.XXXXXX") || return 1
      trap 'rm -rf "$t"' EXIT
      mkdir -p "$t/oc" "$t/cl" "$t/codex" || return 1
      selftest_fail=0
      chk() { echo "FAIL selftest $*" >&2; selftest_fail=1; return 1; }

      # Both rejection cases: a TOML-breaking triple quote or backslash in the body.
      printf '%s\n' '---' 'schema: ai-engineering.subagent.v1' 'id: bad-tq' '---' '## Boundaries' 'has """ here' > "$t/bad-tq.md"
      emit_projection "$t/bad-tq.md" "$t/codex"; rc=$?
      { [ "$rc" -ne 0 ] && [ ! -e "$t/codex/bad-tq.toml" ]; } || chk triple-quote
      printf '%s\n' '---' 'schema: ai-engineering.subagent.v1' 'id: bad-bs' '---' '## Boundaries' 'has \ here' > "$t/bad-bs.md"
      emit_projection "$t/bad-bs.md" "$t/codex"; rc=$?
      { [ "$rc" -ne 0 ] && [ ! -e "$t/codex/bad-bs.toml" ]; } || chk backslash
      printf '%s\n' '---' 'name: legacy' 'description: legacy' 'mode: primary' 'model: opus' '---' '# Legacy' > "$t/legacy.md"
      parse_canonical "$t/legacy.md"; [ $? -eq 3 ] || chk legacy-skip
      emit_legacy "$t/legacy.md" "$t/oc" opencode || chk legacy-oc-pass
      emit_legacy "$t/legacy.md" "$t/cl" claude || chk legacy-cl-pass
      cmp -s "$t/legacy.md" "$t/cl/legacy.md" || chk legacy-cl-verbatim
      ! grep -q '^model:' "$t/oc/legacy.md" || chk legacy-oc-model-stripped
      grep -q '^model: opus$' "$t/cl/legacy.md" || chk legacy-cl-model
      # The independent auditor reaches Claude without the OpenCode permission
      # block, so the Claude pass-through denies the writing and dispatch tools.
      printf '%s\n' '---' 'name: external-auditor' 'description: auditor' 'mode: all' '---' '# Auditor' > "$t/external-auditor.md"
      emit_legacy "$t/external-auditor.md" "$t/cl" claude || chk auditor-cl-pass
      grep -q '^disallowedTools: Write, Edit, NotebookEdit, Agent$' "$t/cl/external-auditor.md" || chk auditor-cl-tools

      # Writer fixture: readOnly false, two skill ids, read+write, with Result.
      printf '%s\n' '---' 'schema: ai-engineering.subagent.v1' 'id: ft-writer' \
        'name: Fixture Writer' 'description: fixture writer description' 'mode: underneath' \
        'context:' '  profile: full@1' '  skills:' '    - alpha' '    - beta' \
        'tools:' '  - read' '  - write' 'invariants:' '  readOnly: false' '---' '' \
        '# Fixture Writer' 'intro sentence here.' '' '## Boundaries' '## Result' 'terminal text' 'TERMINADO' \
        > "$t/ft-writer.md"
      parse_canonical "$t/ft-writer.md" || chk writer-parse
      gate_vocabulary || chk writer-vocabulary
      emit_legacy "$t/ft-writer.md" "$t/oc" opencode; [ $? -eq 3 ] || chk legacy-reject-canonical
      emit_opencode "$t/ft-writer.md" "$t/oc" || chk writer-oc-emit
      emit_claude "$t/ft-writer.md" "$t/cl" || chk writer-cl-emit
      gate_opencode "$t/oc/ft-writer.md" || chk writer-oc-gate
      gate_claude "$t/cl/ft-writer.md" || chk writer-cl-gate
      fr=$(fm_region "$t/oc/ft-writer.md")
      printf '%s\n' "$fr" | grep -q '^mode: subagent$' || chk writer-oc-mode-subagent
      printf '%s\n' "$fr" | grep -q '^  - action: external_directory$' || chk writer-external
      [ "$(printf '%s\n' "$fr" | grep -c '^  - action: skill$')" -eq 2 ] || chk writer-two-skills
      ! printf '%s\n' "$fr" | grep -A1 '^  - action: skill$' | grep -q 'resource: "\*"' || chk writer-skill-wildcard
      ! printf '%s\n' "$fr" | grep -q '^tools:' || chk writer-no-tools-key
      printf '%s\n' "$fr" | grep -q '^  - action: edit$' || chk writer-edit
      er=$(printf '%s\n' "$fr" | grep -A1 '^  - action: edit$' | grep 'resource:' | sed 's/^ *resource: //')
      case "$er" in "$abs_state"/*) ;; *) chk writer-edit-absolute ;; esac
      case "$er" in */\*) ;; *) chk writer-edit-wildcard ;; esac
      cfr=$(fm_region "$t/cl/ft-writer.md")
      printf '%s\n' "$cfr" | grep -q '^name: ft-writer$' || chk writer-cl-name
      printf '%s\n' "$cfr" | grep -q '^  - Write$' || chk writer-cl-write
      printf '%s\n' "$cfr" | grep -q '^  - alpha$' || chk writer-cl-skills
      body_md "$t/oc/ft-writer.md" > "$t/oc.body"
      body_md "$t/cl/ft-writer.md" > "$t/cl.body"
      diff -q "$t/oc.body" "$t/cl.body" >/dev/null || chk writer-body-parity
      b=$(body_md "$t/oc/ft-writer.md"); printf '%s\n' "$b" | grep -q '^## Result' || chk writer-result
      printf '%s\n' "$b" | grep -q 'TERMINADO' || chk writer-terminal

      # Reader fixture: readOnly true with shell listed and skills: [] -> no
      # Bash/Write, no external_directory, no edit, empty skills list.
      printf '%s\n' '---' 'schema: ai-engineering.subagent.v1' 'id: ft-reader' \
        'name: Fixture Reader' 'description: fixture reader description' 'mode: parallel' \
        'context:' '  profile: full@1' '  skills: []' \
        'tools:' '  - read' '  - grep' '  - shell' 'invariants:' '  readOnly: true' '---' '' \
        '# Fixture Reader' 'reader intro sentence.' '' '## Steps' 'step' 'TERMINADO' > "$t/ft-reader.md"
      parse_canonical "$t/ft-reader.md" || chk reader-parse
      gate_vocabulary || chk reader-vocabulary
      emit_opencode "$t/ft-reader.md" "$t/oc" || chk reader-oc-emit
      emit_claude "$t/ft-reader.md" "$t/cl" || chk reader-cl-emit
      gate_opencode "$t/oc/ft-reader.md" || chk reader-oc-gate
      gate_claude "$t/cl/ft-reader.md" || chk reader-cl-gate
      fr=$(fm_region "$t/oc/ft-reader.md")
      ! printf '%s\n' "$fr" | grep -q 'external_directory' || chk reader-external
      ! printf '%s\n' "$fr" | grep -q '^  - action: edit$' || chk reader-edit
      [ "$(printf '%s\n' "$fr" | grep -c '^  - action: skill$')" -eq 0 ] || chk reader-skills
      cfr=$(fm_region "$t/cl/ft-reader.md")
      ! printf '%s\n' "$cfr" | grep -q '^  - Bash$' || chk reader-cl-bash
      ! printf '%s\n' "$cfr" | grep -q '^  - Write$' || chk reader-cl-write
      printf '%s\n' "$cfr" | grep -q '^skills: \[\]$' || chk reader-cl-empty-skills
      printf '%s\n' "$cfr" | grep -q '^  - Grep$' || chk reader-cl-grep

      # Single-token canonical name: Explore keeps its name in the Claude
      # projection so it overrides the built-in Explore and keeps model: haiku.
      printf '%s\n' '---' 'schema: ai-engineering.subagent.v1' 'id: ft-explore' \
        'name: Explore' 'description: fixture explore description' 'mode: underneath' \
        'model: haiku' 'context:' '  profile: lean@1' '  skills: []' \
        'tools:' '  - read' '  - skill' 'invariants:' '  readOnly: true' '---' '' \
        '# Fixture Explore' 'explore intro sentence.' '' '## Steps' 'step' 'TERMINADO' > "$t/ft-explore.md"
      parse_canonical "$t/ft-explore.md" || chk explore-parse
      emit_claude "$t/ft-explore.md" "$t/cl" || chk explore-cl-emit
      gate_claude "$t/cl/ft-explore.md" || chk explore-cl-gate
      cfr=$(fm_region "$t/cl/ft-explore.md")
      printf '%s\n' "$cfr" | grep -q '^name: Explore$' || chk explore-cl-name
      printf '%s\n' "$cfr" | grep -q '^model: haiku$' || chk explore-cl-model
      printf '%s\n' "$cfr" | grep -q '^  - Skill$' || chk explore-cl-skill
      b=$(body_md "$t/oc/ft-reader.md"); ! printf '%s\n' "$b" | grep -q '^## Result' || chk reader-no-result
      printf '%s\n' "$b" | grep -Fq 'reader intro sentence.' || chk reader-intro

      # An unknown capability fails closed through gate_vocabulary.
      printf '%s\n' '---' 'schema: ai-engineering.subagent.v1' 'id: ft-badcap' \
        'name: Bad Cap' 'description: bad capability' 'mode: underneath' 'tools:' '  - teleport' \
        'invariants:' '  readOnly: true' '---' '' '# Bad Cap' 'intro.' > "$t/ft-badcap.md"
      parse_canonical "$t/ft-badcap.md" || chk badcap-parse
      ! gate_vocabulary || chk badcap-vocabulary

      # Idempotency: a second emission is byte-identical for all three writers.
      h1=$(cksum < "$t/oc/ft-reader.md" | awk '{print $1}')
      emit_opencode "$t/ft-reader.md" "$t/oc" || chk idem-oc-emit
      h2=$(cksum < "$t/oc/ft-reader.md" | awk '{print $1}')
      [ "$h1" = "$h2" ] || chk idem-oc
      # Catalog gate rejects an incomplete id set as well as a stray file.
      mkdir -p "$t/cat" || chk cat-mkdir
      printf x > "$t/cat/a.md"; printf x > "$t/cat/b.md"
      gate_catalog "$t/cat" md "a b" 2 || chk cat-gate-pass
      ! gate_catalog "$t/cat" md "a b c" 3 || chk cat-gate-missing
      ! gate_catalog "$t/cat" md "a" 1 || chk cat-gate-extra

      [ "$selftest_fail" -eq 0 ] || return 1
      return 0
    )
    if projection_selftest; then
      pass "projection emitter/gate self-test passed"
    else
      fail "projection emitter/gate self-test failed"
    fi

    # Replace a symlink atomically with rename(2). BSD mv needs -h so an existing
    # symlink to a directory is replaced instead of descended into; GNU mv uses
    # -T. ln -sfn is the last resort and is NOT atomic, so it is only a fallback.
    atomic_symlink() {
      target="$1"; dest="$2"; tmp="$dest.tmp.$$"
      rm -f "$tmp" 2>/dev/null
      ln -s "$target" "$tmp" || return 1
      if [ "$os" = macos ]; then
        if mv -h -f "$tmp" "$dest" 2>/dev/null; then return 0; fi
      elif [ "$os" = linux ]; then
        if mv -T -f "$tmp" "$dest" 2>/dev/null; then return 0; fi
      fi
      if ln -sfn "$target" "$dest" 2>/dev/null; then rm -f "$tmp"; return 0; fi
      rm -f "$tmp"
      return 1
    }

    # Publish one complete catalog: verify it, move it to a versioned directory,
    # then atomically repoint the stable symlink. A pre-existing real directory
    # is migrated aside once; discovery links always target the stable path.
    publish_projection() {
      client="$1"; staged="$2"; stable="$3"; suffix="$4"; expected="$5"; count="$6"
      base=$(dirname "$stable")
      gen="$base/.agents.$runid.$client"
      gate_catalog "$staged" "$suffix" "$expected" "$count" || {
        fail "$client staged catalog is incomplete ($count expected)"; return 1; }
      # On OpenCode the user requires five agents: built-in Plan and Build, plus
      # orchestrator and coder (primary) and external-auditor (all). Every other
      # custom agent must be a subagent.
      # Only the OpenCode projection carries a client `mode:` frontmatter field.
      # Claude ignores `mode`, discovers every definition as a subagent, has
      # Plan but no Build, and can run any definition with `claude --agent`.
      if [ "$client" = opencode ]; then
        agents_n=0
        subs_n=0
        for f in "$staged"/*.md; do
          id=$(basename "$f" .md)
          m=$(awk 'NR==1&&$0=="---"{fm=1;next} fm&&/^---$/{exit} fm&&/^mode:/{print $2;exit}' "$f")
          case "$id" in
            orchestrator|coder)
              [ "$m" = primary ] || { fail "$id must stay primary (got $m)"; return 1; } ;;
            external-auditor)
              [ "$m" = all ] || { fail "external-auditor must stay all (got $m)"; return 1; } ;;
            *)
              [ "$m" = subagent ] || { fail "$id must be a subagent (got $m)"; return 1; } ;;
          esac
          case "$m" in
            primary|all) agents_n=$((agents_n + 1)) ;;
            subagent) subs_n=$((subs_n + 1)) ;;
          esac
        done
        pass "$client agent/subagent split verified ($agents_n custom agents, $subs_n subagents)"
      fi
      rm -rf "$gen" || { fail "cannot clear $gen"; return 1; }
      mv "$staged" "$gen" || { fail "cannot promote $client staged catalog"; return 1; }
      if [ -d "$stable" ] && [ ! -L "$stable" ]; then
        mv "$stable" "$base/.agents.migrated.$runid.$client" || {
          fail "cannot migrate the old $client directory"; return 1; }
        note "kept the previous $client directory as $base/.agents.migrated.$runid.$client"
      fi
      atomic_symlink "$gen" "$stable" || { fail "cannot publish the $client catalog link"; return 1; }
      pass "$client catalog published with $count agents ($(basename "$gen"))"
      for old in "$base"/.agents.*; do
        [ -d "$old" ] || continue
        [ "$old" = "$gen" ] && continue
        case "$old" in "$base"/.agents.migrated.*) continue ;; esac
        rm -rf "$old" || fail "could not prune the old $client catalog $old"
      done
    }
    publish_projection codex "$stage/codex" "$generated" toml "$expected_toml" "$projected"
    publish_projection opencode "$stage/oc" "$generated_oc" md "$expected_md" "$((projected + legacy_projected))"
    publish_projection claude "$stage/cl" "$generated_cl" md "$expected_md" "$((projected + legacy_projected))"

    link_one() {
      target="$1"
      dest="$2"
      if [ -L "$dest" ] && [ "$(readlink "$dest")" = "$target" ]; then
        pass "$dest already links to the repository"
      elif [ -L "$dest" ] && [ ! -e "$dest" ]; then
        previous=$(readlink "$dest")
        if ln -sfn "$target" "$dest"; then
          pass "repaired $dest (it pointed at $previous, which no longer exists, for example after the repository moved)"
        else
          fail "could not repair the broken link $dest (it points at $previous)"
        fi
      elif [ -e "$dest" ] || [ -L "$dest" ]; then
        fail "$dest exists and is not a link to this repository; it was not changed. Move or remove it, then run again"
      elif mkdir -p "$(dirname "$dest")" && ln -s "$target" "$dest" 2>/dev/null; then
        pass "linked $dest"
      else
        fail "could not link $dest (on Windows enable Developer Mode, or point the client at the repository path); the client cannot discover the system until it is linked"
      fi
    }

    # migrate_synced moves the folder that the Claude app synced into the
    # repository through the old whole-directory Skill link. link_skills calls it
    # only in the run that replaced that link, and it never moves a folder that
    # holds a file git tracks or a destination that already exists.
    migrate_synced() {
      ms_root="$1"; ms_from="$2/synced"; ms_to="$3/synced"; ms_rel=${ms_from#"$ms_root"/}
      if [ ! -d "$ms_from" ] || [ -L "$ms_from" ]; then
        return 0
      fi
      if ! ms_tracked=$(git -C "$ms_root" ls-files -- "$ms_rel" 2>/dev/null); then
        note "$ms_from was not moved: git could not list it. It is not ignored: move it to $ms_to yourself and do not add it to git"
      elif [ -n "$ms_tracked" ]; then
        note "$ms_from was not moved: git tracks files under it"
      elif [ -e "$ms_to" ] || [ -L "$ms_to" ]; then
        note "$ms_from was not moved: $ms_to already exists. It is not ignored: remove or move it yourself and do not add it to git"
      elif mv "$ms_from" "$ms_to"; then
        note "moved $ms_from, which the Claude app synced into the repository, to $ms_to"
      else
        note "could not move $ms_from to $ms_to. It is not ignored: move it yourself and do not add it to git"
      fi
    }

    # link_skills keeps the Skill destination a real directory with one link per
    # Skill of the repository, so the files that a client writes there (the
    # Claude app syncs account Skills into synced/) never land in the repository.
    # It replaces the old whole-directory link, links each folder that holds a
    # SKILL.md through link_one, and removes only its own links to a Skill that no
    # longer exists. It uses only sk_ names, because link_one sets target and dest.
    link_skills() {
      sk_src="$1"; sk_dest="$2"; sk_n=0; sk_any=no
      for sk_f in "$sk_src"/*/SKILL.md; do
        if [ -f "$sk_f" ]; then sk_any=yes; fi
      done
      if [ "$sk_any" = no ]; then
        fail "no Skill (a folder with SKILL.md) in $sk_src; the Skill links of $sk_dest were not created"
        return 1
      fi
      if [ -L "$sk_dest" ]; then
        sk_cur=$(readlink "$sk_dest")
        if [ "$sk_cur" = "$sk_src" ] || [ ! -e "$sk_dest" ]; then
          if ! { rm -f "$sk_dest" && mkdir "$sk_dest"; }; then
            fail "could not replace the link $sk_dest (it pointed at $sk_cur) with a Skill directory"
            return 1
          fi
          pass "replaced the link $sk_dest (it pointed at $sk_cur) with a directory of Skill links"
          if [ "$sk_cur" = "$sk_src" ]; then
            migrate_synced "$root" "$sk_src" "$sk_dest"
          fi
        else
          fail "$sk_dest links to $sk_cur instead of being a directory of Skill links; it was not changed. Move or remove it, then run again"
          return 1
        fi
      elif [ -e "$sk_dest" ] && [ ! -d "$sk_dest" ]; then
        fail "$sk_dest is a file, not a directory of Skill links; it was not changed. Move or remove it, then run again"
        return 1
      elif [ ! -d "$sk_dest" ] && ! mkdir -p "$sk_dest"; then
        fail "could not create the Skill directory $sk_dest"
        return 1
      fi
      for sk_f in "$sk_src"/*/SKILL.md; do
        [ -f "$sk_f" ] || continue
        sk_dir=${sk_f%/SKILL.md}
        link_one "$sk_dir" "$sk_dest/${sk_dir##*/}"
        sk_n=$((sk_n + 1))
      done
      for sk_e in "$sk_dest"/* "$sk_dest"/.[!.]* "$sk_dest"/..?*; do
        [ -L "$sk_e" ] || continue
        sk_name=${sk_e##*/}
        sk_cur=$(readlink "$sk_e")
        if [ "$sk_cur" = "$sk_src/$sk_name" ] && [ ! -f "$sk_src/$sk_name/SKILL.md" ]; then
          if rm -f "$sk_e"; then
            note "removed the Skill link $sk_e (its Skill $sk_cur no longer exists)"
          else
            fail "could not remove the Skill link $sk_e to the removed Skill $sk_cur"
          fi
        fi
      done
      pass "$sk_n Skill links checked in $sk_dest"
    }

    # The Skill fingerprint is the second line of the ready record. The first-run
    # line computes it with the same text, so a Skill folder that is added or
    # removed, or that gains or loses its SKILL.md, makes the record "missing".
    fingerprint=$(LC_ALL=C sh -c 'r=$1; for s in "$r"/skills/*/SKILL.md; do [ -f "$s" ] && printf "%s\n" "${s#"$r"/}"; done | cksum' sh "$root")

    # relink_projection is guarded and idempotent: it repoints only links whose
    # current target is the canonical directory, a previously generated
    # projection, or a broken link. A real directory, a regular file, or a link
    # elsewhere fails closed, untouched.
    relink_projection() {
      dest="$1"; target="$2"; shift 2
      if [ ! -d "$target" ]; then
        fail "$target does not exist, so $dest was not changed"
        return 1
      fi
      if [ -L "$dest" ] && [ "$(readlink "$dest")" = "$target" ]; then
        pass "$dest already points at its projection"
        return 0
      fi
      if [ -L "$dest" ]; then
        cur=$(readlink "$dest")
        known=no
        for old in "$@"; do [ "$cur" = "$old" ] && known=yes; done
        if [ ! -e "$dest" ] || [ "$known" = yes ]; then
          if ln -sfn "$target" "$dest"; then
            pass "repointed $dest to its projection (it pointed at $cur)"
            return 0
          fi
          fail "could not repoint $dest"
          return 1
        fi
        fail "$dest points elsewhere ($cur); it was not changed"
        return 1
      fi
      if [ -e "$dest" ]; then
        fail "$dest exists and is not a link; it was not changed"
        return 1
      fi
      if mkdir -p "$(dirname "$dest")" && ln -s "$target" "$dest" 2>/dev/null; then
        pass "linked $dest to its projection"
        return 0
      fi
      fail "could not link $dest"
      return 1
    }
    link_one "$root/AGENTS.md" "$HOME/.config/opencode/AGENTS.md"
    link_one "$root/commands" "$HOME/.config/opencode/commands"
    relink_projection "$HOME/.config/opencode/agents" "$generated_oc" "$root/agents"
    link_one "$root/AGENTS.md" "$HOME/.claude/AGENTS.md"
    link_one "$root/CLAUDE.md" "$HOME/.claude/CLAUDE.md"
    link_skills "$root/skills" "$HOME/.claude/skills"
    link_one "$root/commands" "$HOME/.claude/commands"
    link_one "$root/AGENTS.md" "$HOME/.codex/AGENTS.md"
    relink_projection "$HOME/.opencode/agents" "$generated_oc" "$root/agents"
    relink_projection "$HOME/.claude/agents" "$generated_cl" "$root/agents"
    relink_projection "$HOME/.codex/agents" "$generated" "$generated"

    if [ "$failures" -eq 0 ]; then
      printf '%s\n%s\n' "$root" "$fingerprint" > "$record"
      for old in "$state/bootstrap/$base_key".done "$state/bootstrap/$base_key".v*.done; do
        [ -e "$old" ] || continue
        [ "$old" = "$record" ] && continue
        rm -f "$old" && note "removed superseded ready record $(basename "$old")"
      done
      pass "repository recorded as ready (key $key)"
    fi
  fi

  if [ "$failures" -eq 0 ]; then
    pass "required checks passed"
    if [ "$os" = "windows" ]; then
      note "OpenCode, Claude, and Codex discovery on Windows is NOT VERIFIED until each client is opened there."
    fi
  else
    echo "FAIL  $failures check(s) failed; fix them and run the block again."
    exit 1
  fi
)
```

## Record check

The record is keyed by the repository root with `cksum`, the same POSIX checksum
the block uses. Its first line is the root, and its second line is the Skill
fingerprint. `AGENTS.md` runs this one line, which prints `ready` only when the
record of this root exists and its fingerprint matches the Skill folders. The
line computes everything in a fixed `sh` with `LC_ALL=C`, so an alias, a hook, or
an option of the user's shell does not change it. An alias or function named
`sh` makes the line print `missing`, or nothing when `echo` is also replaced:

```sh
LC_ALL=C sh -c 'r=$(git rev-parse --show-toplevel 2>/dev/null) || { echo missing; exit 0; }; k=$(printf "%s" "$r" | cksum | awk "{print \$1}"); f=$(for s in "$r"/skills/*/SKILL.md; do [ -f "$s" ] && printf "%s\n" "${s#"$r"/}"; done | cksum); if [ "$(sed -n 2p "${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/bootstrap/$k.v4.done" 2>/dev/null)" = "$f" ]; then echo ready; else echo missing; fi' || echo missing
```

## Steps

1. **Tools.** `git`, `awk`, `grep`, `sed`, `dirname`, `mkdir`, `ln`, `readlink`,
   `cksum`, `mv`, and `mktemp` must be on the path. A missing tool is a `FAIL`
   with its install command. The block never installs software; that needs
   approval per package. `mktemp` availability on Windows Git Bash is `NOT
   VERIFIED` until run there.
2. **Repository.** The root comes from `git rev-parse --show-toplevel`. No path is
   hardcoded. The canonical files must exist.
3. **State root.** `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}` gets its
   directories and the ledger header, created only when missing.
4. **Projections.** One awk parse feeds three emitters. For each canonical
   `agents/<id>.md` carrying `schema: ai-engineering.subagent.v1`, the Codex
   emitter writes `<id>.toml`, the OpenCode emitter writes native Markdown with
   `mode: subagent` and deny-first permissions, and the Claude emitter writes
   native frontmatter. On OpenCode only `Plan`, `Build`, `orchestrator`, `coder`
   and `external-auditor` are agents; the other nine custom definitions are
   subagents (six domains, `explore`, `writer-pr` and `reviewer-pr`) visible
   through the client's native subagent surface, and a publish-time allowlist
   enforces that split. Claude ignores `mode`, discovers every definition as a
   subagent, has `Plan` but no `Build`, and `claude --agent <id>` can run any
   definition as the main session agent, so the five-agent restriction there is
   `NOT VERIFIED`. The canonical delegation mode (including read-only) still
   wins from the canonical file. Legacy agents without the schema are passed
   through to both Markdown clients; the OpenCode copy drops the semantic model
   hint (OpenCode binds a provider-qualified id) and the Claude copy of
   `external-auditor` denies the writing and dispatch tools (Claude does not
   read the OpenCode permission block). All files are staged in a private temp directory under
   `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/projections/`; a catalog
   gate checks the exact id set and count before anything is published. The
   staged catalog is then moved to a versioned directory and the stable
   `projections/<client>/agents` symlink is swapped with `rename(2)` (`mv -h` on
   macOS, `mv -T` on Linux). A client therefore sees either the previous complete
   catalog or the next complete one, never a partial list. A real directory found
   at a stable projection path is moved aside, kept, and reported. Structural gates run
   per file and the executing self-test covers rejection, capability mapping,
   catalog completeness and idempotency. No projection is written into the
   repository.
5. **Global links.** The eleven destinations above. Six `link_one` calls create a
   free destination, accept one that already points at the repository, and repair
   a broken link; anything else at the destination is a `FAIL` and is kept. One
   `link_skills` call builds the Skill directory as "Skill directory" describes,
   with one `link_one` call for each Skill. Four
   `relink_projection` calls point the agent destinations at the stable
   projection symlinks and repair a broken link. A destination whose projection
   does not exist is a `FAIL` and is not changed. The two OpenCode destinations and
   the Claude Code destination also repoint a link to the canonical `agents/`
   directory; the Codex destination does not. Anything else is a `FAIL` and is
   kept.
6. **Record.** The record is invalidated at the start of every run and written
   back only when every check passes, with the root and the Skill fingerprint. While a check fails, no record exists, so
   the next session runs the block again until the failure is fixed.
7. **Result.** Every check prints `PASS`, `FAIL`, or `NOTE`. A failure never closes
   a terminal, because the block runs in a subshell.

## Safety

- The writes are the state root, the ledger header when missing, the staged and
  versioned projection catalogs under `projections/<client>/`, their stable
  symlinks, the self-test temp directory, the ready record and the superseded
  records of the same repository, the authorized links, the Skill directory and
  its per-Skill links, and the missing parent directories of those links. The
  only change in the repository is the move of an untracked `synced` folder out
  of `skills/`, in the run that replaces the old whole-directory Skill link. A
  catalog is fully staged and gated before its symlink is swapped; superseded
  versioned directories are pruned only after a successful swap. A real directory
  found at a stable projection path is moved to `.agents.migrated.*` in the same
  projection folder and is not pruned. The self-test temp directory is removed on
  exit, including on failure.
- The block does not edit any shell profile, does not set environment variables,
  and does not change git configuration.
- A rerun leaves the client links and the ledger as they are. It publishes a new
  catalog version for each client, removes the superseded one, repoints the stable
  projection symlink, and writes the ready record again.
- Existing configuration, links, and Skills are not overwritten. The changes to an
  existing link are the repair of a broken one, the `agents` repoint that the
  authorized paths state, the replacement of the old whole-directory Skill link,
  and the removal of a per-Skill link to a Skill that no longer exists. A real
  directory at the Skill destination receives the per-Skill links, and its other
  entries are kept.

## Platform notes

- **Windows:** symbolic links need Developer Mode or an elevated shell. Without
  them the block reports a `FAIL` and writes no record, so the first session
  keeps reporting it until Developer Mode is enabled. The client can instead be
  pointed at the repository path, but no rule depends on that workaround.
- **Windows line endings:** with `core.autocrlf=true`, the extracted block can keep a
  carriage return at the end of each line. Before cloning on Windows, run once
  `git config --global core.autocrlf input`. The block does not run this command,
  because it changes global git configuration.

## Status bar (per client, best effort)

The activity indicator is a status bar, not a prose line in agent output. The
orchestrator writes runtime state to
`${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/activity/<repo-slug>.json`,
where `<repo-slug>` is `basename` of `git rev-parse --show-toplevel`, resolved at
runtime, and the state root comes from the environment or `$HOME`. No path is
hardcoded and no file is written inside the repository.

Each client reads that file only if it exposes a configurable status bar:

- **Claude Code:** a `statusLine` entry of `type: "command"` in the user settings
  file runs a POSIX command that reads the active field and prints it. The key is
  added without changing any existing key. The command degrades to no output when
  the file is absent, so a fresh machine shows nothing until work starts.
- **OpenCode, Codex, other clients:** no configurable bar that reads an arbitrary
  file was confirmed from their current configuration, so the bar is `NOT VERIFIED`
  there. The system does not depend on it; activity is still represented in the
  client's own task surface during a session.

The command used for the Claude Code `statusLine` (POSIX `sh`, `grep`, `cut`, no
`jq` or `python3`), with `<repo-slug>` resolved at runtime:

```sh
f="${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/activity/$(basename "$(git rev-parse --show-toplevel 2>/dev/null)").json"; test -f "$f" && grep -o '"status":"[^"]*"' "$f" | cut -d'"' -f4
```

The status-bar design and its per-client coverage are recorded in
`docs/decisions/0002-agent-teams.md`.

## Relative references

`AGENTS.md` cites its workflows relative to the repository. From another project,
an agent resolves them from the root that the global link points to:
`readlink` on the first link of the authorized-paths table gives the path of `AGENTS.md` in the
repository, and its directory is the root.

## Limits

- **macOS:** a prior revision of this block, before the eight-agent domain
  catalog, ran natively in a sandbox HOME twice and against the real HOME with
  `EXIT=0` and no `FAIL`: 15 canonical projections plus 4 legacy pass-throughs
  per Markdown client, 15 byte-identical Codex TOMLs, one versioned catalog per
  client after rerun, all 19 custom ids visible in `/api/agent`, with exactly
  `orchestrator` and `external-auditor` as custom agents and the other 17 as
  subagents, and the `.v2` record check reporting `ready`. That result is
  historical: it does not cover the current revision. The revision of
  2026-11-27 was run in a sandbox HOME with `EXIT=0` and no `FAIL`: 9 canonical
  projections plus 3 legacy pass-throughs per Markdown client, 9 Codex TOMLs,
  12 definitions (3 custom agents and 9 subagents), and the self-test covering
  the client-aware pass-through. That result is historical too. The current
  block is exercised in a temporary HOME and state root by V3.29 in
  `workflows/system-validation.md`, under `sh`, `bash`, zsh, and `eval` inside
  zsh on macOS.
- **zsh:** the block of the base revision `abb7d9c` failed under zsh, because its
  self-test relies on the word splitting zsh does not perform, and left the
  `agents` links broken. The block now switches its subshell to sh emulation, and
  V3.29 detects the removal of that line.
- **Claude Code discovery:** observed in session
  `581dfcca-1ecd-421f-8911-9b9cdf41522e` on 2026-11-30, with the links already
  present: the session listed the 16 command names of that moment, the 34 Skill names, and the
  12 agent definitions of this repository, and its first tool call ran the
  one-line check of `AGENTS.md`, which printed `ready`. The `commands` link of
  that machine dates from 2026-11-27, so the observation shows that Claude Code
  reads that destination, not that the current block created it.
- **OpenCode discovery:** observed on 2026-11-30 with `opencode` v2.3.2. A private
  `opencode serve`, in an isolated HOME that the current block prepared, answered
  `opencode api get /api/command`, `/api/skill`, and `/api/agent` from an empty
  folder with the 16 command names of that moment, the 34 Skill names, and the 12 agent
  definitions of this repository; a project-level command and Skill were the
  positive control. It is an observation, not a versioned test, and it does not
  show which of the two OpenCode `agents` destinations was read.
- The checkpoint command is named `save-checkpoint`: Claude Code lists
  `checkpoint` as an alias of its built-in `/rewind` command (Claude Code commands
  reference, consulted 2026-11-30).
- One behavior of the base revision stays open: a regular file found at a stable
  projection path is replaced. A checkout without a Skill is now a `FAIL`.
- **Skill directory:** Claude Code and OpenCode discovery through per-Skill links
  is `NOT VERIFIED` until each client is opened with them. A per-Skill link left
  at an old repository path after the repository moved is foreign to the current
  root and is not removed. If the Claude app recreates `synced/` in the Skill
  directory before the block runs, an old `synced` folder stays in `skills/` of the
  repository, untracked and not ignored, and the block reports it; it must not be
  added to git. A move across volumes is not atomic.
- A user entry in the Skill directory with the name of a repository Skill is kept,
  and `link_one` reports it as a `FAIL`, so no record is written and the block
  runs again at every session until the user renames or removes it.
- A session that starts outside this repository does not run the first-run check.
  On a new machine the first session has to start inside the repository.
- **Linux:** the earlier Alpine container run covered the previous block. The
  current block is `NOT VERIFIED` on Linux and other distributions.
- **Windows:** simulated with command shims. A real run in Git Bash is `NOT
  VERIFIED`.
- Whether a client follows `AGENTS.md` and runs the first-run check on its own is
  `NOT VERIFIED` for OpenCode and Codex; the Claude Code observation above covers
  the `ready` path. The path where the record is missing and a client's agent then
  runs the block is `NOT VERIFIED` in every client. The check is an instruction
  that the agent executes; it is not enforced by the client.
- The first session may need the shell permission of the client to run the block.
- The record shows the block ran. It does not prove discovery; `/system-check`
  inside each client does.

## Related

- `references/portability.md` — the portability contract this workflow serves.
- `workflows/system-validation.md` — the structural check of the repository.
- `commands/system-check.md` — the discovery check run after bootstrap.
- `references/system-workflow-regression-matrix.md` — R-193 covers this block and
  R-212 its link set.

The first-run rule is First Run on This Machine in AGENTS.md (M-120).
