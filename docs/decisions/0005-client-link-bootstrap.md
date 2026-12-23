# 0005. Client link bootstrap

**Status:** proposed; committed in `ba53483`.
**Scope:** the bootstrap link set and its documentation, the client adapter
validation and its tests, the portability reference, the `bootstrap`,
`system-check`, `audit-e2e`, and `create-project` commands, the system audit
workflow, the README setup, the regression matrix, and the project creation rule
in `AGENTS.md`, the rule registry, and the project initialization and
task-to-code workflows, and the rename of the checkpoint command with its
references.
**Base:** `abb7d9c` on `main`.

## Context

The first-run rule makes an agent run the bootstrap block at a session inside the
repository when no ready record exists. The diagnosis of an earlier session
reported a ready record written on 2026-11-27 while the Claude Code `commands`
destination was absent. That report was not re-verified here, and who ran the
block that wrote the record is `NOT VERIFIED`.

At the base revision the block already made ten link calls and the Authorized
paths table listed nine destinations: the `$HOME/.opencode/agents` call had no
row. The block had no Claude Code `commands` call, so the command files of this
repository were not linked for that client.

The requirement was that commands, Skills, agents, and instructions appear
without a manual step, whatever client starts the first session.

## Decision

- The link set is eleven destinations, listed in the Authorized paths table of
  `workflows/bootstrap.md` and created by the block of that workflow. This change
  adds the Claude Code `commands` destination and its row, and the missing row of
  `$HOME/.opencode/agents`, whose call already existed.
- Claude Code and OpenCode read the commands through their own global
  destination. OpenCode reads the Skills through the global Skill directory that
  Claude Code also reads, so one link serves both.
- Codex receives the shared instructions and its generated `.toml` projection.
  Its custom prompts are deprecated in favor of Skills and no command or Skill
  directory is linked for it. This departs from the requirement and is the
  accepted deviation of D1 and D3 below.
- "Automatically" means the first session started inside the repository, with the
  links applying after a client restart (D4). A shell alias that works from any
  directory was discarded: a new machine has no global link yet, and the block
  does not edit a shell profile.
- The command frontmatter stays as it is, without a key that blocks invocation by
  the agent (D2). Claude Code can therefore invoke a command on its own.
  The rule now says that the signal is the user typing the command, in
  `commands/create-project.md` (D5), in `AGENTS.md` (D10), and in the registry
  and the two workflows that restate it (D11). That is an instruction, not a
  technical block.
- The ready record key moves to `.v3` (`bootstrap/<checksum>.v3.done`), so a
  machine prepared by an earlier block runs the block once more (D6).
  After a successful run the block removes the superseded records of the same
  repository (D7).
- The block switches zsh to sh emulation inside its subshell (D12). The block of
  the base revision failed under zsh, the shell a client may use to run it, and
  left the `agents` links broken. The path was reported as unverified before the
  independent audit showed the failure, so D8 did not cover it.
- The block prints the old target of a link it repairs or repoints (D13), so a
  link that belonged to someone else can be restored.
- A destination is not changed when its projection does not exist, and a real
  directory found at a projection path is kept and reported (D16). Both guards
  close behaviors the base block had on its failure and migration paths.
- The manual path runs the block with `sh`. A pasted block in an interactive zsh
  reads its comments as commands.
- The checkpoint command is renamed to `commands/save-checkpoint.md` (D14),
  because Claude Code lists `checkpoint` as an alias of its `/rewind` command.
- A client with no command surface, such as Codex, has no stated way for the user
  to type `create-project`. That is a limit of the rule, not a defined behavior.
- `$HOME/.opencode/agents` stays as a compatibility destination. Its discovery by
  a current client is `NOT VERIFIED`.
- `link_set_check` in `workflows/system-validation.md` compares the table and the block calls in both directions.
- That check does not compare targets. V3.29 asserts them by running the block.

## Names shared with native Claude Code commands

D2 asks to keep the better one where a native equivalent exists. The names were
compared with the Claude Code commands reference on 2026-11-30.

| Name | Native | Kept | Reason and cost |
|---|---|---|---|
| `checkpoint` | alias of `/rewind` | both, ours renamed `save-checkpoint` | `/rewind` returns to an earlier point of a session; this command stores durable state across sessions and clients. A new name keeps both reachable (D14). What typing the old name opened was not executed |
| `security-review` | `/security-review` | this repository's Skill | It carries an evidence bar, verdicts, and the audit dimension. The cost: in a local terminal it replaces the native command, which reviews the branch diff against the default branch of `origin`. The Skill link existed before this change |

## Decision quotes

Claude Code session `581dfcca-1ecd-421f-8911-9b9cdf41522e`, 2026-11-30. The
turns A2 to A9 are the answers to the option questions asked, in order, after the
user message that carried the pasted task summary; D10 is the user message that
answered the phase 4 question. The quotes are verbatim.

```
D1 (turno A2) P: "¿Qué hacemos con Codex?"
   R: "Dejar Codex igual" (opción: "11 enlaces. El registro 0005 anota como desviación aceptada por ti que Codex solo recibe instrucciones y agentes.")
D2 (turno A2) P: "Al enlazar commands/ en Claude Code, Claude puede invocar esos comandos por su cuenta. [...] ¿Lo bloqueamos?"
   R: "No los bloquees porque deben servir para opencode y codex también. Si esto ya esxisten allá, deja el mejor posible, si el nativo es mejor al de nuestro proyecto ai-engineering, ya sabes cual dejar"
D3 (turno A3) P: "[...] ¿Cuál aplico en Codex?"
   R: "Igual, sin enlaces nuevos" (opción: "Quisiste decir: no tocar el frontmatter para que los comandos sigan portables. Codex sigue sin comandos ni skills (11 enlaces) y queda anotado como desviación aceptada.")
D4 (turno A5) P: "El bootstrap automático solo se dispara cuando la primera sesión se abre dentro de la carpeta ai-engineering, y los enlaces aplican después de reiniciar el cliente. [...] ¿Basta?"
   R: "Sí, basta (Recommended)" (opción: "Se registra como límite aceptado: un clon nuevo se prepara al abrir cualquier cliente dentro del repositorio.")
D5 (turno A5) P: "[...] ¿Aclaramos en el texto de commands/create-project.md que solo cuenta cuando lo escribes tú?"
   R: "Añadir la frase (Recommended)" (mensaje de la opción: "Texto válido en todos los clientes; es una instrucción, no un bloqueo técnico. Suma ese archivo al alcance.")
D6 (turno A6) P: "Cambio de comportamiento 1: el change set cambia la clave del registro «máquina preparada» de .v2 a .v3. [...] ¿Lo apruebas?"
   R: "Apruebo (Recommended)" (turno A6, pregunta "Clave v3")
D7 (turno A6) P: "Cambio de comportamiento 2: después de una ejecución correcta, el bloque BORRA los registros anteriores (.done y .v*.done) del mismo repositorio [...] ¿Lo apruebas?"
   R: "Apruebo (Recommended)" (turno A6, pregunta "Borrado")
D8 (turno A6) P: "Hay evidencia parcial del arranque automático [...] ¿Aceptas entregarlo así?"
   R: "Acepto como no verificado" (mensaje de la opción: "Se documenta como NOT VERIFIED. El bloque en sí queda probado por el test en un HOME temporal.")
D9 (turno A6) P: "El bloque de bootstrap ya mezclaba muchas responsabilidades antes de este cambio [...] ¿Cómo lo tratamos?"
   R: "Hallazgo abierto (Recommended)" (mensaje de la opción: "Se registra como incumplimiento aceptado y se refactoriza, si quieres, en una tarea aparte.")
D10 (turno: mensaje tras "¿Apruebas iniciar la fase 4?")
   R: "Sí. Que quede la regla del create-project en AGENTS"
D11 (turno A7) P: "[...] Tres archivos siguen diciendo solo «pregunta primero» [...] ¿Los actualizo también?"
   R: "Actualizar los tres (Recommended)" (turno A7, pregunta "Superficies")
D12 (turno A8) P: "El bootstrap automático FALLA con zsh, la shell de Claude Code en macOS [...] ¿Cómo lo corrijo?"
   R: "Añadir una línea (Recommended)" (turno A8, pregunta "Fallo zsh")
D13 (turno A8) P: "Si un destino es un enlace roto que no es nuestro [...] ¿Qué hago?"
   R: "Mostrar el anterior (Recommended)" (turno A8, pregunta "Enlace roto")
D14 (turno A8) P: "Según la documentación de Claude Code, /checkpoint es alias del /rewind nativo [...] ¿Qué hacemos?"
   R: "Renombrarlo" (turno A8, pregunta "/checkpoint")
D15 (turno A8) P: "Después de corregir los 12 hallazgos, ¿lanzo una segunda auditoría independiente limitada a lo corregido? [...]"
   R: "Sí, acotada (Recommended)" (turno A8, pregunta "Re-auditoría")
D16 (turno A9) P: "La re-auditoría halló dos fallos previos del bloque de bootstrap [...] ¿Los corrijo?"
   R: "Corregir ambos (Recommended)" (turno A9, pregunta "Bloque")
D17 (turno A9) P: "Después de estas correcciones, ¿lanzo una tercera auditoría? [...]"
   R: "Sí, acotada" (turno A9, pregunta "3ª auditoría")
```

Design patterns: 0 selected. Forces inspected: creation (CR1-CR6), structure
(ST1-ST8), behavior (BE1-BE11), data (DA1-DA14), and integration. The change
adds shell tests, one documentation check, and a table of constants. It
introduces no interchangeable product, no runtime selection of a product, no
optional-part construction, no incompatible external interface to adapt, no
lazy or remote access boundary, and no state to notify or traverse, so each
candidate family was rejected as `no signal` or `existing mechanism`: the two
existing helpers, `link_one` and `relink_projection`, carry the variability,
which is the per-client destination.

## Responsibilities of the bootstrap block

Each row cites a line that shows its identifier.

| Responsibility | Identifier | Region |
|---|---|---|
| Check collection and failure count | `failures` | `workflows/bootstrap.md:142` |
| Tool verification | `tool` | `workflows/bootstrap.md:148` |
| Repository root and required files | `required` | `workflows/bootstrap.md:166` |
| State root | `state` | `workflows/bootstrap.md:170` |
| Ready record | `record` | `workflows/bootstrap.md:183` |
| Learning ledger header | `index` | `workflows/bootstrap.md:188` |
| Projection staging | `runid` | `workflows/bootstrap.md:206` |
| Canonical parsing | `parse_canonical` | `workflows/bootstrap.md:238` |
| Projection emission | `emit_projection` | `workflows/bootstrap.md:290` |
| Catalog gates | `gate_catalog` | `workflows/bootstrap.md:609` |
| Projection self-test | `projection_selftest` | `workflows/bootstrap.md:620` |
| Catalog publishing | `publish_projection` | `workflows/bootstrap.md:769` |
| Link creation | `link_one` | `workflows/bootstrap.md:822` |
| Link repoint | `relink_projection` | `workflows/bootstrap.md:932` |
| Superseded record removal | `base_key` | `workflows/bootstrap.md:982` |
| Exit-status mapping | `exit` | `workflows/bootstrap.md:998` |

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | NOT APPLICABLE | The block violates SRP: it keeps the responsibilities of the table above, and the base revision already mixed them. This change adds the record removal inside the ready-record responsibility | `base_key` at `workflows/bootstrap.md:982`; open finding, accepted in D9 |
| OCP | APPLIES | A new client destination is a table row plus one call, and the helpers are not edited | `link_one` at `workflows/bootstrap.md:974` adds the Claude Code commands destination |
| LSP | NOT APPLICABLE | The two link helpers take their arguments in a different order and neither substitutes the other | `relink_projection` at `workflows/bootstrap.md:932` |
| ISP | NOT APPLICABLE | No unit in scope exposes a consumer-facing type or port | The change adds shell tests and a documentation check |
| DIP | APPLIES | `workflows/bootstrap.md` is the composition root of the client links: it stages and publishes the catalogs, binds each destination to a repository path or projection, and writes the record | `link_one` at `workflows/bootstrap.md:968` opens the bindings; `references/portability.md` points at the table instead of repeating the list |

## Deviations

This record cites `workflows/bootstrap.md`, `workflows/system-validation.md`,
`references/portability.md`, and `AGENTS.md`. None of them is a JSON contract, so
no contract field is compared. The deviations are:

1. Codex receives no command or Skill link, against "whatever client" in the
   requirement (D1, D3).
2. The link set grows from ten calls to eleven. `references/portability.md`
   repeated OpenCode links in a shell snippet; it now points at the table.
3. The ready record key changes from `.v2` to `.v3`, and superseded records of
   the same repository are removed (D6, D7).
4. Against the base revision the shell block changes in these points: the Claude
   Code `commands` call, the `.v3` record key, the removal of superseded records,
   the zsh emulation line, the old-target messages, and the two guards of D16. The
   proposal approved before the corrections had planned no further block change.

## Evidence

- V3.29 ran on macOS on 2026-11-30 in temporary directories and passed when run
  with `sh`, `bash`, and zsh: first run exit 0 with 44 `PASS`, no `FAIL`, eleven
  links with their targets, and the first-run line going from `missing` to
  `ready`; the first run under `bash`, zsh, and `eval` inside zsh with the same
  result; a rerun that kept the ledger row and replaced the catalog; two
  superseded records removed; a failed rerun exit 1; repair exit 0; refusal exit
  1; foreign directory exit 1; a failed publication exit 1 with the `agents`
  destinations unchanged; a projection directory kept; the manual command under
  `sh` and an interactive zsh with eleven links; and twelve of twelve mutation
  controls detected.
- An earlier form of the test failed against the block without the zsh line in the
  zsh runs (exit 1) and in the old-target assertions.
- The block with the zsh line also ran with `eval` through the zsh shell tool of
  the session below, in a temporary HOME and state root, before the D16 guards:
  exit 0, 44 `PASS`, no `FAIL`, eleven links.
- V3.28 passed: the §6.8 block reports eleven destinations, and the block without
  its call prints nothing. V3.30 passed, and reports each changed copy of the
  project creation rule.
- Claude Code discovery: in the session above the 16 command names of that moment,
  the 34 Skill names, and the 12 agent definitions were listed, and its first tool
  call ran the first-run line, which printed `ready`. After the rename the same
  session listed `save-checkpoint`. The `commands` link of that machine dates from
  2026-11-27, so this shows that the destination is read, not that the current
  block created it.
- OpenCode discovery: on 2026-11-30, `opencode` v2.3.2 ran as a private
  `opencode serve` in an isolated HOME prepared by the block, and
  `opencode api get` for commands, Skills, and agents, from an empty folder,
  listed the 16 command names, the 34 Skill names, and the 12 agent definitions.
  A project-level command and Skill were the positive control. The Skills arrived
  through the Claude Code Skill destination. It is an observation, not a versioned
  test.
- Open findings from the third independent audit, both present in the base
  revision: a regular file at a stable projection path is replaced, and a checkout
  without `skills/` passes and leaves that Skill link broken.
- `NOT VERIFIED`: discovery in Codex; the first-run check in OpenCode and Codex;
  the path where the record is missing and a client's agent runs the block (D8);
  Linux; and Windows.

Dated note, 2026-12-23: record 0018 makes the link `$HOME/.claude/AGENTS.md` conditional, because it loaded the shared instructions
a second time. The other ten destinations of this record do not change.
