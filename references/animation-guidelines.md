# Motion and Interaction Guidelines

## Motion design objective
Recreate the *behavioral character* of the user's references with restrained, accessible, responsive motion. Motion must support hierarchy, feedback, storytelling, or spatial understanding—not delay access to content.

## Motion specification
For every animation record:
- Element/component and purpose.
- Trigger: page load, viewport entry, scroll progress, hover, focus, click, or state change.
- Animated properties: prefer opacity and transform; use clip-path/scale only when appropriate.
- Direction and distance.
- Duration and easing feel.
- Delay/stagger and group size.
- Desktop/tablet/mobile behavior.
- Reduced-motion fallback.
- Dependency and script loading requirement, if any.

## Practical timing starting points
- Micro-feedback: 120–220ms.
- Hover/focus: 160–280ms.
- Text/content reveal: 450–750ms; keep delay short and text readable promptly.
- Large image/scene reveal: 600–1000ms.
These are starting ranges. Match the reference's feel without making the site sluggish.

## Techniques
- Opacity + translate reveals; modest stagger for short groups.
- Image scale/clip reveals where browser support and performance permit.
- Subtle parallax with small travel; never tie essential information to scroll position.
- Clear hover, active, focus, and loading feedback.
- Text splitting only when it improves the reference effect; preserve semantic text and screen-reader access.

## Tools and compatibility
- Prefer native Elementor entrance/scroll/motion effects when they match the reference and remain maintainable.
- Motion.dev (https://motion.dev/) may inform animation patterns; its React-oriented APIs are not automatically suitable for a WordPress/Elementor page. Confirm framework/runtime compatibility before use.
- GSAP and ScrollTrigger may be considered for complex timeline/scroll-linked motion only after checking existing dependencies, licensing, page scope, performance, and reduced-motion behavior.
- SplitText or alternatives: verify licensing, line/word splitting behavior, accessibility, font-loading timing, and cleanup on resize/reinitialization.
- Lenis: consider only when the reference clearly requires smooth-scroll behavior. Never hijack native scrolling or break keyboard, anchor, touch, or browser navigation behavior.
- Do not automatically install, enqueue, or load any library. JavaScript location and approval are separate mandatory gates in `mandatory-elementor-rules.md`.

## Avoid
- Scroll hijacking, forced scroll snapping, or fake loading screens.
- Long delays before text/content appears.
- Animating layout dimensions continuously where transform is sufficient.
- Excessive parallax, especially on mobile.
- Motion on every element; select a small number of signature moments.
- Essential content hidden until JS animation runs.
- Duplicate initialization, global event listeners without cleanup, or editor/front-end conflicts.

## Reduced motion and fallback
Respect `prefers-reduced-motion: reduce`. Remove nonessential parallax and reveal delays; show all content immediately. Ensure no content remains opacity:0 if scripts fail. Test with reduced-motion enabled.
