# Colour and Theme

Copyright (c) 2026 Mohammad Shafee.

- Build the palette from three roles: base, surface, and accent. Accent marks action, not decoration everywhere.
- Define tokens once (base, surface, text, muted, accent, border) and let components read tokens, never raw hex values.
- Check contrast for body text and buttons in both light and dark themes.
- Dark themes need softer whites and lifted surfaces; pure black with pure white glares.
- Test the theme switch before first paint so the page never flashes the wrong theme.
