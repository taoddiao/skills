---
name: performance-investigation
description: Diagnose latency, throughput, or memory bottlenecks, design reproducible benchmarks, or verify whether an optimization improves a real user workflow. Use when a performance claim needs a before-and-after comparison and evidence of equivalent behavior.
---

# Define when the user gets a result

Choose one operation. Define the observable start and completion signals and which behavior may change. Separate first use, steady state, and heavy load. Record input size and distribution, concurrency, build settings, environment, and measurement scope so runs are comparable.

## Measure and identify the cause

1. Establish a baseline through the real entry point with fixed, reproducible inputs you are authorized to use. Record warm-up, samples, summary statistics, and natural variation. Inspect slow requests on latency-sensitive paths. Avoid precise tail percentile claims from too few samples.
2. Separate end-to-end time from individual stage timings. Use profiles, call counts, allocations, or wait times to choose a falsifiable explanation. When work appears to disappear, check whether it moved to first access, a background queue, or the caller.
3. Compare the baseline and candidate under the same conditions. Hold inputs, validation, completion signals, and required outputs constant. For memory, distinguish peak usage, temporary allocations, and objects retained after completion. Discarding parsed results can hide the cost paid by callers that keep them.
4. Independently check functionality, errors, ordering, and resource release. Before setting a regression threshold, confirm the original problem would trip it and normal variation would rarely do so. Base the threshold on the actual execution environment.

Report the scenario, absolute differences, range of variation, behavioral evidence, and tradeoffs. If only one stage improved, say whether end-to-end performance was unchanged, regressed, or remains unmeasured. For a diagnosis request, stop after identifying the cause and evidence.
