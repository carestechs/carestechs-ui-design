# Content Width — Max Width and Centering

**Category:** layout
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use `max-w-7xl` (1280px) for the main content area with auto horizontal margins for centering. Data-heavy screens (dashboards, data tables, admin panels) use full-width mode to maximize information density.

## Rationale
- 1280px max-width keeps line lengths readable (roughly 75-90 characters for body text) on large monitors while using available space efficiently.
- Auto margins center content naturally and require no JavaScript, making the layout predictable and performant.
- Full-width mode for dashboards and data tables prevents unnecessary horizontal scrolling on data-dense screens where every pixel of width matters.
- Responsive horizontal padding ensures content never touches screen edges on any device, maintaining visual breathing room.

## Constraints (non-negotiable for AI)
- MUST use `max-w-7xl mx-auto` on the primary content wrapper to cap width at 1280px and center it.
- MUST apply responsive horizontal padding: `px-4 sm:px-6 lg:px-8` on the content container.
- MUST support a full-width variant (`max-w-full`) for dashboards, data tables, and other data-heavy screens.
- MUST apply the full-width variant via a prop, class toggle, or route-level configuration — not by removing the wrapper.
- NEVER allow content to touch the left or right screen edges — minimum horizontal padding is `px-4` (16px) at all breakpoints.
- NEVER use `max-w-screen-*` utilities — use `max-w-7xl` for consistency across the application.
- MUST ensure the content wrapper sits inside the main content area (after sidebar offset) so the max-width calculation is relative to available space, not the full viewport.
