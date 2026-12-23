---
name: game-design-docs
description: Use when writing a game design document from a concept, organizing linked game design docs, or changing documented gameplay, balance, UI, or feature specs and their implementation PRD.
---

# Game Design Docs

Produce linked design documents that people can navigate and that an implementer can use. Keep the user's language and the repository's established documentation format. If the request is an explanation or comparison, inspect the relevant materials and answer at that scope.

## Locate the owning rule

- Read repository instructions and find the existing design index, feature specs, implementation PRD, and detailed rules. Preserve existing locations, IDs, and valid links. Use the desired player outcome to find the owning rule when a request names no file or ID.
- For a new design, extract the loop, meaningful choices, session boundaries, and unresolved decisions from the concept. Create only the sections that support the requested scope. Prefer Markdown when the project lacks a convention.
- For a revision, edit the owning detailed rule first. Follow only the affected links into features, PRD requirements, UI or other dependent rules. Keep requirements with unchanged meaning and existing IDs. Add an ID when a distinct behavior needs independent verification.
- Keep one authoritative detailed rule and link to it from shorter views. If an existing generator owns a derived document, update the source and refresh the output through the project's workflow. The user should be able to request a gameplay outcome in plain language without choosing IDs or updating criteria themselves.

## Build the views

| Deliverable | Include |
| --- | --- |
| [Design index and detailed rules](assets/design-index.md) | A readable loop or flow diagram, links to relevant subsystems, owning rules and their relationships |
| [Feature spec](assets/feature-spec.md) | Player-visible behavior, current implementation or prototype status, and links to the detailed rule and requirement |
| [Implementation PRD](assets/prd.md) | Stable IDs, conditions, outcomes, exceptions and ordering, dependencies, and observable acceptance criteria |

Use a diagram for state or player flow. For balance work, state units, the formula and its assumptions, and show the resulting curve when it answers a design question. For UI work, show the important states in a flow or a static mockup when helpful. Distinguish confirmed decisions, provisional numbers, and unresolved questions.

## Finish the requested work

Check links and IDs, consistency across views, and each affected criterion. A feature is ready for implementation when an implementer can tell what triggers it, what happens, which rule takes precedence, and how to check it. Record existing behavior separately when a prototype covers only part of the target.

For a document-only request, deliver the affected specs. If the user also wants a playable change, establish the rule first and proceed to implementation and verification within their scope, using the feature workflow if available. For a playable-only request with established rules, route directly to the implementation task.
