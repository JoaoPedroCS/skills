---
name: init-repo
description: Bootstrap a repository with docs/workflow/ and a lean root AGENTS.md for the six-stage workflow. Explicit-only: only use when explicitly invoked by the user.
---

# Init Repo

Bootstrap a project repository for the global `Define -> Plan -> Build -> Verify -> Review -> Ship` workflow without auto-loading workflow docs on every session.

## Rules

- Inspect before proposing. Never guess paths, runtimes, or scripts.
- Never overwrite an existing `AGENTS.md`, `CLAUDE.md`, or `docs/` directory; propose a minimal diff instead.
- Never duplicate global style or workflow rules into the project `AGENTS.md` (they already live in `~/.agents/AGENTS.md` and global skills).
- Never create `README.md` or template files inside `docs/workflow/` unless asked.

## Process

### 1. Inspect the repository

Read existing `AGENTS.md`, `CLAUDE.md`, `README.md`, `docs/`, package manifests, lockfiles, CI configs, test/lint/build scripts, and the Git default branch name. Collect only verified facts:

- If the repo already has equivalent folders (`adr/`, `docs/decisions/`, `rfcs/`, `specs/`), point `AGENTS.md` to those existing paths instead of creating parallel folders under `docs/workflow/`.
- If the repo is greenfield or empty (no manifests or `README.md`), do not invent placeholder prose; ask the user for a 1-2 line project summary and intended stack in Step 4.

### 2. Plan the `docs/workflow/` layout

Create one numbered folder per stage:

- `docs/workflow/01-define/.gitkeep` - Define specs (`YYYY-MM-DD-<slug>.md`): What & Why, goals, non-goals, acceptance criteria.
- `docs/workflow/02-plan/.gitkeep` - Plan docs (`YYYY-MM-DD-<slug>.md`): correlated vertical goals, exact target files, and verify commands.
- `docs/workflow/03-build/.gitkeep` - Build notes and implementation records.
- `docs/workflow/04-verify/.gitkeep` - Verification logs and check records.
- `docs/workflow/05-review/.gitkeep` - Review findings and audit notes.
- `docs/workflow/06-ship/.gitkeep` - Ship summaries, "As built" notes, and post-ship lessons.

### 3. Draft a lean root `AGENTS.md`

Keep it under 50 lines with five sections built strictly from verified repo facts:

- **Project:** 1-2 line summary of what the repository does.
- **Stack & Layout:** Real key directories, runtime, and tooling.
- **Commands:** Exact install, dev, test, typecheck, lint, and build commands from manifests/configs. Mark missing ones `unconfigured`; never invent commands.
- **Repo Rules:** Project-specific constraints or gotchas only (omit if none). Record the default branch name here if it is not `main`.
- **Workflow Docs:** Lazy-loaded pointers only (no `@import`). Include:
  - `Workflow: Uses the 6-stage Define -> Plan -> Build -> Verify -> Review -> Ship loop.`
  - Plain bullets for `docs/workflow/01-define/`, `docs/workflow/02-plan/`, `docs/workflow/03-build/`, `docs/workflow/04-verify/`, `docs/workflow/05-review/`, and `docs/workflow/06-ship/` (or existing equivalent paths found in Step 1).
  - `Do not preload these folders; open only the specific file relevant to the current task or area.`

If `CLAUDE.md` does not exist, recommend a 1-line `CLAUDE.md` containing `@AGENTS.md` as the default so Claude Code stays in sync with zero duplication (use a symlink only if explicitly requested, since symlinks break on Windows/WSL or when `core.symlinks` is `false`).

### 4. Confirm, write, and hand off

1. Present the proposed directory tree, the `AGENTS.md` draft (or diff), and the optional questions (`CLAUDE.md` pointer, plus project summary and intended stack if the repo is empty/greenfield).
2. Wait for approval before creating or modifying any file.
3. Apply the approved changes, print the created tree, and note that the repository is ready for `Define`.

## Optional Inline Templates

Reference only; write into `docs/workflow/` only if requested.

### Spec (`docs/workflow/01-define/YYYY-MM-DD-<slug>.md`)

```markdown
# <Title> (YYYY-MM-DD)

## What & Why
<Problem and desired outcome.>

## Goals / Non-Goals
- Goal: <in scope>
- Non-Goal: <out of scope>

## Acceptance Criteria
- [ ] <verifiable outcome>

## As Built
<Added on Ship if anything diverged.>
```

### Plan (`docs/workflow/02-plan/YYYY-MM-DD-<slug>.md`)

```markdown
# Plan: <Title> (YYYY-MM-DD)
Spec: docs/workflow/01-define/YYYY-MM-DD-<slug>.md

## Goal 1: <vertical slice>
- Files: `path/to/file`
- Changes: <minimal concrete change>
- Verify: `<exact command>`

## Goal 2: <vertical slice>
- Depends on: Goal 1 (optional)
- Files: `path/to/file`
- Changes: <minimal concrete change>
- Verify: `<exact command>`
```
