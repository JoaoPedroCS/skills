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
   - For a bug fix, identify the rule the code violated and enforce it across affected fields, branches, and sibling entrypoints. When a helper's assumptions or errors change, trace every caller.
   - Close defect classes, not point sites: grep siblings; if a class recurs twice, unify the type/wrapper/state-machine or add an AST/contract gate instead of another local guard.
   - For atomic updates, stage fallible work before mutation where possible. Protect against callbacks that invalidate state. If using an undo log, record the old value before a setter can mutate it and raise.
   - If a caller or test must rewrite private state to use an API, check the API contract. Fix the owning interface when in scope. Never repair store/private state mid-flow in UI/E2E tests.
   - Check version-sensitive behavior against the installed runtime or SDK headers, types, or matching documentation. Limit fallback to the agreed failures and surface unexpected errors.
   - On measured hot paths, check for repeated validation, dispatch, and allocation across wrappers. Compare against the planned baseline.
4. **Hand off to Verify.** Once all planned goals are implemented, move to Verify before claiming completion.

## Boundaries

- Do not edit files outside the approved plan's scope unless a real blocker requires it (note any ruling clearly).
- Do not skip tests or leave debug leftovers, dead code, or explanatory comment clutter.
- Do not claim the work is done or passing here—that requires Verify.
