---
description: Read-only audit of ai-engineering structure, client discovery and configuration, policy consistency, and provider status.
agent: orchestrator
---

Run the System Validation Workflow:

`workflows/system-validation.md`

Resolve the canonical system root first.

Use read-only filesystem and Git inspection.

Run the executable checks first, with the command in the Run section of
`workflows/system-validation-runner.md` from the canonical root. Its exit
status decides them: report each `LIMIT` line as `NOT VERIFIED` with its
declared reason, and read and judge each `REVIEW` block. Then run the 6.1 URL
check online by reading its block; a `403` or `000` line is `NOT VERIFIED` with
its URL.

Check that required files exist, references resolve, Skills are not
duplicated, command agents exist, and PR/review restrictions remain
consistent.

For every client, inspect the actual global configuration instead of assuming
the repository's setup instructions have already been applied.

Use shell commands only when necessary and request permission when
the client requires it.

Do not print credentials or secret values.

Do not install tools, change configuration, create links, modify files,
create commits, or access remote write operations.

Return a concise report with PASS, WARN, FAIL, or NOT VERIFIED for each
check.

Recommend corrective changes without applying them.