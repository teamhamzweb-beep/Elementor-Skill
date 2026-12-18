# Workflow: Reference Motion → Elementor

1. List each reference animation with trigger, target, effect, duration feel, easing, stagger, scroll relationship, and purpose.
2. Classify as native interaction, entrance/scroll reveal, hover/focus, text reveal, parallax, timeline, or smooth-scroll behavior.
3. Check whether native Elementor Motion Effects/interactions can reproduce it. Prefer native when maintainable and performant.
4. For custom motion, evaluate Motion.dev, GSAP/ScrollTrigger, SplitText alternatives, or Lenis only if technically justified. Check framework compatibility, licensing, existing versions, duplicate library risk, page scope, performance, and Elementor editor compatibility.
5. State exact JS mechanism/location and obtain user approval before adding/loading JS or libraries. CSS remains restricted to Appearance → Customize → Additional CSS.
6. Implement one motion family at a time; avoid blanket effects on all elements.
7. Ensure text is visible if JS fails and initialize after fonts/content are ready where necessary.
8. Prevent duplicate initialization and clean up observers/listeners on reinitialization/resize.
9. Test desktop/tablet/mobile; reduce parallax and heavy effects on mobile.
10. Test `prefers-reduced-motion: reduce`; show content immediately and remove nonessential movement.
11. Verify no scroll hijacking, inaccessible focus, layout shift, flicker, or console errors.
12. Report what uses native Elementor, what uses custom JS, dependencies, location, and any unverified behavior.
