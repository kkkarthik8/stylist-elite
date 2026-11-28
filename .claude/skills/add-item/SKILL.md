---
name: add-item
description: Add one or more clothing or accessory items to me/wardrobe.yaml from a text description or photos. Use when the user runs /add-item, says they bought/own something, or shares photos of items to catalog.
argument-hint: "[description of item(s), or attach photos]"
---

# /add-item — catalog items

Arguments: $ARGUMENTS

## Steps

1. Read `docs/data-model.md` (schema + id prefixes) and `me/wardrobe.yaml` (existing items and highest id per prefix).
2. **Gather details** from the description and/or photos:
   - From photos, infer: category, subcategory, colors, pattern, fit, rough formality, likely seasons. Read visible labels (brand, size, fabric content) when legible. If a photo shows many items, list them back first and confirm.
   - Ask only for what matters and can't be inferred, in **one** message: brand, size, material, approximate price/date, condition. Accept "don't know".
3. **Assess** quality (1–5) using `knowledge/fabric-quality.md` and formality range using `knowledge/dress-codes.md`. Mark guesses in `notes` ("quality estimated from photo").
4. **Assign id** `<prefix>-<NNN>` (next number for that prefix, zero-padded to 3).
5. **Link to capsule.** If `me/capsule.md` exists, match the item to a slot; set `capsule_slot` and update the capsule line to `[x]` with the item id. If it fills a wishlist item, set that wishlist entry's `status: bought`.
6. **Photos.** If a photo was provided as a file, save/rename it to `me/photos/<id>.<ext>` and set `photo`. If it was only attached in chat, note that the user can drop it into `me/photos/` with that name.
7. Append to `me/wardrobe.yaml` (keep valid YAML; `items: []` → `items:` with list).
8. If this was a new purchase and it's not in `me/budget.yaml` purchases, ask whether to log it (→ `/budget` steps).
9. Confirm with a compact table: id, name, category, colors, formality, quality, slot. Give a blunt one-line assessment per the Feedback standard in `CLAUDE.md` (fit/quality/palette issues, overlaps like "duplicates btm-002", or "doesn't earn a place — return it").

## Batch mode

For many items (e.g. "here are 20 photos"), process in groups of ~10, use sensible defaults, ask questions once per batch, and write after each batch so progress isn't lost.
