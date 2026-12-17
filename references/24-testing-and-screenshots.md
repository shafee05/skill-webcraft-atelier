# Testing and Screenshots

Copyright (c) 2026 Mohammad Shafee.

A design is not finished when it looks right once on the
builder's screen. It is finished when screenshots at real widths,
in real states, prove it holds up for everyone else.

## The screenshot set

- Capture every key page at three widths: a small phone around
  390px, a tablet, and a desktop around 1440px. Full page, not
  just the first screen; most breakage hides below the fold.
- Capture states, not only pages: menu open, form error, empty
  list, loading skeleton, dialog, long names and long prices.
- Capture both themes where both exist, and one right-to-left
  language if the site is multilingual.
- Use real-length content in shots. Placeholder text is shorter
  than life and hides wrapping, overflow and alignment faults.

## Read screenshots like a stranger

- First screen: can a stranger say what this is and what to tap
  within five seconds? If not, the hero fails before details do.
- Scan edges: nothing clipped, nothing touching the screen edge
  that should breathe, no sideways scroll at any width.
- Scan alignment: card buttons on one line, headings on one
  rhythm, images in one ratio per grid.
- Scan text: no orphan words hanging alone, no grey body copy
  fading into the background, no button label wrapping to two
  lines while its neighbours sit on one.
- Compare against the design direction named at the start. A
  page can be tidy and still be the wrong feeling.

## Test behaviour, not only looks

- Walk the main journey with keyboard only: every action
  reachable, focus always visible, dialogs return focus sanely.
- Submit every form empty, wrong and right. Errors sit beside
  fields, typed content survives, success says what happens next.
- Block images and slow the connection once. The page must still
  read finished, with space reserved so nothing jumps.
- Turn on reduced motion and confirm content appears without
  animation, never hidden waiting for a trigger.
- Tap targets on the phone shot: main actions comfortably
  tappable, close buttons obvious, nothing important under a thumb
  resting at the screen edge.

## Failure handling

- Looks fine locally, broken in shots: trust the shots. Local
  screens hide font loading, cached assets and wider viewports.
- One width breaks: find the single element wider than the
  screen or the fixed height that clips; fix that, re-shoot all
  three widths, not only the broken one.
- Shots keep changing between runs: content or animation is
  nondeterministic. Freeze the state, then judge the design.
- Everything passes but feels flat: return to the signature
  element and typography before adding decoration.

## Verification gate

- [ ] Key pages shot full-page at phone, tablet and desktop widths
- [ ] States shot: menu, error, empty, loading, long content
- [ ] Both themes and RTL checked where they exist
- [ ] Keyboard journey, form paths and reduced motion tested
- [ ] No sideways scroll, clipping or jumping layout in any shot
