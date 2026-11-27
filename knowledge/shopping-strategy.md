# Shopping strategy & deal hunting

How `/find-deals`, `/what-to-buy` and `/budget` decide **where, when and how much**.

## Buying rules

1. **Gap first.** Only buy items on `me/wishlist.yaml` (or add them via `/what-to-buy` first). Impulse finds must pass the 3-item pairing test and the 30-wear test ("will I wear this 30+ times?").
2. **Specs before shopping.** Know color, fabric, fit and construction you want (from the wishlist `specs`) — compare candidates against specs, not vibes.
3. **Target and walk-away prices.** `target_price` = good deal; `max_price` = walk away. Never exceed `per_item_ceiling` in `me/budget.yaml` without explicit approval.
4. **Total cost.** Include shipping, import duties/taxes, return shipping risk, and tailoring.
5. **Return policy matters** — prefer free returns/exchanges when buying a new brand or size online.
6. **Cost-per-wear** (see `docs/prioritization.md`) decides between a cheaper and a better option.

## Where to look (by channel)

| Channel | Good for | Watch out for |
|---|---|---|
| **Brand direct / DTC** | consistent sizing, new releases, repairs/warranty | full price outside sales |
| **Department stores / multi-brand retailers** | trying sizes, price-matching, loyalty sales | markups, mixed quality |
| **Brand outlets / factory stores** | big discounts | outlet-only (lower-grade) lines — compare specs |
| **Off-price retailers** | occasional gems | inconsistent stock, final-sale |
| **Resale (luxury & general)** | heirloom-tier items at 30–70% off; shoes, bags, outerwear, tailoring, watches | condition, authenticity, sizing, no returns |
| **Local tailors / makers** | made-to-measure value in some regions | lead time, consistency |
| **Marketplaces** | price comparison | counterfeits, third-party sellers |

The user's region-specific vetted stores live in `me/stores.md` — check there first and add good finds.

## When to buy (typical sale calendar)

Varies by region and retailer — confirm and record region specifics in `me/stores.md`.

- **End-of-season sales:** late Dec–Jan (winter goods) and late Jun–Jul (summer goods) — deepest markdowns on seasonal items.
- **Black Friday / Cyber Monday (late Nov):** broad sitewide discounts, good for staples and premium brands that rarely discount.
- **Boxing Day / post-holiday (late Dec)** in many regions.
- **Mid-season sales** (spring/autumn) at many brands.
- **Regional festivals and national sale events** (e.g. holiday shopping seasons, big e-commerce sale days) — record them in `me/stores.md`.
- **Buy off-season** for coats, boots, knitwear (summer) and linen, sandals (winter).
- **New-subscriber codes** (often 10–15%) — use a dedicated email address for newsletters.

## Deal-hunting tactics

- Compare at least **3 sources** (brand, a retailer, resale) for anything above ~25% of the per-item ceiling.
- Check **price history** where available; a "sale" price may be the normal price.
- Look for **price-match / price-adjustment** policies after purchase.
- Stack: sale + signup code + cashback/loyalty where allowed.
- Set **size-specific alerts** (resale saved searches, brand restock alerts).
- For resale: check measurements (not just size tag), photos of wear points (heels, soles, collars, corners of bags), seller ratings, authentication services for luxury.
- Consider **previous-season colors** of the same item — often 30–50% off.

## Recording a find (`/find-deals` output)

For each candidate: store, product name, URL, price, full price, currency, condition (new/outlet/resale), size availability, shipping/returns, date checked, and how well it matches specs. Always state "price checked on YYYY-MM-DD" — prices change.

## Red flags

- Prices far below market on a luxury item (counterfeit risk).
- Sites with no physical address, no returns policy, or recently created domains.
- "Final sale" on an untested size or brand.
- Sale "original prices" that never existed.
