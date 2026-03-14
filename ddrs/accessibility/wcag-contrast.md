# WCAG Contrast — WCAG 2.1 AA Contrast Requirements

**Category:** accessibility
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
All text and interactive UI elements must meet WCAG 2.1 AA contrast ratios: 4.5:1 for normal text, 3:1 for large text (18px+ regular or 14px+ bold), and 3:1 for UI components and graphical objects.

## Rationale
- WCAG 2.1 AA is the widely accepted legal and professional standard for web accessibility. Many organizations are legally required to meet it (ADA, Section 508, EAA).
- Insufficient contrast is the single most common accessibility deficiency on the web, directly impacting users with low vision, color blindness, and those using screens in bright environments.
- The 4.5:1 ratio for body text ensures readability for users with 20/40 vision, which is the threshold for "moderately low vision."
- Testing contrast in both light and dark modes is essential because color relationships change significantly when background luminance inverts.

## Constraints (non-negotiable for AI)
- MUST achieve a minimum 4.5:1 contrast ratio for all body text (under 18px regular or under 14px bold) against its background.
- MUST achieve a minimum 3:1 contrast ratio for large text (18px+ regular or 14px+ bold) against its background.
- MUST achieve a minimum 3:1 contrast ratio for UI components (borders, icons, form controls) and their states against adjacent colors.
- MUST verify contrast when placing text on colored backgrounds (badges, banners, alerts, colored cards).
- MUST test contrast ratios in both light and dark modes if dark mode is supported.
- MUST use Tailwind's color scale intentionally: pair text colors of `-700` or darker with white/light backgrounds, and `-200` or lighter with dark backgrounds.
- NEVER use light gray text (`text-neutral-400` or lighter, roughly #999 or lighter) on white or near-white backgrounds for meaningful content.
- NEVER rely solely on color to convey meaning (e.g., red for error) — always pair with an icon, text label, or pattern.
- NEVER use placeholder text color (`text-neutral-400`) for content the user needs to read — placeholders are the only acceptable use of low-contrast text.
