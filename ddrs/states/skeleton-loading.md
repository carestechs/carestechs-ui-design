# Skeleton Loading — Shimmer Placeholder Patterns

**Category:** states
**Status:** Active
**Requires:** ddrs/design-tokens/color-palette.md
**Conflicts with:** None

## Decision
Use skeleton placeholders that mirror the layout of the content being loaded. Apply Tailwind's `animate-pulse` class on neutral-colored blocks to create a shimmer effect that communicates "content is loading" without jarring layout shifts.

## Rationale
- Skeleton screens reduce perceived loading time by giving users a preview of the page structure before data arrives.
- Matching skeleton dimensions to real content prevents Cumulative Layout Shift (CLS), which improves Core Web Vitals scores and user experience.
- The pulse animation is subtle enough to communicate loading without being distracting, unlike spinners which demand active attention.
- A minimum 200ms display time prevents a disorienting "flash" of skeleton followed by content on fast connections.

## Constraints (non-negotiable for AI)
- MUST match the approximate dimensions (width, height, border-radius) of the real content the skeleton replaces.
- MUST use `bg-neutral-200 animate-pulse` (`bg-neutral-700 animate-pulse` in dark mode) for all skeleton blocks.
- MUST use `rounded` for text-line skeletons, `rounded-full` for avatar skeletons, and `rounded-md` for card skeletons to match real component shapes (per cards DDR).
- MUST show skeleton for at least 200ms to avoid flicker — debounce or delay the transition from skeleton to real content.
- MUST show skeletons immediately on navigation — never show a blank screen while data loads.
- NEVER use skeleton loading for action feedback (button clicks, form submissions) — use spinners for those.
- NEVER animate skeleton blocks with color changes or gradient sweeps — stick to `animate-pulse` for consistency.

## Examples

### Skeleton Card

```html
<div class="rounded-md border border-neutral-200 p-4 space-y-3">
  <!-- Image placeholder -->
  <div class="h-40 w-full rounded-md bg-neutral-200 animate-pulse"></div>
  <!-- Title placeholder -->
  <div class="h-5 w-3/4 rounded bg-neutral-200 animate-pulse"></div>
  <!-- Description line 1 -->
  <div class="h-4 w-full rounded bg-neutral-200 animate-pulse"></div>
  <!-- Description line 2 -->
  <div class="h-4 w-5/6 rounded bg-neutral-200 animate-pulse"></div>
  <!-- Meta / footer row -->
  <div class="flex items-center gap-2 pt-2">
    <div class="h-6 w-6 rounded-full bg-neutral-200 animate-pulse"></div>
    <div class="h-4 w-24 rounded bg-neutral-200 animate-pulse"></div>
  </div>
</div>
```

### Skeleton Table Row

```html
<tr class="border-b border-neutral-100">
  <td class="py-3 px-4">
    <div class="h-4 w-32 rounded bg-neutral-200 animate-pulse"></div>
  </td>
  <td class="py-3 px-4">
    <div class="h-4 w-48 rounded bg-neutral-200 animate-pulse"></div>
  </td>
  <td class="py-3 px-4">
    <div class="h-4 w-20 rounded bg-neutral-200 animate-pulse"></div>
  </td>
  <td class="py-3 px-4">
    <div class="h-6 w-16 rounded-full bg-neutral-200 animate-pulse"></div>
  </td>
</tr>

<!-- Usage: repeat 5-10 rows to fill the table while loading -->
```

### Skeleton Text Paragraph

```html
<div class="space-y-2">
  <div class="h-4 w-full rounded bg-neutral-200 animate-pulse"></div>
  <div class="h-4 w-full rounded bg-neutral-200 animate-pulse"></div>
  <div class="h-4 w-11/12 rounded bg-neutral-200 animate-pulse"></div>
  <div class="h-4 w-4/5 rounded bg-neutral-200 animate-pulse"></div>
</div>

<!-- The last line is shorter to mimic a natural paragraph ending -->
```
