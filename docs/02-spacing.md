# 2. Spacing system

**The tell:** 13px here, 27px there, sections glued together then a giant void. Spacing by vibes is the fastest "AI made this" signal after gradients.

**Fix:**
- One scale: `4 8 12 16 24 32 48 64 96` (px). Every margin, padding, and gap uses it.
- Proximity = meaning: tight inside a component (8–16), medium between components (24–32), large between sections (64–96 desktop, 48 mobile).
- One container: `max-width` ~1100–1280px, side padding 16–24px mobile growing to 32–48px desktop, same on every page.
- Align to edges: headings, text, and cards share left edges. Nothing floats 6px off-grid.

**Verify:** Grep for spacing values — all on-scale. Scroll each page: rhythm feels even, groups read as groups.
**Skip if:** Never — but a one-screen page may only need the small end of the scale.
