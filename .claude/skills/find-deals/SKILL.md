---
name: find-deals
description: Live web search to find where to buy a wishlist item — best stores, current prices, sales, outlets and resale — matched against specs and budget, and record candidates in me/wishlist.yaml. Use when the user runs /find-deals, asks where to buy something, or wants the best price on an item.
argument-hint: "[wishlist id like w-003, or an item description]"
---

# /find-deals — where to buy, best price

Arguments: $ARGUMENTS (default: top-ranked wishlist item not yet `ready`/`bought`)

## Steps

1. Read the wishlist entry (`me/wishlist.yaml`), `me/budget.yaml`, `me/stores.md`, `me/profile.md` (country, sizes, resale openness, brand likes/avoids, sustainability), `knowledge/shopping-strategy.md`, and `knowledge/fabric-quality.md`.
2. **Plan searches** (send several at once):
   - Vetted stores from `me/stores.md` first.
   - Brand/DTC and retailers that ship to the user's country.
   - Outlet / previous-season colors.
   - Resale (if the profile allows) — using size + key spec terms.
   - Current or upcoming sale events in the user's region (check the date: e.g. late November → Black Friday week).
   Search queries must contain only product terms (+ size/region if needed) — never the user's name or personal details.
3. **Evaluate candidates** against specs: material, construction, fit, color, size availability. Discard ones that fail specs even if cheap. Note quality red flags.
4. **Compute total cost:** price + shipping + duties/taxes (if cross-border) + likely tailoring. Compare against `target_price`, `max_price`, `per_item_ceiling`, and remaining budget.
5. **Report** 3–6 best candidates in a table: store · product · condition (new/outlet/resale) · price (full price) · total cost · spec match · returns · link · checked date. Then a recommendation:
   - **Buy now** (≤ target, good spec match, good returns), or
   - **Watch** (set target, suggest the sale window / alert to set), or
   - **Adjust** (specs or budget unrealistic — propose a change).
6. **Record** candidates in the wishlist entry's `candidates` (with `checked` date), update `status` (`watching` / `ready`), and add any good new stores or sale dates to `me/stores.md`.

## Rules

- Every price is from a search done now, with a link and date. If a page couldn't be verified, say so.
- Never exceed the ceiling silently; flag and offer alternatives (resale, previous season, a different brand tier).
- Flag counterfeit risk on suspiciously cheap luxury listings.
- Don't buy or log in anywhere — the user purchases; then log with `/budget` and `/add-item`.
