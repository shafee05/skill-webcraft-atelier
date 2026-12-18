---
name: webcraft-atelier
description: Design and build premium websites end to end — layout, typography, colour, motion, 3D, React components and deployment verification. Use when creating, redesigning or polishing any website, landing page, portfolio or web app UI.
---

Copyright (c) 2026 Mohammad Shafee. This skill is an original work by Mohammad Shafee.

# Webcraft Atelier

One workflow that connects visual design, motion, 3D and frontend engineering, so a site looks premium and still loads fast, works on mobile, and is verified live before it is called done.

## 1. Decide the look before the code
- Name the feeling in one line (dark luxury, clean SaaS, playful creator, editorial).
- Pick one display font and one body font. Never more than two families.
- Pick a palette of 3 colours: base, surface, accent. Accent is for action, not decoration everywhere.
- Decide the signature element: the one thing people remember (a crystal, a ring mark, a hero motion, a colour).

## 2. Layout rules
- One idea per screen section. If a section needs a paragraph to explain it, split it.
- Mobile first: design at 390px, then expand. Check nothing scrolls sideways.
- Generous spacing beats decoration. When a design looks cheap, first remove, then add.
- Cards in a grid must align: same heights, same padding, buttons on one line.

## 3. Motion rules
- Motion must explain or delight, never distract. One hero motion, small hover motions, nothing else moving constantly.
- Animate transform and opacity only. Never animate width, height or top/left.
- Every animation needs a reduced-motion fallback.
- Scroll animations trigger once, settle fast, and never hide content if JavaScript fails.

## 4. 3D rules
- 3D is a signature, not a background tax. One scene, lazy-loaded, with a poster fallback.
- Cap pixel ratio, pause when off-screen, and always test the no-WebGL path.
- If the 3D does not load on a real phone, the page must still look finished.

## 5. Component rules
- Build small, named components: Nav, Hero, Card, Button, Section. Reuse before inventing.
- Buttons say what happens: "Download card", not "Click here".
- Every image has alt text, fixed aspect ratio, and a loading state that matches its shape.
- Images are budgeted assets: hero eager and preloaded once, below-fold lazy, never served larger than twice the displayed size, and the page still reads finished with images blocked.
- Forms ask for less: every field justified and visibly labelled, errors beside the field in plain words with typed content kept, submit button naming the outcome, success stating what happens next.
- Navigation answers where am I, what else is here, and how do I do the main thing: five or fewer top-level items in the visitor's words, main action distinct, current page marked, mobile menu scroll-locked with large tap targets and an obvious close.
- Heroes pass the five-second test: outcome headline, one supporting line, one main action above the fold on mobile, visual that proves the headline, real proof only.
- Cards share one anatomy and one action baseline per grid: same order, media ratio and badge corner, honest ratings with counts and real payable prices, skeleton and empty states designed.
- Glass is one level per view over a background with real depth: translucent fill, blur, hairline border and soft shadow together, contrast checked over the busiest area, solid fallback, tested on a mid-range phone.
- Next.js structure: pages compose, components hold logic, server-render by default and make only the smallest interactive piece a client component; each route owns its title, description and not-found path, secrets stay server-side, production build passes clean.
- Performance is a written budget judged on a mid-range phone: first screen first, images at most twice displayed size, two font families maximum, space reserved so nothing jumps, every third-party script justified or deferred.
- Search and sharing metadata introduces the page honestly: unique title and description per page, one main heading, real text not baked into images, designed share preview tested before launch, no invented ratings or claims.
- Diagrams carry one message in the form matching the relationship: readable at phone width with real-text labels, colour encoding meaning and paired with labels, honest scales and arrows only where direction is real.
- Editorial pages protect reading comfort: narrow measure, one spacing rhythm, headings that tell the story alone, images placed where the text refers to them with informative captions, no layout shift as media loads.
- Dark luxury is layered near-black with one believable light source and one precious accent spent sparingly: metallic only on small elements, body contrast checked on real surfaces, slow weighted motion, media lit in the same palette.
- Component libraries lend behaviour, never the look: adopt only against a written needs list, map every value onto site tokens, wrap each piece once behind your own named component, and design every state including focus, disabled, loading, error and empty.
- Testing means screenshots and behaviour, not one local glance: full pages at phone, tablet and desktop widths, states and long content shot, keyboard journey and form paths walked, reduced motion and blocked images checked.
- Deploy is a claim, verification is proof: owner approval first, one change at a time, live version marker confirmed changed, changed and deep pages opened on the real domain at phone width too, rollback known before it is needed.

## 6. Quality gates before deploy
- Lighthouse: performance, accessibility, best practices all checked, not assumed.
- Test 390px mobile, tablet, and 1440px desktop screenshots.
- Test light and dark theme, and one RTL language if the site is multilingual.
- No placeholder text, no invented numbers, no dead buttons.

## 7. Deploy and verify live
- Deploy only with the owner's explicit go-ahead.
- After deploy, poll the live health/version marker until the new version answers.
- Open the live pages and confirm the new content is actually there. A commit is not proof.
- Report live only after verification, with the version and URL.

## 8. Final checklist
- Feeling, fonts, palette and signature element are named and consistent on every page.
- Phone, tablet and desktop screenshots pass: no sideways scroll, no overlap, no dead buttons, no placeholder text.
- Keyboard journey, form success and error states, reduced motion, and blocked-image path all work.
- Performance budget, share preview and accessibility checks pass on a mid-range phone, not only on desktop.
- Live version marker changed and the changed pages were opened on the real domain before reporting done.

## Failure handling
- Design looks AI-generated: reduce gradients, increase spacing, use real photography, tighten typography.
- Page feels slow: cut the heaviest asset first, usually video or 3D, before micro-optimising code.
- Layout breaks on mobile: find the one element wider than the screen; it is almost always a fixed width or a long unbroken word.

## Reference sections

Read the matching file in `references/` before doing that part of the work:

1. `references/01-design-direction.md` — feeling, signature element, references
2. `references/02-typography.md` — families, scale, line length
3. `references/03-colour-and-theme.md` — palette roles, tokens, light and dark
4. `references/04-layout-and-grid.md` — mobile first, spacing, card alignment
5. `references/05-motion-principles.md` — when motion earns its place
6. `references/06-scroll-animation.md` — reveals, stagger, no-JS safety
7. `references/07-3d-scenes.md` — lazy 3D with poster fallback
8. `references/08-react-components.md` — small named reusable components
9. `references/09-responsive-and-rtl.md` — widths, tap targets, mirroring
10. `references/10-accessibility.md` — alt text, keyboard, forms, focus
11. `references/11-images-and-media.md` — image jobs, weight budgets, loading, alt text, video
12. `references/12-forms-and-input.md` — fewer fields, labels, helpful validation, success states
13. `references/13-navigation-and-menus.md` — structure, desktop and mobile menus, footer, states
14. `references/14-hero-sections.md` — five-second test, composition, proof, hero media
15. `references/15-cards-and-grids.md` — card anatomy, alignment, honest meta, states
16. `references/16-glass-and-surfaces.md` — glass panels, surface hierarchy, fallbacks
17. `references/17-nextjs-structure.md` — routes, server-first components, build hygiene
18. `references/18-performance-budget.md` — weight budget, first screen, no layout shift
19. `references/19-seo-and-sharing.md` — titles, structure, share previews, honesty
20. `references/20-diagrams-and-visuals.md` — one message, form, labels, honest scales
21. `references/21-editorial-pages.md` — measure, rhythm, scannable structure, captions
22. `references/22-dark-luxury-look.md` — layered darkness, one accent, weighted motion
23. `references/23-component-libraries.md` — borrow behaviour, own the look, wrap once
24. `references/24-testing-and-screenshots.md` — three widths, states, keyboard, real content
25. `references/25-deploy-and-verify-live.md` — approval, version marker, live proof, rollback
