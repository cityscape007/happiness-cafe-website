# Happiness Café – full website source backup (happiness.cafe)

This repository is a backup of the live WordPress site https://happiness.cafe, taken 2026-12-01, made without hosting access.

## What is inside
- `index.html`, `our-menu/`, `contact-us/` ... : static HTML snapshot of every public page (46 pages), links rewritten to relative paths.
- `wp-content/`, `wp-includes/`: all CSS, JS, fonts, images and video the pages load (506 files).
- `wp-export/`: raw content export from the WordPress REST API: pages.json, posts.json, media-list.json, types.json. Use it to rebuild the site in a fresh WordPress.
- The menu itself is an iframe of the Cloudflare Pages app (source: repo happiness-cafe-menu).

## How to host the static copy (free)
Cloudflare Pages / Netlify / GitHub Pages: upload this folder as-is, build command none, output directory root.

## Limits (be honest)
- This is a static copy. Contact forms, search, cart/WooCommerce, admin login and anything that needs PHP/database will NOT work.
- WordPress core, theme (Laurent) and plugin PHP code and the database are NOT included; they live on the previous developer's hosting. To get a fully editable WordPress you need a hosting/cPanel backup or must rebuild using wp-export plus the theme/plugins from their vendors.
