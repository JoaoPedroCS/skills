# Six-stage workflow (conditional)

- Do not force every repository or task into the 6-stage workflow.
- Trigger the 6-stage loop (`Define -> Plan -> Build -> Verify -> Review -> Ship`) and load stage skills only when the repo opts in (contains `docs/workflow/`, or its project `AGENTS.md` specifies it) or the user explicitly asks to run a stage.
- For repos with other conventions, quick questions, scratch scripts, or tiny standalone edits, follow the repo's own structure directly without forcing stages, auto-reading workflow docs, or creating `docs/workflow/`.
- Even in workflow repos, lazy-load `docs/workflow/`: read only the specific file relevant to the current task instead of preloading entire subfolders.
- Keep `manual/*.md` strictly explicit-only: never auto-read them unless the user names or references them directly.

When the 6-stage workflow applies, follow it in order without skipping gates:

1. **Define** (`skills/define`): Clarify scope, trade-offs, and blind spots before design or code. Output a What & Why spec.
2. **Plan** (`skills/plan`): Inspect real files and symbols, break work into correlated vertical goals with exact target files and verification commands, and get approval.
3. **Build** (`skills/build`): Isolate work on a dedicated branch or worktree, implement goals cleanly, and keep edits scoped.
4. **Verify** (`skills/verify`): Run tests, typecheck, lint, and build fresh in the current turn; debug systematically if anything fails.
5. **Review** (`skills/review`): Audit only `git diff <base>...HEAD` and directly impacted code; report prioritized Must-fix vs. Optional findings before editing.
6. **Ship** (`skills/ship`): Apply confirmed fixes, fold lasting notes into durable docs and delete finished plan/review files, re-run Verify once after the last edit, integrate the branch, and write a concise human-first summary.
