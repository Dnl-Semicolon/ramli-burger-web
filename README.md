# Ramli Burger 🍔

Static 3-page e-commerce demo for a Malaysian mamak-style burger shop.
Plain HTML/CSS/JS — no frameworks, no build step, no backend.

## Files

- `index.html` — Hero, tagline, CTA to menu
- `menu.html` — Menu grid (loaded from `menu.json` via `fetch`, with inline fallback for `file://`)
- `checkout.html` — Cart review, fake payment form, order confirmation
- `menu.json` — Menu data (6 items)
- `style.css` — Shared styles (red/yellow mamak palette, Poppins + Bungee fonts)
- `hero.jpg` — Hero image placeholder (swap `src` in `index.html` to your S3 URL)

## Run

**Option A — Open directly:**
```
open index.html
```
Works out of the box. `menu.html` uses an inline fallback when `fetch('menu.json')`
is blocked by the browser's `file://` CORS rules.

**Option B — Serve locally (recommended, uses the real JSON):**
```
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Cart

Cart stored in `localStorage` under the key `ramliCart`.
Structure: `[{ id, name, price, emoji, qty }, ...]`.

Clear manually in devtools:
```js
localStorage.removeItem('ramliCart')
```

## Notes

- Hero image: `index.html` references `hero.jpg`. Replace with your S3 URL when ready.
- No real payments — "Bayar Sekarang" is a demo that generates a random `#RB-XXXX` order ID, clears the cart, and redirects home after 3s.
- Copy is deliberately Manglish — "Best burger in town la!", "Abang rider otw", etc.
