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
   - For shared behavior, trace callers and list the entrypoints that read, validate, preview, commit, or reset the affected state. Map each shared rule and intentional difference to a test.
   - For atomic changes, identify who owns staging, commit, rollback, and cleanup across layers. For deferred work, list what can change between creation and use and where each consumer checks freshness.
   - When implementations must agree, plan common inputs and expected results, including error behavior, conversions, and numeric limits where relevant.
   - Sibling table: every producer, consumer, listener, and restore path. 3+ sites sharing an invariant -> Goal 1 adds one shared primitive/type/machine. Split coupled goals colliding on the same core file.
2. **Slice into vertical goals.** Read [references/to-tickets.md](references/to-tickets.md) to break the spec into vertical tracer-bullet goals with explicit dependency order (or expand-contract batches for wide refactors).
3. **Detail exact targets and checks.** Read [references/writing-plans.md](references/writing-plans.md) to specify exact files to create/modify, key interfaces/contracts, failure modes to test, and exact verification commands per goal.
   - Adversarial test rows (not "add tests"): same-chunk bursts, paste vs key/release/repeat, mid-flight owner/session changes, failure+recovery, zero/narrow layout, cross-OS.
4. **Self-review the plan.** Check spec coverage, symbol consistency across goals, and proportion (the plan must state decisions, not transcribe the full implementation).
5. **Present and wait for approval.** Recommend inline execution (tightly coupled goals) or subagent dispatch (2+ independent goals) and wait for the user's go-ahead.

## Boundaries

- Do not edit application code in this stage.
- Do not enter Build without user approval of the plan.
