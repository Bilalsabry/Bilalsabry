# bilalsabry.com

One quiet page. Name, one line, three short lists, contact.

## Stack

- **Next.js 16** (App Router) + **React 19** + **TypeScript**
- **Tailwind v4** for tokens; most styling is inline + `globals.css`
- No animation or scroll libraries. Everything is CSS + a few small hooks.

## Run

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
```

## Editing content

**Everything is in [`src/lib/data.ts`](src/lib/data.ts)** — the intro line and
the Building / Now / Education lists. Add a row, change a note, done.

## Structure

```
src/
  app/
    layout.tsx        fonts, metadata, JSON-LD
    page.tsx          TopBar · Intro · Rows (per section) · Footer
    globals.css       tokens (light by default, dark via prefers-color-scheme)
    sitemap.ts · robots.ts · manifest.ts · opengraph-image.tsx · icon.tsx
  lib/
    data.ts           ← all content
    actions.ts        shared actions for the palette + terminal
  components/
    TopBar / Intro / Rows / Footer
    CommandPalette    ⌘K / Ctrl+K / "/" — fuzzy search, also the mobile menu
    Terminal          press ` — help, whoami, ls, cat, go, open, neofetch…
    LocalTime · Magnetic · Reveal · Toast
```

## Features

- Light and dark, following the system setting.
- ⌘K command palette and a hidden terminal, both driven by `data.ts`.
- Live New York clock, click-to-copy email.
- `sitemap.xml`, `robots.txt`, web manifest, Open Graph card, JSON-LD Person.
- Respects `prefers-reduced-motion`. Clean print stylesheet.

## The binder (`/pokemon`)

An unlisted page for the Pokémon card collection. It is not in the sitemap, not
linked from the home page, and marked `noindex`. Ways in: the URL, typing
"pokemon" in the ⌘K palette, or `pokemon` in the terminal.

- **Data:** `public/pokemon/cards.json`. To update prices, replace that file.
- **Photos:** `public/pokemon/img/`. A card's `img` field is a path relative to
  `/pokemon/`; leave it empty to show a placeholder.
- **Re-pricing:** each card's `src` is the page its estimate comes from, and
  `basis` says what was read there. A re-price appends one dated point to
  `history` and updates `low`, `high`, `basis` and `asOf`. Rules used on
  Dec 27, 2026:
  - Sold listings with five or more same-grade sales in the last 14 days: the
    middle half of those sales (25th to 75th percentile).
  - Fewer sales: the middle of the five most recent same-grade sales within 60
    days. No same-grade sale since the last pricing: the range is held and the
    note says so.
  - A single market price (Hobby Bin, TCGplayer market): that price ±8%.
  - A completed-sales median plus a market price: the span of the two, ±4%.
  - If a source refuses automated requests, use another source that allows
    them and say so in the note. Do not work around the block.
- **Price history chart:** points are spaced evenly, one step per pricing, with
  the date under each dot. This is deliberate. Reference files in update
  bundles space by calendar date; keep the even spacing when porting them.
- **Hero images:** the fan at the top uses `public/pokemon/hero/<card id>.webp`
  when that file exists, otherwise the card's own photo.
- **Wild Pokémon:** `Wild.tsx` animates sprites from `public/pokemon/sprites/`.
  Walkers stroll along the card tops, flyers cross the screen, Gengar and
  Haunter peek from behind cards. The poké ball button in the top bar turns
  them off; they are also off when the visitor prefers reduced motion. To add
  one, drop a GIF in the sprites folder and add a line to the lists at the top
  of `Wild.tsx`.
- **Code:** `src/app/pokemon/` (`page.tsx`, `Binder.tsx`, `pokemon.css`). All
  styles are scoped to the page.
- `/pokemon#<card id>` opens that card directly. ← and → step between cards.

## Deploying (Vercel)

Root Directory is `site`. Production deploys from `main`. Domain
`bilalsabry.com` is attached in the project's Domains tab.
