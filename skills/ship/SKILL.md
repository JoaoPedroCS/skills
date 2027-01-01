---
name: ship
description: Apply confirmed Review fixes, fold lasting notes into durable docs and delete finished workflow docs, re-verify once after the final edit, integrate the branch, and write a human-first PR or branch summary. Use when ready to finalize and ship. Do NOT use for scoping (define), planning (plan), coding (build), initial checks (verify), or auditing (review).
---

# Ship

Finalize confirmed review fixes, clean up and reset finished workflow docs, prove the final tree is green, integrate the branch, and summarize the work clearly.

## Goals

- Apply only the confirmed fixes from Review with minimal, focused edits.
- Fold lasting context from finished plans and reviews into durable docs, then delete completed (`Status: done`) or superseded plan files and resolved review files before merging so the repo resets cleanly for the next cycle.
- Re-run Verify **once after the final edit** so verification proof matches the exact shipped commit.
- Integrate the branch safely and deliver a concise, human-first PR or branch summary.

## Process

1. **Apply confirmed fixes.** Implement only the Review items the user approved. Inspect the resulting diff for new failure paths, affected callers, and regressions in sibling entrypoints before closing each finding.
   - Check instance reuse/reset and default/fallback precedence on every fix. Promote classes needing 2+ rounds into a deterministic gate (type, AST rule, contract test) or file the exact rule and target.
   - Compare the final behavior and any default changes with the originally approved criteria before cleaning up docs. Preserve the evidence and any explicit user-approved exceptions. A rewritten spec alone cannot waive a requirement.
2. **Clean and reset workflow docs.** Before finalizing the commit to merge or open a PR, clean up transient workflow artifacts for the shipped work (when the repo uses `docs/workflow/` or equivalent):
   - **Fold lasting context:** Move anything worth keeping from the finished plan or review into durable docs where it belongs (such as an `As Built` note in `docs/workflow/define/`, an ADR in `docs/workflow/adr/`, or the repo's living docs like scope docs, feature/test maps, or `README.md`).
   - **Delete finished transient files:** Delete plans marked `Status: done` or `superseded` for the shipped work and resolved feature review reports so `plans/` and `reviews/` stay clean and hold only active work. Keep `.gitkeep` files intact; git history preserves deleted tracked files. If a candidate file is untracked/uncommitted, confirm with the user before deleting it.
   - **Stay scoped:** Do not touch unrelated active/draft plans or other features' workflow files.
3. **Final verification pass.** Run the full Verify suite once after the last edit, including doc cleanup. Block integration on failed checks, missing evidence, or unmet criteria for the proposed release. If only rollout remains unproven, keep the previous default and verify the approved opt-in scope.
4. **Integrate the branch.** Read [references/finishing-branch.md](references/finishing-branch.md) to detect worktree/branch state, confirm the base branch, present integration options (merge locally, push + PR, or keep as-is), and clean up safely without deleting uncommitted files.
5. **Write the branch/PR summary.** Read [references/human-writing.md](references/human-writing.md) and write a direct, natural summary covering:
   - **What & Why:** Concrete problem and outcome in plain English.
   - **Changes & Trade-offs:** Grouped by vertical goal, naming key decisions or deferred items.
   - **Verification Proof:** Exact commands run on the final tree and their observed results.

## Boundaries

- Never force-delete uncommitted files, force-push, or discard a branch without explicit confirmation.
- Never claim verification passed unless it ran after the final edit.
