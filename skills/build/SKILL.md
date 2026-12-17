---
name: build
description: Implement an approved plan in an isolated branch or worktree with clean, scoped code. Use when executing approved goals or coding a defined task. Do NOT use for scoping (define), planning (plan), final checks (verify), diff audits (review), or merging (ship).
---

# Build

Execute the approved plan cleanly in an isolated workspace without drifting beyond scope.

## Goals

- Keep `main` clean by working on a dedicated branch or git worktree.
- Implement each vertical goal cleanly, matching codebase conventions and keeping tests green.
- Let code speak for itself through clear naming, structure, and types—never add comments to excuse or narrate logic.

## Process

1. **Isolate the workspace.** Read [references/using-git-worktrees.md](references/using-git-worktrees.md) to verify you are off `main` (prefer a linked worktree or dedicated branch) and confirm a clean baseline before editing.
2. **Choose execution mode:**
   - **Tightly coupled edits or 1 goal:** Execute inline in the current context so shared state stays coherent and token spend stays low.
   - **2+ independent goals:** Read [references/subagent-dispatch.md](references/subagent-dispatch.md) and dispatch a fresh subagent per independent goal with a tight brief.
3. **Implement goal by goal.** Follow the plan's file targets, interfaces, and tests. Commit logically after each verified goal.
4. **Hand off to Verify.** Once all planned goals are implemented, move to Verify before claiming completion.

## Boundaries

- Do not edit files outside the approved plan's scope unless a real blocker requires it (note any ruling clearly).
- Do not skip tests or leave debug leftovers, dead code, or explanatory comment clutter.
- Do not claim the work is done or passing here—that requires Verify.
