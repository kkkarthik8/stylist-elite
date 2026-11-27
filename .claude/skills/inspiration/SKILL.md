---
name: inspiration
description: Optional. Analyze inspiration images (screenshots, Instagram saved collections export, Pinterest saves) in me/inspiration/ to build me/taste-profile.md describing the user's taste. Use when the user runs /inspiration, shares outfit images they like, or mentions their Instagram saves.
argument-hint: "[subfolder or collection name] (optional)"
---

# /inspiration — taste profile from inspiration

Arguments: $ARGUMENTS — optional subfolder/collection to focus on.

## Background

Instagram has no API for saved posts, so there's no live connection. Inputs supported:
- **Images** in `me/inspiration/` (any subfolders — treat folder names as collection names). Screenshots work best.
- **Instagram data export** in `me/inspiration/instagram-export/` (JSON). Look for files such as `saved_collections.json` / `saved_posts.json` (paths vary by export version — search the folder). These contain collection names, post URLs and timestamps, **not images**. Instagram pages generally can't be fetched without login, so use the export for collection structure and ask for screenshots of key posts.
- **Images attached in chat** — offer to save them into `me/inspiration/`.

If the folder is empty, explain the options above (see README "Instagram / inspiration") and stop.

## Steps

1. List the files in `me/inspiration/` (or the given subfolder). Note the count and collections.
2. If an Instagram export is present, parse it: summarize collection names, post counts, and save dates (recent saves = current taste). Ask the user to screenshot ~10–30 representative posts if there are no images.
3. View the images (batch them; for large sets sample across collections and time). For each, note: garments, silhouette/fit, colors, fabrics/textures, formality, accessories, overall vibe.
4. Aggregate into patterns — what recurs in ≥20–30% of images is "taste"; one-offs are noise.
5. Read `me/profile.md` and `knowledge/color-theory.md` + `knowledge/body-types.md`. **Reconcile**: where taste matches the profile's recommendations, where it conflicts, and how to translate (e.g. "lots of oversized boxy tailoring — keep the relaxed feel but choose a defined shoulder to balance your hips"; "loves all-black — use charcoal or espresso near the face").
6. Write `me/taste-profile.md` from `templates/taste-profile.md` (create if missing; overwrite sections on re-run, keep source references cumulative). Include "Images analyzed" count and date.
7. Add 1–3 lines to the **Style & aesthetic** section of `me/profile.md` (e.g. three words, style icons) if blank — confirm with the user first.
8. Summarize the taste in 5–7 bullets and suggest how it should shape the capsule (e.g. "re-run /capsule to reflect your relaxed-tailoring taste").

## Rules

- Describe styles, not people; don't identify people in images.
- Inspiration informs, the profile constrains: never recommend something that conflicts with the user's stated dislikes or budget just because it appears in inspiration.
