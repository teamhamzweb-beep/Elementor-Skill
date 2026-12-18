# Mandatory Elementor Rules — V5

These are hard constraints. They apply to every page, template, revision, conversion, and debugging task.

1. Atomic Editor remains disabled; standard Elementor Editor only.
2. Configure and reuse Global Fonts, Global Colors, global typography (H1–H6/body), buttons, hover states, and shared tokens. No per-widget custom font/color/type/button/hover values without explicit permission.
3. Elementor Flexbox Containers only for layout. Do not use CSS Grid. Keep Navigator shallow. No nested/inner containers unless the user approves the specific reason first.
4. Custom CSS location is exclusively WordPress → Appearance → Customize → Additional CSS. No Elementor Custom CSS, HTML widget CSS, inline style attributes, page CSS, theme/child-theme files, snippets plugins, code injection, or alternate location.
5. If Additional CSS is not available, stop and ask. Never improvise another CSS location.
6. Header/footer must be global via the active theme's supported global controls or Elementor Theme Builder. Use one architecture; ask before replacing an existing one.
7. Repeated sections use saved templates/global widgets when practical.
8. One styling source of truth; do not stack competing overrides.
9. Every page is tested desktop/tablet/mobile.
10. No invented testimonials, reviews, ratings, logos, awards, certifications, stats, guarantees, policies, product facts, or business claims.
11. Meaningful names for containers, templates, and CSS classes; keep structure clean.
12. Optimize assets and avoid unnecessary plugins, scripts, and libraries.
13. Set Elementor Site Settings → Layout / Content Width to 1200px by default. Use it consistently for normal content sections; full-bleed backgrounds/media may extend edge-to-edge while inner content remains aligned. Change only when project brief explicitly says otherwise.
14. If supplied images are insufficient, use suitable free-to-use images from Pexels or Unsplash after checking current asset license/usage terms. Do not use broken/random placeholders or claim stock images are authentic client assets.
15. JavaScript is not covered by the CSS permission. Inspect existing supported script facilities, state exact location/scope, and obtain approval before adding JS or loading libraries. Never place CSS there.
16. Do not silently make an exception to any rule. Explain the conflict and request permission.

## Pre-build gate
- [ ] Standard Elementor Editor confirmed; Atomic Editor disabled.
- [ ] Existing Global Fonts/Colors/type/buttons/hover states inspected.
- [ ] 1200px global content width configured/verified in Site Settings.
- [ ] Active breakpoints inspected.
- [ ] Flexbox-only layout plan; no unapproved nested containers or CSS Grid.
- [ ] One global header/footer architecture confirmed.
- [ ] Appearance → Customize → Additional CSS available.
- [ ] Existing CSS reviewed to prevent duplicate overrides.
- [ ] JavaScript location and permission handled separately.
- [ ] Reusable section plan established.
- [ ] Asset sourcing plan uses authentic assets or license-checked Pexels/Unsplash images.

## CSS implementation gate
- [ ] CSS is written only in Appearance → Customize → Additional CSS.
- [ ] Every rule is scoped to project-specific classes where possible.
- [ ] CSS is commented, consolidated, and responsive.
- [ ] No CSS is placed in widgets, page settings, theme files, snippets, or inline attributes.
- [ ] If Additional CSS is unavailable, no CSS has been written elsewhere.

## Final compliance gate
- [ ] Atomic Editor still disabled.
- [ ] Global tokens are being used, not per-widget overrides.
- [ ] Global content width is 1200px (or documented approved exception).
- [ ] Layout tree uses Flexbox; nesting has explicit approval.
- [ ] Header/footer are global, with no page-level duplicates.
- [ ] CSS location verified.
- [ ] JS additions and libraries have explicit approval and documented location.
- [ ] No duplicate styling sources.
- [ ] Reusable sections used where practical.
- [ ] Responsive checks complete.
- [ ] Content and imagery are factually represented.
