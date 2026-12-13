# Images and Media

Copyright (c) 2026 Mohammad Shafee.

Images carry the premium feeling faster than any decoration, and they are
also the most common reason a beautiful page feels slow. Treat every image
as a budgeted asset with a job, a size, and a fallback.

## Give every image a job

- Name the job before choosing the file: prove the product, show the person,
  set the mood, or explain a step. An image with no job is decoration tax;
  remove it or make it earn its place.
- Prefer real photography of the actual product, place, or person over
  generic stock. One honest photo beats five polished stock shots.
- Never stretch, squash, or crop through faces, logos, or text. Set the
  crop focal point deliberately instead of accepting the centre default.

## Size, format, and weight

- Serve the size the layout actually displays, at most twice that for
  high-density screens. A 400px card never needs a 3000px original.
- Use modern formats (WebP or AVIF) with a JPEG or PNG fallback only where
  support requires it. Keep transparent PNGs for logos and cut-outs only.
- Set a weight budget per section before building, for example under 200 KB
  for a hero image and under 80 KB for a card image, and check real files
  against it instead of guessing.
- Compress once at export with quality you have visually checked. Repeated
  re-compression of an already compressed file only adds artefacts.

## Loading behaviour

- The hero image loads eagerly with high priority; everything below the
  fold loads lazily. Never lazy-load the first thing the visitor sees.
- Reserve the exact aspect ratio in CSS before the image arrives, so text
  never jumps while loading. Layout shift reads as broken, not as loading.
- Show a placeholder that matches the final shape and tone: a soft colour
  block or blurred thumbnail, never a spinner in an empty hole.
- Preload only the one image that decides first impression. Preloading
  everything preloads nothing.

## Alt text and captions

- Alt text says what a sighted visitor learns from the image, in one short
  sentence. Decorative images get empty alt so screen readers skip them.
- Never start alt text with "image of" and never stuff keywords into it.
- Captions add information the image cannot show: date, place, credit, or
  what to notice. If the caption repeats the alt text, delete one of them.

## Video and animated media

- Autoplay only muted, looping, short, and pausable, with a poster frame
  that looks finished on its own if the video never plays.
- Respect reduced-motion and data-saver settings: show the poster instead.
- Keep background video under a few megabytes; if it needs more, it is a
  feature video and deserves controls, not a background.

## Failure handling

- Image fails to load: the reserved box, alt text, and background tone must
  still leave the section readable and intentional, never a broken icon.
- Image looks cheap: check crop, light, and colour grade before adding
  filters or overlays. A dark overlay hides a bad photo; it does not fix it.
- Page feels slow: weigh the images first. The heaviest file is usually
  the whole problem.

## Verification gate

- [ ] Every image has a stated job, honest alt text, and a reserved shape
- [ ] Hero eager, below-fold lazy, only one preload
- [ ] No image served larger than twice its displayed size
- [ ] Page checked with images blocked: still readable, still finished
- [ ] Mobile screenshot checked for crops through faces or text
