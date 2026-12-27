---
name: game-design-docs
description: Use when reviewing game design consistency, mapping dependencies, validating balance data, assessing rule changes, planning game scenes, transitions or asset production, writing a game design document from a concept, organizing linked game design docs, or changing documented gameplay, balance, UI, or feature specs and their implementation PRD.
---

# Game Design Docs

Produce linked design documents that people can navigate and that an implementer can use. Keep the user's language and the repository's established documentation format. For review, explanation or comparison alone, report findings without editing files. Keep an experiment separate from a request to adopt a new default.

## Locate the owning rule

- Read repository instructions and find the existing design index, feature specs, implementation PRD, and detailed rules. Preserve existing locations, IDs, and valid links. Use the desired player outcome to find the owning rule when a request names no file or ID.
- For a new design, extract the loop, meaningful choices, session boundaries, scope limits and unresolved decisions from the concept. Carry forward approved outcomes and keep open experiments provisional. Create only the sections that support the requested scope. Prefer Markdown when the project lacks a convention.
- For an approved change, update the owning rule once and record the decision, reason and affected scope in the existing record. Trace affected links and search for unlinked consumers of changed data, terms or events. Check downstream rules, UI, saves, technical decisions and tests where relevant. Keep requirements with unchanged meaning and existing IDs. Add an ID when a distinct behavior needs independent verification.
- Keep one authoritative detailed rule and link to it from shorter views. If an existing generator owns a derived document, update the source and refresh the output through the project's workflow. The user should be able to request a gameplay outcome in plain language without choosing IDs or updating criteria themselves.

## Check how systems fit together

For a full design or review, follow the core loop to uncover implied systems. Identify who owns, updates and reads shared state. Flag missing prerequisites, circular dependencies and bottlenecks. Distinguish prototype essentials from optional candidates. Keep narrow changes scoped to affected paths.

When systems interact, trace a plausible overlap in event order. Check data ranges and units at each handoff, duplicate effects, conflicting feedback and the resulting player choice. Look for competing demands on attention, dominant strategies, runaway rewards or stacked difficulty that undermine the intended experience. Frame uncertain effects on play as testable hypotheses.

## Resolve overlapping rules

Trace one input through the affected rules in order. Look for explicit precedence. Preserve settled decisions. If an unresolved choice affects gameplay, scope or acceptance criteria, show the trade-off and ask the user before committing it to a rule or test. Continue unaffected work. Resolve delegated decisions with a brief rationale and handle minor, reversible details without asking. A new observation can motivate a revision without silently replacing an approved rule.

For balance data, simulations or tuning changes, read [Balance checks](references/balance.md). Distinguish the trial range, the selected value and the enforced bound. Check the boundary and both sides. If a limit defeats the requested effect, explain why before changing it.

For changes that affect pacing, trace one consequence across systems through the next decision. Compare rewards per encounter and per minute, progression, difficulty and time to finish where relevant. Flag assumptions and where a playtest could disprove the chain.

## Build the views

| Deliverable | Include |
| --- | --- |
| [Design index and detailed rules](assets/design-index.md) | A readable loop or flow diagram, links to relevant subsystems, owning rules and their relationships |
| [Feature spec](assets/feature-spec.md) | Player-visible behavior, current implementation or prototype status, and links to the detailed rule and requirement |
| [Implementation PRD](assets/prd.md) | Stable IDs, conditions, outcomes, exceptions and ordering, dependencies, and observable acceptance criteria |

Use a diagram for state or player flow. For balance work, state units, the formula and its assumptions, and show the resulting curve when it answers a design question. For UI work, show the important states in a flow or a static mockup when helpful. Distinguish confirmed decisions, provisional numbers, and unresolved questions.

## Plan scenes and transitions

When designing a game or revising its flow, identify each relevant play space, its purpose, objects and systems. Distinguish UI changes from reusing, resetting, loading or releasing a space. Explain when reuse or reloading matters to play. Keep proposed technical choices separate from required behavior. A single space may need only state changes.

For each transition, specify who or what triggers it, what persists, resets or ends, and what must be ready before play and input resume. Link these rules to observable PRD checks. Where transitions can overlap or fail, define priority, cancellation, recovery and how to handle late results.

## Plan asset work

When planning assets, trace each feature and gameplay scene to independently producible and testable tasks. In the project's format, record where each asset is used, quantity and unit, production specs, dependencies and observable acceptance criteria. Flag unknowns. Order work by dependency and separate prototype needs from later work.

Count shared originals once, link variants to their sources and distinguish reuse from new work. Cross-check the plan against feature specs for gaps, duplicates and inconsistent totals. For planning requests, leave asset creation out of scope.

## Finish the requested work

Check links and IDs. Compare affected values, formulas and acceptance criteria against their owning rules for the same build. Cite conflicting sources and distinguish intentional variants from unexplained differences. Try a plausible broken implementation that could still pass. When editing, add an observation that exposes it or flag the missing decision. In a review, report the gap and the check that would reveal it. A feature is ready for implementation when an implementer can tell what triggers it, what happens, which rule takes precedence, and how to check it. Record existing behavior separately when a prototype covers only part of the target.

Flag checks made stale by changed rules, data or dependencies. Preserve older results with their original build. For a document-only request, deliver the affected specs. If the user also wants a playable change, establish the rule first and proceed to implementation and verification within their scope, using the feature workflow if available. For a playable-only request with established rules, route directly to the implementation task.
