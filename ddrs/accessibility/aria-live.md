# ARIA Live Regions — Dynamic Content Announcements

**Category:** accessibility
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use `aria-live` regions to announce dynamic content changes to screen readers, including toast notifications, form validation results, loading status updates, and real-time data changes. Use `polite` for routine updates and `assertive` only for urgent or critical messages.

## Rationale
- Screen reader users cannot see visual changes that occur dynamically on the page (toasts appearing, data refreshing, form errors appearing). Without `aria-live`, these updates are completely invisible to them.
- The `polite` vs `assertive` distinction maps to user expectations: routine notifications can wait until the screen reader finishes its current announcement, while critical errors or session expiry warnings need immediate attention.
- `role="status"` is the semantic equivalent of `aria-live="polite"` for loading indicators and is better supported across screen reader/browser combinations.
- Including `sr-only` text alternatives for icon-only buttons ensures that actions like "close," "delete," and "edit" are understandable without visual context.

## Constraints (non-negotiable for AI)
- MUST use `aria-live="polite"` for non-urgent updates: toast success messages, status changes, data refresh confirmations, search result count updates.
- MUST use `aria-live="assertive"` only for urgent or critical messages: form validation errors on submit, session expiry warnings, destructive action confirmations.
- MUST use `role="status"` on loading indicators (spinners, progress bars) to announce loading state to screen readers.
- MUST use `role="alert"` on error banners and critical notifications — this implicitly sets `aria-live="assertive"`.
- MUST place the `aria-live` region in the DOM before the dynamic content changes — do not dynamically inject the live region itself, only inject content into it.
- MUST include `sr-only` text alternatives (using Tailwind's `sr-only` class) for all icon-only buttons, visual-only status indicators, and decorative elements that convey meaning.
- NEVER use `aria-live="assertive"` for routine notifications (success toasts, "saved" confirmations) — it interrupts the user's current context.
- NEVER use `aria-live` on large content areas that change frequently (e.g., live data tables, chat feeds) — it creates overwhelming verbosity. Use a summary announcement instead (e.g., "5 new messages").
- NEVER rely on `aria-live` alone for error messages — also place the error message visually near the element that caused it.
