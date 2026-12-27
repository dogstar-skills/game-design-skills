# Debugging and regression checks

## Isolate the symptom

Record the build, setup, initial state, exact input and first divergence from the expected rule. Reduce the case while keeping the failure observable. Check a nearby working case. For crashes, preserve the original log privately and share only the first relevant error, surrounding context and stack with identifiers, paths and secrets redacted.

Separate observations from suspected causes. Pick a comparison that distinguishes the leading explanations. For intermittent failures, record failures per run. Hold the seed and starting save fixed, then vary one factor such as run order, frame rate or readiness timing. Avoid hiding races with sleeps or retries.

## Measure a slowdown

Match the target device, build mode, workload and test duration. Compare frame times and spikes after equivalent warmup. Use available CPU, GPU, memory and I/O measurements to locate the bottleneck. For growth over time, compare the same point after repeated visits. Change one factor, remeasure and check visual and gameplay costs.

## Verify a fix

For a requested fix, capture the symptom in a regression test that fails before the change. If automation is impractical, keep a repeatable manual case. Make the smallest supported correction. Rerun that case, the neighboring control and the original play path. If attempts stop yielding evidence, isolate the next boundary before changing more code. If reproduction fails, report the conditions tried and the next discriminating observation. Do not claim a verified fix or speedup without comparable runs.
