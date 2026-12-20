# 10. Accessibility basics

**The tell:** Light-grey text on white, focus outlines removed "for looks", divs pretending to be buttons, images with no alt.

**Fix (the 80/20):**
- Contrast ≥ 4.5:1 body text, ≥ 3:1 large text and UI components — check muted text especially.
- Visible `focus-visible` ring on everything interactive; never `outline: none` without a replacement.
- Semantic HTML: one `h1`, headings in order, `<button>` for actions, `<a>` for navigation, lists as lists.
- Alt text that conveys content (empty `alt=""` for pure decoration); labels tied to inputs; icon-only buttons get `aria-label`.
- Touch targets ≥ 44px; don't rely on color alone to convey state (add icon/text).

**Verify:** Keyboard-only walk of each page; contrast-check the palette tokens once (fixing tokens fixes everywhere).
**Skip if:** Never fully — even a landing page gets contrast, focus, semantics, alt.
