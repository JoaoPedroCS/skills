# Using Git Worktrees

Keep `main` clean by isolating implementation in a worktree or dedicated branch. Detect existing isolation first, prefer native worktree tools if your CLI provides them, and fall back to manual `git worktree` only when needed.

## 1. Detect Existing Isolation

Run this before creating anything:

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
START_HEAD=$(git rev-parse --verify HEAD 2>/dev/null || echo unborn)
SUPERPROJECT=$(git rev-parse --show-superproject-working-tree 2>/dev/null || true)
```

- **Already in a linked worktree** (`GIT_DIR != GIT_COMMON` and `SUPERPROJECT` is empty): Do not create another worktree. Report the path and branch (or detached HEAD) and skip to Step 3.
- **Normal checkout on a feature branch** (not `main`/`master`): Ask or confirm whether to work in place on this branch or open a separate worktree.
- **Normal checkout on `main`/`master`**: Never implement directly on `main` without explicit user consent. Create a worktree or dedicated feature branch.

## 2. Create the Isolated Workspace

### Option A: Native worktree tool (preferred)
If your harness provides a native worktree tool (e.g., `EnterWorktree`, `create_worktree`, or a worktree flag), use it so the harness tracks cleanup. After entering it, verify its `HEAD` matches `START_HEAD` (fast-forward if `HEAD` is an ancestor of `START_HEAD`; stop and ask if diverged).

### Option B: Manual `git worktree` fallback
1. Choose directory in priority order: user-specified path -> existing `.worktrees/` -> existing `worktrees/` -> default `.worktrees/`.
2. For any project-local directory, **verify it is gitignored** before creating the worktree:
   ```bash
   git check-ignore -q "<worktree-dir>/"
   ```
   If not ignored, add it to `.gitignore` and commit that change first so worktree contents can never be committed.
3. Create the worktree on a new branch:
   ```bash
   git worktree add "<worktree-dir>/<branch-name>" -b "<branch-name>"
   ```
   If a sandbox blocks `git worktree add`, create a dedicated local branch (`git checkout -b "<branch-name>"`) and tell the user.

## 3. Setup and Baseline Check

- Run the project's dependency install only if needed in the fresh worktree (e.g., `npm install`, `poetry install`, `go mod download`, `cargo build`).
- Run the existing test suite once to verify a clean baseline. If baseline tests fail, report the failures and ask whether to proceed or investigate before writing new code.
