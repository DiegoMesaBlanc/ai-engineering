# Eval Template

## Purpose

An eval measures an agent or a Skill against an exam with a judge. No number of an eval can be re-derived from the repository, because the hidden material and the results live outside it.

## Shapes

- **Agent eval**: the exam is a set of artifacts with planted defects that the agent must report; the judge is `evals/judge.md`; the example is `evals/external-auditor-model.md`.
- **Skill eval**: a skeleton in this change. Its extra fields are how the candidate is exposed to the run, the comparison (a run with the Skill and a run without it), the judge and the rubric, and the pass criterion. The first real Skill eval completes them, and its manifest then includes this template. Until then the Skill shape is `NOT VERIFIED` and has no worked example.

## Fields

Each field is required in every eval.

- **coordinator**: who sets the exam.
- **exam**: the tasks or artifacts.
- **parallel runs**: the number `M` of runs of one arm that run at the same time.
- **judge**: the function or person that scores a run.
- **rubric**: each criterion with the proof it needs.
- **threshold**: the score that passes.
- **iteration cap**: the readjustments allowed after a result below the threshold, each re-run needing the approval of the user because it costs tokens.
- **time bound**: the limit for each run.
- **budget cap**: the money limit for each run and the ceiling for all runs.
- **cost estimate**: the estimate, with its source.
- **hashes of the hidden material**: the SHA-256 of each planted file and artifact, or `NOT RECORDED` until they exist.
- **outcome table**: what follows each result.
- **evaluation root**: the directory outside the repository that holds the hidden material and the results. It is named in the `Gate` field of the task checkpoint with the quoted authorization of the user, and it is written in the repository as `<evaluation root>`.

## Outcome table

| Result | What follows |
|---|---|
| Every arm at or above the threshold | The eval passes |
| An arm below the threshold | The exam or the subject is adjusted within the iteration cap, each re-run with the approval of the user |
| An arm with fewer executed runs than planned | `NOT VERIFIED`, and the missing runs are re-run with the approval of the user because they spend money above the ceiling |
| A run that ends in a timeout or on the plan usage limit | `NOT EXECUTED`, not a result |

## Isolation

- Each run uses a fresh copy of the repository, a fresh copy of the artifact, and a fresh state root.
- The permission mode and the allowed tools are fixed by the driver and recorded in the results.
- The instruction of the run forbids delegating to any external service. That is a guard in the prompt, not an isolation of the global rules of the client.
- The proof that a run did not read the hidden material is a search of its transcript for the path.

## Limits

- Three runs for each task detect large differences alone, so a result near the threshold is not conclusive.
- Adjusting the subject against the same planted defects tunes it to them.
- The result of an eval is `NOT VERIFIED` until its live runs.
- The live runs cost tokens, wait until the end of all adjustments, and start when the user says.
