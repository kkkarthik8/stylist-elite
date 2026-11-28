---
name: audit
description: Review the wardrobe item by item and recommend keep, tailor, repair, replace, store, or let go (donate/sell), based on fit, condition, quality, capsule role and wear. Use when the user runs /audit, wants to declutter, or does a seasonal wardrobe review.
argument-hint: "[category | season | 'not in capsule'] (optional)"
---

# /audit — wardrobe review

Arguments: $ARGUMENTS — optional scope (default: whole wardrobe, starting with items not in the capsule).

## Steps

1. Read `me/wardrobe.yaml`, `me/capsule.md`, `me/profile.md`, `me/taste-profile.md` (if present), and `knowledge/fit-guide.md`, `knowledge/fabric-quality.md`, `knowledge/color-theory.md`, `knowledge/capsule-principles.md`.
2. For each item in scope, decide one verdict:
   - **Keep** — fills a slot, fits, good condition.
   - **Tailor** — worth it per the alterations table in `fit-guide.md` (estimate cost vs value).
   - **Repair / care** — resole, re-button, de-pill, clean, condition leather.
   - **Replace** — fills a core slot but worn out or poor quality → add/update wishlist entry with `urgency: replacement`.
   - **Store** — off-season or rarely needed but valuable.
   - **Let go** — orphan (pairs with < 3 items), off-palette near face with no fix, poor fit not worth tailoring, unworn ~12+ months, or duplicate of a better item. Suggest **sell** (higher-value items — mention resale channels) or **donate**.
3. Ask the user about anything you can't judge from data (current fit, how they feel in it). Sentimental items are always the user's call — offer "keep (sentimental)".
4. Present as a grouped table (verdict → items with one-line reasons), with expected impact: items before/after, slots now gaps, wishlist additions.
5. On confirmation: update `status` (`tailoring`, `stored`, `retired`), `condition`, and `notes` in `me/wardrobe.yaml`; update `me/capsule.md` and `me/wishlist.yaml`. Never delete entries — retired items keep their history.

## Rules

- Recommend, never decide — but give unhedged verdicts per the Feedback standard in `CLAUDE.md`. Sunk cost, price and brand don't change a verdict.
- Favor tailoring/repair of high-quality items over replacement (cost-per-wear + sustainability).
