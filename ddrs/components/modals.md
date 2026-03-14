# Modals — Dialog and Modal Patterns

**Category:** components
**Status:** Active
**Requires:** ddrs/design-tokens/shadows.md, ddrs/design-tokens/opacity.md, ddrs/design-tokens/border-radius.md, ddrs/interactions/focus-ring.md
**Conflicts with:** None

## Decision
Use centered modals with scrim backdrop for confirmations and forms. Support 3 widths: sm (400px / max-w-sm), md (500px / max-w-md), lg (640px / max-w-lg). Every modal has a header with close button, body, and footer with action buttons.

## Rationale
- Centered modals are the most familiar pattern for focused tasks — users expect them for confirmations, forms, and detail views.
- The scrim backdrop signals modality and prevents accidental interaction with background content.
- Three width options cover all common use cases: sm for confirmations, md for forms, lg for complex content.
- A consistent header/body/footer structure makes modals predictable and easy to scan.

## Constraints (non-negotiable for AI)
- MUST include a visible close button (X icon) in the modal header.
- MUST trap focus inside the modal — Tab should cycle through modal elements only.
- MUST close on Escape key press.
- MUST use `bg-black/[0.32]` for the backdrop scrim.
- MUST use `shadow-lg` and `rounded-lg` for the modal container.
- MUST have clear primary + secondary action buttons in the footer, right-aligned.
- NEVER allow scroll of the background when modal is open — use `overflow-hidden` on `<body>`.
- NEVER use modals for content that could be displayed inline — modals are for focused, interruptive tasks only.

## Examples

### Confirmation Modal (sm)

```html
<!-- Backdrop -->
<div class="fixed inset-0 z-50 flex items-center justify-center">
  <div class="absolute inset-0 bg-black/[0.32]"></div>

  <!-- Modal -->
  <div class="relative z-10 w-full max-w-sm bg-white rounded-lg shadow-lg">
    <!-- Header -->
    <div class="flex items-center justify-between px-4 py-3 border-b border-neutral-200">
      <h2 class="text-base font-semibold text-neutral-900">Delete Project</h2>
      <button class="p-1 text-neutral-400 hover:text-neutral-700 rounded-md
                     focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary">
        <span class="material-icons text-xl">close</span>
      </button>
    </div>

    <!-- Body -->
    <div class="p-4">
      <p class="text-sm text-neutral-700">
        Are you sure you want to delete "My Project"? This action cannot be undone.
      </p>
    </div>

    <!-- Footer -->
    <div class="flex justify-end gap-2 px-4 py-3 border-t border-neutral-200">
      <button class="px-4 py-2 text-sm font-medium text-neutral-700 border border-neutral-300
                     rounded-md hover:bg-neutral-50">
        Cancel
      </button>
      <button class="px-4 py-2 text-sm font-medium text-white bg-error rounded-md
                     hover:bg-error/90">
        Delete
      </button>
    </div>
  </div>
</div>
```

### Form Modal (md)

```html
<div class="fixed inset-0 z-50 flex items-center justify-center">
  <div class="absolute inset-0 bg-black/[0.32]"></div>

  <div class="relative z-10 w-full max-w-md bg-white rounded-lg shadow-lg">
    <div class="flex items-center justify-between px-4 py-3 border-b border-neutral-200">
      <h2 class="text-base font-semibold text-neutral-900">Create Project</h2>
      <button class="p-1 text-neutral-400 hover:text-neutral-700 rounded-md
                     focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary">
        <span class="material-icons text-xl">close</span>
      </button>
    </div>

    <div class="p-4 space-y-4">
      <div class="space-y-1.5">
        <label class="block text-sm font-medium text-neutral-700">
          Project name <span class="text-error">*</span>
        </label>
        <input type="text" placeholder="Enter project name"
               class="w-full px-3 py-2 text-sm border border-neutral-300 rounded-md
                      focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary" />
      </div>
      <div class="space-y-1.5">
        <label class="block text-sm font-medium text-neutral-700">Description</label>
        <textarea rows="3" placeholder="Optional description"
                  class="w-full px-3 py-2 text-sm border border-neutral-300 rounded-md
                         focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"></textarea>
      </div>
    </div>

    <div class="flex justify-end gap-2 px-4 py-3 border-t border-neutral-200">
      <button class="px-4 py-2 text-sm font-medium text-neutral-700 border border-neutral-300
                     rounded-md hover:bg-neutral-50">Cancel</button>
      <button class="px-4 py-2 text-sm font-medium text-on-primary bg-primary rounded-md
                     hover:bg-primary/90">Create</button>
    </div>
  </div>
</div>
```
