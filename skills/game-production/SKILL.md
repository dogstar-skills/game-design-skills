---
name: game-production
description: Use for game project setup and architecture, integrating systems and assets into playable milestones, vertical slices, playtest feedback, build planning, packaging, release checks and patches. Use game-feature-workflow for a single mechanic, bug or focused prototype.
---

# Game Production

Work in the user's language. Follow project conventions. For planning or review alone, deliver only the requested analysis or documents. For a build request, carry the work through integration, packaging and verification as far as the target allows.

## Choose the playable outcome

Identify the target platform and inspect any existing build, entry point and build commands. Follow the concept or implementation PRD to the player action, expected result, exclusions and acceptance checks. Reuse settled decisions. Ask before settling choices that materially affect play, scope, the technology stack or saved progress. Use reversible defaults elsewhere and continue independent work.

Read only the guides needed for this task.

- [Architecture](references/architecture.md) for project setup, system boundaries, state ownership or runtime integration.
- [Milestones](references/milestones.md) for prototype handoff, vertical slices, scope estimates, playtests and stage decisions.
- [Release](references/release.md) for candidate QA, localization, accessibility, save compatibility, shipping and patch recovery.

## Assemble the build

Establish a runnable entry point and repeatable build. Respect the current feature and content freezes. Define completion by what a player can do in the target build.

Order changes by dependency. Use game-design-docs for rule changes, game-feature-workflow for individual features and game-asset-production for deliverable assets when available. Share IDs, formats, timing and acceptance checks so code and assets can progress independently. Use temporary assets only where they preserve the behavior and cues under test. Record replacements and deferred checks. Integrate in playable increments and rerun the affected loop after each.

## Verify the deliverable

Test the exact candidate under review or launch a fresh build through the player entry point. Exercise the intended path, failure, retry and return where applicable. Route defects and performance work through game-feature-workflow when available. Reproduce the failure or measure a baseline, then retest on the same target. Separate automated coverage from what players actually noticed or felt.

Publish or distribute only with explicit authorization. Report the build location, version, target, tested paths, evidence, blockers and unrun checks. Route discrepancies to the owning rule, implementation or asset and retest under the same conditions after a fix.
