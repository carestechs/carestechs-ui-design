# Mobile-First — Mobile-First Responsive Strategy

**Category:** responsive
**Status:** Active
**Requires:** ddrs/responsive/breakpoints.md
**Conflicts with:** ddrs/responsive/desktop-first.md

## Decision
Write base CSS/Tailwind styles targeting the mobile viewport (< 640px), then progressively enhance for larger screens using Tailwind's responsive prefixes (`sm:`, `md:`, `lg:`, `xl:`, `2xl:`). Mobile is the default; desktop is the enhancement.

## Rationale
- Mobile-first aligns with Tailwind's built-in responsive system, which uses `min-width` media queries. Base classes apply to all viewports, and responsive prefixes layer on enhancements for wider screens.
- Starting from the most constrained viewport forces designers and developers to prioritize content and functionality, resulting in cleaner, more focused interfaces at every size.
- Mobile traffic accounts for over 50% of web traffic globally — designing for mobile first ensures the majority use case is well-served by default.
- Progressive enhancement is inherently more resilient: if a responsive prefix fails to load, the mobile layout still works. Desktop-first degradation can result in broken layouts on mobile.

## Constraints (non-negotiable for AI)
- MUST write base Tailwind classes for the mobile viewport (< 640px) — these classes have no responsive prefix.
- MUST use responsive prefixes (`sm:`, `md:`, `lg:`, etc.) to progressively add desktop enhancements, not to fix mobile breakage.
- MUST stack content vertically (`flex-col`) on mobile and switch to horizontal or multi-column layouts on `md` or `lg` (e.g., `flex-col md:flex-row`).
- MUST use single-column grids on mobile (`grid-cols-1`) and expand to multi-column on larger viewports (e.g., `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`).
- MUST hide non-essential desktop UI (sidebars, secondary panels, decorative elements) on mobile using `hidden lg:block` or `lg:flex`.
- MUST ensure touch targets are at least 44x44px on mobile — use `min-h-[44px] min-w-[44px]` for interactive elements.
- MUST use full-width buttons (`w-full`) on mobile and allow auto-width (`sm:w-auto`) on larger screens.
- NEVER write desktop styles as the base (unprefixed) classes and then use responsive prefixes to "fix" mobile — this is desktop-first, not mobile-first.
- NEVER hide critical content or primary navigation on mobile — simplify the presentation but keep functionality accessible.
- NEVER use horizontal scrolling on mobile for primary content — restructure the layout to stack or wrap instead.
