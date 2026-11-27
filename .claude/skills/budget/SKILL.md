---
name: budget
description: Show budget status, log a purchase, set or change budget settings, or answer "can I afford X?" using me/budget.yaml. Use when the user runs /budget, mentions buying something, or asks about spending.
argument-hint: "[status | log <purchase> | set <setting> | can I afford <item/price>]"
---

# /budget — spending and affordability

Arguments: $ARGUMENTS (default: `status`)

## Status

1. Read `me/budget.yaml` (and `me/wishlist.yaml` for planned spend).
2. Compute for the current period: total, spent, remaining, % used, savings vs full price, spend by category (via linked `item_id`/`wishlist_id`), and **planned** spend for top-ranked wishlist items.
3. Show a compact summary + whether the current buy plan fits. Warn at ≥80% used. If the period has ended, offer to start a new one.

## Log a purchase

1. Collect: date (default today), description, store, price, full price (if on sale), and link to wishlist/wardrobe ids.
2. Append to `purchases`. Mark the wishlist entry `status: bought`.
3. If the item isn't in `me/wardrobe.yaml` yet, run the `/add-item` steps.
4. Show the updated remaining budget.

## Set / change settings

Update `currency`, `period`, `total_budget`, `per_item_ceiling`, `deal_reserve`, `allocations`. Confirm changes back.

## "Can I afford X?"

Check against: remaining budget, `per_item_ceiling`, category allocation, and the impact on higher-ranked wishlist items. Answer **Yes / Yes, but… / Not now** with the trade-off spelled out (e.g. "Yes, but it delays the #1 coat until February"). Suggest a cheaper route if useful (resale, sale window).

## Rules

- `budget.yaml` stores raw data only; derived numbers are computed each time.
- If budget settings are blank, ask for them (or offer `/setup` budget section).
