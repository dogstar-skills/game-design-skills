# Balance checks

Use only checks relevant to the decision. Find the approved rule, source data and the path that loads it. Separate experiments from shipped defaults.

1. Check the schema for types, units, ranges and required fields. Check unique IDs and references. Try missing, empty and out-of-range values on copies. Distinguish explicit rejection, silent fallback and validator crashes. Report missing targets as unknown.
2. Prefer existing validators or a small reproducible calculation against actual data. For comparisons, keep inputs, play policy, time window and random seeds equivalent. Vary only the proposed change. Show assumptions and before/after results.
3. Follow effects into the next decision. Compare income and spending over time, progression against difficulty, or time per content unit against the playtime goal. Separate progress from retries. Flag impossible gates, runaway accumulation and dominant options.
4. When implementing, compare loaded values and observed outcomes in the target build with the calculation. Check overrides, caps and saved copies if they diverge. Mark unavailable runtime checks unverified.

State what a player test could disprove. Simulation alone cannot establish fun or approve a balance change.
