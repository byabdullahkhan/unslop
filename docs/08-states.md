# 8. Empty / loading / error states

**The tell:** AI designs the happy path with data. Real users meet blank screens, endless spinners, and raw error text.

**Fix — every list, feed, table, dashboard widget gets three designed states:**
- **Empty:** what's missing, why, and the one action that fills it ("No orders yet — share your menu link to get the first one"). Friendly, not apologetic.
- **Loading:** skeleton matching final layout (no jump when data lands) or a spinner with a label for short waits; never block the whole page for one widget.
- **Error:** plain-language what happened + retry button; never raw codes/stack traces (see also Vibe Shield doc 09).

**Verify:** Force each state (empty account, throttled network, broken request) — all three look intentional at mobile + desktop.
**Skip if:** Fully static site with no dynamic content — mark N/A.
