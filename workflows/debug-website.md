# Workflow: Debug Elementor Website

1. Reproduce the issue and record URL, page/template, viewport, browser, editor/live context, and steps.
2. Determine whether it occurs in Elementor editor, live front end, or both.
3. Inspect Elementor Navigator/container hierarchy, display conditions, responsive visibility, global settings, and template assignment.
4. Check Flexbox direction, wrap, alignment, width, min-width, gap, overflow, and responsive overrides. Do not solve layout with CSS Grid or unapproved nested containers.
5. Check z-index/stacking contexts, sticky header offsets, transforms, overflow clipping, and fixed elements.
6. Check font loading, fallback metrics, text wrapping, image dimensions, lazy loading, and layout shifts.
7. Check animation initialization failures, missing dependencies, duplicate listeners, scroll triggers, reduced-motion state, and editor-vs-front-end behavior.
8. Check console/network errors, caching/minification, plugin/theme conflicts, and recent changes where access allows.
9. Review existing CSS in Appearance → Customize → Additional CSS for conflicting selectors. Do not put CSS elsewhere. If this location is unavailable, stop and ask.
10. Check whether global typography/colors/buttons/1200px width are overridden locally; use global source of truth.
11. Change one cause at a time, document it, and retest affected breakpoints and pages.
12. Do not disable plugins, alter production settings, or replace global header/footer architecture without authorization.
13. Report root cause, fix, affected scope, retest results, and remaining uncertainty.
