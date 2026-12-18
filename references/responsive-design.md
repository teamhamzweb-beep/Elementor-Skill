# Responsive Design Standards

## Required viewports
Test the actual configured Elementor breakpoints. As a practical QA set, include narrow mobile (360–390px), larger mobile (~430px), tablet (768–1024px), laptop (~1366px), and wide desktop (~1440px). These are test widths, not a replacement for site breakpoints.

## Global width
Normal content uses the global 1200px content width configured in Elementor Site Settings. Do not manually assign conflicting max-width values section-by-section. Full-bleed backgrounds/media may span viewport width; inner text and controls remain aligned to the global content system.

## Adaptation checklist
- Recompose layout for narrow screens; do not merely shrink desktop.
- Check heading wrapping, line length, spacing, and button width.
- Reposition/crop images intentionally; protect subject focal points.
- Convert multi-column Flexbox rows to appropriate stacking without adding unapproved nested containers.
- Ensure nav/menu works with touch and keyboard.
- Check no horizontal overflow, clipped text, or overlapping fixed elements.
- Maintain touch target size and spacing.
- Reduce/remove parallax and complex scroll effects on mobile where necessary.
- Verify sticky header behavior and safe content offsets.
- Check forms, cards, galleries, and product controls at each breakpoint.

## Responsive QA record
Record viewport, page, issue, change made, and retest result. Do not claim responsive completion from a single desktop screenshot.
