# Self-Learning Workflow

## Goal

Let the AI Engineering System improve its own effectiveness over time by
turning observations from real work into durable knowledge: capture small
lessons, consolidate them into a trustworthy set, and promote the stable,
general ones into the canonical knowledge layer through an explicit human
approval.

This workflow is provider-neutral. It is not tied to OpenCode, Claude,
Codex, Aider, or any single client; clients only resolve the store path and
follow the phases below.

This workflow is the canonical definition of capture, consolidation, and
promotion behavior. It is never a retrospective of people or teams; it is
about the system's own engineering knowledge.

---

## Neutral Store

Learnings are written to a user-level directory **outside every target
project's source tree** and outside the canonical ai-engineering repository,
using a provider-neutral root:

```
${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/learnings/<scope>/<entry>.md
```

Rules:

- `AI_ENGINEERING_STATE_HOME` overrides the root when configured and valid;
  otherwise the default `$HOME/.ai-engineering` is used.
- `<scope>` is either `global` for system-wide lessons or `<repo-slug>` for
  project-specific ones, derived from the repository root directory name.
- The store holds only learning metadata and prose. Never store
  credentials, tokens, secrets, cookies, private keys, personal data, or
  private content values.
- Never write learnings inside a target project's source tree or into the
  canonical repository's tracked files.
- Normalize every identifier used as a path component: accept only ASCII
  letters, digits, `-`, `_`, and `.`, with a bounded length; reject empty
  values, path separators, `.`/`..`, and other unsafe characters. After
  building a path, resolve it and verify it still starts with the neutral
  root; reject writes that escape it or follow a symlink outside it.

---

## Ledger

The ledger is the index of the store. It lets a task decide what applies and
whether a lesson is enforced without reading every entry.

- **File:** `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/learnings/index.tsv`,
  tab-separated, one line per entry, with a header line.
- **Columns:** `id`, `scope`, `status`, `check`, `source`, `date`, `path`. The
  entry prose stays in its own file under `learnings/<scope>/`; the index holds
  only the metadata.
- **Conventions:** the `date` column is `YYYY-MM-DD`. An empty `check` column
  or `-` means the entry has no check.
- **ID:** `L-<yyyymmdd>-<slug>`, where the slug is ASCII letters, digits, and
  hyphens, with a bounded length. The same normalization applies to every path
  component (Neutral Store rules). A gate row uses the id grammar of the Skill
  Gate (Phase 4).
- **Statuses and transitions:**

| Status | Meaning | Reached by |
|---|---|---|
| `observed` | One signal, not yet confirmed | Capture from a finding |
| `aprendido` | Confirmed by evidence, has an entry, no enforcing check yet | Evidence confirmed |
| `enforced` | Has a check in the repository, and the check passes | Gap closure merged into the working tree and `system-audit` passes for that check; from `repetido`, when its gate row is `gate-applied` and the check passes on a later task |
| `repetido` | An enforced entry whose check failed on a task | Task check failed; a gate record is opened for the unit that should have prevented the error |
| `superseded` | The evidence contradicts the entry | Evidence contradicts it; the replacement ID is recorded |

- **Leaving `repetido`:** a `gate-rejected` row keeps the entry `repetido`, with
  the reason in the gate file; a `gate-proposed` row that nobody decides keeps
  it `repetido` and is reported by Phase 1; when the entry becomes
  `superseded`, the same index write closes its open gate rows as
  `gate-rejected` with the reason "entry superseded".
- **Deduplication:** before a new row is added, the normalized title is compared
  with the existing rows. A match is merged into the existing row, never added
  as a duplicate. Gate rows are exempt: their ids are unique by construction.
- **Scope:** an entry is `global` only when its evidence is not specific to one
  project. An entry whose evidence names one project keeps that project's scope.
- **Writes:** only the learning cycle of `workflows/task-to-code.md` writes the
  index and the gate files. Each write replaces the file as a whole after the change is computed,
  so an interrupted run never leaves a half-written row.

## Audit Memory (M-125)

The audit memory stops the learning cycle from re-auditing what it already
verified. A unit that passed is correct until its content changes, so it is not
audited again.

- **File:** `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/audits/<repo-slug>/ledger.tsv`,
  tab-separated, with a header line. Columns: `criterion`, `criteria_version`,
  `unit`, `sha256`, `verdict`, `date`, `task`, `commit`.
- **Path components** follow the Neutral Store rules of this file: `<repo-slug>`
  is normalized, and the resolved path must stay under the neutral root.
- **Key:** `criterion` + `criteria_version` + `unit`. One row per key; a new
  result for the same key replaces the old row (whole-file write, as the
  Ledger section does).
- **Criteria version.** The first 16 hexadecimal digits of the SHA-256 of
  `references/audit-pass-criteria.md` as it exists in the working tree of the
  ai-engineering repository at the moment the audit runs. A committed or an
  uncommitted edit of the criteria changes the version and invalidates every
  record, which is the safe direction. The learning cycle computes it on each
  run; it is never copied from a previous record.
- **Repetition row.** When a repetition is recorded for a criterion, the learning
  cycle writes a row with `unit` = `*` and `verdict` = `REPEAT` for that criterion
  and version. Every record of that criterion is then audited. The row is
  removed only after a full audit run of that criterion passes; the removal is
  recorded in the same whole-file write as the new `PASS` rows.
- **Only `PASS` is reusable.** `FAIL`, `NOT VERIFIED`, and `BLOCKED` are written
  for the record and are always audited again.
- **Unit-local criteria only.** A criterion whose verdict reads a file other than
  its unit is never reused. The cross-unit set is: `DEAD-EXPORT-001`, `DUP-001`,
  `DIP-001`, `CONSUME-001`, `ERR-002`, `ERR-003`, `ENTRY-001`, `TRACE-001`,
  `DEC-001`, `DEC-002`, `SRP-001`, and every criterion of the families `SCOPE-`,
  `APPROVAL-`, `CLAIM-`, `EVIDENCE-`, `DELIVERY-`, `CACHE-`, and `COMMIT-`. The
  cross-unit set is fixed here; a new criterion that reads another unit is added
  to it in the same change.
- **Invalidation.** A record is not reused when the content hash differs, when
  the criteria version differs, or when a repetition row exists for its criterion
  and version (the function reads that row; it does not rely on the verdict of
  the unit's own row).
- **Gate results.** A gate result (a command with its exit code) is reusable only
  when the command, the tool version, and the content of its inputs are unchanged.
  Otherwise the command runs again.
- **Writes.** Only the learning cycle of `workflows/task-to-code.md` writes this
  ledger. The caller computes the SHA-256 of each unit at the moment it sends the
  unit to the auditor, and writes a `PASS` row for each unit-local criterion that
  the auditor returned as passed for that unit (the auditor's `PASS` lines, see
  `agents/external-auditor.md`). A `FAIL` or `NOT VERIFIED` is written with the
  same hash, for the record only.

The decision is taken by the following procedure. It reads the ledger and the
unit, and prints `REUSE` or `AUDIT` with the reason. It needs `shasum`; without
it the result is `NOT VERIFIED`, never `REUSE`.

```sh
# M-125: decide whether a unit is reused from the audit memory.
# $1 = ledger, $2 = criteria version, $3 = criterion, $4 = unit path relative to $5, $5 = repository root.
audit_memory_check() {
  ledger="$1"; cv="$2"; crit="$3"; unit="$4"; root="$5"
  command -v shasum >/dev/null 2>&1 || { echo "NOT VERIFIED $crit $unit: shasum is missing"; return 0; }
  case "$crit" in
    DEAD-EXPORT-001|DUP-001|DIP-001|CONSUME-001|ERR-002|ERR-003|ENTRY-001|TRACE-001|DEC-001|DEC-002|SRP-001|SCOPE-*|APPROVAL-*|CLAIM-*|EVIDENCE-*|DELIVERY-*|CACHE-*|COMMIT-*)
      echo "AUDIT $crit $unit: cross-unit criterion, never reused"; return 0 ;;
  esac
  rep=$(awk -F'\t' -v c="$crit" -v v="$cv" '$1==c && $2==v && $3=="*" && $5=="REPEAT" {print "x"; exit}' "$ledger" 2>/dev/null)
  [ -z "$rep" ] || { echo "AUDIT $crit $unit: a repetition is recorded for this criterion"; return 0; }
  [ -f "$root/$unit" ] || { echo "AUDIT $crit $unit: unit missing"; return 0; }
  now=$(shasum -a 256 "$root/$unit" | awk '{print $1}')
  rec=$(awk -F'\t' -v c="$crit" -v v="$cv" -v u="$unit" '$1==c && $2==v && $3==u {r=$0} END{print r}' "$ledger" 2>/dev/null)
  [ -n "$rec" ] || { echo "AUDIT $crit $unit: no record for criteria version $cv"; return 0; }
  sha=$(printf '%s\n' "$rec" | awk -F'\t' '{print $4}')
  verdict=$(printf '%s\n' "$rec" | awk -F'\t' '{print $5}')
  [ "$verdict" = "PASS" ] || { echo "AUDIT $crit $unit: recorded verdict is $verdict"; return 0; }
  [ "$sha" = "$now" ] || { echo "AUDIT $crit $unit: content changed since the PASS record"; return 0; }
  echo "REUSE $crit $unit: PASS record matches sha256 $now"
}
```

## Phase 1 — Apply (Consume)

**Read the store before acting.** A lesson that is never consulted cannot
prevent a repeat, and learning that is not applied is not learning.

At the start of every task, before analysis or implementation:

1. Resolve the store root and the scope for the task: `<repo-slug>` for the
   project, plus `global` for system-wide lessons.
2. Read the entries of both scopes. They are small prose files; read them
   completely. Read the gate rows of the index as well, and report each
   `gate-proposed` row as an open proposal with its id. A gate file is not an
   entry, and Phase 1 never applies a proposal.
3. Apply every entry that is relevant to the task, and say which ones
   applied when reporting.
4. When an entry applies, follow it. **Repeating a lesson the store already
   records is a defect of the task, not bad luck.** The task is not complete
   until the repetition is corrected.
5. When an entry does not apply, say why in one line. A silent skip hides a
   contradiction between the store and the evidence.

An entry that the evidence contradicts is not obeyed: follow the evidence,
and report the entry as superseded in Phase 2. The store is evidence-ranked,
not authoritative.

A store that does not exist, or an empty scope, is not an error. Report
"no applicable learnings" and continue. Never fail a task because the store
is empty.

---

## Phase 2 — Capture

Record observations while they are fresh, as small independent entries.
Capture sources include:

- recurring corrections or preferences from the user
- project-specific conventions, quirks, or constraints
- implementation or design patterns that worked, or failed, and why
- recurring friction in the system's own workflows, Skills, or prompts
- validation surprises, tooling gotchas, and provider behavior

Each entry records at least:

- scope (`global` or `<repo-slug>`)
- a short, specific statement of the lesson
- the context in which it was observed
- the supporting evidence actually observed
- confidence and whether it is confirmed or a hypothesis
- the date and, when available, the task and commit it came from

Do not record speculation as fact. Do not record secrets or personal data.
Do not create a learning for a one-off event with no reusable signal.

---

## Evaluate Findings (every task)

The learning cycle of `workflows/task-to-code.md` ("Learning Cycle") classifies
each finding of the independent audit, and each failing check of step 1, with
this table. When the
Risk-proportional audit (M-136) does not start the auditor for an R1 task, there
are no auditor findings to classify, and there is no repetition either, because
the skip requires `repeats: 0`. The class decides the
action; no class captures a one-off event.

| Class | Test | Action |
|---|---|---|
| Task defect | The finding is in code the task creates or changes, and no store entry covers it | Fix it in the task |
| System gap | An existing rule, check, or workflow of ai-engineering would not have caught it | Record it and close it through the Skill Gate (Phase 4) |
| Learned, not enforced | A store entry covers it, but its check did not catch it | Close the check gap through the Skill Gate (Phase 4) |
| Repetition | A store entry is enforced or `repetido` and its check failed on this change | Defect of the task, and a gate record: `EXTEND` of the unit that should have prevented the error |
| No action | Not reusable, or a one-off with no reusable signal | Report only |

A finding is a system gap only when the evidence names the missing rule or
check. Otherwise it stays a task defect.

## Phase 3 — Consolidate

Merge, deduplicate, and refine captured entries so the store stays small and
trustworthy:

- merge entries that state the same lesson; prefer the clearest wording
- resolve contradictions, preferring the better-evidenced entry and marking
  the weaker one superseded
- discard stale or disproven entries
- keep the scope correct; promote project-specific lessons to `global` only
  when evidence shows they are not project-specific
- keep the store compact; it is a curated set, not a log

---

## Phase 4 — Promote (Proposal Only)

A lesson is promotable when it is stable, general enough to matter beyond
one context, and supported by evidence.

Promotion means changing the canonical knowledge layer — a Skill, a workflow,
`AGENTS.md`, or a reference — to close a gap the evaluation found. It is applied
automatically with these limits; a Skill write is the exception, because it
passes the Skill Gate below and waits for the user's approval:

- the change lands only in the working tree of the ai-engineering repository,
  on the branch the user prepared; the agent never commits, pushes, or merges
  it: it delivers the commit text, and a commit is created by the user or
  under a `/commit` the user typed after its explicit approval (Commit
  Approval Policy)
- present the change, the lesson it encodes, and the evidence in the report
- validate it with `workflows/system-audit.md` before it is reported
- follow the normal branch, dependency, architecture, and validation
  policies for any canonical change
- record the outcome; when a proposal is rejected, keep or revise the
  learning entry rather than silently discarding the observation

Never promote a lesson as a change that bypasses the system's own
guardrails, and never weaken a safety, quality, or cost rule in the name of
learning.

### Skill Gate (M-138)

Skill Gate before any Skill write (M-138): an agent never creates, changes, or removes a Skill at once. Whatever
starts the write (a gap found by the learning cycle, a user request, or the install of an external Skill), the
gate runs first, and the Skill is written only after the user approves its proposal. The instructions require
this; nothing in the repository proves that an agent followed it.

**Scope.** Any creation, change, or removal under `skills/<name>/`. Updating the pin of an external Skill is a
change of that Skill, and the approval that the pin update already needs is its approval. The move of a `synced`
folder out of `skills/` by `workflows/bootstrap.md` is not an agent edit of Skill content and is exempt. A Skill
write always happens inside a task, because the scope manifest of the task is approved at alignment (M-90, M-91).
A conversation that is not a task may propose a Skill, cannot write it, and leaves no record.

**1. Diagnose the cause.** Record one cause. It does not restrict the output.

| Cause | Meaning |
|---|---|
| `instruction` | A rule, prompt, or workflow text is missing, ambiguous, or wrong |
| `context` | The agent lacked the information at the point of decision: not loaded, not available, or stale |
| `tool` | A command, permission, or tool is absent, fails, or was misused |
| `bug` | A check or code of the system is defective |

A request or an install has no error. Its cause field is `need`: the problem the Skill solves, in one sentence.

**2. Review the coverage.** Read the existing Skills, workflows, store entries, and detectors that could cover the
finding or the need, and record what was read. Reuse comes before adjusting, and adjusting before creating.

**3. Choose one output.**

| Output | Meaning |
|---|---|
| `USE_EXISTING` | An existing Skill, workflow, entry, or detector covers it; nothing is written |
| `NO_ACTION` | A one-off, or not reusable; nothing is written |
| `EXTEND` | Change an existing Skill, workflow, reference, detector, or check, or remove a Skill |
| `GUARDRAIL` | Add a deterministic control that blocks the violation |
| `CREATE` | A new Skill or workflow |

An `EXTEND` record states why `USE_EXISTING` was rejected. A `CREATE` record states why `USE_EXISTING` and `EXTEND`
were rejected. A `GUARDRAIL` record, which creates a new control, states why `EXTEND` of an existing check did not
suffice. A check that already exists and missed the error is `EXTEND` of that check; `GUARDRAIL` is for an error
with no check. The class or path decides which outputs are allowed:

| Class or path | Allowed outputs |
|---|---|
| Task defect | None: no gate record |
| No action | None: no gate record |
| System gap | `EXTEND`, `GUARDRAIL`, `CREATE`; or, when the coverage review shows it is covered, reclassified and closed with `USE_EXISTING` or `NO_ACTION` |
| Learned, not enforced | `EXTEND` of the check that missed; `GUARDRAIL` when no check exists and a deterministic check can express it; `EXTEND` of the instruction or workflow text that carries the lesson when no deterministic check can express it |
| Repetition | `EXTEND` of the unit that should have prevented the error before the check ran (a workflow step, an instruction, or the place where the check runs); `CREATE` when no such unit exists |
| User request or external Skill install | Any of the five |

A recurrence is a finding of class Learned, not enforced or Repetition. It never ends in `NO_ACTION` or
`USE_EXISTING`, so the system learns from an error it already recorded. A finding that enters the gate and is
reclassified leaves a row, closed with no write, and is reported with the class it was reclassified to.

**4. Approve.** The approval point is Phase 5 of `workflows/task-to-code.md`. Its alignment summary shows the
diagnosis, the coverage reviewed, the proposed output, and the scope manifest that names the Skill path. The user's
quoted answer (M-92) is the approval, and Phase 10 writes the Skill only after it. An explicit user request that
names the Skill, quoted, is also an approval; when the output disagrees with the request, the agent reports the
output and the user decides. Outputs that do not write a Skill keep the limits of this phase. A pending approval of
a Skill that the user requested is an unfinished requirement, not an open item that lets the task finish.

**Delivery of a new Skill.** A new Skill is a directory `skills/<name>/` that does not exist at the commit named in
`evals/registry.md`, whether it is created or imported from outside. It takes two tasks. In task A, the quoted
approval of Phase 5 names the path of the evaluation root and the budget ceiling; the candidate is written only in
that root, its specification `evals/skills/<name>.md` is written in the repository, the SHA-256 of the candidate is
recorded in the `Gate` field, and the pending eval is recorded `NOT DONE` in the checkpoint until the user accepts in
writing, quoted, that the Skill stays pending. A run session that the user starts runs the eval (`evals/TEMPLATE.md`),
and the user quotes its result id in the Phase 5 approval of task B. In task B, the candidate is copied, byte for byte,
into `skills/<name>/`, its row in `evals/registry.md` is `passed`, and the routing lists are updated. A change to a
legacy Skill needs no eval, and a rename is a new Skill.

**5. Record.** The record is first made in the `Gate` field of the task checkpoint. The learning cycle of the same
task converts it into a gate file and an index row at its step 4, and no later task converts an earlier one.

- **File:** `${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/learnings/<scope>/gates/<id>.md`. The scope follows
  the rule of an entry, except that a row whose output writes under `skills/` of the ai-engineering repository is
  `global`.
- **Key:** `gate_key` of the check or detector identifier the error concerns, or, when none, of the rule or entry
  slug; for a request or an install, of `skill-<name>`.
- **Id:** `G.<key>.<yyyymmdd>.<nn>`, with `nn` from `01` to `99` for the key and the day, allocated by
  `gate_next_nn`. A key never holds a `.`, so a prefix cannot collide.
- **`R`:** the number of earlier gate rows with the prefix `G.<key>.` plus the entry rows dated on or before the
  record whose `check` column, or, when it is empty or `-`, whose slug, gives the key through `gate_key`. The
  originating entry counts. `R` is a field of the record; no decision reads it. Two keys for one error undercount it.
- **Fields:** scope, date, the error or the need, the cause, the coverage reviewed, the output with its
  justification, `R`, the status, the related entry or criterion, and, for a Skill write, the approval quote and
  its turn.
- **Index row:** the id, the scope, the status, the check column (the detector id, or `-`), the source, the date,
  and the path.

The learning cycle computes the key, the id, `nn`, and `R` with these functions before it writes a gate path:

```sh
# $1 = a candidate text. Prints the key: lowercase, characters outside a-z0-9 become -, runs of - collapse,
# cut at 40, then - trimmed at both ends. Exits 1 and prints nothing when the key is empty.
gate_key() {
  gk_key=$(printf '%s' "$1" | LC_ALL=C tr 'A-Z' 'a-z' | LC_ALL=C sed 's/[^a-z0-9]/-/g; s/--*/-/g' |
    cut -c1-40 | LC_ALL=C sed 's/^-*//; s/-*$//')
  [ -n "$gk_key" ] || return 1
  printf '%s\n' "$gk_key"
}

# $1 = an id, $2 (optional) = index.tsv. Exits 0 when the id is G.<key>.<yyyymmdd>.<nn> with a valid key, an
# eight-digit date, and nn from 01 to 99. With $2, exits 1 when the id is already a row.
gate_id_valid() {
  case "$1" in G.*.????????.??) ;; *) return 1 ;; esac
  gi_rest=${1#G.}; gi_nn=${gi_rest##*.}; gi_rest=${gi_rest%.*}; gi_d=${gi_rest##*.}; gi_key=${gi_rest%.*}
  case "$gi_nn" in 0[1-9]|[1-9][0-9]) ;; *) return 1 ;; esac
  case "$gi_d" in [0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9]) ;; *) return 1 ;; esac
  [ -n "$gi_key" ] && [ "${#gi_key}" -le 40 ] || return 1
  case "$gi_key" in *[!a-z0-9-]*|-*|*-) return 1 ;; esac
  if [ -n "${2:-}" ] && [ -f "$2" ]; then
    awk -F'\t' -v i="$1" '$1 == i { f = 1 } END { exit f ? 0 : 1 }' < "$2" && return 1
  fi
  return 0
}

# $1 = index.tsv, $2 = key, $3 = date YYYYMMDD, $4 = nn (99 for a record not yet numbered). Prints R.
gate_r() {
  [ -f "$1" ] || { echo 0; return 0; }
  awk -F'\t' -v key="$2" -v d="$3" -v n="$4" '
    function norm(s,   t) { t = tolower(s); gsub(/[^a-z0-9]/, "-", t); gsub(/--+/, "-", t)
      t = substr(t, 1, 40); sub(/^-+/, "", t); sub(/-+$/, "", t); return t }
    NR == 1 { next }
    { dd = $6; gsub(/-/, "", dd) }
    index($1, "G." key ".") == 1 {
      split(substr($1, length(key) + 4), p, ".")
      if (p[1] < d || (p[1] == d && p[2] + 0 < n + 0)) c++
      next }
    $1 ~ /^L-[0-9]+-/ && dd <= d {
      s = $1; sub(/^L-[0-9]+-/, "", s)
      if (norm(($4 == "" || $4 == "-") ? s : $4) == key) c++ }
    END { print c + 0 }' "$1"
}

# $1 = index.tsv, $2 = key, $3 = date YYYYMMDD. Prints the next nn: one more than the highest of that key and day, or 01.
gate_next_nn() {
  gn_max=0
  [ -f "$1" ] && gn_max=$(awk -F'\t' -v pre="G.$2.$3." 'index($1, pre) == 1 { v = substr($1, length(pre) + 1) + 0; if (v > m) m = v } END { print m + 0 }' "$1")
  [ "$gn_max" -lt 99 ] || return 1
  printf '%02d\n' $((gn_max + 1))
}
```

**Statuses of a gate row.** Four, each written only by the learning cycle of a task, once at the end of that task,
with the status observed then. This table is the one home of the gate statuses.

| Status | Meaning | Written when |
|---|---|---|
| `gate-proposed` | A proposal not yet decided, or an output whose write is still pending | The task ended before the user decided or before the write |
| `gate-applied` | The write is done; an automatic closure of a detector, workflow, or reference also ends here, with no approval | The task applied it |
| `gate-rejected` | The user rejected it, a later row replaced it, or the eval of a new Skill failed after its cap | The task in which the user rejected it, or in which the output changed, with the reason; the related entry is kept or revised, as this phase says |
| `gate-closed` | The output writes nothing (`USE_EXISTING` or `NO_ACTION`) | The task that recorded it |

**Lifecycle.** Only a learning cycle writes the index and the gate files. It writes the gate file first and the
index row after, in the whole-file index replace; a gate file with no row is ignored, and a row with no file is
reported `NOT VERIFIED`. Phase 1 reports each `gate-proposed` row at the start of every task, and the user names the
row by its id. A task whose approved scope manifest names the Skill path may apply it, with the user's approval in
that task; Phase 5 of `workflows/task-to-code.md` reuses that row, and its cycle replaces the row with
`gate-applied`. If two rows of one key are open, the user chooses one, and the other is closed as `gate-rejected`
with the reason "replaced by <id>"; the same happens when the new output differs from the recorded one. A row that
nobody decides stays open and is reported each time; it has no expiry. A closure that fails the validation of
`workflows/system-audit.md` stays `gate-proposed` and is not reported as applied.

---

## Phase 5 — Maturity Model

Maturity describes the system's demonstrated reliability on a scope. It is
evidence-based and descriptive; it never grants authority and is never
self-declared.

### The ladder

| Level | Name | Demonstrated behavior |
|---|---|---|
| 1 | **Junior** | Needs explicit, detailed instructions. Frequent correction. Low autonomy. Repeats known lessons. |
| 2 | **Semi Senior** | Handles routine work with close review. Occasional correction. Applies most known lessons. |
| 3 | **Senior** | Autonomous on routine work. Reviews significant changes. Rare correction. Applies every applicable lesson. |
| 4 | **Staff** | Autonomous within policy. Surfaces risks and decisions. Consistent, evidence-based validation. Improves the system by capturing, consolidating, and promoting knowledge without weakening guardrails. |

### The execution floor is Staff, always

**Every task is executed to a Staff standard, however simple it is.** The
level above describes how much *direction and review* the work needs, never
how much *quality* it gets.

- **Execution quality is constant.** Professional best practices, typing,
  error handling, security, and appropriate tests are applied to every
  change, from a one-line fix to a new service.
- **Process rigor is proportional.** The depth of planning, the number of
  checkpoints, and the review intensity scale with the task's complexity and
  risk.
- A level below Staff lowers the amount of supervision, never the standard
  of the delivered code.

### Deriving and reporting the level

The level for a scope rises or falls on evidence:

- validation and review pass rates;
- the frequency and severity of corrections, including repeats of a lesson
  the store already records;
- adherence to policies, decision gates, and the commit approval policy;
- the honest reporting of unverified, blocked, or skipped work;
- the number of learnings promoted, and whether the promoted ones held.

Store the current level and its evidence at
`${AI_ENGINEERING_STATE_HOME:-$HOME/.ai-engineering}/maturity/<scope>.md`,
with the date of the assessment. The learning cycle updates it after every
task with the counts it already has: tasks run, findings by class, repetitions,
enforced entries, and superseded entries. The file is created on the first task
that produces a count, never before. Report the level with its evidence in the
task report. Never claim a level the evidence does not support, and never
treat a higher level as permission to skip a check.

---

## Safety

- Provider-neutral; never depend on a single client's path or feature.
- Read-only with respect to target project source trees; the only writes are
  the learning entries, the gate files, and the index in the neutral store, all
  written by the learning cycle.
- Never store secrets, credentials, or personal data.
- Never overwrite or delete unrelated entries or another scope's store.
- The canonical repository is edited only by a gap closure of Phase 4: in its
  working tree, validated, and committed only by the user, manually or with a
  `/commit` the user typed after its approval; a Skill write also waits for the
  approval of the Skill Gate.
- Never weaken safety, quality, or cost guardrails in the name of learning.
- Never present a hypothesis, or an unverified result, as established
  knowledge.
