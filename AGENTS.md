# Project Context
This repository is a personal collection of agent instructions, workflow rules, and skill files accumulated over time. Items are added here when discovered or useful, and promoted into permanent coding workflows once verified through use. There is no application code — the repo is purely configuration and documentation for AI agents.

## Repository Structure
```
AGENTS.md              ← this file; project-level agent instructions
main-AGENTS.md         ← reusable AGENTS.md template for new projects
AGENT-dump.md          ← raw dump of agent workflow patterns and heuristics
skills/                ← skill files, each teaching an agent a specific capability
```

## How This Repo Works
- **Dump first**: anything found online or from experience gets added here without ceremony.
- **Verify second**: items are tested in real projects before being trusted.
- **Promote third**: once verified, the item graduates into a permanent workflow (e.g. a Cursor rule, a skill installed globally, or merged into `main-AGENTS.md`).

Skills in `skills/` are standalone instruction files. Each describes a self-contained capability. When adding a new skill, place it as `skills/<skill-name>.md` (or a directory `skills/<skill-name>/` if it needs supporting files).

## Adding Content
- **New skill**: create `skills/<name>.md`. Include: purpose, when to use, step-by-step instructions, and an example.
- **Workflow pattern**: append to `AGENT-dump.md` under an appropriate section heading.
- **Template update**: edit `main-AGENTS.md` directly.

## No Build, No Environment
This repo has no code to run, no dependencies to install, and no tests. All changes are documentation edits only.

## Agent Protocol
- Commits: Conventional Commits (`docs` or `chore` type for almost everything here).
- Keep individual skill files focused and under ~300 lines.
- Do not restructure the repo layout without asking first.
