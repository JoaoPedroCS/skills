---
name: verify
description: Prove work passes with fresh test, typecheck, lint, and build output against Define's goals. Use before claiming work is done or when a check fails. Do NOT use for scoping (define), planning (plan), coding (build), diff audits (review), or merging (ship).
---

# Verify

Objective proof gate before Review or any completion claim.

## Iron Law

**No completion or "passes" claims without fresh verification output in the current turn.**

Never rely on earlier runs, partial checks, subagent claims, or phrases like "should pass" or "looks good."

## Gate Process

1. **Identify checks:** Determine the repo's relevant commands for tests, typecheck, lint, and build (plus any verification commands named in the plan).
2. **Run fresh:** Execute each full command in the current turn.
3. **Read full output:** Check exit codes, failure counts, and warnings—do not skim or extrapolate.
4. **Check Define's goals:** Verify each acceptance criterion from Define against the actual behavior and diff, not just green tests.
5. **Report objectively:**
   - **All green:** State exact commands run, exit status/counts, and confirm every Define goal is met. Proceed to Review.
   - **Any failure:** Do NOT guess a quick fix. Read [references/systematic-debugging.md](references/systematic-debugging.md) immediately, find the root cause, fix it cleanly, and re-run the full gate from step 2.

## Boundaries

- Do not read `references/systematic-debugging.md` on a green run.
- Do not perform a broad code review or branch merge here; move to Review once all checks pass.
