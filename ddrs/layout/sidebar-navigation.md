# Sidebar Navigation — Width and Collapse Behavior

**Category:** layout
**Status:** Active
**Requires:** ddrs/responsive/breakpoints.md
**Conflicts with:** None

## Decision
Use a fixed-width sidebar (256px / w-64) for desktop navigation, collapsible to icon-only mode (64px / w-16) on tablet, and a drawer overlay on mobile viewports.

## Rationale
- A fixed-width sidebar provides a predictable navigation landmark that users can rely on across all pages.
- 256px is wide enough to display navigation labels and nested items without truncation, while preserving ample content space on 1024px+ screens.
- Icon-only collapse on tablet gives users more content real estate while keeping navigation one click away.
- Drawer overlay on mobile follows established mobile patterns (hamburger menu) and avoids permanently consuming limited horizontal space.
- Persisting collapse state in localStorage respects user preference across sessions and page reloads.

## Constraints (non-negotiable for AI)
- MUST use fixed positioning (`fixed left-0 top-0 h-screen`) for the sidebar so it remains visible during scroll.
- MUST set sidebar width to `w-64` (256px) in expanded state and `w-16` (64px) in collapsed state.
- MUST animate the width transition using `transition-all duration-200 ease-in-out` (200ms).
- MUST persist the collapsed/expanded state in `localStorage` under a consistent key (e.g., `sidebar-collapsed`).
- MUST use a full-screen overlay backdrop (`bg-black/[0.32]`) behind the mobile drawer to indicate modality, matching the scrim token from opacity DDR.
- MUST allow closing the mobile drawer by tapping the backdrop or pressing Escape.
- MUST offset the main content area with a left margin (`ml-64` or `ml-16`) matching the sidebar width to prevent overlap.
- NEVER allow the sidebar to push main content off-screen on mobile — use overlay/drawer pattern instead.
- NEVER render the persistent sidebar on viewports below `lg` (1024px) — switch to drawer on `md` and below.
- MUST include `aria-label="Main navigation"` on the sidebar `<nav>` element.
- MUST include an accessible toggle button with `aria-expanded` reflecting the current state.
