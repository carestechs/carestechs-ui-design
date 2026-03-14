# Corporate Clean Profile

**Description:** Clean, professional design for B2B/enterprise applications. Emphasizes readability, information density, and professional trust.
**Target:** Enterprise SaaS, admin dashboards, internal tools, CRM systems

## Visual Identity

- **Primary color:** Blue (#2563EB / Tailwind `blue-600`) — trustworthy, professional
- **Secondary color:** Purple (#7C3AED / Tailwind `purple-600`) — distinctive accent
- **Font:** Inter for both headings and body — neutral, highly legible
- **Card style:** Flat (border-only, no shadows) — clean, no visual noise
- **Overall tone:** Calm, structured, information-dense

## Included DDRs

### Design Tokens (all 7)
- `ddrs/design-tokens/color-palette.md`
- `ddrs/design-tokens/typography-scale.md`
- `ddrs/design-tokens/spacing-scale.md`
- `ddrs/design-tokens/shadows.md`
- `ddrs/design-tokens/border-radius.md`
- `ddrs/design-tokens/opacity.md`
- `ddrs/design-tokens/transitions.md`

### Components (all 7)
- `ddrs/components/buttons.md`
- `ddrs/components/cards.md`
- `ddrs/components/tables.md`
- `ddrs/components/forms.md`
- `ddrs/components/modals.md`
- `ddrs/components/navigation.md`
- `ddrs/components/badges-chips.md`

### Layout (all 3)
- `ddrs/layout/sidebar-navigation.md`
- `ddrs/layout/content-width.md`
- `ddrs/layout/page-padding.md`

### Interactions (all 3)
- `ddrs/interactions/transitions.md`
- `ddrs/interactions/hover-states.md`
- `ddrs/interactions/focus-ring.md`

### States (all 4)
- `ddrs/states/skeleton-loading.md`
- `ddrs/states/spinner.md`
- `ddrs/states/empty-state.md`
- `ddrs/states/error-state.md`

### Accessibility (all 3)
- `ddrs/accessibility/wcag-contrast.md`
- `ddrs/accessibility/focus-visible.md`
- `ddrs/accessibility/aria-live.md`

### Responsive (1 of 2 — mobile-first excluded)
- `ddrs/responsive/breakpoints.md`
- `ddrs/responsive/desktop-first.md`

**Excluded:** `ddrs/responsive/mobile-first.md` (conflicts with desktop-first; enterprise apps are primarily used on desktop)

**Total: 29 DDRs**

## Token Overrides

### Colors

| Token | Hex | Tailwind Equivalent | Usage |
|-------|-----|-------------------|-------|
| `primary` | #2563EB | `blue-600` | Primary actions, active states, links |
| `primary-light` | #DBEAFE | `blue-100` | Hover backgrounds, selected rows |
| `primary-dark` | #1D4ED8 | `blue-700` | Active/pressed states |
| `on-primary` | #FFFFFF | `white` | Text on primary backgrounds |
| `secondary` | #7C3AED | `purple-600` | Secondary actions, accents |
| `on-secondary` | #FFFFFF | `white` | Text on secondary backgrounds |
| `neutral-50` | #F8FAFC | `slate-50` | Page backgrounds |
| `neutral-100` | #F1F5F9 | `slate-100` | Card backgrounds, alternate rows |
| `neutral-200` | #E2E8F0 | `slate-200` | Borders, dividers |
| `neutral-300` | #CBD5E1 | `slate-300` | Input borders, disabled borders |
| `neutral-500` | #64748B | `slate-500` | Placeholder text, secondary text |
| `neutral-700` | #334155 | `slate-700` | Body text, labels |
| `neutral-900` | #0F172A | `slate-900` | Headings, primary text |
| `success` | #16A34A | `green-600` | Success states, active badges |
| `warning` | #CA8A04 | `yellow-600` | Warning states, pending badges |
| `error` | #DC2626 | `red-600` | Error states, destructive actions |
| `info` | #2563EB | `blue-600` | Info states (same as primary) |

### Typography

| Property | Value |
|----------|-------|
| Heading font | Inter |
| Body font | Inter |
| h1 | 1.875rem (30px) / weight 700 / line-height 1.2 |
| h2 | 1.5rem (24px) / weight 600 / line-height 1.3 |
| h3 | 1.25rem (20px) / weight 600 / line-height 1.4 |
| body | 0.875rem (14px) / weight 400 / line-height 1.5 |
| body-sm | 0.8125rem (13px) / weight 400 / line-height 1.5 |
| caption | 0.75rem (12px) / weight 400 / line-height 1.4 |

> **Note:** Body text uses 14px (not 16px) for higher information density typical of enterprise applications.

### Spacing

Standard scale — no overrides from the default DDR values.

## Behavioral Overrides

- **cards:** Use flat variant only (border `border-neutral-200`, no `shadow-sm`). Cards use `bg-white` with `border` for clean, flat appearance.
- **buttons:** Subtle hover — no `scale` transforms. Use `hover:bg-primary/90` only.
- **layout/sidebar:** Always expanded on desktop (`lg:` and above). No collapse animation on desktop — collapse only available on tablet via toggle.
- **interactions/hover-states:** No `scale(1.02)` on card hover — use `hover:border-primary/30` border color change instead.
