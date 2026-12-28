# Execution and parity

Use the sections that match the change.

## Prove which path ran

- Run the target suite with the feature required when supported. Otherwise check availability in the test environment and confirm the intended cases ran. A suite can switch to a reference implementation without skipping a test.
- When paths produce identical results, use an existing trace, spy, or counter. Check the change in counts around the operation, alongside its result. For a cache or fast path, exercise normal use, invalidation or fallback, and recovery where supported.
- For performance claims, measure the approved workload against its baseline under comparable conditions. Use call counts or a focused benchmark to isolate guard costs. A broad latency ceiling alone cannot establish a speedup.

## Compare implementations

- Run the same cases from equivalent starting states. Compare outputs, side effects, and acceptance or rejection, including promised error types. Use the agreed tolerance.
- Pick cases that distinguish the implementations. Consider coercible inputs, numeric limits, non-finite values, shared references, and resets partway through a batch.
- When inputs interact, supplement fixed examples with seeded differential or property tests. Save the smallest failing case as a regression test.

## Exercise build and fallback behavior

- Separate missing prerequisites from defects in selected code. Test that only permitted failures trigger a visible fallback and that required mode surfaces failures.
- Pair mocks with a clean build and a smoke test of the resulting artifact. For path-sensitive packaging, invoke the supported install or build command from outside the checkout. Check which artifact the smoke test loaded.
