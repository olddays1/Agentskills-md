# Agentskills-md

Lightweight `CLAUDE.md` templates and reusable agent skills designed for fast, zero-bloat local development workflows.

## Why this exists
Most existing prompt frameworks and agent setups add unnecessary abstraction layers and heavy dependencies. This repository provides clean, drop-in Markdown rules and focused task skills that work out of the box with Claude Code and local CLI environments.

## Included Files
* `templates/CLAUDE.md` — Base project rules, coding conventions, and token-saving guidelines.
* `skills/bug-hunter.md` — Focused root-cause debugging and edge-case verification workflow.
* `skills/refactor-clean.md` — Safe code cleanup and dependency reduction instructions.

## Quick Setup
Copy the template or skill file directly into your project's `.claude/` directory:

```bash
mkdir -p .claude/skills
cp templates/CLAUDE.md ./CLAUDE.md
cp skills/bug-hunter.md .claude/skills/
