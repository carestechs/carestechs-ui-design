# Forms — Input Patterns

**Category:** components
**Status:** Active
**Requires:** ddrs/design-tokens/color-palette.md, ddrs/design-tokens/spacing-scale.md
**Conflicts with:** None

## Decision
Use labeled inputs with consistent structure: label above, input below, helper/error text below input. Floating labels are not used. Required fields display an asterisk (*) in the label.

## Rationale
- Labels above inputs are the most readable pattern — they don't disappear on focus (unlike placeholders) and don't require horizontal space (unlike left-aligned labels).
- Inline validation errors below each field give immediate, contextual feedback without requiring the user to scroll to a summary.
- Required indicators (*) set expectations before the user starts filling in the form.
- Grouping related fields with fieldset/legend improves both visual organization and screen reader navigation.

## Constraints (non-negotiable for AI)
- MUST show validation errors inline below the field in `text-error` color.
- MUST include required indicator (`*`) in `text-error` on required field labels.
- MUST use `border-error` for input borders when validation fails.
- MUST group related fields with `<fieldset>` and `<legend>`.
- NEVER use placeholder text as the only label — always provide a visible `<label>`.
- NEVER use floating labels — always position labels above their inputs.
- NEVER show errors before the user has interacted with the field (no eager validation on page load).

## Examples

### Text Input with Error State

```html
<!-- Valid state -->
<div class="space-y-1.5">
  <label for="email" class="block text-sm font-medium text-neutral-700">
    Email address <span class="text-error">*</span>
  </label>
  <input id="email" type="email" placeholder="you@example.com"
         class="w-full px-3 py-2 text-sm border border-neutral-300 rounded-md
                focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:border-primary
                placeholder:text-neutral-400" />
  <p class="text-xs text-neutral-500">We'll never share your email.</p>
</div>

<!-- Error state -->
<div class="space-y-1.5">
  <label for="email-err" class="block text-sm font-medium text-neutral-700">
    Email address <span class="text-error">*</span>
  </label>
  <input id="email-err" type="email" value="invalid"
         class="w-full px-3 py-2 text-sm border border-error rounded-md
                focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-error focus-visible:border-error
                text-error" />
  <p class="text-xs text-error">Please enter a valid email address.</p>
</div>
```

### Select Input

```html
<div class="space-y-1.5">
  <label for="role" class="block text-sm font-medium text-neutral-700">Role</label>
  <select id="role"
          class="w-full px-3 py-2 text-sm border border-neutral-300 rounded-md bg-white
                 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:border-primary">
    <option value="">Select a role...</option>
    <option value="admin">Admin</option>
    <option value="editor">Editor</option>
    <option value="viewer">Viewer</option>
  </select>
</div>
```

### Checkbox Group

```html
<fieldset class="space-y-3">
  <legend class="text-sm font-medium text-neutral-700">Notifications</legend>
  <label class="flex items-center gap-2 cursor-pointer">
    <input type="checkbox" class="h-4 w-4 rounded border-neutral-300 text-primary
                                   focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2" checked />
    <span class="text-sm text-neutral-700">Email notifications</span>
  </label>
  <label class="flex items-center gap-2 cursor-pointer">
    <input type="checkbox" class="h-4 w-4 rounded border-neutral-300 text-primary
                                   focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2" />
    <span class="text-sm text-neutral-700">Push notifications</span>
  </label>
</fieldset>
```
