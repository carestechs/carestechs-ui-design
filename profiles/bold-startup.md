# Bold Startup Profile

**Description:** High-energy, bold design for consumer-facing products. Dark surfaces, vibrant accents, and high contrast drive engagement and visual excitement.
**Target:** Consumer apps, startup landing pages, social platforms, gaming dashboards, creative tools

## Visual Identity

- **Primary color:** Orange (#EA580C / Tailwind `orange-600`) — energetic, action-oriented
- **Secondary color:** Cyan (#06B6D4 / Tailwind `cyan-500`) — vibrant contrast accent
- **Surface:** Dark (#1E1E2E) — modern, immersive, reduces eye strain
- **Fonts:** Inter with bold weights (400 body, 600 headings/subheadings, 700 h1) — punchy, confident
- **Card style:** Dark elevated (dark bg + shadow + subtle border) — rich depth
- **Overall tone:** Bold, energetic, high contrast, visually dense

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

**Excluded:** `ddrs/responsive/desktop-first.md` (conflicts with mobile-first; consumer apps prioritize mobile experience)

**Total: 29 DDRs**

## Token Overrides

### Colors

| Token | Hex | Tailwind Equivalent | Usage |
|-------|-----|-------------------|-------|
| `primary` | #EA580C | `orange-600` | Primary actions, CTAs, highlights |
| `primary-light` | #FB923C | `orange-400` | Hover states on dark surfaces |
| `primary-dark` | #C2410C | `orange-700` | Active/pressed states |
| `on-primary` | #FFFFFF | `white` | Text on primary backgrounds |
| `secondary` | #06B6D4 | `cyan-500` | Secondary actions, accents, links |
| `on-secondary` | #FFFFFF | `white` | Text on secondary backgrounds |
| `surface` | #1E1E2E | — (custom) | Page background, main surface |
| `surface-container` | #2A2A3C | — (custom) | Card backgrounds, elevated surfaces |
| `surface-bright` | #363649 | — (custom) | Hover backgrounds, active states |
| `on-surface` | #F1F5F9 | `slate-100` | Primary text on dark surfaces |
| `on-surface-secondary` | #94A3B8 | `slate-400` | Secondary text on dark surfaces |
| `neutral-200` | #475569 | `slate-600` | Borders on dark backgrounds |
| `neutral-700` | #CBD5E1 | `slate-300` | Light borders, dividers |
| `success` | #22C55E | `green-500` | Success states (brighter for dark bg) |
| `warning` | #EAB308 | `yellow-500` | Warning states (brighter for dark bg) |
| `error` | #EF4444 | `red-500` | Error states |
| `info` | #06B6D4 | `cyan-500` | Info states (same as secondary) |

### Typography

| Property | Value |
|----------|-------|
| Heading font | Inter |
| Body font | Inter |
| h1 | 2.5rem (40px) / weight 700 / line-height 1.1 |
| h2 | 1.75rem (28px) / weight 600 / line-height 1.2 |
| h3 | 1.25rem (20px) / weight 600 / line-height 1.3 |
| body | 1rem (16px) / weight 400 / line-height 1.5 |
| body-sm | 0.875rem (14px) / weight 400 / line-height 1.5 |
| caption | 0.75rem (12px) / weight 400 / line-height 1.4 |

> **Note:** Three weights (400, 600, 700) per typography-scale DDR constraint. Bold h1 (700) and semibold h2/h3 (600) create a confident, high-energy feel while staying within the allowed weight set.

### Spacing

Standard scale — no overrides. Dark interfaces benefit from standard density.

## Behavioral Overrides

- **cards:** Dark cards using `bg-surface-container` (#2A2A3C) with `border border-neutral-200/20` (subtle border) and `shadow-md`. Hover: `hover:border-primary/40 hover:shadow-lg`.
- **components/buttons:** Primary button uses `hover:scale-[1.02] hover:shadow-md transition-all duration-150` for a punchy hover effect. Ghost buttons use `text-on-surface hover:bg-surface-bright`.
- **components/tables:** Dark table with `bg-surface` background, `border-neutral-200/20` borders. Row hover uses `hover:bg-surface-bright`. Text uses `text-on-surface`.
- **components/forms:** Dark inputs with `bg-surface-container border-neutral-200/30 text-on-surface`. Focus ring uses `ring-primary`.
- **components/navigation:** Dark sidebar with `bg-surface` background. Active item uses `bg-primary/20 text-primary`. Default items use `text-on-surface-secondary hover:bg-surface-bright`.
- **interactions/hover-states:** More pronounced hover — `scale(1.02)` on cards, `brightness-110` on buttons.
- **states/skeleton-loading:** Use `bg-surface-bright animate-pulse` instead of `bg-neutral-200` for dark mode skeletons.
- **states/empty-state:** Use `text-on-surface-secondary` for descriptions, primary CTA button stays orange.
- **states/error-state:** Error banner uses `bg-error/20 border-error/40` on dark surface.
