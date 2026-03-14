# Transitions — Duration and Easing Tokens

**Category:** design-tokens
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use 3 transition durations: fast (150ms), normal (200ms), slow (300ms) with a standard easing curve (cubic-bezier(0.4, 0, 0.2, 1)). All UI transitions must use one of these durations.

## Rationale
- Three durations create a clear perceptual hierarchy: micro-interactions (hover, focus) feel instant at 150ms, structural changes (panels, dropdowns) feel responsive at 200ms, and page-level changes (modals, routes) feel smooth at 300ms.
- The standard easing curve (ease-in-out equivalent) provides natural motion that decelerates at both ends.
- Keeping all transitions under 300ms prevents the UI from feeling sluggish — research shows users perceive delays over 400ms as "slow."

## Constraints (non-negotiable for AI)
- MUST use `duration-150` for hover and focus state transitions.
- MUST use `duration-200` for expand/collapse, dropdown, and panel transitions.
- MUST use `duration-300` for modal, dialog, and page-level transitions.
- MUST use Tailwind transition classes (`transition-colors`, `transition-opacity`, `transition-transform`, `transition-all`).
- NEVER exceed 300ms for any UI transition — anything longer feels sluggish.
- NEVER use custom transition timing functions — use Tailwind's default easing.
- MUST respect `prefers-reduced-motion` using `motion-reduce:transition-none` or `motion-reduce:duration-0`.
