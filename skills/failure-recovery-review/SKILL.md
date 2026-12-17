---
name: failure-recovery-review
description: Design or review how operations with side effects handle failures, timeouts, cancellation, retries, and cleanup. Use for partial success, unknown outcomes, or resources released while still in use.
---

# Determine what is safe after a failure

Start with the success condition the caller can observe. Trace the actual calls to the first side effect, confirmation of the outcome, and resource release. Identify who can determine final state, who handles recovery, and who reports back to the caller.

## Examine each point of interruption

- Distinguish no effect, partial completion, completion with a lost response, and an outcome that cannot be confirmed. Check what the next step would read in each case. A caught exception, timeout, or cancellation request alone cannot rule out side effects.
- For unknown outcomes, look for status queries, idempotency keys, transaction records, or other existing ways to reconcile state. Retry only when repetition is safe. Identify which layer controls attempts, deadlines, and cancellation. If the outcome remains unknown and repetition could cause harm, stop dependent work and explain how to reconcile the result.
- Check that dependencies needed for cleanup remain available until their last user finishes. Once intake stops, account for work already accepted. Check whether one cleanup failure prevents later resources from being released. Preserve the original error and relevant cleanup failures.
- Follow the project's error conventions. Give callers a stable way to distinguish cases that require different responses. Report the affected resource, known state, and safe next action without exposing sensitive information.

## Verify the highest-risk cases

Choose interruptions that change the recovery decision. In isolation, simulate a failure before a write, a lost response after commit, or a consumer still active during cleanup. Inspect the final file, record, message, or process state. Check whether a retry duplicates the effect.

In a review, report findings with a triggering sequence and an observable consequence. Distinguish source-based inferences from reproduced failures. Never interrupt live operations just to demonstrate a fault.
