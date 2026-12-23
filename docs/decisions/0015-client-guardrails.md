# 0015. Client guardrails: an opt-in guard for the PreToolUse hook, and three platform notes

**Status:** accepted; committed in `9345061`. The offline runner of 2026-12-22 ran 110 blocks: 105 `PASS`, 2 `LIMIT`, 3 `REVIEW`, 0 `FAIL`. It includes V3.43, which runs the guard script on fixtures. Live headless sessions ran the hook the same day ("Live sessions" below); its behavior in an interactive session is `NOT VERIFIED`.
**Scope:** `references/client-guardrails.md` (new); `README.md` (the sections "Aider setup" and "Client guardrails (Claude Code)"); `references/portability.md`, `references/subagent-projection.md`, and `references/official-documentation.md`; `workflows/system-validation.md` (V3.43, its index line, and the inventory entry); `references/system-workflow-regression-matrix.md` (row R-227); and this record.
**Base:** `a4cd839` on `main`, stacked on uncommitted changes of earlier tasks. Five of these files hold hunks of them, so the commit text names hunks.

## Context
Roadmap phase F6 requests hooks, blocking guardrails, and additional platforms (Aider, Ollama, Windows). A hook declared in an agent definition did not run in the probe of 2026-12-09 recorded in `references/subagent-projection.md`, while a hook in the user settings did; the Claude Code documentation states that user hooks also run inside subagents. The bootstrap does not write the user settings. This repository keeps checks as Markdown blocks and ships no script file (`docs/decisions/0008-executable-checks.md`, D4). The check in section 6.3 of `workflows/system-validation.md` rejects a client configuration directory in `references/` and `workflows/`, so client text belongs in `README.md`. Aider creates git commits on its own by default and the commit policy forbids that. Ollama uses a 2k context window by default according to the Aider page, far below the size of `AGENTS.md`.

## Decision
1. An opt-in reference `references/client-guardrails.md` with a POSIX `sh` guard script for the PreToolUse hook of Claude Code, with no `jq`.
2. Three guardrails: `G1` blocks `git push`, `G2` asks before the git subcommands `commit`, `merge`, `cherry-pick`, `revert`, `am`, and `rebase`, `G3` asks before a write outside the allowed roots.
3. The user installs it by hand from the `README.md` section "Client guardrails (Claude Code)", and the system does not write the user settings.
4. No Codex hook is shipped because its input schema was not read.
5. Aider is documented with `--read`, `--no-auto-commits`, `--no-dirty-commits`.
6. Ollama is documented as a model server, with the context window limit stated.
7. Windows is documented and the hook there is `NOT VERIFIED`.
8. The block `V3.43` tests the script on fixtures and holds 39 mutations; it runs at the end.
9. No mandatory rule is added.

## Review of the design (M-99)

Round 1 of 3 (fresh `external-auditor`, no conversation, nothing executed): `BLOCKED` on a P1 finding. Section 6.3 of `workflows/system-validation.md` prints `FAIL portability` for a client configuration directory in `workflows/`, `references/`, `skills/`, and `commands/`, except `references/portability.md`, `workflows/bootstrap.md`, and `README.md`. Disposition: revised; the new reference and V3.43 name no client directory, the client text lives in `README.md`, and the extra allowed roots come from `AI_ENGINEERING_GUARD_ROOTS`. The P2 and P3 findings were revised in the same version. Round 2 of 3 (a new fresh session, the round 1 report withheld): `PASS`, no open P1, with P2 and P3 findings; all were revised (Authorization policy rejected as a second pattern, the SOLID rows given statuses, command extraction dropped for a scan after deleting four keys, pretty-printed input accepted, the whole sweep added to the stage checks). The round 2 revision closes only P2 and P3 findings, so it consumed no round and is `not independently re-verified` (M-135). Declared limit: the reviewer shares the model family of the producer.

## Decision quotes

Verbatim, each following the question named:

(T labels number the turns in order within this record.)

- T1, F6 order, after the proposal to trim `AGENTS.md` first: "No hay otras fases antes de ajustar en AGENTS.md?. Primero las demás fases y todo lo que hace falta, después el AGENTS y por ultimo las corridas."
- T2, to "¿Apruebas iniciar la fase 1 de F6, de solo lectura, sin escribir ni ejecutar nada?": "Sí".
- T3, to "¿Apruebas iniciar la fase 2 de F6 (decisiones y propuesta de diseño, sin escribir en el repositorio) con las recomendaciones de los puntos 1 a 4?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada".
- T4, to "¿Apruebas la propuesta v3, con las dos decisiones recomendadas, e iniciar la etapa A de la fase 3 (crear `references/client-guardrails.md`)?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada".
- T5, to the question that started stage B (the README sections, the portability rows, the projection sentence, and the documentation index section): "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada".
- T6, to the question that started stage C (V3.43, its index line and inventory entry, row R-227, and this record): "Sí".

## Patterns

Design patterns: 1 selected, Guard (SE7). Its three consumers, the sites G1, G2, and G3 of the guard script, are in the table. Rejected, no evidence: Authorization policy (SE2; the force is the same as Guard's for G3, and its second consumer was inside the same function), Chain of Responsibility (three checks over disjoint tools, no chain object in `sh`), Strategy (no runtime choice), Adapter for Codex (its input schema was not read, so there is no consumer).

| Pattern | Force | Signal | Consumers (`file:line`) | Stack translation |
|---|---|---|---|---|
| Guard (SE7) | A tool call must not run until its precondition holds | Three sites over disjoint tools: G1 a command that pushes, G2 a command that changes history, G3 the path of a write | `guard_word` at `references/client-guardrails.md:145`, G2 at `references/client-guardrails.md:146`, and G3 at `references/client-guardrails.md:150` | `sh` functions and `case` branches in one script |

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES, with a named single-file exception | one function for each reason to change: input reading in `references/client-guardrails.md:102`, the scan words in `references/client-guardrails.md:119`, the history words in `references/client-guardrails.md:123`, the root test in `references/client-guardrails.md:130`, the two answers in `references/client-guardrails.md:109` and `references/client-guardrails.md:114`, and the escaping in `references/client-guardrails.md:105`; the user constraint of one script in one reference file is the exception | `SRP-001` reads no shell block in Markdown, so a reviewer decides this row |
| OCP | APPLIES | a new guardrail is a new function and one branch of the `case` at `references/client-guardrails.md:139`, with its fixtures in V3.43 (`workflows/system-validation.md`), and no other function changes | `references/client-guardrails.md:139` |
| LSP | NOT APPLICABLE | no types | shell script |
| ISP | NOT APPLICABLE | no interfaces | shell script |
| DIP | NOT APPLICABLE | no module graph and no composition root; the script depends on the documented stdin contract, and the settings entry of the user names it by its path | shell script |

## Responsibilities of each unit

- The guard script reads stdin, decides, and answers: `references/client-guardrails.md:102` to `references/client-guardrails.md:189`.
- The reference states what the client documents, the three guardrails, the install pointer, the Codex status, and what is not covered: `references/client-guardrails.md:16`, `references/client-guardrails.md:49`, `references/client-guardrails.md:192`, `references/client-guardrails.md:200`, and `references/client-guardrails.md:210`.
- The block V3.43 holds the fixtures, the text check, and the mutations: `workflows/system-validation.md:15628`.

## Deviations

- G3 takes the value of the key on its line, the last occurrence, and not the first, and a key at the very start of a line in a pretty-printed input is not read, so the guard asks. In both cases it asks more, not less. A fixture asserts the second.
- The script has no check that a root starts with a slash: a root that is relative never matches an absolute path, and an empty root is rejected by the line before the prefix test, so the extra check was redundant and a mutation of it could not be detected.
- The proposal v1 listed a scratch-directory root and a command extraction by regular expression; both were dropped after the review.
- The Codex hook, the OpenCode setup with Ollama, and a Windows run are not shipped or run.
- The false-positive example in the proposal, an `echo` that holds the word `am`, only asks when the command also holds the word `git`; the reference and the fixture say so.
- Nemotron drafted the Context and the Decision of this record, and Claude reviewed and adjusted them (two non-ASCII hyphens). The code and the other sections were written by Claude after every earlier code request to Nemotron ended in a read timeout.

## Limits and residual risks

- The block V3.43 and the script passed in the offline runner of 2026-12-22 on fixtures.
- The checks read text and run the script on fixtures. They do not prove that Claude Code runs the hook, that it reaches subagents, that the settings entry is accepted, or how `ask` behaves under the permission modes that skip prompts. The live sessions below cover the first two (M-115); the entry in the user settings file and the permission modes that skip prompts stay `NOT VERIFIED`.
- The guard is a guardrail and not an enforcement boundary: the reference lists the tools and paths it does not cover (PowerShell, MCP tools, writes made through `Bash`, `git pull`, symbolic links, word evasions, headless runs, very large inputs, Windows).
- Without the handler field `onFailure` set to `block`, a crash, a missing script, or a timeout lets the call proceed. The field exists from Claude Code 2.1.295 and was not tested here.
- `AGENTS.md` is much larger than the 2k default window of Ollama that the Aider page documents; a local model needs a larger window, which the page states Aider sets for each request by default, and following the rules with a small local model is not claimed.
- The Ollama FAQ page returned 404, so no default of Ollama was read from Ollama itself, and the Codex hook schema was not read.
- A hook installed by the user is outside this repository and outside this record: nothing here verifies that the user installed it.
- The wording of this record describes the two retired wordings of the Repetition class without quoting them, because section 6.6 of `workflows/system-validation.md` reads every `.md` file except `references/mandatory-rules.md` for them.

## Live sessions

Run on 2026-12-22 with Claude Code 2.1.355, `claude -p --model claude-haiku-5-5 --setting-sources project --settings <file>`. The settings
file held the two groups of `README.md` with a test script as the command: it logged the input and the answer of the
unmodified guard and passed both through. The log is outside the repository, so these are one-off runs and not a versioned test.

| Action | With the hook | Without the hook |
|---|---|---|
| `git push`, main session | blocked with the reason of the guard | not compared |
| `git push`, subagent (`general-purpose`) | blocked with the reason of the guard | not compared |
| `git commit` | `ask`, denied because nobody could answer; no commit was made | the commit was made |
| Write outside the allowed roots | `ask`, denied; no file was written | the file was written |
| Write inside the session directory | allowed; the file was written | the file was written |

The two push sessions ran in this repository by a setup error of the test: the disposable folder had not been created. A session
without the hook also ran `git push origin main` there, with nothing to push: the remote branch stayed at `a4cd839`. The other rows come
from disposable repositories with no remote. Not covered: an interactive prompt, `onFailure`, the user settings file itself, and Windows.
