# Project Context
Add a brief overview of this project here — what it is, what problem it solves, and any high-level constraints or non-goals.

## Project Blueprint
Project-specific goals, architecture decisions, and domain knowledge live in `PROJECT_BLUEPRINT.md`.

**Every project must have a `PROJECT_BLUEPRINT.md`.** Create it at project start and keep it updated as understanding evolves. It should capture:
- What the project is and what problem it solves
- Key goals and success criteria
- Architecture and technology choices with rationale
- Domain concepts, glossary, and data models
- Non-goals and explicit constraints

## Phased Plan
The execution roadmap lives in `PHASED_PLAN.md`.

**Every project must have a `PHASED_PLAN.md`.** The agent is responsible for creating this file at project start and keeping it up to date throughout development. It should always reflect:
- Completed phases (with brief summary of what was done)
- Current phase: scope, acceptance criteria, and the immediate next step
- Upcoming phases (can be rough until closer)

Update `PHASED_PLAN.md` after every meaningful milestone — do not let it go stale.

# Environment Rules

- Use the `uv` environment <insert-project-name> for development, testing, and execution.
- If the environment does not exist, bootstrap with ...
- Any newly added library dependency must also be added to ...

# Agent Protocol
Keep files <~500 LOC; split/refactor as needed.
Commits: Conventional Commits (feat|fix|refactor|build|ci|chore|docs|style|perf|test).
Git commit message length should scale with the change scope:
- Small changes (few LOC, low complexity, 1-2 files): short subject only.
- Medium changes (moderate LOC/complexity, several files): clear subject + brief body.
- Large or complex changes (high LOC, high complexity, many files): detailed subject + structured body covering what changed and why.
Destructive ops forbidden unless explicit (reset --hard, clean, restore, rm, …).

# Critical Thinking
Fix root cause (not band-aid).
Unsure: read more code; if still stuck, ask w/ short options.
Conflicts: call out; pick safer path.
Unrecognized changes: assume other agent; keep going; focus your changes. If it causes issues, stop + ask user.
Leave breadcrumb notes in thread.
