# Breakpoints — Breakpoint Definitions

**Category:** responsive
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use Tailwind CSS default breakpoints without modification: `sm` (640px), `md` (768px), `lg` (1024px), `xl` (1280px), `2xl` (1536px). Define three primary design targets: mobile (< 640px), tablet (640px - 1023px), and desktop (1024px+).

## Rationale
- Tailwind's default breakpoints are well-tested against real device sizes and align with the most common viewport widths in global analytics data.
- Using custom breakpoints creates a maintenance burden — every developer and AI agent must remember non-standard values, and Tailwind's responsive prefix utilities would need manual extension.
- Three primary design targets (mobile, tablet, desktop) provide sufficient layout variation without over-engineering breakpoint-specific designs that are difficult to maintain.
- The `lg` breakpoint (1024px) as the desktop threshold aligns with most sidebar-based layouts becoming comfortable at that width and matches iPad Pro landscape.

## Constraints (non-negotiable for AI)
- MUST use Tailwind's default breakpoints exclusively: `sm` (640px), `md` (768px), `lg` (1024px), `xl` (1280px), `2xl` (1536px).
- MUST design and test at three breakpoints minimum: 375px (mobile, iPhone SE/standard), 768px (tablet, iPad portrait), and 1280px (desktop, standard laptop).
- MUST define explicit layout behavior at each major breakpoint — do not assume a layout "just works" at untested sizes.
- MUST use Tailwind responsive prefixes (`sm:`, `md:`, `lg:`, `xl:`, `2xl:`) for all responsive styling — never use raw `@media` queries in component styles.
- MUST treat `lg` (1024px) as the primary dividing line between "mobile/tablet" and "desktop" layouts (sidebar visible, multi-column grids, expanded navigation).
- NEVER use custom breakpoint values in `tailwind.config.js` — stick to the defaults.
- NEVER design only for one viewport width and assume it will adapt — explicitly specify responsive behavior for at least mobile and desktop.
