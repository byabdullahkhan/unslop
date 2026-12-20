# 6. Buttons & interactive states

**The tell:** One flat button style for everything, no hover, invisible focus, double-clicks submit twice, "disabled" that looks enabled.

**Fix:**
- Hierarchy: primary (accent, filled) once per view; secondary (outline/neutral); ghost/text for minor actions; destructive clearly red and separated.
- States on every interactive element: hover, `focus-visible` ring, active, disabled (muted + `cursor: not-allowed` + actually disabled), loading (spinner + label change, button disabled while pending).
- Consistent padding/radius from tokens; tap target ≥ 44px tall on mobile.
- Links look like links without hover (color + underline in prose).

**Verify:** Tab through the page — focus always visible. Click submit twice fast — one submission. Hover every control — feedback everywhere.
**Skip if:** Read-only page with no controls — check links/focus only, mark rest N/A.
