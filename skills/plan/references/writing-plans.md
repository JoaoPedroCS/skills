# Writing Implementation Plans

Write plans that capture every decision an implementer cannot safely guess: exact files, symbols, interfaces, spec values, edge cases, and verification commands. Do not transcribe whole function bodies when signatures and tests already make the implementation unambiguous.

## Plan Header

Start every plan with:

```markdown
# <Feature Name> Plan

**Goal:** One sentence describing what this builds.
**Architecture:** 2-3 sentences on the approach and how it fits existing patterns.
**Global Constraints:** Spec-wide limits, naming rules, version floors, or invariants (exact values).
**Review Focus:** Up to 5 implied failure modes or edge-case inputs that must be pinned by tests.
```

## File Map

Before listing goals, map the files to create or modify and each file's single responsibility. Follow existing codebase conventions; keep files that change together near each other.

## Per-Goal Structure

For each vertical goal:

```markdown
### Goal N: <Name>
- **Blocked by:** None | Goal <M>
- **Files:**
  - Create: `exact/path/to/new_file`
  - Modify: `exact/path/to/existing_file` (symbols: `fnA`, `TypeB`)
  - Test: `exact/path/to/test_file`
- **Interfaces:**
  - Consumes: exact signatures from earlier goals or existing modules
  - Produces: exact names, parameter types, and return types later goals rely on
- **Steps:**
  1. Write failing test for `<behavior>` asserting `<exact spec values>`.
  2. Run `<exact test command>` and confirm it fails for the expected reason.
  3. Implement `<signature>` in `<file>` (state approach only where signature + test leave a choice).
  4. Run `<exact verification commands>` (tests, typecheck, lint). Confirm exit 0, execution of the target tests, and evidence for `<acceptance criteria>`.
```

## Self-Review Checklist

Before asking for approval, verify:

1. **Spec coverage:** Every requirement in the spec maps to at least one goal.
2. **No vague steps:** Eliminate placeholders ("handle edge cases", "add validation", "TBD"). Every step specifies the concrete behavior or check.
3. **Symbol consistency:** Function, type, and file names match across every goal's `Consumes` and `Produces`.
4. **Edge cases pinned:** Every item in `Review Focus` has a concrete test inside its owning goal.
5. **Proportion:** The plan states decisions and interfaces rather than full code listings.
