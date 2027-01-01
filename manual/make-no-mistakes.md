---
name: make-no-mistakes
description: Only use when explicitly invoked by the user or cited by name. Read-only root-cause retrospective over a branch/PR's bugs and review rounds that writes a recommendation/plan .md file (deterministic gates + skill/process fixes) for human approval.
---

# Make No Mistakes

Read-only root-cause audit of why bugs appeared, why review rounds didn't converge, and how to prevent them. Never edit source code, guardrails, tests, or skills—only write the plan/recommendation `.md` file and wait for human approval.

## Model Routing

- **Primary:** `gpt-6.3-astra` (`reasoningEffort: "high"`).
- **Fallback (if primary unavailable):** `gemini-4-neon` (`thought_level: "xhigh"`).
- Delegate read-only using the primary model; switch to fallback only if unavailable. (Edit these two lines to change models.)

## Inputs

- Branch/PR diff (`git log --stat <base>..HEAD`), fix commits, plans, review logs, and CI/live failures.
- Repo enforcement surface: types, linter/compiler config, policy/AST tests, guardrail scripts, CI workflows, shared primitives.

## Output

1. **Defect classification** — table every finding across rounds as:
   - `A` regression (introduced by a prior fix)
   - `B` incomplete fix (missed sibling path / representation)
   - `C` undiscovered Build bug (existed before reviews)
   - `D` test / env / CI / doc gap
   - Include counts and percentages per round and total. Where feasible, replay targeted checks against historical commits in memory (no checkout mutation) to verify real progress vs flat counts.
2. **Root causes** — cite exact `file:line`, commits, and missing invariants across:
   - Build-time causes (diff bundling, coupling, incomplete contracts, fragmented owners, mixed sync/render reads, late validation, happy-path or state-repairing tests).
   - Round-non-convergence causes (symptom-only fix prompts, narrow confirmation scope, missing sibling sweeps, late OS/live gates).
3. **Part 1 — Deterministic repo gates (primary)** — ranked by leverage (`bugs killed / LOC`):
   - Type/brand impossibilities, AST/lint bans, single shared primitives, contract/PBT harnesses, cross-OS/guardrail/CI checks.
   - Mark each tier honestly: `100% deterministic` | `partial` | `review-only`.
   - Flag escape hatches (self-overridable checks, weak substring tests, count-only gates) and false-positive traps.
4. **Part 2 — Terse skill updates (secondary)** — only what compilers/ASTs cannot enforce (scope slicing, invariants, sibling exhaustion, test honesty, review scorecard). Output keyword-dense, low-token lines; no verbose prose.
5. **Summary verdict** — real progress vs spinning, plus the top 3 concrete next actions.

## Deliverable (plan only)

- Write one `.md` recommendation/plan file: `docs/workflow/plans/YYYY-MM-DD-make-no-mistakes-<slug>.md` (if the repo has `docs/workflow/plans/`), otherwise a timestamped `.md` file in `$TMPDIR`.
- Include: problems found, why they happened, suggested deterministic repo fixes, non-code fixes code alone cannot cover (skills/workflow/prompts), and explicit open decisions.
- Stop and wait for human approval before modifying any code, guardrail, test, or skill.
- In chat, link the file and summarize only the top takeaways.
