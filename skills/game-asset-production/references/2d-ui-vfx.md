# 2D, UI and effects

## Prepare the set

Derive canvas, safe area, pivot, density and frame timing from the target layout and import settings. Keep layers editable. Clean masks and inspect edges on light and dark backgrounds. Check alpha handling, atlas padding and sampling after import. For pixel art, preserve the intended grid and test scaled output in motion.

Lay icons side by side at their smallest supported size. Compare silhouette, margins, stroke and visual weight across states. If two choices merge, revise their shapes and repeat the comparison. Scrub sprite sequences against a fixed anchor to detect jitter.

## Test surfaces and effects

Repeat tiles across a surface at gameplay distances. Check seams, obvious repetition and texture bleed under filtering. Test material channels and shader parameters under actual lighting. If a seam appears only after packing, inspect wrapping and padding before repainting.

For effects, align origin, direction, frame order, duration and sound with the gameplay event. Check interruption, rapid retriggers and cleanup. Test the busiest overlap for obscured targets, flashes and excess draw cost. Compare reduced layers, coverage or shader complexity with the same camera and event timing. Preserve the cue that informs the next action.
