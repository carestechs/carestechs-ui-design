# Cards — Content Container Patterns

**Category:** components
**Status:** Active
**Requires:** ddrs/design-tokens/shadows.md, ddrs/design-tokens/border-radius.md, ddrs/design-tokens/spacing-scale.md, ddrs/design-tokens/color-palette.md
**Conflicts with:** None

## Decision
Use cards as the primary content container with optional header, body, and footer sections. Support flat (border-only) and elevated (shadow) variants. Clickable cards receive hover effects.

## Rationale
- Cards create clear visual boundaries for related content, helping users parse dense information.
- Flat and elevated variants serve different contexts: flat for information-dense dashboards (less visual noise), elevated for content-focused layouts (clear hierarchy).
- Consistent internal padding (p-4 body, px-4 py-3 header/footer) ensures predictable spacing regardless of content.

## Constraints (non-negotiable for AI)
- MUST use consistent padding: `p-4` for card body, `px-4 py-3` for card header and footer.
- MUST use `border-b` to separate header from body and body from footer.
- MUST use `rounded-md` for all cards.
- MUST include `hover:shadow-md hover:border-primary/20 cursor-pointer transition-shadow duration-150` for clickable cards.
- NEVER nest cards inside cards — use sections or dividers within a card instead.
- NEVER mix flat and elevated card styles on the same page unless one represents a different elevation level (e.g., a modal card over page cards).

## Examples

### Flat Card (border-only)

```html
<div class="rounded-md border border-neutral-200 bg-white">
  <div class="px-4 py-3 border-b border-neutral-200">
    <h3 class="text-sm font-semibold text-neutral-900">Card Title</h3>
  </div>
  <div class="p-4">
    <p class="text-sm text-neutral-700">Card body content goes here. This is the main content area.</p>
  </div>
  <div class="px-4 py-3 border-t border-neutral-200 flex justify-end gap-2">
    <button class="px-3 py-1.5 text-sm text-neutral-700 hover:bg-neutral-100 rounded-md">Cancel</button>
    <button class="px-3 py-1.5 text-sm bg-primary text-on-primary rounded-md hover:bg-primary/90">Save</button>
  </div>
</div>
```

### Elevated Card (shadow)

```html
<div class="rounded-md bg-white shadow-sm">
  <div class="px-4 py-3 border-b border-neutral-100">
    <h3 class="text-sm font-semibold text-neutral-900">Elevated Card</h3>
  </div>
  <div class="p-4">
    <p class="text-sm text-neutral-700">This card uses shadow-sm for subtle elevation.</p>
  </div>
</div>
```

### Clickable Card

```html
<a href="/projects/123" class="block rounded-md border border-neutral-200 bg-white
                                hover:shadow-md hover:border-primary/20
                                cursor-pointer transition-shadow duration-150">
  <div class="p-4">
    <h3 class="text-sm font-semibold text-neutral-900">My Project</h3>
    <p class="mt-1 text-sm text-neutral-500">Last updated 2 hours ago</p>
  </div>
</a>
```
