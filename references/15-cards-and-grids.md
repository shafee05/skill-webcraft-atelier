# Cards and Grids

Copyright (c) 2026 Mohammad Shafee.

Cards group one idea into a scannable unit. A grid of cards succeeds when
the eye can compare items quickly; it fails when every card is a
different height, shape and volume.

## Anatomy of one card

- Fixed order inside every card: media, title, one supporting line,
  meta (price, date, rating), action. Same order, every card, no
  exceptions within a grid.
- One action per card. If the whole card is clickable, inner links must
  not fight it; nested click targets confuse both people and keyboards.
- Titles clamp to a set number of lines with an honest ellipsis; the
  full title remains available on the detail page and to screen readers.
- Badges (sale, new, featured) sit in one consistent corner and mean
  something real. A badge on every card is wallpaper.

## Grid alignment

- Equal heights per row: media aspect ratios match, text areas reserve
  space, and actions sit on one shared baseline at the card bottom.
- Gaps are consistent in both directions and larger than the padding
  inside cards, so grouping reads correctly.
- Column count steps with width (1 on small phones, 2 on large phones
  or small tablets, 3-4 on desktop) and never squeezes cards below a
  readable width to preserve a column.
- The last row may be incomplete; centre it or leave it left-aligned,
  but never stretch orphan cards to fill the row.

## Content honesty

- Ratings show the review count beside them; a 5.0 from two reviews is
  labelled as such, not presented like a 4.8 from two thousand.
- Prices show the real payable figure, with any struck-through original
  being a price that was genuinely charged.
- Images show the actual item, cropped consistently. Mixed stock,
  screenshots and illustrations in one grid look like three sites.

## Interaction states

- Hover lifts or highlights subtly and only where hover exists; touch
  devices get a clear pressed state instead.
- Keyboard focus on a card is as visible as hover, and tab order follows
  reading order.
- Loading uses skeleton cards matching the real card shape, so the grid
  does not jump when data arrives. Empty states explain and offer a
  next step, never a blank area.

## Failure handling

- Ragged rows: a title or image broke the shared structure. Clamp text,
  fix aspect ratios, pin actions to the bottom.
- Grid feels cluttered: reduce per-card content before reducing card
  size. Removing one meta line beats shrinking everything.
- Cards look identical and dull: vary the section around the grid
  (heading, background, one featured wide card), not each card.

## Verification gate

- [ ] Same internal order, media ratio and action baseline in every card
- [ ] Titles clamp cleanly, badges are meaningful and consistent
- [ ] Column steps tested at 390px, tablet and 1440px, no squeeze
- [ ] Ratings carry counts, prices are the real payable figures
- [ ] Skeleton, empty, hover, pressed and focus states all designed
