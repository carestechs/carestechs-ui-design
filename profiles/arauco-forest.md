# ARAUCO Forest

**Description:** Warm earth-tone corporate identity — bark brown + eco verde + orange — forestry-to-innovation brand with geometric visual language. Captures ARAUCO's official brand system: structured, material, grounded in nature, yet modern and precise.
**Target:** Corporate portals, sustainability dashboards, B2B platforms, internal apps for companies in natural resources, forestry, or materials industries.

## Visual Identity

- **Primary color:** Orange (#EE7623 — Pantone 716 C) — CTA, action, emphasis throughout brand book
- **Secondary color:** Eco Verde (#BFB800 — Pantone 397 C) — active states, navigation highlights
- **Navigation surface:** Bark Brown (#696158 — Pantone 405 C) — sidebar/topbar background
- **Font:** Lato (web implementation of AAUX PRO, ARAUCO's specified digital font)
- **Card style:** Flat (warm-gray border, no shadows) — matches brand's structured material language
- **Overall tone:** Grounded, precise, warm-professional — not cold corporate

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

**Excluded:** `ddrs/responsive/desktop-first.md` (conflicts with mobile-first; B2B portals and sustainability dashboards benefit from mobile-first progressive enhancement)

**Total: 29 DDRs**

## Token Overrides

### Colors

| Token | Hex | Tailwind / Notes | Usage |
|-------|-----|------------------|-------|
| `primary` | #EE7623 | `orange-500` approx. — extend as `brand-orange` | CTA buttons, active states, links, emphasis |
| `primary-light` | #FBE8D4 | Custom — warm orange tint | Hover backgrounds, selected rows |
| `primary-dark` | #CC5F0F | Darker orange | Active/pressed states |
| `on-primary` | #FFFFFF | `white` | Text on orange backgrounds |
| `secondary` | #BFB800 | Custom extend as `eco-verde` — Pantone 397 C | Active nav indicators, badges, accents |
| `on-secondary` | #1A1917 | Near-black warm | Text on eco-verde backgrounds |
| `neutral-900` | #1A1917 | Near-black warm brown | Primary headings, high-emphasis text |
| `neutral-700` | #4A4540 | Dark warm-gray | Body text, labels |
| `neutral-500` | #696158 | Bark brown — Pantone 405 C | Secondary text, nav surface |
| `neutral-200` | #D9D4CF | Warm light-gray | Borders, dividers, card outlines |
| `neutral-100` | #EDE9E5 | Warm off-white | Hover backgrounds, alternate rows |
| `neutral-50` | #F5F2EF | Warm cream | Page background |
| `surface` | #FFFFFF | `white` | Card and content surfaces |
| `surface-container` | #F5F2EF | Warm cream — matches `neutral-50` | Page-level background (not pure white) |
| `nav-surface` | #696158 | Bark brown — Pantone 405 C | Sidebar and topbar background |
| `nav-text` | #FFFFFF | `white` | Text and icons on nav surface |
| `nav-active` | #BFB800 | Eco verde | Active nav item border indicator and text |
| `success` | #4A7A59 | Muted forest green | Success states, positive badges |
| `warning` | #EE7623 | Same as `primary` — orange | Warning states (aligned with brand accent) |
| `error` | #C0392B | Standard red | Error states, destructive actions |
| `info` | #696158 | Bark brown | Informational elements, neutral notices |

> **Color note:** `primary` is Orange (#EE7623), not Brown. Orange is ARAUCO's CTA/action/emphasis color per the brand book (chapter dividers, product accents, slogan keyword highlight). Bark Brown (#696158) is used as the navigation surface and neutral mid-tone. Eco Verde (#BFB800) is reserved for active/highlight states only — not used as a fill for large areas due to low contrast on white.

### Typography

| Property | Value |
|----------|-------|
| Heading font | Lato |
| Body font | Lato |
| `display` | 2.5rem (40px) / weight 700 / line-height 1.1 |
| `h1` | 2rem (32px) / weight 700 / line-height 1.2 |
| `h2` | 1.5rem (24px) / weight 600 / line-height 1.3 |
| `h3` | 1.25rem (20px) / weight 600 / line-height 1.4 |
| `body` | 0.9375rem (15px) / weight 400 / line-height 1.55 |
| `body-sm` | 0.8125rem (13px) / weight 400 / line-height 1.5 |
| `caption` | 0.75rem (12px) / weight 400 / line-height 1.4 |
| `letter-spacing` | `-0.025em` on headings and button labels |

> **Typography note:** Lato is the web implementation of AAUX PRO, ARAUCO's specified brand typeface for digital contexts. Single-family approach (headings + body both use Lato) matches the brand specification. Letter-spacing `-0.025em` approximates the brand's standard tracking of -20 units used in print.

### Spacing

Standard 4px base scale — no overrides from the default DDR values.

### Shadows

Flat-first. Matches the brand's clean, structured, material visual language.

| Context | Value |
|---------|-------|
| Cards (default) | None — border only (`border border-neutral-200`) |
| Dropdowns | `shadow-md` |
| Modals / Dialogs | `shadow-lg` |
| Elevated cards (exception) | `shadow-sm` — use only when representing an interactive item that lifts on hover |

### Border Radius

`rounded-md` (8px) throughout — clean, slightly softened corners consistent with ARAUCO's geometric precision. No override from DDR defaults.

## Behavioral Overrides

- **cards:** Flat variant only — `border border-neutral-200 bg-white`. No `shadow-sm` on default cards. No elevated variant unless the card represents a modal or dialog. Background is `bg-white` against the warm cream page background (`bg-surface-container`).
- **buttons:** No `scale` transform on hover. Primary CTA uses orange fill (`bg-primary hover:bg-primary-dark`). Button labels use Lato Bold (`font-bold`) with `tracking-[-0.025em]`. No rounded-full pill shape — use `rounded-md` only.
- **navigation:** Dark sidebar using `bg-nav-surface` (bark brown `#696158`) with `text-nav-text` (white). Active nav item: `border-l-4 border-nav-active text-nav-active` (eco-verde left indicator + eco-verde text). No collapse to icon-only at any breakpoint — full labels always visible. Secondary/sub-items use `text-neutral-200` at rest.
- **hover-states:** Subtle only — background highlight (`hover:bg-neutral-100`) with no `scale` or `translateY` lift effects. Card hover uses `hover:border-neutral-400` border darkening instead of shadow.
- **skeleton-loading:** Use `bg-neutral-100` base with `bg-neutral-200` shimmer (warm tones — never cold gray `slate-*`).
- **focus-ring:** `ring-2 ring-primary/60 ring-offset-2` — orange at 60% opacity. Applied to all interactive elements. Matches `focus-visible` DDR requirements.
- **body-background:** `bg-surface-container` (`#F5F2EF` warm cream) as the page-level background — not pure white. Content areas (cards, panels) sit on `bg-white` for contrast.
- **heading-color:** `text-neutral-700` (`#4A4540`) — warm dark, not `text-neutral-900` or pure black. Only display-size headings may use `text-neutral-900`.
- **link-color:** `text-primary` (`#EE7623` orange) with `hover:text-primary-dark` — consistent with brand's orange-as-action convention.
- **badges/chips:** Success badges use `bg-success/15 text-success`. Active/brand-accent badges use `bg-secondary/20 text-neutral-900` (eco-verde tint with dark text for contrast). Avoid pure eco-verde fill on white due to WCAG contrast limitations.

## Design Notes

### Pantone References
- **Pantone 716 C** → `#EE7623` → Brand Orange (primary/CTA)
- **Pantone 397 C** → `#BFB800` → Eco Verde (active/highlight only)
- **Pantone 405 C** → `#696158` → Bark Brown (navigation surface, neutral mid-tone)

### AAUX PRO / Lato Mapping
ARAUCO's brand book specifies AAUX PRO as the primary typeface for print and digital collateral. For web implementations, **Lato** is the recommended substitute: it shares AAUX PRO's geometric humanist character, has excellent legibility at small sizes, and is freely available via Google Fonts. Import via:
```
@import url('https://fonts.googleapis.com/css2?family=Lato:wght@400;600;700&display=swap');
```

### Geometric Visual Language
ARAUCO's brand uses strict geometric composition: grid-aligned layouts, precise whitespace, clean rectangular containers. Avoid decorative curves, organic shapes, or ornamental patterns. Geometric icons preferred (stroke-based, 1.5–2px weight). Brand mark (the stylized "A" trefoil) should never be used as a decorative element in UI — reserve for official brand/identity contexts only.

### Eco Verde Contrast Warning
Eco Verde (`#BFB800`) on white (`#FFFFFF`) has a contrast ratio of approximately 2.8:1 — **below WCAG AA (4.5:1) for normal text**. Use eco-verde ONLY for:
- Navigation active-state left border indicators (decorative)
- Large bold text (18px+ bold passes at ~2.8:1 for large text minimum of 3:1 — borderline; test before use)
- Pairing with dark backgrounds (`neutral-900` or `nav-surface`) where contrast is sufficient

Never use eco-verde as fill color for text labels, icon-only states, or small badge text on white backgrounds.
