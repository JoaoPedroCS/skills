---
name: review
description: Audit the branch diff for correctness, regressions, style, and measurable performance waste. Report Must-fix and Optional findings before editing. Use after Verify passes and before Ship. Do NOT use for scoping (define), planning (plan), coding (build), verification (verify), or merging (ship).
---

# Review

Report-first audit of the branch diff before shipping.

## Strict Anti-Drift Boundary

Audit **ONLY** `git diff <base>...HEAD` (plus uncommitted changes if any) and code directly impacted by those edits. Never chase, diagnose, or fix unrelated pre-existing bugs elsewhere in the repo—at most add a 1-line `Out-of-scope note` at the bottom of the report.

## Goals

- Surface real defects, spaghetti code, AI slop, useless/excuse comments, and measurable performance waste with exact `file:line` references.
- Report findings **before editing any code** so the user confirms what to fix in Ship.

## Audit Passes

1. **Correctness.** Trace each changed rule through affected callers and sibling entrypoints. Check that tests would catch a violation. On each fix round, inspect the new diff for regressions before closing findings.
   - Sweep diff-exposed surfaces: input/paste/raw listeners, snapshot/restore paths, async continuations/timers, visibility-gated actions. Group by violated invariant with all sibling `file:line`; flag tautological or happy-path-only guard tests.
   - Watch fix traps: component-lifetime refs on reopen, altered default/fallback precedence, leaked maps/timers, `void p.finally()`, optional provenance sidecars, ambient-state async writes, dual layout math, positional index mutations.
   - For API, conversion, persistence, or fallback changes, read [references/correctness-and-boundaries.md](references/correctness-and-boundaries.md).
   - For shared mutable state, transactions, reentrant callbacks, caches, or deferred work, read [references/state-and-transactions.md](references/state-and-transactions.md).
2. **Local style.** Read [references/deslop.md](references/deslop.md) to catch redundant checks, `any` casts, deep nesting, and style mismatches. Preserve checks required by the contract.
3. **Comment and suppression hygiene.** Read [references/no-comments.md](references/no-comments.md) to enforce the 5-exception rule and flag workaround comments or unsafe lint/type suppressions.
4. **Performance and confidence.** Read [references/performance-and-rigor.md](references/performance-and-rigor.md) to flag verifiable performance waste and grade findings by severity and confidence.

## Output Format

For Round 2+, start with: `still-failing | regressions | missed siblings | new independent` (missed siblings > 0 -> require shared primitive/gate).

Group findings strictly into:
- **Must-fix:** Correctness bugs, broken contracts, unsafe suppressions, spaghetti/slop hurting maintainability, or verifiable hot-path performance issues (`file:line`, concrete cause, minimal fix).
- **Optional:** Low-impact cleanups worth considering, clearly marked as non-blocking.
- **Out-of-scope notes (optional):** At most 1 line per unrelated pre-existing issue noticed.

If no issues meet the bar, state that the diff is clean and ready for Ship.

## Boundaries

- Do not edit files during Review; wait for confirmation and apply fixes in Ship.
- Suppress speculative nits and style bikeshedding that do not improve real code health.
