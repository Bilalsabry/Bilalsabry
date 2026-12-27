<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# The binder (`/pokemon`): owner decisions to keep

- **Price history chart uses even spacing.** In `src/app/pokemon/Binder.tsx`,
  `PriceChart` places points one step per pricing, with a date under each dot.
  The owner chose this over spacing by calendar date. Update bundles for this
  page may ship a reference `index.html` whose `chart(h)` spaces points by
  date: port data and other changes from it, but keep the even spacing.
- **The hero fan shows clean card images**, not the owner's photos. If new
  prices move a card into the top three, add `public/pokemon/hero/<id>.webp`
  for it. The grid and the detail sheet keep the real photos.
- **"Update with the latest prices" means re-price from live sources** when no
  update bundle is attached. Follow the re-pricing rules in `README.md`, keep
  every card's existing history, add one dated point per card, and never
  invent a number: where nothing new was found, hold the range and say so.
- **Check the card against its photo before pricing it.** The number printed
  on the card (bottom left, e.g. `270/217`) decides which card it is. One entry
  was priced as the $34 special illustration rare when the photo showed the $2
  Mega Attack Rare of the same Pokémon.
- **The page stays unlisted**: no link from the home page, not in the sitemap,
  `noindex`.
