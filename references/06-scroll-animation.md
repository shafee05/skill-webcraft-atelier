# Scroll Animation

Copyright (c) 2026 Mohammad Shafee.

- Reveal content once as it enters, then leave it settled. Replaying on every scroll feels restless.
- Content must be visible if JavaScript fails; never hide it in CSS and wait for a script to rescue it.
- Stagger groups by 40ms to 80ms, and cap the total stagger so the last item is not late.
- Parallax stays subtle and never moves text over text.
- Test with slow scrolling and with fast flick scrolling on a real phone.
