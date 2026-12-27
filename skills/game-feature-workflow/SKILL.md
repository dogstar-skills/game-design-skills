---
name: game-feature-workflow
description: Use for implementing and verifying gameplay features, transitions and focused prototypes, checking implementation readiness, diagnosing and fixing bugs or crashes, or profiling gameplay performance.
---

# Game Feature Workflow

Take the requested gameplay behavior from repository requirements to the normal play entry point and verify the result. Follow repository instructions and work in the user's language.

## Find the current path

1. Locate and read the implementation PRD first when available. Find the requested behavior by outcome, then follow its requirement to the player-facing spec and owning design rule. Resolve conditions, numbers, priorities, and acceptance criteria there.
2. Find the code, existing tests, and actual game or prototype entry point. Search by stable ID if present, then by input, state, or behavior. Check which build contains the feature and which behavior exists today.
3. A one-off prototype can use a brief with a hypothesis, inputs, rules and observable outcomes directly. Otherwise, if specs are missing, follow [the repository entry guide](references/repository-entry.md). For readiness or verification alone, leave files unchanged.

Before coding, check prerequisites, assets, state ownership, unresolved decisions and observable success criteria against the target build. Distinguish ready work, conditional work with stated limits, concrete blockers and missing evidence. Use a placeholder only if it preserves the behavior and cues under test. Report substitutions and remaining checks.

For transitions, trace the actual entry and exit paths. Before coding, check which objects and systems must be ready, where their state lives and what resets or releases it.

If asked only for readiness, report the evidence and the smallest step to clear each gap, then stop.

For bugs, crashes, intermittent failures or profiling, start with [Debugging](references/debugging.md). For an investigation alone, report evidence and uncertainties without editing files.

## Apply the requested change

For implementation requests, implement through the normal entry point. Respect settled decisions and explicit precedence. If a missing or conflicting decision materially affects gameplay, scope or saved progress, ask the user before implementing the affected behavior. Continue independent work. Resolve delegated choices with a brief rationale. Follow project conventions for minor, reversible details without asking. Preserve unrelated rules and relevant invariants.

Reuse approved specs. If an approved change is still missing from the rules, apply game-design-docs once before coding. If unavailable, update the owning source and refresh affected specs and checks. For tuning, validate data and compare the loaded value to the rule. For documentation alone, stop at the requested specs.

For prototypes, build only the controls and rules needed to test the hypothesis. Isolate trial values from defaults. Return observations and open questions for interpretation.

## Verify the outcome

Use the feature's acceptance criteria to cover its ordinary path, relevant boundaries and rejected inputs, and important behavior the change must preserve. Challenge a weak check with a plausible fault (such as ignoring an action while still satisfying a limit). Observe both the required change and the constraint. Compare a positive and a blocked case from controlled starting states. In verification-only work, report gaps without editing the checks.

When systems interact, exercise a shared event through the affected systems, including conflicting triggers where relevant. Check the final state and player feedback for missed, duplicated or out-of-order effects.

Repeat affected transitions through the normal play path, including retries and returns where applicable. Check what persists, what resets, when input resumes and whether objects or handlers accumulate. For asynchronous transitions, test failure, cancellation and late completion. A superseded transition must not take control again.

Prefer existing validation and the same entry point the player uses. For a requested comparison, hold the scenario constant and state what changed. For performance measurements, record the runtime, workload, duration, tested state, metric, and observed values. A logic test or static inspection cannot establish browser playability or measured frame time.

When a playtest misses its goal, rule out implementation errors first. Identify the smallest comparison that distinguishes tuning from changing a rule, cutting a feature or revisiting the core idea. Separate time spent retrying from progress. Leave unapproved cuts as recommendations.

For implementation work, update one existing verification record when in scope. Record the requirement or experiment, build and data revision, inputs, observations, pass/fail/untested status and next check. Preserve prior results and flag affected checks awaiting a rerun. Other views should link to it. If no record exists or the task is read-only, include this in the report.

Report player-visible behavior and changed documents. Distinguish source inspection, logic tests, browser interaction, and performance measurements. Identify checks that could not run and why.
