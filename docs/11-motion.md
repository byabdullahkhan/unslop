# 11. Motion

**The tell:** Everything bounces, fades, and floats forever; hero text arrives letter by letter; page feels like a screensaver, content waits for animation.

**Fix:**
- Motion explains change: hover feedback, expand/collapse, page/element entrances that are quick (150–250ms, ease-out) and once.
- No infinite decorative loops, no parallax that fights scrolling, no layout-shifting animation.
- Respect `prefers-reduced-motion`: disable non-essential animation.
- Loading motion only where waiting is real (doc 08).

**Verify:** Use the site with reduced-motion on — fully usable, nothing essential lost. Normal mode: motion noticed only when looking for it.
**Skip if:** No animation present — tick already-good; don't add motion to "complete" this section.
