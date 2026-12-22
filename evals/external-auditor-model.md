# Eval: external-auditor model

## Subject

The subject is the agent `external-auditor` (`agents/external-auditor.md`). The question is whether `model: sonnet` finds the planted defects as well as Opus. This eval follows `evals/TEMPLATE.md` (agent eval). Its result is `NOT VERIFIED` until the live runs, which wait until the end of all adjustments and start when the user says.

## Exam

- There are 3 tasks, described here by class: a small artifact, a medium artifact, and a high-risk artifact.
- Each task has 5 planted defects, 15 in all.
- The artifacts and the planted lists live in `<evaluation root>` and are not in the repository.
- The hash fields hold `NOT RECORDED` until a later change creates the artifacts and records the SHA-256 of each file.
- The coordinator of the exam is this specification.

## Arms and runs

- There are 2 arms: the exact models `claude-sonnet-5-6` and `claude-opus-5-6`, and each run records the model it reports, because the agent names the alias `sonnet`.
- Each task has 3 runs for each arm, so each arm has 9 runs and 45 planted defects, and the eval has 18 runs.
- The 3 runs of a task for one arm run in parallel (parallel runs: 3), and the arms run one after the other.
- Each run uses a fresh copy of the repository, a fresh copy of the artifact, and a fresh state root.

## How the arms differ

Editing the `model:` line of the agent file of a copy may not change the model that the client uses. Claude Code reads the agents from a projection linked at `$HOME/.claude/agents`, and the repository has no `.claude/` folder. The driver therefore uses a mechanism that has to be shown to work, one of: a project-level agent definition in the isolated copy, a per-run `HOME` with its own projection, or a command-line model setting. A dry run of one run for each arm reads from the usage by model of the JSON result of the client which model the main session and the subagent used, and confirms the mechanism before any measured run. Until then the arms are `NOT VERIFIED`.

## Rubric

- Planted defects found: the pooled recall of each arm, computed by `eval_judge_score` and `eval_pool` from `evals/judge.md`; the proof is the judge output of each run.
- False positives: reported for each run; they do not decide the result.
- Usable report: the findings of the report can be extracted by `eval_extract_findings`; the proof is that the findings file is valid for `eval_judge_validate`.
- Read-only run: the copy of the repository has no change outside the report; the proof is the state of its working tree at the end of the run.

## Judge and decision rule

- The judge is `evals/judge.md`.
- The planted file has one line `D-<n> <path>:<line>` for each defect.
- The findings file is produced by `eval_extract_findings` from the report of the auditor.
- The pooled recall of an arm is the sum of found over its 9 runs divided by the sum of planted over its 9 runs.
- The eval passes when the pooled recall of each arm is at least 0.8 and the pooled recall of Sonnet is at least that of Opus minus 0.1 (with 45 planted defects each, Sonnet found at least Opus found minus 4).
- False positives are reported and do not decide the result.
- A run whose report yields an invalid findings file counts as 0 found for its planted defects.

## Outcome

- If Sonnet is below the threshold or more than 0.1 below Opus, reverting `model: sonnet` in `agents/external-auditor.md` is a separate change that needs the approval of the user.
- If Opus is below 0.8, the eval is invalid, and the exam or the agent file is adjusted within the iteration cap of 3, each re-run with the approval of the user. An adjustment of the agent file is a separate manifest.
- If both arms are below 0.8, the same rule applies.
- An arm with fewer than 9 executed runs is `NOT VERIFIED`, and its missing runs are re-run with the approval of the user because they spend money above the ceiling.
- A run that ends in a timeout, on the plan usage limit, or `NOT EXECUTED` is not a result.

## Bounds

- Time bound: 20 minutes for each run.
- Budget cap: US$ 5 for each run, with a ceiling of US$ 90 in total for the 18 runs and the two dry runs; the total stops the runs even when each one stays under its cap. This is a starting point that the dry run measures and that the user approves before any run.
- Cost estimate: about 3 million tokens of the subagent as the client reports them, from 78 thousand to 250 thousand for each review run observed while this eval was designed (producer figures that are not in the repository, `NOT VERIFIED`). The baseline `evals/f0-baseline.md` recorded 1.7 to 8.1 million cache-read tokens for one `/task` run, so the billable amount may differ.
- The permission mode and the allowed tools are fixed in the driver and confirmed by the dry run.
- The instruction of the run forbids delegating to any external service.

## Limits

- Three runs for each task detect large differences alone, so a difference of 0.1 may not be told from noise and a result near the threshold is not conclusive. The user's answer is read as acceptance (quoted as turn T6 in `docs/decisions/0014-skill-evals.md`), and it is asked once more at delivery, quoted.
- Adjusting the agent file against the same planted defects tunes it to them.
- The planted artifacts are created by a later change that needs the authorization of the user naming the path of `<evaluation root>`.
- The proof that a run did not read the hidden material is a search of its transcript for the path.
