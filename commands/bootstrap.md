---
description: Prepare this machine for ai-engineering on macOS, Linux, or Windows (Git Bash): detect the operating system, verify the tools, create the local state root, and create the client links that expose commands, Skills, agents, and shared instructions; a working link or file it does not own is kept, and a broken link at a destination is repaired with its old target printed, except an agents destination whose projection does not exist.
agent: orchestrator
---

Run the Bootstrap Workflow:

`workflows/bootstrap.md`

Read the fenced block in "The block" of that workflow and run it as one shell
call from the repository root. Report its output as printed.

The block creates only the links listed in `workflows/bootstrap.md`. It keeps a
working link or a file it does not own, and it repairs a broken link, printing its
old target. It removes the second Claude Code instructions link, as "Single load in
Claude Code" in that workflow describes. It does not change an `agents` destination whose projection does not
exist. It keeps the Claude Code Skill destination a real directory with one link
per Skill, as "Skill directory" in that workflow describes. Do not install tools; report the
install command the block prints.

The first-run rule is First Run on This Machine in AGENTS.md (M-120).
