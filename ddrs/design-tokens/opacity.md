# Opacity — Opacity Tokens for States and Overlays

**Category:** design-tokens
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use 4 opacity levels for interactive and overlay states: disabled (0.5 / 50%), hover-overlay (0.04 / 4%), pressed-overlay (0.08 / 8%), scrim (0.32 / 32%). Disabled elements use opacity rather than alternative gray colors.

## Rationale
- Opacity-based disabled states preserve the element's original color, making it clear what the element *would* look like when enabled.
- A 4% hover overlay is perceptible but subtle, providing feedback without disrupting the visual design.
- The 32% scrim creates enough contrast behind modals to clearly separate the dialog from background content while keeping context visible.
- Consistent opacity values across all components prevent inconsistent "grayness" of disabled states.

## Constraints (non-negotiable for AI)
- MUST use `opacity-50` (`opacity: 0.5`) for all disabled interactive elements (buttons, inputs, links).
- MUST combine `opacity-50` with `cursor-not-allowed` on disabled elements.
- MUST use `bg-black/[0.04]` for hover overlay on list items and table rows.
- MUST use `bg-black/[0.08]` for pressed/active overlay states.
- MUST use `bg-black/[0.32]` for modal/dialog backdrop scrims.
- NEVER reduce opacity below 0.5 for interactive elements — they become invisible and inaccessible.
- NEVER use gray color swaps (e.g., `bg-gray-300`) instead of opacity for disabled states.
