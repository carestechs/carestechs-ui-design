# Modern Minimal Profile

**Description:** Clean, airy design for content-focused applications. Generous whitespace, elevated cards, and soft colors create a calm, focused experience.
**Target:** Content platforms, portfolio apps, note-taking tools, documentation sites, blogs

## Visual Identity

- **Primary color:** Sky (#0EA5E9 / Tailwind `sky-500`) — fresh, modern, approachable
- **Fonts:** Poppins for headings (geometric, distinctive), Inter for body (neutral, highly legible)
- **Card style:** Elevated (shadow-sm default, shadow-md on hover) — clean depth
- **Overall tone:** Spacious, calm, content-first, generous whitespace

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

### Responsive (1 of 2 — desktop-first excluded)
- `ddrs/responsive/breakpoints.md`
- `ddrs/responsive/mobile-first.md`

**Excluded:** `ddrs/responsive/desktop-first.md` (conflicts with mobile-first; content apps prioritize mobile reading)

**Total: 29 DDRs**

## Token Overrides

### Colors

| Token | Hex | Tailwind Equivalent | Usage |
|-------|-----|-------------------|-------|
| `primary` | #0EA5E9 | `sky-500` | Primary actions, active states, links |
| `primary-light` | #E0F2FE | `sky-100` | Hover backgrounds, selected states |
| `primary-dark` | #0284C7 | `sky-600` | Active/pressed states |
| `on-primary` | #FFFFFF | `white` | Text on primary backgrounds |
| `secondary` | #8B5CF6 | `violet-500` | Secondary actions, accents |
| `on-secondary` | #FFFFFF | `white` | Text on secondary backgrounds |
| `neutral-50` | #F8FAFC | `slate-50` | Page backgrounds |
| `neutral-100` | #F1F5F9 | `slate-100` | Subtle backgrounds |
| `neutral-200` | #E2E8F0 | `slate-200` | Borders, dividers |
| `neutral-300` | #CBD5E1 | `slate-300` | Input borders |
| `neutral-500` | #64748B | `slate-500` | Secondary text |
| `neutral-700` | #334155 | `slate-700` | Body text |
| `neutral-900` | #0F172A | `slate-900` | Headings |
| `success` | #10B981 | `emerald-500` | Success states |
| `warning` | #F59E0B | `amber-500` | Warning states |
| `error` | #EF4444 | `red-500` | Error states |
| `info` | #0EA5E9 | `sky-500` | Info states (same as primary) |

### Typography

| Property | Value |
|----------|-------|
| Heading font | Poppins |
| Body font | Inter |
| h1 | 2.25rem (36px) / weight 700 / line-height 1.2 |
| h2 | 1.75rem (28px) / weight 600 / line-height 1.3 |
| h3 | 1.25rem (20px) / weight 600 / line-height 1.4 |
| body | 1rem (16px) / weight 400 / line-height 1.6 |
| body-sm | 0.875rem (14px) / weight 400 / line-height 1.5 |
| caption | 0.75rem (12px) / weight 400 / line-height 1.4 |

> **Note:** Larger line-heights (1.6 for body) improve readability for content-heavy pages. Poppins gives headings a modern, distinctive character.

### Spacing

| Override | Value | Reason |
|----------|-------|--------|
| Card padding | `p-6` (24px) instead of `p-4` | More breathing room for content cards |
| Section gaps | `gap-8` (32px) instead of `gap-6` | More generous vertical rhythm |
| Page padding | `py-8` instead of `py-6` | Extra top/bottom whitespace |

## Behavioral Overrides

- **cards:** Elevated variant — use `shadow-sm` by default, `hover:shadow-md` on clickable cards. No border on elevated cards (shadow provides visual boundary).
- **layout/content-width:** Use `max-w-5xl` (1024px) instead of `max-w-7xl` for reading-focused pages. Full-width for dashboards still uses `max-w-7xl`.
- **components/buttons:** Slightly more rounded — use `rounded-lg` instead of `rounded-md` for a softer feel.
- **interactions/hover-states:** Card hover uses `hover:shadow-md hover:-translate-y-0.5 transition-all duration-200` for a subtle lift effect.
