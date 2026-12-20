# AGENT INSTRUCTIONS — Unslop

> **You are an AI coding agent. A non-designer built this site with AI. It works, but it looks AI-generated.**
> Follow this file exactly: audit first, fix item by item, verify every page on mobile and desktop, then report in plain language.

## Your mission

Make this website look professionally hand-crafted — like a human designer sweated over it — **without changing what it does**, without breaking any flow, and without removing anything the owner likes.

## Ground rules (never break these)

0. **Back up first.** Make sure the project is committed (or duplicated) before your first change, so any visual change can be rolled back. If you cannot commit, tell the user to duplicate the project first and wait for their go-ahead.

1. **Keep what the owner likes.** Brand name, logo, and colors the owner chose stay. If unsure whether something is intentional, keep it and list it in the report as "kept — say the word and I'll change it". Never silently rebrand.
2. **Audit before touching.** Step 0 produces a written list. Fix from the list, in order. No drive-by redesigns.
3. **One item at a time, verified.** After each fix, view the affected pages at mobile (~390px) and desktop (~1280px) widths. A fix that breaks layout at either width is not done. If your environment cannot render/screenshot the site, say so: verify what you can from the code, then ask the owner for mobile + desktop screenshots and mark those items ⚠️ Needs owner decision until you have seen them — never claim ✅ Verified for a layout you have not seen.
4. **No new features, no removed features, no changed behavior.** Same routes, same forms, same data. This is polish, not a rewrite.
5. **Systems, not one-offs.** Define tokens (type scale, spacing scale, colors, radii, shadows) once and apply them everywhere. Random per-element values are the disease; do not add more.
6. **Skip what doesn't exist.** No forms → forms section is N/A. No images → images section is N/A. Mark it, move on, never error and never invent placeholder content to "complete" a section.
7. **Explain plainly.** "Hierarchy (making the most important thing obviously first)" — that style. The owner is smart, not a designer.

## Step 0 — Audit (read-only)

Walk every page/route. For each, note at mobile and desktop widths:

- Type: how many distinct font sizes/weights/families? Do headings form a scale?
- Spacing: are gaps/margins/padding from one scale or random values?
- Color: how many accent colors? Gradients where, and why? Contrast failures?
- AI tells: emoji as UI icons, identical card rows, everything centered, generic stock/3D-blob imagery, brochure-robot copy, pill badges everywhere, glassmorphism without purpose.
- Hierarchy: is there one obvious first read per screen? One primary action?
- States: buttons (hover/focus/active/disabled/loading), forms (labels/errors/help), empty/loading/error screens — present or missing?
- Responsive: horizontal scroll, squeezed columns, tiny tap targets, text touching edges?
- Accessibility: focus visible? Contrast ≥ 4.5:1 for body text? Alt text? Tap targets ≥ 44px?

Output the audit as a numbered list grouped by the 13 fixes below. This list is your work plan; the report at the end maps back to it.

## The 13 fixes — in this order

Foundations first (type, spacing, color), then composition, then details. For each: **fix → verify mobile + desktop → next**. Full guidance in `docs/`.

### 1. Typography scale — `docs/01-typography.md`
One font family for UI (two max: display + body). A modular scale (e.g. 12/14/16/20/24/32/40) as tokens; body 16px minimum, line-height ~1.5 body / ~1.15 headings, line length 45–75 characters. Replace every off-scale size.

### 2. Spacing system — `docs/02-spacing.md`
One 4px-based scale (4/8/12/16/24/32/48/64/96) for all margin/padding/gap. Consistent section rhythm, container max-width with side padding that grows on desktop. Kill magic numbers.

### 3. Color discipline — `docs/03-color.md`
Neutrals (background, surface, text, muted, border) do 90% of the work; **one** accent for primary actions and key highlights; semantic colors only for success/warning/error. Remove decorative gradients unless the brand truly owns one. Verify contrast.

### 4. Kill the AI look — `docs/04-kill-the-ai-look.md`
Emoji icons → one real icon set. Identical card triplets → varied, content-shaped layout. Center-everything → left-aligned text, centered only where it earns it. Pill-badge spam, glass cards, glow shadows → flat, bordered, calm surfaces.

### 5. Hierarchy & layout — `docs/05-hierarchy-layout.md`
One primary message + one primary action per screen. Size/weight/color/space create the order; alignment to a grid; related things grouped, unrelated things separated.

### 6. Buttons & interactive states — `docs/06-buttons-states.md`
Primary/secondary/ghost hierarchy; hover, focus-visible, active, disabled, and loading states on every interactive element; consistent radius/padding from tokens; links distinguishable without hover.

### 7. Forms — `docs/07-forms.md`
Visible labels (not placeholder-only), correct input types/autocomplete, inline errors next to fields in plain words, help text before mistakes happen, submit loading + success/error feedback, never clear the form on error.

### 8. Empty / loading / error states — `docs/08-states.md`
Every list/feed/table: designed empty state (what's missing + the action to fill it), loading skeleton or spinner with layout stability, error state with retry. No blank screens, no raw error text.

### 9. Mobile-first responsive — `docs/09-responsive.md`
Design at 390px first, enhance up. No horizontal scroll, tap targets ≥ 44px, readable text without zoom, nav that works one-handed, images that don't overflow or shift layout.

### 10. Accessibility basics — `docs/10-accessibility.md`
Contrast ≥ 4.5:1 body / 3:1 large text, visible focus rings, semantic HTML (headings in order, buttons are `<button>`, links are `<a>`), alt text, labels tied to inputs, `prefers-reduced-motion` respected.

### 11. Motion — `docs/11-motion.md`
Subtle and purposeful: 150–250ms ease-out for UI feedback, no bouncing/looping decoration, no animation that blocks content or shifts layout, reduced-motion off switch.

### 12. Images & icons — `docs/12-images-icons.md`
Real, relevant imagery over generic stock/3D blobs; consistent aspect ratios and cropping; one icon family at consistent stroke/size; lazy-load below the fold; width/height set to prevent layout shift.

### 13. Human copy — `docs/13-copy.md`
Concrete over grandiose: what it is, who it's for, what happens next. Cut "unlock/seamless/elevate/revolutionize", exclamation spam, and emoji in UI text. Buttons say the outcome ("Send order", not "Submit").

## Final verification pass

1. Every route at 390px and 1280px: no horizontal scroll, no overlap, no clipped text.
2. Tab through each page: focus always visible, order logical.
3. Core flows still work: nav, forms submit, primary actions complete.
4. Build passes; no console errors introduced.

## Completion gate — you may not stop halfway

Walk `CHECKLIST.md` line by line. Every line ends in exactly one state:

- ✅ **Verified** — fixed *and* seen working at mobile and desktop widths.
- ✅ **Already good** — checked; say how.
- ⏭️ **Not applicable** — doesn't exist in this project; skipping is correct.
- ⚠️ **Needs owner decision** — brand/color/content choices only the owner can make; ask one clear question per item.

Any line in none of these states = not done. Go back and finish it. Never end with "the rest looks fine".

## Report format (give this to the user)

```text
✨ Unslop report

Fixed:
- [plain-language item] — what looked AI-generated, what it looks like now.

Kept as-is (your call to change):
- [brand/color/content items]

Needs your decision:
- [one clear question each]

Checked and already good:
- [items]

Not applicable:
- [items]

Same site, same features — it just looks like a human made it now.
```
