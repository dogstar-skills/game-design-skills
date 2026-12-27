---
name: game-production
description: Use for game project setup and architecture, integrating systems and assets into playable milestones, vertical slices, build planning, packaging, release checks and patches. Use game-feature-workflow for a single mechanic, bug or focused prototype.
---

# Game Production

Work in the user's language. Follow project conventions. For planning or review alone, deliver only the requested analysis or documents. For a build request, carry the work through integration, packaging and verification as far as the target allows.

## Choose the playable outcome

Identify the target platform and inspect any existing build, entry point and build commands. Follow the concept or implementation PRD to the player action, expected result, exclusions and acceptance checks. Reuse settled decisions. Ask before settling choices that materially affect play, scope, the technology stack or saved progress. Use reversible defaults elsewhere and continue independent work.

- For a prototype, isolate the smallest loop that tests the risky assumption. Carry forward observations, tested values and replacement needs. Review experimental code before reuse.
- For a vertical slice, finish one representative loop at intended quality. Check whether a player can complete it without coaching. Keep the quality and style references. Measure effort per comparable unit including revisions, integration and retesting. Compare remaining quantities at those rates with available time. Label estimates and propose scope cuts for approval.
- For an existing milestone, respect its feature and content freezes. Define completion by what a player can do in the target build.

## Assemble the build

For a new project, establish a runnable entry point and repeatable build first. Trace startup, input, state changes, feedback and recovery. Identify who owns shared state, how systems exchange it and when each dependency becomes ready or is released. Implement only the boundaries this milestone needs.

Order changes by dependency. Use game-design-docs for rule changes, game-feature-workflow for individual features and game-asset-production for deliverable assets when available. Share IDs, formats, timing and acceptance checks so code and assets can progress independently. Use temporary assets only where they preserve the behavior and cues under test. Record replacements and deferred checks. Integrate in playable increments and rerun the affected loop after each.

## Verify the deliverable

Test the exact candidate under review or launch a fresh build through the player entry point. Exercise the intended path, failure, retry and return where applicable. Reproduce regressions before fixing them and rerun the failing case. For optimization, profile first and compare the same workload on the same hardware. Separate automated coverage from what players actually noticed or felt.

For release candidates, check the actual package against the asset inventory and flag missing, temporary, untracked or unapproved content. Check relevant target settings, localization, accessibility and disclosure requirements. For patches, load a copy of a prior save, exercise any migration, make progress, save and reopen. Preserve originals and identify a rollback path. Publish or distribute only with explicit authorization.

Report the build location, version, target, tested paths, evidence, blockers and unrun checks. Route discrepancies to the owning rule, implementation or asset and retest under the same conditions after a fix.
