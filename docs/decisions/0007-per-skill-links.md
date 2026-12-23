# 0007. Per-Skill links in the Claude Code Skill directory

**Status:** proposed; committed in `1cea1b8`.
**Scope:** the bootstrap block and its "Skill directory" section in
`workflows/bootstrap.md`; the first-run line and its sentence in `AGENTS.md`; the
record check; §6.8, V3.28, and V3.29 in `workflows/system-validation.md`; rows
R-193 and R-212; the first-run rule in the rule registry; `README.md`; `references/portability.md`; and
`commands/bootstrap.md`.
**Base:** `ba53483` on `main`. It changes part of record 0005.

## Context

The bootstrap linked `$HOME/.claude/skills` to the whole `skills/` directory of
this repository. The Claude app syncs the Skills of the user's account into
`synced/` inside that directory, so its files (a manifest, bucket and round markers, and one folder per Skill)
landed in a `synced` folder inside `skills/` of the repository. Codex's Skill directory is never linked for the same reason
(`workflows/bootstrap.md`, the paragraph after the Authorized paths table).

The user requires that the system works on any machine and operating system,
that it prepares the clients on its own, that the repository never receives a
`synced` folder in `skills/`, and that a link that already exists is not created again.

## Decision

- `$HOME/.claude/skills` is a real directory that holds one link `<name>` to
  `skills/<name>` for each folder of `skills/` with a `SKILL.md`. The Claude app
  writes `synced/` there, outside the repository.
- A correct link is left untouched, a broken one is repaired, and every entry the
  block does not own is kept. The block removes only its own links to a Skill that
  no longer exists.
- The old whole-directory link, or a broken link, is replaced by that directory.
  In that same run, an untracked `synced` folder of `skills/` is moved to
  `$HOME/.claude/skills/synced` when that destination does not exist (D2, choice
  A).
- The ready record moves to `.v4`, so every prepared machine runs the block again
  at its next session. Its second line is a fingerprint of the Skill folders, so
  a Skill added or removed by `git pull` also makes the record `missing`.
- The first-run line computes the key and the fingerprint in a fixed `sh` with
  `LC_ALL=C`, so the aliases, hooks, and options of the user's shell do not change
  its result. An alias or function named `sh` makes it print `missing`, or nothing
  when `echo` is also replaced.
- The bootstrap stays one block in `workflows/bootstrap.md`, with no separate
  script (D5).

## Rejected options

| Option | Reason |
|---|---|
| Keep the whole-directory link | The Claude app writes `synced/` into the repository |
| Copy the Skills instead of linking them | Copies go stale when the repository changes |
| A Claude Code plugin | It serves Claude Code only, not OpenCode or Codex |
| Client hooks at session start | They differ between clients and change personal settings |
| A git hook on clone | git runs nothing on clone, and hooks are not cloned (D4 accepts this limit) |
| An executable `scripts/bootstrap.sh` | The user kept the block as it is (D5) |
| Only a `NOTE` for an existing `synced` folder in `skills/` (choice B) | The folder would stay untracked and no longer ignored, and `git add -A` would add synced account data (D2) |
| Detect a Skill change with `test -nt` | It misses a folder that gains or loses `SKILL.md`, and editor or `.DS_Store` writes trigger it |

## Decision quotes

Claude Code session `b824850e-81d4-4c95-b8f3-8dcfb59aae89`, 2026-12-02. Each quote
is verbatim from the user message of the turn named in its line.

```
D1 (turn after the report that skills/synced was moved out of this machine's repository):
   "A ver, necesito que funcione en cualquier máquina y cree los aliases sin importar la máquina ni el sistema operativo. Necesito que lo haga automaticamente apenas abra Claude u Opencode o algún otro. O apenas se clone el repo y haga esto mismo para todos los cleintes: [...]"
D1b (turn after the explanation of the links that the bootstrap creates):
   "Y que no tenga que crear esa carpeta \"skills/synced/\" dentro de nuestro proyecto ai-engineering"
D3 (turn after the explanation of what the design guarantees):
   "Si lo hace a mano se debe validar que ya exista el enlace y si ya existe, no crearlo. Adicional, esta es la mejor opción para crear estos en laces, con el \"bootstrap\"?. Actualiza el gitignore porque ya no se utiliza la carpeta"
D5 (turn after the comparison of the bootstrap with other options and the question on phase 2):
   "Sí ya funciona como está ahora, dejemoslo así y avancemos a la siguiente fase"
D2, D4, D6 (turn after the question on the final design: 1 skills/synced A or B, 2 the clone limit, 3 the design and phase 3):
   "1.A, 2.Acepto, 3.Aprobado"
```

D2 is answer 1, D4 is answer 2, and D6 is answer 3 of the last message. D3 also
removed the line that ignored that folder from `.gitignore`, which therefore equals its
base revision and is not part of this change.

Design patterns: 0 selected. Forces inspected: link creation (reuses `link_one`),
migration (one destination), prune (one destination), and the fingerprint (one
writer and one reader of the same text). No force has two consumers that a
pattern would serve.

## Responsibilities

| Responsibility | Function | Region |
|---|---|---|
| One link: create, accept, repair, or refuse | `link_one` | `workflows/bootstrap.md:822` |
| Move an untracked `synced` folder out of `skills/`, only during the migration | `migrate_synced` | `workflows/bootstrap.md:847` |
| The Skill destination: refuse an empty `skills/`, migrate the old link, refuse a foreign destination, link each Skill, and prune its own stale links | `link_skills` | `workflows/bootstrap.md:871` |
| The Skill fingerprint written on line 2 of the record | the `fingerprint` assignment | `workflows/bootstrap.md:926`, written at `workflows/bootstrap.md:981` |

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | `link_one` owns one link, `migrate_synced` the move, and `link_skills` the Skill destination | `link_one` at `workflows/bootstrap.md:822`; the other two units are cited in the Responsibilities table. `link_skills` has the five steps of its row, all about one destination; the move that writes into the repository is a separate function |
| OCP | NOT APPLICABLE | No extension point | Shell functions of one block |
| LSP | NOT APPLICABLE | Nothing is substitutable | The functions have different inputs and results |
| ISP | NOT APPLICABLE | No interface | Shell functions with positional arguments |
| DIP | NOT APPLICABLE | No module import | The block is its own composition root: it defines `link_skills` and calls it at `workflows/bootstrap.md:973` |

## Limits

- git runs nothing on clone. The first session after a clone has to start inside
  the repository (D4).
- Claude Code and OpenCode discovery through per-Skill links is `NOT VERIFIED`
  until each client is opened with them. Linux and Git Bash are `NOT VERIFIED`.
- If the Claude app recreates `synced/` in the Skill directory before the block
  runs, an old `synced` folder stays in `skills/`, untracked and not ignored. The block reports it, and it must not be added to git. A move across
  volumes is not atomic.
- A per-Skill link left at an old repository path is foreign to the current root
  and is not removed.
- A user entry with the name of a repository Skill is kept and reported as a
  `FAIL`, so the block runs at every session until the user renames or removes it.
- The first-run line reads `AI_ENGINEERING_STATE_HOME` from the environment of
  the fixed `sh`, so a value set in the user's shell without `export` is not seen.
- V3.29 copies a shallow clone of HEAD, so its Skill cases do not see uncommitted
  changes under `skills/`.

## Deviations

This record cites `workflows/bootstrap.md`, `workflows/system-validation.md`, and
`AGENTS.md`. None of them is a JSON contract, so no contract field is compared.
The deviations are:

1. Record 0005 keeps its own history. Its `$HOME/.claude/skills` row, its eleven
   links created by `link_one` and `relink_projection`, and its `.v3` record key
   are replaced here by the Skill directory, six `link_one` calls with one
   `link_skills` call, and the `.v4` key.
2. The proposal placed the move of the `synced` folder after the replacement of the old
   link or a broken link. The block moves it only after the replacement of the
   old link to this repository's `skills/`, because a broken link points at
   another root.
3. The proposal said that V3.29 runs every case on a copy when the working tree
   holds a `synced` folder in `skills/`. V3.29 does this by pointing `top` at a copy of the
   pristine clone and printing a `NOTE`.

## Evidence

- V3.28 and V3.29 ran on macOS 12 under `sh`, `bash`, and zsh with `PASS`: 0
  `FAIL` lines and 19 of 19 mutation controls detected. Seven controls are new:
  the whole-directory link, the prune, the migration, deleting a foreign entry,
  a move not tied to the migration, the tracked-file check, and the fingerprint.
- A scan of V3.29 found no use of the real `HOME`. Three injected uses
  (`$HOME`, `${HOME}`, and `~/`) were each reported once.
- An independent design review ran four times in fresh contexts. The
  first three gave `BLOCKED` and the fourth gave `PASS`. The record of each
  finding is in the task checkpoint, outside the repository.
