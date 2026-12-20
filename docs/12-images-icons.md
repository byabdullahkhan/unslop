# 12. Images & icons

**The tell:** Generic stock people pointing at laptops, AI 3D blobs, mismatched aspect ratios, emoji standing in for icons, giant uncompressed hero images.

**Fix:**
- Real over generic: the actual product, place, food, work. If no real imagery exists, a clean typographic hero beats fake stock.
- Consistent aspect ratios per context, `object-fit: cover`, focal point respected on mobile crops.
- One icon family, consistent stroke width and size steps (16/20/24); icons support labels, rarely replace them.
- Performance: modern formats (WebP/AVIF), sized to display, lazy-load below fold, width/height or aspect-ratio set — zero layout shift.

**Verify:** Images sharp but not multi-MB; no shift while loading; icon set looks like one family at a glance.
**Skip if:** No images/icons — mark N/A; don't add decoration to fill the section.
