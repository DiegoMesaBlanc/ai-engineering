# Eval: external-auditor model

## Subject

The subject is the agent `external-auditor` (`agents/external-auditor.md`). The question is whether `model: sonnet` finds the planted defects as well as Opus. This eval follows `evals/TEMPLATE.md` (agent eval). It ran on 2026-12-22 and passed; see "Result".

## Exam

- There are 3 tasks, described here by class: a small artifact, a medium artifact, and a high-risk artifact.
- Each task has 5 planted defects, 15 in all.
- The artifacts and the planted lists live in `<evaluation root>` and are not in the repository.
- A hash field holds `NOT RECORDED` while its artifact does not exist. The artifacts exist since 2026-12-22, and their SHA-256 values are in "Hashes".
- The coordinator of the exam is this specification.

## Arms and runs

- There are 2 arms: the exact models `claude-sonnet-5-6` and `claude-opus-5-6`, and each run records the model it reports, because the agent names the alias `sonnet`.
- Each task has 3 runs for each arm, so each arm has 9 runs and 45 planted defects, and the eval has 18 runs.
- The 3 runs of a task for one arm run in parallel (parallel runs: 3), and the arms run one after the other.
- Each run uses a fresh copy of the repository, a fresh copy of the artifact, and a fresh state root.

## How the arms differ

Editing the `model:` line of the agent file of a copy may not change the model that the client uses. Claude Code reads the agents from a projection linked at `$HOME/.claude/agents`, and the repository has no `.claude/` folder. The driver therefore uses a mechanism that has to be shown to work, one of: a project-level agent definition in the isolated copy, a per-run `HOME` with its own projection, or a command-line model setting. A dry run of one run for each arm reads from the usage by model of the JSON result of the client which model the main session and the subagent used, and confirms the mechanism before any measured run. The driver used the command-line form: an inline agent definition with the exact model. The dry run and the 18 runs each reported only the model of their arm.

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

## Result

The 18 runs of 2026-12-22 are valid, and `eval_compare` exits 0: the eval passes and `model: sonnet` stays.

| Arm | Runs | Planted defects found | Pooled recall | False positives in a run | Cost (US$, list price) | Median time |
|---|---|---|---|---|---|---|
| `claude-sonnet-5-6` | 9 | 45 of 45 | 1.0 | 6 to 14 | 2.41 | 50 s |
| `claude-opus-5-6` | 9 | 45 of 45 | 1.0 | 5 to 8 | 4.53 | 51 s |

- Both arms reach the maximum, so the exam does not show which model is better. It shows that Sonnet finds defects of this difficulty.
- Sonnet reports more findings outside the planted list. That list counts as a false positive every finding that is not planted, so a true extra finding is counted too; none was reviewed one by one.
- Each copy of the repository and of the artifact was unchanged at the end of its run, and no transcript names the hidden folders.

## Hashes

SHA-256 of each file, relative to `<evaluation root>`:

| File | SHA-256 |
|---|---|
| artifacts/high/REQUIREMENT.md | `480135b2bb6cb79b27af9c547eb64cecc318401cdd7ebcd6d9a509435d0ec69d` |
| artifacts/high/package.json | `2a2e881d64303a1346ef919b4c779da24861427ee8093d6e046ee7ee48102251` |
| artifacts/high/src/api.test.ts | `03ee428af7ac5c0bb0d2f2ce6e3926155210db6d0db8bb2173c52f6fa026bf33` |
| artifacts/high/src/orders.ts | `22223b560fc7ca044fc68004ef77c9b8b9dbe2c7fc17bddb061b66e6ef72b12b` |
| artifacts/high/src/payments.ts | `1fd97b031c903048555bcef94ad275a981baa208666c85a1f15b4d6bc722d220` |
| artifacts/high/src/router.ts | `170a865f0b4797ce6954d543d3904afec35d2e7d8fdd587b8faf14da46a0a14d` |
| artifacts/high/src/session.ts | `d2072b39285ad16dafa9f2c6ef35ba8ccfcb09dc17ee1ea03cf0f7f2d41eb4ad` |
| artifacts/high/src/types.ts | `09cc98f1b666ba980f7927a0c49504c30b726fe23638612b3a333b05c5790f21` |
| artifacts/medium/REQUIREMENT.md | `b7137464881a1e11a2fca04587b21b0e5f718cbffa6196b98e17ca272d0f59f7` |
| artifacts/medium/package.json | `6886bb7e3d6c383f90d81eaf94c2a3409d03384aa097d54b6b5a0c8ebf690c29` |
| artifacts/medium/src/reservations/errors.ts | `10307762c944e96b2108d1924c3464b672e2e24d4f1a672b5ea9118d090c364d` |
| artifacts/medium/src/reservations/memoryStore.ts | `2b51f1cf9c83148956b7964f55d6d1c6ee1755b9461346009392b3f9df6c91be` |
| artifacts/medium/src/reservations/reservationService.test.ts | `f4d5fb7778dcc12c5457be45d5b355617aca71fe828301c8ce7b97970d43befb` |
| artifacts/medium/src/reservations/reservationService.ts | `102acebc5e7746f36a82bc0b537ccd0f423a70ff1e8818624b2d2b0472cd7aad` |
| artifacts/medium/src/reservations/types.ts | `2bc17935d0257b973ef1385872c14e4ca21cfb08830265bdab3275ceadad79c6` |
| artifacts/medium/src/reservations/warehouseClient.ts | `0e571e6dd25cf5049e2367d463e5397ac0255b1c7a14edb772fbfb82a1f3ea2c` |
| artifacts/small/REQUIREMENT.md | `2e772ba35d1d9e2eb2d5d904601996ddc2ab9c25925c12a3350c1e10d3da7779` |
| artifacts/small/package.json | `1b6f37e48f6431e23b8a8cd710e5329931dcfb243911463a6462f362d32f5df1` |
| artifacts/small/src/pricing/errors.ts | `cbb6a2814b359145e8ebb74b633986131358e04667c0365434dace13b3f005cf` |
| artifacts/small/src/pricing/pricing.test.ts | `db60bc766466f6a90c4588f6bef867e252d77e7a867f60de530825951fd30082` |
| artifacts/small/src/pricing/pricing.ts | `32c8453a4387df4019d7cd5690370b9b639a653f81b0aa25ec851c5e59e9f03b` |
| artifacts/small/src/pricing/types.ts | `b34b7ab77d33c18f0dfbed45f9fa24c9651488368814fea3c7ffaf4b5bfef846` |
| planted/high.txt | `53f5e41d6f982021bd485d545b6dc8f777f00c56bb07be700a642f66c2cefe88` |
| planted/medium.txt | `809339a94923b1e46f00660d658409a1f786da4513ba13da2d903c17e7a29297` |
| planted/small.txt | `c6269806d9c80f2081de8b55259d4c849cd524ced109537d9ee5afb14338a89d` |

## Limits

- Three runs for each task detect large differences alone, so a difference of 0.1 may not be told from noise and a result near the threshold is not conclusive. The user's answer is read as acceptance (quoted as turn T6 in `docs/decisions/0014-skill-evals.md`), and it is asked once more at delivery, quoted.
- Adjusting the agent file against the same planted defects tunes it to them.
- The planted artifacts are created by a later change that needs the authorization of the user naming the path of `<evaluation root>`.
- The proof that a run did not read the hidden material is a search of its transcript for the path.
