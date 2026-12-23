# Advanced Quality Workflow

## Purpose

Report three advanced quality measures for the code a change touches in a
target project: function complexity with the CRAP index, duplicated code, and
the strength of the tests through mutation testing. The report informs a
review. It is opt-in, it does not replace the mandatory formatting, linting,
type, and test gates of `workflows/project-validation.md`, and it carries no
threshold of its own.

## When It Applies

- The user asks for it, or
- the task is High or Critical (R3 or R4 in `workflows/task-planning.md`) and
  the validation offers it, and the user answers yes.

A run does not start without that yes. The yes names the wall-clock bound of
each tool run and the output paths the tools are expected to create (see
Safety). `/validate` and the task workflow do not run this workflow on their own
and do not install tools to run it.

The thresholds belong to the project. This workflow cites no threshold number
for CRAP or for any other measure. A threshold applies only when the project
configures one, and then the project's threshold decides `PASS` or `FAIL`.

## Scope

The scope is the set of files changed against the base (`git diff -U0`) and the untracked new files (`git ls-files --others --exclude-standard`), every line of which counts as touched.

- A function is in scope when a hunk of the change set touches a line inside its
  line range, as given by the function map of the coverage report or of the
  complexity tool. Where no tool gives a function range, the mapping is
  `NOT VERIFIED` and the function is listed by name and file.
- There is no whole-project CRAP option. A whole-project run of duplication or
  mutation is a separate request of the user.

## Safety

The measures are read-only toward the source of the project, and the tools still
create files, so the procedure does not claim that the project stays untouched.

1. **Before the run**, record `git status --porcelain --untracked-files=all
   --ignored` and the HEAD. The same two records are taken after each tool run
   and compared file by file.
2. **Expected outputs.** The yes that starts the run names the paths the tools
   are expected to create. They are recorded in the task checkpoint as a
   `run outputs:` line. The documented outputs are the Stryker incremental
   result (written when `incremental` is enabled), the report of its default
   `html` reporter, the html export of mutmut, and the JSON report of jscpd. The
   other output paths are discovered by the comparison and are `NOT VERIFIED`
   beforehand.
3. **Redirect when documented.** Where the installed tool's `--help` shows an
   option for its output directory, point it at a directory created with
   `mktemp -d` and remove that directory at the end.
4. **Removal is a deletion step.** The plan lists the removal of each created
   file with its target path before the run, and the user authorizes it. The
   removal touches files, not paths that existed before the run, and then the
   empty directories the run created. A file the user does not remove is
   reported as residue.
5. **M-137 does not govern this run.** The rule that the status before and
   after matches applies to the real run of a behavior change. This run is an
   analysis whose tools write files, so the comparison lists the created files
   and the report states the residue.
6. **No configuration edits.** mutmut runs with its command line form
   (`mutmut run "<name pattern>"`), and its configuration is not edited. An
   incremental file is written only when the user accepts it.
7. **Non-installing invocation.** A tool runs only when it is already present: a
   local binary, or a wrapper that the project provides, found by a presence
   check. `npx` and a plugin resolution that would download a tool are not used.
   A missing tool makes the measure `SKIPPED` (see Missing Tools).
8. **Time bound.** Each tool run starts its own process group and carries the
   whole-run bound: with `timeout` when it exists, and with a `perl` alarm
   wrapper otherwise. The wrapper ends only the process it starts, so the group
   is ended at the bound. The expiry statuses (124 from `timeout`, 142 from the
   alarm) are read apart from the tool's own codes. Leftover processes are
   recorded, and the run stops only processes it started. When neither `timeout`
   nor `perl` exists, the measure is `SKIPPED` with that reason. The tool's own
   bounds are additional: Stryker `timeoutMS` (5000 by default) bounds the test
   run of one mutant and not the whole run. In the live run of Limits, a `perl`
   wrapper that kills its own group ends with 137, not 142, as it dies with the group:
   for that wrapper, read 137 at the bound as the expiry. A mutation run needs about the mutants times
   the time of the initial test run, divided by the concurrency; estimate it from the
   log of the tool before the bound is named.

## Step 1: Detect the Tools of the Project

Read the manifests, the configuration, and the scripts of the project, and
list for each measure the tool the project already has. A tool the project does
not have is a missing tool (see Missing Tools). Do not edit the configuration of
the project to enable a tool.

## Step 2: The Measures

### Complexity and CRAP

Complexity per function comes from the tool of the project, with its own
definition.

| Stack | Complexity source | Definition and default |
|---|---|---|
| JavaScript, TypeScript | ESLint `complexity` | cyclomatic complexity; option `max`, default 20; reports a function only above `max` |
| JavaScript, TypeScript with Oxlint | rule `complexity` of its `eslint` plugin | live run of 1.98.0; cyclomatic complexity as its message reports it; a configuration file outside the project, passed with `-c`, sets `max` to 0 at `warn`, so every function is reported and the exit status is 0 |
| Python | Ruff rule C901 | McCabe; setting `lint.mccabe.max-complexity`; the default is `NOT VERIFIED` |
| .NET | rule CA1502 | default threshold 25; not enabled by default; configured through a code metrics file |
| Java | JaCoCo method counters | cyclomatic complexity per method, v(G) = B - D + 1, with covered and missed complexity |
| PHP | PHPUnit | reports a CRAP Index; read as reported and not recomputed |

A tool that reports a function only above its threshold gives no value below
it. The value is then `NOT VERIFIED`, unless the installed tool offers a
documented way to lower its threshold for the run. ESLint accepts a lowered
`max` through `--rule`, which is documented; which setting wins over a
configuration rule is `NOT VERIFIED`, and the rule runs at warning severity so
the exit status stays 0. For a lowered Ruff threshold the exit status is `NOT VERIFIED`.

Coverage enters as covered and total counts or as a percent, and the conversion
rounds half up to tenths of a percent. The coverage metric is the one the
coverage tool reports for the function: statements from the Istanbul raw output
inside the function's location, instruction or branch coverage per method from
JaCoCo, and the per-function data of the coverage.py JSON report where the installed version reports it (the
registered page does not state it: read the report itself, and without it CRAP is `NOT VERIFIED`). No page listed in `references/official-documentation.md`
shows that the Vitest reporters report per function, so CRAP is `NOT VERIFIED` there. For a
stack that gives only a first line per method (JaCoCo), CRAP is computed for the
methods of each changed file and each value is marked `scope not mapped`.

The index is the one of Savoia (Part II of "Pardon My French, But This Code Is
C.R.A.P.", 2007), a community methodology and not a framework standard:

```text
CRAP(m) = comp(m)^2 * (1 - cov(m)/100)^3 + comp(m)
```

`comp(m)` is the cyclomatic complexity of the method, one plus the number of
decisions, and `cov(m)` is the percent of coverage from automated tests. At full
coverage the value equals the complexity, and with no coverage it is
`comp^2 + comp`. The author states that the index is meant to help a reader
think, and that it should not be used as a proxy for code quality. A high value
at full coverage suggests a refactoring such as method extraction.

The report prints, beside each value, the complexity tool and its definition and
the coverage metric. CRAP values are not comparable across tools or
definitions. The extraction of complexity and coverage from a tool report is a
procedure of the agent and is not tested by the validation block of this
repository.

The computation uses the `crap_report` block below. It is a procedure the agent
runs from this document: it is not copied into the project, and it adds no file
or dependency to it. It reads one record per line on standard input, with three
fields separated by a tab: the function name, the complexity, and the coverage
percent. It validates the complexity and coverage of every record and prints the name as given, computes with integers, and prints the name
and the value with one decimal, or prints nothing and exits with status 2 on the
first invalid record.

```sh
crap_report() {
  LC_ALL=C awk '
    function crap_validate(c, cov) {
      if (c !~ /^[1-9][0-9]?[0-9]?$/) return 0
      if (cov !~ /^(100(\.0)?|[0-9][0-9]?(\.[0-9])?)$/) return 0
      return 1
    }
    function crap_value(c, cov,    parts, q, d, first) {
      split(cov, parts, ".")
      q = parts[1] * 10 + parts[2]
      d = 1000 - q
      first = int((c * c * d * d * d + 500000) / 1000000)
      return first + 1000 * c
    }
    function crap_format(t,    tenths, whole) {
      tenths = int((t + 50) / 100)
      whole = int(tenths / 10)
      return sprintf("%d.%d", whole, tenths - whole * 10)
    }
    BEGIN { FS = "\t"; valid = 1; n = 0 }
    $0 == "" { next }
    {
      if (NF != 3 || !crap_validate($2, $3)) {
        printf "crap_report: invalid record at line %d\n", NR > "/dev/stderr"
        valid = 0
        exit 2
      }
      out[++n] = $1 "\t" crap_format(crap_value($2, $3))
    }
    END { if (valid) for (i = 1; i <= n; i++) print out[i] }
  '
}
```

The value is computed in thousandths. With `q` the coverage in tenths of a
percent, the first term is floor((c*c*(1000-q)^3 + 500000) / 1000000), and the
value is that term plus 1000*c. The complexity is capped at three digits so the
products stay below 2^53 and the values below 2^31. The printed value has one
decimal by the integer half-up rule, so a value of 4.250 prints as 4.3.

### Duplication

Use the duplicate detector the project already has. The candidates are PMD CPD
(`--minimum-tokens` is required; it exits with 4 for duplication and 5 for a
recoverable error, and its page does not say which wins when both occur, so the report reads the
output and not only the status) and jscpd (only its report name and its JSON
report were read, so its other options are read from the installed `--help`).
The report lists the clone pairs with their file and line ranges and keeps the
pairs that touch a changed file.

### Mutation

Use the mutation tool the project already has, limited to the changed files.

- Stryker JS: `mutate` with the changed files (line ranges are accepted for a
  file but not combined with a glob); `thresholds` default to 80, 60, and a
  `break` of null, so the score does not set the exit status unless the project
  set `break`; below `break` the exit status is 1, read as a result with the
  score; `incremental` is off by default.
- mutmut: the command line form with a name pattern; the page does not define
  the score, and the output files are read from the installed version.
- PIT: `targetClasses` limited to the changed classes; `mutationThreshold` fails
  the build only when the project sets it, and the exit is read as a result.
  Changed-code-only selection is documented only for a commercial integration.
- Stryker.NET: `NOT VERIFIED`, because its run command and changed-files option
  were not read.

Survivors are listed with their file and line as findings of the tests, not as
defects of the change. The score is reported as the tool prints it, with the
tool's operators and the wall-clock bound that shaped it.

### Exit Statuses

| Tool | Status read as a result | Source |
|---|---|---|
| Stryker JS | 1 when the score is below `break` | its configuration page |
| PMD CPD | 4 for duplication, 5 for a recoverable error | its page; which code wins when both occur is `NOT VERIFIED` |
| ESLint with a lowered threshold (Ruff: read from the installed tool) | 0, because the rule runs at warning severity | procedure |
| jscpd | 0 with clones and no threshold | live run of 5.4.4 |
| mutmut, PIT | read from the installed tool | `NOT VERIFIED` |

A status that is neither 0 nor the documented result status of its tool is
`BLOCKED`, with the tail of the output.

## Step 3: The Report

The report block has one entry per measure:

```text
ADVANCED QUALITY
measure: <complexity and CRAP | duplication | mutation>
tool: <name and version, or none>
command: <the command with its time bound>
scope: <changed files, or the user's wider scope>
files created: <paths from the status comparison, or none>
result: <values, clone pairs, or score with survivors>
status: <PASS | FAIL | BASELINE_FAILURE | BLOCKED | NOT_RUN | SKIPPED | SETUP_REQUIRED | NOT VERIFIED>
reason: <required for SKIPPED, BLOCKED, and NOT VERIFIED>
```

The statuses are those of `workflows/project-validation.md`, plus `NOT VERIFIED`.
A result is informational unless the project configures a threshold.

## Missing Tools

A missing tool is proposed as one installation package under
`workflows/dependency-assessment.md`, assembled for the whole set of measures the
user asked for, with the exact name, version, scope, reason, what it brings, and
the alternatives, including doing nothing. Nothing is installed without the
user's evaluation of that package. Until then the measure is `SKIPPED` and says
so.

## Limits

- The thresholds belong to the project, and the CRAP formula is a community
  methodology of Savoia, not a framework standard.
- A mutation score depends on the operators of the tool and on the bound of the
  run.
- The facts about each tool come from the pages listed in the Advanced Quality
  Tools section of `references/official-documentation.md`, read on the date recorded
  there, or from the live run that a row names. Any other fact is `NOT VERIFIED`.
- This workflow was run once on a real project, a React application with Jest 30 and
  Oxlint 1.98, on 2026-12-23, in a copy (`docs/decisions/0016-advanced-quality.md`, "Live run"). The other
  tools and stacks of this document are `NOT VERIFIED` by a run.
