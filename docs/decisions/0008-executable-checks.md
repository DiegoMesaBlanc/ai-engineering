# 0008. Executable checks for this repository

**Status:** accepted; committed in `7b40f56`, with additions in `2c304dc` and `31afe2e`.
**Scope:** the runner and its known limits in `workflows/system-validation-runner.md`;
the verdict rule of `workflows/system-validation.md` §6.0; the nine block fixes, the
§6.3 output prefix, the three review markers, V3.32, the index line, and the
required-file inventory in that file; `commands/system-check.md`; `references/official-documentation.md`; R-214; and one
sentence each in `AGENTS.md`, `README.md`, and `docs/decisions/0002-agent-teams.md`.
**Base:** `1cea1b8` on `main`. It supersedes in part decision 2 of record 0002.

## Context

The checks of `workflows/system-validation.md` are 98 `sh` blocks inside Markdown.
Nothing ran them on its own: an agent copied them out when asked. A run of every
block on a clean clone of the base found nine blocks that failed or tested nothing
(the first-phase baseline named eight of them):

- 6.1 failed on two SolidJS URLs that the Solid 2 documentation moved.
- V2.56 and V2.94 asserted wording that later commits had changed.
- V3.19, V3.21, V3.22, and V3.24 built their negative control from `git show HEAD:`,
  which only works while the fix is uncommitted, so they failed on every committed tree.
- V3.23 printed probe lines that start with `FAIL` under a `PASS`.
- V2.87 called a function defined in another block and printed `NOT DETECTED`
  without `FAIL`, so it passed while testing nothing.

The user asked for deterministic guardrails that block, with a test that proves the
block, and for no second source of truth.

## Decision

- The runner is a POSIX `sh` block, the only `sh` block of
  `workflows/system-validation-runner.md`, extracted to a temporary file and run, as
  the bootstrap block of `workflows/bootstrap.md` is. The repository keeps its
  Markdown-only convention: no script file and no CI configuration (D4, D6).
- The runner runs every block of a workflow in file order, each in its own `sh`
  process in the foreground, from the repository root, with stdout and stderr in a
  file. It applies the §6.0 verdict rule (seven ordered items), checks the declared
  limits of the same file, and compares the repository state before and after the
  run.
- A limit applies only to a `NOT VERIFIED` line of a block that exits 0, for its
  operating system and its online or offline mode. A limit that matches nothing is a
  stale limit and fails the run.
- `/system-check` runs the runner offline with one command, and its exit status
  decides the executable checks. Nothing runs it automatically (D6): the gain is a
  deterministic verdict for the whole suite in one command, not an automatic block.
- The nine blocks are fixed; every negative control now mutates a copy of the
  current text and asserts that the mutation applied.

## Rejected options

| Option | Reason |
|---|---|
| CI only, runner inline in YAML | No local use, and a guard tested only inside CI (M-113) |
| One file per check | About 190 blocks moved at once, and 24 extraction helpers rewritten |
| The runner as a shell script in a separate checks folder | Breaks the Markdown-only convention of the repository (D4) |
| A CI workflow in the GitHub workflows folder | The project does not use that folder (D6); the file was written and removed in this change |
| A weekly online link check in CI | No CI (D6); third-party sites would also turn a gate red for reasons outside the repository |
| Per-block timeouts and process groups in the runner | Four design reviews found every blocking defect in that machinery (D2); a hanging block runs until it is interrupted, as before |
| Blocks in the background | A background job of a script ignores SIGINT, which breaks V3.31's signal cases (D3) |
| Git hooks | Bypassable and per clone; client hooks are roadmap item F6 |

## Decision quotes

Claude Code session `b824850e-81d4-4c95-b8f3-8dcfb59aae89`, 2026-12-02. Each quote is
verbatim from the user message of the turn named in its line.

```
D0 (turn after the phase plan of the roadmap and the question on starting phase 1, F2 design):
   "Sí"
D1 (turn after the question on option A after design review 3, unprefixed findings):
   "Opción A"
D2 (turn after the question on option A after design review 4, no per-block timeouts):
   "Opciuón A"
D3 (turn after the question on option B after design review 6, foreground blocks):
   "Opción B"
D5 (turn after the phase 1 report and the question on starting phase 2):
   "Sí, apruebo la fase 2"
D4 (turn after the explanation of the checks folder and the question on option A, the runner as a Markdown block):
   "Opción A. Pero es muy necesario implementar eso?. Yo no lo veo tan necesario, pero es decisión tuya"
D6 (turn after the report that stage 3 wrote the CI workflow and the final gate was running):
   "Tampoco estamos utilizando ".github" dentro de este proyecto"
```

D4 left the decision to implement the runner to the agent; it is kept because the
nine broken blocks were found only when every block was run. D6 removed the CI
workflow, so nothing runs the runner automatically.

Design patterns: 0 selected. Forces inspected: the verdict rule (one consumer, the
runner), limit matching (one consumer), the repository snapshot (one consumer), and
block extraction (the Run section and V3.32 each extract the runner with the same
one-line `awk`, which is a command, not a shared unit). No force has two consumers
that a pattern would serve.

## Responsibilities

The runner is the `sh` block of `workflows/system-validation-runner.md`; lines below
are lines of that file.

| Responsibility | Function | Region |
|---|---|---|
| Read the arguments | `parse_args` | `workflows/system-validation-runner.md:67` |
| Name a missing tool, before any path is read | `require_tools` | `:100` |
| Reject a file that is not a regular file inside the repository root, before any side effect | `validate_paths`, `physical_path`, `inside_root` | `:82`, `:54`, `:59` |
| Detect the operating system and the mode | `detect_platform` | `:144` |
| Record the repository state | `repository_state` | `:110` |
| Compare the state after the run with the state before it | `compare_state` | `:246` |
| Split the workflow into blocks | `split_blocks` | `:133` |
| Reject a malformed limit entry | `malformed_limits` | `:151` |
| Select and match the limits of this OS and mode | `active_limits`, `limited` | `:163`, `:175` |
| Name a declared result that a block did not print | `missing_result` | `:185` |
| Decide the verdict of one block | `verdict` | `:192` |
| Run the blocks, report a workflow with no block, and print each verdict | `run_blocks` | `:214` |
| Report stale limits | `stale_limits` | `:238` |
| Compose the run: order of the steps, traps, run directory, environment, exit status | `main` | `:255` |

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | Each function of the Responsibilities table has one reason to change | `verdict` at `workflows/system-validation-runner.md:192` holds the §6.0 order; `run_blocks` at `:214` runs and prints; `compare_state` at `:246` compares the snapshots; `main` at `:255` orders the steps, installs the traps, creates the run directory, exports `TMPDIR` and `AIE_OFFLINE`, and returns the exit status (SRP-001 reads JavaScript and TypeScript only, so this row was checked by reading the code) |
| OCP | NOT APPLICABLE | No extension point | One script with fixed rules; a new rule is an edit of §6.0 and of `verdict` together |
| LSP | NOT APPLICABLE | Nothing is substitutable | The functions have different inputs and results |
| ISP | NOT APPLICABLE | No interface | Shell functions with positional arguments |
| DIP | NOT APPLICABLE | No module import | `main` at `:255` is the composition root: it calls the functions above in order and owns the traps and the run directory |

## Limits

- Nothing runs the suite automatically, and nothing blocks a commit or a push: the
  runner must be run, by `/system-check` or by hand, before a commit that changes a
  workflow or a reference.
- Linux and its GNU tools are `NOT VERIFIED`; the blocks ran under macOS `sh` (bash
  3.2) and `dash`.
- A hanging block runs until it is interrupted; the runner has no timeout (D2).
- A TERM sent to the runner alone is handled after the current block ends, and a
  SIGKILL leaves the run directory behind. Ctrl-C reaches the whole process group.
- An interruption does not kill a child process that a block started.
- The snapshot does not see writes under `$HOME`.
- The missing-command rule cannot see a command whose stderr the block discards.
- A future check that prints a finding without `FAIL` would pass; §6.0 states the
  obligation; V3.32 guards §6.3, and V2.87 guards its own prefix (D1 accepted this risk).
- `REVIEW` blocks never fail the run; a human reads them.
- Dead external links are found only by the online 6.1 check.
- Windows Git Bash is `NOT VERIFIED` (roadmap F6).
- The runner must start with SIGINT at its default action (a foreground shell
  does this). Started as a background job of a script, it and its blocks ignore
  SIGINT, and V3.31's interruption cases fail; the Run section says so.
- A block is named by the nearest heading; the blocks of V3.26 to V3.32 have no
  heading of their own, so they carry the V3.25 heading in the runner's output.

## Deviations

This record cites `workflows/system-validation.md`, `workflows/system-validation-runner.md`,
and `AGENTS.md`. None of them is a JSON contract, so no contract field is compared.
The deviations from proposal v8.1 (in the task checkpoint; D5, "Sí, apruebo la fase 2", started its implementation) are:

1. The runner and its limits are a Markdown block, not a shell script and a text
   file in a separate checks folder (D4). The runner reads the limits from the same file:
   only lines that begin with `limit`.
2. The snapshot does not pass `-uall` to `git status`: `git ls-files --others`
   without `--exclude-standard` already lists, and checksums, every file inside
   untracked and ignored directories, so `-uall` added nothing that a test could
   observe. For the same reason the `git status` line has no mutant of its own:
   every change it shows is also seen by `git diff`, `git diff --cached`, or the
   content list, each of which has one. The HEAD and branch lines are kept as a
   readable summary but have no isolated test either: `git worktree list
   --porcelain` prints the same `HEAD` and `branch` values, so the `head-lines`
   mutant removes them together with the refs and reflog lines.
3. The run directory is created with a template (`${TMPDIR:-/tmp}/run-blocks.XXXXXX`):
   without one, macOS `mktemp -d` ignores `TMPDIR`. A V3.32 mutant found it.
4. V3.32 has 38 mutants and asserts that number: the `-uall` mutant was dropped
   with deviation 2; an `offline-inherited` mutant was added when the final gate
   found that a nested online run inherited `AIE_OFFLINE=1`; the external audit
   added five (a malformed limit, a workflow with no block, and the config, refs,
   and HEAD lines of the snapshot); an `entry-word` mutant was added when the
   next full run found that the malformed-limit check read `limited() {` in this
   file as an entry; the second audit added three (the reflog line, the hooks
   and info files of the git directory, and a tab after `limit`); and the third
   audit added two (hook links and modes, and worktrees); and two more cover the
   `git diff` and `git diff --cached` lines on their own.
5. The stage 2 gate was stopped when the runner moved (deviation 1) and was replaced
   by one final gate over stages 2 and 3.
6. Record 0002 keeps its history; its status line names this record.
7. No CI workflow and no ShellCheck run (D6): the proposal's CI workflow file was
   written and then removed.

## Evidence

- Stage 1 gate (clean clone with the diff applied, every block run alone, offline):
  every block exits 0 with no missing command. The non-`PASS` lines left are the 6.1
  offline line and V3.31's three declared lines. The 6.1 URL check online found no
  404. Each edited control fails when its check is broken.
- V3.32 under `sh`, `dash`, `bash`, and `zsh --emulate sh`: `PASS`, 38 of 38 mutants
  detected, no run directory and no process left.
- Final gate, 2026-12-03, on a clean clone of `1cea1b8` with this change applied, the
  runner extracted by its Run section, offline, with this file's limits: 98 blocks,
  93 `PASS`, 2 `LIMIT`, 3 `REVIEW`, exit 0, repository unchanged, under macOS `sh`
  (2026-12-03 14:45:07Z to 15:01:29Z) and again with `sh` resolved to `dash`
  (15:01:29Z to 15:16:04Z), after the fixes of the external audit runs. The first run of that gate found the inherited `AIE_OFFLINE` defect
  (deviation 4) and 24 blocks that used the bash-only `<<<`; those lines, 36 by
  `git show 1cea1b8:workflows/system-validation.md | grep -c '<<<'`, now pipe
  `printf '%s\n'` into `grep`, with the same exit status.
- The design review ran eight times in fresh contexts; reviews 1 to 7 were
  `BLOCKED` and review 8 was `PASS`. Every finding and its disposition is in the task
  checkpoint, outside the repository.

## Addition, 2026-12-23: a declared result must be printed

V2.95 loaded a detector block that is a script with an `exit 0`, so it ended before its fixtures, printed no verdict, and the
runner counted it as `PASS`. An external audit found it; the state predates the change it audited.

- V2.95 loads only the functions and constants of the detector blocks, and fails when the sweep misses one of its detectors.
- Item 5 of the §6.0 rule: a block that declares `echo "<ID> PASS` and prints no line that begins with it is a `FAIL`, and it is
  never `LIMIT`. The runner applies it in `missing_result`.
- The 38 regression blocks (V2.22 to V2.85) that ended with `exit "$failures"` and declared nothing now print their `PASS` line there.
- V3.32 holds two cases and three mutants for the rule (41 mutants at that date), and fails when a block that ends so declares no result.
- Limit: 14 of the 110 blocks declare no `PASS` line and are still read by their output and exit status: the eight of §6.1 to §6.8,
  V2.27, V2.87, and the checks named Reachability, Single-source, Trigger, and Store structure.

The user approved it in the turn after "¿Apruebas que, después de tu commit, arregle la prueba V2.95 en
`workflows/system-validation.md` y haga que el ejecutor de pruebas marque como fallo cualquier prueba que termine sin resultado?":
"Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada".

Design patterns: 0 selected; the force, one more item of the same rule, is covered by the existing `verdict` function. SOLID: SRP
applies (`missing_result` only reads the declared result); OCP, LSP, ISP, and DIP do not apply to one shell script.

## Addition, 2026-12-23: the repository snapshot has no date

V3.32 failed once in a Linux container (Debian 12, x86_64, emulated) with "the repository changed" and no difference below it. The
snapshot held `ls -ld` of the hooks, and `ls` writes the date in another form when the clock is behind the file. Two consecutive
readings of an unchanged repository differed in 10 comparisons, over 214 repositories of a 45-second loop run twice. That machine
later ran out of disk, so its V3.29 run was repeated with a smaller copy.

- The snapshot holds the mode, the path, the link target, and the checksum of each file, and no date.
- The checksum and the text that the runner compares come from one reading, not from two.
- V3.32 holds one case (a hook whose date alone changes is not a change) and one mutant for it (42 mutants).
- Linux, 2026-12-23, Debian 12 (x86_64, emulated), a user that is not root, no network: V2.66, V2.95, V3.01, V3.28, V3.29, and V3.32 pass. The other
  blocks were not run there, and Windows was not tested.
