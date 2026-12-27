---
name: game-production
description: Use for game project setup and architecture, integrating systems and assets into playable milestones, vertical slices, playtest feedback, project status and next steps, build planning, packaging, release checks and patches. Use game-feature-workflow for a single mechanic, bug or focused prototype.
---

# Game Production

Work in the user's language. Follow project conventions. For planning, status or review alone, deliver only the requested analysis or documents. For a build request, carry the work through integration, packaging and verification as far as the target allows.

## Choose the playable outcome

Identify the target platform and inspect any existing build, entry point and build commands. Follow the concept or implementation PRD to the player action, expected result, exclusions and acceptance checks. Reuse settled decisions. Ask before settling choices that materially affect play, scope, the technology stack or saved progress. Use reversible defaults elsewhere and continue independent work.

Read only the guides needed for this task.

- [Architecture](references/architecture.md) for project setup, system boundaries, state ownership or runtime integration.
- [Milestones](references/milestones.md) for prototype handoff, vertical slices, scope estimates, playtests and stage decisions.
- [Project status](references/project-status.md) to assess progress, blockers or what to do next.
- [Release](references/release.md) for candidate QA, localization, accessibility, save compatibility, shipping and patch recovery.

## Assemble the build

Identify the target device and agreed performance budgets. Establish a runnable entry point and repeatable build. Respect the current feature and content freezes. Define completion by what a player can do in the target build.

Order changes by dependency. Reuse approved specs. When available, use game-design-docs for outstanding rule changes, game-feature-workflow for features and game-asset-production for assets. Share IDs, formats, timing and acceptance checks so code and assets can progress independently. Use temporary assets only where they preserve the behavior and cues under test. Record replacements and deferred checks. Integrate in playable increments and rerun the affected loop after each.

## Verify the deliverable

Test the exact candidate under review or launch a fresh build through the player entry point. Exercise the intended path, failure, retry and return where applicable. Use game-feature-workflow to profile bottlenecks and fix code. Use game-asset-production for asset optimization. Reproduce the failure or measure a baseline, then retest on the same target. Separate automated coverage from what players actually noticed or felt.

For integration work, add build-specific outcomes to the existing verification record when in scope. Reuse evidence for unchanged inputs. Route discrepancies to the owning rule, implementation or asset and retest affected paths after changes. Report build location, version, target, tested paths, evidence, blockers and outstanding checks. Publish or distribute only with explicit authorization.
