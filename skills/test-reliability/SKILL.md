---
name: test-reliability
description: Investigate flaky failures or design tests involving concurrency, shared resources, clocks, subprocesses, or asynchronous cleanup. Use to check whether a test observes the intended behavior reliably under actual execution conditions.
---

# Wait for observable conditions

Inspect the command, test configuration, levels of parallelism, and environment from the failing run. Identify tests, workers, and independent jobs that might share ports, paths, databases, clocks, or global state. Prioritize contention supported by evidence.

## Find assumptions that hold only by chance

- Compare isolated and combined runs. Locate the failure in allocation, startup, use, assertion, or cleanup. Preserve the first error so later timeouts cannot obscure it.
- Identify who allocates each resource atomically. Prefer unique temporary directories and OS-assigned ports. Probing availability and claiming a resource later leaves a race window. When sharing is necessary, coordinate only the participants that share the resource.
- Synchronize on readiness events, acknowledgments, condition variables, or observable state. Use timeouts to bound waits. When testing clock behavior, control the time source and restore it on exit.
- Register cleanup as soon as a resource is acquired. Cover assertion failures and cancellation. Stop callbacks and wait for processes, listeners, or tasks to terminate. Check whether late writes can affect the next test.

## Test the suspected cause

Pause two participants at the critical point and release them in a controlled order. Use independent processes for cross-process contention. First reproduce the target failure. Then confirm the fix still exercises the same path and finishes correctly.

If the issue appears only under stress, report the conditions and failure frequency and identify unresolved causal questions. Retries, longer waits, and global serialization can change the likelihood of reproduction without resolving the cause.
