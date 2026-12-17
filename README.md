# Personal Agent Skills

A 3-layer agent-skills repository designed for low baseline token spend, strict stage trigger control, and cross-CLI compatibility (`npx skills add`, Codex, Antigravity, Copilot, Claude Code).

## Architecture

1. **Layer 1 (`always-on/` -> `AGENTS.md`):** Modular passive rules compiled into one flat, under-90-line `AGENTS.md` (direct communication, coding defaults, and the 6-stage map).
2. **Layer 2 (`skills/`):** Six flat Depth-1 stage skills (`SKILL.md`) with mutually exclusive trigger descriptions and on-demand `references/*.md` loaded only when needed.
3. **Layer 3 (`manual/`):** Explicit-only guides with YAML frontmatter, exposed by `sync.sh` as `<name>/SKILL.md` entries under `~/.agents/skills` so they appear in `$` skill pickers without auto-triggering.

## Six-Stage Loop

| Stage | Skill | Outcome |
|-------|-------|---------|
| 1. Define | `skills/define` | Run `grill-me` interview, explain trade-offs in plain English, produce a What & Why spec |
| 2. Plan | `skills/plan` | Inspect real files/symbols, slice into correlated vertical goals with exact files and verification commands, get approval |
| 3. Build | `skills/build` | Isolate work on a branch/worktree, implement inline or via fresh subagents for independent goals |
| 4. Verify | `skills/verify` | Prove work passes with fresh command output in the current turn; load systematic debugging only on failure |
| 5. Review | `skills/review` | Audit only `git diff <base>...HEAD` (report-first Must-fix vs. Optional) for slop, comments, and real performance waste |
| 6. Ship | `skills/ship` | Apply confirmed fixes, fold lasting notes and delete finished workflow docs, re-verify once after the final edit, integrate the branch, and write a human-first summary |

## Sync & Install

### Local global wiring (all CLIs)
Run `./sync.sh` to compile `AGENTS.md` from `always-on/*.md` and wire global symlinks:
- `AGENTS.md` -> `~/.agents/AGENTS.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`, `~/.claude/CLAUDE.md`
- `skills/*` and `manual/*.md` -> `~/.agents/skills` (plus `~/.claude/skills` and `~/.gemini/config/skills`)
- `manual/` -> `~/.agents/manual`

```bash
./sync.sh
```

### Cross-CLI install via `skills` CLI
```bash
npx skills add <owner>/<repo>
```

## Credits

Stage workflows and references in this repository are adapted from the following open-source skills:

- **Matt Pocock** ([mattpocock/skills](https://github.com/mattpocock/skills)): `grill-me`, `to-spec`, and `to-tickets` (`skills/define/references/`, `skills/plan/references/to-tickets.md`)
- **Jesse Vincent / Obra** ([obra/superpowers](https://github.com/obra/superpowers)): `writing-plans`, `using-git-worktrees`, `subagent-driven-development`, `verification-before-completion`, `systematic-debugging`, and `finishing-a-development-branch` (`skills/plan/`, `skills/build/`, `skills/verify/`, `skills/ship/`)
- **Cursor / pstack** ([cursor/plugins](https://github.com/cursor/plugins)): `deslop`, `no-comments` / `comment-sicko`, and `unslop` (`always-on/01-unslop.md`, `skills/review/references/deslop.md`, `skills/review/references/no-comments.md`)
- **Every** ([EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)): `ce-code-review` Performance Reviewer / Performance Oracle and severity/confidence gating (`skills/review/references/performance-and-rigor.md`)
- **Kim Maida** ([kmaida/deslop-skills](https://github.com/kmaida/deslop-skills)): `deslop-writing` (`skills/ship/references/human-writing.md`)
