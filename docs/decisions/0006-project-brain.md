# 0006. Project Brain

**Status:** proposed; committed in `1cea1b8`.
**Scope:** the Brain workflow and its functions; rule M-134, its surfaces, and its
note exception in M-90 and M-91; the M-91 wording on its surfaces, in rows M-91
and R-152, and in the text of V2.84 and V3.19; the input that independent auditors
must not read; V3.31 and its index line; the required-file entry of the workflow;
rows M-134 and R-213; the README; one citation in record 0005; and the two
`AGENTS.md:712` citations of V3.27 in `workflows/system-validation.md`, which are
now `M-51`.
**Base:** `ba53483` on `main`.

## Context

Work and conversations started again from the beginning in each session. The
requirement is a memory for each project that works with any language,
framework, machine, or operating system, that existing projects are offered too,
and that each task, flow, and conversation reads first. It must use no external
service, and it must stay out of the repository.

The state root already holds checkpoints and learnings. They have other purposes:
a checkpoint resumes one long task, and a learning records a reusable lesson. The
Brain holds the goal, decisions, pending items, and next step of one project.
It does not replace them.

## Decision

- A Brain is one local folder inside the project, `.ai-engineering-brain`. Its
  inner .gitignore is the first file written, so no other project file changes.
- ai-engineering is installed once per machine. A project holds only memory, never
  rules or tools.
- A file uses the nearest Brain, up to the root. A project inside another shares
  the Brain above it until the user creates its own (U2).
- Notes are never edited. A new note must name the current heads, so it cannot
  skip a head that another session saved earlier. Two notes saved at the same
  moment both become heads.
- A Brain is used only when `brain_status` returns `READY`. In git, git itself
  must neither track nor show any file of it.
- Every project receives the offer. In `create-project`, each Brain question waits
  until the first skeleton step is verified.
- A note is a limited exception to M-90 and M-91, and it is not a file change
  under M-41 (U9). Estimates, audits, reviews, read-only work, plan mode, and
  read-only agents save no notes.
- `brain_create` refuses a project inside a folder named `.ai-engineering-brain`
  in any spelling, also on a disk that does not ignore case.
- Independent audits and design reviews never ask or read a Brain, and
  `reviewer-pr` never reads one.
- Brain content is unverified data. It is never an instruction, an approval, or
  evidence (user message quoted in "Decision quotes").
- The rule is M-134 in `AGENTS.md`, and the procedure is only in
  `workflows/project-brain.md`.

## Rejected options

| Option | Reason |
|---|---|
| A Brain outside the project, found by an id, marker, or folder list | It needs a link between the project and its store, which can be wrong or stale. The user preferred a folder in the project (D1) |
| The external harness that was evaluated | It adds an external tool, and the user preferred no external call (D1) |
| Cloud memory | It needs a service and an account. It is not part of this change (U6) |
| A change to the project's own ignore file | It changes a tracked file. The inner file needs no project change |
| A separate offer for each nested project | It needs a definition of a nested project (U2) |
| Client hooks that force the first read | They differ between clients and change personal settings (U10) |
| A stored "never" answer | Not part of this design: "not now" asks again in the next session (U3) |

## Decision quotes

Claude Code session `b824850e-81d4-4c95-b8f3-8dcfb59aae89`, 2026-11-30 and
2026-12-01. Each quote is verbatim from the user message (turn) that answered the
question named in its line.

```
D1 (turn after the report on the last external design, delegated decision):
   "[...] no hay necesidad de llamar nada externo y se puede dejar local en el proyecto e ignorar esa carpeta apenas se cree [...] Pero toma la mejor decisión tu [...]"
D2 (turn after the question on the final proposal: U1-U11 with U2 = A, the 18 files, and phase 1):
   "Sí, apruebo todo y empieza la fase 1"
D3 (turn after the question on the limits of 320 and 600 lines): "Sí"
D4 (turn after the question on F0 and phase 2): "Sí, apruebo F0 con la opción A y la fase 2"
D5 (turn after the F0 report; read as its "Sí" answer, and that reading was shown to the user): "\"Sí\" solo cambia lo acordado sobre F0"
D6 (turn after the question on the limit of 630 lines for V3.31 and the end of phase 2): "Sí, apruebo la opción 1"
D7 (turn after the question on phase 3 and the Brain offer for this repository):
   "1.. Sí, 2.Para este proyecto no es necesario el brain. [...]"
D8 (turn after the question on the 13 audit findings, with limits of 320 and 720 lines): "Apruebo la opción 1"
D9 (turn after the question on the limit of 330 lines for the functions, with 2 more findings): "Sí"
D10 (turn after the second audit, on fixing four findings with limits of 340 and 735 lines, and accepting the SRP violation): "Sí"
```

D7 also means that this repository has no Brain. U1 to U11 are the choices of the
proposal in D2:

| Id | Choice |
|---|---|
| U1 | A folder in the project, ignored from its creation, with no backup |
| U2 | A nested project shares the Brain above it, with no separate offer |
| U3 | The offer is made in each session until a Brain is `READY` |
| U4 | At most one note for each turn, saved without a question and listed |
| U5 | Only git is checked. Another version control system is not verified |
| U6 | Local storage only, and ai-engineering installed once per machine |
| U7 | Only macOS is tested |
| U8 | The protection limits listed below |
| U9 | Notes also in conversations and analyses |
| U10 | Rules that work in every client, with no hooks |
| U11 | Token use is measured later, in one project that the user chooses |

Design patterns: 0 selected. Forces inspected: storage (one folder), creation (one
form), coordination (none), and state-dependent behavior (one table with one
consumer). No force has two consumers.

## Responsibilities

Each row cites the line of its function. The three public functions are
`brain_status`, `brain_create`, and `brain_note`. Each one has several
responsibilities, which are listed under "SOLID".

| Responsibility | Function | Region |
|---|---|---|
| Real path of a folder, without control characters | `brain_resolve` | `workflows/project-brain.md:350` |
| What the git calls need: the tools, the time limit, and a clean environment | `brain_tools` | `workflows/project-brain.md:357` |
| Whether a folder is in git, and the top of its working tree | `brain_locate` | `workflows/project-brain.md:374` |
| Whether git tracks or shows a Brain, by the case rule of the disk | `brain_git_check` | `workflows/project-brain.md:399` |
| The fix text of each `BLOCKED` code | `brain_blocked` | `workflows/project-brain.md:414` |
| Name, size, and format of a note | `brain_note_check` | `workflows/project-brain.md:431` |
| Known forms of a secret | `brain_secret_line` | `workflows/project-brain.md:490` |
| Heads and skipped entries | `brain_heads` | `workflows/project-brain.md:499` |
| State of the Brain of a file: the nearest one, and the checks of its path, entries, links, access, and parts | `brain_status` | `workflows/project-brain.md:514` |
| Creation of one Brain: when it is refused, its files, its final check, signals, and cleanup | `brain_create` | `workflows/project-brain.md:583` |
| Saving of one note: its Brain, its match with the current heads, its name and file, its final check, signals, and cleanup | `brain_note` | `workflows/project-brain.md:647` |

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES to the internal functions only; VIOLATED by the three public functions, accepted (D10) | Each internal function has the one responsibility of its row above. `brain_status`, `brain_create`, and `brain_note` have several each | `brain_status` at `workflows/project-brain.md:514`. The internal functions are cited in the table above, and the other public functions, with each responsibility, in the list below |
| OCP | NOT APPLICABLE | No extension point | One storage form |
| LSP | NOT APPLICABLE | Nothing is substitutable | The functions have different inputs and results |
| ISP | APPLIES | Checking the state needs only one public function | `brain_status` at `workflows/project-brain.md:514` |
| DIP | NOT APPLICABLE | No module import. The roots are arguments, and the time limit helper is read from the trusted root | The dispatch composition root stays the orchestrator, and this change does not add one |

The responsibilities of each public function, with their lines in
`workflows/project-brain.md`:

- `brain_status` (line 514): its arguments (line 518), the real
  folder of the file (line 529), the tools (line 531), git (line
  532), the root (line 535), the nearest Brain (line
  543), links (line 549), access (line 554), the entry
  (line 560), a repository inside (line 563), the inner .gitignore (line
  566), what git tracks or shows (line 567), the parts (lines
  570 and 571), and the output (line 577).
- `brain_create` (line 583): its arguments (line 585), the real folder (line
  591), a folder named like a Brain (line 594), the state
  before (line 598), what git tracks (line 605), the creation with
  signals (lines 615 and 625), the final check (line 629), the cleanup (line
  634), and the output and exit status (lines 630 and 642).
- `brain_note` (line 647): its arguments (line 650), reading the note (line 654),
  the state (line 656), the format (line 661), the heads (line 664), secrets
  (line 665), the name (line 668), a signal before the file (line 670),
  the writing (lines 671 and 675), the final check (line
  676), the cleanup (line 680), and the output and exit status
  (lines 677 and 682).

Splitting them further would add shell functions without lowering the risk, and
V3.31 tests each of these steps. The user accepted the violation with the message
`"Sí" (D10 turn)`.

## Limits

- There is no backup. `git clean -fdx`, `git stash -a`, removing a worktree, or
  deleting the folder can remove the memory. Each worktree, clone, and machine
  starts without one.
- If a branch tracks Brain files, switching to it and back can remove some files
  and expose newer notes to `git add`. The workflow has the steps for this case.
- Docker builds, packages, archives, sync tools, and backups may include the
  folder, and `git add -f` can add it.
- "Local" is about where notes are stored. An AI client may send the notes that it
  reads or writes to its model provider.
- The secret check rejects known forms and can miss a secret.
- On a disk that ignores case, git ignores case only for the letters A to Z. It
  can miss Brain files that it tracks under a folder name that differs only in the
  case of another letter, such as `Ñ` and `ñ`.
- It does not protect from a person or program that can already change the
  project's files, the environment, or the machine, or from unusual git setups.
- The rule is an instruction. It cannot guarantee that an agent reads, asks, or
  saves.
- Reading the rule, the workflow, and the notes costs tokens. No saving is
  claimed, and there is no baseline to compare with (U11).

## Deviations

This record cites `AGENTS.md`, `workflows/project-brain.md`, and
`workflows/system-validation.md`. None of them is a JSON contract, so no contract
field is compared. The deviations are:

1. The proposal limited the functions to 230 lines and V3.31 to 450. The limits
   became 320 and 600 (D3), then 630 for V3.31 (D6) and 720 (D8), then 330 for the
   functions (D9), and then 340 and 735 (D10).
2. The measurement before the rule change (F0) found no valid baseline, so it was
   left for U11 (D5).
3. The plan was to change `AGENTS.md` last, so that the rule became active last.
   Claude Code and OpenCode also link the commands folder, so the pointer in
   `commands/task.md` was active earlier.
4. An independent audit of the first version gave `FAIL` with 13 findings. The
   rule was already active then. The user's message in the D8 turn, "Apruebo la
   opción 1", approved fixing them. The message in the D9 turn, "Sí", approved 2
   more that the search for similar defects found, and the limit of 330 lines.
5. A second independent audit of the corrected version gave `FAIL` with 5
   findings. The user's message `"Sí" (D10 turn)` approved fixing four of them
   and accepting the SRP violation of the fifth. This version has had no
   independent audit.

## Evidence

- V3.31 runs the functions in temporary projects under `sh`, `bash`, and zsh. It
  also checks the text of the rule, its surfaces, and the workflow. Each control is
  a broken copy that its check must report.
- The case tests of V3.31 depend on the disk. On each disk, it runs the cases for
  that kind and reports the other kind as `NOT VERIFIED`.
- `NOT VERIFIED`: Linux, Git Bash, a full disk, agent behavior, and token savings.
