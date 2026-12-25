# في رغيف — Fi Raghif menu

Digital menu for **في رغيف**, a grill house and hawawshi bakery in Alexandria: every item and price in one aligned column, search, a cart with a running total, and an order that goes to the shop on WhatsApp. It installs on a phone and keeps working offline.

**Live:** https://tarek-hossam-telecom.github.io/fe-reghef/

Built by Tarek Hossam. This is an unofficial preview, not the shop's own page.

## How it is built

- Hand-written HTML, CSS and JavaScript, no framework and no build step.
- `menu.json` holds every item and price; `menu.js` renders it, `order.js` runs the cart.
- `sw.js` and `manifest.json` make it installable and usable offline.
- `admin/` is the owner's side: a Google Sheet with one row per item, published to the site by a Google Apps Script.
