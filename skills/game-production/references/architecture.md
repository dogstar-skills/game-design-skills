# Project setup and system boundaries

## Establish a baseline

Inspect existing runtime versions, locked dependencies, configuration, build scripts and startup path. Reuse the project's stack. For a new project, select the smallest setup that supports the target and current risk. Confirm consequential choices before committing to them. Record prerequisites and repeatable build and launch commands in the existing project guide when setup changes.

Run the starting build from a clean output location. Check that required data, imports and settings travel with the deliverable. Separate pre-existing failures from new ones.

## Trace a playable path

Follow one input through simulation, state changes, presentation and persistence. For each handoff identify the authoritative writer, readers, data shape and units, call or event, delivery order and failure response. Separate saved facts from derived and transient state. Resolve competing writers and circular startup dependencies before adding abstractions.

For transitions, trace creation, readiness, input enablement, cancellation and cleanup. Exercise delayed results and repeated entry. Check for duplicate input handlers, stale events and resources left alive after exit. Where timing matters, vary rendering cadence while keeping simulated time and inputs comparable. Check equivalent gameplay outcomes. For shared sessions, identify who resolves conflicting updates and how peers recover.
