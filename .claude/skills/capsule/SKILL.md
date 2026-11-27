---
name: capsule
description: Build or refresh the target capsule wardrobe (clothing + accessories) in me/capsule.md — a checklist of slots tailored to the user's profile, color story and lifestyle, marked owned or gap. Use when the user runs /capsule, asks what their ideal/minimal wardrobe should be, or after major wardrobe changes.
argument-hint: "[refresh | rebuild | season] (optional)"
---

# /capsule — target wardrobe checklist

Arguments: $ARGUMENTS — `refresh` (default if capsule exists: re-match items, keep slots), `rebuild` (redesign slots from scratch), or a season to focus on.

## Steps

1. Read: `me/profile.md`, `me/taste-profile.md` (if present), `me/wardrobe.yaml`, existing `me/capsule.md`, and `knowledge/capsule-principles.md`, `knowledge/color-theory.md`, `knowledge/body-types.md`, `knowledge/accessories.md`, `knowledge/dress-codes.md`.
2. If the profile is mostly blank, say so and offer `/setup`; you may still draft a generic capsule clearly labeled as provisional.
3. **Color story.** Define base neutrals, light neutral, accents, leathers and metal from coloring + taste + what the user already owns a lot of (don't fight a good existing core). Explain in 2–3 sentences.
4. **Design slots** (on `rebuild` or first run):
   - Start from the relevant starter list in `capsule-principles.md`; weight by the lifestyle split, climate and recurring occasions; apply silhouette goals (e.g. "straight-leg high-rise" in the slot description).
   - Include accessory slots (footwear, bags, belts, watch, jewelry, eyewear, cold/sun accessories, neckwear only if needed).
   - Each slot: kebab-case id, tier (core/secondary/nice), short spec (garment + color options + key fit/fabric notes).
   - Sanity-check outfit math (30+ everyday outfits from core).
5. **Match owned items** to slots (by category, color, formality, fit with the plan). Prefer the best-condition/quality item when several fit. Update `capsule_slot` in `me/wardrobe.yaml` accordingly.
6. List owned items that don't fit any slot under **"Not in capsule"** with a one-line reason (candidates for `/audit`, not automatic disposal).
7. Write `me/capsule.md` using the template structure; fill the summary table and `Last updated`.
8. Report: color story, filled vs gaps by tier, the 3–5 most impactful gaps, and next step: `/what-to-buy`.

## Rules

- Slots are generic specs, not products or brands.
- Respect dislikes and comfort preferences from the profile.
- Keep it minimal: if unsure whether a slot is needed, make it `nice` or leave it out.
