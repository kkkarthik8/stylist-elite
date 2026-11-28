---
name: critique
description: Elite-stylist critique of an outfit or item from a photo or description — ranked issues, tiered fixes, strict score, verdict. Use when the user runs /critique, shares an outfit photo, or asks "what do you think of this outfit/jacket/look?" or "should I keep this?".
argument-hint: "[attach photo(s)] [occasion/context, optional]"
---

# /critique — elite stylist review

Arguments: $ARGUMENTS

Follow the **Feedback standard** in `CLAUDE.md` strictly. The user wants the truth, not reassurance.

## Steps

1. Read `me/profile.md` (silhouette goals, Use with care list, coloring/palette, sizes, lifestyle), `me/measurements.md` (latest), and as needed `knowledge/body-types.md`, `knowledge/fit-guide.md`, `knowledge/color-theory.md`, `knowledge/fabric-quality.md`, `knowledge/dress-codes.md`. If items are in `me/wardrobe.yaml`, identify them by id.
2. **Inspect the photo systematically** (don't skim):
   - **Silhouette & proportion:** overall shape; where each garment ends relative to the widest point of the body; visual breaks/contrast lines that shorten or widen; vertical line; volume added or removed.
   - **Fit:** shoulder seam position, chest/button pull, collar gap, sleeve length (shirt cuff vs jacket), shirt length untucked, trouser rise, seat, thigh, taper.
   - **Length & break:** stacking, flare, hem relative to shoe.
   - **Fabric & quality:** sheen, drape vs stiffness, wrinkling, pilling, cheap tells.
   - **Color:** palette fit near the face, contrast level, harmony, number of colors.
   - **Footwear & accessories:** shape (toe, bulk), condition, leather/metal consistency, eyewear frame fit and color.
   - **Occasion fit:** right formality? Grooming notes only if they materially affect the look.
3. **Write the critique** in this format:

   **Score: X/10** (strict — 5 forgettable, 7 good, 8 sharp, 9–10 editorial) · one-line verdict

   **What's not working** (ranked by impact) — for each: issue → why (for this body/coloring/occasion) → fix:
   - *Now* (styling: open/close, tuck, roll, swap a piece the user owns)
   - *Tailor* (with rough feasibility per `fit-guide.md`)
   - *Replace* (spec: cut, length, rise, fabric, color)

   **What works** — brief, only genuine strengths.

   **Elevated version** — describe the same outfit idea done right (from owned items first; flag any gap item with its capsule slot).

   **Item verdicts** (when relevant): Keep / Keep + tailor / Return / Retire — no hedging. Respect return windows; note sunk cost doesn't matter.
4. **Record lessons:** add durable findings to `me/profile.md` (Go-to silhouettes / Use with care / Fit notes). Update `me/wardrobe.yaml` item `notes`/`condition`/`status` if items are cataloged. Add replacement specs to `me/wishlist.yaml` (status `idea`) if the user agrees.
5. If the user disagrees, re-examine honestly — change the verdict only if the evidence supports it.
