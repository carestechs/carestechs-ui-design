# Focus Ring — Focus Indicator Patterns for Keyboard Navigation

**Category:** interactions
**Status:** Active
**Requires:** ddrs/design-tokens/color-palette.md
**Conflicts with:** None

## Decision
Use a 2px offset ring in the primary brand color for `focus-visible` states on all interactive elements, ensuring keyboard users always have a clear indicator of the currently focused element.

## Rationale
- `focus-visible` triggers only on keyboard navigation (Tab, Shift+Tab, arrow keys), not on mouse clicks, which avoids the common complaint of "ugly blue outlines" appearing on clicked buttons.
- A 2px ring with 2px offset provides clear visibility without overlapping the element's content or borders.
- Using the primary brand color for focus rings ensures they feel intentional and designed rather than like browser defaults.
- Ring offset ensures the focus indicator is distinct from the element's own border, improving visibility on bordered elements like inputs and buttons.

## Constraints (non-negotiable for AI)
- MUST use `focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary` on all interactive elements (buttons, links, inputs, selects, checkboxes, radio buttons, toggles).
- MUST use `focus-visible` (not `focus`) to prevent focus rings from appearing on mouse interaction.
- MUST apply `focus-visible:outline-none` alongside the ring utilities to replace the browser default outline with the custom ring.
- MUST ensure the focus ring is visible against both light backgrounds (white, gray-50) and dark backgrounds (gray-800, gray-900) — use `ring-offset-white` for light and `ring-offset-gray-900 dark:ring-offset-gray-900` for dark mode.
- NEVER remove focus indicators entirely with `outline: none` or `outline: 0` without providing the ring replacement.
- NEVER use a focus ring color that has less than 3:1 contrast ratio against the element's background.
- MUST ensure custom components (dropdowns, date pickers, custom selects) implement the same focus ring pattern as native elements.
