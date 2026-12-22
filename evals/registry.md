# Skill Eval Registry

This registry states the eval status of every Skill in `skills/`. It is checked by `skill_eval_check` in `workflows/output-compliance.md`, and the order for a new Skill is in the section "Skill Gate (M-138)" of `workflows/self-learning.md`. A Skill is a directory `skills/<name>/` that holds a `SKILL.md`.

The 34 Skills that exist at the commit in the `since` column are legacy: they are `unmeasured`, none is disabled, and changing one needs no eval. A new Skill gets a row with `legacy` and `since` equal to `-`, status `passed`, a specification `evals/skills/<name>.md`, a result id, and a date.

| skill | status | legacy | since | spec | result | date |
|---|---|---|---|---|---|---|
| accessibility | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| api-contract-design | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| architecture-advisor | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| best-practices | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| complexity-advisor | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| context-compression | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| core-web-vitals | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| database-engineering | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| dependency-management | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| design-analysis | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| devops-engineering | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| discovery | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| engineering-baseline | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| engineering-review | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| frontend-design | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| git-workflow | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| implementation-recipes | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| internationalization | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| knowledge-graph | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| mobile-engineering | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| performance | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| project-analysis | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| pull-request | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| replica | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| repository-strategy | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| review-memory | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| security-review | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| seo | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| stack-detection | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| task-context | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| test-driven-development | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| testing-strategy | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| ui-ux-design | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
| vulnerability-catalog | unmeasured | yes | a4cd839ff7449474f48e59543c3901659fea72f1 | - | - | - |
