# Buttons — Variants, Sizes, and States

**Category:** components
**Status:** Active
**Requires:** ddrs/design-tokens/color-palette.md, ddrs/design-tokens/border-radius.md, ddrs/design-tokens/transitions.md, ddrs/interactions/focus-ring.md
**Conflicts with:** None

## Decision
Use 4 button variants: primary (filled), secondary (outlined), ghost (text-only), destructive (red filled). Provide 3 sizes: sm, md (default), lg. Every button must support a disabled state and a focus-visible ring.

## Rationale
- Four variants cover all interaction contexts: primary for main actions, secondary for alternatives, ghost for low-emphasis, destructive for dangerous actions.
- Three sizes handle all layout needs from compact toolbars (sm) to prominent CTAs (lg).
- Limiting to one primary button per view section prevents "everything is important" visual noise.

## Constraints (non-negotiable for AI)
- MUST include an icon slot (leading or trailing) using flex + gap layout.
- MUST show disabled state with `opacity-50 cursor-not-allowed` and `pointer-events-none`.
- MUST include `focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary` on all variants.
- MUST use `rounded-md` for all button sizes.
- NEVER use more than one primary button per view section (card, modal, page header).
- NEVER use the destructive variant for non-destructive actions.

## Examples

### Primary Button (3 sizes)

```html
<!-- Small -->
<button class="inline-flex items-center gap-1.5 px-3 py-1.5 text-sm font-medium
               bg-primary text-on-primary rounded-md
               hover:bg-primary/90 focus-visible:outline-none
               focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary
               disabled:opacity-50 disabled:cursor-not-allowed disabled:pointer-events-none
               transition-colors duration-150">
  Save
</button>

<!-- Medium (default) -->
<button class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium
               bg-primary text-on-primary rounded-md
               hover:bg-primary/90 focus-visible:outline-none
               focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary
               disabled:opacity-50 disabled:cursor-not-allowed disabled:pointer-events-none
               transition-colors duration-150">
  <span class="material-icons text-base">add</span>
  Create Project
</button>

<!-- Large -->
<button class="inline-flex items-center gap-2.5 px-6 py-3 text-base font-medium
               bg-primary text-on-primary rounded-md
               hover:bg-primary/90 focus-visible:outline-none
               focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary
               disabled:opacity-50 disabled:cursor-not-allowed disabled:pointer-events-none
               transition-colors duration-150">
  Get Started
</button>
```

### Secondary Button (outlined)

```html
<button class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium
               border border-neutral-300 text-neutral-700 rounded-md bg-white
               hover:bg-neutral-50 focus-visible:outline-none
               focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary
               disabled:opacity-50 disabled:cursor-not-allowed disabled:pointer-events-none
               transition-colors duration-150">
  Cancel
</button>
```

### Ghost Button (text-only)

```html
<button class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium
               text-neutral-700 rounded-md
               hover:bg-neutral-100 focus-visible:outline-none
               focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary
               disabled:opacity-50 disabled:cursor-not-allowed disabled:pointer-events-none
               transition-colors duration-150">
  Learn More
</button>
```

### Destructive Button

```html
<button class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium
               bg-error text-white rounded-md
               hover:bg-error/90 focus-visible:outline-none
               focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-error
               disabled:opacity-50 disabled:cursor-not-allowed disabled:pointer-events-none
               transition-colors duration-150">
  <span class="material-icons text-base">delete</span>
  Delete
</button>
```
