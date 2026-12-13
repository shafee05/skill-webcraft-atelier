# Navigation and Menus

Copyright (c) 2026 Mohammad Shafee.

Navigation answers three questions at a glance: where am I, what else is
here, and how do I do the main thing. If a visitor has to think about the
menu, the menu is the problem.

## Structure before styling

- Keep top-level items to five or fewer, named in the visitor's words, not
  the company's org chart: "Pricing" beats "Solutions", "Work" beats
  "Portfolio of Selected Engagements".
- Order items by what visitors come for, with the main action last as a
  distinct button, visually separate from the links.
- Every page must be reachable in two taps or clicks from the homepage.
  Deeper than that means the structure, not the styling, needs work.
- The logo always links home, and the current page is visibly marked so
  nobody wonders where they are.

## Desktop menus

- Prefer visible links over hidden menus when space allows; what people
  can see, they can use.
- Dropdowns open on hover and on keyboard focus, close on Escape, and never
  trap the pointer. A menu that flickers when crossed diagonally needs a
  hover delay or a wider safe area.
- Mega menus earn their size only with real grouping and descriptions;
  a giant panel holding four links looks emptier than a simple dropdown.
- Sticky headers stay slim, keep the main action visible, and never cover
  anchored section headings when jumping down the page.

## Mobile menus

- The menu button is labelled ("Menu") or carries an accessible name, sits
  within thumb reach, and is at least 40px tall.
- Opening the menu locks background scrolling, moves focus into the menu,
  and returns focus to the button on close.
- Menu links are large tap targets with clear spacing; the main action
  stays visible outside or at the top of the menu, never buried last.
- Closing is obvious: same button, a clear close icon, and tapping a link
  all close it. A menu that survives navigation feels broken.
- Test the menu at 390px with the longest labels and in one right-to-left
  language if the site is multilingual; off-screen panels mirror too.

## Footer and secondary navigation

- The footer repeats the essentials: main pages, contact route, legal
  pages, and social links with honest labels, not icon-only mysteries.
- Breadcrumbs appear when depth exists, showing the real path, with the
  current page as plain text rather than a link to itself.
- In-page section navigation (jump links or a sticky pill bar) suits long
  single pages; highlight the section currently in view.

## States and feedback

- Hover, focus, active, and current states are all designed, not defaults.
  Focus must be visible for keyboard users in both themes.
- Links look like links and buttons look like buttons. A nav item styled
  as a button must act like one.
- External links are marked when leaving the site would surprise people,
  and never hijack the back button.

## Failure handling

- Visitors cannot find a page: rename before restructuring; the label is
  usually wrong, not the position.
- Menu overflows on small screens: shorten labels, then reduce items,
  then move secondary items to the footer. Shrinking text below readable
  size is never the fix.
- Sticky header hides content: add scroll margin to anchored sections and
  retest every jump link.

## Verification gate

- [ ] Five or fewer top-level items, main action distinct, current marked
- [ ] Keyboard walk: open, move, Escape, focus returns, all visible
- [ ] Mobile menu tested at 390px: scroll locked, targets large, closes
- [ ] Every page reachable within two taps from the homepage
- [ ] Anchor jumps land below the sticky header, not under it
