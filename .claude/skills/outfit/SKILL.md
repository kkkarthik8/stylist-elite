---
name: outfit
description: Build outfits from items the user owns for an occasion, weather, or around a specific item ("what goes with X"), and optionally save them to me/outfits.md. Use when the user runs /outfit or asks what to wear.
argument-hint: "[occasion / weather / item, e.g. 'wedding guest, outdoor, 28°C' or 'what goes with knt-001']"
---

# /outfit — what to wear

Arguments: $ARGUMENTS

## Steps

1. Read `me/profile.md`, `me/wardrobe.yaml` (only `status: active`), `me/capsule.md` (color story), `me/outfits.md`, and as needed `knowledge/dress-codes.md`, `knowledge/color-theory.md`, `knowledge/body-types.md`, `knowledge/accessories.md`.
2. **Clarify only if essential** (one question max): occasion/dress code, weather/temperature, location. If the user gives a city and date, you may web-search the forecast.
3. Determine the target formality (1–5) and season.
4. **Build 2–3 outfits** (more if asked), each a complete look:
   - Base: top + bottom (or dress/jumpsuit) + footwear.
   - Add: layer/outerwear (weather), belt, bag, watch/jewelry, eyewear, scarf/hat as fits.
   - Checks: all pieces within ±1 formality; seasons overlap; ≤3 colors (beyond same-family neutrals); colors near the face from the palette; silhouette follows profile goals; leathers and metals consistent.
   - Prefer items with fewer recent wears (`last_worn`, `wears`) to spread use — and favor pieces not worn in a while.
5. **Present** each outfit as: name · item ids + names · strict score (/10, per the Feedback standard in `CLAUDE.md`) · why it works (1–2 lines) · its weakest point and how to fix it · optional swap (e.g. "rain: swap loafers → Chelsea boots ftw-003").
6. **Gaps.** If no good outfit is possible, say what's missing, which capsule slot it is, and offer `/what-to-buy` — but always give the best possible option from what's owned first.
7. Offer to **save** chosen outfits to `me/outfits.md` under the right heading, and to log the wear (increment `wears`, set `last_worn` to today in `me/wardrobe.yaml`).

## "What goes with X?"

Find the item, then list 3–6 combinations (and say plainly if the item itself is the weak link) from owned items across different formality levels, plus 1 suggestion of a gap item that would unlock more (if any).
