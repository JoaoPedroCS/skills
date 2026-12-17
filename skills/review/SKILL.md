---
name: review
description: Audit git diff <base>...HEAD for slop, useless comments, bugs, and real performance waste, reporting Must-fix vs. Optional findings first. Use after Verify passes and before Ship. Do NOT use for scoping (define), planning (plan), coding (build), verification (verify), or merging (ship).
---

# Review

Report-first audit of the branch diff before shipping.

## Strict Anti-Drift Boundary

Audit **ONLY** `git diff <base>...HEAD` (plus uncommitted changes if any) and code directly impacted by those edits. Never chase, diagnose, or fix unrelated pre-existing bugs elsewhere in the repo—at most add a 1-line `Out-of-scope note` at the bottom of the report.

## Goals

- Surface real defects, spaghetti code, AI slop, useless/excuse comments, and measurable performance waste with exact `file:line` references.
- Report findings **before editing any code** so the user confirms what to fix in Ship.

## Audit Passes

Inspect the diff against these references:

1. **AI code slop & local style:** Read [references/deslop.md](references/deslop.md) to catch abnormal defensive checks, `any` casts, deep nesting, and style mismatches.
2. **Comment & suppression hygiene:** Read [references/no-comments.md](references/no-comments.md) to enforce the 5-exception rule and flag workaround comments or unsafe lint/type suppressions.
3. **Performance & confidence rigor:** Read [references/performance-and-rigor.md](references/performance-and-rigor.md) to flag verifiable performance waste and gate findings by severity and confidence.

## Output Format

Group findings strictly into:
- **Must-fix:** Correctness bugs, broken contracts, unsafe suppressions, spaghetti/slop hurting maintainability, or verifiable hot-path performance issues (`file:line`, concrete cause, minimal fix).
- **Optional:** Low-impact cleanups worth considering, clearly marked as non-blocking.
- **Out-of-scope notes (optional):** At most 1 line per unrelated pre-existing issue noticed.

If no issues meet the bar, state that the diff is clean and ready for Ship.

## Boundaries

- Do not edit files during Review; wait for confirmation and apply fixes in Ship.
- Suppress speculative nits and style bikeshedding that do not improve real code health.
