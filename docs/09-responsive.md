# 9. Mobile-first responsive

**The tell:** Desktop design squeezed onto a phone: horizontal scroll, 12px text, buttons too small to tap, hero eating the whole first screen.

**Fix:**
- Build at ~390px first; add complexity at breakpoints (~640 / 1024) only where space earns it.
- No horizontal scroll ever (`overflow-x` bugs hunted down, not hidden globally as a crutch).
- Tap targets ≥ 44×44px, spacing between them; primary action reachable by thumb.
- Fluid type/spacing with `clamp()` inside the scales; images `max-width:100%`, aspect-ratio reserved.
- Nav: simple, obvious menu on mobile; current page indicated; header doesn't cover content when jumping to anchors.
- Test with real content, not sample content: a very long name, an unbroken email/URL, one item and a hundred items, a missing image. Long words wrap or truncate cleanly (`overflow-wrap`, `min-width: 0` in flex/grid) instead of pushing the layout sideways.

**Verify:** Every route at 390px and 1280px: no scroll-x, no overlap/clipping, readable without zoom, actions tappable.
**Skip if:** Never — for most consumer sites the majority of traffic is mobile; this section is mandatory.
