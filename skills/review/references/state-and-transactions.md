# State and transactions

## Atomic operations

Identify the owner of the commit and the state the contract protects across layers. Trace a failure after the first write and immediately before the last.

- **Prepare.** Check validation and allocation before mutation. If callbacks can change borrowed input, snapshot it or prove it stays valid. Recheck assumptions after callbacks that can invalidate them.
- **Commit.** Verify that remaining writes cannot fail or that rollback covers them. A setter can mutate and then throw. If using an undo log, check that it covers the failing write and unwinds in reverse order.
- **Cleanup.** Check success and failure paths for stale locks or flags. Check what reentrant calls, finalizers, and observers can see when references are released or notifications run.

Look for fault tests that compare protected state before and after failure. Include object identity and retained references when callers rely on them. Account for allowed effects such as diagnostics. For extensible objects, try aliasing, mutation during iteration, or a callback that resets the owner.

## Cached and deferred results

List what can make a result stale. Change one dependency at a time between creation and use. Check each affected reader, preview, and commit against its contract.

- Try a different target, a moved cursor, and a reset back to the original position.
- Change relevant configuration, schema, or runtime types while keeping the position unchanged.
- For single-use results, try a repeated commit and reentry during a commit. Check when a failed attempt may be retried and whether preview consumes the result.
