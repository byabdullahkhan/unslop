# 3. Color discipline

**The tell:** Purple-to-blue gradient hero, three accent colors competing, colored shadows, text in five greys that don't match.

**Fix:**
- Tokens: `--bg`, `--surface`, `--text`, `--muted`, `--border`, `--accent`, `--accent-hover`, plus semantic `--success/--warning/--error`. Everything references tokens.
- Neutrals carry ~90% of the screen. **One** accent, reserved for primary actions, links, and key highlights — scarcity is what makes it read as "click me".
- Gradients only if the brand deliberately owns one; then one gradient, used sparingly, never behind body text.
- Dark mode (if present): true token swap, not inverted leftovers; check both.
- Keep the owner's brand color as the accent unless they ask to change it.

**Verify:** Count accent colors on a screenshot — one. Contrast: body text ≥ 4.5:1, large text/UI ≥ 3:1, in light and dark.
**Skip if:** Owner mandates a multi-color brand system — then systematize theirs instead of replacing it; note in report.
