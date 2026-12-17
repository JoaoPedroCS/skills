# Finishing a Development Branch

Integrate verified work cleanly without losing uncommitted files or corrupting branches.

## Non-Negotiable Rule: Never Delete Uncommitted Files

Any file shown by `git status --porcelain -uall` exists nowhere else (not in git history). Never delete it via `rm`, `git clean`, `git stash`, `git restore`, or `git worktree remove --force` unless the user explicitly chooses deletion after seeing the exact file list. If unanswered, leave the files and worktree intact.

## 1. Confirm Green Tree

Run the full verification suite on the exact commit you are about to integrate. If any check fails, stop and report the failure—do not offer integration options until green.

## 2. Detect Workspace & Base Branch

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
WORKTREE_PATH=$(git rev-parse --show-toplevel)
BRANCH=$(git branch --show-current)
git status --porcelain -uall
```

Confirm the base branch this work forked from (usually `main` or the branch named in the plan). Ask before merging if unsure.

## 3. Present Integration Options

Wait for the user's choice before pushing, merging, or removing anything:

- **Normal repo or named-branch worktree:**
  1. Merge back to `<base-branch>` locally
  2. Push and create a Pull Request
  3. Keep the branch as-is (handle later)
- **Detached HEAD worktree:**
  1. Push as a new branch and create a Pull Request
  2. Keep as-is (handle later)

*(Discard only if the user explicitly asks to throw the work away, and only after they type `discard` to confirm the listed branch, commits, and worktree path.)*

## 4. Execute Choice & Safe Cleanup

- **Option 1 (Merge locally):** Switch to the main repo root (`git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel`), `git checkout <base-branch>`, `git pull`, `git merge <feature-branch>`, and re-run tests on the merged result. If tests fail, stop and leave the branch/worktree intact. Only after the merged tree is green, clean up the worktree (if owned under `.worktrees/` or `worktrees/` and `git status --porcelain -uall` is empty: `git worktree remove "$WORKTREE_PATH" && git worktree prune`) and delete the branch (`git branch -d <feature-branch>`).
- **Option 2 (Push and create PR):** `git push -u origin <feature-branch>` (or `HEAD:refs/heads/<new-branch>` from detached HEAD), open the PR with the human-first summary (including any deferred items from Review), and **keep the worktree** for PR feedback.
- **Option 3 (Keep as-is):** Report branch name and worktree path; change nothing.
