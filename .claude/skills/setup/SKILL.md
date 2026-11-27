---
name: setup
description: Onboarding interview for the personal stylist. Fills in me/profile.md and the basics of me/budget.yaml (body, coloring, sizes, lifestyle, climate, style, accessories, shopping prefs, budget). Use when the user runs /setup, is new, or wants to update their profile.
argument-hint: "[section to update, e.g. 'coloring' or 'budget'] (optional)"
---

# /setup — onboarding interview

Goal: a complete, accurate `me/profile.md` and `me/budget.yaml` basics, without overwhelming the user.

Arguments: $ARGUMENTS — if a section name is given, only (re)do that section.

## Steps

1. **Prepare files.** For each file in `templates/` except `taste-profile.md`, if the matching `me/` file is missing, copy it in. Never overwrite an existing `me/` file. Read `me/profile.md` to see what's already filled.
2. **Interview in rounds** (one section per message, 4–7 questions each, offer examples and "skip" — short answers are fine). Order:
   1. Basics + lifestyle & occasions (what a typical week looks like, upcoming events)
   2. Climate & location (city/country — needed for stores and sales)
   3. Body & proportions — use `knowledge/body-types.md` to ask plain-language questions (e.g. "Are your shoulders wider than your hips, about the same, or narrower?"). Offer: "If you share a full-length photo in fitted clothes, I can help assess."
   4. Coloring — use the tests in `knowledge/color-theory.md`. Offer photo analysis (daylight, no filter, white vs cream fabric near face) and always present the season as a **working hypothesis** with reasoning.
   5. Sizes (and any brand sizes they know → `me/stores.md`)
   6. Style & aesthetic, accessories preferences (watch, jewelry metal, bags, eyewear/prescription, hats, neckwear)
   7. Shopping prefs + budget: currency, budget period and total, per-item ceiling, open to resale, sustainability, brands liked/avoided
   8. Goals and pain points
3. **Write as you go.** After each round, update `me/profile.md` (replace `—` values; keep headings intact) and set `Last updated`. Write budget values to `me/budget.yaml`.
4. **Derive.** After coloring + body rounds, fill **Color season**, **Best metal**, **White or cream**, **Silhouette goals** and **Go-to silhouettes**, explaining your reasoning briefly.
5. **Wrap up.** Summarize the profile in ~8 bullets (proportions + silhouette goals, color story hypothesis, lifestyle split, budget). Then suggest next steps:
   - `/inspiration` (optional) if they have Instagram saves or screenshots
   - `/add-item` to catalog the current wardrobe (batches and photos welcome)
   - `/capsule` once the wardrobe is cataloged

## Rules

- Respect skips; leave `—`. Never pressure for weight, age or body photos.
- Neutral, kind language — goals, not flaws.
- Don't invent values. Mark inferred values with "(inferred)".
