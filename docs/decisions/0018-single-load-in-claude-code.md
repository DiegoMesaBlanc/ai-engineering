# 0018. Claude Code loads the shared instructions once

**Status:** accepted; committed in `dd3855d`.
**Scope:** `workflows/bootstrap.md`, `commands/bootstrap.md`, `README.md`, `references/portability.md`,
`references/mandatory-rules.md` (M-120), `references/system-workflow-regression-matrix.md` (R-193, R-212),
`workflows/system-validation.md` (6.8, V3.29, their index, and V3.44), `workflows/advanced-quality.md` (the live run of its Limits), the
moved line citations of earlier records, dated notes in records 0005, 0011, and 0016, and this record. No rule of `AGENTS.md` changes.
**Base:** `3165041` on `main`.

## Context

The roadmap asked for a small `AGENTS.md`, and later for removing a double load. A Claude Code session started with 102,558 tokens.

## Evidence

- Claude Code 2.1.356, session records: the request held the full text of `AGENTS.md` twice. One copy came from the import of
  `$HOME/.claude/CLAUDE.md` (type User, with the path of the repository). The other was `$HOME/.claude/AGENTS.md` (type Project).
- The official page (https://code.claude.com/docs/en/memory.md, read on 2026-12-23) says that Claude Code reads `AGENTS.md` and
  `.claude/AGENTS.md` in the working folder and the folders above it when no `CLAUDE.md` is there. `$HOME` is above most projects.
- A session in this repository, which has a `CLAUDE.md`, received one copy.
- Before and after the removal of that link on one machine (macOS), one session each with
  `claude -p` (`ef9bd995-319a-42cf-9f32-51a5bbede941` before, `fad0db4a-b350-44bb-83f8-39154e0aa3b9` after), in the same empty folder under `$HOME`:

| | Copies | Start, tokens | Cost, US$ |
|---|---|---|---|
| Before | 2 | 102,558 | 0.75 |
| After | 1 (User, path of the repository) | 65,841 | 0.43 |

  Both sessions answered a question about a rule in the middle of the file correctly, in one turn and with no tool.

## Decision

1. The bootstrap links `$HOME/.claude/CLAUDE.md` first. When it is a link to the `CLAUDE.md` of this repository, `$HOME/.claude/AGENTS.md` is not
   created, and an old link of this repository, or a broken link to an `AGENTS.md`, is removed.
2. When it is a working link to another checkout of this system, the second path is not touched.
3. In any other state the second path is linked as before, because the import could not deliver the instructions.
4. The ready record keeps its version, so a machine that is `ready` changes in its next run and not before.

## Alternatives rejected

- **Moving rules out of `AGENTS.md`** (two designs, both `BLOCKED`): a client that does not open the other file loses the rule.
- **Short rules in `AGENTS.md` with the detail in other files** (one design, `BLOCKED` with three P1): short forms lose conditions, above
  all in the rules that grant an exception. The saving was estimated at 5,000 to 7,000 tokens. The user closed this option (T1).
- **The setting `claudeMdExcludes`:** it is a user setting, and the bootstrap does not write user settings (record 0009).

## Review of the design (M-99)

- Rounds 1 to 3 (a fresh `external-auditor` each): `BLOCKED`, one P1 each. They were a copied entry file on Windows, the check
  LINK-SET-001 against a removed table row, and a second checkout that would install its own instructions. Each one is a case or a
  rule of this record.
- Round 4, authorized by the user in the turn T1 ("Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada"): `PASS`, one P2 and three P3, applied and `not independently re-verified` by the design review (M-135).

## Decision quotes

Verbatim, in the turn right after the question (2026-12-23):

- T1, to "¿Apruebas estos seis pasos, incluidos quitar el enlace `~/.claude/AGENTS.md`, la cuarta revisión, instalar los tres
  paquetes en la copia y gastar hasta US$35, y cerrar el recorte sin hacerlo?": "Aprobado siempre y cuando sean mejoras para el
  proyecto y no dañe nada" (turn after the question).

## Patterns

Design patterns: 0 selected. Forces inspected: the lifecycle of a link, which the link helpers of the block already cover, and a
choice between three states, which is one `case` in one place. Rejected, no evidence: State (the states have no behavior of their own).

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | `claude_entry_state` reads the state of the entry file and changes nothing | `workflows/bootstrap.md:1209` |
| SRP | APPLIES | `retire_shared_link` removes or keeps one link | `workflows/bootstrap.md:1225` |
| OCP | APPLIES | `link_one` is reused and not edited; the condition is at its call | `workflows/bootstrap.md:1287` |
| LSP | NOT APPLICABLE | no types | POSIX shell functions in Markdown |
| ISP | NOT APPLICABLE | no interfaces | POSIX shell functions in Markdown |
| DIP | NOT APPLICABLE | no module graph; the block is its own composition root, as record 0005 states | `workflows/bootstrap.md:1287` |

## Deviations

- The design named one manifest; its round 4 added `README.md` and `references/mandatory-rules.md`.

## Limits and residual risks

- The change depends on Claude Code resolving `@AGENTS.md` from the real path of the linked `CLAUDE.md`. Version 2.1.356 does, and the official page does
  not state it. If a later version loads no instructions, revert this change and create the link again with
  `ln -s <root>/AGENTS.md "$HOME/.claude/AGENTS.md"`. The link alone does not last, because the next run removes it.
- A session with `CLAUDE_CONFIG_DIR` set to another folder loses the copy that reached it by accident.
- A relative link at `$HOME/.claude/CLAUDE.md` is treated as a link of the user, even when it reaches a checkout of this system. The
  bootstrap writes absolute links only.
- The `NOTE` of a link that cannot be removed has no case in V3.29; the auditor observed it in a temporary HOME.
- `AGENTS.md` still says that the root is the directory of the `AGENTS.md` that the global link points to. In Claude Code that link
  is now `CLAUDE.md`, in the same directory.
- Linux: V3.29 passes in a container (2026-12-23, record 0008). Windows was not tested. The copy made by `ln` is simulated with a shim in V3.29.
- One session was measured on each side, and the token count depends on the user's other configuration.
