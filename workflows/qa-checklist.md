# V5 Production QA Checklist

## Elementor rule compliance
- [ ] Standard Elementor Editor used; Atomic Editor disabled.
- [ ] Global Fonts/Colors/typography/buttons/hover states configured and reused.
- [ ] No unauthorized per-widget style overrides.
- [ ] Site Settings content width = 1200px (or documented brief-approved exception).
- [ ] Normal content sections consistently align to global width; full-bleed treatment only where intended.
- [ ] Layout uses Flexbox Containers only; no CSS Grid.
- [ ] No nested containers without explicit approval.
- [ ] Header/footer global, correct display conditions, no page-level duplicates.
- [ ] Repeated sections reusable where practical.
- [ ] No duplicate/competing styling rules.
- [ ] CSS exists only in Appearance → Customize → Additional CSS.
- [ ] If Additional CSS unavailable, no alternate CSS location used.
- [ ] JS location/dependencies approved separately.

## Reference fidelity
- [ ] Supplied references actually reviewed or access limitation stated.
- [ ] Reference-to-requirements matrix completed.
- [ ] Brand adaptation documented; no unauthorized asset/code/text copying.
- [ ] Reference motion behavior checked against available evidence.
- [ ] Intentional deviations documented.

## Content and imagery
- [ ] No fabricated reviews, testimonials, ratings, statistics, awards, claims, policies, or product details.
- [ ] Authentic client assets prioritized.
- [ ] Pexels/Unsplash asset terms checked and source recorded where used.
- [ ] Stock imagery not represented as authentic client photography.
- [ ] Alt text reviewed; decorative images handled appropriately.

## Responsive
- [ ] Desktop tested.
- [ ] Tablet tested.
- [ ] Mobile tested.
- [ ] No horizontal overflow/clipped text/unintended overlap.
- [ ] Image crop and typography reviewed per breakpoint.
- [ ] Navigation and touch targets work.
- [ ] Sticky/fixed elements do not cover content.

## Functionality and accessibility
- [ ] Every button/link has a valid action/destination.
- [ ] Forms validated and submission path tested (or clearly marked pending integration).
- [ ] Keyboard navigation and visible focus work.
- [ ] Headings/landmarks/labels/link text are meaningful.
- [ ] Contrast is adequate.
- [ ] Reduced-motion mode tested; content remains visible.

## Performance and technical
- [ ] Images optimized and dimensions appropriate.
- [ ] No unnecessary plugins/scripts/libraries.
- [ ] No duplicate animation initialization or obvious console errors.
- [ ] Font loading and layout stability checked.
- [ ] Caching/minification interactions checked where possible.
- [ ] Editor/live parity reviewed.

## Completion record
For each page list: status, desktop/tablet/mobile checks, functional checks, issues, fixes, and unverified items. Do not mark complete when a critical item is unchecked.
