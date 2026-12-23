# 0019. AGENTS.md is compacted in place

**Status:** accepted; committed in `74ea00e`.
**Scope:** `AGENTS.md`, `references/mandatory-rules.md` (the anchor of M-10), the moved line citations of earlier records, and this
record. No rule changes its meaning, and no rule moves to another file.
**Base:** `2c304dc` on `main`.

## Context

`AGENTS.md` had 114,855 bytes, and every session of every client loads it. The user asked for the change again on 2026-12-23
("Necesitamos hacer todo y el tema del AGENTS es muy importante", first words of the message), with the earlier size rule "El limite
necesario para que no se pierda nada". This reopens the trim that the question quoted in record 0018 closed without doing it.

## Decision

1. The text is shortened where it stands: repeated text, second statements of the same condition, and reasons that decide nothing.
2. The two sections about official documentation become one, and a component listed twice is listed once.
3. In "Implementation and Validation" one sentence names the file that defines the detectors, in place of the same words in each rule.
4. A rule keeps its text when a shorter form could lose a condition. Some rewordings save less than 12% of their rule.

Result: 109,629 bytes, 5,226 fewer (4.6%).

## Alternatives rejected

- **Moving rules to other files, or short forms with the detail elsewhere:** `BLOCKED` in earlier reviews (record 0018).
- **Loading the code rules on demand in Claude Code** (rules with `paths`): `BLOCKED` with three P1. Many of those rules are needed
  before a file is opened, a machine would miss them until its next bootstrap, and the shell blocks of this repository are Markdown.
  After the corrections it would save about 5,200 tokens, and only in a session that reads no code.

## Review of the design (M-99)

Round 1 blocked short forms with the detail elsewhere, round 2 blocked loading on demand, and round 3 blocked this text (two P1). Round 4,
which the user authorized, gave `PASS` with two P2 and three P3; they are applied and `not independently re-verified`.

The question was "¿Apruebas la cuarta revisión de AGENTS.md, estas cinco sesiones con un tope total de US$9, y copiar los cambios a tu
repositorio `ai-engineering` solo si la revisión y la validación pasan?", and the answer, in the next turn (2026-12-23): "Aprobado siempre y cuando
sean mejoras para el proyecto y no dañe nada".

## Patterns

Design patterns: 0 selected. Force inspected: one source for several clients, which the client links already cover.

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | `AGENTS.md` states each rule; `workflows/output-compliance.md` defines each detector | `AGENTS.md:606` |
| OCP | NOT APPLICABLE | no extension point | a document |
| LSP | NOT APPLICABLE | no types | a document |
| ISP | NOT APPLICABLE | no interfaces | a document |
| DIP | NOT APPLICABLE | no module import | a document |

## Measurement

One session of Claude Code 2.1.356 (`claude-opus-5-6`), with the same question and folder as record 0018, starts with 64,224
tokens; it was 65,841, so the saving is 1,617 (2.5%). Session `10304932-5b15-4ba8-b209-4144882237ba`, US$0.44. One session of OpenCode 2.5.1, with the
model `opencode/deepseek-v4.1-flash-free`, starts with 35,305 tokens; there is no earlier value to compare. Both answered a question
about a rule of the file correctly, with no tool.

## Limits

- The saving is small. No live run compares the behavior before and after; the review compares each changed clause.
- One session was measured in each client, and the count depends on the user's other configuration.
