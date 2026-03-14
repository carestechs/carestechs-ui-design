# UI Transitions — Patterns and Timing

**Category:** interactions
**Status:** Active
**Requires:** ddrs/design-tokens/transitions.md
**Conflicts with:** None

## Decision
> **Scope note:** This DDR defines *usage patterns* (which elements use which duration). The companion `design-tokens/transitions.md` defines the *token values* themselves. Constraints are intentionally aligned between the two; this DDR is authoritative for usage guidance.

Use CSS transitions for all interactive state changes. Apply 150ms for hover and focus states, 200ms for expand/collapse and panel slide animations, and 300ms for page-level transitions such as route changes and modal appearances.

## Rationale
- CSS transitions are GPU-accelerated for transform and opacity properties, providing smooth 60fps animations without JavaScript overhead.
- The three-tier timing system (150ms / 200ms / 300ms) creates a perceptual hierarchy: micro-interactions feel instant, structural changes feel deliberate, and page transitions feel smooth without dragging.
- Using `ease-out` for entering elements and `ease-in` for leaving elements follows natural motion physics — objects accelerate as they leave and decelerate as they arrive.
- Avoiding transitions on layout properties (width, height, top, left) prevents expensive browser reflows that cause jank, especially on lower-powered devices.

## Constraints (non-negotiable for AI)
- MUST use 150ms (`duration-150`) for hover and focus state transitions (background color changes, border color changes, text color changes).
- MUST use 200ms (`duration-200`) for expand/collapse transitions (accordion panels, sidebar collapse, dropdown menus, tooltip appearance).
- MUST use 300ms (`duration-300`) for page-level transitions (modal open/close, route transitions, full-screen overlays).
- MUST use `ease-out` for elements entering the viewport or becoming visible (e.g., modal appearing, dropdown opening).
- MUST use `ease-in` for elements leaving the viewport or becoming hidden (e.g., modal closing, dropdown closing).
- MUST use Tailwind transition utilities (`transition-colors`, `transition-opacity`, `transition-transform`, `transition-all`) rather than custom CSS transition declarations.
- NEVER exceed 300ms for any UI transition — anything longer feels sluggish and blocks user interaction.
- NEVER apply `transition` on layout properties (`width`, `height`, `top`, `left`, `margin`, `padding`) that trigger browser reflow. Use `transform: scale()` or `transform: translate()` instead.
- MUST respect `prefers-reduced-motion` by disabling or shortening animations: use `motion-reduce:transition-none` or `motion-reduce:duration-0`.
