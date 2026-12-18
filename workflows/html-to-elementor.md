# Workflow: HTML/CSS/JS Prototype → Elementor

1. Inspect all provided files and identify page structure, assets, fonts, external dependencies, interactions, and responsive rules.
2. Separate reusable design patterns from code that cannot/should not be copied directly.
3. Build a component inventory and section map.
4. Reconstruct page structure using standard Elementor widgets and Flexbox Containers. No CSS Grid; no nested containers without approval.
5. Configure Global Fonts/Colors/type/buttons and 1200px content width in Site Settings.
6. Rebuild header/footer globally using one supported global system.
7. Convert repeated sections into reusable Elementor templates/global widgets.
8. Reproduce visual styling using global settings first. Any required custom CSS goes only in Appearance → Customize → Additional CSS. If unavailable, stop and ask.
9. Rebuild functionality using native Elementor features where possible. Custom JS requires a separately approved exact location and scope; do not assume permission from provided JS source.
10. Do not paste the entire site into one HTML widget unless the user explicitly requests a self-contained embed.
11. Do not copy unsafe scripts, unknown third-party trackers, exposed credentials, or unnecessary dependencies.
12. Compare output against prototype at matching viewports, then test desktop/tablet/mobile, accessibility, performance, and all controls.
