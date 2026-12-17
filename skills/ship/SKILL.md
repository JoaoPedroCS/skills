---
name: ship
description: Apply confirmed Review fixes, re-verify once after the final edit, integrate the branch, and write a human-first PR or branch summary. Use when ready to finalize and ship. Do NOT use for scoping (define), planning (plan), coding (build), initial checks (verify), or auditing (review).
---

# Ship

Finalize confirmed review fixes, prove the final tree is green, integrate the branch, and summarize the work clearly.

## Goals

- Apply only the confirmed fixes from Review with minimal, focused edits.
- Re-run Verify **once after the final edit** so verification proof matches the exact shipped commit.
- Integrate the branch safely and deliver a concise, human-first PR or branch summary.

## Process

1. **Apply confirmed fixes.** Implement only the Review items the user approved. Do not sneak in unrelated refactors.
2. **Final verification pass.** Run the full Verify suite once after the last edit. If anything fails, stop and fix before integrating—never integrate a red or unverified tree.
3. **Integrate the branch.** Read [references/finishing-branch.md](references/finishing-branch.md) to detect worktree/branch state, confirm the base branch, present integration options (merge locally, push + PR, or keep as-is), and clean up safely without deleting uncommitted files.
4. **Write the branch/PR summary.** Read [references/human-writing.md](references/human-writing.md) and write a direct, natural summary covering:
   - **What & Why:** Concrete problem and outcome in plain English.
   - **Changes & Trade-offs:** Grouped by vertical goal, naming key decisions or deferred items.
   - **Verification Proof:** Exact commands run on the final tree and their observed results.

## Boundaries

- Never force-delete uncommitted files, force-push, or discard a branch without explicit confirmation.
- Never claim verification passed unless it ran after the final edit.
