# Output Compliance Workflow

## Purpose

Mechanically verify that generated code complies with the structural rules of
`skills/implementation-recipes/SKILL.md` and `skills/architecture-advisor/SKILL.md`.

This workflow exists because prose rules do not prevent violations. It runs
deterministic checks over the change set and returns `PASS` / `FAIL` with
`file:line` evidence. It is read-only and never modifies code.

## Scope

- The change set under validation: staged, unstaged, and untracked source
  files of the target project.
- Files added, modified, or created by the current task.
- Excludes generated output (`*.generated.*`, `generated/`, `dist/`,
  `build/`, `coverage/`, `node_modules/`, lockfiles, minified assets).

## Canonical Rules Checked

### FUNC-001 — Prefer arrow functions (TypeScript/JavaScript)

Code the change set **creates** must not declare a function with the
`function` keyword when an arrow function is equivalent. `function` is
allowed only with a legitimate reason: generators (`function*`), recursion
that needs self-reference by name, a required `this` binding that arrow syntax
cannot provide, use of `arguments`, or use of `new.target`.

**Scope.** The check applies to the functions the change set creates. A
declaration that already exists in the base revision is **pre-existing**: it
is a finding recorded with its file and line, never a `FAIL`, and never a
reason to convert it inside this task. A wholesale reformat that makes
pre-existing lines appear as additions does not change that — the base
revision decides.

**Detection** — every `function` keyword in the changed `.ts`, `.tsx`, `.js`, `.jsx`, `.mts`, `.cts`, `.mjs`, and `.cjs` files, expressions and
generators included (`function*`, `function (`, `function name`), read from
the working tree, with comment lines skipped:

```sh
# $1 = base revision; each finding is then checked against $1 with ORIGIN-001.
# Time bound for a git process: perl alarm, GIT_TIMEOUT_SECONDS (default 60 s). V3.05 asserts the bound with a
# dependency that never resolves: the call ends in a terminal state and the dependency's completion marker is absent.
bounded() {
  perl -e 'alarm shift; exec @ARGV or die "exec: $!"' "${GIT_TIMEOUT_SECONDS:-60}" "$@"
}

func001_scan() {
  base="$1"
  # Learning-cycle audit: a base that does not resolve is NOT VERIFIED (A-7 FUNC-001), never an empty pass.
  bounded git rev-parse --verify -q "$base^{commit}" >/dev/null 2>&1 ||
    { echo "NOT VERIFIED FUNC-001: base $base does not resolve; pass the base revision of the change (M-132)"; return 0; }
  # Tracked and untracked files are both in the change set: a new file is untracked until it is staged.
  { bounded git diff --name-only --diff-filter=ACM "$base" -- \
        '*.ts' '*.tsx' '*.js' '*.jsx' '*.mts' '*.cts' '*.mjs' '*.cjs';
    bounded git ls-files --others --exclude-standard -- \
        '*.ts' '*.tsx' '*.js' '*.jsx' '*.mts' '*.cts' '*.mjs' '*.cjs'; } |
  sort -u |
  while IFS= read -r f; do
    [ -f "$f" ] || continue
    awk -v file="$f" '
      # String and template literals are removed before matching, so the word "function" inside a message is
      # not a keyword. The keyword is searched in the code part of a line only, and the reason is read from a
      # comment on the same line or on one of the two lines above (learning-cycle audit, FUNC-001).
      function bare(x) { gsub(/"[^"]*"|\047[^\047]*\047|`[^`]*`/, "", x); return x }
      {
        line = bare($0); cmt = ""
        if (match(line, /\/\/.*$/)) { cmt = substr(line, RSTART + 2); line = substr(line, 1, RSTART - 1) }
        while (match(line, /\/\*[^*]*\*\//)) {
          cmt = cmt " " substr(line, RSTART + 2, RLENGTH - 4)
          line = substr(line, 1, RSTART - 1) substr(line, RSTART + RLENGTH)
        }
        if (line ~ /^[[:space:]]*(\/\/|\/\*|\*)/ || line ~ /^[[:space:]]*$/) {
          if (line ~ /^[[:space:]]*$/ && cmt == "") { c2 = c1; c1 = ""; next }
          c2 = c1; c1 = cmt; next
        }
        if (line ~ /(^|[^A-Za-z0-9_$.])function(\*[[:space:]]*[A-Za-z_$]*[[:space:]]*\(|[[:space:]]*\(|[[:space:]]+[A-Za-z_$])/) {
          reasonRE = "(generator|generador|recursion|recursive|binds this|this binding|uses arguments|arguments object|new\\.target)"
          reason = (cmt ~ reasonRE) || (c1 ~ reasonRE) || (c2 ~ reasonRE)
          if (!reason)
            printf "FAIL FUNC-001: %s:%d: function keyword with no comment stating its allowed reason (generator, recursion, this, arguments, new.target); ORIGIN-001 decides pre-existing\n", file, NR
        }
        c2 = c1; c1 = cmt
      }' "$f"
  done
}
```

The reason comment may sit on the same line or within the two lines above
the keyword (the IIFE generator of the external audit A-7 had none, so the
previous pattern, which did not match `function*` and `function (`, missed
it). Each added declaration is then reviewed: if an equivalent declaration
exists in `$BASE`, it is pre-existing and becomes a finding; otherwise it is
reviewed for the allowed reasons. A new declaration or expression without a
legitimate reason is `FAIL` (P3). A declaration with a legitimate reason is
`PASS` with the reason recorded.

### TYPE-001 — No file mixes type declarations and runtime behavior

A source file declares either **type declarations** or **runtime behavior**,
never both. Types live in a dedicated contract file
(`types.ts`, `contracts.ts`, `schemas.ts`, or the ecosystem equivalent).
Type-only re-export barrels and `import type` statements are not runtime
behavior.

**Type declaration patterns per ecosystem:**

| Ecosystem | Pattern |
|---|---|
| TypeScript/JavaScript | `interface`, `type`, `enum`, `declare` |
| Python | `class` deriving from `Protocol`, `TypedDict`, `BaseModel`, `dataclass` |
| Java/Kotlin | `interface`, `record`, `enum`, `data class` |
| Go | `type ... interface`, `type ... struct` |
| Rust | `trait`, `enum` |
| C#/.NET | `interface`, `record`, `struct` |
| PHP | `interface`, `enum` |
| Ruby | Sorbet `sig` blocks, RBS declarations |

**Runtime behavior patterns per ecosystem:**

| Ecosystem | Pattern |
|---|---|
| TypeScript/JavaScript | `function`, `=>`, `class` with a body, `const`/`let` with a value |
| Python | `def`, `class` with behavior |
| Java/Kotlin | method declarations, class bodies with behavior |
| Go | `func` |
| Rust | `fn` |
| C#/.NET | methods |
| PHP | functions, class bodies with behavior |
| Ruby | `def` |

**Contract file contents.** A contract file may contain:

- type declarations: `interface`, `type`, `enum`, `declare`;
- schema declarations that pair with an inferred type: `z.object(...)`,
  `Joi.object(...)`, `yup.object(...)` and their `infer` counterparts;
- literal-union constants: `export const X = [...] as const` when the constant
  backs a type.

A contract file must not contain:

- `function` declarations;
- `class` declarations with a body, including `class X extends Error`;
- runtime constants that are catalogs or configuration rather than contracts
  (i18n catalogs, configuration maps, lookup tables);
- service or transport logic.

**Detection (TypeScript/JavaScript):**

When run standalone, the blocks of this section scan the whole tree (`.`).
A caller that runs one block for a known change set may narrow it with
`changed_paths`, a space-separated list of paths. The blocks run under `sh` or
`bash`: zsh does not split an unquoted list, so the sweep refuses zsh. The
change-set narrowing of a full sweep is done by `project_safety_sweep`, which
takes the change-set file as its argument.

```sh
type001_scan() {
  for p in ${changed_paths:-.}; do
    # A path that cannot be read is NOT VERIFIED, never a silent pass.
    [ -r "$p" ] || { echo "NOT VERIFIED TYPE-001: $p is missing or unreadable"; continue; }
    # Files that declare types. A grep error (exit 2) is not a clean scan.
    # Anchor the declaration at the start of the line (after optional whitespace).
    # A leading `(^|[[:space:]])` alternation also matches after `//` or `*`, so a
    # comment containing `type <Identifier>` wrongly selects a runtime file.
    candidates="$(grep -rlE '^[[:space:]]*(export[[:space:]]+)?(declare[[:space:]]+)?(interface|type|enum)[[:space:]]+[A-Za-z_$]' \
      "$p" --include='*.ts' --include='*.tsx' \
      --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build 2>/dev/null)"
    [ $? -eq 2 ] && { echo "NOT VERIFIED TYPE-001: $p could not be scanned"; continue; }
    printf '%s\n' "$candidates" | sed '/^$/d' |
    while IFS= read -r candidate; do
      # For each candidate file, check whether it also contains runtime behavior.
      # Comment lines (JSDoc, line and block comments) are not code and are skipped.
      # A match is a FAIL (P2), so the verdict line starts with FAIL.
      grep -nE '(^|[[:space:]])(export[[:space:]]+)?(default[[:space:]]+)?(async[[:space:]]+)?function[[:space:]]+[A-Za-z_$]|(^|[[:space:]])(export[[:space:]]+)?(const|let|var)[[:space:]]+[A-Za-z_$][A-Za-z0-9_$]*[[:space:]]*(:[^=]*)?=|(^|[[:space:]])(export[[:space:]]+)?(abstract[[:space:]]+)?class[[:space:]]+[A-Za-z_$]' \
        "$candidate" |
        grep -vE '^[0-9]+:[[:space:]]*(\*|//|/\*)' |
        grep -vE 'as[[:space:]]+const|z\.(object|string|number|boolean|array|enum|union|discriminatedUnion|literal|record)\(|Joi\.object|yup\.object' |
        sed "s#^#FAIL TYPE-001: $candidate:#"
    done
  done
}
report="$(type001_scan)"
[ -n "$report" ] && printf '%s\n' "$report"
# The exit status carries the verdict too: a FAIL or NOT VERIFIED line exits 1,
# so a gate that reads the status never passes an unreadable or violating input.
if printf '%s\n' "$report" | grep -qE '^(FAIL|NOT VERIFIED) '; then exit 1; fi
exit 0
```

The runtime pattern matches top-level declarations, not callbacks nested
inside a function body. The second filter removes schema declarations and
literal-union constants, which are allowed in a contract file. A file that
still matches is `FAIL` (P2): the offending declarations must be extracted to
the file that owns them, and the types must live in a dedicated contract file
in the owning layer's folder.

### TYPE-002 — One contract file per consumer group

A contract file may contain several type declarations **only** when all of
them are consumed by the same component, service, or logical unit. Types
with different consumers are separated by ownership, following the layer or
module that owns each contract.

**Detection.** The function reads one contract file and lists, for each type it
declares, the production files that import it. The consumer of a type is a source
file under `src/` that imports the name, excluding the contract file itself, the
barrels (`index.*`), and the test and specification files (a test consumes its
unit, it is not a second consumer of the contract). Types with identical consumer
sets may share the file. A type whose consumer set differs from the first type's
set is a `FAIL` at the line of its declaration. A type with no consumer is not
compared; it is covered by `TYPE-001` when it lives with runtime behavior.

```sh
# $1 = project root; $2 = contract file, relative to the root.
consumer_group_check() {
  root="$1"; f="$2"
  [ -d "$root/src" ] || { echo "NOT VERIFIED TYPE-002: $f: there is no src/ folder, so the consumers were not searched"; return 0; }
  work="$(mktemp -d)" || return 1
  awk '/^export (declare )?(interface|type|enum) [A-Za-z_$]/ {
    n = $0; sub(/^export (declare )?(interface|type|enum) /, "", n); sub(/[^A-Za-z0-9_$].*$/, "", n)
    print NR "\t" n }' "$root/$f" |
  while IFS="$(printf '\t')" read -r line name; do
    consumers="$(grep -rlE "import[^;]*[^A-Za-z0-9_\$]${name}[^A-Za-z0-9_\$]" "$root/src" \
      --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' 2>/dev/null |
      grep -vE "/index\.|\.(test|spec)\.|/$(basename "$f")\$" | sort | tr '\n' ' ')"
    [ -n "$consumers" ] || continue
    printf '%s\t%s\t%s\n' "$line" "$name" "$consumers"
  done > "$work/types.tsv"
  awk -F '\t' -v file="$f" '
    NR == 1 { first = $3 }
    $3 != first { print "FAIL TYPE-002: " file ":" $1 ": " $2 " is consumed by a different set of files than the first type of this file (TYPE-002)" }
  ' "$work/types.tsv"
  rm -rf "$work"
}
```

The `FAIL` line names each type whose consumer set differs from the first type of the
file. A file whose types share one consumer set passes, and a file with no consumed
type prints nothing. The check runs over the contract files named by `TYPE-001`; its
consumer list is taken from the source tree of the project, so a project without a
`src/` folder is `NOT VERIFIED` for this rule, not a pass.

### TYPE-003 — No pass-through re-export of a consumed contract

A module that consumes a contract does not re-export it. The owning file is
the single public path of the contract. A second path — a component that
re-exports the props type it imports from `./types`, a service that
re-exports the contracts it imports from `./contracts` — is ambiguity, not
convenience, and it is removed.

A barrel that aggregates several modules (`index.ts` re-exporting from more
than one source) is a public API surface and is exempt.

**Detection per ecosystem:**

| Ecosystem | Pass-through form | Pattern |
|---|---|---|
| TypeScript / JavaScript | `export … from "./x"` | `^export (type )?\{[^}]+\} from "\./` |
| Go | type alias | `^type [A-Za-z_][A-Za-z0-9_]* = [A-Za-z_][A-Za-z0-9_]*\.[A-Za-z_]` |
| Rust | `pub use` of a sibling | `^pub use (super\|crate\|self)::` |
| Python | sibling import forwarded through `__all__` | `^from \.[A-Za-z0-9_.]+ import` together with `__all__` containing the name |
| Ruby | constant alias of an imported constant | `^[A-Z][A-Za-z0-9_]* = [A-Z][A-Za-z0-9_:]*` |
| Kotlin | `typealias` | `^typealias [A-Za-z_][A-Za-z0-9_]* = ` |
| PHP | `class_alias()` | `class_alias\(\s*['"]` |
| C# / .NET | `TypeForwardedTo` | `\[assembly:\s*TypeForwardedTo` |
| Java | none — the language has no forwarding mechanism | Not applicable |

**Detection (TypeScript/JavaScript):**

```sh
# Re-export candidates: any module specifier, relative or aliased
grep -rnE "^export (type )?\{[^}]+\} from \"[^\"]+\"" ${changed_paths:-.} \
  --include='*.ts' --include='*.tsx' \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build

# Local re-export of a name imported in the same file (no `from` clause)
grep -rnE "^export (type )?\{[^}]+\};?[[:space:]]*$" ${changed_paths:-.} \
  --include='*.ts' --include='*.tsx' \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build |
while IFS=: read -r file line rest; do
  names="$(printf '%s' "$rest" |
    sed -E 's/^export (type )?\{//; s/\};?[[:space:]]*$//' |
    tr ',' '\n' | sed 's/^ *//; s/ *$//')"
  printf '%s\n' "$names" | while read -r name; do
    [ -n "$name" ] || continue
    grep -qE "^import[[:space:]].*\b$name\b" "$file" &&
      echo "  FAIL $file:$line — TYPE-003 — local pass-through of $name"
  done
done
```

This is a **candidate generator**, not a verdict. For each match, classify
it:

- The module **also imports** from the same source, or imports the name and
  then re-exports it locally → pass-through.
- The source is a **contract file** (`types`, `contracts`, `schemas`,
  `interfaces`) → pass-through.
- The file re-exports from **two or more** distinct sources → it is an
  aggregating barrel, which is exempt. A local re-export of an imported name
  is not a barrel: it adds no new module path, it only forwards.

The module specifier may be relative (`./types`) or aliased
(`@/contracts/types`); both are covered.

**Detection (other ecosystems):**

```sh
# Go: type alias
grep -rnE "^type [A-Za-z_][A-Za-z0-9_]* = [A-Za-z_][A-Za-z0-9_]*\.[A-Za-z_]" \
  ${changed_paths:-.} --include='*.go'

# Rust: pub use forwarding a sibling module
grep -rnE "^pub use (super|crate|self)::" ${changed_paths:-.} --include='*.rs'

# Python: sibling import forwarded through __all__
grep -rnE "^from \.[A-Za-z0-9_.]+ import" ${changed_paths:-.} --include='*.py'

# Kotlin: type alias
grep -rnE "^typealias [A-Za-z_][A-Za-z0-9_]* = " ${changed_paths:-.} --include='*.kt'

# PHP: class alias
grep -rnE "class_alias\(\s*['\"]" ${changed_paths:-.} --include='*.php'

# C#/.NET: assembly type forwarding
grep -rnE "\[assembly:\s*TypeForwardedTo" ${changed_paths:-.} --include='*.cs'

# Ruby: constant alias
grep -rnE "^[A-Z][A-Za-z0-9_]* = [A-Z][A-Za-z0-9_:]*" ${changed_paths:-.} --include='*.rb'
```

For Python, Ruby, and Kotlin, confirm the forwarded name is only
re-exposed and not part of that module's own API surface. A forwarding
mechanism used with a documented purpose — an assembly migration in C#/.NET,
a conditional class alias in PHP — is not a pass-through.

### TYPE-004 — A contract name is declared in one file only

A contract has one owning declaration. The same contract name declared in
more than one file of the project is the duplicated contract that
`skills/engineering-review/SKILL.md` and `references/audit-pass-criteria.md`
(Dimension 3) report: two copies drift apart and make the owner ambiguous. It
is the declaration counterpart of `TYPE-003`, which covers re-exports.

The detection covers TypeScript and JavaScript declarations: `interface`,
`type`, and `enum` (exported), and JSDoc `@typedef` in `.js`, `.mjs`, and `.cjs`
files, where contracts are declared without TypeScript syntax. Declarations in
the same file are not counted, because they are one declaration.

**Detection** (a candidate generator over the files of the change set and the
source tree, excluding dependencies and build output):

```sh
duplicate_contract_check() {
  for f in "$@"; do
    awk -v file="$f" '
      /^export (declare )?(interface|type|enum) [A-Za-z_$]/ {
        name = $0
        sub(/^export (declare )?(interface|type|enum) /, "", name)
        sub(/[^A-Za-z0-9_$].*$/, "", name)
        print name "\t" file "\t" NR
      }
      /@typedef/ {
        name = $0
        sub(/.*@typedef[[:space:]]+(\{[^}]*\}[[:space:]]+)?/, "", name)
        sub(/[^A-Za-z0-9_$].*$/, "", name)
        if (name != "") print name "\t" file "\t" NR
      }' "$f"
  done | awk -F '\t' '
    {
      name[NR] = $1; file[NR] = $2; line[NR] = $3
      key = $1 SUBSEP $2
      if (!(key in seen)) { seen[key] = 1; files[$1]++ }
    }
    END {
      for (i = 1; i <= NR; i++)
        if (files[name[i]] > 1)
          printf "FAIL TYPE-004: %s:%s: %s is also declared in another file\n", file[i], line[i], name[i]
    }'
}
```

Run it over the source files of the project, for example:
`duplicate_contract_check $(find src -type f \( -name '*.ts' -o -name '*.tsx' -o -name '*.js' -o -name '*.mjs' -o -name '*.cjs' \) -not -path '*/node_modules/*')`.

**Classification.** Every `FAIL` line is a candidate, and each one is
classified before it is reported:

- The declarations are copies of one contract: `FAIL` (P2). Keep the declaration
  in the owning file, import it from there in every consumer, and remove the
  copy. The owning file is the one in the layer or module that owns the contract.
- A JSDoc alias `@typedef {import("...").Name} Name` in a consumer is a second
  path to the owner's contract, not a new contract. It is `FAIL` and is removed:
  the consumer writes `import("...").Name` inline, without the alias, so the
  owning file stays the only declaration.
- The same name names two different contracts with different consumers (for
  example two `Props` types of unrelated components): not a defect. Record the
  reason in the report, so the exception is visible and not silently ignored.

A check that reports no candidate is `PASS` for `TYPE-004`. Never report `PASS`
for a project whose files were not listed.

### STRUCT-001 — One folder per unit inside its responsibility folder

A responsibility folder never holds a flat pile of implementation files and
tests mixed together. A unit that owns an implementation and a test gets its
own folder inside `components/`, `hooks/`, or `services/`, with the test next
to the implementation. The check looks at the responsibility level only
(depth 3 under `features/`); a test inside a unit folder (depth 4) is the
expected layout and is not flagged.

```sh
# Implementation and test as siblings directly inside a responsibility folder
# depth 3 under features/ = features/<feature>/<responsibility>/<file>
for root in $(find . -type d -iname features -not -path '*/node_modules/*' 2>/dev/null); do
  find "$root" -mindepth 3 -maxdepth 3 -type f \
    \( -name '*.test.ts' -o -name '*.test.tsx' -o -name '*.test.js' \
       -o -name '*.test.jsx' -o -name '*.spec.ts' \) |
  while read -r test; do
    dir="$(dirname "$test")"
    base="$(basename "$test")"
    unit="${base%%.test*}"
    unit="${unit%%.spec*}"
    for ext in ts tsx js jsx; do
      impl="$dir/$unit.$ext"
      if [ -f "$impl" ]; then
        echo "FAIL $test:1 sits next to $impl: the unit needs its own folder"
      fi
    done
  done
done
```

### STRUCT-002 — No imports that reach past a feature's public API

A feature may import from `app/` and from `shared/`. It must never import
the internals of another feature. Cross-feature interaction goes through the
other feature's public API, or through the global state in `app/`.

```sh
# An import that reaches into another feature's internals
grep -rnE "from ['\"][^'\"]*features/[^'\"/]+/" src/ \
  --include='*.ts' --include='*.tsx' 2>/dev/null |
  grep -vE "features/[^/]+/?['\"]" |
  sed 's/^/  /'
```

An import of `features/<other>/` is the public API and is allowed. An import
of `features/<other>/<internals>` is a `FAIL`.

### STRUCT-003 — Every feature exposes a public API

In a feature-driven architecture the feature exposes one public entry point.
The form is the ecosystem's: `index.ts` for TypeScript and JavaScript,
`__init__.py` for Python, `mod.rs` for Rust, `package-info.java` for Java, a
`*Module.cs`/`*Module.php` for C#/.NET and PHP, and the feature's own module
file for Ruby. Test mirrors (`src/test/`, `tests/`, `spec/`) are not feature
roots and are skipped.

```sh
for root in $(find . -type d -iname features -not -path '*/node_modules/*' 2>/dev/null); do
  case "$root" in
    */src/test/*|*/tests/*|*/spec/*) continue ;;
  esac
  for feature in $(find "$root" -mindepth 1 -maxdepth 1 -type d 2>/dev/null); do
    name="$(basename "$feature")"
    found=0
    for api in index.ts index.tsx index.js index.jsx index.vue index.svelte \
               __init__.py mod.rs package-info.java doc.go "$name.rb"; do
      if [ -f "$feature/$api" ]; then found=1; break; fi
    done
    for module in "$feature"/*Module.cs "$feature"/*Module.php; do
      if [ -f "$module" ]; then found=1; break; fi
    done
    if [ "$found" -ne 1 ]; then
      echo "FAIL $feature:1 has no public API for its ecosystem"
    fi
  done
done
```

### STRUCT-004 — The created tree matches the chosen architecture

The folders that exist must be the folders that were decided. Compare the
top-level folders of the project against the tree of the agreed style, in
`references/folder-architectures.md`, translated to the detected ecosystem.

```sh
# The folder structure is a decision of its own, asked with the architectural
# style and recorded before any file is created (folder-architectures.md,
# "The folder structure is a decision"; R-63). Never hardcode one style: a
# legitimately chosen layered, hexagonal, DDD, modular or event-driven tree
# must not be reported as missing the feature-driven example. The expected
# folders come ONLY from an explicit agreed-tree declaration: either the
# STRUCT004_EXPECTED_FOLDERS startup-decision variable, or a structured
# "Agreed tree:" line in a recorded decision. Free prose in an ADR is never
# mined for src/... tokens: a decision record names rejected alternatives next
# to the agreed tree, and treating every token as expected produced false
# FAILs on a legitimate tree (V3.23). When no declaration is available the
# check reports NOT VERIFIED instead of failing a tree it cannot compare.
# A documentation-only repository has no application manifest and is out of
# scope: the check reports it as not applicable instead of as a missing tree.
# The manifest list is the one of the unit definition in
# workflows/session-resilience.md ("Concern measurement"); keep the two equal.
# The check runs under POSIX sh and zsh: word splitting is never used to build
# a folder path, so the loop is safe under either shell.
has_manifest() {
  for m in package.json pyproject.toml setup.py setup.cfg go.mod Cargo.toml \
    pom.xml build.gradle build.gradle.kts settings.gradle.kts composer.json \
    Gemfile pubspec.yaml Package.swift angular.json; do
    [ -f "$m" ] && return 0
  done
  ls ./*.csproj >/dev/null 2>&1
}
struct004_expected_folders() {
  # Explicit declaration from the startup decision set takes precedence.
  if [ -n "${STRUCT004_EXPECTED_FOLDERS:-}" ]; then
    printf '%s\n' "$STRUCT004_EXPECTED_FOLDERS" | tr ' ,' '\n\n' | sed '/^$/d' | sort -u
    return
  fi
  # Otherwise read only the structured "Agreed tree:" declaration line from a
  # decision record. Never grep arbitrary src/... prose: rejected alternatives
  # would be reported as missing (V3.23).
  for d in docs/decisions/*.md; do
    [ -f "$d" ] || continue
    grep -h '^[[:space:]]*Agreed tree:' "$d" 2>/dev/null
  done | sed 's/^[[:space:]]*Agreed tree:[[:space:]]*//' |
    tr ' ,' '\n\n' | sed 's#^src/##' | sed '/^$/d' | sort -u
}
if has_manifest; then
  expected="$(struct004_expected_folders)"
  if [ -z "$expected" ]; then
    echo "NOT VERIFIED STRUCT-004: no agreed tree declared and no decision record declares an 'Agreed tree:' line; cannot compare"
  else
    printf '%s\n' "$expected" | while IFS= read -r folder; do
      [ -n "$folder" ] || continue
      [ -d "src/$folder" ] ||
        printf 'FAIL src/%s is missing: it belongs to the agreed tree\n' "$folder"
    done
  fi
else
  echo "NOT APPLICABLE STRUCT-004: no application manifest (documentation-only scope)"
fi
```

A missing top-level folder of the agreed tree is a `FAIL` (P2). The check
does not judge whether the tree is a good one; it verifies that the folders
the decision declared are present. Extra folders are not a `FAIL`: a legitimate
tree may add folders the declaration does not enumerate.

### STRUCT-005 — A monorepo requires a recorded concrete benefit

A monorepo is justified by a concrete benefit: shared code or types,
atomic changes across projects, common tooling, or consistent validation.
One team and a shared release train are not that benefit.

When the repository is a monorepo, the decision that created it must name
the benefit. A repository with several packages and no such record is a
`FAIL` (P2): the topology was adopted by default.

```sh
# A monorepo with more than one package and no recorded benefit.
# A negated benefit ("no shared code", "not sharing types") is not a benefit:
# strip negated benefit phrases per line before testing for a recorded one.
packages=$(find . -maxdepth 3 -name package.json -not -path "*/node_modules/*" | wc -l)
if [ "$packages" -gt 1 ]; then
  benefit=$(find . -name '*.md' -not -path "*/node_modules/*" -type f -exec cat {} + 2>/dev/null \
    | tr '[:upper:]' '[:lower:]' \
    | sed -E 's/(^|[^[:alpha:]])(no|not|without|never|neither)[[:space:]]+(shar(e|es|ed|ing)|atomic(ally)?|common tooling|consistent validation|single commit)([[:space:]]+[^[:space:];,.]+){0,3}//g' \
    | grep -oiE 'shar(e|es|ed|ing)[^.]*(code|type|librar)|atomic|atomically|common tooling|consistent validation|single commit')
  [ -n "$benefit" ] || echo "FAIL monorepo without a recorded concrete benefit"
fi
```

### STRUCT-006 — The feature root holds only responsibility folders and its public API

A feature is not a folder for "the feature's files"; it is the boundary that
contains the folders. A source file directly inside `features/<feature>/` is
a `FAIL` (P2): it belongs to `components/`, `hooks/`, `services/`, `types/`,
`context/`, or the ecosystem equivalent. The public API of the feature is the
only allowed file at the root, plus the ecosystem's package or module
marker (`__init__.py`, `mod.rs`, `package-info.java`, `doc.go`, a
`*Module.cs`/`*Module.php`, or the feature's own Ruby module file).

```sh
# Files directly inside a feature folder, excluding the public API and markers
for root in $(find . -type d -iname features -not -path '*/node_modules/*' 2>/dev/null); do
  case "$root" in
    */src/test/*|*/tests/*|*/spec/*) continue ;;
  esac
  find "$root" -mindepth 2 -maxdepth 2 -type f \
    \( -name '*.ts' -o -name '*.tsx' -o -name '*.js' -o -name '*.jsx' \
       -o -name '*.vue' -o -name '*.svelte' -o -name '*.java' -o -name '*.kt' \
       -o -name '*.py' -o -name '*.go' -o -name '*.rs' -o -name '*.cs' \
       -o -name '*.php' -o -name '*.rb' \) |
  while read -r file; do
    base="$(basename "$file")"
    feature="$(basename "$(dirname "$file")")"
    case "$base" in
      index.*|__init__.py|mod.rs|package-info.java|doc.go|*Module.cs|*Module.php)
        continue ;;
    esac
    if [ "$base" = "$feature.rb" ]; then
      continue
    fi
    echo "FAIL $file:1 sits at the feature root: it belongs to a responsibility folder"
  done
done
```

### STRUCT-007 — Contracts are not mixed with components

A contract file lives in `types/` (or the ecosystem's contract folder,
`domain/` or `contracts/`), or in the folder of the single unit that consumes
it. It never sits at the feature root and never directly inside
`components/`, `hooks/`, or `services/` next to the units. A component and
the types it does not own are not piled in one folder.

```sh
# A contract at the feature root, or directly inside a responsibility folder
for root in $(find . -type d -iname features -not -path '*/node_modules/*' 2>/dev/null); do
  case "$root" in
    */src/test/*|*/tests/*|*/spec/*) continue ;;
  esac
  find "$root" -mindepth 2 -maxdepth 2 -type f \
    \( -name '*.types.*' -o -name '*.contracts.*' \) |
  while read -r file; do
    echo "FAIL $file:1 sits at the feature root: a contract belongs to types/ or to its unit folder"
  done
  find "$root" -mindepth 3 -maxdepth 3 -type f \
    \( -name '*.types.*' -o -name '*.contracts.*' \) |
  while read -r file; do
    parent="$(basename "$(dirname "$file")")"
    case "$parent" in
      types|contracts|domain|models) continue ;;
    esac
    echo "FAIL $file:1 is mixed with the units of its responsibility folder: move it to types/ or to the unit folder"
  done
done
```

A contract inside a unit folder (`components/<unit>/<unit>.types.ts`) is the
single-consumer case and is allowed. A contract inside `types/`, `domain/`,
or `contracts/` is the shared case and is allowed.

### CONFIG-001 — The target project carries configuration, not system tooling

The structural policy is verified here, not installed in the target project.
The project receives its standard `eslint.config.*`, its Prettier
configuration, and the ignore files those tools need. A file that implements a
rule of this system — a local ESLint plugin under `eslint-rules/` or
`.eslint-local/`, or a checker script such as
`scripts/check-contract-consumers.mjs` — is a `FAIL` (P2): it is system
tooling the project must not carry, and **no custom rule file**, plugin, or
checker script belongs there.

```sh
{
  git diff --name-only HEAD
  git ls-files --others --exclude-standard
} | sort -u |
  grep -E '(^|/)(eslint-rules/|\.eslint-local/)|check-contract-consumers\.mjs$' |
  sed 's/^/  FAIL system tooling inside the target project: /'
```

An ecosystem's standard rule configured in the project's normal configuration
(for example Checkstyle `OneTopLevelClass`) is configuration and is not
flagged. A shared, versioned configuration package published outside the
project is also not flagged; what is flagged is a copy of system tooling
inside the project.

### LAYER-001 — Dependency direction

Dependencies point inward: `domain` imports nothing from `application`,
`infrastructure`, `api`, `ui`, or a framework; `application` may import
`domain`; `infrastructure` implements abstractions declared by the inner
layer; UI calls the application or API layer, never infrastructure. A
framework annotation in a domain model is a documented exception, not a
default.

| From | Forbidden |
|---|---|
| `domain/` | `application/`, `infrastructure/`, `api/`, `components/`, framework SDK, vendor SDK |
| `application/` | `infrastructure/`, `components/` |
| `components/` or `api/` | `infrastructure/` |
| `infrastructure/` | nothing forbidden; it may depend on `domain/` and `application/` |

```sh
# TypeScript / JavaScript
find src -type d \( -name domain -o -name application \) -print0 2>/dev/null |
xargs -0 grep -rnE "from ['\"][^'\"]*(infrastructure|/db|/storage|/stripe|@prisma|express|fastify)" 2>/dev/null |
  sed 's/^/  FAIL LAYER-001: /'
find src -type d \( -name components -o -name api \) -print0 2>/dev/null |
xargs -0 grep -rnE "from ['\"][^'\"]*infrastructure" 2>/dev/null |
  sed 's/^/  FAIL LAYER-001: /'

# Java / Kotlin
find . -type d -name domain -print0 2>/dev/null |
xargs -0 grep -rnE '^import .*(infrastructure|javax\.persistence|org\.springframework)' 2>/dev/null |
  sed 's/^/  FAIL LAYER-001: /'

# Python
find . -type d -name domain -print0 2>/dev/null |
xargs -0 grep -rnE '^(from|import) .*(infrastructure|django|fastapi|sqlalchemy)' 2>/dev/null |
  sed 's/^/  FAIL LAYER-001: /'

# C# / .NET
find . -type d \( -name Domain -o -name domain \) -print0 2>/dev/null |
xargs -0 grep -rnE '^using .*(Infrastructure|Microsoft\.EntityFrameworkCore)' 2>/dev/null |
  sed 's/^/  FAIL LAYER-001: /'

# PHP
find . -type d \( -name Domain -o -name domain \) -print0 2>/dev/null |
xargs -0 grep -rnE '^use .*(Infrastructure|Doctrine|Illuminate)' 2>/dev/null |
  sed 's/^/  FAIL LAYER-001: /'

# Ruby
find . -type d \( -name domain -o -name Domain \) -print0 2>/dev/null |
xargs -0 grep -rnE '^(require|include|extend) .*(infrastructure|active_record|rails)' 2>/dev/null |
  sed 's/^/  FAIL LAYER-001: /'
```

The patterns are candidate generators: a framework import in `domain/` is a
finding unless the project documents the exception and the review records it.
A `FAIL` is P1 when it crosses a module boundary with runtime risk, P2
otherwise. The check reports `file:line`; it never rewrites code.

### TEST-001 and TEST-002 — Test APIs are imported explicitly; the case is declared with `test`

A TypeScript or JavaScript test file the change set creates or modifies
imports every test API it uses explicitly from the framework module that
declares it (`vitest`, `@jest/globals` for Jest, or `node:test` for Node's test runner), so the type checker
accepts it without a global test declaration (M-47, `AGENTS.md`). Without
the import the file fails with `Cannot find name 'describe'` (TS2593). A
test case is declared with `test`, not `it`.

**Scope.** The check reads every test file the change set **creates** in full,
and every test file it **modifies** only on the lines the change set adds. A
violation that already exists in the base revision of a modified file is printed
as `FINDING`, with its `file:line`, and is never a `FAIL` (`AGENTS.md`,
pre-existing violations). A `FINDING` is recorded in the report and does not block
the task; it is not dropped silently (M-47, R-145). A test file the task does not
touch is never read.

**Detection.** The function reads each file and reports every line where a
test API is called or read as a member, `(?<![.\w$])NAME(` or `NAME.identifier`,
and every `it(` case. The name must appear in an import from `vitest`, `node:test`, or
`@jest/globals`. Prose such as `the test. Next` does not match, because a member
access has no space after the dot. When a second argument names a file of
added line numbers, only those lines are reported.

```sh
test_api_check() {
  if [ "$#" -ge 2 ]; then filter=1; added="$2"; else filter=0; added=/dev/null; fi
  findings=$(perl -e '
    local $/;
    my ($f, $filter, $added) = @ARGV;
    my %on;
    if ($filter) { open my $a, "<", $added or die "$added: $!"; my @l = do { local $/ = "\n"; <$a> }; close $a; %on = map { my $x = $_; $x =~ s/\s+$//; ($x => 1) } @l; }
    open my $h, "<", $f or die "$f: $!"; my $s = <$h>; close $h;
    my %imp;
    while ($s =~ /import\s+(?:type\s+)?\{([^}]*)\}\s*from\s*["\x27](?:vitest|\@jest\/globals|node:test)["\x27]/g) {
      for my $n (split /,/, $1) { $n =~ s/^\s+|\s+$//g; $n =~ s/\s+as\s+\S+$//; $imp{$n} = 1 if length $n; }
    }
    for my $n (qw(describe test it expect vi beforeEach afterEach beforeAll afterAll)) {
      while ($s =~ /(?<![.\w\$])\Q$n\E(?:\s*\(|\.[A-Za-z_])/g) {
        my $line = 1 + (substr($s, 0, $-[0]) =~ tr/\n//);
        my $pre = $filter && !$on{$line};
        my $kind = $pre ? "FINDING" : "FAIL";
        my $note = $pre ? " (pre-existing in the base revision: a recorded finding, not a FAIL)" : "";
        print "$kind TEST-001: $f:$line: $n is used without an explicit import$note\n" unless $imp{$n};
      }
    }
    while ($s =~ /(?<![.\w\$])it\s*\(/g) {
      my $line = 1 + (substr($s, 0, $-[0]) =~ tr/\n//);
      my $pre = $filter && !$on{$line};
      my $kind = $pre ? "FINDING" : "FAIL";
      my $note = $pre ? " (pre-existing in the base revision: a recorded finding, not a FAIL)" : "";
      print "$kind TEST-002: $f:$line: the case is declared with it, not test$note\n";
    }
  ' "$1" "$filter" "$added")
  [ -n "$findings" ] && printf '%s\n' "$findings"
  printf '%s\n' "$findings" | grep -q '^FAIL' && return 1
  return 0
}

# Added line numbers of a modified file, from the change set against the base.
added_lines() {
  git diff -U0 "$BASE" -- "$1" | awk '/^@@/ {
    split($3, r, ","); start = substr(r[1], 2); n = (r[2] == "" ? 1 : r[2]);
    for (i = 0; i < n; i++) print start + i
  }'
}

created_tests=$({
  git diff --name-only --diff-filter=A "$BASE"
  git ls-files --others --exclude-standard
} | sort -u | grep -E '\.(test|spec)\.(ts|tsx|mts|cts|js|jsx|mjs|cjs)$')
modified_tests=$(git diff --name-only --diff-filter=M "$BASE" |
  grep -E '\.(test|spec)\.(ts|tsx|mts|cts|js|jsx|mjs|cjs)$')

printf '%s\n' "$created_tests" | sed '/^$/d' |
  while IFS= read -r f; do test_api_check "$f"; done
printf '%s\n' "$modified_tests" | sed '/^$/d' |
  while IFS= read -r f; do
    added=$(mktemp); added_lines "$f" > "$added"
    test_api_check "$f" "$added"; rm -f "$added"
  done
```

The check uses `perl`, present on macOS and Linux. Where `perl` is absent the
check is `NOT VERIFIED` with that reason, never a pass. The check does not
detect an aliased import (`import { test as t }`) or a test API hidden behind
a local wrapper; such a file is reported for review.

### TEST-003 — A test reaches its state by a controlled clock or an event

M-76: a test reaches its state through a controlled clock or an event, never through a real timer hold. A test or a test-support helper that holds a resource with a real timer, or waits
on a real delay, depends on wall-clock time. Such a test passes or fails with the load
of the machine, and it cannot prove a bound because the bound is the timer itself. The
detector reads every test file and every test-support file of the change set, and of the
sweep: a file that calls `setTimeout`, `setInterval`, or `sleep` and never uses fake
timers is a `FAIL` at each such line. The same holds for a wall-clock read (`Date.now()`,
`performance.now()`) and for a real timer passed as an option (`timeoutMs: 60`), because an
elapsed-time assertion built on them depends on the load of the machine (F-1 of the external
audit, M-76). A file that controls time with fake timers, or
that releases the resource on an event, passes. There is no exception marker: a real
timer in a test is replaced by a controlled clock or an event, and the guarantee that a
bounded operation stops is asserted under that control.

```sh
# $1 = repository root; $2... = test and test-support files, relative to it.
timer_hold_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    grep -qE 'useFakeTimers|advanceTimersByTime|fakeTimers|FakeTimers|sinon\.useFakeTimers' "$root/$f" && continue
    grep -nE '(^|[^A-Za-z0-9_.])(setTimeout|setInterval|sleep)\(' "$root/$f" 2>/dev/null |
    while IFS= read -r hit; do
      echo "FAIL TEST-003: $f:${hit%%:*}: a real timer or delay in a test with no controlled clock (M-76)"
    done
    # M-76: a wall-clock read or a real timer passed as an option is the same dependency on time,
    # and an elapsed-time assertion built on it is a timing race even with no literal setTimeout.
    grep -nE '(Date\.now\(\)|performance\.now\(\))' "$root/$f" 2>/dev/null |
    while IFS= read -r hit; do
      echo "FAIL TEST-003: $f:${hit%%:*}: a wall-clock read in a test with no controlled clock (M-76)"
    done
    grep -nE '(timeoutMs|delayMs|sleepMs|waitMs|intervalMs)[[:space:]]*[:=][[:space:]]*[0-9]' "$root/$f" 2>/dev/null |
    while IFS= read -r hit; do
      echo "FAIL TEST-003: $f:${hit%%:*}: a real timer passed as an option to a test with no controlled clock (M-76)"
    done
  done
}
```

### TEST-004 — A changed behavioral source has a test in the change set

`skills/implementation-recipes/SKILL.md` requires a test for changed behavior,
and `references/audit-pass-criteria.md` (Dimension 7) requires every behavior a
change adds or modifies to be tested through its real entry point. Before this
detector, `TEST-001`/`TEST-002` iterated only over test files the change set
creates or modifies, so a behavioral fix with **no** test passed every
applicable detector vacuously. `TEST-004` closes that gap: for each created or
modified non-test source file it requires a change-set test file that is
co-located (`<basename>.test|spec.*`) or that imports the module. It reads a
scope manifest when one is supplied; a line `TEST-004-WAIVER: <path>` exempts a
specific file (for type-only, configuration, or generated sources) and preserves
an explicit, reviewed decision. A missing or unreadable manifest is `NOT VERIFIED`,
never a pass, when the sweep is given one.

```sh
# $1 = repository root; $2... = created/modified source files; a `--` separates
# them from change-set test files. $SCOPE_MANIFEST optionally names a manifest.
test_presence_check() {
  root="$1"; shift
  sources=""; tests=""; mode=1
  for a in "$@"; do
    if [ "$a" = "--" ]; then mode=2; continue; fi
    if [ "$mode" = 1 ]; then sources="$sources $a"; else tests="$tests $a"; fi
  done
  waived=""
  if [ -n "${SCOPE_MANIFEST:-}" ]; then
    if [ -r "$SCOPE_MANIFEST" ]; then
      waived=$(grep '^TEST-004-WAIVER:' "$SCOPE_MANIFEST" 2>/dev/null | sed 's/^TEST-004-WAIVER:[[:space:]]*//')
    else
      echo "NOT VERIFIED TEST-004: scope manifest $SCOPE_MANIFEST is missing or unreadable"
      return 0
    fi
  fi
  for f in $sources; do
    case "$f" in
      *.ts|*.tsx|*.mts|*.cts|*.js|*.jsx|*.mjs|*.cjs) ;;
      *) continue ;;
    esac
    case "$f" in
      *.d.ts|*.config.*|index.ts|index.tsx|index.js|index.jsx|*/index.ts|*/index.tsx|*/index.js|*/index.jsx) continue ;;
    esac
    printf '%s\n' "$waived" | grep -qxF -- "$f" && continue
    [ -f "$root/$f" ] || continue
    # A source unit is behavioral when it declares a function, a class, or an
    # exported const/let. Pure type files and re-export-only files are not.
    grep -qE '(function[[:space:]]+[A-Za-z_$]|[[:space:]]class[[:space:]]+[A-Za-z_$]|export[[:space:]]+(const|let|var)[[:space:]]+[A-Za-z_$])' "$root/$f" || continue
    base=$(basename "$f"); stem=${base%.*}
    cov=0
    for t in $tests; do
      case "$(basename "$t")" in
        "$stem".test.*|"$stem".spec.*|"$stem".test) cov=1; break ;;
      esac
      if [ -f "$root/$t" ] && grep -qF -- "$stem" "$root/$t" 2>/dev/null; then cov=1; break; fi
    done
    [ "$cov" = 1 ] || echo "FAIL TEST-004: $f:1: changed behavioral source has no test in the change set (audit-pass-criteria.md:441)"
  done
}
```

### DEAD-EXPORT-001 — Every export the change set adds has a consumer

A TypeScript or JavaScript file the change set creates or modifies declares
its exports only when another module uses them (M-49, `AGENTS.md`). An export
that is re-exported by a barrel (`index.*`) but imported by no other module is
dead: the barrel makes it look public, and the control it names is never
reached. An export is live only when it is imported by another module. The check reads the declared exports of the changed non-barrel files
and searches the repository for an import of each name from a production module
other than the file itself and a barrel. **Test files do not count as
consumers**: a test, a test-support helper, or a file under a test or support
folder that imports the export is not a production use. An export whose only
importer is a test is dead for production code, and its fix is to move the
helper into the explicit support location (`testing/`, `test/support/`,
`spec/support/`, `src/testFixtures`) and import it from there. The exports of a
file in a support location are exempt: they exist for tests by design, and the
check does not read them. A dead export is
a `FAIL` when the change set introduced it; an export that already existed in
the base revision is a finding.

**A published entry is not dead.** Its consumers are outside the repository, so
the check skips a name that the nearest named `package.json` publishes: the
manifest is not `private`, and a target of its `exports` is the file, or a file
that re-exports the name through relative paths. A test may then be the only
importer inside the repository. A manifest that cannot be read is reported on
stderr, which the sweep prints as `NOT VERIFIED SWEEP:`, and the export gets no
`FAIL`. A target in a build folder (`dist`, `build`, `lib`, or `out`) is read as its
source: the same path without that folder, with a source extension, under `src/`, or
under the package folder when `src/` has none and the target has no wildcard. A `lib`
target that exists is source itself. When no source exists, built or not, the published
entry is unknown, and each export of that package with no consumer is `NOT VERIFIED`,
never a `FAIL`. Stated limits: a `lib` folder that holds a build is read as source, and
the file under `src/` that its target maps to is read as published too; a target in
`dist`, `build`, or `out` that is source itself gives `NOT VERIFIED`, as does a target in
a format folder (`dist/esm`, `dist/cjs`) with no such folder under `src/`; a build that renames or
bundles its entry (an `outDir` of another name, an entry with another file name) is
not mapped; a re-export through a
path alias or a `#` import, or from a file of another package, is not followed; a `null` target is not read; and a package that
declares only `main` or `types` has no published entry here.

**Scope limit.** The check finds exports with no importer. It does not decide
whether a consumer is a real control on the trust path. That is M-48, verified
by `skills/security-review/SKILL.md` ("Control wiring").

```sh
# Prints true when the module $2 imports the identifier $1 from another module.
imports_name() {
  perl -0777 -e '
    my ($n, $c) = @ARGV;
    open my $h, "<", $c or exit 1; my $s = <$h>; close $h;
    exit(($s =~ /import\s+(?:type\s+)?(?:\{[^}]*?\b\Q$n\E\b[^}]*\}|\Q$n\E\b)[^;]*?from\s*["\x27]/s) ? 0 : 1);
  ' "$1" "$2"
}

# Exit 0 when the package that owns the file $2 publishes its export $3 through `exports`, directly or through relative
# re-exports; 1 when it does not; 2, with a message on stderr, when the manifest cannot be read; 3, with the target on
# stdout, when an entry in a build folder has no source file, so what it publishes is unknown. $1 = repository root.
published_name() {
  perl -MJSON::PP -MFile::Find -e '
    my ($root, $file, $name) = @ARGV;
    my @dir = split m{/}, $file; pop @dir;
    my ($pkg, $base);
    while (1) {
      my $m = join "/", $root, @dir, "package.json";
      if (-f $m) {
        my $j = eval { my $t = slurp($m); $t =~ s/^\xEF\xBB\xBF//; decode_json($t) };
        if (ref $j ne "HASH") { print STDERR "$m is not a readable JSON object\n"; exit 2 }
        if (defined $j->{name}) { $pkg = $j; $base = join "", map { "$_/" } @dir; last }
      }
      last unless @dir;
      pop @dir;
    }
    exit 1 if !$pkg || $pkg->{private} || !defined $pkg->{exports};
    my (@queue, @unknown);
    push @queue, map { ["$base$_", "*"] } published_files($_) for targets($pkg->{exports});
    my %seen;
    while (my $q = shift @queue) {
      my ($f, $want) = @$q;
      next if $seen{"$f\0$want"}++ || !-f "$root/$f";
      exit 0 if $f eq $file && ($want eq "*" || $want eq $name);
      next unless $f =~ /\.[mc]?[jt]sx?$/;
      my $s = slurp("$root/$f");
      $s =~ s{("(?:\\.|[^"\\\n])*"|\x27(?:\\.|[^\x27\\\n])*\x27|`(?:\\.|[^`\\])*`)|/\*.*?\*/|//[^\n]*}{defined $1 ? $1 : " "}gse;
      my %from;
      while ($s =~ /\bimport\s+(?:type\s+)?(?:\w+\s*,\s*)?\{([^}]*)\}\s*from\s*["\x27]([^"\x27]+)/g) {
        my ($list, $src) = ($1, $2);
        for (names($list)) { $from{$_->[1]} = [$src, $_->[0]] }
      }
      while ($s =~ /\bimport\s+(?:type\s+)?(?:\w+\s*,\s*)?\*\s*as\s+(\w+)\s+from\s*["\x27]([^"\x27]+)/g) { $from{$1} = [$2, "*"] }
      if (($want eq "*" || $want eq "default") && $s =~ /\bexport\s+default\s+(\w+)\s*(?:;|$)/m && $from{$1}) {
        push @queue, [resolve($f, $from{$1}[0]), $from{$1}[1]];
      }
      while ($s =~ /\bexport\s+(?:type\s+)?\*\s*(?:as\s+(\w+)\s+)?from\s*["\x27]([^"\x27]+)/g) {
        my ($as, $src) = ($1, $2);
        next if defined $as && $want ne "*" && $want ne $as;
        push @queue, [resolve($f, $src), defined $as ? "*" : $want];
      }
      while ($s =~ /\bexport\s+(?:type\s+)?\{([^}]*)\}(?:\s*from\s*["\x27]([^"\x27]+))?/g) {
        my ($list, $src) = ($1, $2);
        for (names($list)) {
          next unless $want eq "*" || $want eq $_->[1];
          my $o = defined $src ? [$src, $_->[0]] : $from{$_->[0]};
          push @queue, [resolve($f, $o->[0]), $o->[1]] if $o;
        }
      }
    }
    if (@unknown) { print $unknown[0]; exit 3 }
    exit 1;
    # The files that a target publishes: the target itself, and for a target in a build folder also its source under src/, or
    # in the package folder when src/ has none (never for a wildcard, which would take in every file of the package). A
    # build target with no source is unknown, except in lib/, which can be the source folder.
    sub published_files {
      (my $t = shift) =~ s{^\./}{};
      my @own = files_of($t);
      return @own unless $t =~ m{^(dist|build|lib|out)/(?:(.+?)(?:\.d)?\.[mc]?[jt]sx?|(.*\*))$};
      my ($source, $stem) = ($1 eq "lib" && scalar(@own), defined $2 ? $2 : $3);
      my @e = qw(ts tsx mts cts js jsx mjs cjs);
      my @found = map { files_of("src/$stem.$_") } @e;
      @found = map { files_of("$stem.$_") } @e if !@found && !$source && $stem !~ /\*/;
      push @unknown, $t unless @found || $source;
      return (@own, @found);
    }
    # The files of the package that a path or a wildcard path names.
    sub files_of {
      my $t = shift;
      return -f "$root/$base$t" ? ($t) : () if $t !~ /\*/;
      my $re = join ".*", map { quotemeta } split /\*/, $t, -1;
      (my $top = "$root/$base$t") =~ s{/[^/]*\*.*}{}s;
      my @files;
      find({ no_chdir => 1, wanted => sub {
        my $path = $_;
        if (-d $path) { $File::Find::prune = 1 if $path =~ m{/(node_modules|dist|build|\.next|coverage|\.git)$}; return }
        my $p = substr $path, length("$root/$base");
        push @files, $p if $p =~ /^$re$/s;
      } }, $top) if -d $top;
      return @files;
    }
    sub slurp { open my $h, "<", $_[0] or die "cannot read $_[0]\n"; local $/; my $t = <$h>; return defined $t ? $t : "" }
    sub targets { my $v = shift; return ref $v eq "HASH" ? map({ targets($_) } values %$v) : ref $v eq "ARRAY" ? map({ targets($_) } @$v) : defined $v && !ref $v ? ($v) : () }
    sub names { return map { /^\s*(?:type\s+)?([\w\$]+)(?:\s+as\s+([\w\$]+))?\s*$/ ? [$1, defined $2 ? $2 : $1] : () } split /,/, $_[0] }
    sub resolve {
      my ($f, $rel) = @_;
      return "" unless $rel =~ /^\./;
      my @p = split m{/}, $f; pop @p;
      for (split m{/}, $rel) { next if $_ eq "." || $_ eq ""; if ($_ eq "..") { pop @p } else { push @p, $_ } }
      my $p = join "/", @p;
      return $p if -f "$root/$p";
      my @e = qw(ts tsx mts cts js jsx mjs cjs);
      (my $b = $p) =~ s/\.[mc]?jsx?$//;
      for my $c ((map { "$b.$_" } @e), (map { "$p.$_" } @e), (map { "$p/index.$_" } @e)) { return $c if -f "$root/$c" }
      return "";
    }
  ' "$1" "$2" "$3"
}

# $1 = repository root (run from it with "."); $2... = changed non-barrel files, relative to it.
dead_export_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in
      testing/*|*/testing/*|test/support/*|*/test/support/*|spec/support/*|*/spec/support/*|*/testFixtures/*|testFixtures/*) continue ;;
    esac
    grep -nE '^export (const|let|function|class|type|interface|enum) ' "$f" | while IFS=: read -r line decl; do
      name=$(printf '%s\n' "$decl" | sed -E 's/^export (const|let|function|class|type|interface|enum) ([A-Za-z_$][A-Za-z0-9_$]*).*/\2/')
      used=0
      grep -rlw --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' --include='*.mjs' --include='*.cjs' \
        --exclude-dir=node_modules --exclude-dir=dist "$name" "$root" | sed 's#^\./##' |
        while IFS= read -r c; do
          case "$c" in
            "$f"|*/index.ts|*/index.tsx|*/index.js|*/index.jsx|*/index.mjs|*/index.cjs|index.*) continue ;;
            *.test.*|*.spec.*|__tests__/*|*/__tests__/*|__mocks__/*|*/__mocks__/*|test/*|*/test/*|tests/*|*/tests/*|testing/*|*/testing/*|spec/*|*/spec/*|*/testFixtures/*|testFixtures/*) continue ;;
          esac
          imports_name "$name" "$c" && { echo used; break; }
        done | grep -q used && used=1
      [ "$used" = 1 ] && continue
      entry=$(published_name "$root" "$f" "$name")
      case $? in
        1) echo "FAIL DEAD-EXPORT-001: $f:$line: $name is exported with no consumer outside a barrel" ;;
        3) echo "NOT VERIFIED DEAD-EXPORT-001: $f:$line: $name has no consumer in the repository, and the published entry $entry has no source file, so it may publish it" ;;
      esac
    done
  done
}
```

The check uses `perl`, with its core module `JSON::PP`, and `grep`, present on
macOS and Linux. Where `perl` is absent it is `NOT VERIFIED` with that reason. It does not detect a consumer that
imports the name through a dynamic `import()` or `require()`; such a file is
reported for review.

### SAFE-001, SAFE-002, SAFE-003 — Timeouts, cleartext endpoints, hardcoded endpoints and temporary paths

These detections enforce the delivery-safety rules of `AGENTS.md`:

- **SAFE-001 (M-54).** Every external call has an explicit timeout. A call to
  `fetch`, an HTTP client (`axios`, `got`, `http.request`), or an equivalent in a
  TypeScript or JavaScript file the change set creates or modifies is a `FAIL`
  when no `signal` or `timeout` option appears inside the call. The call is read
  to its closing parenthesis, up to 40 lines, so an options object of any length
  is inspected: a fixed window of a few lines misses an option that follows a long
  header block and passes an unrelated `timeout` that belongs to another statement.
  String literals and comments inside the call are removed before the option is
  matched, and the name must be an option key or a `signal` shorthand, so a `timeout`
  in a URL query, a comment, or a header such as `x-signaling` is not mistaken for a
  timeout (M-54, V3.12). A call that is not closed within 40 lines is `NOT VERIFIED`,
  never clean. The retry loop is judged by the same test on each attempt.
- **SAFE-002 (M-55).** `http://` is rejected for every non-local build. Every
  `http://` and `https://` URL in a changed file, of any type (source, shell,
  workflow YAML, configuration), is **parsed**, not substring-matched: the
  authority is the text up to the first `/`, `?`, or `#`. A URL whose authority
  carries userinfo (`user@host`, or `localhost:1@evil.com`) is a `FAIL`, because
  the host the reader sees is not the host the request reaches. An `http://` URL is
  accepted only when its authority is exactly `localhost`, `127.0.0.1`, or `10.0.2.2`
  (the Android emulator loopback), with an optional port, or the documentation
  domains `example.com` and `example.org`; any other host is a `FAIL`. An `https://`
  URL with no host (`https://`, `https:///path`) is a `FAIL`. The scheme and host
  are checked against the parsed authority, never against a substring of the line.
  A guard that matches a URL by a glob or an alternative pattern (`http://localhost:*`,
  `http://127.0.0.1:*|...`) does not parse the authority and is a `FAIL` with that reason,
  whatever the pattern accepts (M-55, F-A).
  Limit: the detector reads one URL per match on a line and does not decode
  percent-encoding; a host written in an encoded form is `NOT VERIFIED` for the
  reviewer under Dimension 6.
- **SAFE-003 (M-58).** No hardcoded environment endpoint and no fixed shared
  temporary path. A `localhost` or `127.0.0.1` URL in non-test TypeScript or
  JavaScript source is a `FAIL`, and a fixed temporary-directory path literal in a changed script is
  a `FAIL` unless the line also reads `TMPDIR` (the `${TMPDIR:-/tmp}` fallback of
  a `mktemp` call is not a fixed path).

**Scope limit.** The detectors read TypeScript and JavaScript and POSIX shell.
Other ecosystems are `NOT VERIFIED` for SAFE-001 and SAFE-002 by these detectors
and are reviewed under `references/audit-pass-criteria.md` Dimension 6 and
Dimension 8 instead. SAFE-001 reads HTTP clients only: a database busy or lock wait,
a broker, or a child process is a bound that `BOUND-001` requires a test to hold,
and Dimension 8 reviews its declared value. A detection is a candidate: the reviewer confirms each match
before reporting it, and a call wrapped by a helper that sets the timeout is
accepted after the reviewer reads the helper.

```sh
# $1 = repository root; $2... = changed TypeScript or JavaScript files, relative to it.
safe_timeout_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    awk -v file="$f" '
      BEGIN { sq = sprintf("%c", 39); dq = sprintf("%c", 34); bt = sprintf("%c", 96) }
      # Remove string literals and comments (including block comments spanning
      # lines within the call window); bl carries block state across lines.
      function scrub(s,   out, i, c) {
        out = ""; instr = 0
        for (i = 1; i <= length(s); i++) {
          c = substr(s, i, 1)
          if (bl) {
            if (c == "*" && substr(s, i + 1, 1) == "/") { bl = 0; i++ }
            continue
          }
          if (instr) {
            if (c == "\\") { i++; continue }
            if (c == q) instr = 0
            continue
          }
          if (c == "/" && substr(s, i + 1, 1) == "*") { bl = 1; i++; continue }
          if (c == "/" && substr(s, i + 1, 1) == "/") break
          if (c == dq || c == sq || c == bt) { instr = 1; q = c; continue }
          out = out c
        }
        return out
      }
      { lines[NR] = $0 }
      /(^|[^A-Za-z0-9_.])(fetch|axios|axios\.(get|post|put|patch|delete|request)|got|https?\.request)[[:space:]]*\(/ {
        call[++n] = NR
      }
      END {
        for (i = 1; i <= n; i++) {
          s = call[i]; depth = 0; ok = 0; closed = 0; bl = 0
          for (k = s; k <= NR && k <= s + 40 && !closed; k++) {
            text = lines[k]
            if (k == s) text = substr(text, index(text, "("))
            opt = scrub(text)
            if (opt ~ /(^|[[:space:],{])signal[[:space:]]*:/ ||
                opt ~ /(^|[[:space:],{])signal[[:space:]]*[,}]/ ||
                opt ~ /(^|[[:space:],{])timeout[[:space:]]*:/) ok = 1
            for (c = 1; c <= length(text) && !closed; c++) {
              ch = substr(text, c, 1)
              if (ch == "(") depth++
              else if (ch == ")" && --depth == 0) closed = 1
            }
          }
          if (ok) continue
          if (closed) printf "FAIL SAFE-001: %s:%d: external call with no timeout\n", file, s
          else printf "NOT VERIFIED SAFE-001: %s:%d: the call is not closed within 40 lines, so its options are not read\n", file, s
        }
      }' "$root/$f"
  done
}

# $1 = repository root; $2... = changed files of any type (source, shell, workflow YAML,
# configuration), relative to it. Markdown is excluded: documentation is not a request.
# M-55: the authority of each URL is parsed up to the first /, ?, or #; userinfo is a
# FAIL; http:// is accepted only for an exact local or documentation host; https:// needs a host.
safe_cleartext_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) continue ;; esac
    grep -noE "https?://[^\"'\` ),;<>]*" "$root/$f" 2>/dev/null |
    while IFS= read -r hit; do
      n="${hit%%:*}"; url="${hit#*:}"
      scheme="${url%%://*}"; rest="${url#*://}"
      auth="${rest%%[/?#]*}"
      if [ -z "$auth" ]; then
        # A bare scheme in a comparison (startsWith("https://")) is a scheme check, not an endpoint.
        # A comparison that accepts the bare http:// scheme is NOT silenced: it can admit cleartext
        # to any host, so it is NOT VERIFIED until the reviewer confirms the local host is exact (M-55).
        if [ "$scheme" = http ]; then
          echo "NOT VERIFIED SAFE-002: $f:$n: a comparison accepts the bare http:// scheme; confirm the local host is exact (M-55)"
          continue
        fi
        case "$(sed -n "${n}p" "$root/$f")" in *startsWith*|*endsWith*|*includes*|*indexOf*) continue ;; esac
      fi
      case "$auth" in
        *@*) echo "FAIL SAFE-002: $f:$n: a URL with userinfo names a host the reader does not see (M-55)"; continue ;;
        *\**|*\|*|*\[*) echo "FAIL SAFE-002: $f:$n: a URL is matched by a glob or alternative pattern, not parsed; the guard must parse the authority (M-55)"; continue ;;
      esac
      case "$scheme" in
        https) [ -n "$auth" ] || echo "FAIL SAFE-002: $f:$n: an https URL with no host (M-55)" ;;
        http)
          case "$auth" in
            localhost|localhost:[0-9]*|127.0.0.1|127.0.0.1:[0-9]*|10.0.2.2|10.0.2.2:[0-9]*|example.com|example.com:[0-9]*|example.org|example.org:[0-9]*) ;;
            *) echo "FAIL SAFE-002: $f:$n: cleartext http:// to a host that is not local (M-55)" ;;
          esac ;;
      esac
    done
  done
}

# $1 = repository root; $2... = changed shell or workflow YAML files, relative to it.
# M-54 for shell and workflow steps: a curl or wget statement carries a time bound, and a
# workflow step that calls the network declares its own timeout-minutes. A job timeout
# bounds the job, not the step, so it does not satisfy this check.
safe_bound_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in
      *.sh|*.bash|*.zsh)
        awk -v file="$f" '
          /(^|[^A-Za-z0-9_.-])(curl|wget)([ \t]|$)/ && !/^[ \t]*#/ {
            if ($0 ~ /--max-time|--connect-timeout|(^|[ \t])-m[ \t]|--timeout|(^|[ \t])-T[ \t]/) next
            if ($0 ~ /\\[ \t]*$/) { printf "NOT VERIFIED SAFE-001: %s:%d: the time bound of this curl or wget statement continues on the next line; read that line (M-54)\n", file, NR; next }
            printf "FAIL SAFE-001: %s:%d: curl or wget with no time bound (M-54)\n", file, NR
          }' "$root/$f" ;;
      *.yml|*.yaml)
        awk -v file="$f" '
          /^[ \t]*-[ \t]/ {
            if (step && net && !tmo) printf "FAIL SAFE-001: %s:%d: a workflow step calls the network with no step timeout-minutes (M-54)\n", file, step
            step = NR; net = 0; tmo = 0
          }
          /timeout-minutes:/ { tmo = 1 }
          /(^|[^A-Za-z0-9_.-])(curl|wget|gh api|gh release|docker (pull|push))([ \t]|$)/ { net = 1 }
          END {
            if (step && net && !tmo) printf "FAIL SAFE-001: %s:%d: a workflow step calls the network with no step timeout-minutes (M-54)\n", file, step
          }' "$root/$f" ;;
    esac
  done
}

# $1 = repository root; $2... = changed files, relative to it.
safe_endpoint_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in
      *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs)
        case "$f" in *test*|*spec*|*__tests__*|*.d.ts) continue ;; esac
        grep -nE 'https?://(localhost|127\.0\.0\.1)' "$root/$f" 2>/dev/null |
          sed "s#^#FAIL SAFE-003: $f:#" ;;
      *.sh|*.bash|*.zsh)
        grep -nE '/[t]mp/' "$root/$f" 2>/dev/null | grep -v 'TMPDIR' |
          sed "s#^#FAIL SAFE-003: $f:#" ;;
    esac
  done
}
```

The detections use `awk`, `grep`, and `sed`, present on macOS and Linux. Where a
changed file is missing they report nothing for it, so the caller lists the
changed files from `git`, never by hand.

### SAFE-004 to SAFE-007, AUTH-001, DEP-001 — Encoding, Cache Partitions, Rejected Credentials, Backup, Identity Source, and Downgrade

These detections enforce the delivery-safety rules that the external audits found
missed, and they are candidate generators: the reviewer confirms each match before
reporting it.

- **SAFE-002 scheme form (M-55).** A file that validates a URL setting with `.url()`
  and has no scheme refinement accepts `http://`, so a token can travel in cleartext.
  The configuration validates the scheme (`https` only for a non-local build).
- **SAFE-004 (M-59).** A value interpolated into a URL path is encoded with the
  encoder of its context, for example `encodeURIComponent`, before the request is
  built. A raw identifier in a path is a `FAIL`; the encoded form passes.
- **SAFE-005 (M-56).** A cache or storage key with no identity partition (user,
  account, tenant, or owner) is a candidate: the reviewer classifies whether the
  data is identity-owned or public. Payment data written to plain storage is a
  `FAIL`. A sign-out definition that clears no cache partition within 25 lines is a
  `FAIL`, so a sign-out that removes only the token is caught.
- **SAFE-006 (M-60).** A `401` answer that does not end the session within 15 lines
  (sign-out, session end, or cache-partition clear) is a `FAIL`: a rejected
  credential ends the session, and cached data is never served to it.
- **SAFE-007 (M-61).** A build manifest or app configuration that sets
  `allowBackup` to true lets device backup extract the app data. An app that holds
  personal or payment data does not allow backup of personal data, so the setting
  is a `FAIL`, and a manifest that does not exist is `NOT VERIFIED`, never clean.
- **AUTH-001 (M-52).** An identity read from a client-controlled header
  (`x-user-id`) or query (`userId` in a stream URL) is not authentication.

**Scope limit.** The detectors read TypeScript, JavaScript, and POSIX shell, plus the
manifests named above. A semantic ownership check (an object written without a
verified owner) and a device-level run are reviewed under Dimension 6 and are never
reported as passing by these detectors.

```sh
# $1 = repository root; $2... = changed or tracked files, relative to it.
# SAFE-004 (M-59): a template literal that builds a URL path interpolates an
# identifier with no encoder around it.
id_encoding_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    (cd "$root" && perl -ne '
      next unless /`[^`]*\/[^`]*\$\{(?!\s*encodeURIComponent\()\s*[\w.]*(?:Id|ID|id|Slug|slug)\s*\}/;
      print "FAIL SAFE-004: $ARGV:$.: identifier interpolated into a URL path with no encoder (M-59)\n";
    ' "$f")
  done
}

# SAFE-002 scheme form (M-55): a file that validates a URL setting with no
# scheme refinement accepts cleartext http://.
url_scheme_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*) continue ;; esac
    grep -qE '\.url\(|new URL\(|URL\.parse\(' "$root/$f" 2>/dev/null || continue
    # M-55: a scheme check that names the http scheme (a protocol allowlist, startsWith, a refinement)
    # is never a silent pass: it may admit cleartext, so the reviewer confirms it (NOT VERIFIED).
    if grep -qE 'refine|superRefine|startsWith|protocol' "$root/$f"; then
      grep -nE "[\"'\`]http(:|://)[\"'\`]?|http://" "$root/$f" 2>/dev/null |
        sed "s#^#NOT VERIFIED SAFE-002: $f:#; s#\$#  (a scheme check names http: or http://; confirm the local host is exact, M-55)#"
      continue
    fi
    awk -v file="$f" '/\.url\(|new URL\(|URL\.parse\(/ {
      printf "FAIL SAFE-002: %s:%d: a URL setting is parsed with no scheme check, so cleartext http:// passes (M-55)\n", file, NR
    }' "$root/$f"
  done
}

# SAFE-005 (M-56): a cache or storage key with no identity partition, and
# payment data written to plain storage.
cache_partition_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    # V3.16: slurp the file so a key on a continuation line is read; report the
    # line of the match, never a fixed or line-oriented `$.` number.
    (cd "$root" && perl -0777 -ne '
      while (/(?:cacheKey\s*:|(?:readCache|writeCache|clearCache|setItem|getItem|removeItem|multiSet)\s*\()\s*[`"\x27]([^`"\x27]*)/g) {
        my $key = $1;
        my $line = 1 + (substr($_, 0, pos($_)) =~ tr/\n//);
        if ($key !~ /user|account|tenant|identity|owner|session|subject/i && $key !~ /\$\{[^}]*(?:user|account|tenant|identity|owner|session|subject)/i) {
          print "FAIL SAFE-005: $ARGV:$line: cache key \"$key\" has no identity partition (M-56)\n";
        }
        if ($key =~ /payment|card|iban|cvv/i) {
          print "FAIL SAFE-005: $ARGV:$line: payment data written to plain storage under \"$key\" (M-56)\n";
        }
      }
    ' "$f")
  done
}

# SAFE-005 (M-56), sign-out form: a sign-out definition whose body, within 25
# lines, clears no cache partition of the identity.
signout_clear_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    awk -v file="$f" '
      { lines[NR] = $0 }
      /((const|let|var)[[:space:]]+|function[[:space:]]+)(signOut|logOut|logout)[[:space:]]*[=(]/ { defs[++n] = NR }
      END {
        for (i = 1; i <= n; i++) {
          d = defs[i]; ok = 0
          for (k = d; k <= d + 25 && k <= NR; k++)
            if (lines[k] ~ /clear[A-Za-z]*(Cache|Partition|Identity)|clearAll|multiRemove/) ok = 1
          if (!ok) printf "FAIL SAFE-005: %s:%d: sign-out clears no cache partition of the identity (M-56)\n", file, d
        }
      }' "$root/$f"
  done
}

# SAFE-006 (M-60): a 401 answer that a client does not handle by ending the
# session. Test files are excluded because a test may assert a 401 on purpose,
# and server route handlers are excluded because they emit a 401 to their client
# rather than handling one; the client side is the one reviewed here.
rejected_credential_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*|*/route.ts|*/route.js|server.ts|*/server.ts|*/server/*) continue ;; esac
    awk -v file="$f" '
      { lines[NR] = $0 }
      /(===?|!==?|:)[[:space:]]*401([^0-9]|$)/ { hits[++n] = NR }
      END {
        for (i = 1; i <= n; i++) {
          h = hits[i]; ok = 0
          for (k = h; k <= h + 15 && k <= NR; k++)
            if (lines[k] ~ /signOut|logOut|logout|endSession|clear[A-Za-z]*(Cache|Partition|Identity)/) ok = 1
          if (!ok) printf "FAIL SAFE-006: %s:%d: a 401 answer does not end the session (M-60)\n", file, h
        }
      }' "$root/$f"
  done
}

# AUTH-001 (M-52): an identity read from a client-controlled header or query.
# Test files are excluded: a test sets the header on purpose to exercise the route.
identity_source_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*) continue ;; esac
    (cd "$root" && perl -ne '
      print "FAIL AUTH-001: $ARGV:$.: identity read from or sent in a client-controlled header, query, or connection parameter, not from a verified credential (M-52)\n"
        if /headers(?:\.get\(|\[)\s*["\x27](?:x-user-id|x-user|x-account-id|x-tenant-id)|searchParams\.get\(\s*["\x27](?:userId|user_id|uid|accountId)|(?:query|params)\.(?:userId|user_id)\b|["\x27](?:x-user-id|x-user|x-account-id|x-tenant-id)["\x27]\s*[:,\]}]/i;
    ' "$f")
  done
}

# SAFE-007 (M-61): a build manifest or app configuration that allows backup, or
# that does not set it. On Android the default allows backup, so an unset value
# is a finding too, and the built manifest confirms it.
backup_check() {
  root="$1"; shift
  for f in "$@"; do
    grep -nE 'allowBackup"?[[:space:]]*[:=][[:space:]]*"?true' "$root/$f" 2>/dev/null |
      sed "s#^#FAIL SAFE-007: $f:#"
    grep -qE 'allowBackup' "$root/$f" 2>/dev/null && continue
    grep -qE '<application|android"?[[:space:]]*:' "$root/$f" 2>/dev/null &&
      echo "FAIL SAFE-007: $f:1: allowBackup is not set, and the Android default allows backup (M-61)"
  done
}

# DEP-001 (M-57): a manifest change that moves a dependency to an older major.
# $1 = repository root; $2 = base revision; $3... = changed package.json files.
dependency_downgrade_check() {
  root="$1"; base="$2"; shift 2
  for f in "$@"; do
    case "$f" in */package.json|package.json) ;; *) continue ;; esac
    old=$(mktemp) || return 1
    if git -C "$root" show "$base:$f" > "$old" 2>/dev/null; then
      (cd "$root" && perl -MJSON::PP -e '
        my ($oldf, $newf, $name) = @ARGV;
        my $read = sub { open my $h, "<", $_[0] or die "$_[0]: $!"; local $/; my $t = <$h>; close $h; JSON::PP->new->decode($t) };
        my ($o, $n) = ($read->($oldf), $read->($newf));
        for my $sec (qw(dependencies devDependencies optionalDependencies)) {
          next unless ref $o->{$sec} eq "HASH" && ref $n->{$sec} eq "HASH";
          for my $dep (sort keys %{ $o->{$sec} }) {
            next unless exists $n->{$sec}{$dep};
            my ($om) = ($o->{$sec}{$dep} =~ /(\d+)/);
            my ($nm) = ($n->{$sec}{$dep} =~ /(\d+)/);
            next unless defined $om && defined $nm && $nm < $om;
            my $ln = 0;
            open my $fh, "<", $newf or die "$newf: $!";
            while (my $l = <$fh>) { $ln++; last if $l =~ /"\Q$dep\E"\s*:/ }
            close $fh;
            print "FAIL DEP-001: $name:$ln: $dep moves from $o->{$sec}{$dep} to $n->{$sec}{$dep} in $sec, a downgrade (M-57)\n";
          }
        }
      ' "$old" "$f" "$f")
    fi
    rm -f "$old"
  done
}
```

### SAFE-008, SAFE-009 — Permissive CORS, Development Tools, and Owner-Only Writes

These detections enforce the rules of M-62 and M-63, which the third external
audit found and which the catalog named only as signals:

- **SAFE-008 (M-62), wildcard with credentials.** A wildcard origin
  (`origin: "*"`, `Access-Control-Allow-Origin: *`) within 15 lines of a
  credentials enabling (`credentials: true`, `Allow-Credentials: true`) is a
  `FAIL`: a wildcard origin is never combined with credentials, and the allowed
  origins are an explicit list (M-62). A wildcard with no credentials is not
  reported here.
- **SAFE-008 (M-62), development tool.** A development tool (GraphiQL, a
  playground, an introspection or debug switch) enabled by a literal `true` is a
  `FAIL`. A tool enabled by an expression, such as an environment check, is not
  reported here: the reviewer reads the check and confirms that it is false in
  production.
- **SAFE-009 (M-63), owner-only mode.** A write (`writeFile`, `writeFileSync`,
  `createWriteStream`, `copyFile`) in a file whose path names an upload, receipt,
  attachment, avatar, document, image, or photo is a `FAIL` when no `mode` of
  `0600` or `0400` appears within the call's six lines. A file that holds personal
  or sensitive data is written with an owner-only file mode (M-63), and the default
  file mode is not owner-only.
- **SAFE-009 (M-63), metadata.** Such an upload file that is written with no
  metadata handling in the same file (`exif`, `metadata`, or `sharp`) is
  `NOT VERIFIED` for metadata stripping, never clean.

**Scope limit.** These detectors read TypeScript and JavaScript only. A CORS or
development-tool setting in JSON, YAML, or an environment file is reviewed under
Dimension 6, and an owner-only mode in another language is reviewed the same way.

```sh
# $1 = repository root; $2... = changed or tracked TypeScript or JavaScript files.
# SAFE-008 (M-62): a wildcard origin combined with credentials, and a development
# tool enabled by a literal true. The pattern avoids quote characters so that the
# awk program stays inside its single-quoted block.
cors_debug_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*) continue ;; esac
    awk -v file="$f" '
      { lines[NR] = $0; low = tolower($0) }
      low ~ /origin[^a-z0-9]+\*/ { wild[++w] = NR }
      low ~ /credentials[^a-z0-9]+true/ { cred[++c] = NR }
      low ~ /(graphiql|playground|introspection)[a-z]*[^a-z0-9]+true([^a-z0-9_]|$)/ {
        printf "FAIL SAFE-008: %s:%d: development tool enabled by a literal true, not by a production-off check (M-62)\n", file, NR
      }
      END {
        for (i = 1; i <= w; i++) {
          hit = 0
          for (j = 1; j <= c && !hit; j++) {
            d = wild[i] - cred[j]; if (d < 0) d = -d
            if (d <= 15) hit = 1
          }
          if (hit) printf "FAIL SAFE-008: %s:%d: a wildcard origin is combined with credentials (M-62)\n", file, wild[i]
        }
      }' "$root/$f"
  done
}

# SAFE-009 (M-63): an upload, receipt, or document written with no owner-only
# mode in its call, and an upload path that handles no metadata.
upload_write_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*) continue ;; esac
    case "$f" in *upload*|*receipt*|*attachment*|*avatar*|*document*|*image*|*photo*) ;; *) continue ;; esac
    awk -v file="$f" '
      { lines[NR] = $0 }
      /(writeFile|writeFileSync|createWriteStream|copyFile)[[:space:]]*\(/ { w[++n] = NR }
      END {
        for (i = 1; i <= n; i++) {
          s = w[i]; ok = 0
          for (k = s; k <= NR && k <= s + 6; k++) if (lines[k] ~ /mode[[:space:]]*:|0o?[46]00/) ok = 1
          if (!ok) printf "FAIL SAFE-009: %s:%d: upload written with the default file mode, not owner-only (M-63)\n", file, s
        }
        if (n > 0) {
          meta = 0
          for (k = 1; k <= NR; k++) if (tolower(lines[k]) ~ /exif|metadata|sharp/) meta = 1
          if (!meta) printf "NOT VERIFIED SAFE-009: %s: no metadata stripping found for an upload, so it is not verified (M-63)\n", file
        }
      }' "$root/$f"
  done
}
```

### Whole-project sweep (health probe)

The health probe (`workflows/project-validation.md`, Phase 8a items 6 and 7)
must scan the **whole project**, not only the change set: a pre-existing
violation in unrelated code is a finding, and it is reported without blocking
the task. This sweep is one command that lists every tracked and untracked file,
so no file is skipped by hand, runs every delivery-safety detector, and prints
what it scanned and what it excluded (M-51). It runs from the project root. A
check that needs a base revision is reported as `NOT VERIFIED` for the sweep and
runs on the change set instead.

```sh
# Reads paths on stdin, one per line, and prints the migration paths. Shared with
# AUDIT-SKIP-001, which adds its own wider schema classes on top of this filter.
migration_paths() {
  grep -E '(^|/)(migrations?|db/migrate)/'
}

# Reads paths on stdin and prints the ones the sweep reads at all (generated and vendored trees are
# excluded). Shared with AUDIT-SKIP-001, which treats an excluded path as uncovered.
sweep_kept_paths() {
  grep -vE '(^|/)(node_modules|dist|build|\.next|coverage|\.git)/'
}

# Reads paths on stdin and prints the source files the sweep's source detectors read. Shared with
# AUDIT-SKIP-001, which treats a script path outside this set as uncovered.
sweep_source_paths() {
  grep -E '\.(ts|tsx|js|jsx|mjs|cjs)$' | grep -vE '\.d\.ts$'
}

# Run from the project root. Falls back to find when the project is not a git repository. Every detector runs through
# sweep_run ("Reporting a failing detector" below), so one that writes to stderr is NOT VERIFIED and never silent.
# $1 (optional): a file listing the paths to scan, one per line, relative to the root. When given, the sweep runs the same
# detectors over that change set only. The commit gate and the change-set review MUST pass the change set here
# (workflows/commit.md Phase 2), so no changed file is skipped because only the whole-project sweep was run. ERR-001 still reads the whole project.
project_safety_sweep() {
  # The detectors pass lists unquoted and rely on POSIX word splitting. zsh does not split
  # them, so every detector would receive one argument and check nothing while reporting
  # nothing (the M-75 failure). The sweep refuses to run under zsh instead of passing silently.
  if [ -n "${ZSH_VERSION:-}" ]; then
    echo "NOT VERIFIED SWEEP: run under POSIX sh, not zsh (word splitting differs; a sweep under zsh checks nothing). Invoke: sh -c '. <detectors> && project_safety_sweep <list>'"
    return 1
  fi
  command -v sweep_run >/dev/null 2>&1 || { echo "NOT VERIFIED SWEEP: sweep_run is not loaded (see 'Reporting a failing detector')"; return 1; }
  if [ -n "${1:-}" ]; then
    files=$(cat "$1")
  else
    files=$( (git ls-files --cached --others --exclude-standard 2>/dev/null) || (find . -type f | sed 's#^\./##') )
  fi
  files=$(printf '%s\n' "$files" | sed '/^$/d' | sweep_kept_paths)
  src=$(printf '%s\n' "$files" | sweep_source_paths)
  shells=$(printf '%s\n' "$files" | grep -E '\.(sh|bash|zsh)$')
  manifests=$(printf '%s\n' "$files" | grep -E '(^|/)(AndroidManifest\.xml|app\.json|app\.config\.(js|ts|json))$')
  nonbarrel=$(printf '%s\n' "$src" | grep -vE '(^|/)index\.(ts|tsx|js|jsx|mjs|cjs)$')
  mds=$(printf '%s\n' "$files" | grep -E '\.md$')
  decisions=$(printf '%s\n' "$files" | grep -E '(^|/)docs/decisions/.*\.md$')
  catalogs=$(printf '%s\n' "$files" | grep -E '\.md$' | grep -iE '(^|/)catalog[^/]*\.md$')
  contracts=$(printf '%s\n' "$files" | grep -E '\.md$' | grep -iE 'contract|contrato|api|error|docs/|readme|usage')
  workflows=$(printf '%s\n' "$files" | grep -E '\.(ya?ml)$')
  migrations=$(printf '%s\n' "$files" | migration_paths)
  tests=$(printf '%s\n' "$files" | grep -E '(\.test\.|\.spec\.|(^|/)(tests?|__tests__)/)')
  echo "SWEEP scanned: $(printf '%s\n' "$src" | sed '/^$/d' | wc -l | tr -d ' ') source files, $(printf '%s\n' "$shells" | sed '/^$/d' | wc -l | tr -d ' ') shell scripts, $(printf '%s\n' "$manifests" | sed '/^$/d' | wc -l | tr -d ' ') build manifests"
  echo "SWEEP excluded: node_modules, dist, build, .next, coverage, .git, and declaration files (*.d.ts)"
  sweep_run safe_timeout_check . $src
  sweep_run safe_cleartext_check . $src $shells $workflows
  sweep_run safe_bound_check . $shells $workflows
  sweep_run safe_endpoint_check . $src $shells
  sweep_run url_scheme_check . $src
  sweep_run id_encoding_check . $src
  sweep_run cache_partition_check . $src
  sweep_run signout_clear_check . $src
  sweep_run rejected_credential_check . $src
  sweep_run identity_source_check . $src
  sweep_run cors_debug_check . $src
  sweep_run upload_write_check . $src
  sweep_run backup_check . $manifests
  sweep_run dead_export_check . $nonbarrel
  sweep_run i18n_default_locale_check . $src
  sweep_run i18n_direction_check . $src
  sweep_run i18n_rtl_test_check . $src
  sweep_run i18n_copy_check . $src
  sweep_run a11y_live_region_check . $src
  sweep_run a11y_android_path_check . $src
  sweep_run platform_side_effect_check . $src
  for f in $src; do sweep_run dip_concrete_check . "$f"; done
  sweep_run artifact_path_check . $mds
  sweep_run evidence_claim_check . $mds
  sweep_run precondition_check . $mds
  sweep_run ci_presence_check .
  sweep_run node_drift_check .
  sweep_run dep_range_check .
  sweep_run pkg_peer_check .
  sweep_run verify_gen_check .
  sweep_run ws_root_check .
  sweep_run decision_record_check . $decisions
  sweep_run decision_citation_check . $decisions
  sweep_run claim_check . $mds $src
  sweep_run gate_claim_check . $mds
  sweep_run comment_claim_check . $src
  sweep_run comment_name_check . $src
  sweep_run client_identity_literal_check . $src
  sweep_run guarantee_entry_check . $mds
  sweep_run git_claim_check . "${BASE:-main}" $mds
  sweep_run consistency_check . $mds
  sweep_run error_model_check . $src
  sweep_run error_outcome_check . $src -- $tests -- $contracts
  sweep_run entry_point_check . $src -- $tests
  sweep_run runtime_floor_check . $src
  sweep_run decision_deviation_check . $decisions
  for d in $decisions; do sweep_run decision_field_check . "$d"; done
  for d in $decisions; do
    paths="$(grep -oE '`[^`]+`' "$d" | tr -d '`' |
        grep -E '^[A-Za-z0-9_./-]+\.(ts|tsx|js|jsx|mjs|cjs|md|sql|ya?ml|sh)$' | sort -u)"
    if [ -z "$paths" ]; then sweep_run decision_order_check . "$d" ""; fi
    for p in $paths; do sweep_run decision_order_check . "$d" "$p"; done
  done
  # FUNC-001 and TYPE-001 are run by the sweep, not only standalone (learning-cycle audit).
  sweep_run func001_scan "${BASE:-main}"
  changed_paths="$src" sweep_run type001_scan
  for g in $(if [ -n "$mds" ]; then grep -l '\.\./' $mds 2>/dev/null; fi | grep -E '(^|/)guias/|guide|scenario'); do
    sweep_run fixture_deviation_check . "$g" "${REPORT:-}"
  done
  sweep_run validation_order_check . $src
  sweep_run read_transaction_check . $src
  sweep_run db_runtime_ddl_check . $src
  sweep_run db_deploy_order_check . $migrations -- $tests
  sweep_run db_visibility_check . $migrations -- $tests
  sweep_run cache_decision_check . $src
  sweep_run db_schema_state_check . $src
  sweep_run index_coverage_check . $src $migrations
  sweep_run timer_hold_check . $tests
  sweep_run test_presence_check . $src -- $tests
  sweep_run bound_test_check . $src -- $tests
  sweep_run destructive_path_check . $src
  sweep_run parse_dereference_check . $src
  sweep_run srp_unit_check . $src
  sweep_run srp_workflow_check . $workflows
  for d in $decisions; do sweep_run srp_claim_check . "$d" $src $workflows; done
  sweep_run dup_helper_check . -- $src
  sweep_run dup_block_check . -- $shells $workflows
  sweep_run guard_test_check . $shells $workflows -- $tests
  sweep_run approval_citation_check . $mds
  sweep_run approval_binding_check . $workflows
  sweep_run artifact_ref_check . $workflows
  sweep_run import_effect_check . $src
  sweep_run exec_claim_check . $mds
  sweep_run gate_swallow_check . $workflows $shells
  sweep_run redaction_claim_check . $mds
  [ -n "$catalogs" ] && echo "NOT VERIFIED TRACE-001: a catalog is tracked; run trace_check . <catalog> <prefix> $mds with the catalog's requirement prefix" ||
    echo "NOT VERIFIED TRACE-001: no catalog is tracked, so no document-catalog link was checked"
  [ -n "$manifests" ] || echo "NOT VERIFIED M-61: no build manifest or app configuration is tracked, so backup is not verified"
  echo "NOT VERIFIED M-57 (downgrade): needs a base revision; run dependency_downgrade_check on the change set"
  echo "NOT VERIFIED COMMIT-001: needs a proposed commit group; run commit_group_closure_check on each group (workflows/commit.md Phase 11)"
  echo "NOT VERIFIED BEHAVIOR-001 (M-94): needs the base revision and the approved manifest; run test_title_removal_check in the commit gate"
  echo "NOT VERIFIED PREFLIGHT-001 (M-95): is a task-level check; run preflight_state_check before alignment"
}
```

### I18N-001 — Formatters take the locale; no default locale literal

**Scope limit (I18N-001 to I18N-004).** These detectors read TypeScript and
JavaScript, and the React Native layout they name. The native layouts (Android XML,
iOS storyboards and SwiftUI), Flutter, Angular and CSS direction, and the platform
catalogs are not read by these detectors: their direction and locale rules are
reviewed under Dimension 11 of `references/audit-pass-criteria.md`, and the verdict
for them is `NOT VERIFIED` for the detectors, never clean.

M-66. A formatter whose locale parameter has a default literal hides the
locale of its caller, and a locale-aware call with no locale argument uses the
runtime default, which is not the user's locale. A candidate is reported with
`file:line`; the reviewer confirms it. Test files are excluded.

```sh
# $1 = repository root; $2... = changed or tracked source files, relative to it.
i18n_default_locale_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*|*/testing/*) continue ;; esac
    # V3.17: slurp the file so a default locale on a continuation line is seen;
    # report the line that carries the locale token (a line-bound grep cannot).
    perl -0777 -ne 'while (/(?:[(,][\s]*)(locale[A-Za-z]*[\s]*(:[^=,)]*)?=[\s]*["\x27][a-z]{2}(?:-[A-Za-z]{2,4})?["\x27])/g) { my $lp=$-[1]; my $line=1+(substr($_,0,$lp)=~tr/\n//); my $ls=rindex($_,"\n",$lp-1)+1; my $le=index($_,"\n",$lp); $le=length($_) if $le<0; print "$line:".substr($_,$ls,$le-$ls)."\n"; }' "$root/$f" 2>/dev/null |
      sed "s#^#FAIL I18N-001: $f:#; s#\$#  (formatter parameter with a default locale literal, M-66)#"
    grep -nE "toLocale(Date|Time)?String\(\)|Intl\.(NumberFormat|DateTimeFormat|PluralRules|RelativeTimeFormat)\(\)" "$root/$f" 2>/dev/null |
      sed "s#^#FAIL I18N-001: $f:#; s#\$#  (locale-aware call with no locale argument, M-66)#"
  done
}
```

### I18N-002 — No literal direction in a project that supports RTL

M-66: every direction-dependent unit resolves its layout direction from the active
direction. The project supports RTL when the layout configuration says so. Under
that condition a literal `flexDirection` row, a literal `left` or `right`
offset, or a literal margin or padding side is a candidate: it relies on
automatic mirroring, which React Native disables with `allowRTL(false)`. The
reviewer confirms each candidate and reads the resolver the unit uses.

```sh
# $1 = repository root; $2... = changed or tracked source files, relative to it.
rtl_project() {
  # Android declares the manifest attribute as `android:supportsRtl` (lower-case l).
  # Include both spellings so an Android-only RTL project is not silently skipped.
  (cd "$1" && grep -rlE "allowRTL|forceRTL|I18nManager|supportsRTL|supportsRtl|dir=\"rtl\"" \
    --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' \
    --include='*.xml' --include='*.html' --include='*.json' \
    --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build . 2>/dev/null | head -n 1)
}

i18n_direction_check() {
  root="$1"; shift
  [ -n "$(rtl_project "$root")" ] || return 0
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*|*/testing/*) continue ;; esac
    grep -nE "flexDirection:[[:space:]]*[\"']row(-reverse)?[\"']|(margin|padding)(Left|Right)[[:space:]]*:|[[:space:]](left|right):[[:space:]]*[-0-9\"']" "$root/$f" 2>/dev/null |
      sed "s#^#FAIL I18N-002: $f:#; s#\$#  (literal direction in a project that supports RTL, M-66)#"
  done
}
```

### I18N-003 — A UI unit has an RTL assertion in its own test

M-66 and the per-unit coverage rule of `skills/internationalization/SKILL.md`.
In a project that supports RTL, every changed UI unit must have a test next to it
that names an RTL locale (`'ar'`, `rtl`, or `RTL`). A unit with a literal direction
is `FAIL`: it is direction-dependent by its own code. Any other changed UI unit is
`NOT VERIFIED`, because a screen can render a direction-dependent child without a
literal of its own; the reviewer either adds the assertion or records why the unit
renders no direction. A unit with no test is reported too, so the gap is never silent. A literal direction
stays `FAIL` even when the test names an RTL locale: the assertion does not cancel a
literal direction written in the unit's own code (V3.24). The check reads the presence
of the locale in the test; the reviewer confirms that the assertion renders the unit.

```sh
# $1 = repository root; $2... = changed or tracked source files, relative to it.
i18n_rtl_test_check() {
  root="$1"; shift
  [ -n "$(rtl_project "$root")" ] || return 0
  for f in "$@"; do
    case "$f" in *.tsx|*.jsx) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*|*/testing/*) continue ;; esac
    if grep -qE "flexDirection:[[:space:]]*[\"']row|(margin|padding)(Left|Right)[[:space:]]*:|[[:space:]](left|right):[[:space:]]*[-0-9\"']" "$root/$f" 2>/dev/null; then
      verdict="FAIL"
      reason="a literal direction in this unit, so it is direction-dependent"
    else
      verdict="NOT VERIFIED"
      reason="a changed UI unit that may render a direction-dependent child; the reviewer confirms it renders no direction, or adds the assertion"
    fi
    dir="$(dirname "$root/$f")"
    name="$(basename "${f%.*}")"
    tests="$(find "$dir" -maxdepth 1 \( -name "$name.test.*" -o -name "$name.spec.*" \) 2>/dev/null)"
    if [ -z "$tests" ]; then
      echo "$verdict I18N-003: $f:1: no test, so no RTL assertion exists: $reason (M-66)"
      continue
    fi
    printf '%s\n' "$tests" | while IFS= read -r t; do
      if grep -qE "'ar'|\"ar\"|rtl|RTL" "$t" 2>/dev/null; then
        # V3.24: a literal direction is FAIL by its own code (see the mandate
        # above); an RTL assertion in the test does not cancel that literal.
        # Emit the computed FAIL instead of silently dropping it.
        [ "$verdict" = "FAIL" ] &&
          echo "$verdict I18N-003: $f:1: $reason even though its test ${t#"$root"/} names an RTL locale (M-66)"
      else
        echo "$verdict I18N-003: $f:1: its test ${t#"$root"/} names no RTL locale: $reason (M-66)"
      fi
    done
  done
}
```

### I18N-004 — Hardcoded sentences in user-facing copy (candidates)

Notification, push, email, and banner copy reaches the user as text, so an
English sentence built in a service is a hardcoded string (M-66). The check
reports candidate sentences in those files for review: two capitalized or
lowercase words in quotes, not inside a translation call. A reviewer confirms
each candidate before it is reported as a defect or as a finding.

```sh
# $1 = repository root; $2... = changed or tracked source files, relative to it.
i18n_copy_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*|*/testing/*) continue ;; esac
    case "$f" in *notification*|*push*|*email*|*mail*|*sms*|*banner*) ;; *) continue ;; esac
    grep -nE "[\"'\`][A-Z][a-z]+ [a-z]+" "$root/$f" 2>/dev/null |
      grep -vE "t\(|i18n|translate" |
      sed "s#^#FAIL I18N-004: $f:#; s#\$#  (candidate hardcoded sentence in user-facing copy, reviewer confirms, M-66)#"
  done
}
```

### CONSUME-001 — A changed unit does not consume a pre-existing i18n defect

M-67. The change set is the list of files it creates or modifies. A changed unit
that imports a relative module outside that list inherits the defect of that
module: the consumed unit is part of the change set, so the consumer is reported
with both lines. The check resolves each relative import of a changed source
file to its target and reports the defects of the target that the detectors
above define: a default locale literal, a literal row direction in a project that
supports RTL, and a hardcoded sentence in notification copy. A target that is in
the change set is not reported here, because its own detector reports it. An aliased
import (`from "@/..."`) is not resolved by this check: the check reports it as
`NOT VERIFIED`, never as clean.

```sh
# $1 = repository root; $2... = changed source files, relative to it. It uses
# rtl_project from the I18N-002 block.
consumed_defect_check() {
  root="$1"; shift
  rootabs="$(cd "$root" && pwd)"
  changed="$(printf '%s\n' "$@")"
  rtl="$(rtl_project "$root")"
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*|*/testing/*) continue ;; esac
    grep -nE "from [\"']@/" "$rootabs/$f" 2>/dev/null |
      sed "s#^#NOT VERIFIED CONSUME-001: $f:#; s#\$#  (an aliased import is not resolved by this check: review its target, M-67)#"
    dir="$(dirname "$rootabs/$f")"
    grep -nE "from [\"']\.[^\"']*[\"']" "$rootabs/$f" 2>/dev/null |
      while IFS= read -r line; do
        lineno="${line%%:*}"
        spec="$(printf '%s' "$line" | sed -E "s/^[^:]*:.*from [\"']([^\"']*)[\"'].*$/\1/")"
        d="$(cd "$dir" && cd "$(dirname "$spec")" 2>/dev/null && pwd)" || continue
        b="$d/$(basename "$spec")"
        target=""
        for c in "$b.tsx" "$b.ts" "$b.jsx" "$b.js" "$b/index.tsx" "$b/index.ts"; do
          [ -f "$c" ] && { target="$c"; break; }
        done
        [ -n "$target" ] || continue
        rel="${target#"$rootabs"/}"
        printf '%s\n' "$changed" | grep -qxF "$rel" && continue
        defect=""
        # V3.17: slurp so a continuation-line default locale is seen; keep the
        # first hit's line number in the report.
        hit="$(perl -0777 -ne 'while (/(?:[(,][\s]*)(locale[A-Za-z]*[\s]*(:[^=,)]*)?=[\s]*["\x27][a-z]{2})/g) { my $lp=$-[1]; my $line=1+(substr($_,0,$lp)=~tr/\n//); my $ls=rindex($_,"\n",$lp-1)+1; my $le=index($_,"\n",$lp); $le=length($_) if $le<0; print "$line:".substr($_,$ls,$le-$ls)."\n"; }' "$target" 2>/dev/null | head -n 1)"
        [ -n "$hit" ] && defect="a default locale literal at $rel:${hit%%:*}"
        if [ -z "$defect" ] && [ -n "$rtl" ]; then
          hit="$(grep -nE "flexDirection:[[:space:]]*[\"']row(-reverse)?[\"']" "$target" 2>/dev/null | head -n 1)"
          [ -n "$hit" ] && defect="a literal row direction at $rel:${hit%%:*}"
        fi
        if [ -z "$defect" ]; then
          case "$rel" in *notification*|*push*|*banner*)
            hit="$(grep -nE "[\"'\`][A-Z][a-z]+ [a-z]+" "$target" 2>/dev/null | grep -vE "t\(|i18n|translate" | head -n 1)"
            [ -n "$hit" ] && defect="a hardcoded sentence in user-facing copy at $rel:${hit%%:*}" ;;
          esac
        fi
        [ -n "$defect" ] && printf 'FAIL CONSUME-001: %s:%s: imports %s, which carries %s (M-67)\n' "$f" "$lineno" "$spec" "$defect"
      done
  done
}
```

### DEC-001 — A decision record names its patterns and the five SOLID rows

M-50 and M-45: its record is in the change set and names its patterns. M-78: an SRP row names the unit and each responsibility it keeps with `file:line`, and a selected pattern names at least two consumers with `file:line`. A record in
the project's records convention, or in `docs/decisions/`, that selects design
patterns must contain the pattern table
(`| Pattern |`) and exactly one SOLID row per principle, each with a status of
`APPLIES`, `PRESERVED`, or `NOT APPLICABLE`. A count alone fails. The form is
the one in `references/design-patterns.md` ("Presentation Record").

```sh
# $1 = repository root; $2... = decision records (markdown), relative to it.
decision_record_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    grep -qiE "pattern|patr" "$root/$f" 2>/dev/null || continue
    if ! grep -qE "^\| *Pattern *\|" "$root/$f" 2>/dev/null &&
       ! grep -qiE "Design patterns: *0 selected" "$root/$f" 2>/dev/null; then
      echo "FAIL DEC-001: $f:1: no pattern table names the selected patterns (M-50, M-45)"
    fi
    for p in SRP OCP LSP ISP DIP; do
      row="$(grep -E "^\| *$p *\|" "$root/$f" 2>/dev/null | head -n 1)"
      if [ -z "$row" ]; then
        echo "FAIL DEC-001: $f:1: no SOLID row for $p (M-50, M-45)"
      elif ! printf '%s\n' "$row" | grep -qE "APPLIES|PRESERVED|NOT APPLICABLE"; then
        echo "FAIL DEC-001: $f: the SOLID row for $p has no status (M-50, M-45)"
      fi
    done
    # M-78: the SRP row cites the unit and its responsibilities with file:line.
    srp="$(grep -E "^\| *SRP *\|" "$root/$f" 2>/dev/null | head -n 1)"
    if [ -n "$srp" ] && ! printf '%s\n' "$srp" | grep -qE '[A-Za-z0-9_./-]+\.[A-Za-z0-9]+:[0-9]+'; then
      echo "FAIL DEC-001: $f: the SRP row cites no file:line for its unit (M-78)"
    fi
    # M-78: every pattern row names at least two consumers with file:line.
    awk '/^\| *Pattern *\|/{on=1; next} on && /^\|[-| :]*\|$/{next} on && /^\|/{print NR": "$0; next} {on=0}' "$root/$f" |
    while IFS= read -r prow; do
      refs="$(printf '%s\n' "$prow" | grep -oE '[A-Za-z0-9_./-]+\.[A-Za-z0-9]+:[0-9]+' | wc -l | tr -d ' ')"
      [ "$refs" -ge 2 ] ||
        echo "FAIL DEC-001: $f: a pattern row names $refs consumer(s) with file:line, two are required (M-78): ${prow%%:*}"
    done
    # M-96: a DIP row that claims APPLIES or PRESERVED is contradicted by any DIP-001 finding
    # in the source tree. The record states the composition root; the concrete imports decide.
    dip_row="$(grep -E "^\| *DIP *\|" "$root/$f" 2>/dev/null | head -n 1)"
    # M-107: a DIP row that claims APPLIES or PRESERVED cites the composition root with file:line.
    if printf '%s\n' "$dip_row" | grep -qE "APPLIES|PRESERVED" &&
       ! printf '%s\n' "$dip_row" | grep -qE '[A-Za-z0-9_./-]+\.[A-Za-z0-9]+:[0-9]+'; then
      echo "FAIL DEC-001: $f: the DIP row claims APPLIES or PRESERVED and cites no file:line for the composition root (M-107)"
    fi
    if printf '%s\n' "$dip_row" | grep -qE "APPLIES|PRESERVED"; then
      dip_hits="$(cd "$root" && find . -type f \( -name '*.ts' -o -name '*.tsx' -o -name '*.js' -o -name '*.jsx' -o -name '*.mjs' -o -name '*.cjs' \) -not -path '*/node_modules/*' -not -path '*/dist/*' -not -path '*/build/*' | sed 's#^\./##' | while IFS= read -r src; do dip_concrete_check . "$src"; done)"
      if [ -n "$dip_hits" ]; then
        count="$(printf '%s\n' "$dip_hits" | wc -l | tr -d ' ')"
        first="$(printf '%s\n' "$dip_hits" | head -n 1)"
        echo "FAIL DEC-001: $f:1: the DIP row claims a status that DIP-001 contradicts: $count concrete import(s), first: $first (M-96)"
      fi
    fi
  done
}
```

M-78 is checked on the record as written. A pattern row that names a single consumer is a `FAIL`, and the reviewer also confirms that the second consumer exists in the change set or the sweep, not only in the text.

### CLAIM-001 — Universal, exclusive, and artifact claims are enumerated first

M-68: a claim that is verified before it is kept. A README, document, or comment that says `only`, `every`, `each`, `all`,
or the equivalent (`solo`, `único`, `cada`, `todos`), or that cites a
screenshot, capture, log, or image, makes a claim that must be checked against
the repository before it is kept. The check cannot decide a claim, so every
match is reported as `NOT VERIFIED` with its line: the verifier enumerates every element of the
scope with a search, or confirms that the artifact exists, and cites the result.

A correction to a claim is searched across the change set and the sweep: a surviving
occurrence is a finding, even when the test or the contract was already corrected (M-75).

M-65 extends the same rule to two claims the check cannot decide from text: a
**performance claim** (`faster`, `más rápido`, `speeds up`) needs a before-and-after
measurement of the named query, and a **technical property** (`covering index`,
`index-only`, `constant time`) needs the query plan or the code that decides it. Both
are `NOT VERIFIED` with their line until the evidence is cited. The sweep reads the
source comments as well as the documents (`project_safety_sweep` passes `$src` to
`claim_check`). A name such as `EVIDENCE-001` or `x_evidence` is no cited artifact.

```sh
# $1 = repository root; $2... = documents or source files, relative to it.
# Prints "LINE:TEXT" for the prose the claim rule reads: the comments of a source file,
# and the whole text of a document or script. Code is not prose: a call such as
# `.all(` is not a universal claim (M-68 scopes CLAIM-001 to documents and comments).
claim_text() {
  case "$1" in
    *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs)
      awk '{ l = $0; if (match(l, /\/\/.*$/)) print NR ":" substr(l, RSTART); else if (l ~ /^[ \t]*(\/\*|\*)/) print NR ":" l }' "$1" ;;
    *) awk '{ print NR ":" $0 }' "$1" ;;
  esac
}

claim_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md|*.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.sh) ;; *) continue ;; esac
    claim_text "$root/$f" | grep -Ei "(^|[^A-Za-z])(only|every|each|all|always|never|solo|todos|todas|cada|único|unico|siempre|nunca)([^A-Za-z]|$)" |
      sed "s#^#NOT VERIFIED CLAIM-001: $f:#; s#\$#  (universal or exclusive claim: enumerate its scope before keeping it, M-68)#"
    claim_text "$root/$f" | grep -Ei "capturas?|screenshots?|\.png|\.jpe?g|\.gif|(^|[^A-Za-z0-9_])(evidence|evidencia)(\$|[^A-Za-z0-9_-]|-(\$|[^0-9]))" |
      sed "s#^#NOT VERIFIED CLAIM-001: $f:#; s#\$#  (claim that cites an artifact: confirm the artifact is in the repository, M-68)#"
    claim_text "$root/$f" | grep -Ei "order-safe|order safe|either order|any deployment order|both directions|ambas direcciones|cualquier orden|en ambos sentidos|keeps working|still (works|serves|reads)|(previous|old|older|prior|legacy) (release|version|instance|build|schema)[^.]*(keeps|continues|still)[[:space:]]+(working|serving|reading|running)|(versi[oó]n|release) anterior[^.]*sigue[[:space:]]+(funcionando|operando|sirviendo|leyendo)|sigue funcionando" |
      sed "s#^#NOT VERIFIED CLAIM-001: $f:#; s#\$#  (compatibility claim: keep it only with a test that executes each deployment order, M-69)#"
    claim_text "$root/$f" | grep -Ei "(^|[^A-Za-z])(faster|más rápid[oa]s?|speed(s|ed)? up|accelerat(es|ed|e))([^A-Za-z]|$)" |
      sed "s#^#NOT VERIFIED CLAIM-001: $f:#; s#\$#  (performance claim: cite the before and after measurement of the named query, M-65)#"
    claim_text "$root/$f" | grep -Ei "(^|[^A-Za-z])(expensive|costly|cheaper|slower|cheap|lo caro|caro|costos[oa]s?|barat[oa]s?|más lent[oa]s?|lent[oa]s?)([^A-Za-z]|$)" |
      sed "s#^#NOT VERIFIED CLAIM-001: $f:#; s#\$#  (cost or speed claim: cite the measurement of the named operation, M-65)#"
    claim_text "$root/$f" | grep -Ei "covering index|index[- ]only|índice (cubriente|de cobertura)|constant[- ]time|tiempo constante|O\(1\)|O\(log n\)" |
      sed "s#^#NOT VERIFIED CLAIM-001: $f:#; s#\$#  (technical property claim: cite the query plan or the code that decides it, M-65)#"
  done
}

# M-119 (external audit F-5): a claim that a gate, pipeline, or contract was demonstrated to reject or detect a
# violation is kept only with a versioned test that injects that violation. A one-off run, a log, or a manual
# reproduction is not that test. The claim is read in a window of two lines; the window must cite a path with
# the shape of a test file. The detector does not open that path: the reviewer confirms that it exists, is
# tracked, and injects the violation, and a claim without a cited path is NOT VERIFIED.
# $1 = repository root; $2... = documents, relative to it.
gate_claim_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk -v f="$f" '
      { n++; L[n] = $0 }
      END {
        for (i = 1; i <= n; i++) {
          # Narrow on purpose: a demonstration verb, a rejection verb, and a gate noun in the same line. Words such as
          # "workflow" or "contract" alone describe the system and would flag every document about it.
          lo = tolower(L[i])
          if (lo !~ /(^|[^a-z])(demostr|demonstrat|comprob[oa]d[oa]|prob[oa]d[oa]|proved|proven([^a-z]|$)|shows that|evidencia de que|evidence that)|muestra que/) continue
          if (lo !~ /(rompe|rompi|rechaz|bloque|falla|fail|reject|block|breaks|detect|catch)/) continue
          if (lo !~ /((^|[^a-z])gate(s|d)?([^a-z]|$)|pipeline|pipel|compuerta|mismatch|(^|[^a-z])ci([^a-z]|$))/) continue
          win = ""
          for (j = i - 2; j <= i + 2; j++) if (j >= 1 && j <= n) win = win " " L[j]
          if (win ~ /[A-Za-z0-9_\/.-]+\.(test|spec)\.[A-Za-z]+|tests\/[A-Za-z0-9_\/.-]+/) continue
          print "NOT VERIFIED CLAIM-001: " f ":" i ": a claim that a gate, pipeline, or contract was demonstrated cites no versioned test that injects the violation; a one-off run is not that test (M-119)"
        }
      }' "$root/$f"
  done
}
```

### ERR-001 — A module raises its failures through its typed error class

M-81: a failure raised from a module uses the module's typed error class, never a
generic `Error`, unless the project has no error model and that is stated. A
project has an error model when a non-test source file in **any folder** declares a
class that extends `Error`. Once it does, a bare `new Error(` or `throw Error(` in
any source file of the project is a `FAIL` with its line, because the caller can no
longer tell the project's failures apart from a programming error.

**Scope.** The error model is read from the whole project, not from the folder of the
file under review. The earlier folder-local reading let a module with no error file
in its own folder escape the rule even when the project declared a typed error class
elsewhere; that reading is retired (M-81). The detector reads the whole project for
the typed class, and reads the source files of the change set and the sweep for the
generic error. A `new Error(` in a comment is a candidate: the reviewer confirms each
match before reporting it.

```sh
# $1 = repository root; $2... = source files, relative to it.
error_model_check() {
  root="$1"; shift
  typed="$(grep -rlE 'class[[:space:]]+[A-Za-z0-9_]+[[:space:]]+extends[[:space:]]+Error' "$root" \
    --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' --include='*.mjs' --include='*.cjs' \
    --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build --exclude-dir=.git --exclude-dir=coverage 2>/dev/null |
    grep -vE '\.(test|spec)\.|/(tests?|__tests__|testing)/' | head -n 1)"
  [ -n "$typed" ] || return 0
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/test/*|*/tests/*|*__tests__*|*/testing/*) continue ;; esac
    grep -nE '(new|throw)[[:space:]]+Error[[:space:]]*\(' "$root/$f" 2>/dev/null |
      sed "s#^#FAIL ERR-001: $f:#; s#\$#  (generic Error in a project with a typed error class: raise the typed error, M-81)#"
  done
}
```

### ERR-002 and ERR-003 — Error codes are declared and tested in both directions

M-118: each error branch and each exit code is covered on its own. A code emitted from several sites is
checked per site (`NOT VERIFIED` until the test references reach the number of sites), and an exit code the
entry point sets is asserted by a test that invokes it (`ENTRY-001`).

M-77: every error code a boundary emits is declared in the contract that names it
(`ERR-003`), and every error code a contract declares has an executing test that
asserts it (`ERR-002`). The codes are the upper-snake identifiers that a source file
quotes as a literal, and the identifiers a contract document states on a line that
names an error, a failure, or an exit. `ERR-002` is the documented-but-untested
case: an implemented and documented code that no test names. `ERR-003` is the
emitted-but-undeclared case, where a literal in the source is absent from every
contract. Both are candidates: the reviewer confirms that a literal is an error code
and not a configuration key before reporting it.

```sh
# $1 = repository root; $2... = source files; then `--`; then test files; then `--`; then contract documents. All relative to root.
error_outcome_check() {
  root="$1"; shift
  srcs=""; tests=""; docs=""; mode=src
  for a in "$@"; do
    if [ "$a" = "--" ]; then
      if [ "$mode" = src ]; then mode=tests; else mode=docs; fi
      continue
    fi
    case "$mode" in
      src) srcs="$srcs$a
" ;;
      tests) tests="$tests$a
" ;;
      docs) docs="$docs$a
" ;;
    esac
  done
  code_re='[A-Z][A-Z0-9]*(_[A-Z0-9]+)+'
  # Codes named by any test file.
  tested="$(printf '%s' "$tests" | while IFS= read -r t; do
    [ -n "$t" ] && [ -f "$root/$t" ] && grep -ohE "$code_re" "$root/$t"
  done | sort -u)"
  # Documented codes: file:line:CODE, backticked, on a line that names an error, a failure, or an exit.
  documented="$(printf '%s' "$docs" | while IFS= read -r d; do
    [ -n "$d" ] && [ -f "$root/$d" ] || continue
    awk -v f="$d" '{ line = $0; if (tolower(line) ~ /error|fail|exit/) {
      while (match(line, /`[A-Z][A-Z0-9]*(_[A-Z0-9]+)+`/)) {
        print f ":" NR ":" substr(line, RSTART + 1, RLENGTH - 2); line = substr(line, RSTART + RLENGTH) } } }' "$root/$d"
  done)"
  # Emitted codes: file:line:CODE, quoted as a literal in a source file.
  emitted="$(printf '%s' "$srcs" | while IFS= read -r s; do
    [ -n "$s" ] && [ -f "$root/$s" ] || continue
    grep -noE "[\"'\`][A-Z][A-Z0-9]*(_[A-Z0-9]+)+[\"'\`: ]" "$root/$s" | tr -d "\"'\`" | sed -E 's/[: ]$//' | sed "s#^#$s:#"
  done)"
  dcodes="$(printf '%s\n' "$documented" | awk -F: 'NF { print $3 }' | sort -u)"
  printf '%s\n' "$emitted" | while IFS= read -r e; do
    [ -n "$e" ] || continue
    c="${e##*:}"
    printf '%s\n' "$dcodes" | grep -qx "$c" ||
      echo "FAIL ERR-003: ${e%:*}: error code $c is emitted and no contract declares it (candidate: confirm it is an error code, M-77)"
  done
  # M-118: a code emitted from several sites is covered per site. One test line that names the
  # code does not prove that each condition is tested, so the code stays NOT VERIFIED until the
  # test references reach the number of sites or the branch coverage of the emitting file is cited.
  printf '%s\n' "$emitted" | awk -F: 'NF { if (!($3 in first)) first[$3] = $1 ":" $2; sites[$3]++ }
    END { for (c in sites) if (sites[c] > 1) print c, sites[c], first[c] }' | while read -r c k where; do
    m="$(printf '%s' "$tests" | while IFS= read -r t; do
      [ -n "$t" ] && [ -f "$root/$t" ] && grep -c -- "$c" "$root/$t"
    done | awk '{ s += $1 } END { print s + 0 }')"
    [ "$m" -ge "$k" ] ||
      echo "NOT VERIFIED ERR-002: ${where%:*}:${where##*:}: error code $c is emitted from $k sites and named by $m test line(s); each condition needs its own test or the branch coverage of this file (M-118)"
  done
  printf '%s\n' "$documented" | while IFS= read -r d; do
    [ -n "$d" ] || continue
    c="${d##*:}"
    case "$c" in
      NO_ACTION|USE_EXISTING) [ -f "$root/workflows/self-learning.md" ] && continue ;; # Skill Gate outputs
      AI_ENGINEERING_*) continue ;; # environment variables of this system
    esac
    printf '%s\n' "$tested" | grep -qx "$c" ||
      echo "FAIL ERR-002: ${d%:*}: documented error code $c has no executing test (M-77)"
  done
  # F-4 (external audit, M-118): an error branch is named by a lowercase discriminant (kind, reason, errorKind,
  # failure), not by an upper-snake code, so the code detector above never reads it. Each such literal in a source
  # file needs a test that names it; a literal no test names is a FAIL of the branch (a candidate: the reviewer
  # confirms that the literal is an error branch and not a configuration value).
  kinds="$(printf '%s' "$srcs" | grep -vE '\.(test|spec)\.|/tests/|/test/|__tests__' | while IFS= read -r s; do
    [ -n "$s" ] && [ -f "$root/$s" ] || continue
    (cd "$root" && perl -0777 -ne 'while (/\b(?:kind|reason|errorKind|failure)\s*:\s*["\x27]([a-z][a-z_]*)["\x27]/g) { my $k = $1; my $p = $-[0]; my $from = $p > 300 ? $p - 300 : 0; my $ln = 1 + (substr($_, 0, $p) =~ tr/\n//); my $win = substr($_, $from, $p - $from + length($&)); print "$ARGV:$ln:$k\n" if $win =~ /error|fail|reject|throw|ok\s*:\s*false|unauthor|unexpected/i }' "$s")
  done | sort -u)"
  printf '%s\n' "$kinds" | while IFS=: read -r kf kl kk; do
    [ -n "$kk" ] || continue
    kt=0
    kt="$(printf '%s' "$tests" | while IFS= read -r t; do
      [ -n "$t" ] && [ -f "$root/$t" ] && grep -cE "[\"']$kk[\"']" "$root/$t"
    done | awk '{ s += $1 } END { print s + 0 }')"
    [ "$kt" -ge 1 ] ||
      echo "FAIL ERR-002: $kf:$kl: error branch '$kk' is handled by the source and no test names it (M-118; candidate: confirm it is an error branch)"
  done
  # External audit (F4, M-77, M-118): a documented error outcome that is not an upper-snake code, an exit
  # status named in prose, or an error envelope shape is still an outcome. Each one needs an executing test.
  # Limit: an exit list written as "Exit codes: 0 …, 1 …, 2 …" is read for its first code only.
  printf '%s' "$docs" | while IFS= read -r d; do
    [ -n "$d" ] && [ -f "$root/$d" ] || continue
    # A-4 (external audit): the match is case-insensitive and reads the Spanish forms, so "Exit codes: 1"
    # and "Código de salida 1" are documented outcomes, not silently skipped.
    grep -noiE '(exit[a-z]*( code[s]?)?:? *[0-9]+|c[^ ]{1,2}digos? de salida:? *[0-9]+|estado de salida:? *[0-9]+|sale con [0-9]+|salir con [0-9]+|exits? [0-9]+)' "$root/$d" |
    while IFS= read -r hit; do
      n="$(printf '%s' "$hit" | grep -oE '[0-9]+$')"
      [ -n "$n" ] || continue
      ok="$(printf '%s' "$tests" | while IFS= read -r t; do
        [ -n "$t" ] && [ -f "$root/$t" ] || continue
        grep -vE '^[[:space:]]*(test|it|describe)\(' "$root/$t" 2>/dev/null |
          grep -E "(status|exitCode|[Ee]xit|code)[^;]*(^|[^0-9])$n([^0-9]|\$)|(^|[^0-9])$n([^0-9]|\$)[^;]*(status|exitCode|[Ee]xit)"
      done | head -1)"
      [ -n "$ok" ] || echo "FAIL ERR-002: $d:${hit%%:*}: documented exit status $n has no executing test that asserts it (M-77, M-118)"
    done
    envl="$(grep -nE '"error" *: *\{|\{"error"|\{ *error *:' "$root/$d" | head -1 | cut -d: -f1)"
    if [ -n "$envl" ]; then
      ok="$(printf '%s' "$tests" | while IFS= read -r t; do
        [ -n "$t" ] && [ -f "$root/$t" ] || continue
        grep -E 'expect\(.*error|error.*(toEqual|toMatch|toBe|toHaveProperty|toMatchObject)|\.error' "$root/$t" 2>/dev/null
      done | head -1)"
      [ -n "$ok" ] || echo "FAIL ERR-002: $d:$envl: the documented error envelope has no executing test that asserts its error key (M-77, M-118)"
    fi
  done
}
```

### ENTRY-001 — A project entry point is tested through its real invocation

M-82: a project's entry point (a command-line program, a `bin` script, or a process
`main`) is tested through its real invocation, by a test that runs it, and the exit
status of each documented code is asserted. The detector
identifies an entry point by a `process.argv` read. When the entry point also sets
an exit status (`process.exit` or `process.exitCode`), a test that names it must
assert that status. A test that imports a helper from the entry point's folder does
not name the entry point, so it does not satisfy the rule.

**Scope limit.** The detector proves that a test names the entry point in a quoted
path or module specifier and that the test asserts a status. It does not prove that
each documented flag or argument error has its own case; the reviewer maps the
documented exit codes to the test cases.

```sh
# $1 = repository root; $2... = source files; then `--`; then test files. Relative to root.
entry_point_check() {
  root="$1"; shift
  srcs=""; tests=""; mode=src
  for a in "$@"; do
    if [ "$a" = "--" ]; then mode=tests; continue; fi
    if [ "$mode" = src ]; then srcs="$srcs$a
"; else tests="$tests$a
"; fi
  done
  printf '%s' "$srcs" | while IFS= read -r f; do
    [ -n "$f" ] && [ -f "$root/$f" ] || continue
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/test/*|*/tests/*|*__tests__*|*/testing/*) continue ;; esac
    base="$(basename "$f")"; base="${base%.*}"
    # A-4 (external audit): an exit-status mapper (a file named for exit) sets codes for the
    # entry point that calls it, so it is checked even when it does not read process.argv itself.
    # A-4 (external audit): the name alone is not a signal; the file must be named for exit AND return a code literal.
    grep -qE 'process\.argv' "$root/$f" || { case "$base" in *[Ee]xit*) ;; *) continue ;; esac; grep -qE 'return [0-9]+' "$root/$f" || continue; }
    invokers="$(printf '%s' "$tests" | while IFS= read -r t; do
      [ -n "$t" ] && [ -f "$root/$t" ] || continue
      grep -qE "['\"/]$base(\.[a-z]+)?['\"]" "$root/$t" && printf '%s\n' "$t"
    done)"
    if [ -z "$invokers" ]; then
      echo "FAIL ENTRY-001: $f:1: an entry point that no test invokes through its real invocation (M-82)"
      continue
    fi
    # A-4 (external audit): a code returned by an exit-status mapper (`return 1` in a file named for
    # exit or status) is a code the entry point sets, so the file is checked even with no process.exit.
    grep -qE 'process\.exit|exitCode *=' "$root/$f" || { case "$base" in *[Ee]xit*) ;; *) continue ;; esac; grep -qE 'return [0-9]+' "$root/$f" || continue; }
    asserted="$(printf '%s\n' "$invokers" | while IFS= read -r t; do
      grep -lE 'exitCode|\.status|[Ee]xit' "$root/$t" 2>/dev/null
    done)"
    [ -n "$asserted" ] || echo "FAIL ENTRY-001: $f:1: the entry point sets an exit status and no test that invokes it asserts one (M-82)"
    # M-118: each exit code the entry point can set is asserted by a test that invokes it. The codes
    # are the literals it passes to process.exit or assigns to exitCode, and every constant the file
    # declares as EXIT_NAME = N (a returned constant reaches process.exit through a function). A test
    # asserts a code by its literal or by the constant's name, never by a test title.
    decl="$(grep -oE 'EXIT_[A-Z_]+ *= *[0-9]+' "$root/$f" | sed -E 's/ *= */=/')"
    # A case statement is kept outside the command substitution: its `)` would close the `$(`.
    retcodes=""
    case "$base" in *[Ee]xit*) retcodes="$(grep -oE 'return [0-9]+' "$root/$f" | grep -oE '[0-9]+$')" ;; esac
    codes="$( { grep -oE '(process\.exit\(|exitCode *= *)[0-9]+' "$root/$f" | grep -oE '[0-9]+$';
      printf '%s\n' "$decl" | grep -oE '[0-9]+$'; printf '%s\n' "$retcodes"; } | sed '/^$/d' | sort -u)"
    for n in $codes; do
      names="$(printf '%s\n' "$decl" | awk -F= -v n="$n" '$2 == n { print $1 }' | tr '\n' '|' | sed 's/|$//')"
      tok="(^|[^0-9])$n([^0-9]|\$)"
      [ -n "$names" ] && tok="$tok|$names"
      ok="$(printf '%s\n' "$invokers" | while IFS= read -r t; do
        grep -vE '^[[:space:]]*(test|it|describe)\(' "$root/$t" 2>/dev/null |
          grep -E "(status|exitCode|[Ee]xit|code)[^;]*($tok)|($tok)[^;]*(status|exitCode|[Ee]xit)"
      done)"
      [ -n "$ok" ] || echo "FAIL ENTRY-001: $f:1: exit code $n is set by the entry point and no test that invokes it asserts $n (M-118)"
    done
  done
}
```

### VAL-001 — An input is validated before a resource is opened

M-83: input is validated before any side effect. An entry point validates its
arguments before it opens a file, a connection, a database, or a network resource, so
a rejected invocation leaves no artifact. Within
an entry point file, the detector reads the first resource-opening call and the first
validator call. An opening that comes before the first validator is a `FAIL` at the
opening line. An entry point whose validator is not in the same file cannot be
ordered by this detector, so every opening in it is a `NOT VERIFIED` candidate until
the reviewer traces the validator's call.

```sh
# $1 = repository root; $2... = source files, relative to it.
validation_order_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/test/*|*/tests/*|*__tests__*|*/testing/*) continue ;; esac
    grep -qE 'process\.argv' "$root/$f" || continue
    open="$(grep -nE 'new (Sqlite|Database|Pool|Client)|createConnection\(|openDatabase\(|createWriteStream\(|open(Sync)?\(|mkdirSync\(|writeFileSync\(|create[A-Za-z]*Adapter\(' "$root/$f" | head -n 1)"
    [ -n "$open" ] || continue
    val="$(grep -nE '(parse|validate|assert|isValid)[A-Za-z]*\(' "$root/$f" | head -n 1)"
    openline="${open%%:*}"
    if [ -n "$val" ] && [ "$openline" -lt "${val%%:*}" ]; then
      echo "FAIL VAL-001: $f:$openline: a resource is opened before the input is validated at line ${val%%:*} (M-83)"
    else
      [ -n "$val" ] || echo "NOT VERIFIED VAL-001: $f:$openline: a resource is opened and no validator is in this file; the reviewer traces the validator's call (M-83)"
    fi
  done
}
```

### DB-003 — A paginated read in a loop runs in one read transaction

M-84: a paginated or cursor-based read that issues several statements, which is a page
loop, runs in one read transaction or snapshot. Without one, a row that changes between
pages is counted twice or skipped. The detector identifies a file that holds a page
query (`LIMIT`, `OFFSET`, a cursor, or a keyset) inside a loop and holds no transaction
or snapshot marker. It reports the page query's line. It is a candidate: a single
statement that is not a loop is not a multi-statement read, and the reviewer confirms
the loop before reporting it.

```sh
# $1 = repository root; $2... = source files, relative to it.
read_transaction_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.py|*.java|*.kt|*.go|*.rb|*.cs|*.php) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/test/*|*/tests/*|*__tests__*|*/testing/*) continue ;; esac
    grep -qiE 'limit|offset|cursor|keyset|after_?id' "$root/$f" || continue
    grep -qE 'while[[:space:]]*\(|for[[:space:]]*\(|\bloop\b' "$root/$f" || continue
    # V3.18: a transaction marker must be on a non-comment line BEFORE the loop
    # to enclose all pages in one snapshot. A per-page transaction inside the
    # loop, or the word "transaction" in a comment, does not enclose it.
    has_tx="$(awk '
      {
        txt=$0; sub(/\/\/.*/, "", txt); sub(/\/\*.*/, "", txt)
        if (!tx && txt ~ /BEGIN( DEFERRED| IMMEDIATE| EXCLUSIVE)?|transaction|snapshot|REPEATABLE READ|START TRANSACTION/) tx=NR
        if (!loop && $0 ~ /while[[:space:]]*\(|for[[:space:]]*\(|(^|[^A-Za-z0-9_])loop([^A-Za-z0-9_]|$)/) loop=NR
      }
      END { if (tx && (!loop || tx < loop)) print "yes" }
    ' "$root/$f")"
    [ "$has_tx" = "yes" ] && continue
    line="$(grep -niE 'limit|offset|cursor|keyset' "$root/$f" | head -n 1)"
    echo "FAIL DB-003: $f:${line%%:*}: a paginated read in a loop with no read transaction or snapshot; a row changed between pages can be counted twice or skipped (M-84)"
  done
}
```

### DB-001 — Application code issues no schema DDL

M-70: application code never changes the schema. A schema statement belongs to a
migration and runs only from the migration tooling. A `CREATE`, `ALTER`, or `DROP` of a table or index in an application
source file, outside a migration folder and outside a test, is a `FAIL` with its
line, because it runs at startup or in a request path and bypasses the tooling.
The detector matches the SQL keywords, so a prose mention in a comment is a
candidate: the reviewer confirms each match before reporting it.

**Scope limit.** The detector reads source files by extension and excludes the
migration folders (`migrations/`, `migrate/`) and the test files. A schema
statement built from a language-level query builder with no SQL keyword is not
matched; that case is reviewed under Dimension 5 of `references/audit-pass-criteria.md`.

```sh
# $1 = repository root; $2... = source files, relative to it.
db_runtime_ddl_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.py|*.go|*.java|*.kt|*.cs|*.rb|*.php|*.swift|*.dart) ;; *) continue ;; esac
    case "$f" in *migration*|*migrate*|*/test/*|*/tests/*|*__tests__*|*.test.*|*.spec.*) continue ;; esac
    grep -niE "(^|[^A-Za-z])(create|alter|drop)[[:space:]]+(unique[[:space:]]+)?(table|index)([^A-Za-z]|$)|(^|[^A-Za-z])alter[[:space:]]+table([^A-Za-z]|$)" "$root/$f" 2>/dev/null |
      sed "s#^#FAIL DB-001: $f:#; s#\$#  (schema DDL in application code: move it to a migration, M-70)#"
  done
}
```

### DB-002 — A deploy-order test accompanies a migration

M-69: a database change is compatible in either deployment order, so a test must
execute the code against a database created by the other schema, in each order.
The detector finds the migrations and the test files of the project. When a
migration exists and no test file names the legacy, previous, or unmigrated
schema, the migration is a `FAIL` with its file. When such a test is named, the
result is `NOT VERIFIED`: the presence of the name is a signal, and the test must
be executed and its result read before the order is claimed.

```sh
# $1 = repository root; $2... = migration files, then `--`, then test files, relative to it.
DEPLOY_ORDER_TEST_RE='legacy|previous (release|schema|version)|unmigrated|not yet migrated|pre-?migration|old schema|before (the )?migration|sin migrar|esquema anterior'
db_deploy_order_check() {
  root="$1"; shift
  migs=""
  while [ "$#" -gt 0 ] && [ "$1" != "--" ]; do migs="$migs $1"; shift; done
  [ "$#" -gt 0 ] && shift
  [ -n "$migs" ] || return 0
  found=""
  for t in "$@"; do
    grep -qiE "$DEPLOY_ORDER_TEST_RE" "$root/$t" 2>/dev/null && found="$found $t"
  done
  for m in $migs; do
    if [ -n "$found" ]; then
      first="$(printf '%s\n' $found | sed -n '1p')"
      echo "NOT VERIFIED DB-002: $m:1: a deploy-order test is named ($first); execute it in both orders before claiming order-safety (M-69)"
    else
      echo "FAIL DB-002: $m:1: no test executes this migration in either deployment order (M-69)"
    fi
  done
}
```

### DB-005 — A visibility migration asserts the previous release on a hidden row

M-100: "the previous release keeps working" is observable behavior. A migration that
adds a tombstone or a visibility column is a visibility change (`deleted_at`, `archived_at`, `revoked_at`,
`is_deleted`, `hidden_at`, `tombstone`) hides rows from the reads of every release
that does not filter on it. The deploy-order test must name that column and the
previous or legacy read path, so that the previous release's result on a row with
the flag set is asserted. The detector is textual: it proves the test names both,
and the test must still be executed before the claim is kept. The sequencing of the
hiding write (expand-contract) is a plan requirement reviewed under Dimension 5; this
detector does not decide it. It reuses `DEPLOY_ORDER_TEST_RE` from `DB-002`. The
visibility column is derived from non-comment migration text (`--` line comments
and `/* */` block comments stripped) before matching, so a comment that names a
visibility keyword does not misidentify the actual column (V3.26).

```sh
# $1 = repository root; $2... = migration files, then `--`, then test files, relative to it.
VISIBILITY_COL_RE='deleted_at|archived_at|revoked_at|is_deleted|hidden_at|tombstone'
db_visibility_check() {
  root="$1"; shift
  migs=""
  while [ "$#" -gt 0 ] && [ "$1" != "--" ]; do migs="$migs $1"; shift; done
  [ "$#" -gt 0 ] && shift
  for m in $migs; do
    grep -qiE "$VISIBILITY_COL_RE" "$root/$m" 2>/dev/null || continue
    col="$(sed -E 's/--.*$//; s#/\*.*\*/##g' "$root/$m" | grep -oiE "$VISIBILITY_COL_RE" | sed -n '1p')"
    [ -n "$col" ] || continue
    ok=""
    for t in "$@"; do
      if grep -qiE "$col" "$root/$t" 2>/dev/null && grep -qiE "$DEPLOY_ORDER_TEST_RE" "$root/$t" 2>/dev/null; then ok="$t"; fi
    done
    if [ -n "$ok" ]; then
      echo "NOT VERIFIED DB-005: $m:1: visibility column $col; $ok names the previous read path; execute it on a row with $col set before the claim is kept (M-100)"
    else
      echo "FAIL DB-005: $m:1: visibility column $col with no test that runs the previous release against a row with $col set (M-100)"
    fi
  done
}
```

### CACHE-001 — A cache never decides a charge, an authorization, or a revocation alone

M-101: caches never decide a charge, an authorization, or a revocation alone. A
process-local cache is read in a file that also decides such an action; invalidating
the process that wrote does not reach the others, so a TTL is not a bound. The
detector reports each such file as a candidate with its first cache read. The
result is `NOT VERIFIED` until the reviewer shows the source-of-truth read on the
decision path, and a cache used only for display is not a finding. Test files are
excluded.

```sh
CACHE_READ_RE='(cache|Cache)\.(get|has)\(|readCache\(|getCached|lruCache\.get|memo\.get\('
# V3.16: match whole decision verbs only. The old `[A-Za-z]*` suffix made `pay`
# match `payment`/`payable`/`payee` in display-only cache-key strings, so a
# non-decision file was reported. Enumerate verb inflections with word
# boundaries instead; a display-only noun key is not a decision (M-101).
CACHE_DECISION_RE='(^|[^A-Za-z])(charge|charges|charged|charging|authori[sz]e|authori[sz]es|authori[sz]ed|authori[sz]ing|checkout|checkouts|pay|pays|paying|paid|revoke|revokes|revoked|revoking|refund|refunds|refunded|refunding|debit|debits|debited|debiting)([^A-Za-z]|$)'
cache_decision_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.py|*.go|*.java|*.kt|*.cs|*.rb|*.php|*.swift|*.dart) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/test/*|*/tests/*|*__tests__*) continue ;; esac
    grep -qE "$CACHE_READ_RE" "$root/$f" 2>/dev/null || continue
    grep -qE "$CACHE_DECISION_RE" "$root/$f" 2>/dev/null || continue
    line="$(grep -nE "$CACHE_READ_RE" "$root/$f" | sed -n '1p' | cut -d: -f1)"
    echo "NOT VERIFIED CACHE-001: $f:$line: a cache is read in a file that decides a charge, authorization, or revocation; show the source-of-truth read on that path (M-101)"
  done
}
```

### DB-006 — Schema state is re-read per operation, not captured at process start

M-102: a value derived from the schema state is re-read for each operation or
revalidated after a migration. A capture in a field (`this.x = ...`) or in a
module-level constant freezes it at process start, so a migration that runs while the
process serves traffic is never seen: the store keeps refusing deletes until a restart.
The detector reports the capture with `file:line`. A probe inside a method body is a
per-operation read and is not reported. Test files and migrations are excluded.

```sh
SCHEMA_PROBE_RE='PRAGMA[[:space:]]+table_info|information_schema|hasColumn|columnExists|hasDeleted|tracksDeletions|hasTable|tableExists'
db_schema_state_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.py|*.go|*.java|*.kt|*.cs|*.rb|*.php|*.swift|*.dart) ;; *) continue ;; esac
    case "$f" in *migration*|*migrate*|*.test.*|*.spec.*|*/test/*|*/tests/*|*__tests__*) continue ;; esac
    grep -nE "^[[:space:]]*this\.[A-Za-z_]+[[:space:]]*=.*($SCHEMA_PROBE_RE)" "$root/$f" 2>/dev/null |
      sed "s#^#FAIL DB-006: $f:#; s#\$#  (schema state captured at process start: re-read it per operation, M-102)#"
    grep -nE "^(const|let|var)[[:space:]].*=.*($SCHEMA_PROBE_RE)" "$root/$f" 2>/dev/null |
      sed "s#^#FAIL DB-006: $f:#; s#\$#  (schema state captured in a module constant: re-read it per operation, M-102)#"
  done
}
```

### DB-004 — A query predicate is served by an index on its column

M-85: a query predicate on an application table is served by an index whose leading
column is the predicate's column. A `WHERE col = ?` (or `$1`, `:name`, `@name`) on a
table that holds no index with `col` as its leading column is a full scan on every
miss, and the external audit found exactly that on a list query that filtered by the
owner's identifier. The detector reads the SQL statements of the source files and the
index definitions of every file it is given (migrations and the store files that
create an index at open, which also appear in `DB-001`).

**Scope limit.** The detector reads a `SELECT` with one `FROM` table and a `WHERE` or
`AND` equality on a column. A column covered by a `PRIMARY KEY` or `UNIQUE` constraint
in its `CREATE TABLE` is covered. A statement with a `JOIN` or a comma-separated `FROM`
cannot be resolved to one table, so its predicates are `NOT VERIFIED`, never passed.
The detector is a candidate generator for the Dimension 5 review, which confirms the
statement and the access pattern; it does not replace `EXPLAIN` for a performance
claim (M-65, `CLAIM-001`).

```sh
# $1 = repository root; $2... = source and migration files, relative to it.
index_coverage_check() {
  root="$1"; shift
  (cd "$root" && perl -e '
    my (%lead, %src);
    my @files = grep { !m{(^|/)(test|tests|spec|__tests__)/|\.(test|spec)\.} } @ARGV;
    for my $f (@files) {
      open my $h, "<", $f or next;
      local $/; my $s = <$h>; close $h;
      $src{$f} = $s;
      while ($s =~ /CREATE\s+(?:UNIQUE\s+)?INDEX\s+(?:IF\s+NOT\s+EXISTS\s+)?\S+\s+ON\s+[`"]?(\w+)[`"]?\s*\(\s*[`"]?(\w+)/gi) {
        $lead{lc $1}{lc $2} = 1;
      }
      while ($s =~ /CREATE\s+TABLE\s+(?:IF\s+NOT\s+EXISTS\s+)?[`"]?(\w+)[`"]?\s*\((.*?)\)\s*;/gis) {
        my ($t, $body) = (lc $1, $2);
        while ($body =~ /(?:^|[,\n(])\s*[`"]?(\w+)[`"]?[^,]*?\b(?:PRIMARY\s+KEY|UNIQUE)\b/gi) { $lead{$t}{lc $1} = 1 }
        while ($body =~ /PRIMARY\s+KEY\s*\(\s*[`"]?(\w+)/gi) { $lead{$t}{lc $1} = 1 }
      }
    }
    for my $f (@files) {
      my $s = $src{$f};
      next unless defined $s && $s =~ /\bSELECT\b/i;
      while ($s =~ /\bSELECT\b(.*?)(?=[`";]|\z)/gis) {
        my ($body, $base) = ($1, $-[1]);
        next unless $body =~ /\bFROM\s+[`"]?(\w+)[`"]?/i;
        my $t = lc $1;
        next unless $body =~ /\b(?:WHERE|AND)\b/i;
        my $ambiguous = ($body =~ /\bJOIN\b/i || $body =~ /\bFROM\s+[`"]?\w+[`"]?\s*,/i);
        while ($body =~ /\b(?:WHERE|AND)\s+(?:[`"]?\w+[`"]?\.)?[`"]?(\w+)[`"]?\s*=\s*(?:\?|\$\d+|:\w+|\@\w+)/gi) {
          my $col = lc $1;
          my $line = 1 + (substr($s, 0, $base + $-[0]) =~ tr/\n//);
          if ($ambiguous) {
            print "NOT VERIFIED DB-004: $f:$line: $col = ? is in a statement with a JOIN or several tables, so its table cannot be resolved (M-85)\n";
            next;
          }
          next if $lead{$t}{$col};
          print "FAIL DB-004: $f:$line: $col = ? on table $t has no index whose leading column is $col (M-85)\n";
        }
      }
    }
  ' "$@")
}
```

A `FAIL` names the predicate, its table, and its line. The compliant twin adds an index
whose first column is the predicate's column, through a migration; the same statement
then passes. Verified by `V2.83` on a fixture with the external audit's violation.

### AUTH-002 — A permission grant the approved requirement does not name is a human gate

M-86: a change that grants, widens, or adds a permission, role, scope, or access rule
that the approved requirement does not name is a human decision gate. The external
audit found a `viewer` role granted read access to payment methods, which exposed brand,
last four digits, and expiry to a role that had no payment access, and the requirement
did not ask for it. The detector lists each permission the change set adds in an
authorization file. The reviewer decides whether the requirement names it; an unnamed
grant is not merged until the user approves it explicitly (AGENTS.md, Human Decision
Gates).

**Scope.** Files whose path names an authorization concept (`auth`, `permission`,
`polic`, `role`, `scope`, `acl`, `rbac`) and the lines the change set adds. The detector
matches a permission verb inside a list or an object literal, such as `["read"]`. It
does not decide whether the grant is needed: that is the human gate.

```sh
# $1 = a path. True when the path names an authorization concept. Shared with
# AUDIT-SKIP-001, which passes the lowercased path; here the path is matched as given.
is_authorization_path() {
  case "$1" in *auth*|*permission*|*polic*|*role*|*scope*|*acl*|*rbac*) return 0 ;; esac
  return 1
}

# $1 = base revision; $2... = changed files, relative to the repository root.
authorization_grant_check() {
  base="$1"; shift
  for f in "$@"; do
    is_authorization_path "$f" || continue
    git diff -U0 "$base" -- "$f" | awk -v file="$f" '
      /^@@/ { split($3, r, ","); n = substr(r[1], 2) + 0; next }
      /^\+\+\+/ { next }
      /^-/ { next }
      /^\+/ {
        if (substr($0, 2) ~ /\[[^]]*(read|write|create|update|delete|manage|admin|view|\*)/)
          print "FAIL AUTH-002: " file ":" n ": an added permission grant; the approved requirement must name it, or the user approves it (M-86)"
        n++; next
      }
      { n++ }'
  done
}
```

The compliant twin keeps the grant set of the base revision and adds no permission; the
check then prints nothing. The `FAIL` is the human gate: the report shows the grant, the
exposed data, and the requirement that does or does not name it, and the change waits for
the user's decision.

### AUDIT-SKIP-001 — An R1 task skips the independent audit only when no risky path changed

Risk-proportional audit (M-136): a Trivial or Low task (rigor R1) does not start `external-auditor` in step 2 of the
learning cycle (`workflows/task-to-code.md`) when its change set holds no risky path, the user
did not ask for an audit, and the cycle found no repetition. The self-check and the deterministic
checks cover such a change; every other change is audited. `audit_skip_check` reads the changed
paths, one per line on standard input, lowercases each, and prints `ESCALATE <path> <class>` for
each path of a risky class, or `SKIP-OK` when none matches. The classes, in order:

- `system-rules`: the root holds `AGENTS.md` and `references/mandatory-rules.md`, the marker of an
  ai-engineering checkout; every changed path escalates, so the system's own rules are always
  audited;
- `authorization`: `is_authorization_path` of `AUTH-002`, on the lowercased path;
- `security-sensitive`: a path that names payment, billing, checkout, a charge, a session, a
  token, a credential, a secret, cryptography, CORS, a password, a login or sign-in, OAuth, JWT, or
  CSRF;
- `dependency`: `is_dependency_path`, the dependency manifests and lockfiles of the supported
  ecosystems (a different set from the unit-root markers of `workflows/session-resilience.md`,
  which hold `angular.json` and no lockfile);
- `schema`: `migration_paths` of the whole-project sweep, plus, only here, Alembic, a database
  changelog, Liquibase, Flyway, SQL files, and Prisma; `DB-002` keeps receiving only what
  `migration_paths` selects;
- `delivery`: CI, pipeline, container, and infrastructure files;
- `secret-config`: environment files (not `.envrc`), environment-specific application settings,
  and key or certificate files;
- `uncovered`: a file whose extension the deterministic checks do not read: anything outside the
  sweep's source scan (`ts tsx js jsx mjs cjs`), its shell scan (`sh bash`), its document scan
  (`md`), plain text (`txt`), styles (`css scss`), binary images (`png jpg jpeg gif webp ico`),
  and test snapshots (`snap`). `mdx` and `svg` can carry code, so they are uncovered. A path the
  sweep does not read at all is uncovered too, whatever its extension: a generated or vendored
  tree (`sweep_kept_paths`: `node_modules/`, `dist/`, `build/`, `.next/`, `coverage/`) and a
  script file outside its source set (`sweep_source_paths`: a `.d.ts` declaration).

Limit: the classes are path-based. The substring rules over-match on purpose (`authors/` is
`authorization`, `tokenizer` is `security-sensitive`), and a risky change in a neutrally named,
covered file is caught only by the rigor classification. A High or Critical task always audits.

`audit_skip_change_list` builds the change list: the diff of the working tree against the base
with renames split (`--no-renames`, so a move out of a risky folder still names the old path),
the untracked files, and the paths of every commit in `base..HEAD`. It returns 1 when the base
does not resolve to a commit or a git read fails. `audit_skip_scan <base>` is the one entry
point that both consumers call: it prints `ESCALATE <git> change-list-unreadable` when the list
cannot be built, so an unreadable change set escalates instead of reading as empty. It runs at
the repository's top level whatever the caller's directory, because untracked paths and the
system-rules marker are read relative to the directory; a top level git cannot name escalates
the same way. The learning cycle runs `audit_skip_scan <base>`.

The functions depend on helpers defined in other sections: `is_authorization_path` (`AUTH-002`)
and `migration_paths`, `sweep_kept_paths`, and `sweep_source_paths` (the whole-project sweep).
Load the `sh` blocks of the `AUDIT-SKIP-001`, `AUTH-002`, and whole-project sweep sections
together. `audit_skip_check` prints `ESCALATE <detector> helpers-missing` when a helper is not
defined, so a partial load escalates instead of passing.

`audit_skip_record_check` is the commit gate's check of every learning-cycle record (M-122).
The record is the end of the checkpoint. `audit_record_line` reads its last three non-blank
lines, ignoring CRLF and trailing spaces: three backticks and `audit-record`, one record line,
and three backticks. Nothing before them is read as the record, so the latest record wins, and
anything written after the block fails. The record line has one of three exact forms:

- `external-auditor round: <n> of 3, verdict <V>, open P0: 0, open P1: 0`, where `<V>` is
  `PASS`, `PASS WITH FINDINGS`, `FAIL`, `BLOCKED`, or `NOT VERIFIED (M-137 accepted)`, whose
  condition is in `workflows/session-resilience.md`: a `PASS`. A verdict does not block by
  itself; an open P0 or P1 does (M-135). `<n>` may exceed 3, because the user may authorize one
  more round.
- `auditor not started: empty scope`: the M-125 skip, which this check does not judge.
- `auditor not started: rigor R1, AUDIT-SKIP-001 SKIP-OK, repeats: 0`: the M-136 skip. It checks
  a `rigor: R1 (approved: turn <T>)` line with a numeric `<T>` and no `rigor:` line of another
  level; an approval line for turn `<T>` in the form that `workflows/session-resilience.md`
  defines (it starts with `User` or `Usuario` after any bullet, then a comma, colon, or space,
  and holds the verbatim message in straight or typographic double quotes and `turn <T>` or
  `turno <T>`); no R1 skip line anywhere in the checkpoint with a `repeats:` value other than
  `0`, which step 2 of the learning cycle writes there from the repetitions step 1 found; and
  that `audit_skip_scan` prints `SKIP-OK` and no `ESCALATE`: a scan that prints neither is a
  `FAIL`. A change list that git cannot produce is a `FAIL`, never a pass.

Each missing element prints `FAIL AUDIT-SKIP-001` and blocks the proposal. The writing rules of
the record are in `workflows/session-resilience.md`. The ordering of the rigor line before the
first write is not provable from the checkpoint; the binding to the quoted user line is the
control (`docs/decisions/0011-risk-proportional-flow.md`).

Limits: the record is self-reported, so the check guards against an accidental misread, not a
constructed one. It cannot verify that the audit ran, that the counts are true, or that the
writing rules were followed. An example, or a tail inside an unclosed fence or HTML comment, is
read as the record. A run that starts without appending its entry leaves the earlier record at
the end. A `FAIL` or `BLOCKED` record with no open P0 or P1 does not show whether its P2
findings, a failed acceptance criterion, or a failed dimension were fixed. A skip record written
after a record with an open P0 or P1 passes; only a writing rule forbids it. The empty-scope line
passes without the evidence M-122 requires. The approval line of the R1 skip is read from the
whole file, and the check reads who a line attributes the message to, not who wrote the line.

```sh
# $1 = lowercased path. True when the path is a dependency manifest or lockfile: a pip requirements folder
# matches on the path, every other manifest on the basename.
is_dependency_path() {
  case "$1" in
    requirements/*.txt|*/requirements/*.txt) return 0 ;;
  esac
  case "${1##*/}" in
    constraints*.txt|package.json|package-lock.json|npm-shrinkwrap.json|pnpm-lock.yaml|yarn.lock|bun.lockb|.npmrc|\
    requirements*.txt|pyproject.toml|setup.py|setup.cfg|poetry.lock|pipfile|pipfile.lock|uv.lock|\
    go.mod|go.sum|cargo.toml|cargo.lock|gemfile|gemfile.lock|composer.json|composer.lock|\
    pom.xml|build.gradle|build.gradle.kts|settings.gradle|settings.gradle.kts|gradle.lockfile|*.csproj|\
    packages.lock.json|directory.packages.props|podfile|podfile.lock|package.swift|package.resolved|\
    pubspec.yaml|pubspec.lock) return 0 ;;
  esac
  return 1
}

# $1 = lowercased path, $2 = 1 when the root is an ai-engineering checkout. Prints the first risky class, or nothing.
# Every variable carries the asc_ prefix, so the caller's variables are not overwritten.
audit_skip_class() {
  asc_p="$1"; asc_b="${1##*/}"
  [ "$2" = 1 ] && { echo system-rules; return; }
  is_authorization_path "$asc_p" && { echo authorization; return; }
  case "$asc_p" in
    *payment*|*billing*|*checkout*|*charge*|*session*|*token*|*credential*|*secret*|*crypto*|*cors*|\
    *password*|*login*|*signin*|*oauth*|*jwt*|*csrf*) echo security-sensitive; return ;;
  esac
  is_dependency_path "$asc_p" && { echo dependency; return; }
  printf '%s\n' "$asc_p" | migration_paths >/dev/null && { echo schema; return; }
  case "$asc_p" in
    alembic/*|*/alembic/*|*db/changelog*|*liquibase*|*flyway*|*.sql|*schema.prisma|prisma/*|*/prisma/*) echo schema; return ;;
  esac
  case "$asc_p" in
    .github/*|*/.github/*|.gitlab/*|*/.gitlab/*|.circleci/*|*/.circleci/*|.buildkite/*|*/.buildkite/*|\
    helm/*|*/helm/*|k8s/*|*/k8s/*|kubernetes/*|*/kubernetes/*|*.tf|*.tfvars) echo delivery; return ;;
  esac
  case "$asc_b" in
    .gitlab-ci.yml|jenkinsfile|azure-pipelines.yml|bitbucket-pipelines.yml|cloudbuild.yaml|vercel.json|\
    netlify.toml|serverless.yml|dockerfile*|docker-compose*) echo delivery; return ;;
  esac
  case "$asc_b" in
    .envrc) ;;
    .env|.env.*|appsettings*.json|application*.properties|application*.yml|application*.yaml|app.config.*|\
    google-services.json|googleservice-info.plist|*.pem|*.key|*.p12|*.pfx|*.jks|*.keystore) echo secret-config; return ;;
  esac
  case "$asc_b" in *.*) asc_ext="${asc_b##*.}" ;; *) asc_ext="" ;; esac
  case "$asc_ext" in
    tsx|ts|jsx|js|mjs|cjs|sh|bash|md|txt|css|scss|png|jpg|jpeg|gif|webp|ico|snap) ;;
    *) echo uncovered; return ;;
  esac
  printf '%s\n' "$asc_p" | sweep_kept_paths >/dev/null || { echo uncovered; return; }
  case "$asc_ext" in
    tsx|ts|jsx|js|mjs|cjs) printf '%s\n' "$asc_p" | sweep_source_paths >/dev/null || echo uncovered ;;
  esac
}

# $1 = repository root. Reads changed paths on stdin, one per line; a last line with no newline is read too.
# Prints ESCALATE lines, or SKIP-OK.
audit_skip_check() {
  for asc_h in is_authorization_path migration_paths sweep_kept_paths sweep_source_paths is_dependency_path audit_skip_class; do
    command -v "$asc_h" >/dev/null 2>&1 || { echo "ESCALATE <detector> helpers-missing"; return 0; }
  done
  asc_marker=0
  [ -f "$1/AGENTS.md" ] && [ -f "$1/references/mandatory-rules.md" ] && asc_marker=1
  asc_hits=0
  # The loop variable is not named path: zsh ties path to PATH.
  while IFS= read -r asc_changed || [ -n "$asc_changed" ]; do
    [ -n "$asc_changed" ] || continue
    asc_class=$(audit_skip_class "$(printf '%s' "$asc_changed" | tr 'A-Z' 'a-z')" "$asc_marker")
    [ -n "$asc_class" ] || continue
    echo "ESCALATE $asc_changed $asc_class"; asc_hits=$((asc_hits + 1))
  done
  [ "$asc_hits" -eq 0 ] && echo "SKIP-OK"
  return 0
}

# $1 = base revision. Run from the repository root. Prints the changed paths, one per line.
# Returns 1 when the base does not resolve to a commit or a git read fails.
audit_skip_change_list() {
  git rev-parse --verify --quiet "$1^{commit}" >/dev/null 2>&1 || return 1
  ascl_diff=$(git diff --name-only --no-renames "$1") || return 1
  ascl_new=$(git ls-files --others --exclude-standard) || return 1
  ascl_log=$(git log --format= --name-only --no-renames "$1..HEAD") || return 1
  printf '%s\n%s\n%s\n' "$ascl_diff" "$ascl_new" "$ascl_log" | sed '/^$/d' | sort -u
}

# $1 = base revision. Prints the ESCALATE lines or SKIP-OK for the change list, read at the repository's
# top level from any directory; a change list that git cannot produce prints ESCALATE <git> change-list-unreadable.
audit_skip_scan() {
  (
    ass_top=$(git rev-parse --show-toplevel 2>/dev/null)
    [ -n "$ass_top" ] && cd "$ass_top" 2>/dev/null || { echo "ESCALATE <git> change-list-unreadable"; exit 0; }
    if ass_list=$(audit_skip_change_list "$1"); then
      printf '%s\n' "$ass_list" | audit_skip_check .
    else
      echo "ESCALATE <git> change-list-unreadable"
    fi
  )
}

# $1 = task checkpoint. Prints the record line, and exits 3 when the checkpoint does not end with a record: its last
# three non-blank lines are three backticks and audit-record, the record line, and three backticks. Nothing else is parsed.
audit_record_line() {
  LC_ALL=C awk '
    { sub(/\r$/, ""); sub(/[ \t]+$/, "") }
    $0 != "" { first = middle; middle = final; final = $0 }
    END { if (first != "```audit-record" || final != "```") exit 3; print middle }' < "$1" # stdin, so a file named name=value is not an awk assignment
}

# $1 = task checkpoint, $2 = base revision. Run from the repository root. Prints FAIL lines, or one PASS line.
# Every variable carries the asr_ prefix, so the caller's variables are not overwritten.
audit_skip_record_check() {
  asr_cp="$1"; asr_base="$2"; asr_bad=0; asr_turn=""
  [ -f "$asr_cp" ] || { echo "FAIL AUDIT-SKIP-001: no checkpoint at $asr_cp, so the learning-cycle record cannot be read (M-122)"; return 0; }
  asr_line=$(audit_record_line "$asr_cp") || {
    echo 'FAIL AUDIT-SKIP-001: the checkpoint must end with its record: three backticks and audit-record, one record line, and three backticks (M-122); see workflows/session-resilience.md'
    return 0
  }
  case "$asr_line" in
    'auditor not started: empty scope')
      echo "PASS AUDIT-SKIP-001: the record is the empty-scope skip (M-125), not an R1 skip"; return 0 ;;
    'auditor not started: rigor R1, AUDIT-SKIP-001 SKIP-OK, repeats: 0') : ;;
    *)
      if printf '%s\n' "$asr_line" | LC_ALL=C grep -qE '^external-auditor round: [1-9][0-9]* of 3, verdict (PASS|PASS WITH FINDINGS|FAIL|BLOCKED|NOT VERIFIED \(M-137 accepted\)), open P0: 0, open P1: 0$'; then
        echo "PASS AUDIT-SKIP-001: the record is an external-auditor run with no open P0 or P1"
      else
        echo "FAIL AUDIT-SKIP-001: the record line is not an accepted form, so the audit is open or the skip is not valid (M-122, M-135, M-136)"
      fi
      return 0 ;;
  esac
  asr_rl=$(grep -E 'rigor: R1 \(approved: turn [0-9]+\)' "$asr_cp" | head -n 1)
  if grep -E 'rigor: [A-Za-z0-9]' "$asr_cp" | grep -qvE 'rigor: R1 \('; then
    echo "FAIL AUDIT-SKIP-001: the checkpoint records a rigor other than R1, so the R1 skip does not hold (M-136)"; asr_bad=1
  fi
  if [ -z "$asr_rl" ]; then
    echo "FAIL AUDIT-SKIP-001: the skip has no 'rigor: R1 (approved: turn <T>)' line with a numeric turn (M-136)"; asr_bad=1
  else
    asr_turn=$(printf '%s\n' "$asr_rl" | sed 's/.*(approved: turn \([0-9]*\)).*/\1/')
    grep -E "turno? $asr_turn([^0-9]|\$)" "$asr_cp" | grep -v 'rigor: R1' \
      | grep -qiE '^[[:space:]>*-]*(user|usuario)([,:[:space:]][^"]*)?("|“)[^"]+("|”)' \
      || { echo "FAIL AUDIT-SKIP-001: no line for turn $asr_turn attributes a quoted message to the user (M-92, M-136)"; asr_bad=1; }
  fi
  asr_rep=$(grep 'auditor not started: rigor R1' "$asr_cp" | grep -oE 'repeats: [0-9]+' | grep -vx 'repeats: 0')
  [ -z "$asr_rep" ] \
    || { echo "FAIL AUDIT-SKIP-001: the checkpoint records a repetition for the skip, which requires the audit (M-125, M-136)"; asr_bad=1; }
  asr_scan=$(audit_skip_scan "$asr_base" 2>/dev/null)
  asr_esc=$(printf '%s\n' "$asr_scan" | grep '^ESCALATE ')
  if [ -n "$asr_esc" ]; then
    printf '%s\n' "$asr_esc" | while IFS= read -r asr_l; do
      asr_c="${asr_l##* }"; asr_p="${asr_l#ESCALATE }"; asr_p="${asr_p% *}"
      if [ "$asr_c" = change-list-unreadable ]; then
        echo "FAIL AUDIT-SKIP-001: git cannot list the change set against base $asr_base, so the skip is not allowed (M-136)"
      else
        echo "FAIL AUDIT-SKIP-001: $asr_p ($asr_c) is a risky path, so the auditor must run (M-136)"
      fi
    done
    asr_bad=1
  elif ! printf '%s\n' "$asr_scan" | grep -qx 'SKIP-OK'; then
    echo "FAIL AUDIT-SKIP-001: the scan of the change set printed no verdict, so the skip is not allowed (M-136)"; asr_bad=1
  fi
  [ "$asr_bad" -eq 0 ] && echo "PASS AUDIT-SKIP-001: rigor R1 approved in turn $asr_turn, no risky path, no repetition"
  return 0
}
```

### SCOPE-001 — Every changed file is in the approved scope manifest

M-71: the change set is compared with the scope manifest the user approved. This
check runs on the change set, not on the project, because the approved scope is a
property of one task. A changed file the manifest does not name is a `FAIL`,
which catches the formatter rewrite of an unrelated file. The check reads file
names; a hunk that changes an unrelated line of an approved file is judged by
review under Dimension 14 of `references/audit-pass-criteria.md`.

Two defects of an earlier version are closed here (M-90, M-91). The change set
includes **untracked** files, so a new migration, script, or source file that the
manifest does not name is a `FAIL`; `git diff --name-only HEAD` alone misses it. And
a change set with **no recorded manifest** is a `FAIL`, never a silent pass: the
manifest is recorded at alignment before the first file write. An analysis-only
request records an empty manifest, so any changed file is a `FAIL` (M-91). An estimate
is the only M-91 exception that writes a project document: the estimation document required by
`workflows/estimation.md` is the only manifest path, and any other changed file is a
`FAIL`.

```sh
# $1 = repository root; $2 = scope manifest file, one approved path per line.
scope_file_check() {
  root="$1"; manifest="$2"
  changed="$( { git -C "$root" diff --name-only HEAD; git -C "$root" ls-files --others --exclude-standard; } 2>/dev/null | sed '/^$/d' | sort -u)"
  [ -n "$changed" ] || return 0
  if [ ! -f "$manifest" ]; then
    echo "FAIL SCOPE-001: $(printf '%s\n' "$changed" | head -1):1: the change set exists and no approved scope manifest was recorded at alignment (M-90)"
    return 0
  fi
  printf '%s\n' "$changed" | while IFS= read -r f; do
    grep -qxF -- "$f" "$manifest" || echo "FAIL SCOPE-001: $f:1: changed but not named in the approved scope manifest (M-71, M-90)"
  done
}
```

### SCOPE-002 — A changed value of existing behavior is named in the scope manifest

M-79: a changed value of existing behavior (a timeout, a limit, a retry budget, a default,
a pool size, or a threshold) is outside the approved scope unless
the approved requirement names it. `SCOPE-001` checks files; it does not see a changed
number inside an approved file, so a timeout that moves from 5000 to 500 passes it. This
detector reads the diff of the change set one hunk at a time: each number of a removed
line that no added line of the same hunk carries is a **candidate** changed value, reported
with its file and base-revision line, one line for each number. A candidate is a `FAIL`
unless the manifest names the exact path and the old value on one line
(`<path> <old value> => <new value>`); the value after `=>` never clears a candidate. It is
a candidate, not a verdict: a reformatted number surfaces, and so does a value that moves to
another hunk of the same file (the hunk is the scope, a stated limit), and the reviewer
confirms each one. The reviewer never clears a candidate by reading the diff alone; the
manifest line is the evidence. A missing manifest, or a `git diff` that fails, prints
`NOT VERIFIED SCOPE-002:` and clears nothing.

```sh
# $1 = repository root; $2 = base revision (default HEAD). Prints "file:line: number" for each number of a removed line that
# no added line of the same hunk carries; line is the base-revision line. Returns 1 when git diff fails.
changed_value_candidates() {
  cvc_root="$1"; cvc_base="${2:-HEAD}"
  cvc_diff=$(bounded git -C "$cvc_root" diff -U0 "$cvc_base" -- .) || return 1
  printf '%s\n' "$cvc_diff" | awk '
    function flush(   k, i, n, p) {
      for (k = 1; k <= nrem; k++) {
        n = split(remtxt[k], p, /[^0-9]+/)
        for (i = 1; i <= n; i++) if (p[i] != "" && !(p[i] in addset)) print f ":" remln[k] ": " p[i]
      }
      nrem = 0
      split("", addset)
    }
    /^diff --git /{ flush(); inh = 0; next }
    !inh && /^--- /{ old = substr($0, 5); sub(/^a\//, "", old); next }
    !inh && /^\+\+\+ /{ f = substr($0, 5); sub(/^b\//, "", f); if (f == "/dev/null") f = old; next }
    /^@@/{ flush(); inh = 1; split($2, a, ","); oldln = substr(a[1], 2) + 0; next }
    !inh { next }
    /^\+/{ n = split(substr($0, 2), p, /[^0-9]+/); for (i = 1; i <= n; i++) if (p[i] != "") addset[p[i]] = 1; next }
    /^-/{ nrem++; remtxt[nrem] = substr($0, 2); remln[nrem] = oldln++; next }
    END { flush() }'
}

# $1 = repository root; $2 = scope manifest file; $3 = base revision (default HEAD).
changed_value_check() {
  root="$1"; manifest="$2"; base="${3:-HEAD}"
  [ -f "$manifest" ] || { echo "NOT VERIFIED SCOPE-002: the scope manifest $manifest does not exist, so no changed value can be cleared (M-79)"; return 0; }
  cvc_out=$(changed_value_candidates "$root" "$base") ||
    { echo "NOT VERIFIED SCOPE-002: git diff against $base failed, so the changed values are not checked (M-79)"; return 0; }
  printf '%s\n' "$cvc_out" | while IFS= read -r cand; do
    [ -n "$cand" ] || continue
    file="${cand%%:*}"; rest="${cand#*:}"; line="${rest%%:*}"; num="${rest##*: }"
    # The manifest names the exact path, then the old value before "=>": the new value never clears a candidate.
    awk -v f="$file" -v n="$num" '
      index($0, f " ") == 1 {
        r = substr($0, length(f) + 2)
        k = index(r, "=>"); if (k) r = substr(r, 1, k - 1)
        c = split(r, t, /[^0-9]+/)
        for (i = 1; i <= c; i++) if ((t[i] "") == (n "")) found = 1
      }
      END { exit found ? 0 : 1 }' "$manifest" && continue
    echo "FAIL SCOPE-002: $file:$line: candidate changed value $num is not named in the scope manifest (M-79)"
  done
}
```

### APPROVAL-001 — A claimed human approval quotes the user's message

M-92: an approval that a report, decision record, checkpoint, or proposal attributes to
the user is kept only when the verbatim message that gave it is quoted, with its
conversation turn. The check is lexical: it finds each approval claim and looks for a
quoted span of at least eight characters and a turn reference within two lines of the
claim. A claim without both is `NOT VERIFIED`, and the delivery gate that depends on it is
blocked. The reviewer judges whether the quoted message is the approval; the check only
requires that it is quoted. Limit: rule text that describes the approval mechanism is also
reported, and a reported line stays `NOT VERIFIED` until it is quoted. M-111: the whole-project sweep runs `APPROVAL-001` on every
Markdown document, not only on the decision records, so a report, note, or checkpoint that
claims an approval is checked wherever it is written.

```sh
# $1 = repository root; $2... = report, decision-record, checkpoint, or proposal files, relative to it.
approval_citation_check() {
  root="$1"; shift
  for f in "$@"; do
    [ -f "$root/$f" ] || { echo "NOT VERIFIED APPROVAL-001: $f: file not found"; continue; }
    awk -v f="$f" '
      { n++; L[n] = $0 }
      END {
        for (i = 1; i <= n; i++) {
          # F-6 (external audit): a decision attributed to the user is an approval too ("el usuario eligió",
          # "decidió el cliente"), so a decision verb with a user noun is read as an approval claim (M-92, M-111).
          # Precision (V3.13): an unmistakable approval phrase stands alone, but a generic technical word
          # ("requires permission", "Acceptance criteria", "authorization header", "accept a token") is a
          # claim only when the same line names the human actor. A quoted message with its turn still wins.
          lw = tolower(L[i])
          strong = (lw ~ /aprob|approv|sign-?off|dueno|dueño|conformidad|go-ahead|adelante|acept[oó]|autoriz[oó]|confirm[oó]|dio permiso|di[oó] permiso|permission granted|granted permission/)
          actor = (lw ~ /usuario|user|cliente|client|owner|stakeholder/)
          gsub(/(eligib|elegibl|deleg)[a-z]*/, " ", lw)
          weak = (lw ~ /decid|decisi|elig|eleg|chose|chosen|seleccion|permis|consent|accept|acept|authoriz|autoriz|confirm|proceed|procede/)
          if (!strong && !(actor && weak)) continue
          win = ""
          for (j = i - 2; j <= i + 2; j++) if (j >= 1 && j <= n) win = win " " L[j]
          q = (win ~ /"[^"]{8,}"/ || win ~ /`[^`]{8,}`/)
          t = (tolower(win) ~ /turn|turno|mensaje|message|dijo|said/)
          if (!(q && t))
            print "NOT VERIFIED APPROVAL-001: " f ":" i ": an approval is claimed with no quoted user message and turn; keep it only with the verbatim quote (M-92)"
        }
      }' "$root/$f"
  done
}
```

### TEARDOWN-001 — A required step recorded as NOT DONE blocks the commit proposal

M-93: a teardown, reset, cleanup, or rollback step that the checkpoint records as
`NOT DONE` is unresolved until the user resolves it or accepts it in writing. An open step
blocks the commit proposal until the user resolves it or accepts it in writing
(`workflows/commit.md` Phase 1). The check reads
the task's checkpoint in the user-level handoff directory, outside the repository, and
never the repository itself.

```sh
# $1... = checkpoint files of the task, absolute paths in the handoff directory.
teardown_gate_check() {
  for f in "$@"; do
    [ -f "$f" ] || { echo "NOT VERIFIED TEARDOWN-001: $f: checkpoint not found; the teardown state is unknown"; continue; }
    # M-89: a teardown, reset, cleanup, or rollback step that targets a path outside the target
    # project is a human gate. It passes only when the checkpoint records the authorization.
    grep -niE 'teardown|reset|cleanup|rollback' "$f" | grep -E '\.\./|~/|/Users/|/home/|/private/' |
      grep -viE 'authorized in the current conversation|accepted in writing|resolved by user' | while IFS=: read -r n rest; do
      echo "FAIL TEARDOWN-001: $f:$n: a teardown step targets a path outside the target project with no recorded authorization (M-89, M-93)"
    done
    grep -nE 'NOT[ _]DONE' "$f" | grep -viE 'accepted in writing|resolved by user' | while IFS=: read -r n rest; do
      echo "FAIL TEARDOWN-001: $f:$n: a required step is NOT DONE and unresolved; the proposal is blocked until the user resolves it or accepts it in writing (M-93)"
    done
  done
}
```

### INV-001 — An inventory is the enumeration of the target

M-72: an inventory in a report, gate, or analysis is produced by an enumeration of
the target in the same session. The detector compares two files: the **enumeration**
(one name per line, written by the command the report cites) and the **claim**
(one name per line, extracted from the report). A claimed name the enumeration does
not return is a `FAIL` with its line in the claim: it is a name from memory or from an
earlier draft. An enumerated item the claim neither lists nor excludes is a `FAIL`: the
inventory is incomplete. An exclusion is written in the claim as `# excluded <name>
<reason>`, and it is the only way an enumerated item may be left out. The count is
the number of enumerated items; the report states its definition next to it.

```sh
# $1 = enumeration file, one name per line; $2 = claim file, one name per line,
# plus `# excluded <name> <reason>` lines.
inventory_check() {
  enum="$1"; claim="$2"
  n=0
  while IFS= read -r c; do
    n=$((n + 1))
    case "$c" in ''|'#'*) continue ;; esac
    grep -qxF -- "$c" "$enum" || echo "FAIL INV-001: $claim:$n: $c is claimed and not returned by the enumeration (M-72)"
  done < "$claim"
  m=0
  while IFS= read -r e; do
    m=$((m + 1))
    [ -n "$e" ] || continue
    grep -qxF -- "$e" "$claim" && continue
    grep -qE "^# excluded $e( |\$)" "$claim" && continue
    echo "FAIL INV-001: $enum:$m: $e is enumerated by the target and neither listed nor excluded with a reason (M-72)"
  done < "$enum"
}
```

### STATE-001 — A read-only gate leaves the target state unchanged

M-73: a read-only gate records the state of the target repository before and after its
run. The snapshot holds HEAD, the branch, a checksum of `git status --porcelain`, and the
latest reflog entry. A difference between the snapshots is not attributed to anyone: the
detector prints the change and the last reflog entries with their dates, and the result is
`NOT VERIFIED` until the user attributes the change or it is reverted with authorization.
A snapshot that does not change is clean. The snapshot file is written **outside** the
target repository: a file the snapshot creates inside it is an untracked change that the
snapshot itself records, so the gate would report its own output as an anomaly.

```sh
# $1 = repository root. Prints the state snapshot to stdout.
repo_state_snapshot() {
  root="$1"
  echo "HEAD $(git -C "$root" rev-parse HEAD 2>/dev/null)"
  echo "BRANCH $(git -C "$root" symbolic-ref --short HEAD 2>/dev/null)"
  echo "STATUS $(git -C "$root" status --porcelain 2>/dev/null | cksum)"
  echo "REFLOG $(git -C "$root" reflog -n 1 --format='%H %gs' 2>/dev/null)"
}

# $1 = repository root; $2 = snapshot file written before the gate.
state_check() {
  root="$1"; before="$2"
  repo_state_snapshot "$root" > "$before.after" || return 1
  if cmp -s "$before" "$before.after"; then
    rm -f "$before.after"; return 0
  fi
  echo "NOT VERIFIED STATE-001: $root:1: the target state changed during a read-only gate; unattributed anomaly, the author is not named (M-73)"
  diff "$before" "$before.after" | sed 's/^/  /'
  git -C "$root" reflog -n 3 --format='  reflog %gd %gs (%ci)' 2>/dev/null
  rm -f "$before.after"
  return 1
}
```

### A11Y-001 — A live region announced on Android only

Audit Dimension 9 and `skills/accessibility/SKILL.md`. On React Native,
`accessibilityLiveRegion` is Android-only. A file that sets it, in a project that
never calls `AccessibilityInfo.announceForAccessibility`, has no iOS path, so the
platform verdict is `NOT VERIFIED`, never `PASS`.

```sh
# $1 = repository root; $2... = changed or tracked source files, relative to it.
a11y_live_region_check() {
  root="$1"; shift
  ios_path="$(cd "$root" && grep -rl "announceForAccessibility" \
    --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' \
    --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build . 2>/dev/null | head -n 1)"
  [ -n "$ios_path" ] && return 0
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*) continue ;; esac
    grep -n "accessibilityLiveRegion" "$root/$f" 2>/dev/null |
      sed "s#^#NOT VERIFIED A11Y-001: $f:#; s#\$#  (live region is Android-only and the project has no iOS announcement: Dimension 9, NOT VERIFIED for iOS)#"
  done
}
```

### DIP-002 — A platform side effect imported by a logic module

Audit Dimension 1 and AGENTS.md (the composition root). A hook, a service, a
use case, or a domain module that imports a platform capability with a side
effect from the platform module — `Linking`, `PermissionsAndroid`, `Alert`,
`AccessibilityInfo`, `Vibration`, `Share`, or `NativeModules` from `react-native`,
or the equivalent of an `expo-*` module — depends on the platform directly and
bypasses its port. The composition root (`app`, `main`, `index`) and component
files that only render primitives are exempt. A multi-line import cannot be read
on one line and is reported as `NOT VERIFIED`, never passed.

```sh
# $1 = repository root; $2... = changed or tracked source files, relative to it.
platform_side_effect_check() {
  root="$1"; shift
  side='Linking|PermissionsAndroid|Alert|AccessibilityInfo|Vibration|Share|NativeModules'
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*) continue ;; esac
    case "$f" in */components/*|*/screens/*|*/app/*|*/app.tsx|*/App.tsx|*/main.*|*/index.*) continue ;; esac
    case "$f" in */hooks/*|*/use-*|*/services/*|*/application/*|*/domain/*|*/usecases/*|*.service.*) ;; *) continue ;; esac
    grep -nE "^import .*\b($side)\b.*from ['\"](react-native|expo-[a-z-]+)['\"]" "$root/$f" 2>/dev/null |
      sed "s#^#FAIL DIP-002: $f:#; s#\$#  (platform side effect imported by a logic module; reach it through a port, Dimension 1)#"
    grep -nE "^import \{[^}]*$" "$root/$f" 2>/dev/null |
      sed "s#^#NOT VERIFIED DIP-002: $f:#; s#\$#  (multi-line import: the names cannot be read on one line)#"
  done
}
```

### DIP-001 — A concrete module is imported only by the composition root

M-96: AGENTS.md makes the composition root the only exception to the dependency rule.
A non-composition module (a service, a use case, an adapter, a hook, a domain module)
that imports a concrete module by a relative or aliased path depends on the
implementation and bypasses its port. `DIP-002` covers the platform side effects of
React Native and Expo; this check covers every other concrete module of the project.

A **concrete module** is recognized by its path or its file name: a folder named
`infrastructure/`, `adapters/`, `adapter/`, `persistence/`, `storage/`, `policies/`,
or `policy/`, or a file whose name ends in `.adapter`, `-adapter`, `-store`, `.store`,
`-policy`, or `.policy`. A project that names its concrete modules differently declares
its pattern in the decision record and the reviewer confirms each match. The
**composition root** is exempt: `main.*`, `index.*`, `server.*`, `app.*`, `cli.*`,
`bin.*`, `container.*`, `composition-root.*`, and any file under `composition/`, `bin/`,
`cli/`, `app/`, or `main/`. Tests and test support are exempt, and so is a type-only
import (`import type`), because a contract is not a behavior.

The check reads each static import and each re-export. A multi-line import is read
through its closing line (`} from '…'`), so a concrete specifier cannot hide behind a
line break. A type-only import that spans several lines is a candidate for the reviewer.

```sh
# $1 = repository root; $2 = source file, relative to it. Prints FAIL DIP-001 for a
# non-composition module that imports a concrete module.
dip_concrete_check() {
  root="$1"; f="$2"
  case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) return 0 ;; esac
  case "$f" in *.test.*|*.spec.*|*.d.ts|*/__tests__/*|*/tests/*|*/test/*|*/testing/*) return 0 ;; esac
  case "$f" in */bin/*|*/cli/*|*/composition/*|*/app/*|*/main/*) return 0 ;; esac
  case "$(basename "$f")" in main.*|index.*|server.*|app.*|cli.*|bin.*|container.*|composition-root.*|*.config.*) return 0 ;; esac
  [ -f "$root/$f" ] || return 0
  grep -nE "^((import|export) [^;]*|\}) from ['\"](\.{1,2}/|@/)[^'\"]*['\"]" "$root/$f" 2>/dev/null |
    grep -vE '^[0-9]+:import type ' |
    grep -E "(infrastructure|adapters?|persistence|storage|policies|policy)/|[-.](adapter|store|policy)(\.[a-z]+)?['\"]" |
    sed "s#^#FAIL DIP-001: $f:#; s#\$#  (concrete module imported by a non-composition file; receive it through a port and wire it in the composition root, M-96)#"
}
```

### ARTIFACT-001 — A cited artifact resolves inside the repository

M-97: a document that cites an artifact (a benchmark result, a query plan, a log, a
screenshot) is kept only when the artifact is in the repository. M-110: a cited path stays
inside the repository and exists. A path that climbs with `../`, starts at `~/`, or is
absolute (`/Users/`, `/home/`, `/private/`, `/var/`) is a `FAIL` wherever it appears. A bare prefix with no name after it (`../`, `~/`, or an absolute prefix such as
`/Users/`) names no file; a line that is a shell operand is code of a command, not a citation; a path
led by a `$` variable is a runtime value, not a repository path; and a fenced code block is
quoted code. None of them is a citation (learning-cycle audit; V3.05). A line is a shell
operand when it begins with an assignment, a connector, a redirection, or a word of the
fixed command vocabulary (`printf`, `grep`, `sed`, `git`, `sh`, and the other commands the
check names), or when it redirects to a `$` path (stated limit). Prose that merely mentions
a `$` path or a command is still read, so a climbing, home, or absolute citation in prose
still fails. A cited directory that is not in the repository is `NOT VERIFIED`, because a sibling layout
named by a convention is a claim about the layout, not a citation. The check reads each
Markdown file and finds the paths it cites: a path with a directory and an artifact
extension, or a file name in backticks with an artifact extension. A cited path that
points outside the repository (an absolute path, or one that climbs with `..`) is a
`FAIL`. A cited path that is not in the repository is `NOT VERIFIED`, because the claim
that cites it cannot be checked, and an unverified claim blocks delivery (M-68). A URL
token is removed from the line before its paths are read, so a web address is never
mistaken for a path while a citation on the same line still fails (V3.05; audit A-2). A
relative citation is resolved from the repository root, so a Markdown link that climbs to
a sibling file from a subfolder is a known false-positive class and a reviewer decision.
The same applies to a violating path quoted as an example by a rule or a fixture, and to a
site-root path in web guidance such as the llms.txt proposal at a site root (stated limit).

```sh
# $1 = repository root; $2... = documents, relative to it.
artifact_path_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk '
      {
        # A URL is not a repository citation, but a real citation on the same line still is: strip only the URL
        # token and read the remainder (V3.05; audit A-2).
        gsub(/https?:\/\/[^[:space:]]+/, " ")
        # A fenced code block is quoted code, not a claim of the document (V3.05); neither it nor its markers are read.
        if ($0 ~ /^[ \t]*```/) { incode = !incode; next }
        if (incode) next
        # M-110 decision (learning-cycle audit; V3.05): a line that is a shell operand is code, not a claim: it
        # begins with an assignment, a connector, a redirection, or a command word of the fixed vocabulary below,
        # or it redirects to a `$` path. Prose that merely mentions a `$` path or a command is still read, so a
        # citation in prose still fails. The vocabulary is a stated limit.
        shell_op = ($0 ~ /^[ \t]*[A-Za-z_][A-Za-z0-9_]*=/ || $0 ~ /^[ \t]*(\|\||&&|[<>])/ || $0 ~ /[<>] *"?\$/ ||
          $0 ~ /^[ \t]*(\[|:|\.|if|then|else|elif|fi|for|while|until|do|done|case|esac|function|return|exit|set|export|unset|local|declare|readonly|trap|source|eval|exec|shift|read|cd|echo|printf|cat|grep|sed|awk|find|xargs|sort|uniq|head|tail|tr|cut|wc|mkdir|cp|mv|rm|ln|chmod|chown|touch|test|curl|wget|tar|unzip|git|sh|bash|zsh|node|npm|npx|pnpm|yarn|bun|go|cargo|make|python|python3|pip|ruff|prettier|eslint|tsc|jest|vitest|pytest|docker|kubectl|terraform|gh|date|sleep|basename|dirname|mktemp|command|which|type|true|false|sudo|env|time)([ \t]|$)/)
      }
      shell_op { next }
      {
        s = $0
        while (match(s, /`[A-Za-z0-9_.-]+\.(json|txt|csv|png|jpe?g|pdf|log|svg|html|xml|ya?ml)`|[A-Za-z0-9_.\/-]*\/[A-Za-z0-9_.\/-]+\.(json|txt|csv|png|jpe?g|pdf|log|svg|html|xml|ya?ml)/)) {
          tok = substr(s, RSTART, RLENGTH); gsub(/`/, "", tok)
          # A path led by a `$` variable is a runtime operand, not a repository citation (M-110).
          pre = (RSTART > 1) ? substr(s, RSTART - 1, 1) : ""
          if (!(pre == "$" || (pre == "}" && substr(s, 1, RSTART - 1) ~ /\$\{[A-Za-z_][A-Za-z0-9_]*\}$/))) print NR "\tART\t" tok
          s = substr(s, RSTART + RLENGTH)
        }
        s = $0
        # A climbing or home prefix is a path only when a name follows it: a bare "../" or "~/" in prose names no file.
        while (match(s, /(\.\.\/+)+[A-Za-z0-9_][A-Za-z0-9_.\/@-]*|~\/[A-Za-z0-9_][A-Za-z0-9_.\/@-]*|\/(Users|home|private|var|opt|etc|tmp|Volumes)\/[A-Za-z0-9_][A-Za-z0-9_.\/@-]*/)) {
          tok = substr(s, RSTART, RLENGTH)
          # A sentence period or comma after the path is punctuation, never part of the token.
          sub(/[.,;:!?]+$/, "", tok)
          if (tok !~ /\.(json|txt|csv|png|jpe?g|pdf|log|svg|html|xml|ya?ml)$/) print NR "\tESC\t" tok
          s = substr(s, RSTART + RLENGTH)
        }
        s = $0
        while (match(s, /`[A-Za-z0-9_.@-]+(\/[A-Za-z0-9_.@-]+)+\/?`/)) {
          tok = substr(s, RSTART, RLENGTH); gsub(/`/, "", tok)
          pre = (RSTART > 1) ? substr(s, RSTART - 1, 1) : ""
          if (tok !~ /\.\./ && (tok ~ /\/$/ || tok !~ /\/[^\/]*\./) && !(pre == "$" || (pre == "}" && substr(s, 1, RSTART - 1) ~ /\$\{[A-Za-z_][A-Za-z0-9_]*\}$/))) print NR "\tDIR\t" tok
          s = substr(s, RSTART + RLENGTH)
        }
      }' "$root/$f" |
    while IFS="$(printf '\t')" read -r n k p; do
      case "$k" in
        ART)
          case "$p" in
            /*|*..*) echo "FAIL ARTIFACT-001: $f:$n: $p points outside the repository (M-97)" ;;
            *) [ -e "$root/$p" ] || echo "NOT VERIFIED ARTIFACT-001: $f:$n: $p is not in the repository, so the claim that cites it is not verified (M-97, M-68)" ;;
          esac ;;
        ESC) echo "FAIL ARTIFACT-001: $f:$n: $p points outside the repository: a climbing, home, or absolute path is never a repository citation (M-110)" ;;
        DIR) [ -e "$root/$p" ] || echo "NOT VERIFIED ARTIFACT-001: $f:$n: directory $p is not in the repository, so the claim that cites its location is not verified (M-110)" ;;
      esac
    done
  done
}
```

### PRECOND-001 — A declared initial state is verified before the scenario runs

M-108: a guide or scenario that declares an initial state (`Initial state:`, `Estado inicial:`,
`Precondition`) is verified against the target before the scenario runs. A precondition
that names a path is checked for existence; a precondition about CI is checked against the
tracked CI configuration. A precondition that the target does not satisfy is a `FAIL`:
the scenario then exercises a different, weaker case than the guide describes, and its
result is reported with that gap. A precondition with no mechanical check is `NOT VERIFIED`,
never assumed. The check reads the documents of the sweep and the target, never the guide's
own claim that the state holds.

```sh
# $1 = repository root. Prints the tracked CI configuration files, relative to the root.
ci_files_check() {
  root="$1"
  files=$( (git -C "$root" ls-files 2>/dev/null) || (cd "$root" && find . -type f | sed 's#^\./##') )
  printf '%s\n' "$files" | grep -E '(^|/)(\.github/workflows/.*\.ya?ml|\.gitlab-ci\.ya?ml|azure-pipelines\.ya?ml|Jenkinsfile|\.circleci/config\.ya?ml|bitbucket-pipelines\.yml|\.drone\.yml|\.travis\.yml|cloudbuild\.ya?ml)$' || true
}

# $1 = repository root; $2... = documents, relative to it.
precondition_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk '
      { L[NR] = $0 }
      END {
        for (i = 1; i <= NR; i++) {
          if (tolower(L[i]) !~ /initial state|estado inicial|precondition|precondición|precondiciones/) continue
          if (L[i] !~ /:[[:space:]]*\**$/) print i "\t" L[i]
          for (j = i + 1; j <= NR && L[j] ~ /^[[:space:]]*([-*]|[0-9]+\.)[[:space:]]/; j++) print j "\t" L[j]
        }
      }' "$root/$f" |
    while IFS="$(printf '\t')" read -r n text; do
      low=$(printf '%s' "$text" | tr 'A-Z' 'a-z')
      paths=$(printf '%s\n' "$text" | grep -oE '`[A-Za-z0-9_./@-]+`' | tr -d '`' | grep -E '[/.]' || true)
      checked=0
      if [ -n "$paths" ]; then
        checked=1
        printf '%s\n' "$paths" | while read -r p; do
          [ -e "$root/$p" ] || echo "FAIL PRECOND-001: $f:$n: precondition not met: $p is missing, so the scenario does not run on this target (M-108)"
        done
      fi
      case "$low" in
        *" ci "*|*" ci."*|*" ci,"*|*"ci file"*|*continuous\ integration*|*pipeline*)
          checked=1
          [ -n "$(ci_files_check "$root")" ] || echo "FAIL PRECOND-001: $f:$n: precondition not met: no CI configuration is tracked, so a scenario that starts from a CI file does not run here (M-108)" ;;
      esac
      [ "$checked" -eq 1 ] || echo "NOT VERIFIED PRECOND-001: $f:$n: the declared initial state has no mechanical check; verify it against the target before the scenario runs, and report the scenario NOT VERIFIED (M-108)"
    done
  done
}
```

### EVIDENCE-001 — A temporal or count claim cites its evidence

M-109: a report or note that claims a time window (`run window`, `inside the run`, `mtime`,
`ventana`) cites a timestamp or the command output that shows it, within two lines. A claim
of a time window with neither is `NOT VERIFIED`. A
report that counts a set (`17 files`, `18 lines`, `N tests`) cites the enumerated file or
the command that produces the count, and the count equals the non-empty lines of that file
when the count names the file's entries. A mismatch is never decided by the check: it is
`NOT VERIFIED` until the author states the definition that produces the count, because a
summary line in the file may account for the difference. Each finding names `file:line`.

A number that ends an uppercase identifier (`P3`, `M-99`) or follows `§` is not read as a
count, unless a standalone number comes earlier on its line. Stated limits: `iOS17` or
`sha256` before a plural noun is still read as a count, and an uppercase word joined to a
number by a hyphen is read as an identifier.

```sh
# $1 = repository root; $2... = documents, relative to it.
evidence_claim_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk '
      { n++; L[n] = $0 }
      END {
        for (i = 1; i <= n; i++) {
          lo = tolower(L[i]); win = ""
          for (j = i - 2; j <= i + 2; j++) if (j >= 1 && j <= n) win = win " " L[j]
          if (lo ~ /run window|inside the run|within the run|time window|ventana|mtime/) {
            ev = (win ~ /[0-9][0-9]?:[0-9][0-9]/ || win ~ /[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]/ || win ~ /`[^`]*(stat|ls -|date|git |find )[^`]*`/)
            if (!ev) print "TEMP\t" i
          }
          rest = lo
          # F-2 (external audit): "118 packages" was not read because the noun was not listed. Packages, dependencies,
          # endpoints, sites, jobs, steps, branches, checks, and suites are sets too, and are counted (M-109).
          while (match(rest, /[0-9]+ (files|archivos|ficheros|rutas|paths|lines|líneas|entries|items|commits|tests|errors|errores|módulos|modulos|reglas|rules|casos|cases|hallazgos|findings|dimensiones|filas|funciones|elementos|packages|paquetes|dependencies|dependencias|endpoints|sites|sitios|jobs|steps|pasos|branches|ramas|checks|suites|scripts|routes|migrations|migraciones|workflows|flujos)/)) {
            cnt = substr(rest, RSTART, RLENGTH); nxt = RSTART + RLENGTH; sub(/ .*/, "", cnt)
            # A number that ends an uppercase identifier (P3, V2.32, M-99) or follows § is not counted. If a standalone number
            # comes earlier on the line, the match is kept as before. A match is only skipped, never rewritten.
            pre = substr(L[i], 1, length(lo) - length(rest) + RSTART - 1)
            if (pre ~ /(§ ?|(^|[^A-Za-z0-9])[A-Z]+-?)([0-9]+\.)*$/) {
              sub(/(§ ?|[A-Z]+-?)([0-9]+\.)*$/, "", pre)
              if (pre !~ /(^|[^A-Za-z0-9._-])[0-9]+[^A-Za-z0-9._-]/) { rest = substr(rest, nxt); continue }
            }
            p = "-"
            if (match(L[i], /`[^`]+`/)) tok = substr(L[i], RSTART + 1, RLENGTH - 2)
            else if (match(win, /`[^`]+`/)) tok = substr(win, RSTART + 1, RLENGTH - 2)
            else tok = ""
            if (tok ~ / /) p = "CMD"
            else if (tok ~ /^[A-Za-z0-9_.\/@-]+$/) p = tok
            print "CNT\t" i "\t" cnt "\t" p
            rest = substr(rest, nxt)
          }
          if (lo ~ /((^|[^a-z])(cubri|cubre|covered|covers|covera)|checked by|formatted by|linted by)/ && lo ~ /prettier|eslint|ruff|checkstyle|sqlfluff|formatter|linter|formateador/) {
            ev = (win ~ /`[^`]*(--file-info|--list-different|--show-files|--debug-check|--print-config|--list-files)[^`]*`/)
            if (!ev) print "TOOL\t" i
          }
        }
      }' "$root/$f" |
    while IFS="$(printf '\t')" read -r tag n cnt p; do
      case "$tag" in
        TEMP) echo "NOT VERIFIED EVIDENCE-001: $f:$n: a temporal claim (run window, mtime) cites no timestamp or command output; cite the stat output and the window bounds (M-109)" ;;
        TOOL) echo "NOT VERIFIED EVIDENCE-001: $f:$n: a tool is said to cover files, but no output of its own file resolution is cited (for example prettier --file-info or ruff check --show-files); a file the tool ignores is not covered, so a count of covered files is not evidence of coverage (M-109)" ;;
        CNT)
          if [ "$p" = "CMD" ]; then
            :
          elif [ -z "$p" ] || [ "$p" = "-" ] || [ ! -f "$root/$p" ]; then
            echo "NOT VERIFIED EVIDENCE-001: $f:$n: the count $cnt cites no enumerated file in the repository; cite the list or the command that produces it (M-109)"
          else
            m=$(grep -c . "$root/$p")
            [ "$m" -eq "$cnt" ] || echo "NOT VERIFIED EVIDENCE-001: $f:$n: the count $cnt does not match the $m non-empty lines of $p; state the definition that produces the count (M-109)"
          fi ;;
      esac
    done
  done
}
```

### DELIVERY-001 — An approval is bound to the artifact digest and to a distinct approver

M-114. An approval that a delivery workflow records is bound to the artifact it authorizes: it names the digest of the artifact, the gate compares that digest with the promoted artifact, and the approver is not the actor that
dispatched the run. The detector reads the workflow YAML. A workflow with a named approval and no digest
comparison is a `FAIL`; an approver read from `github.actor` or `github.triggering_actor` is a `FAIL`. The
reviewers of a platform environment are not in the repository, so their presence is `NOT VERIFIED`, never
passed. Limit: the detector reads the statement and the comparison, not the platform settings.

```sh
# M-114: an approval is bound to the artifact digest and to an approver other than the dispatcher.
# $1 = repository root; $2... = workflow YAML files, relative to it.
approval_binding_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.yml|*.yaml) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk -v file="$f" '
      { L[NR] = $0 }
      END {
        for (i = 1; i <= NR; i++) {
          if (tolower(L[i]) ~ /approved_by|approver|approval_by|aprobad/) {
            ctx = ""; for (j = i; j <= i + 2 && j <= NR; j++) ctx = ctx " " L[j]
            if (tolower(ctx) ~ /github\.(actor|triggering_actor)/)
              printf "FAIL DELIVERY-001: %s:%d: the approver is the actor that dispatched the run (github.actor); the approver must be a different person, not the dispatcher (M-114)\n", file, i
          }
        }
        for (i = 1; i <= NR; i++) {
          lo = tolower(L[i])
          if (lo ~ /approv|aprob/) { if (!app) app = i }
          if (lo ~ /sha256|digest|checksum/) dig = 1
          if (lo ~ /sha256sum -c|digest.*(==|!=)|\[.*(sha|digest).*(=|!=)|cmp /) cmp = 1
          if (lo ~ /^[ \t]*environment:/ && !env) env = i
        }
        if (app && !(dig && cmp))
          printf "FAIL DELIVERY-001: %s:%d: an approval is named and the digest of the artifact is not compared with it; the approval is not bound to the artifact it authorizes (M-114)\n", file, app
        if (app && env)
          printf "NOT VERIFIED DELIVERY-001: %s:%d: the reviewers of the environment are configured on the platform and are not read from the repository; the separation of the approver is not verified here (M-114)\n", file, env
      }' "$root/$f"
  done
}
```

### DELIVERY-002 — Gates and deploy consume the built artifact, not a re-checkout of a dispatched ref

M-116. A delivery workflow that checks out a dispatched ref (`ref:` read from `inputs.` or
`github.event.inputs`) and then deploys or publishes in the same file runs its gates and its deploy on a
source tree that is not the artifact that was verified. The gates and the deploy consume the built artifact by
its digest. The detector reports the checkout with `file:line`.

```sh
# M-116: gates and deploy consume the built artifact by digest, never a re-checkout of a dispatched ref.
# $1 = repository root; $2... = workflow YAML files, relative to it.
artifact_ref_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.yml|*.yaml) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk -v file="$f" '
      { lo = tolower($0)
        if (lo ~ /ref:.*(inputs\.|github\.event\.inputs)/ && !rf) rf = NR
        if (lo ~ /deploy|publish|upload|kubectl|gh release|helm (upgrade|install)/ && !dp) dp = NR
      }
      END {
        if (rf && dp)
          printf "FAIL DELIVERY-002: %s:%d: a dispatched ref is checked out and a deploy follows in the same file; the gates and the deploy must consume the built artifact by its digest (M-116)\n", file, rf
      }' "$root/$f"
  done
}
```

### IMPORT-001 — A module that a test can import runs no effect at import

M-117. A source module performs no effect when it is imported: a column-zero call such as `main().catch(...)` or
a column-zero `process.` assignment runs at import, so a test that imports the module runs the program. The
effect moves into a function that the entry point calls. A module with a `require.main === module` or
`import.meta.main` guard is `NOT VERIFIED` until the reviewer confirms the guard covers the call. Limit: a
module-scope assignment whose right side is a call (`const x = f()`) is not read; the reviewer checks it.

```sh
# M-117: a module that a test can import runs no effect at import. A column-zero call or a
# process assignment is an effect; a declaration, an import, or an export is not.
# $1 = repository root; $2... = source files, relative to it.
import_effect_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*.d.ts|*/test/*|*/tests/*|*__tests__*|*/testing/*) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk -v file="$f" '
      /^(export|import|const|let|var|function|async|class|type|interface|enum|return|if|for|while|switch|try|describe|it|test|beforeAll|beforeEach|afterAll|afterEach)[ (]/ { next }
      /^[ \t]*$/ || /^[ \t]*(\/\/|\/\*|\*)/ || /^[})\]]/ { next }
      /require\.main *=== *module|import\.meta\.main|import\.meta\.url *===/ { guard = NR; next }
      /^[A-Za-z_$][A-Za-z0-9_$.]*\(/ || /^process\.[A-Za-z.]+ *=[^=]/ { if (!first) first = NR; n++ }
      END {
        if (n && guard)
          printf "NOT VERIFIED IMPORT-001: %s:%d: a module-scope call sits beside a main guard at line %d; the reviewer confirms the guard covers it (M-117)\n", file, first, guard
        else if (n)
          printf "FAIL IMPORT-001: %s:%d: a module-scope call runs an effect when the module is imported; move it into a function that the entry point calls (M-117)\n", file, first
      }' "$root/$f"
  done
}
```

### EXEC-001 — A claim that an agent or a prompt ran cites the client invocation

M-115. A report that says an agent or a prompt was executed cites the client invocation that ran it: a session,
a client command, or its transcript. A direct call to the program (`node`, `npx`, `bun`) proves the program, not
the agent behavior, so a claim that cites only a direct call, or names the direct call as the way it ran, is
`NOT VERIFIED` (M-115). The detector reads the report text within two lines of the claim.

```sh
# M-115: a claim that an agent or a prompt ran cites the client invocation, not a direct CLI call.
# $1 = repository root; $2... = report documents, relative to it.
exec_claim_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk -v file="$f" '
      { L[NR] = $0 }
      END {
        for (i = 1; i <= NR; i++) {
          # The file name AGENTS.md is not an agent; "." keeps the sentence stop that the file name had.
          lo = tolower(L[i]); gsub(/agents\.md/, ".", lo)
          # "ran" counts only as the word "ran" or "reran": inside another word (branch, range) it is masked before the
          # claim pattern reads the line.
          rest = lo; lo = ""
          while (match(rest, /[a-z]*ran[a-z]*/)) {
            word = substr(rest, RSTART, RLENGTH)
            if (word != "ran" && word != "reran") gsub(/ran/, "r_n", word)
            lo = lo substr(rest, 1, RSTART - 1) word; rest = substr(rest, RSTART + RLENGTH)
          }
          lo = lo rest
          # M-115: the claim words include the behavior of an agent (conducta, comportamiento, behavior, "se respalda"),
          # not only "ran"; a report that backs the behavior of an agent with direct commands is the same claim (F-4).
          if (lo ~ /(prompt|agent|agente)[^.;]{0,40}(ejecut[^ ]*|executed|ran|conducta|comportamiento|behavio[u]?r|respald[^ ]*|backed by|supported by)( |$)|(ejecut[^ ]*|executed|ran)[^.;]{0,20}(prompt|agent|agente)|(conducta|comportamiento|behavio[u]?r)[^.;]{0,40}(prompt|agent|agente)|ran through the agent/) {
            ctx = ""; for (j = i - 2; j <= i + 2; j++) if (j >= 1 && j <= NR) ctx = ctx " " tolower(L[j])
            agent = (ctx ~ /opencode run|ses_|session|sesi.n|transcript|transcripci.n|client session|slash command|\/[a-z][a-z-]+ /)
            direct = (ctx ~ /directamente|directly|direct cli|invocaci.n directa|direct invocation|comandos directos|direct commands|`node|`npx|`bun|`tsx/)
            if (!agent || direct)
              printf "NOT VERIFIED EXEC-001: %s:%d: an agent or prompt execution is claimed with no client invocation (a session, a client command, or its transcript); a direct CLI call proves the program, not the agent behavior (M-115)\n", file, i
          }
        }
      }' "$root/$f"
  done
}
```

### GATE-002 — A gate step never fails silently

M-123. A gate step is never allowed to fail silently. A workflow step or a shell line that runs a gate (tests, lint, typecheck, audit, a secret or static scan,
build, a format check) and carries `|| true` or `continue-on-error: true` lets a failing gate pass. The check reads the
line and the three lines around it, so a `continue-on-error` key is read with the step's `run` or `name`. A line that
swallows the failure of a non-gate command is not a finding.

```sh
# M-123: a gate step never fails silently. $1 = repository root; $2... = workflow and shell files, relative to it.
gate_swallow_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.yml|*.yaml|*.sh) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk -v file="$f" '
      { L[NR] = $0 }
      END {
        for (i = 1; i <= NR; i++) {
          if (L[i] !~ /\|\| *true|continue-on-error: *true/) continue
          ctx = ""; for (j = i - 3; j <= i + 3; j++) if (j >= 1 && j <= NR) ctx = ctx " " tolower(L[j])
          if (ctx ~ /(npm|pnpm|yarn|bun) (run )?(test|lint|typecheck|build|audit|check)|tsc|eslint|prettier|vitest|jest|pytest|ruff|gitleaks|semgrep|trivy|snyk|--check|secret|scan|audit|verify|gate/)
            printf "FAIL GATE-002: %s:%d: a gate step is allowed to fail (|| true or continue-on-error); the gate must fail the pipeline, and a failure gets a bounded fix or a rollback (M-123)\n", file, i
        }
      }' "$root/$f"
  done
}
```

### CLAIM-002 — A redaction claim is contradicted by the artifact it cites

M-124. A redaction claim is kept only when the artifact it cites carries no personal field. A document that says a field, a value, or a personal datum is redacted, and cites an artifact in the same
passage, is checked against that artifact. The artifact still carries an author field, an e-mail address, or a
personal key, so the claim is contradicted and is a `FAIL` with the artifact path. The check reads the claim within two
lines and the backticked paths in that window; a path that does not resolve in the repository is `NOT VERIFIED`
through `ARTIFACT-001`, not here. Limit: the fields are recognized by name, so a personal value stored under an
unlisted name is the reviewer's to read.

```sh
# M-124: a redaction claim is contradicted by the cited artifact. $1 = repository root; $2... = documents.
redaction_claim_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk '
      { L[NR] = $0 }
      END {
        for (i = 1; i <= NR; i++) {
          if (tolower(L[i]) !~ /redact/) continue
          for (j = i - 2; j <= i + 2; j++) {
            if (j < 1 || j > NR) continue
            s = L[j]
            while (match(s, /`[A-Za-z0-9_.\/-]+\.(json|txt|log|md|ya?ml|csv)`/)) {
              print substr(s, RSTART + 1, RLENGTH - 2)
              s = substr(s, RSTART + RLENGTH)
            }
          }
        }
      }' "$root/$f" | sort -u | while IFS= read -r p; do
      [ -f "$root/$p" ] || continue
      if grep -qiE '("?(author|authorEmail|email|e-mail|committer)"?) *[:=]|[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[a-z]{2,}' "$root/$p"; then
        echo "FAIL CLAIM-002: $f: a redaction claim cites $p, which still carries author or e-mail fields (M-124)"
      fi
    done
  done
}
```

### CI-001, NODE-001, DEP-RANGE-001 — Baseline health findings

M-112: the health probe reports three baseline conditions as findings that never block an
unrelated task, and never as passing. `CI-001`: no CI configuration is tracked, so the
delivery gates do not run automatically. `NODE-001`: the Node major declared in `.nvmrc`,
`.node-version`, `package.json` `engines`, and CI `node-version` differs across the project.
`DEP-RANGE-001`: a runtime dependency declares a caret or tilde range. A missing declaration
of Node is `NOT VERIFIED`, never clean.

```sh
# $1 = repository root. CI-001: a tracked CI configuration is required to report the gates as automated.
ci_presence_check() {
  root="$1"; list=$(ci_files_check "$root")
  if [ -n "$list" ]; then echo "PASS CI-001: CI configuration tracked: $(printf '%s' "$list" | tr '\n' ' ')"
  else echo "FINDING CI-001: no CI configuration is tracked (.github/workflows, .gitlab-ci.yml, azure-pipelines.yml, Jenkinsfile, .circleci, bitbucket-pipelines.yml); the delivery gates are not run automatically (M-112)"; fi
}

# $1 = repository root. NODE-001: the declared Node major must agree across the project.
node_drift_check() {
  root="$1"
  rows=$( {
    [ -f "$root/.nvmrc" ] && printf '%s\t%s\n' ".nvmrc" "$(head -1 "$root/.nvmrc")"
    [ -f "$root/.node-version" ] && printf '%s\t%s\n' ".node-version" "$(head -1 "$root/.node-version")"
    [ -f "$root/package.json" ] && awk -F'"' '/"node"[[:space:]]*:/ { print "package.json\t" $4 }' "$root/package.json"
    for c in $(ci_files_check "$root"); do
      awk -v c="$c" '/node-version/ { v = $0; sub(/.*node-version:[[:space:]]*/, "", v); gsub(/[" ]/, "", v); print c "\t" v }' "$root/$c"
    done
  } )
  [ -n "$rows" ] || { echo "NOT VERIFIED NODE-001: no Node version is declared in .nvmrc, .node-version, package.json engines, or CI, so drift is not verified (M-112)"; return 0; }
  majors=$(printf '%s\n' "$rows" | awk -F'\t' '{ v = $2; sub(/^[^0-9]*/, "", v); sub(/[^0-9].*/, "", v); if (v != "") print v }' | sort -u)
  if [ "$(printf '%s\n' "$majors" | grep -c .)" -gt 1 ]; then
    printf '%s\n' "$rows" | awk -F'\t' '{ print "FINDING NODE-001: " $1 " declares Node " $2 "; the declared majors differ across the project (M-112)" }'
  else
    echo "PASS NODE-001: one Node major declared across the project: $(printf '%s' "$majors" | tr '\n' ' ')"
    # M-80 / task-to-code step 11: the gates run on the pinned major. A runtime that differs from the
    # pin means the result holds only for the active major, so it is NOT VERIFIED for the pinned one.
    pinned=$(printf '%s\n' "$majors" | head -1)
    if ! command -v node >/dev/null 2>&1; then
      echo "NOT VERIFIED NODE-001: no node runtime is available, so the active major is not compared with the pinned Node $pinned (M-80)"
    else
      active=$(node -p 'process.versions.node.split(".")[0]' 2>/dev/null)
      if [ -n "$active" ] && [ "$active" != "$pinned" ]; then
        echo "NOT VERIFIED NODE-001: the gates ran on Node $active and the project pins Node $pinned; the result holds only for Node $active, so it is NOT VERIFIED for the pinned major (M-80)"
      fi
    fi
  fi
}

# $1 = repository root. DEP-RANGE-001: runtime dependencies pinned to an exact version or a recorded range.
dep_range_check() {
  root="$1"
  files=$( (git -C "$root" ls-files 2>/dev/null) || (cd "$root" && find . -type f | sed 's#^\./##') )
  printf '%s\n' "$files" | grep -E '(^|/)package\.json$' | grep -v node_modules | while read -r p; do
    awk -v f="$p" '
      /"dependencies"[[:space:]]*:[[:space:]]*\{/ { inb = 1; next }
      inb && /^[[:space:]]*\}/ { inb = 0 }
      inb && /"[^"]+"[[:space:]]*:[[:space:]]*"[~^]/ { print "FINDING DEP-RANGE-001: " f ":" NR ": a caret or tilde range in runtime dependencies; pin the version or record why the range is accepted (M-112)"; hit++ }
      END { if (!hit) print "PASS DEP-RANGE-001: " f " has no caret or tilde range in runtime dependencies" }
    ' "$root/$p"
  done
}
```

### BEHAVIOR-001 — A removed or renamed test case is an approved behavior change

M-94: a test case that existed in the base revision and is absent from the working copy
was removed or renamed, and that is a change of behavior, not of form. The check
compares the titles of `describe`, `test`, and `it` in each test file the change set
modifies against the base revision. A title that disappeared is a `FAIL` unless the
approved scope manifest names it on a line of its own, in the form
`behavior: <exact title>`. The manifest is the one recorded at alignment (M-90), so the
removal is a decision the user approved, not a by-product of a rewrite.

**Scope limit.** The check reads titles. A test whose title is unchanged and whose
expectation changed is not seen here; that is judged under Dimension 7 by reading the
assertion, and it is reported as a finding until the reader confirms it.

```sh
# $1 = repository root; $2 = base revision; $3 = approved scope manifest; $4... = changed files, relative to root.
test_titles() {
  grep -oE "(^|[^A-Za-z0-9_.])(test|it|describe)\(['\"\`][^'\"\`]+" | sed -E "s/.*\((['\"\`])//" | sort -u
}

test_title_removal_check() {
  root="$1"; base="$2"; manifest="$3"; shift 3
  work="$(mktemp -d)" || return 1
  for f in "$@"; do
    case "$f" in *.test.*|*.spec.*) ;; *) continue ;; esac
    git -C "$root" cat-file -e "$base:$f" 2>/dev/null || continue
    git -C "$root" show "$base:$f" | test_titles > "$work/before"
    if [ -f "$root/$f" ]; then test_titles < "$root/$f" > "$work/after"; else : > "$work/after"; fi
    comm -23 "$work/before" "$work/after" | while IFS= read -r title; do
      grep -qxF -- "behavior: $title" "$manifest" 2>/dev/null && continue
      echo "FAIL BEHAVIOR-001: $f:1: test case \"$title\" was removed or renamed and the approved manifest does not name it as a behavior change (M-94)"
    done
  done
  rm -rf "$work"
}
```

### PREFLIGHT-001 — The repository state is recorded before alignment

M-95: before alignment the state of the target repository is recorded: the branch, the
HEAD, and `git status --porcelain`. A detached HEAD stops alignment, because a change set
has no branch to belong to, and the branch is asked for (`AGENTS.md`, Task Branch
Policy). A working tree with uncommitted paths stops alignment unless the task checkpoint
records them in a `working tree:` line as preserved, so no unrecorded user work is
carried into a change set. The check reads state only and never modifies the repository.

```sh
# $1 = repository root; $2 = task checkpoint (optional), absolute path in the handoff directory.
preflight_state_check() {
  root="$1"; checkpoint="${2:-}"
  git -C "$root" rev-parse --git-dir >/dev/null 2>&1 ||
    { echo "NOT VERIFIED PREFLIGHT-001: $root is not a git repository, so the state was not recorded"; return 0; }
  ref="$(git -C "$root" symbolic-ref --short -q HEAD 2>/dev/null)"
  [ -n "$ref" ] || echo "FAIL PREFLIGHT-001: $root: HEAD is detached; alignment stops and the branch is asked for (M-95)"
  dirty="$(git -C "$root" status --porcelain 2>/dev/null)"
  if [ -n "$dirty" ]; then
    n="$(printf '%s\n' "$dirty" | wc -l | tr -d ' ')"
    if [ -n "$checkpoint" ] && [ -f "$checkpoint" ] && grep -q '^working tree:' "$checkpoint"; then
      :
    else
      echo "FAIL PREFLIGHT-001: $root: $n uncommitted path(s) and no recorded state; alignment stops until the user decides to preserve or include them (M-95)"
    fi
  fi
}
```

### A11Y-002 — A live announcement with no Android path

Audit Dimension 9 and `skills/accessibility/SKILL.md`. An announcement made
through `AccessibilityInfo.announceForAccessibility` reaches iOS only. A change
that announces a state change and sets no `accessibilityLiveRegion` anywhere in
the change set has no Android path for it, so the platform verdict is
`NOT VERIFIED` for Android, never `PASS`. This detector reads the change set as a
whole: a live region on another changed file is an Android path.

```sh
# $1 = repository root; $2... = changed or tracked source files, relative to it.
a11y_android_path_check() {
  root="$1"; shift
  live=""
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*) continue ;; esac
    grep -q "accessibilityLiveRegion" "$root/$f" 2>/dev/null && live=1
  done
  [ -n "$live" ] && return 0
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*) continue ;; esac
    n="$(grep -n "announceForAccessibility" "$root/$f" 2>/dev/null | head -n 1 | cut -d: -f1)"
    [ -n "$n" ] && echo "NOT VERIFIED A11Y-002: $f:$n:  (announced on iOS only: no accessibilityLiveRegion in the change set; enumerate each status branch and set the live region on Android, Dimension 9)"
  done
}
```

### CHECK-001 — Phase checklist format and derivation

A phase checklist is valid when every line uses the state format and every
step names the artifact it produces. This check is repeatable and does not
depend on the language or the framework.

```sh
# The format: [ x ], [   ] or [ ! ] followed by the step.
# One to three spaces is accepted for the pending state, so a spacing
# difference is not reported as a defect.
checklist() {
  printf '%s\n' "$@" | grep -nvE '^\[( {1,3}| x | ! )\] .+' |
    sed 's/^/  FAIL invalid checklist line: /'
}

# The canonical phase names, read from the workflow that defines them, so the
# check never drifts from its source of truth.
phase_names() {
  for candidate in \
    "${AI_ENGINEERING_ROOT:+$AI_ENGINEERING_ROOT/workflows/task-to-code.md}" \
    "workflows/task-to-code.md" \
    "../../workflows/task-to-code.md"; do
    [ -n "$candidate" ] && [ -f "$candidate" ] || continue
    grep -hoE '^## Phase [0-9]+ .+' "$candidate" |
      sed -E 's/^## Phase [0-9]+[[:space:]]*[^[:alnum:]]*[[:space:]]*//' |
      tr '[:upper:]' '[:lower:]' | paste -sd'|' - && return 0
  done
  return 1
}

# The derivation: a step is not the name of a phase
checklist_not_phase_names() {
  names="$(phase_names)" || {
    echo "  FAIL canonical phase names not found: set AI_ENGINEERING_ROOT"
    return 1
  }
  printf '%s\n' "$@" |
    grep -iE "^\[( {1,3}| x | ! )\][[:space:]]*($names)[[:space:]]*$" |
    sed 's/^/  FAIL step is a phase name: /'
}

# A phase plan is not a phase checklist: the two artifacts are not the same
checklist_not_a_plan() {
  total=$(printf '%s\n' "$@" | grep -cE '^\[( {1,3}| x | ! )\] ')
  plans=$(printf '%s\n' "$@" | grep -cE '^\[( {1,3}| x | ! )\] [0-9]+\. ')
  if [ "$total" -gt 0 ] && [ "$total" -eq "$plans" ]; then
    echo "  FAIL this is a phase plan, not a phase checklist"
  fi
}
```

A compliant checklist passes all three checks. The pending state accepts one
to three spaces, so `[ ]` and `[   ]` are the same state and a spacing
difference is never the finding; the canonical rendering stays `[   ]`. A
checklist of phase names, such as "Implement", fails the second one, because
the names are read from `workflows/task-to-code.md` and not from a fixed
list. A phase plan passed as a checklist fails the third one, because the two
artifacts are not the same thing. A step states the
concrete thing it creates or verifies — "the store reducers", "the MSAL
sign-in flow", "the cart view" — and its artifact comes from the plan the
step was derived from, so the step text does not repeat the path.

The scenarios the derivation must cover are listed in
`workflows/session-resilience.md` ("Scenarios the checklist must cover").

### CHECK-002 — Phase plan and phase boundary gate

The phase plan lists the phases the task will go through, each with its
outcome. The boundary report states what was produced, what remains, what the
next phase adds, and the resume point; when another phase remains, it asks for
approval to start it. Both use the same states as the checklist.

```sh
# The phase plan format: [   ], [ x ] or [ ! ] followed by the phase
check_phase_plan() {
  printf '%s\n' "$@" | grep -nvE '^\[(   | x | ! )\] [0-9]+\. .+' |
    sed 's/^/  FAIL invalid phase plan line: /'
}

# The boundary report states produced, remaining, next, resume, and asks
check_boundary_report() {
  report="$(printf '%s\n' "$@")"
  printf '%s\n' "$report" | grep -qiE 'hecho|done|produced' ||
    echo "  FAIL boundary report does not say what was produced"
  printf '%s\n' "$report" | grep -qiE 'pendiente|remaining|falta' ||
    echo "  FAIL boundary report does not say what remains"
  printf '%s\n' "$report" | grep -qiE 'reanuda|resume' ||
    echo "  FAIL boundary report does not give the resume point"
  printf '%s\n' "$report" | grep -qiE 'siguiente fase|next phase' ||
    echo "  FAIL boundary report does not say what the next phase adds"

  # When another phase remains, the boundary asks for approval to start it.
  if ! printf '%s\n' "$report" |
       grep -qiE 'última fase|ultima fase|last phase|no further phase'; then
    printf '%s\n' "$report" |
      grep -qiE 'aprob|approve starting|do you approve' ||
      echo "  FAIL boundary report does not ask for approval to start the next phase"
  fi
}
```

A compliant plan passes the first check, and a compliant boundary report
passes the second one. A plan whose phases are phase names without an
outcome, or a boundary report that omits what the next phase adds or the
approval question, is a finding. A report for the last phase is exempt from
the question, because there is no transition to approve. The phases the plan
lists are the canonical ones of `workflows/task-to-code.md`, restricted to
the ones the task needs, so the sequence is derived from the task and never
fixed.

### GATE-001 — No installation path bypasses the approval gate

Packages are installed as an **installation package**, evaluated once. An
instruction that installs a package without the package evaluation is a
`FAIL`, whatever step it belongs to.

```sh
# Instrucciones que instalan paquetes sin pasar por la puerta
grep -rnE '\b(npm|pnpm|yarn|bun|pip|pip3|poetry|uv|cargo|gem|composer|dotnet|mvn|gradle)\s+(install|add|i|get)\s+[@<a-zA-Z0-9_./-]+' \
  --include='*.md' AGENTS.md workflows/ commands/ skills/ references/ 2>/dev/null |
  awk '{ c=tolower($0); sub(/^[^:]*:[0-9]+:/, "", c);
         if (c !~ /approval|approve|authorized|gate|installation package|installation list|package|never|without|only after|npx /) print }' |
  sed 's/^/  /'
```

A line that installs a package and does not reference the approval gate is a
finding. The expected result is no output.

### FILE-001 — Unit folder, test co-location, and test-support separation

Where the ecosystem supports it, a unit with multiple related artifacts
(implementation, test, styles, stories, subcomponents) lives in a dedicated
unit folder with the test next to the unit. `Component.tsx` +
`Component.test.tsx` + `Component/` as siblings is `FAIL` (P2).

A test case never sits at the root of the source tree or of a layer folder,
and a support location never contains test cases. TypeScript and JavaScript:
`foo.ts` and `foo.test.ts` share a folder; an API-surface test that no single
unit owns is named `*.integration.test.*` or lives under `tests/integration/`;
shared support lives in `testing/`, and a `test/` or `tests/` folder directly
under `src/` is not a support location.

```sh
# (a) A test case at the root of the source tree
find src -mindepth 1 -maxdepth 1 -type f \
  \( -name '*.test.*' -o -name '*.spec.*' \) |
  sed 's/^/  FAIL test at the source root: /'

# (b) A support location that holds test cases
for dir in src/testing src/test src/tests test/support spec/support; do
  [ -d "$dir" ] || continue
  find "$dir" -type f \( -name '*.test.*' -o -name '*.spec.*' \) |
    sed "s|^|  FAIL test case inside the support location $dir: |"
done

# (c) A src/test folder that holds only support files
if [ -d src/test ] &&
   ! find src/test -type f \( -name '*.test.*' -o -name '*.spec.*' \) | grep -q .; then
  echo "  FAIL src/test holds no test case: use src/testing for support"
fi

# (d) A test inside src/ with no sibling unit and no integration mark
find src -type f \
  \( -name '*.test.ts' -o -name '*.test.tsx' \
     -o -name '*.spec.ts' -o -name '*.spec.tsx' \) |
grep -v '\.integration\.test\.' |
while read -r test_file; do
  dir="$(dirname "$test_file")"
  base="$(basename "$test_file")"
  stem="${base%%.test.*}"
  stem="${stem%%.spec.*}"
  found=0
  for ext in ts tsx js jsx mts cts; do
    [ -f "$dir/$stem.$ext" ] && found=1
  done
  [ "$found" -eq 0 ] &&
    echo "  FAIL detached test: $test_file has no sibling unit"
done
```

**Per-ecosystem test location.** A test file outside its allowed location is
a `FAIL`. The allowed locations are the ones the applicability matrix in
`skills/implementation-recipes/SKILL.md` defines:

| Ecosystem | Allowed test location | Flagged when |
|---|---|---|
| TypeScript, JavaScript, React, Next.js, Angular, Vue, Svelte, Solid, React Native, Ionic, Capacitor | Next to the unit (`*.test.*`, `*.spec.ts`), or `tests/integration/`, or `*.integration.test.*` | A test at the source root or with no sibling unit |
| Python | `test_*.py` next to the module, or the project's `tests/` tree | A `test_*.py` at the source root |
| Go | `_test.go` in the package directory | A `_test.go` whose directory has no non-test `.go` file |
| Rust | `tests/` at the crate root, or an inline `#[cfg(test)]` module | A `*_test.rs` or `*_tests.rs` file inside `src/` |
| Java, Kotlin | `src/test/java` or `src/test/kotlin`, mirrored package | A `*Test.java`, `*Tests.java`, or `*Test.kt` under `src/main` |
| C#/.NET | A test project (`tests/`, `*.Tests/`) | A `*Tests.cs` under `src/` |
| PHP | `tests/`, mirrored namespace | A `*Test.php` under `src/` |
| Ruby | `spec/`, mirroring `lib/` | A `*_spec.rb` under `lib/` |
| SQL | Not applicable — no test artifact | — |

```sh
# Python: a test module at the source root
find src -mindepth 1 -maxdepth 1 -name 'test_*.py' |
  sed 's/^/  FAIL root-level Python test: /'

# Go: a test file whose directory has no non-test Go file
find . -name '*_test.go' -not -path '*/node_modules/*' | while read -r t; do
  d="$(dirname "$t")"
  [ -z "$(find "$d" -maxdepth 1 -name '*.go' ! -name '*_test.go' | head -1)" ] &&
    echo "  FAIL detached Go test: $t"
done

# Rust: a test file inside src/
find src -type f \( -name '*_test.rs' -o -name '*_tests.rs' \) |
  sed 's/^/  FAIL Rust test inside src: /'

# Java, Kotlin: a test under the production source root
find src/main -type f \
  \( -name '*Test.java' -o -name '*Tests.java' -o -name '*Test.kt' \) |
  sed 's#^#  FAIL test under src/main: #'

# C#/.NET and PHP: a test under the production source root
find src -type f \( -name '*Tests.cs' -o -name '*Test.php' \) \
  -not -path '*/test*' |
  sed 's/^/  FAIL test under src: /'

# Ruby: a spec under lib/
find lib -type f -name '*_spec.rb' | sed 's/^/  FAIL spec under lib: /'
```

A `FAIL` is P2: move the test next to its unit or into the mirrored test
tree, give the integration test its explicit name or tree, or rename the
support location. The check never reorganizes code; it reports `file:line`
evidence.

### COMMIT-001 — Every proposed commit group is self-contained

M-05 and M-71: a commit group is proposed only when its files are reviewable and
buildable without the uncommitted files of another group. Each relative import of
a changed source file must resolve to a file in the same group or to a file tracked
at the base revision. Each file that a changed decision record cites by name must be
in the same group or at the base. A reference that resolves only to an uncommitted
file of another group is a `FAIL`: that group cannot be committed or reviewed alone.
The check runs once per proposed group from `workflows/commit.md` (Phase 11). It reads
the working tree and the base revision and never stages anything.

```sh
# $1 = repository root; $2 = base revision (HEAD); $3... = the files of ONE proposed commit group, relative to root.
commit_group_closure_check() {
  root="$1"; base="$2"; shift 2
  git -C "$root" rev-parse --verify -q "$base^{commit}" >/dev/null 2>&1 ||
    { echo "NOT VERIFIED COMMIT-001: base revision $base does not resolve, so the group closure is not checked"; return 0; }
  group="$(printf '%s\n' "$@")"
  basefiles="$(git -C "$root" ls-tree -r --name-only "$base")"
  for f in "$@"; do
    [ -f "$root/$f" ] || continue
    case "$f" in
      *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs)
        dir="$(dirname "$f")"
        grep -nE "(from|import)[[:space:]]*\(?[[:space:]]*['\"]\.\.?/" "$root/$f" 2>/dev/null |
        while IFS= read -r hit; do
          ln="${hit%%:*}"
          spec="$(printf '%s\n' "$hit" | sed -E "s/.*[\"'](\.[^\"']*)[\"'].*/\1/")"
          target="$(printf '%s/%s\n' "$dir" "$spec" | awk -F/ '{ n = 0; for (i = 1; i <= NF; i++) { if ($i == "" || $i == ".") continue; if ($i == "..") { if (n > 0) n--; continue } p[++n] = $i } s = ""; for (i = 1; i <= n; i++) s = s (i > 1 ? "/" : "") p[i]; print s }')"
          resolved=0
          for cand in "$target" "$target.ts" "$target.tsx" "$target.js" "$target.jsx" "$target/index.ts" "$target/index.tsx" "$target/index.js"; do
            if printf '%s\n' "$group" | grep -qxF -- "$cand" || printf '%s\n' "$basefiles" | grep -qxF -- "$cand"; then resolved=1; break; fi
          done
          [ "$resolved" = 1 ] || echo "FAIL COMMIT-001: $f:$ln: import $spec resolves neither in this commit group nor at $base (M-05, M-71)"
        done ;;
      *.md)
        grep -oE '[A-Za-z0-9_./-]+\.(ts|tsx|js|jsx|mjs|cjs|sql)' "$root/$f" 2>/dev/null | sort -u |
        while IFS= read -r tok; do
          name="$(basename "$tok")"
          printf '%s\n%s\n' "$group" "$basefiles" |
            awk -v b="$name" 'BEGIN { ok = 0 } { n = split($0, a, "/"); if (a[n] == b) ok = 1 } END { exit ok ? 0 : 1 }' ||
            echo "FAIL COMMIT-001: $f: cites $tok, which is neither in this commit group nor at $base (M-65)"
        done ;;
    esac
  done
}
```

### COMMIT-002 — Every commit a proposal carries is in the approved scope

M-87: a proposed commit or pull request carries only the commits of the approved scope.
A branch stacked on another task's commits carries them into `base..HEAD`; the external
audit found nine commits of other tasks in a branch that was meant to ship one change. A
commit in `base..HEAD` that touches a file the approved scope manifest does not name is a
`FAIL` that blocks the proposal until the user either rebases the branch onto the base or
accepts the commit in writing (`workflows/commit.md`, Phase 1).

```sh
# $1 = base revision; $2 = approved scope manifest (one approved path per line).
out_of_scope_commit_check() {
  base="$1"; manifest="$2"
  [ -f "$manifest" ] || { echo "NOT VERIFIED COMMIT-002: no approved scope manifest, so the commits of $base..HEAD were not attributed"; return 0; }
  git rev-list --reverse "$base"..HEAD | while IFS= read -r c; do
    git show --name-only --format= "$c" | sed '/^$/d' | while IFS= read -r p; do
      grep -qxF -- "$p" "$manifest" || {
        echo "FAIL COMMIT-002: $c $(git log -1 --format=%s "$c"): touches $p, which the approved manifest does not name (M-87)"
        break
      }
    done
  done
}
```

A branch whose commits touch only manifest paths prints nothing. A stacked branch prints
one `FAIL` per foreign commit, with the commit, its subject, and the first path outside the
manifest. The check runs in the commit proposal before Phase 13.

### BOUND-001 — A declared timeout is proven by a test that holds the dependency

M-54 and M-76: a declared bound (a timeout option, a busy or lock wait, a deadline)
is proven only by a test in which the dependency never resolves, under controlled
time, and whose terminal state is asserted. A test that makes the dependency return
a timeout result proves the dependency, not the bound. The detector covers declared
bounds, not only HTTP calls: a SQLite `busy_timeout`, a `BEGIN IMMEDIATE` wait, a
lock or statement timeout, and a broker or process deadline are declared bounds too.
For each changed source file that declares a bound, a test that imports
the module must hold the dependency so that it never settles, by a never-resolving
promise, a second connection that holds the lock, or an equivalent construct. The
detector identifies candidates; the reviewer confirms that the test asserts the
terminal state the user sees. A finding cites the line that declares the bound,
not a fixed line 1 (V3.15) and not a comment that names it (V3.25).

```sh
# $1 = repository root; $2... = changed or tracked source files; then `--`; then the test files, relative to root.
bound_test_check() {
  root="$1"; shift
  srcs=""; tests=""; mode=src
  for a in "$@"; do
    if [ "$a" = "--" ]; then mode=tests; continue; fi
    if [ "$mode" = src ]; then srcs="$srcs$a
"; else tests="$tests$a
"; fi
  done
  printf '%s' "$srcs" | while IFS= read -r f; do
    [ -n "$f" ] && [ -f "$root/$f" ] || continue
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*|*/testing/*) continue ;; esac
    # F-3 (external audit): AbortSignal.timeout(ms), AbortSignal.any, and a setTimeout that aborts a
    # request are declared bounds too; a vocabulary without them reads the bound as absent (M-54, M-76).
    bound_re='(busy_timeout|timeoutMs|timeout[[:space:]]*[:=]|AbortSignal\.timeout[[:space:]]*\(|AbortSignal\.any[[:space:]]*\(|setTimeout[[:space:]]*\(|lock_timeout|statement_timeout|deadline[[:space:]]*[:=]|BEGIN IMMEDIATE|maxAttempts|max_attempts|retries[[:space:]]*[:=]|attempts[[:space:]]*[:=]|retryBudget|max_retries)'
    grep -qE "$bound_re" "$root/$f" || continue
    # V3.25: cite the line that declares the bound, not a comment that names it.
    # awk emits NR for every line after dropping // and /* comment text, so the
    # first surviving match is the declaration line (contract at line 3705).
    bound_line=$(awk '{ t=$0; sub(/\/\/.*/, "", t); sub(/\/\*.*/, "", t); print NR ":" t }' "$root/$f" | grep -E "$bound_re" | head -n 1 | cut -d: -f1)
    [ -n "$bound_line" ] || bound_line=1
    mod="$(basename "$f")"; mod="${mod%.*}"
    importers="$(printf '%s' "$tests" | while IFS= read -r t; do
      [ -n "$t" ] && [ -f "$root/$t" ] || continue
      grep -qE "^import .*from ['\"][^'\"]*$mod(\.[a-z]+)?['\"]" "$root/$t" && printf '%s\n' "$t"
    done)"
    if [ -z "$importers" ]; then
      echo "FAIL BOUND-001: $f:$bound_line: a bound is declared, and no test imports $mod to hold its dependency (M-54, M-76)"
      continue
    fi
    held="$(printf '%s\n' "$importers" | while IFS= read -r t; do
      grep -lE 'new Promise(<[^>]*>)?\(\( *\) *=>|never (resolves|settles)|BEGIN IMMEDIATE|holds? the (lock|connection)' "$root/$t" 2>/dev/null
    done)"
    [ -n "$held" ] || echo "FAIL BOUND-001: $f:$bound_line: no test that imports $mod holds the dependency so that it never resolves; the bound is not proven (M-54, M-76)"
  done
}
```

### COMMENT-001 — An ordering or return claim in a comment is checked against the code

M-65 and the comment-accuracy rule of Dimension 3: a comment that states the order
in which data is produced, the cursor or traversal that produces it, or the most or
least recent item is a claim about the code. The claim is checked against the
function it documents and against its return type. The detector lists the changed comments that carry an ordering or traversal claim, so that none is missed. Each
listed comment is `NOT VERIFIED` until the reviewer cites the code that decides it,
and a comment the code contradicts is a finding of the change, with both lines.

```sh
# $1 = repository root; $2... = changed or tracked TypeScript or JavaScript files, relative to root.
comment_claim_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    grep -nE '^[[:space:]]*(\*|//|/\*\*)' "$root/$f" 2>/dev/null |
    grep -iE 'order|ordered|sorted|sort|recent|newest|oldest|cursor|recorr|traverse|iterat|ascending|descending|orden|más reciente|mas reciente' |
    while IFS= read -r hit; do
      echo "NOT VERIFIED COMMENT-001: $f:${hit%%:*}: a comment states an ordering or traversal claim; the reviewer checks it against the code and the return type (M-65)"
    done
  done
}
```

### DEC-002 — A `file:line` in a decision record names the code it describes

M-78: a `file:line` that a record cites for a unit, a responsibility, or a consumer
must point to the code it describes. `DEC-001` checks that the citation exists in the
record; this check checks that it resolves in the repository. The cited file must
exist, the line must be inside it, and the identifier that the line names first in
backticks must appear within five lines of the cited line. A citation that points to
a different line of the same file is a `FAIL` with both the cited line and the line
where the identifier is found. A line that names no identifier is `NOT VERIFIED`,
because its citation cannot be checked. A cited path may hold an at sign, as the
versioned manifests of this repository do (`<name>@<version>.md`).

**Scope.** Every line of a decision record or a contract document that carries a
`file:line` citation is checked, in a table row, a list item, or prose. A citation
outside a table, such as the one in the body of a decision note, is not exempt; the
external audit found a stale citation in exactly that place (R-136, R-145).

```sh
# $1 = repository root; $2... = decision records and contract documents, relative to root.
decision_citation_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    grep -nE '[A-Za-z0-9_./@-]+\.[A-Za-z0-9]+:[0-9]+' "$root/$f" 2>/dev/null | while IFS= read -r hit; do
      rowno="${hit%%:*}"; row="${hit#*:}"
      sym="$(printf '%s\n' "$row" | grep -oE '`[A-Za-z_][A-Za-z0-9_]*`' | head -n 1 | tr -d '`')"
      printf '%s\n' "$row" | grep -oE '[A-Za-z0-9_./@-]+\.[A-Za-z0-9]+:[0-9]+' | while IFS= read -r cite; do
        cited_file="${cite%:*}"; line="${cite##*:}"
        [ -f "$root/$cited_file" ] || { echo "FAIL DEC-002: $f:$rowno: cited file $cited_file does not exist (M-78)"; continue; }
        total="$(wc -l < "$root/$cited_file" | tr -d ' ')"
        if [ "$line" -lt 1 ] || [ "$line" -gt "$total" ]; then
          echo "FAIL DEC-002: $f:$rowno: $cite is beyond the end of the file ($total lines) (M-78)"; continue
        fi
        [ -n "$sym" ] || { echo "NOT VERIFIED DEC-002: $f:$rowno: $cite is in a row that names no identifier in backticks, so the line cannot be checked (M-78)"; continue; }
        start=$(( line > 5 ? line - 5 : 1 )); end=$(( line + 5 ))
        sed -n "${start},${end}p" "$root/$cited_file" | grep -qwF -- "$sym" ||
          echo "FAIL DEC-002: $f:$rowno: $cite does not show $sym within 5 lines of the cited line (M-78)"
      done
    done
  done
}
```

### DEL-001 — A destructive operation on a supplied path is confined to a run directory

M-103: code that deletes, overwrites, or replaces a supplied path operates only inside a
subdirectory the program creates for the run. It is the rule of `agents/orchestrator.md` (14. Workspace Safety:
never destroy or replace user work). A recursive removal (`rmSync` with `recursive`, `rm -rf`, `shutil.rmtree`,
`os.RemoveAll`, `FileUtils.rm_rf`) whose target the program does not create itself
deletes whatever the user pointed at. The external audit found a `--scratch` option
that was used as the working directory and then removed whole, which also overwrote
the live data directory it overlapped. The detector reads each non-test source file.
A file that removes a path and reads a supplied value (`argv`, `parseArgs`,
`options.`, `opts.`, `flags.`, `args.`) and creates no per-run temporary directory
(`mkdtemp`, `mktemp`, `tempfile`, `MkdirTemp`, `tmpdir`) is a `FAIL` at the removal
line. A file that removes a path with no supplied value is `NOT VERIFIED`: the
reviewer confirms the program owns the path. The overlap guard (a supplied path that
equals or contains a data, backup, or manifest path is rejected before any side
effect) is not decided by text; it is verified by the behavioral fixture of the
owning project, so this detector never reports a guarded program as clean.

```sh
# $1 = repository root; $2... = source files, relative to it.
destructive_path_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.py|*.go|*.rs|*.rb|*.php|*.java|*.kt|*.cs|*.sh) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*_test.*|*/__tests__/*|*/tests/*|*/test/*|*/test_*|*/testing/*) continue ;; esac
    awk -v file="$f" '
      /rmSync\(|rmdirSync\(|shutil\.rmtree|os\.RemoveAll|FileUtils\.rm_rf|remove_all\(|rm -rf|rm -r / { n++; at[n] = NR }
      /mkdtemp|mktemp|tempfile|MkdirTemp|tmpdir\(/ { tmp = 1 }
      /argv|parseArgs|options\.|opts\.|flags\.|args\./ { supplied = 1 }
      END {
        for (i = 1; i <= n; i++) {
          if (tmp) continue
          if (supplied)
            printf "FAIL DEL-001: %s:%d: a recursive removal of a path the program was given, with no per-run directory it created (M-103)\n", file, at[i]
          else
            printf "NOT VERIFIED DEL-001: %s:%d: a recursive removal; the reviewer confirms the program owns the path (M-103)\n", file, at[i]
        }
      }' "$root/$f"
  done
}
```

### PARSE-001 — A parsed external value is typed before it is dereferenced

M-104: a value a parser returns from external input is typed before it is dereferenced. The
external audit found `JSON.parse("null")` returning `null`, which the
code dereferenced outside the handler that mapped the error. A line that assigns the
result of `JSON.parse(` to a name is checked: within fifteen lines the name must meet
a type or null guard (`typeof X`, `X === null`, `Array.isArray(X)`, an `is...(X)`
validator, or the optional-access form `X?.`) before it is dereferenced (`X.`, `X[`).
A dereference that comes first is a `FAIL` at its line. A parse that goes straight
into a schema validator (`safeParse`, `.parse(` of a schema) is not a dereference
and is not reported. The detector is a candidate: the reviewer confirms that the
guard rejects with the input-error status, because the status mapping is not text.

```sh
# $1 = repository root; $2... = source files, relative to it.
parse_dereference_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*) continue ;; esac
    awk -v file="$f" '
      { L[NR] = $0 }
      END {
        for (i = 1; i <= NR; i++) {
          if (L[i] !~ /JSON\.parse\(/ || L[i] ~ /safeParse|\.parse\(.*\)\)|validate/) continue
          if (match(L[i], /(const|let|var)[ \t]+[A-Za-z_$][A-Za-z0-9_$]*[ \t]*(:[^=]*)?=[ \t]*JSON\.parse\(/) == 0) continue
          v = L[i]
          sub(/^[ \t]*(const|let|var)[ \t]+/, "", v); sub(/[^A-Za-z0-9_$].*$/, "", v)
          for (k = i + 1; k <= NR && k <= i + 15; k++) {
            if (L[k] ~ ("typeof " v "[^A-Za-z0-9_$]|" v " *(===|!==|==|!=) *null|null *(===|!==|==|!=) *" v "[^A-Za-z0-9_$]|Array\\.isArray\\(" v "\\)|is[A-Za-z]*\\(" v "\\)|" v "\\?\\.")) break
            if (L[k] ~ ("(^|[^A-Za-z0-9_$.])" v "[.\\[]")) {
              printf "FAIL PARSE-001: %s:%d: %s is dereferenced before the parsed value is typed (M-104)\n", file, k, v
              break
            }
          }
        }
      }' "$root/$f"
  done
}
```

### SRP-001 — A unit that combines several responsibilities is listed for its record

M-107 and M-78. A unit with more than one reason to change violates SRP even when
its record says `APPLIES`. The detector counts, for each non-test source file, the
kinds of responsibility the file contains: argument parsing, exit status, output,
file lifecycle, manifest or contract validation, text parsing (character reads, a
delimiter split, an index search, or a tokenizer; external audit A-5), row mapping (a map or reduce call),
transport, encoding, decoding,
classification, and orchestration (an `await` or a `.then` chain). A file with three or more
kinds is listed with its kinds and the line of the first one. The threshold is a candidate, not a verdict: the reviewer
confirms each listed unit, and a unit the reviewer accepts keeps its reason in the
decision record. `srp_record_check` then requires the decision record to name every
listed file, so an SRP row that covers only the folder that holds the unit is a
`FAIL`.

```sh
# $1 = repository root; $2... = source files, relative to it.
srp_unit_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*|*.d.ts) continue ;; esac
    awk -v file="$f" '
      function kind(name, re) { if (!(name in seen) && $0 ~ re) seen[name] = NR }
      {
        kind("argument parsing", "argv|parseArgs|takeValue|--[a-z][a-z-]*")
        kind("exit status", "process\\.exit|exitCode|EXIT_[A-Z]")
        kind("output", "console\\.(log|error|info|warn)|process\\.std(out|err)\\.write")
        kind("file lifecycle", "rmSync|mkdirSync|renameSync|copyFileSync|writeFileSync|unlinkSync|mkdtemp")
        kind("manifest or contract validation", "JSON\\.parse|\\.parse\\(|validate[A-Z][A-Za-z]*\\(|isRecord|safeParse")
        kind("orchestration", "await [A-Za-z_$.]+\\(|\\.then\\(")
        # A-5 (external audit): a tokenizer that reads text character by character, or splits it by a
        # delimiter, is a responsibility of its own; without this kind a CSV reader with a tokenizer,
        # a validation call (validate*), and a row mapping in one file was not listed. A validator that is declared but
        # never called is not counted (a stated limit).
        kind("text parsing", "charAt\\(|charCodeAt\\(|tokeni[sz]|delimiter|split\\(|indexOf\\(")
        kind("row mapping", "\\.map\\(|\\.reduce\\(|Object\\.fromEntries")
        # F-8 (external audit): transport, encoding, decoding, and error classification were not kinds, so a client
        # that joins them in one unit was not listed while its record claimed one responsibility (M-107).
        kind("transport", "fetch\\(|axios|XMLHttpRequest|https?\\.request|\\.request\\(|got\\(")
        kind("encoding", "encodeURI|URLSearchParams|btoa\\(|Buffer\\.from\\(")
        kind("decoding", "decodeURI|atob\\(|\\.json\\(\\)")
        kind("classification", "instanceof [A-Za-z]*Error|\\.kind ?=== ?|\\.status ?=== ?[0-9]")
      }
      END {
        n = 0; first = 0; list = ""
        for (k in seen) { n++; list = list k " (line " seen[k] "); "; if (first == 0 || seen[k] < first) first = seen[k] }
        if (n >= 3) printf "FAIL SRP-001: %s:%d: %d kinds of responsibility in one unit: %s(M-107)\n", file, first, n, list
      }' "$root/$f"
  done
}

# $1 = repository root; $2 = decision record, relative to it; $3... = files SRP-001 listed.
srp_record_check() {
  root="$1"; record="$2"; shift 2
  for f in "$@"; do
    grep -qF -- "$(basename "$f")" "$root/$record" 2>/dev/null ||
      echo "FAIL DEC-001: $record:1: SRP-001 lists $f with several responsibilities and the record names no row for it (M-107)"
  done
}

# $1 = repository root; $2... = changed workflow YAML files, relative to it.
# M-107 for a workflow file: a file that combines three or more kinds of responsibility
# is listed, as a source unit is. The kinds are read from its steps, not from its name.
srp_workflow_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.yml|*.yaml) ;; *) continue ;; esac
    awk -v file="$f" '
      function kind(name, re) { if (!(name in seen) && $0 ~ re) seen[name] = NR }
      {
        kind("contract validation", "validate|jq -e|node -e|python3? -c")
        kind("digest verification", "sha256|digest|checksum")
        kind("deploy or publish", "deploy|kubectl|gh release|publish|upload")
        kind("release record parsing", "release\\.json|JSON\\.parse|jq ")
        kind("orchestration", "uses: *\\./|uses: *[^ ]*/\\.github/workflows/")
      }
      END {
        n = 0; first = 0; list = ""
        for (k in seen) { n++; list = list k " (line " seen[k] "); "; if (first == 0 || seen[k] < first) first = seen[k] }
        if (n >= 3) printf "FAIL SRP-001: %s:%d: %d kinds of responsibility in one workflow: %s(M-107)\n", file, first, n, list
      }' "$root/$f"
  done
}

# $1 = repository root; $2 = decision record, relative to it; $3... = changed files.
# M-107 and DEC-001: a record row that says a listed unit has one responsibility ("only",
# "solo", "single") is contradicted by SRP-001 when the unit is listed. The row names the
# unit by its file, its stem, or the key of one of its workflow jobs. The row's claim
# is traced to the code, never accepted from the row itself.
srp_claim_check() {
  root="$1"; record="$2"; shift 2
  listed="$( { srp_unit_check "$root" "$@"; srp_workflow_check "$root" "$@"; } |
    sed -n 's/^FAIL SRP-001: \([^:]*\):.*/\1/p' | sort -u)"
  for f in $listed; do
    b="$(basename "$f")"; stem="${b%.*}"
    # A row names the unit by its file, its stem, or the key of one of its workflow jobs
    # ("deploy job ... deploys only" names the job deploy of promote.yml).
    jobs="$(awk '/^jobs:/ { j = 1; next } j && /^[^ #]/ { j = 0 }
      j && /^  [A-Za-z0-9_-]+:[ \t]*$/ { sub(/^  /, ""); sub(/:[ \t]*$/, ""); printf "%s ", $0 }' "$root/$f")"
    for nm in $b $stem $jobs; do
      grep -nE "(^|[^A-Za-z0-9_-])$nm([^A-Za-z0-9_-]|\$)" "$root/$record" 2>/dev/null |
        grep -iE '(^|[^a-z])(only|solo|single|(u|ú)nica|(u|ú)nico|una sola|un solo|sola responsabilidad|one responsibility)([^a-z]|$)' |
        sed "s#^\([0-9]*\):#FAIL DEC-001: $record:\1: $f is claimed to have one responsibility and SRP-001 lists it with several kinds (M-107): #"
    done
  done | sort -u
  # F-8 (external audit): a generic record claim ("un motivo de cambio por unidad", "one reason to change per unit")
  # names no file, so the row check above never reads it. While SRP-001 lists any unit, the generic claim is
  # contradicted by that listing and is a DEC-001 FAIL, whatever unit it names (M-107).
  if [ -n "$listed" ]; then
    grep -inE '(un motivo de cambio|one reason to change|single reason to change|un solo motivo|una sola responsabilidad|one responsibility|single responsibility|sola responsabilidad)' "$root/$record" 2>/dev/null |
      sed "s#^\([0-9]*\):#FAIL DEC-001: $record:\1: a generic one-responsibility claim is contradicted by SRP-001, which lists the units named in the report (M-107): #"
  fi
}
```

### DUP-001 — A helper repeated in two units is promoted, not copied

M-105: a helper repeated in two or more units is not copied; the change promotes the helper
to the shared unit that owns it. The external audit found the same `takeValue` helper in three
files. The detector extracts each top-level declaration of at least three lines (a `const`,
`let`, or `function` whose body closes at depth zero), normalizes its whitespace, and
groups the declarations that have the same name and body in two or more files. A copy
in a changed file is a `FAIL` at its declaration line, because the change introduced
it or touched it; the copy must be replaced by an import of the shared unit that owns
the helper. A group with no changed copy is a `FINDING` (a pre-existing duplicate),
recorded and not blocking. Limit: a changed file whose copy already existed in the
base revision is reported as `FAIL` by this text check; the reviewer reads the base
revision (`git show`) and downgrades it to a finding, with the reason recorded.

```sh
# $1 = repository root; $2... = changed files, then -- and every source file of the tree.
dup_helper_check() {
  root="$1"; shift
  changed=""
  while [ "$#" -gt 0 ] && [ "$1" != "--" ]; do changed="$changed $1"; shift; done
  [ "$#" -gt 0 ] && shift
  work="$(mktemp -d)" || return 1
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs) ;; *) continue ;; esac
    case "$f" in *.test.*|*.spec.*|*/__tests__/*|*/tests/*|*/test/*|*.d.ts) continue ;; esac
    awk -v file="$f" '
      {
        o = gsub(/[[{(]/, "&"); c = gsub(/[]})]/, "&")
        if (depth == 0 && $0 ~ /^(export )?(const|let|function) [A-Za-z_$][A-Za-z0-9_$]* *(=|\()/) {
          nm = $0; sub(/^export /, "", nm); sub(/^(const|let|function) /, "", nm); sub(/[^A-Za-z0-9_$].*$/, "", nm)
          cur = nm; start = NR; body = ""
        }
        if (cur != "") { norm = $0; gsub(/[ \t]+/, " ", norm); sub(/^ /, "", norm); body = body " " norm }
        depth += o - c
        if (cur != "" && depth <= 0) {
          if (NR - start + 1 >= 3) print cur "\t" file "\t" start "\t" body
          cur = ""; depth = 0
        }
      }' "$root/$f" >> "$work/blocks.tsv"
  done
  [ -f "$work/blocks.tsv" ] || { rm -rf "$work"; return 0; }
  awk -F '\t' -v changed="$changed" '
    BEGIN { n = split(changed, arr, " "); for (i = 1; i <= n; i++) isch[arr[i]] = 1 }
    {
      key = $1 SUBSEP $4
      if (!((key SUBSEP $2) in seen)) { seen[key SUBSEP $2] = 1; units[key]++ }
      row[NR] = $0; rk[NR] = key
    }
    END {
      for (r = 1; r <= NR; r++) {
        if (units[rk[r]] < 2) continue
        split(row[r], c, "\t")
        if (c[2] in isch)
          printf "FAIL DUP-001: %s:%s: %s is repeated in %d units; import the shared helper from the unit that owns it (M-105)\n", c[2], c[3], c[1], units[rk[r]]
        else
          printf "FINDING DUP-001: %s:%s: %s is repeated in %d units, none of them changed; recorded, not blocking (M-105)\n", c[2], c[3], c[1], units[rk[r]]
      }
    }' "$work/blocks.tsv"
  rm -rf "$work"
}
```

### DUP-001 (shell and workflow YAML) — A block repeated in two files is promoted, not copied

M-105 applies to shell and workflow YAML as it does to source. The text-block detector of
`dup_helper_check` reads TypeScript and JavaScript declarations only, so a loop copied into
two workflow files was never read. This detector normalizes each significant line (trimmed,
blank and comment lines dropped, tabs replaced), takes every window of six consecutive
significant lines of at least 120 characters, and groups the windows that appear in two or
more files. A copy in a changed file is a `FAIL` at its first line; a group with no changed
copy is a `FINDING`. Limit: it compares text, so a repeated block with renamed variables is
not matched; the reviewer compares the candidates the detector lists with the base revision.

```sh
# $1 = repository root; $2... = changed shell or workflow files, then -- and every such file of the tree.
dup_block_check() {
  root="$1"; shift
  changed=""
  while [ "$#" -gt 0 ] && [ "$1" != "--" ]; do changed="$changed $1"; shift; done
  [ "$#" -gt 0 ] && shift
  work="$(mktemp -d)" || return 1
  for f in "$@"; do
    case "$f" in *.sh|*.bash|*.zsh|*.yml|*.yaml) ;; *) continue ;; esac
    awk -v file="$f" '
      {
        line = $0; gsub(/\t/, " ", line); sub(/^ +/, "", line); sub(/ +$/, "", line)
      }
      line == "" || line ~ /^#/ { next }
      { n++; L[n] = line; N[n] = NR }
      END {
        for (i = 1; i + 5 <= n; i++) {
          key = ""
          for (k = 0; k < 6; k++) key = key "\034" L[i + k]
          if (length(key) >= 120) print N[i] "\t" file "\t" key
        }
      }' "$root/$f" >> "$work/blocks.tsv"
  done
  [ -f "$work/blocks.tsv" ] || { rm -rf "$work"; return 0; }
  awk -F '\t' -v changed="$changed" '
    BEGIN { n = split(changed, arr, " "); for (i = 1; i <= n; i++) isch[arr[i]] = 1 }
    {
      if (!(($3 SUBSEP $2) in seen)) { seen[$3 SUBSEP $2] = 1; units[$3]++ }
      row[NR] = $0
    }
    END {
      for (r = 1; r <= NR; r++) {
        split(row[r], c, "\t")
        if (units[c[3]] < 2) continue
        if (c[2] in isch)
          printf "FAIL DUP-001: %s:%s: a six-line block is repeated in %d files; promote it to the shared unit that owns it (M-105)\n", c[2], c[1], units[c[3]]
        else
          printf "FINDING DUP-001: %s:%s: a six-line block is repeated in %d files, none of them changed; recorded, not blocking (M-105)\n", c[2], c[1], units[c[3]]
      }
    }' "$work/blocks.tsv"
  rm -rf "$work"
}
```

### GUARD-001 — A guard in a shell or workflow artifact has a versioned test (M-113)

M-113: a guard in a non-TypeScript artifact (a shell script, a workflow step, a
configuration) is behavior, and the change ships a versioned test that runs it with a
violating input and a compliant input. The external audit found a cleartext guard in a
workflow whose only evidence was a log of one-off runs; the log did not include the
userinfo case, so the bypass passed unseen. The detector finds each changed artifact that
contains a guard (an `exit` with a non-zero status, an `exit $`, a `::error` annotation, or
`|| exit`) and requires a tracked test file that names the artifact. A file counts as a test
only when its path names a test (`test`, `spec`, `__tests__`), so a log never counts. When the
guard reads a URL (`http://` or `https://` in the artifact), the test must also contain a
userinfo URL, an `https://` with an empty host, and a `localhost` host-prefix URL; a missing
case is a `FAIL` naming the case. A test that only names the guard passes the naming check
and proves none of these cases, so it is a `FAIL` of GUARD-001 for each missing case. The
test's execution is read by the reviewer: a test that names the artifact and never runs it
is not a pass. Limit: the detector reads the name and
the presence of the three cases, not the assertion; the twin and the violating input are
verified in the behavioral part of `workflows/system-validation.md` V2.92.

```sh
# $1 = repository root; $2... = changed shell or workflow files, then -- and the tracked test files.
guard_test_check() {
  root="$1"; shift
  changed=""
  while [ "$#" -gt 0 ] && [ "$1" != "--" ]; do changed="$changed $1"; shift; done
  [ "$#" -gt 0 ] && shift
  for f in $changed; do
    case "$f" in *.sh|*.bash|*.zsh|*.yml|*.yaml) ;; *) continue ;; esac
    g="$(grep -nE 'exit [1-9]|exit \$|::error|\|\| *exit' "$root/$f" 2>/dev/null | head -1)"
    [ -n "$g" ] || continue
    b="$(basename "$f")"; covered=""
    for t in "$@"; do
      [ -f "$root/$t" ] || continue
      case "$t" in *test*|*spec*|*__tests__*) ;; *) continue ;; esac
      grep -qF -- "$b" "$root/$t" && { covered="$t"; break; }
    done
    if [ -z "$covered" ]; then
      echo "FAIL GUARD-001: $f:${g%%:*}: a guard in a non-TypeScript artifact has no versioned test that names it (M-113)"
      continue
    fi
    # M-113: a guard that reads a URL is tested with the cases it must reject: userinfo,
    # an empty https host, and a host prefix that matches a local name. A test that only
    # names the guard passes the naming check and proves none of these.
    grep -qE 'https?://' "$root/$f" 2>/dev/null || continue
    grep -qE 'https?://[^/ ]*@' "$root/$covered" 2>/dev/null ||
      echo "FAIL GUARD-001: $covered: the test of $f has no userinfo URL case (M-113)"
    grep -qE 'https://([^A-Za-z0-9_.-]|$)' "$root/$covered" 2>/dev/null ||
      echo "FAIL GUARD-001: $covered: the test of $f has no empty-host https case (M-113)"
    grep -qE 'https?://localhost[.-]' "$root/$covered" 2>/dev/null ||
      echo "FAIL GUARD-001: $covered: the test of $f has no host-prefix case (M-113)"
  done
}
```

### TRACE-001 — A document and its catalog cite each other

M-106: a document and its catalog are traceable in both directions. The external audit found
`guias/datos/DB-12.md` citing `R-35` and `R-07`
while the catalog did not list `DB-12` under them. The check is given the catalog
file, the prefix of its requirement identifiers (for example `R`), and the documents.
For each requirement a document cites, the catalog must have a line that names both
the requirement and the document; for each catalog line that names the document and
a requirement, the document must cite that requirement. A catalog that is absent is
`NOT VERIFIED`. The check depends on the catalog putting the document and its
requirements on one line, which is the convention it reads; a catalog with another
layout is `NOT VERIFIED` for the lines it cannot read.

```sh
# $1 = repository root; $2 = catalog, relative to it; $3 = requirement prefix (for example R);
# $4... = documents, relative to the root. The document id is the file name without .md.
trace_check() {
  root="$1"; catalog="$2"; prefix="$3"; shift 3
  [ -f "$root/$catalog" ] || { echo "NOT VERIFIED TRACE-001: $catalog: catalog not found, so the links were not checked"; return 0; }
  for d in "$@"; do
    [ -f "$root/$d" ] || continue
    id="$(basename "$d" .md)"
    grep -oE "${prefix}-[0-9]+" "$root/$d" | sort -u | while read -r r; do
      if ! grep -qE "(^|[^A-Za-z0-9_-])$r([^0-9]|\$)" "$root/$catalog" ||
         ! grep -E "(^|[^A-Za-z0-9_-])$r([^0-9]|\$)" "$root/$catalog" | grep -qE "(^|[^A-Za-z0-9_-])$id([^0-9A-Za-z-]|\$)"; then
        ln="$(grep -nE "(^|[^A-Za-z0-9_-])$r([^0-9]|\$)" "$root/$d" | head -n 1 | cut -d: -f1)"
        echo "FAIL TRACE-001: $d:${ln:-1}: $r is cited by $id, but $catalog does not list $id under $r (M-106)"
      fi
    done
    grep -nE "(^|[^A-Za-z0-9_-])$id([^0-9A-Za-z-]|\$)" "$root/$catalog" | while IFS=: read -r ln rest; do
      printf '%s\n' "$rest" | grep -oE "${prefix}-[0-9]+" | sort -u | while read -r r; do
        grep -qE "(^|[^A-Za-z0-9_-])$r([^0-9]|\$)" "$root/$d" ||
          echo "FAIL TRACE-001: $catalog:$ln: the catalog lists $r under $id, but $d does not cite $r (M-106)"
      done
    done
  done
}
```

### REPORT-001 — A verdict matrix is consistent with its own rules

M-80: a verdict matrix is consistent with its own rules. An audit, review, or gate
report that carries a matrix of dimensions (`| Dimension | Status | Reason |`) is
checked against the rules of `references/audit-pass-criteria.md` before it is
delivered. The check reads the report's own text and reports each defect with its
`file:line`:

- a `NOT VERIFIED` reason that is an unexecuted review (`no ejecuté`, `not run`,
  `not audited`) is a `FAIL`: the review is run before its verdict is written;
- a `PASS` row that names an open item (`pendiente`, `pending`, `not run`,
  `equivalent`, `diff leído`, `ambiguous`) is a `FAIL`: the dimension is reopened;
- a grouped dimension cell (`9, 10, 12, 13`) is a `FAIL`: each dimension needs its own
  row and its own reason; a dimension number that repeats is a `FAIL`;
- when the matrix numbers its dimensions, every one of the 14 dimensions has a row;
- a `PASS` row with no evidence (no `file:line`, no detector ID, no command in backticks,
  no exit code) is a `FAIL`: a PASS in a verdict matrix carries its evidence (M-98);
- a conclusion line that claims a closure (`cierra`, `closes`, `closed`, `resolved`)
  while a row stays `NOT VERIFIED`, `AMBIGUOUS`, or `FAIL` is a `FAIL` of that line;
- a red whole-project gate line (`npm run`, `format:check`, `lint`, `typecheck`, `test`
  with `falla`, `fails`, `failing`) is a `FAIL` unless the report attributes it
  `BASELINE_FAILURE` (`workflows/commit.md`); a word such as `preexistente` alone is not
  the attribution;
- a line that claims a runtime or version is equivalent (`equivalent`, `equivalente`
  with a runtime, language, or version name) is `NOT VERIFIED` until the claim is
  executed on that version and the evidence is cited (M-80).

The delivered report carries the output of this check over its own matrix. A report
that states verdicts without that output was not checked and is not delivered. An
external audit delivered a matrix with unexecuted reviews that this check would have
failed, because the check was never run.

The lexical check finds the phrases above; it does not judge whether a phrase is used
in its literal sense. A matrix that uses other words for the same defect is `NOT
VERIFIED` for the reviewer to decide, never `PASS`.

```sh
# $1 = repository root; $2... = report files, relative to it.
report_matrix_check() {
  root="$1"; shift
  for f in "$@"; do
    [ -f "$root/$f" ] || { echo "NOT VERIFIED REPORT-001: $f: report file not found"; continue; }
    awk -v f="$f" '
      function low(s) { return tolower(s) }
      function trim(s) { gsub(/^[ \t`*]+|[ \t`*]+$/, "", s); return s }
      # M-80 (external audit): a verdict is one of the enumerated statuses, whatever column holds it.
      function isverdict(s) { return toupper(trim(s)) ~ /^(PASS|FAIL|WARN|NOT VERIFIED|NOT_VERIFIED|N\/A|AMBIGUOUS|BLOCKED|BASELINE_FAILURE|NOT_RUN|NOT RUN|SKIPPED|SIMULATED|NOT_CONFIGURED|NOT_APPLICABLE|SETUP_REQUIRED)$/ }
      {
        # M-80 (external audit): a matrix pasted with tabs has no pipes and was never read as rows.
        # A tab-separated line is normalised to the pipe form before it is read.
        if ($0 !~ /\|/ && $0 ~ /\t/) { gsub(/\t/, " | "); $0 = "| " $0 " |" }
        line = low($0)
        if (line ~ /baseline_failure/) {
          baseline = 1
          if (line ~ /(npm run|format|lint|typecheck|test|build)/ && $0 !~ /[0-9]/)
            print "FAIL REPORT-001: " f ":" NR ": a gate attributed BASELINE_FAILURE states no count of the failing files; state the count and the first location (M-80, project-validation)"
        }
        if ($0 ~ /^\|/) {
          n = split($0, c, "|")
          # M-80: the status column holds the verdict. A matrix that names the dimension in the second
          # column ("| 8 | Performance | NOT VERIFIED | reason |") has the status in the fourth; it is read there.
          sidx = 3
          if (!isverdict(c[3]) && (isverdict(c[4]) || low(trim(c[4])) ~ /^(status|estado)$/)) sidx = 4
          dim = trim(c[2]); st = toupper(trim(c[sidx])); mot = low(trim(c[sidx + 1]))
          if (low(st) ~ /^(status|estado)$/ && low(dim) ~ /^dimensi|^dimension|^dim\.?$/) {
            curdim = 1; dimhdr = 1; next
          }
          # A numbered dimension row whose status is not exactly one enumerated verdict is a FAIL.
          # A status with a qualifier ("PASS, con observación", "PASS (parcial)") is never a PASS,
          # and a free-text status ("No ejecutadas en esta pasada") is never silently skipped (M-80).
          if (dim ~ /^[0-9]/ && st !~ /^(PASS|FAIL|WARN|NOT VERIFIED|NOT_VERIFIED|N\/A|AMBIGUOUS|BLOCKED|BASELINE_FAILURE|NOT_RUN|NOT RUN|SKIPPED|SIMULATED|NOT_CONFIGURED|NOT_APPLICABLE|SETUP_REQUIRED)$/) {
            if (st ~ /^PASS[ ,(]/)
              print "FAIL REPORT-001: " f ":" NR ": PASS carries a qualifier \"" trim(c[sidx]) "\"; grade it WARN with the observation, or reopen the dimension (M-80)"
            else
              print "FAIL REPORT-001: " f ":" NR ": unrecognized status \"" trim(c[sidx]) "\"; a verdict is one of the enumerated values, and a dimension that was not run is run before its verdict is written (M-80)"
            rows++; bad_rows++; if (curdim) dimrows++
            num = dim; sub(/[^0-9].*$/, "", num)
            if (!(num in seen)) { seen[num] = 1; numbered = 1 }
            next
          }
          if (st ~ /^(PASS|FAIL|WARN|NOT VERIFIED|NOT_VERIFIED|N\/A|AMBIGUOUS|BLOCKED|BASELINE_FAILURE|NOT_RUN|NOT RUN|SKIPPED|SIMULATED|NOT_CONFIGURED|NOT_APPLICABLE|SETUP_REQUIRED)$/ && dim != "") {
            rows++
            if (curdim) dimrows++
            if (st ~ /^(NOT VERIFIED|NOT_VERIFIED|AMBIGUOUS|FAIL|BLOCKED|BASELINE_FAILURE|NOT_RUN|NOT RUN|SKIPPED|SIMULATED|NOT_CONFIGURED|SETUP_REQUIRED)$/) open_rows++
            # M-98: a PASS row carries its evidence: file:line, a detector ID, a command in backticks, or an exit code.
            # M-98 (external audit): file:line alone shows where the code is, not that a check ran. A numbered PASS
            # needs a detector ID with its output, or a command in backticks with its exit code.
            if (st == "PASS" && !($0 ~ /[A-Z][A-Z0-9]*-[0-9][0-9][0-9]/ || ($0 ~ /`[^`]+`/ && $0 ~ /(exit|salida)[^|]*[0-9]/)))
              print "FAIL REPORT-001: " f ":" NR ": PASS carries no check evidence; cite a detector ID with its output, or a command in backticks with its exit code; file:line alone is not evidence of a dimension verdict (M-98)"
            # The external audit matrix grouped dimensions 8–14 in one row: a range ("8–14", "8-14") is a grouped cell as much as a list is (M-80).
            if (dim ~ /^[0-9]+ *(,|y |and )/ || dim ~ /^[0-9]+ *(-|–|—) *[0-9]+/) {
              print "FAIL REPORT-001: " f ":" NR ": grouped dimension \"" dim "\" gets one verdict; each dimension needs its own row (M-80)"
            } else if (dim ~ /^[0-9]+/) {
              num = dim; sub(/[^0-9].*$/, "", num)
              if (num in seen) print "FAIL REPORT-001: " f ":" NR ": dimension " num " has a second row (M-80)"
              seen[num] = 1; numbered = 1
            }
            if (st ~ /^NOT[ _]VERIFIED$/ && mot ~ /(no ejecut|no se ejecut|sin ejecut|no fue ejecut|no auditad|sin auditar|not executed|not run|not audited|no review|was not|did not run|pending run|pendiente de ejecut)/)
              print "FAIL REPORT-001: " f ":" NR ": NOT VERIFIED reason is an unexecuted review; run the review before the verdict (M-80)"
            if (st == "PASS" && mot ~ /(pendiente|pending|not run|no ejecut|sin ejecutar|equivalen|equivalent|diff le|solo el diff|only the diff|ambig|por confirmar|to be confirmed|simulat)/)
              print "FAIL REPORT-001: " f ":" NR ": PASS carries an open item; the dimension is reopened (M-80)"
          }
          next
        }
        curdim = 0
        # M-80 (prose): a PASS verdict stated outside the matrix (a summary line, "Pipeline green: PASS")
        # is checked like a row. It carries no open item in its own line, and no open item may remain
        # in the report while it stands.
        if ($0 ~ /(^|[^A-Z_])PASS([^A-Z_]|$)/) {
          pp++; ppl = ppl NR " "
          if (line ~ /(pendiente|pending|not run|no ejecut|sin ejecutar|(^|[^a-z])(open|abiert)|equivalen|equivalent|diff le|solo el diff|only the diff|ambig|por confirmar|to be confirmed|simulat)/)
            print "FAIL REPORT-001: " f ":" NR ": a PASS verdict in prose carries an open item; the dimension is reopened (M-80)"
        }
        if (line ~ /(not verified|no verificad|(^|[^a-z])(open|abiert)|still open|sigue abierto|pendiente)/ && $0 !~ /(^|[^A-Z_])PASS([^A-Z_]|$)/) {
          op++; opl = opl NR " "
        }
        if (line ~ /(cierra|cerrad|closes|closed|resolved|resuelto)/) closure = closure NR " "
        # A conclusion labelled "Overall", "global", or "resultado" is a verdict as much as "Veredicto" (external audit F-1).
        if (line ~ /(verdict|veredicto|conclusi|resumen|summary|recommendation|recomendaci|overall|global|resultado)/ && $0 ~ /(^|[^A-Z_])PASS/) closure = closure NR " "
        if (line ~ /(npm run|format:check|lint|typecheck|test)/ && line ~ /(falla|fails|failing|rojo)/) {
          if (!red) red = NR
        }
        if (line ~ /(equivalen|equivalent)/ && line ~ /(node|python|java|ruby|php|\.net|version|versi|runtime)/)
          print "NOT VERIFIED REPORT-001: " f ":" NR ": a runtime or version equivalence is claimed; keep it only with its execution on that version (M-80)"
      }
      END {
        # Counted from the numbered rows, not from a "Dimension" header, so a matrix headed "#" is read the same way.
        nseen = 0; for (k in seen) nseen++
        if (numbered && nseen != 14) print "FAIL REPORT-001: " f ": the numbered dimension matrix has " nseen " numbered rows; the code audit has 14 dimensions (M-72, M-80)"
        if (open_rows > 0 && closure != "")
          print "FAIL REPORT-001: " f ": lines " closure "claim a closure or a PASS verdict while " open_rows " row(s) stay open (M-80)"
        if (pp && (open_rows > 0 || op > 0))
          print "FAIL REPORT-001: " f ": PASS verdict(s) in prose at lines " ppl "stand while open items remain (" open_rows " matrix row(s), open lines " opl ") (M-80)"
        if (numbered) for (i = 1; i <= 14; i++) if (!(i in seen)) print "FAIL REPORT-001: " f ": dimension " i " has no row (M-72, M-80)"
        if (red && !baseline) print "FAIL REPORT-001: " f ":" red ": a red whole-project gate is not attributed BASELINE_FAILURE (M-80)"
      }' "$root/$f"
  done
}
```

### PKG-DTS-001, PKG-PEER-001, VERIFY-GEN-001, WS-ROOT-001 — Published packages, verification, and workspace roots

M-121: a published package and a workspace are checked for what a consumer and a fresh checkout receive. A
published declaration names only files the package ships, so a relative import with a `.ts` specifier and a
`rewriteRelativeImportExtensions` or `allowImportingTsExtensions` option are findings (`PKG-DTS-001`). A repository
whose `.npmrc` turns `legacy-peer-deps` on also declares each required peer dependency in `dependencies` or
`devDependencies`, because npm installs peers by default since version 7 and does not with that option
(`PKG-PEER-001`). A verification
command generates the artifacts that CI generates, so it passes on a fresh checkout (`VERIFY-GEN-001`). A build
root in a workspace is derived from the workspace manifest, not fixed to the package directory (`WS-ROOT-001`).
Each detector reports a compliant twin as `PASS`; a publishable package is one whose manifest is not `private` and
declares `exports` or `types`.

`PKG-PEER-001` protects a fresh checkout of the repository. It does not protect a consumer, because the `.npmrc` and
the `devDependencies` of a library do not reach the project that installs it. It reads the `.npmrc` that npm reads:
the root file for the root package and for a workspace member, and the adjacent file for any other package. For a
member, a declaration in the root manifest is enough.

The sweep runs `PKG-PEER-001`, `VERIFY-GEN-001`, and `WS-ROOT-001`. Their lines are `FINDING` whatever their age, so
the origin is decided as M-126 requires, with `git show <base>:<file>`: a line the change set introduces blocks, and
an older one does not. The sweep does not run `PKG-DTS-001`: with TypeScript 5.9.3 and `rewriteRelativeImportExtensions`,
a consumer type-checked correctly against a declaration that names `./money.ts`. Other versions and
`allowImportingTsExtensions` were not tested, so the reviewer runs it when its coverage row applies.

Stated limits. `PKG-PEER-001` does not read the `--legacy-peer-deps` flag of a CI step or a Dockerfile, the variable
`npm_config_legacy_peer_deps`, the user or global npm configuration, other package managers, a package that is private or
declares neither `exports` nor `types`, a peer that only a sibling member declares, or an install with `--omit=dev`.
`VERIFY-GEN-001` finds the word `generate` on the line of a `run:` key, and not a name such as `generate-docs`;
it follows the install hooks and the scripts called through npm, pnpm, yarn, or bun, and not another runner (`turbo`,
`npm-run-all`, a workspace flag, a script file) or a generator with another name. `WS-ROOT-001` reads one line and skips
a config at the workspace root, where the fixed directory is correct, and an expression that continues with `+` or `.`. A
tracked manifest that is broken on purpose, such as a test fixture, is `NOT VERIFIED SWEEP:` when it names `exports` or
`types`.

```sh
# A publishable package manifest, one path per line. A manifest that git ignores (build output) is not read; the name of
# its folder does not decide, because a workspace member can be called build or coverage.
pub_manifests() {
  find "$1" -name package.json -not -path '*/node_modules/*' -not -path '*/.git/*' 2>/dev/null | while read -r p; do
    git -C "$1" check-ignore -q "${p#"$1"/}" 2>/dev/null && continue
    if ! grep -q '"private"[[:space:]]*:[[:space:]]*true' "$p" && grep -qE '"(exports|types)"[[:space:]]*:' "$p"; then
      echo "$p"
    fi
  done
}

# $1 = repository root. PKG-DTS-001: no published tsconfig or relative import keeps the .ts specifier.
pkg_dts_check() {
  out=$(pub_manifests "$1" | while read -r p; do
    d=$(dirname "$p")
    grep -HnE 'rewriteRelativeImportExtensions|allowImportingTsExtensions' "$d"/tsconfig*.json 2>/dev/null \
      | sed 's#$#  (the emitted declarations keep the .ts specifier, which the package does not ship; M-121)#; s#^#FINDING PKG-DTS-001: #'
    grep -rnE --include='*.ts' --include='*.tsx' "from ['\"]\.{1,2}/[^'\"]*\.ts['\"]" "$d/src" 2>/dev/null \
      | sed 's#$#  (relative import with a .ts specifier: write the .js specifier in the source; M-121)#; s#^#FINDING PKG-DTS-001: #'
  done)
  if [ -n "$out" ]; then printf '%s\n' "$out"; else echo "PASS PKG-DTS-001: no published package declares a .ts specifier"; fi
}

# $1 = repository root. PKG-PEER-001: with legacy-peer-deps on, the repository also declares each required peer.
pkg_peer_check() {
  out=$(pub_manifests "$1" | perl -MJSON::PP -e '
    my $root = shift;
    my $bad = 0;
    chomp(my @list = <STDIN>);
    exit 0 unless @list;
    my $top = -f "$root/package.json" ? manifest("$root/package.json") : undef;
    my $ws = $top ? $top->{workspaces} : undef;
    $ws = $ws->{packages} if ref $ws eq "HASH";
    for my $p (@list) {
      my $j = manifest($p) or next;
      my $dir = substr $p, length("$root/");
      $dir =~ s{/?package\.json$}{};
      my $member = member($dir);
      my $rc = $dir eq "" || $member ? "$root/.npmrc" : "$root/$dir/.npmrc";
      next unless legacy($rc);
      my %has;
      for my $m ($j, $member ? $top : ()) {
        for my $k (qw(dependencies devDependencies optionalDependencies)) { $has{$_} = 1 for keys %{ $m->{$k} || {} } }
      }
      my $meta = $j->{peerDependenciesMeta} || {};
      my $text = slurp($p);
      for my $n (sort keys %{ $j->{peerDependencies} || {} }) {
        next if $has{$n} || ($meta->{$n} && $meta->{$n}{optional});
        my $line = 1;
        if ($text =~ /"peerDependencies"\s*:.*?"\Q$n\E"\s*:/s) { my $head = substr $text, 0, $+[0]; $line += $head =~ tr/\n//; }
        print "FINDING PKG-PEER-001: $p:$line: $n is only a peer dependency and $rc turns legacy-peer-deps on, so npm does not install it in a fresh checkout (M-121)\n";
      }
    }
    exit $bad;
    sub slurp { open my $h, "<", $_[0] or return ""; local $/; my $t = <$h>; return defined $t ? $t : "" }
    sub manifest {
      my $t = slurp($_[0]); $t =~ s/^\xEF\xBB\xBF//;
      my $j = eval { decode_json($t) };
      return $j if ref $j eq "HASH";
      print STDERR "$_[0] is not a readable JSON object\n"; $bad = 1; return undef;
    }
    sub member {
      my $hit = 0;
      for my $g (ref $ws eq "ARRAY" ? @$ws : ()) {
        (my $re = $g) =~ s{^!}{}; $re =~ s{^\./|/$}{}g;
        $re = quotemeta $re; $re =~ s{\\\{(.*?)\\\}}{my $o = $1; $o =~ s/\\,/|/g; "(?:$o)"}ge; $re =~ s{\\\*\\\*}{\0}g; $re =~ s{\\\*}{[^/]*}g; $re =~ s{\0}{.*}g;
        $hit = $g !~ /^!/ if $_[0] =~ /^$re$/;
      }
      return $hit;
    }
    sub legacy {
      my $on = 0;
      for (split /\r?\n/, slurp($_[0])) {
        last if /^\s*\[/;
        next unless /^\s*legacy-peer-deps\s*(?:=\s*(.*?))?\s*$/;
        my $v = defined $1 ? $1 : "true";
        $v =~ s/\s*[;#].*//; $v =~ s/^(["\x27])(.*)\1$/$2/;
        $on = $v eq "true";
      }
      return $on;
    }
  ' "$1")
  rc=$?
  if [ -n "$out" ]; then printf '%s\n' "$out"; elif [ "$rc" = 0 ]; then echo "PASS PKG-PEER-001: no required peer dependency is missing from a checkout that turns legacy-peer-deps on"; fi
}

# The commands that npm runs on install and for the verify script of the manifest $1, with the scripts they call.
# Exit 3 when the manifest declares no verify script; 2, with a message on stderr, when it cannot be read.
verify_commands() {
  perl -MJSON::PP -e '
    my $t = do { local $/; open my $h, "<", $ARGV[0] or die "cannot read $ARGV[0]\n"; <$h> };
    $t =~ s/^\xEF\xBB\xBF//;
    my $j = eval { decode_json($t) };
    if (ref $j ne "HASH") { print STDERR "$ARGV[0] is not a readable JSON object\n"; exit 2 }
    my $s = $j->{scripts} || {};
    exit 3 unless defined $s->{verify};
    my @queue = qw(install prepare verify);
    my %seen;
    while (defined(my $n = shift @queue)) {
      next if $seen{$n}++;
      for my $c (grep { defined } @$s{"pre$n", $n, "post$n"}) {
        print "$c\n";
        push @queue, $1 while $c =~ /\b(?:npm|pnpm|yarn|bun)\s+(?:run(?:-script)?\s+)?(?:-\S+\s+)*([\w:.\/-]+)/g;
      }
    }
  ' "$1"
}

# Reads lines on stdin and hides the generators of documents, which no verify command needs.
hide_doc_generators() {
  sed -E 's/generate[-:](docs?|documentation|changelog|release-notes)/documents/g; s/(docs?|documentation|changelog|release-notes)[-:]generate/documents/g'
}

# $1 = repository root. VERIFY-GEN-001: a verify script generates what a CI step generates.
verify_gen_check() {
  edge='[^[:alnum:]_]'
  gen=$(find "$1/.github/workflows" -type f \( -name '*.yml' -o -name '*.yaml' \) -exec grep -Hn -E 'run:.*generate' {} + 2>/dev/null |
    hide_doc_generators | grep -E "run:(.*$edge)?generate($edge|\$)" | head -1)
  if [ -z "$gen" ]; then echo "PASS VERIFY-GEN-001: no CI step generates an artifact"; return 0; fi
  if [ ! -f "$1/package.json" ]; then echo "PASS VERIFY-GEN-001: not applicable, the root has no package.json"; return 0; fi
  script=$(verify_commands "$1/package.json"); rc=$?
  if [ "$rc" = 3 ]; then echo "PASS VERIFY-GEN-001: not applicable, package.json declares no verify script, so nothing was compared"; return 0; fi
  [ "$rc" = 0 ] || return 0
  if printf '%s\n' "$script" | hide_doc_generators | grep -qE "(^|$edge)generate($edge|\$)"; then
    echo "PASS VERIFY-GEN-001: the verify script or an install hook generates the artifact that CI generates"
  else
    echo "FINDING VERIFY-GEN-001: $gen: the verify script does not generate that artifact, so it fails on a fresh checkout (M-121)"
  fi
}

# $1 = repository root. WS-ROOT-001: a workspace build root is not fixed to the package directory.
ws_root_check() {
  if ! grep -q '"workspaces"' "$1/package.json" 2>/dev/null; then echo "PASS WS-ROOT-001: not a workspace"; return 0; fi
  out=$(find "$1" -path '*/node_modules' -prune -o \( -name 'next.config.*' \) -type f -print 2>/dev/null | while read -r c; do
    [ "$(dirname "$c")" = "${1%/}" ] && continue
    grep -HnE 'root[[:space:]]*:[[:space:]]*(__dirname|process[.]cwd[(][)])[[:space:]]*([^+.[:space:]]|$)' "$c" \
      | sed 's#$#  (npm hoists dependencies to the workspace root; derive the build root by walking up to the workspace manifest; M-121)#; s#^#FINDING WS-ROOT-001: #'
  done)
  if [ -n "$out" ]; then printf '%s\n' "$out"; else echo "PASS WS-ROOT-001: no build root is fixed to the package directory"; fi
}
```

### FLOOR-001, DEC-003, DEC-004, DEC-005, DEVIATION-001 — Runtime floor, contract deviations, decision order, and substituted paths (M-132), with contract field coverage

M-132 (external audit A-1, A-2, A-3, A-8). Five checks, decided for this system. FLOOR-001, DEC-004, DEC-005, and
DEVIATION-001 are mechanical; DEC-003 verifies the presence of the section; its trigger is a word list, so a record that uses a contract word
without citing a file is a stated limit, and the reasoning of each field is a
reviewer decision (a stated limit):

- **FLOOR-001 (A-1).** A runtime API that a version of the runtime does not have is a `FAIL` when the
  project's `engines.node` floor is below the version that adds it. The table lists each API with the
  `major.minor` that adds it per major line, and its official source. FLOOR-001 checks the APIs the table
  lists; it cannot enumerate every runtime API a program uses, so an API outside the table is a reviewer check
  against the official documentation for the floor, stated in the report and never passed silently. A floor below the lowest listed major is a `FAIL`; a floor between listed majors is `NOT VERIFIED`;
  a floor above the highest listed major is not judged by the table: the table records only the version that adds
  the API, and the reviewer checks later majors against the official documentation. Entries are added only with an
  official source. Initial entry: `import.meta.main` (Node documentation, Modules: ECMAScript modules,
  "Added in: v24.2.0, v22.18.0"; stability 1.0).
- **DEC-003 (A-2).** A decision record that cites a contract or source document must carry a `Deviations`
  (or `Desviaciones`) section. The check verifies only that the section exists; the section must then list each
  field the code does not match, with its file and line, or state that none differs. An empty section passes the
  check and fails the reviewer, and that is recorded as a limit.
- **DEC-005 (A-2, field coverage).** When a decision record cites a JSON contract that exists in the target
  repository, every field name of that contract (the quoted keys that are not JSON Schema keywords) is named in
  the record's Deviations section. The check covers the field names the document declares; it does not compare
  values, and a field that exists only in the code is a reviewer decision (a stated limit). A cited contract
  that is not in the repository is `NOT VERIFIED`, never a pass. A citation is read whether or not it is in backticks.
  The keyword exclusion also skips a data field named `type`, `title`, `format`, `default`, or `description`; that is a
  stated limit of the check.
- **DEC-004 (A-3).** A record that claims its decision precedes the implementation is kept only when the
  commit that introduces the record is a strict ancestor of the first commit that adds the code it governs.
  Git order is evidence of introduction, not of authorship. The trigger is a fixed list of phrases, so an order
  claim worded otherwise is a stated limit, not a verdict.
- **DEVIATION-001 (A-8).** A guide that cites a path that climbs out of its folder with `../` and does not resolve
  from its own location is a substitution. A path written without `../` is not read by this check (a stated limit). The sweep selects scenario guides by name (`guias/`, `guide`, `scenario`); a guide with another name is not selected (a stated limit). The report declares each substitution with the word `DEVIATION`, the guide path, and the path
  used. A substitution the report does not declare is a `FAIL`. The guide is read-only evidence.

```sh
# FLOOR-001 table: pattern | major.minor that adds the API, per major line (ascending) | official source.
runtime_api_floor_table() {
  printf '%s\n' 'import\.meta\.main|22.18 24.2|https://nodejs.org/api/esm.html (import.meta.main: Added in v24.2.0, v22.18.0)'
}

# $1 = repository root; $2... = source files, relative to it. Reads engines.node from package.json.
runtime_floor_check() {
  root="$1"; shift
  # The value is read whether package.json is written on one line or many (the JSON is joined first).
  floor=""
  [ -f "$root/package.json" ] &&
    floor="$(tr -d '\n' < "$root/package.json" | sed -n 's/.*"engines"[^}]*"node"[[:space:]]*:[[:space:]]*"\([^"]*\)".*/\1/p')"
  if [ -z "$floor" ]; then
    echo "NOT VERIFIED FLOOR-001: package.json declares no engines.node floor, so runtime API use is not verified (M-132)"
    return 0
  fi
  fmaj="$(printf '%s' "$floor" | sed -nE 's/^[^0-9]*([0-9]+).*/\1/p')"
  fmin="$(printf '%s' "$floor" | sed -nE 's/^[^0-9]*[0-9]+\.([0-9]+).*/\1/p')"
  if [ -z "$fmaj" ]; then
    echo "NOT VERIFIED FLOOR-001: engines.node '$floor' is not a version floor (M-132)"
    return 0
  fi
  fver=$(( fmaj * 1000 + ${fmin:-0} ))
  runtime_api_floor_table | while IFS='|' read -r pat mins src; do
    for f in "$@"; do
      [ -f "$root/$f" ] || continue
      grep -nE "$pat" "$root/$f" 2>/dev/null | grep -vE '^[0-9]+:[[:space:]]*(\*|//|/\*)' |
      while IFS= read -r hit; do
        ln="${hit%%:*}"
        v=""; found=""; lo=""; hi=""
        for m in $mins; do
          mj="${m%%.*}"; mn="${m#*.}"
          [ -n "$lo" ] || lo="$mj"
          hi="$mj"
          if [ "$mj" = "$fmaj" ]; then
            found=1
            if [ "$fver" -ge $(( mj * 1000 + mn )) ]; then v=PASS; else v=FAIL; fi
          fi
        done
        if [ -z "$found" ]; then
          if [ "$fmaj" -lt "$lo" ]; then v=FAIL
          elif [ "$fmaj" -gt "$hi" ]; then v=PASS
          else v=NOT_VERIFIED; fi
        fi
        case "$v" in
          FAIL) echo "FAIL FLOOR-001: $f:$ln: the engines floor $floor is below the version that adds this API ($mins; $src); raise the floor or use a native equivalent (M-132)" ;;
          NOT_VERIFIED) echo "NOT VERIFIED FLOOR-001: $f:$ln: the engines floor $floor lies between listed majors ($mins); the reviewer checks the API for that line (M-132)" ;;
        esac
      done
    done
  done
}

# DEC-003: $1 = repository root; $2... = decision records, relative to it.
decision_deviation_check() {
  root="$1"; shift
  for r in "$@"; do
    [ -f "$root/$r" ] || continue
    grep -qiE 'contract|contrato|source document|documento fuente|documento de origen|fuente' "$root/$r" ||
      grep -qE '`[^`]+\.(json|ya?ml)`' "$root/$r" || continue
    grep -qiE '^#+ .*(deviation|desviaci)' "$root/$r" && continue
    echo "FAIL DEC-003: $r:1: the record cites a contract or source document and has no Deviations section; list each field that differs from the code, or state that none differs (M-132)"
  done
}

# DEC-005 (A-2): every field name of a cited JSON contract that exists in the target is named in the record's
# Deviations section. $1 = repository root; $2 = record, relative to it.
decision_field_check() {
  root="$1"; rec="$2"
  refs="$(grep -oE '[A-Za-z0-9_./-]+\.json' "$root/$rec" 2>/dev/null | sort -u)"
  [ -n "$refs" ] || return 0
  section="$(awk 'tolower($0) ~ /^#+ .*(deviation|desviaci)/ { on = 1; next } on && /^#+ / { on = 0 } on' "$root/$rec")"
  printf '%s\n' "$refs" | while IFS= read -r j; do
    [ -n "$j" ] || continue
    if [ ! -f "$root/$j" ]; then
      echo "NOT VERIFIED DEC-005: $rec:1: the cited contract $j is not in the target repository; its field names are not verified (M-132)"
      continue
    fi
    keys="$(grep -oE '"[A-Za-z_][A-Za-z0-9_.-]*"[[:space:]]*:' "$root/$j" | sed -E 's/"//g; s/[[:space:]]*://' |
      grep -v '^[$]' | grep -vxE 'type|properties|required|items|description|title|enum|format|additionalProperties|default|examples|minLength|maxLength|minimum|maximum|exclusiveMinimum|exclusiveMaximum|multipleOf|uniqueItems|contains|dependentRequired|dependentSchemas|if|then|else|const|pattern|oneOf|anyOf|allOf|not|definitions|prefixItems|patternProperties' | sort -u)"
    for k in $keys; do
      ke="$(printf '%s' "$k" | sed 's/[].[*^$/\\]/\\&/g')"
      printf '%s\n' "$section" | grep -qE -- "(^|[^A-Za-z0-9_-])$ke([^A-Za-z0-9_-]|\$)" ||
        echo "FAIL DEC-005: $rec:1: field \"$k\" of $j is not named in the Deviations section (M-132)"
    done
  done
}

# DEC-004: $1 = repository root; $2 = record; $3 = code path the record governs. Relative to the root.
decision_order_check() {
  root="$1"; rec="$2"; code="$3"
  grep -qiE 'antes de implementar|antes de la implementaci|previo a implementar|previa a la implementaci|anterior a la implementaci|precede[sd]? (a la |a |the |la )?implementaci|before implementing|before (any )?implementation|precede[sd]? (the )?implementation|prior to implementation|revisi[oó]n previa' "$root/$rec" 2>/dev/null || return 0
  if [ -z "$code" ]; then
    echo "NOT VERIFIED DEC-004: $rec:1: the record claims a decision order and names no governed path in backticks; the order claim is not verified (M-132)"
    return 0
  fi
  if ! bounded git -C "$root" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
    echo "NOT VERIFIED DEC-004: $rec:1: the target is not a git repository; the commit order is not verified (M-132)"
    return 0
  fi
  rc="$(bounded git -C "$root" log --reverse --diff-filter=A --format=%H -- "$rec" 2>/dev/null | head -1)"
  ic="$(bounded git -C "$root" log --reverse --diff-filter=A --format=%H -- "$code" 2>/dev/null | head -1)"
  if [ -z "$rc" ] || [ -z "$ic" ]; then
    echo "NOT VERIFIED DEC-004: $rec:1: no introducing commit for the record or for $code; the order claim is not verified (M-132)"
    return 0
  fi
  [ "$rc" != "$ic" ] && bounded git -C "$root" merge-base --is-ancestor "$rc" "$ic" && return 0
  if [ "$rc" = "$ic" ]; then
    echo "FAIL DEC-004: $rec:1: the record and $code enter the history in the same commit $(printf %.7s "$rc"); a decision claimed before the code needs an earlier commit (M-132)"
  else
    echo "FAIL DEC-004: $rec:1: the record claims it precedes the implementation, but its introducing commit $(printf %.7s "$rc") is not an ancestor of the first commit $(printf %.7s "$ic") that adds $code (M-132)"
  fi
}

# DEVIATION-001: $1 = repository root; $2 = scenario guide; $3 = report. Both relative to the root.
fixture_deviation_check() {
  root="$1"; guide="$2"; report="${3:-}"
  # A path ends on a letter, digit, underscore, or hyphen, so a sentence-final period is not read as part of a path.
  grep -oE '(\.\./)+[A-Za-z0-9_/.-]*[A-Za-z0-9_-]' "$root/$guide" 2>/dev/null | sort -u | while IFS= read -r p; do
    [ -e "$root/$(dirname "$guide")/$p" ] && continue
    # No report named: the substitution is not declared anywhere, so the verdict is NOT VERIFIED, never a pass.
    if [ -z "$report" ]; then
      echo "NOT VERIFIED DEVIATION-001: $guide: the path $p does not resolve and no report is named for the check (M-132)"
      continue
    fi
    # The DEVIATION line of the report names both the guide and the path it substituted.
    pe="$(printf '%s' "$p" | sed 's/[].[*^$/\\]/\\&/g')"
    if grep -F 'DEVIATION' "$root/$report" 2>/dev/null | grep -E -- "$pe([^A-Za-z0-9_/.-]|\\.([^A-Za-z0-9_/-]|\$)|\$)" | grep -qF -- "$guide"; then
      continue
    fi
    echo "FAIL DEVIATION-001: $guide: the path $p does not resolve and the report $report has no DEVIATION line naming $guide and $p (M-132)"
  done
}
```

## Procedure

1. Resolve the target project root, the base revision, and the change set
   (staged, unstaged, untracked). Record HEAD and the branch.
2. Exclude generated output, dependencies, and build artifacts.
3. Read the coverage table below first. Then read only the detector sections
   whose rows apply, located by their `###` headings. The file is large; a
   section of a row that does not apply is not read, and that row is reported
   as `N/A` with its reason, never as run. Run **every row of the coverage table below whose "Applies when" holds**.
   The table is the complete list of the detectors this file defines. A detector or check that a workflow defines is a control only when the procedure that a verdict cites runs it on the scope it covers (M-75). A row
   that applies and is not run is a skipped check: it is reported as
   `NOT VERIFIED` with its reason and never as passing. A detector that
   exists in this file and is absent from the table is a defect of this file,
   and `V2.77` in `workflows/system-validation.md` reports it.
4. Run `TYPE-002` over the contract files identified by `TYPE-001`.
5. When a claim, a contract, or a pattern is corrected, search its text across
   the change set and the project sweep. Every surviving occurrence is a finding
   with its `file:line`, so a correction in a test or a contract is not complete
   while a source comment still states the old claim (M-75, M-68).
6. Review each match against the allowed reasons before reporting it. A match
   labelled pre-existing is passed to `origin_check` with the base revision, and the
   label stands only when the base revision holds the line (`ORIGIN-001`, M-126).
7. Report every finding with `file:line`, the rule id, the severity, and the
   concrete fix. Audit memory (M-125) decides only whether an unchanged unit is
   reused: the rules of this file still run on every unit that is not reused.
   The reuse is never applied to a cross-unit criterion.

### Coverage table

| Rule | Scope | Applies when |
|---|---|---|
| `FUNC-001` | change set | TypeScript or JavaScript source is created or modified |
| `TYPE-001` | change set | TypeScript or JavaScript source is created or modified |
| `TYPE-002` | contract files named by `TYPE-001`; `consumer_group_check` | a contract file is in the change set |
| `TYPE-003` | change set | a contract is forwarded by a re-export or alias |
| `TYPE-004` | source tree | any contract is declared in the change set |
| `FILE-001` | change set and source tree | source is created or modified |
| `STRUCT-001`, `STRUCT-006` | every feature folder | the project is feature-driven |
| `STRUCT-002`, `STRUCT-003` | feature imports and public APIs | the project is feature-driven |
| `STRUCT-004` | created tree | a new tree is created |
| `STRUCT-005` | repository topology | the project is a monorepo |
| `STRUCT-007` | contract files in feature folders | the project is feature-driven |
| `CONFIG-001` | added configuration and lint files | the change adds lint or configuration files |
| `LAYER-001` | source tree | the architecture declares layers |
| `TEST-001`, `TEST-002` | created and modified test files | a test file is created or modified |
| `TEST-003` | test and test-support files, change set and sweep | a test or test-support file is created or modified |
| `TEST-004` | created/modified source and test files, optional scope manifest | a behavioral source file is created or modified |
| `DEAD-EXPORT-001` | modules that add an export | an export is added |
| `SAFE-001`, `SAFE-002`, `SAFE-003` | changed files of any type, including shell scripts and workflow YAML (`safe_cleartext_check`, `safe_bound_check`) | outbound calls, URLs, endpoints, or temporary paths change in any file type (M-54, M-55, M-58) |
| `GUARD-001` | changed shell and workflow YAML files, against the tracked test files | a changed shell or workflow file contains a guard (M-113) |
| `SAFE-004`, `SAFE-005`, `SAFE-006`, `SAFE-007`, `AUTH-001` | changed files | URLs, cache, credentials, backup, or identity change |
| `DEP-001` | manifest and lockfile diff | a manifest or lockfile changes |
| `SAFE-008`, `SAFE-009` | changed files | cross-origin, development tools, uploads, or file writes change |
| `I18N-001`, `I18N-002`, `I18N-003`, `I18N-004` | changed UI and formatter files | the approved requirement includes locales or RTL |
| `CONSUME-001` | changed units | a changed unit consumes another unit |
| `DEC-001` | decision records in the change set | a record or pattern table is in the change set |
| `CLAIM-001` | documents and source comments in the change set; `gate_claim_check` over the documents of the sweep | a changed file contains text, or a document says a gate, pipeline, or contract was demonstrated to reject a violation (M-119) |
| `ERR-001` | source files in the change set and the sweep; the typed-class search reads the whole project | a source file is created or modified in a project that declares a typed error class |
| `ERR-002` | contract documents, source and test files in the sweep; the lowercase error branches (`kind`, `reason`, `errorKind`, `failure`) are read by the same function (M-118) | a project declares error codes in a contract document, or a source file names an error branch with a lowercase discriminant |
| `ERR-003` | source files in the sweep, contract documents | a source file quotes an upper-snake error code |
| `ENTRY-001` | source files and test files in the change set and the sweep | a source file reads `process.argv`, or is named for exit and returns a code literal; each exit code it sets is asserted (M-118, M-132) |
| `ERR-002` per site | source files and test files in the change set and the sweep | a code is emitted from several sites (M-118) |
| `DELIVERY-001` | workflow YAML in the change set and the sweep | a workflow names an approval (M-114) |
| `DELIVERY-002` | workflow YAML in the change set and the sweep | a workflow checks out a dispatched ref and deploys (M-116) |
| `IMPORT-001` | source files in the change set and the sweep | a source module is changed (M-117) |
| `EXEC-001` | reports and documents in the change set and the sweep | a document claims that an agent or a prompt ran (M-115) |
| `GATE-002` | workflow files and shell scripts in the change set and the sweep | a workflow or script is created or modified (M-123) |
| `CLAIM-002` | documents in the change set and the sweep; `redaction_claim_check` | a document claims a field is redacted (M-124) |
| `VAL-001` | source files in the change set and the sweep | a source file reads `process.argv` |
| `DB-003` | source files in the change set and the sweep | a source file holds a page query inside a loop |
| `DB-001` | source files in the change set and the sweep (a pre-existing runtime DDL is a finding, not a blocker) | any source file is created or modified |
| `DB-002` | migrations and tests in the change set and the sweep | a migration is created or modified |
| `DB-004` | source files and migrations in the change set and the sweep | a source file issues a `SELECT` with a `WHERE` or `AND` equality, or a migration creates an index (M-85) |
| `DB-005` | migrations and tests in the change set and the sweep | a migration adds a visibility column such as `deleted_at` (M-100) |
| `DB-006` | source files in the change set and the sweep | a source file captures a schema probe in a field or module constant (M-102) |
| `CACHE-001` | source files in the change set and the sweep | a source file reads a cache and decides a charge, authorization, or revocation (M-101) |
| `AUTH-002` | changed authorization, permission, role, or scope files | such a file is created or modified (M-86) |
| `AUDIT-SKIP-001` | changed paths of the task (tracked against the base, untracked, and `base..HEAD`) and the task checkpoint (`audit_skip_check`, `audit_skip_record_check`) | the learning cycle considers skipping the auditor for an R1 task, or the commit gate reads a record that skipped it (M-136) |
| `COMMIT-002` | commits in `base..HEAD` against the approved scope manifest | a commit proposal is prepared or a commit text is delivered (M-87) |
| `SCOPE-001` | change set, tracked and untracked, against the approved manifest | any change set exists; a missing manifest is a `FAIL` (M-90, M-91) |
| `SCOPE-002` | change set diff against the approved manifest | a source, configuration, or test file is modified |
| `SKILL-EVAL-001` to `SKILL-EVAL-004` | `evals/registry.md` against `skills/` and the constant commit, for the list of scoped paths | this repository, and the change set names a path under `skills/` or `evals/` (M-138); not part of the sweep |
| `APPROVAL-001` | reports, decision records, checkpoints, and proposals in the change set, and every Markdown document of the sweep (M-92, M-111) | such a file claims a human approval (M-92) |
| `EVIDENCE-001` | documents in the change set and the sweep | a document claims a time window, counts a set, or says a tool covers files without the tool's file resolution (M-109) |
| `PRECOND-001` | documents in the change set and the sweep | a document declares an initial state or a precondition (M-108) |
| `CI-001`, `NODE-001`, `DEP-RANGE-001` | the whole project, from the health probe | the health probe runs (M-112) |
| `TEARDOWN-001` | the task checkpoint in the handoff directory | a commit proposal is prepared or a commit text is delivered (M-93) |
| `INV-001` | reports or analyses that list an inventory | the change set contains such a report |
| `STATE-001` | read-only gates | a read-only gate runs |
| `A11Y-001`, `A11Y-002` | changed UI and platform files | accessibility applies |
| `DIP-002` | changed logic modules | a logic module imports platform code |
| `DIP-001` | every source file of the change set and the sweep; the `DEC-001` cross-check reads the whole source tree | a source file is created or modified, or a decision record claims APPLIES or PRESERVED for DIP (M-96) |
| `ARTIFACT-001` | documents in the change set and the sweep | a document cites an artifact path (M-97), a path that climbs out of the repository, a home or absolute path, or a directory (M-110) |
| `BEHAVIOR-001` | modified test files against the base revision, and the approved manifest | a test file is modified (M-94) |
| `PREFLIGHT-001` | the target repository, before alignment | a task begins alignment (M-95) |
| `COMMIT-001` | each proposed commit group, from `workflows/commit.md` Phase 11 | a commit group is proposed or a commit text is delivered |
| `BOUND-001` | changed source files that declare a bound, and the test files | a changed source declares a timeout, a busy or lock wait, a deadline, or a retry budget |
| `COMMENT-001` | changed TypeScript or JavaScript files | a changed file contains a comment |
| `COMMENT-001` (names) | changed source files; `comment_name_check` | a changed comment names a header such as `x-user-id` (M-129) |
| `GIT-001` | documents in the change set and the sweep, and the whole delivery report text at the pre-delivery gate; `git_claim_check` takes the base | a document cites a commit, a branch, or an uncommitted state (M-127) |
| `CONSIST-001` | documents in the change set and the sweep | a document states the same count more than once (M-128) |
| `CLIENT-ID-001` | changed client source files; `client_identity_literal_check` | a changed client file carries a literal identity (M-130) |
| `GUARANTEE-001` | documents in the change set and the sweep; `guarantee_entry_check` | a document states a guarantee (idempotency, a single charge) (M-131) |
| `CONVERGE-001` | `workflows/system-validation.md` fixture blocks and the sweep of `workflows/output-compliance.md`; `converge_calls_check` and `converge_trap_check` in V3.04 | a sweep call with an underscore name has no definition, or a fixture directory has no trap (M-133) |
| `FLOOR-001` | source files in the change set and the sweep; `runtime_floor_check` with the target project's `engines.node` declaration | a source file uses an API of the runtime table and the `engines.node` floor is below the version that adds it (M-132) |
| `DEC-003` | decision records in the change set and the sweep; `decision_deviation_check` | a record cites a contract or source document and has no Deviations section (M-132) |
| `DEC-005` | decision records in the change set that cite a JSON contract present in the repository; `decision_field_check` | a field name of the cited contract is not named in the record's Deviations section (M-132, A-2) |
| `DEC-004` | decision records in the change set; `decision_order_check` for each backticked source path the record names | a record claims it precedes the implementation and the commit order does not show it (M-132) |
| `DEVIATION-001` | scenario guides in the change set that cite a `../` path; `fixture_deviation_check` against the report named by `REPORT` | a guide path does not resolve and the report has no DEVIATION line naming the guide and the path; with no report named the verdict is `NOT VERIFIED` (M-132) |
| `ORIGIN-001` | every finding a report labels pre-existing; `origin_check` takes the base | a finding is labelled pre-existing, or the base is needed to prove it (M-126) |
| `DEC-002` | decision records and contract documents, every line with a citation | a record or contract document is in the change set (R-136, R-145) |
| `DEL-001` | source files in the change set and the sweep | a source file removes a path recursively or overwrites a supplied path (M-103) |
| `PARSE-001` | source files in the change set and the sweep | a source file assigns the result of `JSON.parse(` (M-104) |
| `SRP-001` | source files and workflow YAML in the change set and the sweep; `srp_record_check` and `srp_claim_check` for each decision record | a source file or workflow contains three or more kinds of responsibility, or a decision record names a listed unit or claims one responsibility for it (M-107) |
| `DUP-001` | source files in the change set against the source tree; `dup_block_check` over shell and workflow YAML | a changed file declares a helper of three or more lines that another unit also declares, or a changed shell or workflow file repeats a six-line block (M-105) |
| `TRACE-001` | catalog and documents in the change set; `trace_check` takes the catalog and its prefix | a document cites a requirement identifier of a catalog, or a catalog lists a document (M-106) |
| `REPORT-001` | every delivered audit, review, or gate report that carries a verdict matrix | a report with a dimension matrix is delivered (M-80: a verdict matrix is consistent with its own rules) |
| `CHECK-001`, `CHECK-002` | phase reports | the work reports phases or checklists |
| `GATE-001` | installation proposals | a dependency or tooling installation is proposed |
| `PKG-DTS-001`, `PKG-PEER-001`, `VERIFY-GEN-001`, `WS-ROOT-001` | publishable manifests, their tsconfig and `src` files, the CI workflows, and the Next.js configs of a workspace; the sweep runs the last three, and the reviewer runs `PKG-DTS-001` | a manifest, tsconfig, source, workflow, or build config is created or modified (M-121) |
| Whole-project sweep | project, health probe | the health probe runs; the sweep is not a change-set check |

### ORIGIN-001 — A finding is pre-existing only when the base revision holds it (M-126)

Canonical rule: Origin of a finding (M-126).

M-126: a finding is labelled pre-existing only when the base revision already holds the
same line, and the proof is the base revision itself, never the author's memory or a
label in a report. The check reads each finding (`FAIL` or `NOT VERIFIED` with
`file:line`) and counts the trimmed text of that line in the working tree and in the
base revision. When the working tree holds more copies than the base revision, the line
is **introduced by the change set**, and it is a `FAIL` that blocks the task; the
label `pre-existing` is a `FAIL` of this rule. When the base revision holds at least as
many copies, the finding is pre-existing and does not block an unrelated task. A base
revision that does not resolve is `NOT VERIFIED`, never pre-existing.

The FS-09 external audit labelled `ALTER TABLE orders ADD COLUMN tenant_id` as a
pre-existing pattern. `ORIGIN-001` decides it from the base revision, not from the label.

```sh
# $1 = repository root; $2 = base revision. Reads the detector output on stdin, one
# "FAIL|NOT VERIFIED <RULE>: <file>:<line>: ..." line per finding.
origin_check() {
  root="$1"; base="$2"
  while IFS= read -r hit; do
    loc="$(printf '%s\n' "$hit" | sed -n 's/^[^:]*: \([^:]*\):\([0-9][0-9]*\):.*/\1 \2/p')"
    [ -n "$loc" ] || continue
    file="${loc% *}"; ln="${loc##* }"
    if ! git -C "$root" rev-parse --verify --quiet "$base^{commit}" >/dev/null 2>&1; then
      echo "NOT VERIFIED ORIGIN-001: $file:$ln: base revision $base does not resolve; the origin of the finding is not proven (M-126)"
      continue
    fi
    text="$(sed -n "${ln}p" "$root/$file" 2>/dev/null | sed 's/^[[:space:]]*//; s/[[:space:]]*$//')"
    if [ -z "$text" ]; then
      echo "NOT VERIFIED ORIGIN-001: $file:$ln: the line is empty or unreadable; the origin is not proven (M-126)"
      continue
    fi
    now="$(grep -cF -- "$text" "$root/$file" 2>/dev/null || true)"
    before="$(git -C "$root" show "$base:$file" 2>/dev/null | grep -cF -- "$text" || true)"
    if [ "${before:-0}" -ge "${now:-0}" ]; then
      echo "PREEXISTING ORIGIN-001: $file:$ln: the base revision holds this line ($before of $now copies); it does not block the task (M-126)"
    else
      echo "FAIL ORIGIN-001: $file:$ln: introduced by the change set (absent from $base: $before of $now copies); it blocks the task (M-126)"
    fi
  done
}
```

### GIT-001 — A git-state claim in a document matches git (M-127)

Canonical rule: Git claims are verified (M-127).

M-127: a document that states a commit, a branch, or an uncommitted state is checked
against the repository, and the claim is kept only when git confirms it. A commit and an
uncommitted-work claim are read within two lines of their context; a branch is read only
where one line holds both its context keyword and its token:

- a commit cited in backticks, or after the word `commit`, must resolve
  (`git cat-file -e`); a commit that does not resolve is a `FAIL`;
- a branch cited with a type/name form must exist, and a commit cited with it
  must be an ancestor of that branch (`git merge-base --is-ancestor`);
  a commit that is not on the cited branch is a `FAIL`;
- a claim of uncommitted or "sin commit" work about a branch is a `FAIL` when that
  branch holds commits beyond the base revision (`git rev-list --count base..branch`).

Stated limits (V3.05): a branch is claimed only where the same line holds a branch context keyword (`branch`, `rama`,
`checkout`, `HEAD`) at a word boundary and the branch token, so a keyword on one line and a
slash-separated phrase on another claim nothing. The prose keywords are read case-insensitively; `HEAD` is
the git ref and is read in uppercase only, so the word `head` in prose claims nothing. A refs/heads/ name and a word
that merely contains `rama` claim nothing; a token that names an existing path or a document file is a path, not a
branch; a URL token is removed from the line and its window before the claim is extracted, so a path segment inside
a URL is never read as a branch and a real token on the same line is still read (audit A-3); a line that
is a shell operand is code, not a claim of the document (it begins with an assignment, a connector, a redirection,
or a word of the fixed command vocabulary, or it redirects to a `$` path; prose that merely mentions a `$` path or a
command is still read); a fenced code block is quoted code. Lines of either kind are excluded from
every window; commit identifiers are read case-insensitively; a flag is reported on the line that holds the token,
once. The branch type prefixes are a closed list (`fs`, `feat`, `fix`, `feature`, `hotfix`, `release`, `bug`, `test`,
`task`, `perf`, `revert`, `build`, `ci`, `style`, `chore`, `docs`, `refactor`), and a branch of an unlisted prefix is
not claimed (stated limit). Every git call in this check runs under the `bounded` alarm (`GIT_TIMEOUT_SECONDS`, 60 s;
V3.05). Cost limit: the check reads a five-line window for every line of a document and runs a git call for each
candidate it finds, so its run time grows with document size; a scoped run over a handful of large documents takes
several minutes, and a full-repository run exceeds eight minutes on the development machine. The sweep therefore
runs it over the change set; a full-repository count is produced deliberately and is not repeated for every task.

A claim whose repository or branch cannot be read is `NOT VERIFIED`. A claim about a
test count at a revision is `NOT VERIFIED` until the run at that revision is cited.

```sh
# $1 = repository root; $2 = base revision; $3... = documents, relative to the root.
git_claim_check() {
  root="$1"; base="$2"; shift 2
  bounded git -C "$root" rev-parse --git-dir >/dev/null 2>&1 || { echo "NOT VERIFIED GIT-001: $root is not a git repository; the git claims are not verified (M-127)"; return 0; }
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    # Stated limit (M-110 decision; V3.05): a line that is a shell operand or assertion is code, not a claim of the
    # document, and is excluded from every window. The command vocabulary is the same fixed list as ARTIFACT-001.
    awk '
      {
        # A URL path segment is not a branch or a commit citation; strip the URL token before it enters a window,
        # so a real citation on the same line is still read (V3.05; audit A-3).
        gsub(/https?:\/\/[^[:space:]]+/, " ")
        n++; L[n] = $0
        # A fenced code block is quoted code, not a claim of the document; neither it nor its markers enter a window.
        if ($0 ~ /^[ \t]*```/) { incode = !incode; op[n] = 1; next }
        op[n] = incode || ($0 ~ /^[ \t]*[A-Za-z_][A-Za-z0-9_]*=/ || $0 ~ /^[ \t]*(\|\||&&|[<>])/ || $0 ~ /[<>] *"?\$/ ||
          $0 ~ /^[ \t]*(\[|:|\.|if|then|else|elif|fi|for|while|until|do|done|case|esac|function|return|exit|set|export|unset|local|declare|readonly|trap|source|eval|exec|shift|read|cd|echo|printf|cat|grep|sed|awk|find|xargs|sort|uniq|head|tail|tr|cut|wc|mkdir|cp|mv|rm|ln|chmod|chown|touch|test|curl|wget|tar|unzip|git|sh|bash|zsh|node|npm|npx|pnpm|yarn|bun|go|cargo|make|python|python3|pip|ruff|prettier|eslint|tsc|jest|vitest|pytest|docker|kubectl|terraform|gh|date|sleep|basename|dirname|mktemp|command|which|type|true|false|sudo|env|time)([ \t]|$)/)
      }
      END { for (i = 1; i <= n; i++) { w = ""; for (j = i - 2; j <= i + 2; j++) if (j >= 1 && j <= n && !op[j]) w = w " " L[j]; printf "%d\034%s\034%s\n", i, w, (op[i] ? "" : L[i]) } }
    ' "$root/$f" |
    while IFS="$(printf '\034')" read -r ln win cur; do
      commits="$(printf '%s\n' "$win" | grep -oiE '(`[0-9a-f]{7,40}`|[Cc]ommit [0-9a-f]{7,40})' | grep -oE '[0-9a-fA-F]{7,40}' | grep -E '[0-9]' | grep -iE '[a-f]' | sort -u)"
      # A branch is claimed only where one line holds both the context keyword and the token: prose keywords are
      # case-insensitive and the git ref `HEAD` is uppercase only (a body part named "head" claims nothing). A token
      # that names an existing path or a document file is a path, not a branch.
      branches=""
      if printf '%s\n' "$cur" | grep -qiE '(^|[^A-Za-z0-9_])(branch|rama|checkout)([^A-Za-z0-9_]|$)' ||
         printf '%s\n' "$cur" | grep -qE '(^|[^A-Za-z0-9_])HEAD([^A-Za-z0-9_]|$)'; then
        branches="$(printf '%s\n' "$cur" | grep -oE '(^|[^A-Za-z0-9_])(fs|feat|fix|feature|hotfix|release|bug|test|task|perf|revert|build|ci|style|chore|docs|refactor)/[A-Za-z0-9._/-]+' | sed -E 's/^[^A-Za-z]+//; s/[.,;:)]*$//' | sort -u |
          while IFS= read -r b; do
            [ -e "$root/$b" ] && continue
            printf '%s\n' "$b" | grep -qE '\.(md|json|ya?ml|ts|tsx|js|jsx|txt|csv|sh)$' && continue
            printf '%s\n' "$b"
          done)"
      fi
      for c in $commits; do
        if ! bounded git -C "$root" cat-file -e "$c^{commit}" 2>/dev/null; then
          # The window carries the token; the claim is reported on the line that contains it, never on a blank line.
          rl="$(awk -v t="$c" 'index($0,t){print NR; exit}' "$root/$f")"
          echo "FAIL GIT-001: $f:${rl:-$ln}: the cited commit $c does not resolve in the repository (M-127)"
        fi
      done
      for b in $branches; do
        if ! bounded git -C "$root" rev-parse --verify --quiet "refs/heads/$b" >/dev/null 2>&1; then
          rl="$(awk -v t="$b" 'index($0,t){print NR; exit}' "$root/$f")"
          echo "FAIL GIT-001: $f:${rl:-$ln}: the cited branch $b does not exist (M-127)"; continue
        fi
        for c in $commits; do
          bounded git -C "$root" cat-file -e "$c^{commit}" 2>/dev/null || continue
          bounded git -C "$root" merge-base --is-ancestor "$c" "$b" 2>/dev/null || { rl="$(awk -v t="$c" 'index($0,t){print NR; exit}' "$root/$f")"; echo "FAIL GIT-001: $f:${rl:-$ln}: the commit $c is not on the cited branch $b (M-127)"; }
        done
        if printf '%s\n' "$win" | grep -qiE 'sin commit|sin confirmar|uncommitted|without (a )?commit|no commit|not committed'; then
          ahead="$(bounded git -C "$root" rev-list --count "$base..$b" 2>/dev/null || echo 0)"
          [ "${ahead:-0}" -gt 0 ] && echo "FAIL GIT-001: $f:$ln: the claim says uncommitted work on $b, but $b holds $ahead commit(s) beyond $base (M-127)"
        fi
      done
    done | sort -u
  done
}
```

### CONSIST-001 — A count repeated in one document has one value (M-128)

Canonical rule: One value per quantity in a document (M-128).

M-128: a quantity stated more than once in one document, for the same noun, has one
value. A document that says `440 tests` in one place and `465 tests` in another is a
`FAIL` of each conflicting line, with the first line that stated the value. A conflict
is `NOT VERIFIED`, not a `FAIL`, when the document states the definition that separates
the two counts within three lines (`definición`, `definition`, `alcance`, `scope`,
`excluye`, `excludes`, `incluye`, `includes`): the author must name the set. Four
readings are not a count of the noun: a line of a fenced code block, a number that is
the end of an identifier or of a decimal (`DEMO-005 test`), a singular `test` that
qualifies the next noun (`8 test files` is a count of test files, not of tests), and a
threshold: a number after `roughly`, `about`, or `aproximadamente`, or the second one of
`100 or 200 files`. Stated limits: a real count written that way is not compared; a fence that is indented
four spaces or more, or by a tab, on its own line, or that is inside a blockquote, is not
read as a fence; and a fence opened on a list-item line and never closed hides the text
after it.

```sh
# $1 = repository root; $2... = documents, relative to the root.
consistency_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk -v f="$f" '
      { n++; L[n] = tolower($0) }
      {
        while (match(L[n], /[0-9][.,][0-9][0-9][0-9]([^0-9]|$)/)) L[n] = substr(L[n], 1, RSTART) substr(L[n], RSTART + 2)
        line = $0; item = sub(/^ *([-*+]|[0-9]+[.)]) +/, "", line)
        if (open_item) sub(/^ */, "", line); else sub(/^ ? ? ?/, "", line)
        mark = substr(line, 1, 1); len = 0
        if (mark == "`" || mark == "~") while (substr(line, len + 1, 1) == mark) len++
        rest = substr(line, len + 1)
        if (open_mark != "") {
          L[n] = ""
          if (mark == open_mark && len >= open_len && rest ~ /^[ \t\r]*$/ && !item) { open_mark = ""; open_item = 0 }
        } else if (len >= 3 && !(mark == "`" && index(rest, "`"))) { open_mark = mark; open_len = len; open_item = item; L[n] = "" }
      }
      END {
        re = "[0-9]+ (tests|test|archivos|files|contextos|contexts|dimensiones|dimensions|commits|casos|cases)"
        k = 0
        for (i = 1; i <= n; i++) {
          rest = L[i]
          while (match(rest, re)) {
            before = RSTART > 1 ? substr(rest, 1, RSTART - 1) : ""
            tok = substr(rest, RSTART, RLENGTH); rest = substr(rest, RSTART + RLENGTH)
            if (before ~ /[a-z0-9_][.,_-]?$/) continue
            if (before ~ /(roughly|about|aproximadamente|[0-9] or|[0-9] o) $/) continue
            split(tok, p, " ")
            if (p[2] == "test" && p[1] != 1 && match(rest, /^ (files?|suites?|cases?|runs?|blocks?|projects?|groups?|commands?|scripts?)/)) p[2] = p[2] substr(rest, 1, RLENGTH)
            k++; occN[k] = p[1]; occW[k] = p[2]; occL[k] = i
          }
        }
        for (a = 1; a <= k; a++) {
          if (!(occW[a] in first)) { first[occW[a]] = occN[a]; firstL[occW[a]] = occL[a]; continue }
          if (first[occW[a]] == occN[a]) continue
          def = 0
          for (j = occL[a] - 3; j <= occL[a] + 3; j++)
            if (j >= 1 && j <= n && L[j] ~ /definici|definition|alcance|scope|excluye|excludes|incluye|includes/) def = 1
          tag = def ? "NOT VERIFIED" : "FAIL"
          printf "%s CONSIST-001: %s:%d: \"%s %s\" conflicts with \"%s %s\" stated at line %d; state the set that separates them or correct the value (M-128)\n", tag, f, occL[a], occN[a], occW[a], first[occW[a]], occW[a], firstL[occW[a]]
        }
      }' "$root/$f"
  done
}
```

### COMMENT-001 — A comment that names a header or identifier matches the code (M-129)

Canonical rule: A comment that names a header matches the code (M-129).

M-129: a comment that names a header (`x-user-id`) is a claim that the code sends or reads
that header. The check extracts each header token from every comment line of a changed
source file and searches the non-test, non-comment code of the change set for it. A token
that no such code carries is a `FAIL` with the comment's `file:line`, because the comment
states a behavior the code does not have (the external audit found `x-user-id` stated in a
tRPC client comment that sent no such header). Test files and comments do not count as
code for this check.

```sh
# $1 = repository root; $2... = source files of the change set, relative to the root.
comment_name_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.py|*.go|*.java|*.kt|*.cs|*.rb|*.php) ;; *) continue ;; esac
    case "$f" in *test*|*spec*|*__tests__*) continue ;; esac
    [ -f "$root/$f" ] || continue
    grep -nE '^[[:space:]]*(\*|//|/\*)' "$root/$f" 2>/dev/null | while IFS= read -r c; do
      ln="${c%%:*}"; body="${c#*:}"
      printf '%s\n' "$body" | grep -oiE 'x-[a-z0-9]+(-[a-z0-9]+)+' | tr 'A-Z' 'a-z' | sort -u | while IFS= read -r t; do
        found=""
        for g in "$@"; do
          case "$g" in *test*|*spec*|*__tests__*) continue ;; esac
          [ -f "$root/$g" ] || continue
          if grep -iF -- "$t" "$root/$g" | grep -vqE '^[[:space:]]*(\*|//|/\*)'; then found=1; break; fi
        done
        [ -n "$found" ] || echo "FAIL COMMENT-001: $f:$ln: the comment names $t, which no non-test code of the change set carries; the comment or the code is wrong (M-129)"
      done
    done
  done
}
```

### CLIENT-ID-001 — Client code carries no literal identity (M-130)

Canonical rule: Client identity comes from the session (M-130).

M-130: a user, account, tenant, or owner identifier written as a literal in client code
(`userId="user-123"`, `userId: 'u-1'`) is a `FAIL` with its line. The identity is read from
the verified session. Test, mock, fixture, and story files are exempt, because a literal
there is test data. The external audit found `userId="user-123"` passed to the selectors
of a checkout page, which rejected every other session.

```sh
# $1 = repository root; $2... = source files of the change set, relative to the root.
client_identity_literal_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.vue|*.svelte|*.dart|*.swift|*.kt) ;; *) continue ;; esac
    case "$f" in *test*|*spec*|*__tests__*|*.stories.*|*mock*|*fixture*) continue ;; esac
    [ -f "$root/$f" ] || continue
    grep -niE "(userid|user_id|accountid|tenantid|customerid|ownerid)[\"']?[[:space:]]*[:=][[:space:]]*[\"'][A-Za-z0-9_-]+[\"']" "$root/$f" 2>/dev/null |
      sed "s#^#FAIL CLIENT-ID-001: $f:#; s#\$#  (identity literal in client code: take it from the verified session, M-130)#"
  done
}
```

### GUARANTEE-001 — A guarantee claim names its entry point and its test (M-131)

Canonical rule: A guarantee names the entry point it exercised (M-131).

M-131: a document that states a guarantee (idempotent, exactly once, a single charge, only
once) is kept only when the same passage names the real entry point the verification went
through and cites a test file that traverses it. The check reads three lines around each
claim. A claim that lacks either part is `NOT VERIFIED` with its `file:line`, never a pass,
because the detector cannot judge whether the test really crosses the boundary: the reviewer
does, and the hop the test bypasses is named in the report. The external audit accepted an
idempotency claim whose verification bypassed the backend route.

```sh
# $1 = repository root; $2... = documents, relative to the root.
guarantee_entry_check() {
  root="$1"; shift
  for f in "$@"; do
    case "$f" in *.md) ;; *) continue ;; esac
    [ -f "$root/$f" ] || continue
    awk -v f="$f" '
      { n++; L[n] = tolower($0) }
      END {
        for (i = 1; i <= n; i++) {
          # V3.14: a Markdown heading is a section title, not a guarantee claim.
          if (L[i] ~ /^[[:space:]]*#/) continue
          if (L[i] !~ /idempoten|exactly[- ]once|cobro (único|unico)|single charge|only once|solo una vez/) continue
          ep = 0; tr = 0
          for (j = i - 3; j <= i + 3; j++) {
            if (j < 1 || j > n) continue
            if (L[j] ~ /entry point|punto de entrada|endpoint|route|ruta |invokes|se invoca|llamada a través|travers|atraviesa/) ep = 1
            if (L[j] ~ /\.test\.|\.spec\.|_test\.|test_|tests\/|__tests__/) tr = 1
          }
          if (!(ep && tr))
            printf "NOT VERIFIED GUARANTEE-001: %s:%d: the guarantee names no entry point or no test that traverses it; the hop the test bypasses is named (M-131)\n", f, i
        }
      }' "$root/$f"
  done
}
```

### Reporting a failing detector (sweep_run)

A detector fails in two ways. It prints a finding, or it fails inside (an `awk` that is missing or has a syntax error)
and prints nothing, which the sweep would read as a clean result. `sweep_run` makes the second way visible: it runs one
detector in the current shell, because detectors share the sweep's variables, and prints a `NOT VERIFIED SWEEP:` line
that names the detector when it wrote to stderr. The exit status is ignored, because many detectors end with a failing
`grep` when they find nothing and `audit_record_line` exits 3 on purpose. `project_safety_sweep` runs every detector
through it and refuses to start when it is not loaded.

A detector run alone is run through `sweep_run` under POSIX sh (`sh -c '. <detectors> && sweep_run <detector> <args>'`).
A `NOT VERIFIED SWEEP:` line means the detector did not complete, so its scope is `NOT VERIFIED` and the commit gate does
not pass it (`workflows/commit.md`, Phase 2).

Limits: the wrapper reads stderr only, so a detector that silences its own stderr stays silent (`verify_gen_check` and
the `perl ... 2>/dev/null` calls of I18N-001 do). It makes one temporary file per call and removes it before the call
returns; an interrupted sweep can leave one behind. It shows the first line of stderr only.

```sh
# $1... = a detector and its arguments. Prints a NOT VERIFIED line when the detector wrote to stderr.
sweep_run() {
  if [ -n "${ZSH_VERSION:-}" ]; then
    echo "NOT VERIFIED SWEEP: run under POSIX sh, not zsh (word splitting differs; a sweep under zsh checks nothing)"
    return 1
  fi
  sr_name="$1"
  if ! sr_err=$(mktemp "${TMPDIR:-/tmp}/sweep-run.XXXXXX" 2>/dev/null); then
    echo "NOT VERIFIED SWEEP: sweep_run could not create a temporary file, so $sr_name ran unwrapped"
    "$@"; return 0
  fi
  "$@" 2> "$sr_err"
  if [ -s "$sr_err" ]; then
    echo "NOT VERIFIED SWEEP: $sr_name wrote to stderr, so its silence is not a pass: $(head -n 1 "$sr_err")"
  fi
  rm -f "$sr_err"
  return 0
}
```

### SKILL-EVAL-001 to SKILL-EVAL-004 — A new Skill has a passed eval before it reaches skills/

Skill Gate before any Skill write (M-138): a new Skill is a directory `skills/<name>/` that does not exist at the
constant commit `a4cd839ff7449474f48e59543c3901659fea72f1`. It reaches `skills/` only after its eval passed, and its
row in `evals/registry.md` is `passed` with its specification `evals/skills/<name>.md`. This detector compares the
registry with `skills/` and the legacy rule. It applies when the root is this repository (it holds `AGENTS.md` and
`references/mandatory-rules.md`) and the list of scoped paths names a path under `skills/` or `evals/`; elsewhere it
prints nothing. It is not part of `project_safety_sweep`: the commit gate runs it with the list of its Phase 1
(`workflows/commit.md`). A list that cannot be read, an empty `skills/`, and a git that cannot resolve the constant
commit are `NOT VERIFIED SKILL-EVAL-001`, never an empty result.

| Code | Reports |
|---|---|
| `SKILL-EVAL-001` | A wrong header, a row that does not have 7 cells, a duplicate row, a Skill with no row, or a row with no Skill |
| `SKILL-EVAL-002` | A status outside `unmeasured`, `passed`, and `failed`; a `legacy` or `since` value that breaks the registry; a `spec`, `result`, or `date` that breaks it |
| `SKILL-EVAL-003` | A row that is not legacy and is not `passed`; a `passed` row whose specification file does not exist |
| `SKILL-EVAL-004` | A legacy row for a Skill that does not exist at the constant commit; a Skill that exists at the constant commit and has no legacy mark |

The detector proves that the registry and `skills/` agree, that a legacy row names a Skill that existed at the constant
commit, and that a `passed` row has its specification file. It does not prove that an eval ran or that its result is
real, because the results live outside the repository. A Skill that someone writes by hand in `skills/` without a
commit is linked by `workflows/bootstrap.md` at the next first-run; this detector sees it at the next commit proposal.

```sh
# $1 = repository root, $2 = the file of scoped paths. Exit 0 when the check applies: the root holds AGENTS.md and
# references/mandatory-rules.md, and the list names a path under skills/ or evals/.
skill_eval_applies() {
  [ -f "$1/AGENTS.md" ] && [ -f "$1/references/mandatory-rules.md" ] || return 1
  grep -qE '^(skills|evals)/' "$2" 2> /dev/null
}

# $1 = a date YYYY-MM-DD. Exit 0 when it is a valid calendar date, with month lengths and leap years.
skill_eval_date() {
  case "$1" in
    [0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]) ;;
    *) return 1 ;;
  esac
  awk -v d="$1" '
    BEGIN {
      split(d, p, "-")
      y = p[1] + 0; m = p[2] + 0; dd = p[3] + 0
      if (m < 1 || m > 12 || dd < 1) exit 1
      dim = 31
      if (m == 4 || m == 6 || m == 9 || m == 11) dim = 30
      if (m == 2) dim = ((y % 4 == 0 && y % 100 != 0) || y % 400 == 0) ? 29 : 28
      if (dd > dim) exit 1
      exit 0
    }'
}

# $1 = repository root. Prints each row of the table of evals/registry.md as "line<TAB>cell1<TAB>...", the cells trimmed and an
# empty cell written <empty>; the header and the separator are skipped. Prints nothing when the file does not exist.
skill_eval_table() {
  [ -f "$1/evals/registry.md" ] || return 0
  awk '
    /^\|/ {
      n++
      if (n <= 2) next
      row = $0
      sub(/^\| */, "", row)
      sub(/ *\|[ \t]*$/, "", row)
      cells = split(row, c, / *\| */)
      out = NR
      for (i = 1; i <= cells; i++) out = out "\t" (c[i] == "" ? "<empty>" : c[i])
      print out
    }
  ' "$1/evals/registry.md"
}

# $1 = repository root, $2 = the constant commit. Prints FAIL SKILL-EVAL-001, -002, and -003 lines for the header, the cells,
# the duplicates, and the formats of the registry.
skill_eval_rows() {
  sr_root=$1; sr_commit=$2; sr_tab=$(printf '\t')
  [ -f "$sr_root/evals/registry.md" ] || {
    echo "NOT VERIFIED SKILL-EVAL-001: evals/registry.md does not exist, so the rows are not checked"
    return 0
  }
  sr_head=$(awk '/^\|/ { print; exit }' "$sr_root/evals/registry.md")
  sr_hl=$(awk '/^\|/ { print NR; exit }' "$sr_root/evals/registry.md")
  [ "$sr_head" = "| skill | status | legacy | since | spec | result | date |" ] ||
    echo "FAIL SKILL-EVAL-001: evals/registry.md:${sr_hl:-1}: the header is not the seven columns of the registry"
  sr_seen=" "
  skill_eval_table "$sr_root" | while IFS="$sr_tab" read -r sr_ln sr_name sr_st sr_lg sr_sn sr_sp sr_rs sr_dt sr_extra; do
    if [ -n "$sr_extra" ] || [ -z "$sr_dt" ]; then
      echo "FAIL SKILL-EVAL-001: evals/registry.md:$sr_ln: the row does not have 7 cells"
      continue
    fi
    case "$sr_seen" in *" $sr_name "*) echo "FAIL SKILL-EVAL-001: evals/registry.md:$sr_ln: a duplicate row for $sr_name" ;; esac
    sr_seen="$sr_seen$sr_name "
    printf '%s' "$sr_name" | grep -qE '^[a-z0-9][a-z0-9-]*$' ||
      echo "FAIL SKILL-EVAL-002: evals/registry.md:$sr_ln: the skill cell is not a Skill name"
    case "$sr_st" in unmeasured|passed|failed) ;; *) echo "FAIL SKILL-EVAL-002: evals/registry.md:$sr_ln: the status of $sr_name is not unmeasured, passed, or failed" ;; esac
    case "$sr_lg" in
      yes) [ "$sr_sn" = "$sr_commit" ] || echo "FAIL SKILL-EVAL-002: evals/registry.md:$sr_ln: since is not the constant commit" ;;
      -)
        [ "$sr_sn" = - ] || echo "FAIL SKILL-EVAL-002: evals/registry.md:$sr_ln: since is not - for a row that is not legacy"
        [ "$sr_st" = passed ] || echo "FAIL SKILL-EVAL-003: evals/registry.md:$sr_ln: the row of $sr_name is not legacy and is not passed" ;;
      *) echo "FAIL SKILL-EVAL-002: evals/registry.md:$sr_ln: legacy is not yes or -" ;;
    esac
    if [ "$sr_st" = unmeasured ]; then
      [ "$sr_sp$sr_rs$sr_dt" = "---" ] || echo "FAIL SKILL-EVAL-002: evals/registry.md:$sr_ln: an unmeasured row has - in spec, result, and date"
    else
      [ "$sr_sp" = "evals/skills/$sr_name.md" ] || echo "FAIL SKILL-EVAL-002: evals/registry.md:$sr_ln: spec is not evals/skills/$sr_name.md"
      printf '%s' "$sr_rs" | grep -qE '^[A-Za-z0-9][A-Za-z0-9-]*$' ||
        echo "FAIL SKILL-EVAL-002: evals/registry.md:$sr_ln: result is not an id"
      skill_eval_date "$sr_dt" || echo "FAIL SKILL-EVAL-002: evals/registry.md:$sr_ln: date is not a valid YYYY-MM-DD"
    fi
  done
  return 0
}

# $1 = repository root, $2 = the constant commit. Prints FAIL SKILL-EVAL-001, -003, and -004 lines for the Skills of skills/ against the
# rows and the commit, and NOT VERIFIED SKILL-EVAL-001 when git cannot resolve the commit.
skill_eval_legacy() {
  sl_root=$1; sl_commit=$2; sl_tab=$(printf '\t')
  bounded git -C "$sl_root" cat-file -e "$sl_commit^{commit}" 2> /dev/null || {
    echo "NOT VERIFIED SKILL-EVAL-001: git cannot resolve the constant commit, so the legacy rule is not checked"
    return 0
  }
  sl_rows=$(skill_eval_table "$sl_root")
  for sl_dir in "$sl_root"/skills/*/; do
    [ -f "${sl_dir}SKILL.md" ] || continue
    sl_name=${sl_dir%/}; sl_name=${sl_name##*/}
    sl_row=$(printf '%s\n' "$sl_rows" | awk -F"$sl_tab" -v n="$sl_name" '$2 == n { print; exit }')
    if [ -z "$sl_row" ]; then
      echo "FAIL SKILL-EVAL-001: skills/$sl_name/SKILL.md:1: the Skill has no row in evals/registry.md"
      continue
    fi
    sl_ln=$(printf '%s\n' "$sl_row" | awk -F"$sl_tab" '{ print $1 }')
    sl_st=$(printf '%s\n' "$sl_row" | awk -F"$sl_tab" '{ print $3 }')
    sl_lg=$(printf '%s\n' "$sl_row" | awk -F"$sl_tab" '{ print $4 }')
    if bounded git -C "$sl_root" cat-file -e "$sl_commit:skills/$sl_name/SKILL.md" 2> /dev/null; then
      [ "$sl_lg" = yes ] || echo "FAIL SKILL-EVAL-004: evals/registry.md:$sl_ln: $sl_name exists at the constant commit and has no legacy mark"
    else
      [ "$sl_lg" != yes ] || echo "FAIL SKILL-EVAL-004: evals/registry.md:$sl_ln: a legacy row for $sl_name, which does not exist at the constant commit"
    fi
    if [ "$sl_st" = passed ] && [ ! -f "$sl_root/evals/skills/$sl_name.md" ]; then
      echo "FAIL SKILL-EVAL-003: evals/registry.md:$sl_ln: the row of $sl_name is passed and evals/skills/$sl_name.md does not exist"
    fi
  done
  printf '%s\n' "$sl_rows" | awk -F"$sl_tab" '$2 != "" { print $1 "\t" $2 }' | while IFS="$sl_tab" read -r sl_ln sl_name; do
    [ -f "$sl_root/skills/$sl_name/SKILL.md" ] || echo "FAIL SKILL-EVAL-001: evals/registry.md:$sl_ln: the row of $sl_name has no Skill in skills/"
  done
  return 0
}

# $1 = repository root, $2 = the file of scoped paths (one path per line), $3 = the constant commit (optional, for tests).
# Prints nothing outside this repository or when no path under skills/ or evals/ changed.
skill_eval_check() {
  [ "$#" -ge 2 ] || {
    echo "NOT VERIFIED SKILL-EVAL-001: skill_eval_check needs a root and the file of scoped paths"
    return 0
  }
  sk_commit=${3:-a4cd839ff7449474f48e59543c3901659fea72f1}
  [ -f "$1/AGENTS.md" ] && [ -f "$1/references/mandatory-rules.md" ] || return 0
  if [ ! -f "$2" ] || [ ! -r "$2" ]; then
    echo "NOT VERIFIED SKILL-EVAL-001: the file of scoped paths cannot be read, so the Skill evals are not checked"
    return 0
  fi
  skill_eval_applies "$1" "$2" || return 0
  ls "$1"/skills/*/SKILL.md > /dev/null 2>&1 || {
    echo "NOT VERIFIED SKILL-EVAL-001: skills/ holds no Skill, so nothing is compared"
    return 0
  }
  skill_eval_rows "$1" "$sk_commit"
  skill_eval_legacy "$1" "$sk_commit"
  return 0
}
```

## Reporting

```
### OUTPUT COMPLIANCE

- Scope: <paths, branch, commit>
- Checks executed: every coverage-table row whose condition held, with its result
- Result: PASS | FAIL
- Findings:
  - <file>:<line> — <RULE> — <severity> — <reason> — <fix>
- Skipped checks: <check> — <reason>
```

Report `FAIL` when any check fails. Do not report `PASS` for a check that
was not executed, and do not silence a finding because the surrounding task
is complete. A finding inside the declared scope is the task's own defect,
not pre-existing noise.

## Integration

- `workflows/task-to-code.md` Phase 10 runs this workflow before the task is
  considered implemented.
- `workflows/project-validation.md` includes it as a mandatory check for
  software projects with source code.
- `workflows/code-audit.md` uses it as deterministic evidence for
  `FILE_COHESION`, `TYPE_OWNERSHIP`, and `TS_FUNCTION_STYLE` findings.
