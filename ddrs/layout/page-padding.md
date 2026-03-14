# Page Padding — Consistent Vertical and Horizontal Spacing

**Category:** layout
**Status:** Active
**Requires:** ddrs/design-tokens/spacing-scale.md
**Conflicts with:** None

## Decision
Use `py-6` (24px) for page-level vertical padding and `gap-6` (24px) for spacing between major sections within pages. Use `pt-4` (16px) for section headings within a page to create visual hierarchy.

## Rationale
- Consistent vertical padding across all pages creates a predictable rhythm and prevents the visual "jitter" users experience when navigating between pages with different spacing.
- 24px (1.5rem) is a comfortable default that provides breathing room without wasting vertical space on content-rich screens.
- Using Tailwind's `gap` utility on flex/grid containers is more maintainable than manually adding margin to individual children, and it avoids the "last-child margin" problem.
- A smaller `pt-4` for section headings within a page creates a subtle but clear visual grouping that distinguishes intra-page sections from page-level spacing.

## Constraints (non-negotiable for AI)
- MUST use `py-6` on the page-level content wrapper for top and bottom padding.
- MUST use `gap-6` (via `flex flex-col gap-6` or `grid gap-6`) between major page sections (e.g., header area, filters, data table, pagination).
- MUST use `pt-4` for section headings within a page to separate them from the content above.
- MUST apply spacing using Tailwind gap/padding utilities — never use raw pixel values in inline styles.
- NEVER use different page-level padding values (e.g., `py-4` on one page and `py-8` on another) unless a DDR or profile explicitly overrides this for a particular page type or visual identity.
- NEVER use `margin-bottom` on section children for inter-section spacing — use `gap` on the parent container instead.
- MUST ensure that page padding works correctly inside the content width container (stacks inside `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`).
