# Workflow: Screenshot / Screen Recording → Elementor

## Inputs
Request full-page screenshots or screen recordings when possible, plus target viewport dimensions and any interaction states. Ask for separate desktop and mobile captures if responsive fidelity matters.

## Analysis
1. Identify viewport size, visible page bounds, sticky/fixed elements, and screenshot scaling.
2. Segment screenshot into header, hero, content sections, repeated components, CTA, and footer.
3. Estimate relative proportions, alignment, gaps, typography hierarchy, image ratios, and background transitions. Label estimates as estimates.
4. For motion, request video or interaction capture; a still screenshot cannot establish animation timing/trigger.
5. Map every section to Flexbox Containers and native Elementor widgets. Avoid CSS Grid and unapproved nesting.
6. Map colors/type/buttons to Global Settings and use the global 1200px content width.
7. Source missing imagery through Pexels/Unsplash only after checking usage terms; do not pretend stock is authentic client imagery.
8. Build a first pass, capture matching viewport screenshots, compare, and refine in small controlled passes.
9. Test tablet/mobile separately; do not extrapolate mobile layout from desktop screenshot.
10. Record uncertain measurements and request clarification only when they materially affect fidelity.

## Important limitation
A screenshot does not reveal hidden hover states, scroll behavior, responsive breakpoints, content below the fold, or exact font settings. Do not invent those details; request evidence or choose a documented, accessible fallback.
