# Subagent Dispatch

Load this only when the approved plan has **2 or more independent goals**. Dispatching fresh subagents keeps context clean for independent work; keep tightly coupled edits in one context instead.

## Core Rules

- **Fresh context per goal:** Give each subagent only what it needs for its goal—never dump the entire session history or full plan.
- **No parallel conflicting edits:** Run subagents in parallel only when their target files and interfaces are disjoint; otherwise run sequentially so edits do not collide.
- **No recursive subagents:** Instruct implementer subagents not to spawn their own subagents or reviewers.
- **Continuous execution:** Execute goals without pausing to ask "should I continue?" Stop and ask the user only for irreversible/destructive actions, security-sensitive decisions, external side effects (push/merge/publish), or a fundamentally broken plan. Record minor judgment calls as a brief ruling (`Ruling: <decision> - <why>`).

## Minimal Dispatch Brief

Include only these 5 items in each subagent prompt:

1. **Goal context:** 1–2 sentences on where this goal fits in the feature.
2. **Exact requirements:** Target files, interfaces (`Consumes` / `Produces`), global constraints, and exact values from the plan.
3. **Prior rulings or interfaces:** Only concrete signatures/decisions from earlier goals that this goal depends on.
4. **Verification requirement:** The exact test/check commands the subagent must run before reporting back.
5. **Report contract:** Ask the subagent to return only: status (`DONE`, `DONE_WITH_CONCERNS`, `NEEDS_CONTEXT`, `BLOCKED`), commits/files touched, 1-line verification output, and any concerns.

## Model Selection

Pick the lightest model that reliably finishes in few turns:
- Isolated mechanical edits (1–2 files, exact spec): fast/light model.
- Multi-file integration or judgment: standard model.
- Complex architecture or subtle concurrency: most capable model.

## Per-Goal Gate & Fix Loop

1. Record `BASE=$(git rev-parse HEAD)` before dispatching a goal.
2. When the subagent returns `DONE`, inspect `git diff --stat BASE..HEAD` and verify it met the goal's contract and ran its checks.
3. If the subagent returns `NEEDS_CONTEXT` or `BLOCKED`, supply the missing fact or unblock it once; do not let it guess.
4. If a goal fails checks or misses spec requirements, send targeted feedback back to fix it (cap at 3 rounds—if still stuck, stop and reassess the approach rather than churning).
5. Track completed goals and commit SHAs concisely so progress survives context compaction.
