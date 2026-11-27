---
name: what-to-buy
description: Score and rank capsule gaps to decide what to buy first, within budget, and update me/wishlist.yaml. Use when the user runs /what-to-buy, asks what to buy next, or asks whether a specific item is worth buying.
argument-hint: "[optional: an item they're considering, a category, or 'top 5']"
---

# /what-to-buy — prioritized buy list

Arguments: $ARGUMENTS

## Steps

1. Read `docs/prioritization.md` (the method), `me/capsule.md`, `me/wardrobe.yaml`, `me/wishlist.yaml`, `me/budget.yaml`, `me/profile.md` (upcoming events, climate), and `knowledge/shopping-strategy.md`.
2. If `me/capsule.md` has no slots yet, run the `/capsule` steps first (or ask).
3. **Budget status:** compute spent and remaining for the current period from `purchases`.
4. **For each gap slot** (and existing wishlist items not bought/dropped):
   - Write or refine `specs` (color from color story, fabric/construction targets from `knowledge/fabric-quality.md`, fit from `knowledge/fit-guide.md` + silhouette goals).
   - Estimate `outfits_unlocked` with 2–3 example outfits.
   - Score with the formula; record factor breakdown in your reasoning.
   - Set `target_price` and `max_price` (≤ `per_item_ceiling` unless the user approved more) based on quality tier needed and typical market prices — if you state market prices, they must come from a web search with date.
5. **Rank**, apply tie-breakers/overrides, flag 🔥 (verified deal ≤ target) and 🗓️ (off-season opportunity).
6. Update `me/wishlist.yaml`: add new entries (`status: idea` or `researching`), update scores/ranks, set `last_ranked` to today. Don't delete user entries; mark `dropped` instead.
7. **Report** a table: rank · item · tier · score · outfits unlocked · target/max · budget after purchase. Then:
   - a recommended **buy plan** that fits remaining budget (e.g. "now: #1 and #3; wait for January sales: #2"),
   - items parked on "save up" (budget_fit = 0),
   - next step: `/find-deals w-00X` for the top item(s).

## Considering a specific item ("should I buy this?")

Evaluate it against the method: which slot it fills (or none), outfits unlocked with examples, duplicates owned, quality vs price, cost-per-wear, budget impact. Give a clear **Buy / Wait for sale / Skip** verdict with reasoning. If buy, add it to the wishlist.
