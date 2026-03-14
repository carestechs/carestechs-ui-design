# Desktop-First — Desktop-First Responsive Strategy

**Category:** responsive
**Status:** Active
**Requires:** ddrs/responsive/breakpoints.md
**Conflicts with:** ddrs/responsive/mobile-first.md

## Decision
Design for the desktop viewport first, creating the full-featured experience at 1024px+, then adapt the layout downward for tablet and mobile using Tailwind responsive prefixes or max-width media queries. Desktop is the primary design target; mobile is a simplified adaptation.

## Rationale
- Desktop-first is appropriate for enterprise applications, internal tools, and data-heavy dashboards where the primary user base works on desktop/laptop computers with large screens.
- Starting with the full desktop layout makes it easier to design complex multi-panel interfaces (sidebar + main + detail panel) and then decide what to collapse, stack, or hide on smaller viewports.
- For applications where mobile is a secondary use case (admin panels, analytics dashboards, developer tools), desktop-first ensures the primary experience gets the most design attention.
- Note: Tailwind's responsive prefixes use `min-width` by default, so desktop-first in Tailwind still uses the same prefix system — but the design thinking starts from desktop and simplifies downward.

## Constraints (non-negotiable for AI)
- MUST design the full desktop experience first, including multi-column layouts, sidebars, expanded navigation, and data-dense views.
- MUST use Tailwind responsive prefixes to simplify layouts for smaller screens (e.g., `lg:grid-cols-3 md:grid-cols-2 grid-cols-1` — note: in Tailwind mobile-first syntax, the base `grid-cols-1` is the mobile fallback).
- MUST collapse sidebars to drawer/overlay navigation on viewports below `lg` (1024px).
- MUST stack complex layouts (multi-column grids, side-by-side panels) to single-column on mobile.
- MUST convert horizontal navigation bars to hamburger menus or bottom navigation on mobile.
- MUST ensure that data tables either become horizontally scrollable or restructure to card-based layouts on mobile.
- MUST maintain a minimum touch target size of 44x44px on mobile for all interactive elements.
- NEVER hide critical content on mobile — simplify the presentation (collapse, stack, paginate) but keep all primary information and actions accessible.
- NEVER assume mobile users need less functionality — they need the same capabilities presented in a space-efficient way.
- NEVER use fixed-width layouts that overflow on mobile — all content must fit within the viewport width or be accessible via a controlled scroll pattern (horizontal scroll on a data table, not the whole page).
