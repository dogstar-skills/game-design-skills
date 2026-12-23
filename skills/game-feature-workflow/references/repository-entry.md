# Repository entry guide

1. Read local agent and project instructions. Locate existing requirements, feature documentation, and the playable entry point with the project's normal navigation.
2. Reuse any equivalent requirement or spec. When implementation needs an absent rule, add a small scoped document using the project's conventions. Record the intended behavior, trigger, states, exceptions, applicable precedence, reference to the player-facing spec or shared rule, and observable pass criteria. Separate confirmed behavior from provisional choices.
3. If the repository has no documentation convention, use `docs/game-design/prd.md` and `docs/game-design/feature-specs.md` as initial paths, with stable requirement IDs and relative links. Record the paths in the existing repository instructions or document index. If no entry point exists, use a small repository instruction file only when it helps future implementations find the documents.
4. Resume the requested implementation and verification in the same task. A narrow change needs only the rules it touches. Verification or explanation alone needs no new document hierarchy.
