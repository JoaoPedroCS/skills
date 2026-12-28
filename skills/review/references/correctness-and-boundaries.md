# Correctness at boundaries

Follow a changed value from input through conversion, validation, use, and error handling. Pick checks that could change the outcome for this contract.

## Compare entrypoints

- Try the same input through affected paths such as single and batch, preview and commit, or reference and optimized. Check that each enforces the shared rules and preserves intentional differences.
- Check whether conversion accepts lookalikes, drops precision, truncates values, or raises a different error before validation. Compare stored and returned values, including round trips through persistence.
- For numeric code, check zero, negative sizes, width limits, non-finite values, and overflow in intermediate sums or byte counts. When finite values are required, verify that unordered comparisons cannot admit NaN. Check rounding and operation order when exact parity matters.

## Follow errors and fallback

- Trace a real defect through each affected handler. Flag any path that turns it into success, a default value, or an unauthorized fallback. Verify that parsing and cleanup preserve the original error.
- Look for evidence that tests reach the primary path and distinguish permitted fallback from fatal errors. Check whether a mock assumes the behavior the test should establish.
- When a test or caller rewrites private state, trace why the public operation needs that workaround. Report the contract violation if the diff causes or depends on it.
