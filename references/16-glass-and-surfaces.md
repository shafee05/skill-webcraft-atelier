# Glass and Surfaces

Copyright (c) 2026 Mohammad Shafee.

Glass (frosted, translucent panels) works when it reveals depth: a calm
background, a panel floating above it, content crisp on top. Used over
busy imagery or stacked on itself, it turns to fog.

## When glass earns its place

- Over a scene with real depth: gradient, photo, 3D or moving water,
  where seeing a softened version through the panel adds richness.
- For floating elements: navigation bars, hero panels, dialogs, stat
  chips. Large reading areas stay solid; long text on glass tires eyes.
- One glass level per view. Glass on glass on glass flattens the depth
  it was meant to create.

## Building a readable glass panel

- Combine four ingredients: translucent fill, backdrop blur, a hairline
  border lighter than the fill, and a soft shadow. Missing the border
  makes panels melt into the background; missing the shadow makes them
  look printed on.
- Contrast is measured against the busiest background area behind the
  panel, in both themes. If text fails there, raise fill opacity before
  enlarging text.
- Saturation behind the panel often needs a slight boost, because blur
  greys colours out.
- Provide a solid fallback where backdrop blur is unsupported or
  disabled: the panel becomes an opaque surface and the page still
  looks deliberate, never broken.

## Surface hierarchy beyond glass

- Define surface levels as tokens: base, raised, overlay. Each level is
  one step lighter (dark theme) or one step more shadowed (light
  theme), used consistently across cards, menus and dialogs.
- Borders or shadows, rarely both at full strength. Pick the system:
  hairline borders for dense interfaces, soft shadows for spacious
  marketing pages.
- Corner radius is a system too: one radius for panels, a smaller one
  for inner elements, pills only for tags and toggles. Random radii
  read as carelessness.
- Dark surfaces are tinted with the brand hue, not pure black, unless
  the design is deliberately monochrome. Pure black panels on pure
  black backgrounds vanish.

## Performance and motion

- Backdrop blur is expensive over large or moving areas. Keep glass
  panels modest in size, avoid animating blur radius, and test on a
  mid-range phone, not only a desktop.
- Moving backgrounds under glass (water, video, 3D) must move slowly;
  fast motion behind text destroys readability and calm.
- Reduced-motion and data-saver visitors get the still, solid version.

## Failure handling

- Text unreadable over glass: raise opacity, add a scrim, or move the
  panel to a calmer background area. Never solve it with text shadows.
- Panels invisible on some screens: the border or shadow is too weak
  against that background; strengthen the edge, not the fill.
- Page stutters on phones: shrink glass areas, cut blur radius, or swap
  secondary panels to solid surfaces.

## Verification gate

- [ ] One glass level per view, over a background with real depth
- [ ] Contrast passes over the busiest background area, both themes
- [ ] Solid fallback looks deliberate without backdrop blur
- [ ] Surface, border/shadow and radius tokens used consistently
- [ ] Smooth on a mid-range phone; still version for reduced motion
