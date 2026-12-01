# Happiness Café — Menu website (full source)

> This folder (`menu-app/`) lives inside the repo `happiness-cafe-website`, next to the static copy of the whole WordPress site. Paths below are relative to `menu-app/`. Deploy `menu-app/` as the root of a Cloudflare Pages / Netlify project.

Owner: Cityscape Lifestyle Ltd. It is plain static HTML/JSON/images — **no server, no database, no build step, no developer needed.** Anyone with a free Cloudflare / GitHub / Netlify account can host it in about 5 minutes.

## What is in here

- `index.html` — the whole site (home, menu, dish stories). All CSS + JS inline.
- `menu.json` — menu data: categories → dishes (`n` name, `p` price, `i` image path, `d` description). From Odoo POS (company "Happiness"). Category order here = order on the page (coffee & drinks first).
- `img/<odoo-template-id>.webp` — full-size dish photos (real Odoo photos).
- `t/<odoo-template-id>.webp` — small thumbnails for the list.
- `a/` — home page assets (hero video, chef photos).
- `videos.json` — empty `{}`.
- `wp-embed/` — snippets that put the menu inside the WordPress pages.

## Host it (any one)

- **Cloudflare Pages:** Create → Pages → Connect to Git (or Upload assets) → root directory `menu-app`, framework None, no build command. Live project now: `happiness-demo` → https://happiness-demo.pages.dev (do not delete it unless you move to a new host).
- **Netlify:** drag-and-drop the `menu-app` folder onto https://app.netlify.com/drop.
- **GitHub Pages:** needs a public repo (or paid plan).

## URL modes

- `/` full site · `/#embed` menu only (Our Menu page) · `/#home` top-10 dishes (Home page) · `/#story=<id>` one dish story.

## WordPress connection (happiness.cafe)

The WordPress pages only hold an `<iframe>` of this site plus `wp-embed/parent-script.js` (auto-height, full width, story overlay). Our Menu = page ID 791 (`#embed`), Home = page ID 2422 (`#home`). Old versions of both pages are saved as draft pages 3615 and 3617 in WP admin. If the menu host URL changes, edit `src` in the iframe and `var O` in the script on both pages.

## Updating the menu

Not synced from Odoo automatically. Edit `menu.json` (name `n`, price `p`, description `d`) and redeploy. New dish photo: export from Odoo (`/web/image/product.template/<id>/image_1920`), save as `img/<id>.webp` (~1500px) and `t/<id>.webp` (~256px), set `"i": "img/<id>.webp"`.

## Notes

Fonts load from Google Fonts; everything else is local. No cookies, tracking, backend or API keys. About 77 dishes have no description.
