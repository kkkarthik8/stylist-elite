# stylist-elite

**An AI personal stylist that lives in your repo.** Build a minimal, high-quality wardrobe — clothing and accessories — that works for your body type, skin tone, lifestyle and budget, with Claude Code as the stylist.

- 👕 **Wardrobe inventory** — everything you own, in one editable file
- 🎨 **Personalized** — body proportions, color season, climate, occasions, taste
- 🧩 **Capsule blueprint** — a target wardrobe checklist: what you have, what's missing
- 👔 **Outfit builder** — combinations from what you own, for any occasion
- 🛒 **Buy priority** — ranks gaps by outfits unlocked, versatility and urgency
- 🏷️ **Deal hunting** — live prices, sales, outlets and resale, with links and dates
- 💰 **Budget** — per-item ceilings, spend tracking, "can I afford this?"
- 📸 **Inspiration (optional)** — feed it screenshots or your Instagram saves to learn your taste

There's no app to install. Your data is plain YAML/Markdown, the style knowledge is a set of reference docs, and the workflows are Claude Code skills.

## Getting started

1. **Get your own copy** — use this repo as a template or fork it. **Keep it private** (it will hold your measurements, photos and budget), or gitignore `me/` — see [Privacy](#privacy).
2. **Open it in Claude Code** (CLI, desktop, web, or IDE).
3. Run **`/setup`** — a short interview that fills in your profile and budget.
4. *(Optional)* Drop inspiration images into `me/inspiration/` and run **`/inspiration`**.
5. Run **`/add-item`** to catalog what you own (describe items or attach photos — batches are fine).
6. Run **`/capsule`** to generate your target wardrobe, then **`/what-to-buy`** and **`/find-deals`**.

## Commands

| Command | What it does |
|---|---|
| `/setup` | Onboarding interview → your profile and budget |
| `/inspiration` | Analyze inspiration images / Instagram export → taste profile |
| `/add-item` | Add items to your wardrobe (text or photo) |
| `/capsule` | Build or refresh your target wardrobe checklist |
| `/outfit` | Outfits for an occasion, or "what goes with X?" |
| `/critique` | Brutally honest stylist review of an outfit or item photo |
| `/what-to-buy` | Rank what to buy next |
| `/find-deals` | Find where to buy an item, best prices and sales |
| `/budget` | Budget status, log purchases, affordability checks |
| `/audit` | Review the wardrobe: keep, tailor, replace, donate |

You can also just talk normally — "what should I wear to a friend's beach wedding?" works too.

## Repo layout

```
CLAUDE.md          Claude's operating manual (rules, file map, conventions)
docs/              Vision, data model, prioritization method, roadmap
knowledge/         Style reference docs (color, body, fit, fabric, accessories, …)
templates/         Blank personal files — copied into me/ by /setup
me/                YOUR data: profile, wardrobe, capsule, wishlist, budget, outfits, stores
.claude/skills/    The workflows behind each slash command
```

## Privacy

Everything personal lives in `me/`. If your copy of the repo is **public**, add this to `.gitignore` before committing personal data:

```
me/
```

…and keep a backup of `me/` somewhere private. Claude is instructed never to send personal details (name, measurements) to external services when searching for products.

## Instagram / inspiration — how it works

Instagram doesn't offer an API for your saved posts, so there's no live connection. Two options:

- **Screenshots (best):** screenshot saved posts you love, drop them into `me/inspiration/` (subfolders per collection are fine).
- **Data export:** Instagram → Settings → *Accounts Center* → *Your information and permissions* → *Download your information* → select **Saved** items, JSON format. Put the export in `me/inspiration/instagram-export/`. This gives collection names and post links (not images), so pair it with a few screenshots.

Then run `/inspiration`.

## Customizing

- Edit `knowledge/` docs to change the stylist's principles.
- Edit `docs/prioritization.md` to change how purchases are ranked.
- Add skills in `.claude/skills/<name>/SKILL.md`.

See [`docs/roadmap.md`](docs/roadmap.md) for what's planned.
