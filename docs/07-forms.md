# 7. Forms

**The tell:** Placeholder-only labels that vanish while typing, errors as red borders with no words, form wiped clean after one mistake, "Submit" button, no idea if it worked.

**Fix:**
- Visible `<label>` tied to every input; placeholder shows format example only.
- Right `type` + `autocomplete` (`email`, `tel`, `name`, `one-time-code`…) so phones help instead of hinder.
- Never block paste — password, email and code fields included. Blocking it breaks password managers and pushes people toward weaker passwords they can type; add a show/hide toggle on password fields instead.
- Help text *before* the mistake ("We'll only use this for your receipt"); errors inline, next to the field, in plain words, tied with `aria-describedby`.
- On error: keep everything typed, move focus to first error, summarize at top for long forms.
- Submit: loading state, then clear success confirmation (what happened + what next) or specific failure with retry.

**Verify:** Submit empty, submit wrong, submit right — all three paths are calm and clear at 390px with the keyboard open.
**Skip if:** No forms — mark N/A.
