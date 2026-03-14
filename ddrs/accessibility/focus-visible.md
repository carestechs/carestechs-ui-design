# Focus Visible — Focus Indicator Accessibility Requirements

**Category:** accessibility
**Status:** Active
**Requires:** ddrs/interactions/focus-ring.md
**Conflicts with:** None

## Decision
All interactive elements must have visible focus indicators that meet WCAG 2.4.7 (Focus Visible) using the `focus-visible` pseudo-class, ensuring that keyboard navigation is fully supported without degrading the mouse/touch experience.

## Rationale
- WCAG 2.4.7 (Focus Visible) is a Level AA requirement: any keyboard-operable interface must have a visible focus indicator.
- Using `focus-visible` instead of `focus` prevents focus rings from appearing on mouse clicks, which was the historical reason designers removed focus styles — leading to inaccessible products.
- A 3:1 contrast requirement for focus indicators ensures they are visible on a variety of backgrounds, not just white.
- Logical tab order ensures users can navigate forms, toolbars, and navigation without confusion — it should match the visual order of elements.

## Constraints (non-negotiable for AI)
- MUST use `focus-visible` (not `focus`) for all keyboard-triggered focus indicators.
- MUST ensure focus indicators have at least 3:1 contrast ratio against the adjacent background color.
- MUST apply `focus-visible:outline-none` with a replacement `focus-visible:ring-*` to override browser default outlines with the design system's ring style.
- MUST support full tab navigation through all interactive elements: links, buttons, inputs, selects, textareas, checkboxes, radio buttons, toggles, custom dropdowns, modals.
- MUST ensure tab order follows the logical reading/visual order of elements — use DOM order, not `tabindex` values, to control sequence.
- MUST trap focus inside modal dialogs — Tab and Shift+Tab should cycle within the modal while it is open.
- NEVER use `outline: none`, `outline: 0`, or `*:focus { outline: none }` as a global style without providing a visible replacement indicator.
- NEVER use `tabindex` values greater than 0 — they disrupt the natural tab order and create maintenance problems.
- NEVER make non-interactive elements (plain text, containers, decorative images) focusable unless they have an explicit interactive role.
