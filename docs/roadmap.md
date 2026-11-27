# Roadmap

## v1 — Claude-native core ✅ (skeleton built)

- [x] Repo structure, `CLAUDE.md`, README, docs
- [x] Knowledge base: color, body, fit, fabric, accessories, capsule, dress codes, shopping
- [x] Templates + `me/` data files
- [x] Skills: `/setup`, `/inspiration`, `/add-item`, `/capsule`, `/outfit`, `/what-to-buy`, `/find-deals`, `/budget`, `/audit`
- [ ] Run `/setup` and fill in the owner's profile
- [ ] Catalog the current wardrobe
- [ ] Generate first capsule + ranked wishlist

## v1.1 — Daily use

- `/wear` — log what was worn (feeds `wears`, cost-per-wear, and "never worn" detection)
- `/pack` — packing list for a trip from the wardrobe (destination weather + itinerary)
- Seasonal rotation checklist (store / bring out, care before storage)
- Care & maintenance reminders (shoe trees, conditioning, de-pilling, dry cleaning)
- Example persona in `examples/` so forkers can see a filled-in setup

## v2 — Light automation

- `scripts/validate.py` — schema check for YAML files
- Outfit combinatorics script (exact outfit counts instead of estimates)
- Scheduled price-watch: periodic `/find-deals` on `watching` wishlist items, alert when ≤ target price
- Photo auto-tagging assist: batch `/add-item` from a folder of photos

## v3 — Optional UI

- Static local web viewer: wardrobe gallery, capsule checklist, outfit boards (reads the same files)
- Lookbook export (PDF / image grid)

## Ideas parking lot

- Tailor/alterations tracker
- Resale value tracking for high-end items
- Gift wishlist export for family/friends
- Multi-person support (`people/<name>/` instead of `me/`)
