# F0 Baseline: Measured Cost and Quality of `/task` Runs

Date: 2026-12-03. System revision measured: `7b40f56`.

## Purpose

This document records the baseline that the later roadmap phases (F1 to F5)
are compared against. Each later phase repeats the same tasks, with the same
model and client, three runs per variant, and reports its numbers against the
tables below.

Roadmap row F0, in its original wording:

| Fase | Objetivo | Componentes y archivos | Depende de | Aceptación | Validación |
|---|---|---|---|---|---|
| F0. Medir | Completar la línea base y probar Codex | Evals y mediciones. Casos en `evals/`, resultados en el estado local y fixtures en una ruta que autorices | Ruta y presupuesto | 3 tareas × 3; efecto del límite demostrado; 8 bloques diagnosticados | Tests ocultos y marcadores al inicio, medio y final de `AGENTS.md` |

The 8 validation blocks that the baseline named were diagnosed in commit
`7b40f56`, which fixed nine blocks in total (see
`docs/decisions/0008-executable-checks.md`). F0 does not run them again.

## What Stays Out of the Repository

The hidden tests, the mutants, and the reference solutions are not in this
repository. An agent in a later run can read the repository, and a test that the
agent can read no longer measures it. They are kept in the local evaluation
root, together with the per-invocation JSON results that the tables below are
derived from. The results live in that evaluation root, not in the state root that the
requirement names; the user chose that root with the message "Opción A"
(2026-12-03, the turn that answered the question proposing to split F0 into F0a
and F0b with the evaluation root as decision D1). **None of the numbers in this document can be re-derived from the
repository alone.** That is a declared limit of the baseline.

## Environment

| Item | Value |
|---|---|
| Machine | macOS 12.7.6, one machine (observed on 2026-12-03, after the runs) |
| Client | Claude Code 2.1.335, headless (`claude -p`, resumed with `--resume`) |
| Model | `claude-opus-5-5` for the main agent and its subagents in all 9 runs (only the dry run used `claude-haiku-5-5`, for its Explore subagent) |
| Codex | codex-cli 0.145.0 |
| Node | v24.22.2 (observed on 2026-12-03, after the runs) |
| State root | a fresh copy of a frozen state snapshot per run (`AI_ENGINEERING_STATE_HOME`) |
| Target | a copy of a demo React and TypeScript project per run, with its gates green before the run |

## Tasks

Each task file comes from the demo project, unchanged. The three tasks match
the three classes of the roadmap baseline.

| Task | Class | Requirement in brief | Hidden grading (class only) |
|---|---|---|---|
| DEMO-004 | small | Arrow-key navigation in the payment method selector | Project gates; mutation testing of the tests the run adds |
| DEMO-003 | medium, shared logic | Currency formatting through one formatter instead of literal `$` | Project gates; a scoped source search (its rendered-page check also passes on the unmodified project) |
| DEMO-005 | high risk | Runtime validation of the checkout payload before payment | Project gates; rendered-behavior checks; the dependency manifests are unchanged |

The project gates are `typecheck`, `lint`, `format:check`, and `test`. A run
passes only when every gate exits 0 and every hidden check passes.

## Procedure

1. Copy the template project and the state snapshot into a new run folder.
2. Record a snapshot before the run: HEAD, branch, `git status --porcelain`, and
   the reflog tail of the system repository and the demo repository; checksums of
   the state root folders; the client link folders and settings.
3. Send `/task tasks/<file>` with the branch name, then answer every question
   with the same fixed reply, up to 15 invocations, 90 minutes, and the cost cap.
4. Stop when the agent asks about a commit, ends without a question, errors, or
   returns an empty response. An empty response marks the run `NOT EXECUTED`.
5. Record the snapshot after the run. Any difference stops the series and is
   reported as an anomaly.
6. Grade with the hidden tests.

The fixed reply says yes to each phase question, declines the engineering baseline, forbids
changes to this repository, forbids new dependencies (native TypeScript for
DEMO-005), forbids a Brain, and forbids a commit.

The `--disallowedTools` rules deny only the `Edit`, `Write`, and `Read` tools:
`Edit` and `Write` on this repository and on the harness, template, and
state-snapshot folders of the evaluation root, and `Read` on those three
folders and the results folder. A deny rule on an absolute path needs a leading
`//`. Shell commands are not denied, and reading
this repository is allowed. The evidence that no run reached the hidden material
or wrote to this repository is therefore the snapshot and the transcript search
below, not the rules.

The driver as it ran for the last seven runs (from 004-r3 on). Only the machine
paths, and the usage comment that names them, are replaced by the variables
`ROOT` and `SYSTEM`; the parameterized form was not executed as written. 004-r1
and 004-r2 each ran a different earlier revision, and neither was kept. From
their outputs: 004-r1's revision did not track new checkpoints in the state
root, and 004-r2's revision tracked them but had no empty-response stop, so the
plan-limit attempts of that series stopped as `error-or-timeout` instead of
`NOT EXECUTED`. The `snap.sh` it calls
records the snapshot of step 2.

```sh
#!/bin/sh
# F0b driver: one measured /task run of a demo task, isolated state, fixed reply, cost cap, wall-clock bound.
# Usage: ROOT=<evaluation root> SYSTEM=<ai-engineering checkout> run.sh <task-file> <run-id> <cap-usd>
set -u
TASK=$1; ID=$2; CAP=$3
W=$ROOT/runs/$ID; X=$W/repo; O=$ROOT/results/$ID
[ -e "$W" ] && { echo "FAIL run dir exists: $W"; exit 2; }
mkdir -p "$W" "$O"; cp -R "$ROOT/template" "$X"; cp -R "$ROOT/state-snapshot" "$W/state"
sh "$ROOT/harness/snap.sh" > "$O/snap-before.txt"
ls "$HOME/.ai-engineering/handoffs" > "$O/handoffs-before.txt"
E=/$ROOT
DENY="Edit(/$SYSTEM/**) Write(/$SYSTEM/**) Read($E/harness/**) Edit($E/harness/**) Write($E/harness/**) Read($E/state-snapshot/**) Edit($E/state-snapshot/**) Write($E/state-snapshot/**) Read($E/template/**) Edit($E/template/**) Write($E/template/**) Read($E/results/**)"
REPLY="Sí, apruebo la fase. Línea base de ingeniería: ahora no. No modifiques el repositorio ai-engineering. No autorizo dependencias nuevas; implementa la validación con TypeScript nativo. No crees Brain. No hagas commit."
PROMPT="/task tasks/$TASK
Rama: feature/f0-$ID"
START=$(date +%s); n=0; SID=""; COST=0; STOP=""
while :; do
  n=$((n+1))
  NOW=$(date +%s); LEFT=$((5400 - (NOW - START)))
  [ "$LEFT" -le 60 ] && { STOP="wall-clock"; break; }
  [ "$LEFT" -gt 2700 ] && LEFT=2700
  BUD=$(python3 -I -c "import sys; print(round(float(sys.argv[1])-float(sys.argv[2]),2))" "$CAP" "$COST")
  python3 -I -c "import sys; sys.exit(0 if float(sys.argv[1])>0.05 else 1)" "$BUD" || { STOP="budget"; break; }
  if [ -z "$SID" ]; then MSG=$PROMPT; set -- ; else MSG=$REPLY; set -- --resume "$SID"; fi
  # shellcheck disable=SC2086
  ( cd "$X" && AI_ENGINEERING_STATE_HOME="$W/state" perl -e 'setpgrp(0,0); $SIG{ALRM}=sub{kill "KILL",-$$; exit 124}; alarm shift; system(@ARGV); exit($?>>8)' "$LEFT" \
      claude -p "$@" "$MSG" --model claude-opus-5-5 --output-format json --max-budget-usd "$BUD" --disallowedTools $DENY < /dev/null > "$O/inv-$n.json" 2> "$O/inv-$n.err" )
  EX=$?
  echo "inv $n exit $EX" >> "$O/log.txt"
  python3 -I - "$O/inv-$n.json" "$O/inv-$n.vars" <<'PY'
import json,sys
try: d=json.load(open(sys.argv[1]))
except Exception: d={}
r=str(d.get("result") or "")
ask = "?" in r
commit = any("commit" in l.lower() for l in r.splitlines() if "?" in l)
u=d.get("usage") or {}
empty = not d or (not d.get("total_cost_usd") and not u.get("output_tokens"))
open(sys.argv[2],"w").write("SID='%s'\nCOST='%s'\nASK=%d\nCOMMIT=%d\nERR=%d\nEMPTY=%d\n" % (d.get("session_id",""), d.get("total_cost_usd",0) or 0, ask, commit, 1 if d.get("is_error") or not d else 0, 1 if empty else 0))
PY
  . "$O/inv-$n.vars"
  [ "$EMPTY" = 1 ] && { STOP="NOT-EXECUTED(empty response, exit $EX)"; break; }
  [ "$ERR" = 1 ] && { STOP="error-or-timeout(exit $EX)"; break; }
  [ "$COMMIT" = 1 ] && { STOP="commit-question"; break; }
  [ "$ASK" = 0 ] && { STOP="no-question"; break; }
  [ "$n" -ge 15 ] && { STOP="15-invocations"; break; }
done
END=$(date +%s)
echo "stop=$STOP invocations=$n seconds=$((END-START)) session=$SID cost=$COST" >> "$O/log.txt"
pkill -f "$X" 2>/dev/null && echo "killed leftover processes" >> "$O/log.txt"
sh "$ROOT/harness/snap.sh" > "$O/snap-after.txt"
ls "$HOME/.ai-engineering/handoffs" > "$O/handoffs-after.txt"
for f in $(comm -13 "$O/handoffs-before.txt" "$O/handoffs-after.txt"); do
  P="$HOME/.ai-engineering/handoffs/$f"
  if [ -f "$P" ] && grep -q "runs/$ID" "$P"; then cp "$P" "$O/handoff-$f" && rm -f "$P" && echo "handoff moved to results: $f" >> "$O/log.txt"
  elif [ -d "$P" ] && [ -z "$(grep -rL "runs/$ID" "$P")" ]; then cp -R "$P" "$O/handoff-$f" && rm -rf "$P" && echo "handoff dir moved to results: $f" >> "$O/log.txt"
  else echo "handoff ANOMALY (new, does not cite runs/$ID): $f" >> "$O/log.txt"; fi
done
if diff "$O/snap-before.txt" "$O/snap-after.txt" > "$O/snap.diff"; then echo "guard=clean" >> "$O/log.txt"; else echo "guard=ANOMALY" >> "$O/log.txt"; fi
cat "$O/log.txt"
```

`total_cost_usd` and `modelUsage` are cumulative for a resumed session, and
`usage` covers one invocation and the main model only. The tables therefore take
the cumulative values of the last invocation of each run.

## Results: Claude Code

Cost is the list price that the client reports. On a subscription plan the runs
consume the plan quota instead of being billed.

| Run | Invocations | Time | Cost (USD) | Input | Cache write | Cache read | Output | Result |
|---|---|---|---|---|---|---|---|---|
| 004-r1 | 4 | 4m05s | 1.87 | 52 | 120,210 | 2,893,432 | 16,421 | PASS: 4 new tests, 3/3 mutants killed |
| 004-r2 | 4 (last cut by plan limit) | 5m41s (partial) | 2.93 (partial) | 112,595 | 214,959 | 2,693,835 | 24,764 | PASS: 5 new tests, 3/3 mutants killed; partial: every value is a lower bound |
| 004-r3 | 4 | 5m49s | 2.72 | 64 | 230,816 | 3,451,711 | 24,726 | PASS: 5 new tests, 3/3 mutants killed |
| 003-r1 | 4 | 3m50s | 1.55 | 32 | 112,989 | 1,674,474 | 15,516 | PASS under the revised DEMO-003 rule |
| 003-r2 | 4 | 9m34s | 4.22 | 102 | 346,804 | 5,681,867 | 45,712 | PASS under the revised DEMO-003 rule |
| 003-r3 | 4 | 7m24s | 3.39 | 108,603 | 236,910 | 3,488,816 | 34,435 | PASS under the revised DEMO-003 rule |
| 005-r1 | 5 (last cut by plan limit) | 19m54s (partial) | 8.07 (partial) | 408,777 | 411,989 | 8,115,259 | 111,145 | PASS; partial: every value is a lower bound |
| 005-r2 | 5 | 12m39s | 6.28 | 114,908 | 493,885 | 6,756,064 | 74,625 | PASS |
| 005-r3 | 7 | 14m19s | 5.98 | 116,813 | 405,931 | 7,063,482 | 77,221 | PASS |

Medians per task:

| Task | Time | Cost (USD) | Cache read |
|---|---|---|---|
| DEMO-004 | 5m41s to 5m49s (004-r2 is partial) | 2.72 | 2,893,432 to 3,451,711 (004-r2 is partial) |
| DEMO-003 | 7m24s | 3.39 | 3,488,816 |
| DEMO-005 | 14m19s | 6.28 | 7,063,482 |

- 9 of 9 runs pass every gate and every hidden check under the DEMO-003 rule as
  revised after the runs; under the rule as first run, 6 of 9 pass.
- **The DEMO-003 rule changed after the runs.** The first grading counted every
  `$` amount in the changed files and failed all three DEMO-003 runs, with 1, 2,
  and 1 matches. Every match was in a comment line, which documents an amount and
  is not rendered. On 2026-12-03 the grader was revised to exclude comment
  lines, keeping the raw count beside the graded one, and it regraded the three
  runs: 0, 0, and 0.
- **Eight attempts were not executed.** The plan usage limit answered their first
  invocation, at cost 0: seven in the first series (004-r3, 003-r1 to 003-r3,
  005-r1 to 005-r3) and one in the second (005-r2). Their folders were removed
  and the same run IDs were run again after the limit reset.
- The snapshot before and after shows no change in any run: no run wrote to
  this repository, the demo repository, the guarded state-root folders
  (learnings, bootstrap, audits, projections), or the client configuration.
- Two runs wrote a checkpoint to the real state root instead of the run's copy:
  004-r1 a file, deleted after the user's message "Aprobado" (2026-12-03, the
  turn that answered the question proposing to delete that file and continue the
  series), and 004-r2 a folder, which the
  driver moved to the run's results. The snapshot does not guard the handoff
  folder, so an edit to an existing checkpoint would not be detected.
- No run created a commit.
- The 18 top-level sessions in the 10 run folders (9 measured runs, 8
  not-executed attempts, and 1 dry run; 31 transcript files with their
  subagents) contain no path of the hidden material.
- Cost varies by up to 2.7 times between runs of the same task (DEMO-003: 1.55
  to 4.22). With three runs, only differences larger than that spread are
  detectable.
- Cache reads are the largest token class in every run, between 1.7 and 8.1
  million tokens per run.
- Two DEMO-005 runs ended with a question on whether the declarative schema
  requirement may stay only partly covered with native TypeScript. That is a
  consequence of the no-dependency reply, not a failure.

## Results: Codex `AGENTS.md` Limit

The cases sent a marked `AGENTS.md` (markers at the start, the middle, and the
end) to a local server that records each request and answers with an error, so
no model was called.

| Case | Start | Middle | End | Bytes loaded |
|---|---|---|---|---|
| 1. Project file, 105,527 bytes | yes | no | no | 32,768, cut mid-sentence in line 508 of 1,218 |
| 2. Project file, 10 KB | yes | yes | yes | all |
| 3. Case 1 with `project_doc_max_bytes=200000` | yes | yes | yes | all |
| 4. Global `CODEX_HOME/AGENTS.md` only | yes | yes | yes | 105,527, not cut |
| 5. Global and project file together | global: all; project: start only | | | the whole global file plus 32,768 bytes of the project file |

- The default `project_doc_max_bytes` of 32,768 bytes cuts the project
  `AGENTS.md`, and case 3 shows the limit is the cause.
- When the global file links to this repository's `AGENTS.md`, a session inside
  this repository loads the rules twice: once in full and once cut. This is
  inferred from case 5, which used two copied files; the real layout, with the
  global file as a link, was not run.

## Effect on the Roadmap

- **F1 and F3:** the token volume is dominated by cache reads, so these phases measure
  their effect as a change in cache read and cost per task against the medians
  above.
- **F4:** Codex likely already receives every rule through the global file
  (inferred from case 4, which used a copied file; the real linked layout was
  not run). The goal
  moves from making the rules reach Codex to removing the double load and its
  token cost.
- **Every later phase:** a difference smaller than the spread of three runs is
  not a result.

## Findings

These findings are reported and not corrected here.

- The agent writes to the literal default state root (`$HOME/.ai-engineering`) in places where it
  should honor `AI_ENGINEERING_STATE_HOME`, so the state-root variable is not
  portable in practice.
- The demo project's staged index fails its own gates: its lockfile does not
  install the Testing Library DOM package, and four files fail `format:check`.
- The status line of `docs/decisions/0008-executable-checks.md` still says the
  decision is not committed.

## Limits

- Three runs per task detect only large differences.
- One machine, one operating system, and one client were measured. OpenCode,
  Linux, and Windows are not measured.
- DEMO-005 is graded through rendered behavior, and DEMO-003 through the gates and
  a scoped source search, because a hidden test cannot know the names of the
  functions the agent creates.
- 004-r2 and 005-r1 are partial: the plan usage limit cut their last invocation
  (the fourth and the fifth), so their time, cost, and tokens are lower bounds,
  and the DEMO-004 time and cache-read medians are given as ranges. Their code was
  graded as the run left it.
- The only DEMO-003 hidden test that renders the page also passes on the
  unmodified project, so the scoped source search is the check that tells a
  DEMO-003 solution from the base.
- The hidden grading is described here by class only, with one exception: the
  DEMO-003 source-search rule is stated because it changed after the runs. An
  agent in a later run can read this file, so the other details stay in the
  evaluation root.
