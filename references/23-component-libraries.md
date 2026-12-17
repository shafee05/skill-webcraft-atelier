# Component Libraries

Copyright (c) 2026 Mohammad Shafee.

A component library is a vocabulary, not a look. Borrow its
behaviour, keyboard handling and states; give it your own voice,
spacing and colour, or every site built from it looks identical.

## Choose by behaviour, not by demo

- List what the site actually needs first: buttons, inputs,
  dialogs, menus, tabs, toasts. Adopt only what covers that list.
- Judge a library on its hardest pieces: focus trapping in
  dialogs, keyboard paths through menus, screen-reader labels,
  and behaviour when content is long, empty or missing.
- Check the weight it adds to the first screen and whether unused
  parts can be left out. A beautiful library that doubles page
  weight fails the performance budget.
- Prefer components you can restyle fully with your own tokens.
  If the accent colour, radius and type cannot change, the
  library is designing the site, not you.

## Make it yours

- Map every library value onto your tokens: base, surface,
  accent, border, radius, spacing rhythm. No stray default blue,
  no second shadow style.
- Set one density and keep it: control heights, padding and icon
  sizes match across forms, cards and menus.
- Rewrite the words. Library placeholder labels, error text and
  empty states are examples, never shipped copy.
- Keep the signature element outside the library. The hero, the
  mark and the one remembered motion are hand-built.

## Compose, do not stack

- Wrap each adopted component once in your own named component,
  so the site imports Button and Card, not library internals.
  Swapping libraries later then touches one file per component.
- Design every state before first use: default, hover, focus,
  active, disabled, loading, error, empty. A state invented
  mid-page will not match the rest.
- One component, one job. When a card grows flags for five
  layouts, split it into named variants people can choose between.
- Document each wrapper where it lives: what it is for, its
  variants, and one honest example with real-length content.

## Failure handling

- Site looks like every other site: tokens were never applied.
  Restyle colour, radius, type and spacing before adding anything.
- Library fights the design: stop overriding internals. Replace
  that one component with a hand-built version behind the same
  wrapper; keep the rest.
- Update breaks pages: wrappers contained the damage. Fix the
  wrapper, re-check its states, never patch pages one by one.
- Bundle grows quietly: re-check what each page imports; heavy
  pieces like editors and charts load only on pages using them.

## Verification gate

- [ ] Adopted pieces match a written needs list, nothing extra
- [ ] All values mapped to site tokens; no library defaults visible
- [ ] Every state designed: focus, disabled, loading, error, empty
- [ ] Keyboard and screen-reader paths tested on dialogs and menus
- [ ] First-screen weight still inside the performance budget
