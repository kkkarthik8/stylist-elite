# Prioritization — "what should I buy first?"

`/what-to-buy` scores every capsule **gap** and ranks them. The method is simple on purpose, so the ranking can always be explained.

## Score

```
score = tier × unlock × versatility × urgency × budget_fit × size_stability
```

| Factor | Values |
|---|---|
| **tier** | core = 3 · secondary = 2 · nice = 1 |
| **unlock** — new viable outfits with the *current* wardrobe | 0–2 → 1 · 3–5 → 2 · 6–10 → 3 · 11+ → 4 |
| **versatility** — seasons × occasions × formality range covered | narrow = 1 · moderate = 1.5 · broad = 2 |
| **urgency** | upcoming event = 1.5 · season starting / no current option = 1.3 · replacing worn-out item = 1.2 · none = 1.0 · off-season = 0.8 |
| **budget_fit** | within ceiling and remaining budget = 1.0 · within remaining but over ceiling = 0.5 · exceeds remaining budget = 0 (→ "save up" list) |

## Size stability modifier

When `me/measurements.md` shows the body is actively changing (weight/waist trending over recent months, or the profile notes a goal such as weight loss or muscle gain), multiply by:

| Item fit-sensitivity | Examples | Modifier |
|---|---|---|
| **Size-agnostic** | shoes, watch, sunglasses/eyewear, bags, scarves, hats, jewelry (non-ring), belts (adjust a few inches) | × 1.2 |
| **Size-flexible** | knitwear with stretch, relaxed overshirts, unstructured jackets with room, drawstring/side-adjuster/elastic-back trousers, outerwear sized for layering | × 1.0 |
| **Fit-critical** | tailored suits/blazers, slim dress shirts, fitted trousers/jeans, anything needing significant tailoring | × 0.6 (and recommend a mid-price "bridge" option or waiting) |

Lift the modifier once measurements are stable for ~2–3 months. Never recommend expensive tailoring on a fit-critical item while size is trending.

## Counting "outfits unlocked"

An outfit = a complete, sensible look (top + bottom or dress, + footwear; outerwear/accessories where the season/occasion needs it) where:

- colors work together under the color story (`knowledge/color-theory.md`),
- formality ranges overlap (all pieces within ±1),
- seasons overlap,
- silhouettes follow the profile's proportion goals.

Count the outfits that become possible **only** with the new item. A rough, honest estimate is fine — show 2–3 example outfits as evidence.

## Tie-breakers and overrides

1. **Foundations first:** fill all `core` gaps in footwear, bottoms and tops before `nice` items.
2. **No duplicates:** an item that is ≥80% like something owned in good condition gets `unlock = 1` at most.
3. **Quality over quantity:** prefer one item at quality 4 over two at quality 2 when cost-per-wear is better.
4. **Deal bump:** if a verified current price is at or below `target_price`, flag 🔥 and move it up one rank (never above a higher-tier urgent item).
5. **Off-season opportunity:** off-season items score lower but are flagged 🗓️ when end-of-season sales make them a smart buy now.
6. **User override:** the user can pin an item to the top — record `notes: pinned by user`.

## Output

The ranked list shows: rank, item, slot, tier, score (with factor breakdown), outfits unlocked (+ examples), target/max price, budget impact, and next step (e.g. "run /find-deals w-003").

## Cost-per-wear

Used when comparing candidates for the same slot:

```
cost_per_wear = (price + expected care/repair cost) / (wears_per_year × expected_years)
```

A $300 coat worn 60×/year for 6 years ($0.83/wear) beats a $90 coat worn 60×/year for 1 year ($1.50/wear).
