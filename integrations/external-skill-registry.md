# External Skill Registry

## Purpose

Record the source, license, revision, local path, and adaptation status of
each external Skill used by the AI Engineering System.

## 1. Frontend Design

- Name: frontend-design
- Repository: https://github.com/anthropics/skills
- Source path: skills/frontend-design/
- Local path: skills/frontend-design/
- License: Apache-2.0
- License file: LICENSE.txt
- Upstream commit: dbd4588f9e1033efb41dad4bef2f7947c8993d44
- Revision verification: SKILL.md and LICENSE.txt were recorded as a
  byte-identical match against the upstream revision on 2026-10-09. That
  record no longer holds for SKILL.md after the local addition below;
  LICENSE.txt is unchanged.
- Local modifications: added a pointer to the adapted reference
  `references/visual-rhythm.md` in the design-principles section
  (`skills/frontend-design/SKILL.md:32`, 2026-11-19). No upstream file was
  copied; the added rules come from unslop under CC BY 4.0 (section 11).

## 2. Test-Driven Development

- Name: test-driven-development
- Repository: https://github.com/obra/superpowers
- Source path: skills/test-driven-development/
- Local path: skills/test-driven-development/
- License: MIT
- License file: LICENSE-MIT.txt
- Required supporting file: writing-good-tests.md
- Upstream commit: 8ca22dba9a94f28898bbce59f2537ff4d87c747d
- Revision verification: writing-good-tests.md and LICENSE-MIT.txt are
  byte-identical to the recorded upstream revision, confirmed 2026-10-09.
  License-MIT.txt matches the upstream MIT LICENSE at the repository root.
  SKILL.md was locally adapted for language-neutral applicability and
  Engineering System policy alignment, so it differs from the upstream
  revision.
- Local modifications: language-neutral applicability and compatibility
  with Engineering System policies

## 3. Accessibility

- Name: accessibility
- Repository: https://github.com/addyosmani/web-quality-skills
- Source path: skills/accessibility/
- Local path: skills/accessibility/
- License: MIT
- License file: LICENSE.txt
- Required supporting files: references/WCAG.md, references/A11Y-PATTERNS.md
- Upstream commit: afa8da942115f2961fdbfa80807ea0b232ff6c00
- Revision verification: references/WCAG.md
  (SHA-256 16683e025e3833d931c9d880645d98a448827f97e10189b6c8f12c832e7a2361)
  and references/A11Y-PATTERNS.md
  (SHA-256 3f09b53cf8b79cdae0f5349b08e02f0527bfd9384e0b2a435b6942bf58489f7c)
  are byte-identical to the recorded upstream revision, confirmed 2026-10-17.
  LICENSE.txt matches the upstream MIT LICENSE at the repository root.
  SKILL.md was locally adapted, so it differs from the upstream revision.
- Local modifications: removed the reference to the upstream
  `web-quality-audit` orchestration Skill, which is intentionally not
  imported; no other content change

## 4. SEO

- Name: seo
- Repository: https://github.com/addyosmani/web-quality-skills
- Source path: skills/seo/
- Local path: skills/seo/
- License: MIT
- License file: LICENSE.txt
- Required supporting file: references/STRUCTURED-DATA.md
- Upstream commit: afa8da942115f2961fdbfa80807ea0b232ff6c00
- Revision verification: references/STRUCTURED-DATA.md
  (SHA-256 3e03876f41d223c89dfdbc0a0fe3668454e5d8819aad5379f4541fbf0bd67e17)
  is byte-identical to the recorded upstream revision, confirmed 2026-10-17.
  LICENSE.txt matches the upstream MIT LICENSE at the repository root.
  SKILL.md was locally adapted, so it differs from the upstream revision.
- Local modifications: removed the reference to the upstream
  `web-quality-audit` orchestration Skill (intentionally not imported) and
  added an "Applicability" section that gates SEO checks by application type

## 5. Performance

- Name: performance
- Repository: https://github.com/addyosmani/web-quality-skills
- Source path: skills/performance/
- Local path: skills/performance/
- License: MIT
- License file: LICENSE.txt
- Required supporting files: references/MEASUREMENT.md, references/RUM.md
- Upstream commit: afa8da942115f2961fdbfa80807ea0b232ff6c00
- Revision verification: references/MEASUREMENT.md
  (SHA-256 128f6f20c6c8fb55fcccd8b259cf680811022cf262dc55b03e9d623bcb555a99)
  and references/RUM.md
  (SHA-256 a2bdf660ecb23098afbadfb83254d39cef10c0da82938225f61271bad3f81b19)
  are byte-identical to the recorded upstream revision, confirmed 2026-10-17.
  LICENSE.txt matches the upstream MIT LICENSE at the repository root.
  SKILL.md was locally adapted, so it differs from the upstream revision.
- Local modifications: added a "Coverage and limits" section documenting the
  absence of a heap-profiling workflow and stating that memory leaks are not
  detected automatically

## 6. Core Web Vitals

- Name: core-web-vitals
- Repository: https://github.com/addyosmani/web-quality-skills
- Source path: skills/core-web-vitals/
- Local path: skills/core-web-vitals/
- License: MIT
- License file: LICENSE.txt
- Required supporting files: references/LCP.md, references/INP.md,
  references/CLS.md
- Upstream commit: afa8da942115f2961fdbfa80807ea0b232ff6c00
- Revision verification: references/LCP.md
  (SHA-256 522054d44b7a55409cbde511e8d365f7fa52399dd1e72b8d6b44a92ecddca81f),
  references/INP.md
  (SHA-256 7d40cf6053e9bb8a8a77e02da7c6b25aa8e6c1c092b48d8f9c8f30e9b25cf3a7),
  and references/CLS.md
  (SHA-256 80443fd588371b322a157b026811a3666677e70bb8568ca050b6b848e544a9eb)
  are byte-identical to the recorded upstream revision, confirmed 2026-10-17.
  LICENSE.txt matches the upstream MIT LICENSE at the repository root.
  SKILL.md was locally adapted, so it differs from the upstream revision.
- Local modifications: added an "Applicability" section that gates Core Web
  Vitals checks by application type

## 7. Best Practices

- Name: best-practices
- Repository: https://github.com/addyosmani/web-quality-skills
- Source path: skills/best-practices/
- Local path: skills/best-practices/
- License: MIT
- License file: LICENSE.txt
- Required supporting file: references/SECURITY.md
- Upstream commit: afa8da942115f2961fdbfa80807ea0b232ff6c00
- Revision verification: references/SECURITY.md
  (SHA-256 163af4a73070f21fa901938d246ca75e235c5221b114ce9149cbde9394303592)
  is byte-identical to the recorded upstream revision, confirmed 2026-10-17.
  LICENSE.txt matches the upstream MIT LICENSE at the repository root.
  SKILL.md was locally adapted, so it differs from the upstream revision.
- Local modifications: removed the reference to the upstream
  `web-quality-audit` orchestration Skill, which is intentionally not
  imported; no other content change

## 8. UI/UX Design (referenced, not copied)

- Name: ui-ux-pro-max (used through `skills/ui-ux-design/SKILL.md`)
- Repository: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- Integration mode: **referenced**. No file from the upstream repository is
  copied into this repository. The user installs the upstream skill in their
  own environment, pinned to the commit below.
- License: MIT (upstream LICENSE at the pinned commit). No license copy is
  needed because nothing is redistributed here.
- Upstream commit (pin): b7d5353e0130feb8c5574ef1251f8a1db1873ccb
  (commit date 2026-11-05)
- Local file: `skills/ui-ux-design/SKILL.md`, the only file of this skill.
- Local corrections: listed in the `Corrections` section of SKILL.md, each with
  its source. They apply to the upstream data whatever the installed version.
- Verification at the pin (2026-11-06):
  - Web stacks: React (3 rows checked, one incomplete), Next.js (4 rows checked,
    one missing security rule added), Tailwind (1 row checked). Other web stacks
    had version checks only. The per-row evidence is recorded in the corrections
    of SKILL.md and in the stage 4A report, not in repository files.
  - Mobile and desktop stacks: not verified.
- Update procedure: on demand only, see `Updating the pin (on demand)` in
  SKILL.md. Last check: 2026-11-06, upstream head identical to the pin, no
  changes since the pin.
- Scope: this procedure applies only to ui-ux-design. Other external skills
  keep their current integration mode and are not covered here.

## 9. Web Interface Guidelines (adapted into a reference)

- Name: web-interface-guidelines (rules only)
- Repository: https://github.com/vercel-labs/web-interface-guidelines
- Source path: command.md (the rules file of the Vercel Labs skill)
- Local path: skills/ui-ux-design/references/web-interface-checklist.md
- License: MIT, Copyright (c) 2025 Vercel Labs (LICENSE at the pinned commit)
- Integration mode: **adapted**. The rules are rewritten in stack-neutral form
  and conflicts are resolved in the file. Nothing is fetched at review time.
- Upstream commit (pin): 434b7f91364665f2f733b310ec54809bf8f37937 (2026-10-05)
- Revision verification: the pinned `command.md` is byte-identical to `main`
  (SHA-256 d246b026f4f29b5823a9cc857f9edf3d2507002e055e32040cadeaf3b38e0234),
  confirmed 2026-11-09.
- Local modifications: Title Case rejected in favour of sentence case; React
  examples translated to stack-neutral rules; overlapping accessibility rules
  left to `skills/accessibility/SKILL.md`.
- Update procedure: on request only, the same as the `ui-ux-design` pin.

## 10. Concepts Only (no file imported)

These sources were evaluated and only ideas were taken. No file, script, or
asset from them is in this repository, and nothing was installed.

- **taste-skill** (https://github.com/Leonxlnx/taste-skill, MIT). Adopted ideas:
  browser-based visual checks at fixed widths (320 px and others), the
  recorded-variety rule, and the layout checks in `skills/ui-ux-design`
  pre-delivery checklist. Not adopted: its scripts, hooks, photo downloads, and
  Chrome dependency. Installing it would be a dependency decision under
  `workflows/dependency-assessment.md`.
- **image-to-code** (https://github.com/nexu-io/open-design/tree/main/skills/image-to-code-skill,
  MIT). Adopted idea: the visual token extraction protocol in
  `skills/design-analysis/SKILL.md`. Not adopted: the mandatory image
  generation before implementation, because image generation runs only when
  the user asks for it and has a cost.
- **awesome-design-skills** (https://github.com/bergside/awesome-design-skills).
  Evaluated and discarded. Its catalog of predefined styles is the templated
  look that `skills/frontend-design` rejects, and its CLI writes into provider
  folders. Nothing adopted.

## 11. Unslop (adapted into a reference)

- Name: unslop
- Repository: https://github.com/heydamir/unslop
- Integration mode: **adapted**. Selected rules are rewritten in
  `skills/frontend-design/references/visual-rhythm.md`; no upstream file is
  copied and nothing is installed.
- License: CC BY 4.0, Damir Sokolovsky ([@heydamir](https://x.com/heydamir)).
  Attribution, license URL, pinned commit and local changes are recorded in the
  adapted file.
- Upstream commit (pin): 620163eedb3529d9cd23a3994ed8d287d06f760d
- Pin verification: 2026-11-19, `git ls-remote https://github.com/heydamir/unslop refs/heads/main` returned the pinned SHA.
- Local file: skills/frontend-design/references/visual-rhythm.md
- Local modifications: symmetry and rhythm redlines rewritten as stack-neutral
  checks; ordered audit, direction and nine passes retained; scripts, story
  video, image generation, numeric token tables and RTL rules removed (RTL is
  owned by `skills/internationalization/SKILL.md`).
- Update procedure: on request only; compare the pin with upstream head,
  review changed rules against AGENTS.md, then update the file and this entry.

## 12. Replica Skill (policy and artifact shapes adapted)

- Name: replica-skill (used through `skills/replica/SKILL.md`)
- Repository: https://github.com/Jakeschincariol/replica-skill
- Integration mode: **adapted**. Policy and artifact shapes are rewritten in a
  local Skill; no upstream file, Python tool or template is copied. The
  upstream pack is optional and is not installed by this system.
- License: MIT, Copyright (c) 2026 Jake Schincariol (upstream LICENSE at the
  pinned commit). No license copy is needed here because no upstream file is
  redistributed; attribution is in SKILL.md.
- Upstream commit (pin): 77c9436fb3d18c3d58169efb8caf4fe906b0dc51
- Pin verification: 2026-11-19, `git ls-remote https://github.com/Jakeschincariol/replica-skill refs/heads/main` returned the pinned SHA.
- Local file: skills/replica/SKILL.md
- Local modifications: clean-room rules, recon map, feature matrix, per-screen
  definition of done and parity procedure rewritten to fit the canonical
  `workflows/task-to-code.md` and this system's approval gates. The upstream
  business, deployment and Python-tool skills were not adopted.
- Update procedure: on request only; same comparison and conflict review as
  the other registered sources.

## Not Imported from This Repository

- `web-quality-audit` (Skill and `scripts/analyze.sh`): intentionally not
  imported. The Engineering System does not add a second orchestration Skill
  or an unaudited shell script. Its cross-Skill audit role is covered by the
  existing internal workflows and by referencing the five imported Skills.

## 13. rsc-harness (source of formats, not installed)

- Name: rsc-harness (npm package @ericrisco/rsc)
- Repository: https://github.com/ericrisco/rsc-harness
- Integration mode: **source of ideas and formats**. No upstream file is copied
  and nothing is installed, here or in a target project. The decision is in
  `docs/decisions/0020-rsc-integration.md`. No format has been adapted yet; each
  adapted file is added to this entry when it is written.
- License: MIT, Copyright (c) 2026 Eric Risco (upstream LICENSE at the pinned
  commit). No license copy is needed while nothing is redistributed here.
- Version read: 5.1.1, published 2026-12-23
- Upstream commit (pin): 8b8d56fc341833a7b4e4a4903294b323eb77dd7c
- Package integrity: sha512-71n8iqMwduE08FHQDQJtjPcYnM5isY5a9OMgtTmHanMH+hOuK+xc8vYXxAPz5KVsyn0B9FvXNIZ+vT/qO6UfRg==
- Pin verification: 2026-12-23, the SHA-512 of the package equals the registry
  value, and its 1840 files are identical to the pinned commit (`diff -rq`). It
  was read, not installed or run.
- Update procedure: on request only; compare the pin with upstream head, review
  the changed formats against AGENTS.md, then update this entry.

## Verification Rules

Each upstream commit identifies a specific baseline revision.

Record the full commit SHA used for verification.

Do not claim that it was the original import revision unless evidence
establishes that fact.

For unchanged upstream files, verify content against the recorded revision.

For adapted files:

- preserve the upstream source reference
- document all intentional local changes
- retain upstream license notices
- verify required supporting files
- ensure the adapted instructions do not conflict with AGENTS.md

Never invent a source revision.

Do not automatically overwrite local adaptations during updates.

External Skills must follow the Engineering System's workspace safety,
minimal-effective-architecture, security, and testing policies.

Do not consider End-to-End validation ready while an external Skill is
missing, its provenance is unverified, or active instructions conflict
with system policies.
