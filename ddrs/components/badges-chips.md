# Badges and Chips — Status Indicators and Filter Tags

**Category:** components
**Status:** Active
**Requires:** ddrs/design-tokens/color-palette.md, ddrs/design-tokens/border-radius.md, ddrs/accessibility/wcag-contrast.md
**Conflicts with:** None

## Decision
Use badges for status indicators (small, colored pills) and chips for filter selections (removable tags). Badges are read-only; chips are interactive.

## Rationale
- Badges provide at-a-glance status information using color coding — faster to parse than text-only labels.
- Chips serve as interactive filter tokens that users can add and remove, providing clear feedback on active filters.
- Separating badges (display-only) from chips (interactive) prevents confusion about which elements are clickable.
- Semantic colors (green=success, yellow=warning, red=error, blue=info) leverage universal color associations.

## Constraints (non-negotiable for AI)
- MUST use semantic colors for status badges: success (green), warning (yellow/amber), error (red), info (blue).
- MUST use `rounded-full` for both badges and chips.
- MUST use light background with darker text for badge colors (e.g., `bg-success/10 text-success`).
- MUST include a remove (X) button for dismissible chips.
- MUST ensure at least 4.5:1 contrast ratio for badge text against its background.
- NEVER use more than 5 distinct badge colors — map all statuses to the 4 semantic colors plus neutral.
- NEVER make badges interactive (clickable) — use chips or buttons for interactive elements.

## Examples

### Status Badges

```html
<div class="flex items-center gap-2">
  <!-- Success -->
  <span class="inline-flex items-center px-2.5 py-0.5 text-xs font-medium rounded-full
               bg-success/10 text-success">
    Active
  </span>

  <!-- Warning -->
  <span class="inline-flex items-center px-2.5 py-0.5 text-xs font-medium rounded-full
               bg-warning/10 text-warning">
    Pending
  </span>

  <!-- Error -->
  <span class="inline-flex items-center px-2.5 py-0.5 text-xs font-medium rounded-full
               bg-error/10 text-error">
    Failed
  </span>

  <!-- Info -->
  <span class="inline-flex items-center px-2.5 py-0.5 text-xs font-medium rounded-full
               bg-info/10 text-info">
    In Review
  </span>

  <!-- Neutral -->
  <span class="inline-flex items-center px-2.5 py-0.5 text-xs font-medium rounded-full
               bg-neutral-100 text-neutral-700">
    Draft
  </span>
</div>
```

### Filter Chips (Dismissible)

```html
<div class="flex items-center gap-2 flex-wrap">
  <!-- Active chip -->
  <span class="inline-flex items-center gap-1 px-3 py-1 text-sm font-medium
               bg-primary/10 text-primary rounded-full">
    Frontend
    <button class="ml-0.5 hover:bg-primary/20 rounded-full p-0.5
                   focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"
            aria-label="Remove Frontend filter">
      <span class="material-icons text-sm">close</span>
    </button>
  </span>

  <span class="inline-flex items-center gap-1 px-3 py-1 text-sm font-medium
               bg-primary/10 text-primary rounded-full">
    Bug
    <button class="ml-0.5 hover:bg-primary/20 rounded-full p-0.5
                   focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"
            aria-label="Remove Bug filter">
      <span class="material-icons text-sm">close</span>
    </button>
  </span>

  <!-- Add filter button -->
  <button class="inline-flex items-center gap-1 px-3 py-1 text-sm
                 border border-dashed border-neutral-300 text-neutral-500
                 rounded-full hover:border-neutral-400 hover:text-neutral-700">
    <span class="material-icons text-sm">add</span>
    Add filter
  </button>
</div>
```
