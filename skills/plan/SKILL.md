---
name: plan
description: Turn a settled spec into vertical goals with real file paths, symbols, and verification commands. Use after scope is clear and before editing code. Do NOT use for scoping (define), coding (build), running checks (verify), auditing diffs (review), or merging (ship).
---

# Plan

Convert a confirmed spec into an actionable, token-efficient implementation plan grounded in the real codebase.

## Goals

- Cite real file paths, symbols, and conventions verified from the codebase.
- Structure work as **correlated vertical goals** (each independently verifiable) with exact target files, interfaces, and verification commands.
- Get explicit user approval before entering Build.

## Process

1. **Inspect the codebase first.** Read the relevant files, types, tests, and conventions. Never guess paths or symbol names.
2. **Slice into vertical goals.** Read [references/to-tickets.md](references/to-tickets.md) to break the spec into vertical tracer-bullet goals with explicit dependency order (or expand-contract batches for wide refactors).
3. **Detail exact targets and checks.** Read [references/writing-plans.md](references/writing-plans.md) to specify exact files to create/modify, key interfaces/contracts, failure modes to test, and exact verification commands per goal.
4. **Self-review the plan.** Check spec coverage, symbol consistency across goals, and proportion (the plan must state decisions, not transcribe the full implementation).
5. **Present and wait for approval.** Recommend inline execution (tightly coupled goals) or subagent dispatch (2+ independent goals) and wait for the user's go-ahead.

## Boundaries

- Do not edit application code in this stage.
- Do not enter Build without user approval of the plan.
