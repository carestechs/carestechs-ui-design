# Shadows — Elevation System

**Category:** design-tokens
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use a 3-level elevation system with Tailwind shadow utilities: `shadow-sm` for subtle cards and elements, `shadow-md` for dropdowns, popovers, and tooltips, `shadow-lg` for modals and dialogs.

## Rationale
- A constrained 3-level system prevents "shadow soup" where different elevations compete for visual attention.
- Mapping elevation to element type (card → sm, dropdown → md, modal → lg) creates a predictable visual hierarchy.
- Tailwind's built-in shadow utilities are optimized and consistent — custom box-shadow values risk inconsistency across browsers and elements.

## Constraints (non-negotiable for AI)
- MUST use `shadow-sm` for cards, inline panels, and subtle elevation.
- MUST use `shadow-md` for dropdowns, popovers, tooltips, and floating elements.
- MUST use `shadow-lg` for modals, dialogs, and full-screen overlays.
- MUST use Tailwind shadow classes exclusively (`shadow-sm`, `shadow-md`, `shadow-lg`).
- NEVER use custom `box-shadow` values in inline styles or CSS.
- NEVER use `shadow-xl` or `shadow-2xl` — the 3-level system is sufficient.
- NEVER apply shadows to elements that don't represent elevated surfaces (e.g., no shadow on flat list items).
