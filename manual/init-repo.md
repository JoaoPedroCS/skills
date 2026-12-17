---
name: init-repo
description: Only use when explicitly invoked by the user or cited by name. Bootstrap a repository with docs/workflow/ and a lean root AGENTS.md for the six-stage workflow.
---

# Init Repo

Bootstrap a project repository for the global `Define -> Plan -> Build -> Verify -> Review -> Ship` workflow without auto-loading workflow docs on every session.

## Rules

- Inspect before proposing. Never guess paths, runtimes, or scripts.
- Never overwrite an existing `AGENTS.md`, `CLAUDE.md`, or `docs/` directory; propose a minimal diff instead.
- Never duplicate global style or workflow rules into the project `AGENTS.md` (they already live in `~/.agents/AGENTS.md` and global skills).
- Never create `README.md` or template files inside `docs/workflow/` unless asked.
- Never create `build/`, `verify/`, `ship/`, or `archive/` subfolders inside `docs/workflow/` (Build lives in Git commits/branches, Verify in fresh test/CI output, Ship in PR descriptions/tags, and Git history is the archive after Ship deletes completed plan/review files).

## Process

### 1. Inspect the repository

Read existing `AGENTS.md`, `CLAUDE.md`, `README.md`, `docs/`, package manifests, lockfiles, CI configs, test/lint/build scripts, and the Git default branch name. Collect only verified facts:

- If the repo already has equivalent folders (`adr/`, `docs/decisions/`, `rfcs/`, `specs/`), point `AGENTS.md` to those existing paths instead of creating parallel folders under `docs/workflow/`.
- If the repo is greenfield or empty (no manifests or `README.md`), do not invent placeholder prose; ask the user for a 1-2 line project summary and intended stack in Step 4.

### 2. Plan the `docs/workflow/` layout

Create three core folders:

- `docs/workflow/define/.gitkeep` - New ideas and specs (`YYYY-MM-DD-<slug>.md`): What & Why, goals, non-goals, acceptance criteria, and an "As built" note added on Ship.
- `docs/workflow/plans/.gitkeep` - Active or alternate plans (`YYYY-MM-DD-<slug>-v1.md`, `-v2.md`): include `Status: draft | active | superseded | done` near the top so agents never execute an outdated plan. On Ship (before merging), fold any lasting details into durable docs and delete `done` or `superseded` plan files for the shipped work.
- `docs/workflow/reviews/.gitkeep` - Diff, PR, or codebase review reports (`YYYY-MM-DD-<slug>-review.md`, `pr-<n>.md`, or `release-<ver>.md`). On Ship (before merging), fold any lasting notes into durable docs or the PR summary and delete resolved feature review files.

Ask if the user also wants optional `docs/workflow/adr/.gitkeep` for lasting technical decisions (`0001-<slug>.md`).

### 3. Draft a lean root `AGENTS.md`

Keep it under 50 lines with five sections built strictly from verified repo facts:

- **Project:** 1-2 line summary of what the repository does.
- **Stack & Layout:** Real key directories, runtime, and tooling.
- **Commands:** Exact install, dev, test, typecheck, lint, and build commands from manifests/configs. Mark missing ones `unconfigured`; never invent commands.
- **Repo Rules:** Project-specific constraints or gotchas only (omit if none). Record the default branch name here if it is not `main`.
- **Workflow Docs:** Lazy-loaded pointers only (no `@import`). Include:
  - `Workflow: Uses the 6-stage Define -> Plan -> Build -> Verify -> Review -> Ship loop.`
  - Plain bullets for `docs/workflow/define/`, `docs/workflow/plans/`, and `docs/workflow/reviews/` (plus `docs/workflow/adr/` if enabled, or existing equivalent paths found in Step 1).
  - `Do not preload these folders; open only the specific file relevant to the current task or area.`
  - `For plans, check the Status line and ignore superseded plans unless asked. On Ship (before merging), fold lasting details into durable docs and delete done/superseded plans and resolved review files for the shipped work.`

If `CLAUDE.md` does not exist, recommend a 1-line `CLAUDE.md` containing `@AGENTS.md` as the default so Claude Code stays in sync with zero duplication (use a symlink only if explicitly requested, since symlinks break on Windows/WSL or when `core.symlinks` is `false`).

### 4. Confirm, write, and hand off

1. Present the proposed directory tree, the `AGENTS.md` draft (or diff), and the optional questions (`docs/workflow/adr/.gitkeep`, `CLAUDE.md` pointer, plus project summary and intended stack if the repo is empty/greenfield).
2. Wait for approval before creating or modifying any file.
3. Apply the approved changes, print the created tree, and note that the repository is ready for `Define`.

## Optional Inline Templates

Reference only; write into `docs/workflow/` only if requested.

### Spec (`docs/workflow/define/YYYY-MM-DD-<slug>.md`)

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

### Plan (`docs/workflow/plans/YYYY-MM-DD-<slug>-v1.md`)

```markdown
# Plan: <Title> (YYYY-MM-DD)
Status: draft | active | superseded | done
Spec: docs/workflow/define/YYYY-MM-DD-<slug>.md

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

### Review (`docs/workflow/reviews/YYYY-MM-DD-<slug>-review.md`)

```markdown
# Review: <Title> (YYYY-MM-DD)

## Scope
- Diff: `<base>...HEAD` (or PR/release link)

## Must-fix
- `<file>:<line>` - <issue and required fix>

## Optional
- `<file>:<line>` - <suggestion>

## Out-of-scope notes
- <pre-existing issue noted without fixing>
```

### ADR (optional, `docs/workflow/adr/0001-<slug>.md`)

```markdown
# 0001: <Decision Title>
Status: proposed | accepted | superseded
Date: YYYY-MM-DD

## Context
<Problem and constraints driving the decision.>

## Decision
<Chosen approach and rationale.>

## Consequences
- <Trade-off, impact, or follow-up.>
```
