# Performance Budget

Copyright (c) 2026 Mohammad Shafee.

Speed is a design feature. A premium page that takes six seconds on a
mid-range phone is not premium; it is a poster nobody waits for. Set a
budget before building, then spend it deliberately.

## Set the budget in numbers

- Decide limits before the first asset is added: total page weight,
  largest image, number of fonts, and how much JavaScript the first
  screen may carry. Write them where the team can see them.
- Judge on a mid-range phone on a real network, not a desktop on
  fibre. If it feels instant there, it is instant everywhere.
- The first screen matters most: headline, main action and hero
  visual should arrive first; everything below the fold can wait
  its turn.

## Spend where visitors notice

- Images are usually the heaviest line item. Serve each at most
  twice its displayed size, in a modern format, compressed until
  quality loss is invisible at normal viewing distance.
- Fonts: two families maximum, subset where possible, swap display
  so text appears immediately in a fallback and upgrades quietly.
- Video and 3D are luxuries bought with budget: poster first,
  lazy-load, pause off-screen, and a still that still looks finished
  for data-saver visitors.
- Third-party scripts (chat, analytics, embeds) each pay rent.
  Every one must justify its weight or load after the page is
  already usable.

## Keep the page still while it loads

- Reserve space for images, embeds and late content with fixed
  aspect ratios, so text never jumps under the reader's finger.
- Skeletons match the final layout's shape; a spinner in an empty
  box tells the visitor nothing about what is coming.
- Nothing above the fold depends on a slow request. If the hero
  needs data, render a complete static version first and enhance.

## Measure, then fix the biggest thing

- Run a lab audit (Lighthouse or equivalent) and read the actual
  list: largest contentful paint, layout shift, total blocking
  time. Fix the single biggest cause before micro-optimising.
- Re-measure after each change; a fix that does not move the number
  was not the bottleneck.
- Test the slow path deliberately: throttled network, images
  blocked, JavaScript off. The page should degrade to readable,
  not to blank.

## Failure handling

- Page slow only on phones: check image sizes and backdrop blur
  areas first, then JavaScript weight.
- Layout jumps while loading: find the element without reserved
  space; it is almost always an image, embed or late banner.
- Audit score fine but page feels slow: measure on a real device;
  lab scores hide font swaps and third-party delays.

## Verification gate

- [ ] Written budget for weight, images, fonts and first-screen JS
- [ ] First screen usable fast on a mid-range phone, real network
- [ ] No layout shift from images, embeds or late content
- [ ] Every third-party script justified or deferred
- [ ] Slow-path test passed: throttled, no images, no JavaScript
