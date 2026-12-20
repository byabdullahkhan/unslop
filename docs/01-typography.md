# 1. Typography scale

**The tell:** Five font sizes that almost match, headings at random weights, tiny grey body text. AI picks sizes per element; humans pick a scale once.

**Fix:**
- One family for UI; optionally a second for display headings. System stack or one well-chosen webfont — loaded with `font-display: swap`.
- Scale tokens, e.g. `--text-xs:12px; sm:14; base:16; lg:20; xl:24; 2xl:32; 3xl:40` (adjust the top end for marketing heroes). Every text element uses a token — no exceptions without a comment.
- Body ≥ 16px, line-height 1.5–1.65; headings 1.1–1.25, tighter letter-spacing as size grows.
- Line length 45–75 characters (`max-width: 65ch` on prose). Left-aligned body text; centered only for short hero lines.
- Weights with intent: 400 body, 500/600 emphasis/UI, 700 headings. Not everything bold.

**Verify:** Grep styles (and utility classes like Tailwind's `text-[17px]`) for font-size values — all from the scale. Read a full page at 390px without zooming or squinting.
**Skip if:** Never fully — every site has text. Single-page sites still get the scale.
