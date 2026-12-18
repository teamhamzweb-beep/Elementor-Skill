# Workflow: Build a Reference-Led Website

1. **Brief intake:** goals, audience, pages, conversions, features, actual content, brand assets, reference URLs/screenshots, deadline, and constraints.
2. **Environment audit:** theme, Elementor version, standard editor/Atomic state, global styles, 1200px content width, breakpoints, header/footer system, Additional CSS availability, existing custom CSS/JS, plugins, and staging/backup status.
3. **Reference report:** analyze each reference using `references/reference-analysis.md`; create a prioritized reference-to-requirements matrix.
4. **Site map and page flow:** define page hierarchy, section order, navigation, and conversion paths.
5. **Design translation:** define visual hierarchy, type/color system mapped to Global Settings, image direction, section patterns, responsive behavior, and motion specification.
6. **Global foundation:** configure approved Global Fonts/Colors/type/buttons/hover states; set Site Settings content width to 1200px; confirm breakpoints; establish one global header/footer system; create reusable templates.
7. **Build pages:** use Flexbox Containers and native widgets; no CSS Grid; no nested containers without approval; use consistent global width; create reusable sections; never paste the full website into one HTML widget unless explicitly requested.
8. **Assets/content:** supplied authentic assets first; otherwise Pexels/Unsplash assets after license check. No fabricated brand/product claims.
9. **CSS:** if needed, use only Appearance → Customize → Additional CSS. If unavailable, stop and ask. Scope and consolidate styles.
10. **JS/motion:** prefer native Elementor effects. Before adding JS/library, state exact approved location and get permission. Check compatibility, license, performance, accessibility, reduced motion, and editor/live behavior.
11. **QA:** follow `workflows/qa-checklist.md`; test all pages at desktop/tablet/mobile, interactions, keyboard, reduced motion, speed, and console/network where possible.
12. **Handoff:** use `workflows/handoff.md`; distinguish complete, pending, and unverified.
