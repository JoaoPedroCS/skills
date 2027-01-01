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

1. **Identify checks.** Use the repo's tests, typecheck, lint, build, and any checks named in the plan. For optimized or alternate paths, caches, fallback, or packaging changes, read [references/execution-and-parity.md](references/execution-and-parity.md).
2. **Run fresh.** Execute each full command in the current turn. Confirm the target tests ran against the intended implementation. Investigate skips, deselections, and unexpected fallback that could leave changed behavior untested.
   - Never count OS-skipped tests or blocked live routes as passing. Confirm plan status, receipts, and test maps match HEAD.
   - For atomic operations, inject failures at different points, including after mutation. Assert the promised error and compare all protected state before and after the call, including retained references where relevant.
3. **Read the results.** Check exit codes, counts, and warnings. Resolve new warnings and distinguish pre-existing ones using baseline evidence. Preserve the repo's quality gates.
4. **Compare against the original approval.** Match each criterion to evidence. Check the approved spec or conversation for removed or weakened conditions. Record explicit user-approved changes or exceptions separately. Keep the existing default if its rollout criteria remain unmet or inconclusive.
5. **Report the outcome.** Give exact commands, exit status, counts, and evidence for the claims. Proceed to Review only when all required checks and applicable criteria pass.
   - For a failed check, read [references/systematic-debugging.md](references/systematic-debugging.md), find the cause, fix it within scope, and repeat from step 2.
   - For missing or inconclusive evidence, run the missing check if possible. Otherwise name the unverified claim and what prevents verification.

## Boundaries

- Do not read `references/systematic-debugging.md` on a green run.
- Do not perform a broad code review or branch merge here; move to Review once all checks pass.
