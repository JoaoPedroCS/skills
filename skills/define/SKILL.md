---
name: define
description: Clarify scope, trade-offs, and blind spots before design or code, ending with a What & Why spec. Use when requirements are unclear or starting a new feature. Do NOT use for planning (plan), coding (build), checking (verify), auditing diffs (review), or merging (ship).
---

# Define

Lock down what we are building and why before anyone designs architecture or edits code.

## Goals

- Surface hidden assumptions, edge cases, and non-goals early.
- Explain technical trade-offs in plain English with a clear recommendation so the user stays aligned even without knowing internal details.
- Produce a crisp **What & Why** spec the user confirms before moving to Plan.

## Process

1. **Look up facts yourself.** Inspect the codebase or environment for any factual question instead of asking the user. Reserve questions strictly for decisions.
2. **Run a structured interview.** Follow [references/grill-me.md](references/grill-me.md) to work through the decision frontier in numbered rounds, each with a plain-English recommendation.
3. **Set acceptance criteria.** Give each requirement an observable pass condition. For staged rollouts, distinguish opt-in and default release criteria. For performance or parity claims, specify the baseline, workload, threshold or tolerance, and what counts as conclusive evidence.
4. **Define affected contracts.** Cover valid inputs, errors, and what may change on failure. Where fallback exists, name the conditions that permit it and how callers detect it. For cached or deferred work, state what invalidates a result.
   - Write state invariants before structs. Split 2+ independent stateful subsystems sharing core files into separate PRs.
5. **Write the spec.**
   - For small tasks: summarize Problem, Goal, Key Decisions, Acceptance Criteria, and Out of Scope directly in chat.
   - For medium or large tasks: read [references/to-spec.md](references/to-spec.md) and synthesize the full spec.

## Boundaries

- Do not propose file-level implementation plans or edit code in this stage.
- Do not proceed to Plan until the user confirms shared understanding of the spec.
