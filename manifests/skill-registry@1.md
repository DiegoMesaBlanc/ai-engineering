---
id: skill-registry@1
schemaVersion: 1
source: skills/*/SKILL.md
enumeratedOn: "2026-11-23"
skillCount: 34
---

# Skill registry: skill-registry@1

Inventory of the 34 skills in `skills/` and their routing targets. A target is
either a subagent that loads the skill on demand, the `coder` primary
implementation surface, or `root` when the orchestrator keeps it. A target is
the orchestrator's default route, not an ownership lock:
`references/team-execution-protocol.md` lets any function subagent load a skill
named in its own `context.skills` allowlist (the ceiling of that agent). Audit defaults point to
`external-auditor`; implementation defaults to `coder`; PR content defaults to
`writer-pr`, and PR review defaults to `reviewer-pr`. This registry is data,
not executable behavior: the orchestrator reads it to decide delegation and
never loads the whole catalog eagerly.

The path of every row is `skills/<id>/SKILL.md`.

## Registry

| id | target | flags |
|---|---|---|
| accessibility | subagent:external-auditor | audit default; `reviewer` loads via allowlist |
| api-contract-design | subagent:architect | |
| architecture-advisor | root | `architect` and `explore` load via allowlist |
| best-practices | subagent:external-auditor | audit default; `implementer` loads via allowlist |
| complexity-advisor | root | |
| context-compression | root | `implementer` loads via allowlist |
| core-web-vitals | subagent:external-auditor | audit default; `reviewer` loads via allowlist |
| database-engineering | subagent:architect | |
| dependency-management | root | `planner` loads via allowlist |
| design-analysis | subagent:architect | |
| devops-engineering | subagent:implementer | |
| discovery | root | |
| engineering-baseline | root | |
| engineering-review | subagent:reviewer-pr | PR review default; `reviewer` loads via allowlist |
| frontend-design | subagent:implementer | |
| git-workflow | coder | the dispatching surface owns git |
| implementation-recipes | coder | required for code changes |
| internationalization | subagent:implementer | |
| knowledge-graph | root | |
| mobile-engineering | subagent:implementer | |
| performance | subagent:external-auditor | audit default; `reviewer` loads via allowlist |
| project-analysis | root | |
| pull-request | subagent:writer-pr | PR content default |
| replica | coder | a workflow run through `task-to-code` |
| repository-strategy | root | `architect` loads via allowlist |
| review-memory | subagent:reviewer-pr | PR review default |
| security-review | subagent:external-auditor | audit default; `reviewer` loads via allowlist |
| seo | subagent:external-auditor | audit default; `reviewer` loads via allowlist |
| stack-detection | root | |
| task-context | root | |
| test-driven-development | subagent:implementer | |
| testing-strategy | subagent:external-auditor | independent gate audit default; `verifier` loads via allowlist |
| ui-ux-design | subagent:implementer | |
| vulnerability-catalog | subagent:external-auditor | audit default; `reviewer` loads via allowlist |

## Maintenance

When a skill is added or removed, update this table and `skillCount` in the
frontmatter, then verify that the ids match the directories on disk exactly —
no missing and no extra entries. Enumerated on 2026-11-23 from
`find skills -mindepth 1 -maxdepth 1 -type d | wc -l`, which returned 34.
