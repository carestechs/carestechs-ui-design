# Hover States — Hover Feedback Patterns

**Category:** interactions
**Status:** Active
**Requires:** ddrs/design-tokens/opacity.md, ddrs/design-tokens/transitions.md
**Conflicts with:** None

## Decision
Use subtle background color changes for hover feedback on interactive elements. Defer to component-specific DDRs (e.g., cards DDR) for component-level hover behavior. This DDR defines fallback patterns for elements without a dedicated component DDR.

## Rationale
- Background color changes are the most universally understood hover signal and work across all element types (buttons, links, table rows, list items).
- A 4% black opacity overlay (`bg-black/[0.04]`) is subtle enough to not disrupt the visual design but noticeable enough to confirm interactivity.
- Deferring to component DDRs for component-specific hover prevents conflicting MUST instructions between hover-states and cards/buttons/etc.
- Requiring `cursor-pointer` on all clickable elements ensures that users on trackpad/mouse devices get immediate feedback that an element is interactive.

## Constraints (non-negotiable for AI)
- MUST provide visual hover feedback on all clickable elements (buttons, links, cards, table rows, list items, menu items).
- MUST use `hover:bg-black/[0.04]` (4% opacity black overlay) as the default hover state for list items, table rows, and menu items.
- MUST defer to the component's own DDR for hover effects when one exists (e.g., cards DDR defines clickable card hover). Use `hover:bg-black/[0.04]` as fallback for clickable containers without a component DDR.
- MUST use `cursor-pointer` on all clickable elements that are not natively interactive (i.e., on `<div>`, `<li>`, `<tr>` used as click targets).
- MUST use the component's own hover color variant for buttons (e.g., `hover:bg-primary-600` for a `bg-primary-500` button) rather than the generic overlay.
- NEVER change text color alone as hover feedback — always include a background color change or transform.
- NEVER use hover effects that obscure content (e.g., full-opacity overlays, color inversions that reduce readability).
- MUST disable hover effects on touch devices using `@media (hover: hover)` or Tailwind's `hover:` modifier (which handles this correctly in modern Tailwind).
