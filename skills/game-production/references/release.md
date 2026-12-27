# Release candidates and patches

## Check the package

Identify the exact artifact, version, platform and configuration. Use the project's acceptance criteria. Test a clean install or equivalent, launch, first session, critical loop, exit and restart outside the development environment. Record pass, failure or untested with evidence per affected path. Missing launch evidence leaves runtime checks open.

Compare the exact package against the intended shipping set in both directions. Reuse an audit only if the artifact, shipping set and permissions still match. Flag missing, unexpected, temporary, superseded or uncleared files. Reconcile credits, provenance and disclosures with the applicable store requirements and claims. Check debug settings and language review for the shipped revisions. Exercise supported languages, text scaling, focus and input methods. Test essential cues with sound muted or color distinctions removed where relevant. Report unmet commitments and release blockers separately from optional polish.

## Decide readiness

Use project requirements. A known blocking failure means **not ready**. Otherwise missing, stale or untested required evidence means **undetermined**. Only verified required checks with no blockers support **ready**. Give the reasons and the next check. Keep the candidate fixed. For a replacement candidate, check the new package and rerun affected paths.

## Protect existing players

For a hotfix, limit edits to the verified defect and necessary dependencies. Check whether old saves store IDs, copied values or both. Define defaults for absent data. When the format changes, version it and test migrations on copies of real saves from supported versions. Verify progress, intended new values and unlocks after loading, playing, saving and reopening. Check interrupted or failed writes without risking original data.

Retest adjacent behavior and the upgrade path. Identify the last known good package and how to recover saves if older builds cannot read migrated data. Specify rollback triggers and post-release checks. Release readiness alone never authorizes publishing.
