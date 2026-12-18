# Elementor and Front-End Standards

## Layout architecture
- Elementor Flexbox Containers are the only permitted layout structure.
- CSS Grid is not an allowed workaround for Elementor layout.
- Do not add nested containers without explicit user approval.
- Set global content width to 1200px in Elementor Site Settings → Layout (exact label may vary by version); align normal section content to it consistently.
- Full-bleed backgrounds and media may extend edge-to-edge, but their inner content aligns to the 1200px global system.
- Use semantic native Elementor widgets where possible; do not build the whole site in one HTML widget unless explicitly requested as a self-contained embed.

## Global design tokens
Configure and reuse Global Fonts, Global Colors, typography scale, heading/body styles, buttons, hover/focus states, and shared tokens. Do not introduce local overrides without permission. Inspect existing global settings before changing them.

## CSS rules
Custom CSS is permitted only in WordPress → Appearance → Customize → Additional CSS. Never use Elementor Custom CSS, HTML widgets, inline styles, page-level CSS, theme/child-theme files, snippets plugins, or another location. If Additional CSS is unavailable, stop and ask.

CSS should:
- Use project-specific classes and comments.
- Avoid broad selectors and unnecessary `!important`.
- Be consolidated into one maintainable source.
- Include responsive and reduced-motion behavior when relevant.
- Avoid using CSS Grid for layout.

## JavaScript rules
JS is not implicitly authorized by CSS permission. Inspect existing supported mechanisms; propose the exact location and page scope; get approval before adding scripts or dependencies. Prefer vanilla JS if sufficient and already permitted. Scope initialization, prevent duplicate listeners, clean up observers, avoid undocumented Elementor internals, and ensure graceful fallback.

## WordPress safety
Use staging for substantial changes. Back up before risky changes. Do not edit generated Elementor files or parent theme files. Sanitize/validate input and escape output in any approved custom code. Keep secrets and customer data out of front-end code. Do not disable security, backups, caching, or updates without authorization.

## Accessibility and SEO
Use semantic landmarks and logical headings, keyboard operation, visible focus, labels, descriptive link text, informative alt text, sufficient contrast, and reduced-motion support. Avoid duplicate H1s, empty links, and inaccessible custom controls. Set page titles/meta descriptions/clean URLs when in scope.
