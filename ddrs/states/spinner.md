# Spinner — Loading Indicator Patterns

**Category:** states
**Status:** Active
**Requires:** ddrs/design-tokens/color-palette.md
**Conflicts with:** None

## Decision
Use spinners only for action feedback (button clicks, form submissions, delete confirmations) where the page layout is already visible. Spinners use a CSS border-based spinning circle animation and must always include screen-reader-accessible text.

## Rationale
- Spinners are appropriate for actions where the user has initiated something and is waiting for a result — they confirm "your action is being processed."
- Skeleton loading is preferred over spinners for page loads and data fetching because skeletons preserve layout structure and reduce perceived wait time.
- The border-based spinner technique is lightweight (no SVG, no image assets), renders crisply at any size, and is trivially customizable via Tailwind classes.
- Screen-reader text is mandatory because a spinning circle is purely visual and conveys no information to assistive technology users.

## Constraints (non-negotiable for AI)
- MUST use spinners for action feedback only: form submission, save, delete, and similar user-initiated operations.
- MUST use `border-2 border-primary border-t-transparent rounded-full animate-spin` as the base spinner pattern.
- MUST include a `<span class="sr-only">Loading...</span>` adjacent to or inside the spinner for screen reader accessibility.
- MUST size inline spinners (inside buttons) to 16px-20px (`h-4 w-4` or `h-5 w-5`).
- MUST size page-level centered spinners to a maximum of 48px (`h-12 w-12`).
- MUST disable the triggering button and show the spinner inside it during the loading state to prevent double-submission.
- NEVER use spinners for initial page loads or data fetching — use skeleton loading instead.
- NEVER use spinners larger than 24px (`h-6 w-6`) inline or larger than 48px (`h-12 w-12`) as a page-level indicator.
- NEVER use spinner as the sole content of a page — always show it in context of the existing layout.

## Examples

### Inline Button Spinner (during form submission)

```html
<!-- Default state -->
<button
  type="submit"
  class="inline-flex items-center justify-center gap-2 rounded-md bg-primary px-4 py-2 text-sm font-medium text-white hover:bg-primary/90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary transition-colors duration-150"
>
  Save Changes
</button>

<!-- Loading state -->
<button
  type="submit"
  disabled
  class="inline-flex items-center justify-center gap-2 rounded-md bg-primary px-4 py-2 text-sm font-medium text-white opacity-50 cursor-not-allowed"
>
  <span
    class="h-4 w-4 border-2 border-white border-t-transparent rounded-full animate-spin"
    aria-hidden="true"
  ></span>
  <span>Saving...</span>
  <span class="sr-only">Loading, please wait</span>
</button>
```

### Centered Page-Level Spinner (for section reloads)

```html
<div class="flex flex-col items-center justify-center py-12 gap-3" role="status">
  <span
    class="h-10 w-10 border-2 border-primary border-t-transparent rounded-full animate-spin"
    aria-hidden="true"
  ></span>
  <span class="text-sm text-neutral-500">Loading data...</span>
  <span class="sr-only">Loading, please wait</span>
</div>
```

### Inline Spinner Next to Text (for async operations)

```html
<div class="inline-flex items-center gap-2 text-sm text-neutral-600" role="status">
  <span
    class="h-4 w-4 border-2 border-primary border-t-transparent rounded-full animate-spin"
    aria-hidden="true"
  ></span>
  <span>Uploading file...</span>
  <span class="sr-only">File upload in progress</span>
</div>
```
