# 0017. Package checks: peer dependencies as npm installs them, published entries, and three checks in the sweep

**Status:** accepted; committed in `3165041`.
**Scope:** `AGENTS.md` (M-49, M-121), `references/mandatory-rules.md` (the same rows), `references/audit-pass-criteria.md` (the
dead-export criterion), `references/system-workflow-regression-matrix.md` (R-89, R-113, R-194, R-222),
`workflows/output-compliance.md` (`DEAD-EXPORT-001`, the package checks, and `project_safety_sweep`),
`workflows/system-validation.md` (V2.66, V2.97), the moved line citations of earlier records, and this record.
**Base:** `300a769` on `main`, stacked on an uncommitted change that records the live measurements.

## Context

The live measurements of record 0013 found three defects:

1. M-121 said that npm does not install peer dependencies. npm 7 and later install them unless `legacy-peer-deps` is on, so
   `PKG-PEER-001` reported correct libraries.
2. `DEAD-EXPORT-001` did not read the `exports` field of a package manifest, so it reported the public entry points of a library as dead.
3. The four package checks of M-121 were defined, and the sweep called none of them.

## Evidence

- npm 11.19.1, local run: an application depends on a local library that has only a peer dependency. With
  `--legacy-peer-deps=false` the lockfile holds the peer; with `=true` it does not.
- npm 11.19.1, run by the reviewer of round 1: npm ignores the `.npmrc` of a workspace member, and a nested package that is
  not a member does not inherit the root file.
- TypeScript 5.9.3, local run with `rewriteRelativeImportExtensions`: a consumer type-checks correctly against a published
  declaration that names `./money.ts`, under NodeNext and Bundler, with `skipLibCheck` on and off. Other versions and
  `allowImportingTsExtensions` were not tested.

## Decision

1. M-121 asks a repository whose npm configuration file turns `legacy-peer-deps` on to declare each required peer also in `dependencies` or
   `devDependencies`. The clause protects a fresh checkout, not a consumer. `PKG-PEER-001` reads the `.npmrc` that npm reads.
2. A name that the `exports` of a package that is not private publishes, directly or through relative re-exports, is not a dead
   export. The exception is in the texts of M-49 that the Scope names.
3. The sweep calls `pkg_peer_check`, `verify_gen_check`, and `ws_root_check`. `pkg_dts_check` stays a reviewer check, because
   its defect did not reproduce in the configuration tested.
4. Before it was connected, `VERIFY-GEN-001` was corrected: it follows the called scripts and the install hooks, it reads
   `generate` as a whole word and not in the name of a document generator, and it does not apply to a repository with no `verify` script. `WS-ROOT-001` skips a config at the
   workspace root and an expression that climbs from `__dirname`.
5. A manifest that cannot be read is reported on stderr, which the sweep prints as `NOT VERIFIED SWEEP:`.

## Review of the design (M-99)

- Round 1 of 3 (fresh `external-auditor`): `BLOCKED`, two P1. The exception was missing from the rule text, and three checks were
  proposed where the request named four. Disposition: the five surfaces were added, and the user decided (T2).
- Round 2 of 3 (another fresh `external-auditor`): `PASS`, no P1, seven P2, six P3. The seven P2 were applied: re-exports are
  followed, the origin of a finding is stated, a missing `verify` script is not a violation, the install hooks are read, an
  unreadable manifest has its own outcome, `WS-ROOT-001` was narrowed, and R-113 and the test-only rule carry the exception.
  These changes are `not independently re-verified` by the design review (M-135).

## Audit of the change (M-122)

- Round 1 of 3 (fresh `external-auditor`): `FAIL`, no P0, no P1, six P2. Three were detections that the change had lost:
  generators inside parentheses, paths, or hyphenated names; fixed roots followed by a type assertion or an operator; and
  workspace members in a folder named `build` or `coverage`. The others were a trailing comment in a re-export list, a namespace
  re-export that published too much, and a historical citation of record 0006 that was rewritten. Each was corrected with a
  fixture in V2.66 or V2.97, except the citation, which was restored.

## Decision quotes

Verbatim, each in the turn right after the question named (2026-12-23):

- T1, to the question that asked to correct both errors and then connect the four package checks to the sweep: "Aprobado siempre
  y cuando sean mejoras para el proyecto y no dañe nada".
- T2, to "¿Apruebas añadir `references/audit-pass-criteria.md`, `references/system-workflow-regression-matrix.md` y
  `docs/decisions/` a los archivos que puedo cambiar, y conectar solo tres comprobaciones al barrido, dejando fuera
  `PKG-DTS-001`?": "Aprobado siempre y cuando sean mejoras para el proyecto y no dañe nada".

## Patterns

Design patterns: 0 selected. Forces inspected: varying detectors behind one wrapper, which `sweep_run` already covers (record
0012), and a varying source of configuration, which is one branch in one function. Rejected, no evidence: Strategy for each
package manager (only npm is read).

## SOLID

| Principle | Status | Unit or mechanism | Evidence or reason |
|---|---|---|---|
| SRP | APPLIES | `published_name` answers whether a package publishes a name | `workflows/output-compliance.md:975` |
| SRP | APPLIES | `dead_export_check` keeps the search for consumers and the report | `workflows/output-compliance.md:1074` |
| SRP | APPLIES | `verify_commands` lists the commands; `verify_gen_check` compares and reports | `workflows/output-compliance.md:4957`, `workflows/output-compliance.md:4983` |
| OCP | APPLIES | a check such as `pkg_peer_check` joins the sweep as one line and changes no other line | `workflows/output-compliance.md:1677` |
| LSP | NOT APPLICABLE | no types | POSIX shell functions in Markdown |
| ISP | NOT APPLICABLE | no interfaces | POSIX shell functions in Markdown |
| DIP | NOT APPLICABLE | no module graph and no composition root | POSIX shell functions in Markdown |

## Deviations

- The request named four checks, and three are connected (T2).
- The statement of the first design that only `exports` naming source files is covered was replaced: a source entry that
  re-exports a name is followed too.

## Limits and residual risks

- A library whose `exports` name build output (`./dist/index.js`), a common shape, still gets a false `DEAD-EXPORT-001`, because
  build output is not mapped to its source.
- The other limits of each check are stated beside it in `workflows/output-compliance.md`.
- Nothing was run on a real project; the evidence is the fixtures and mutations of V2.66 and V2.97.
