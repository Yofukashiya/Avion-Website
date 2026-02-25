# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML/CSS/JS site (no package manager, no build step, no test framework, no linting tools).

### Running the dev server

Serve the site with any static file server on port 8000:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome.

### Key notes

- There is **no `package.json`**, no `node_modules`, no lockfile — do not run `npm install` or similar.
- There is **no build step** — HTML files reference `css/main-combined.css` and `js/script.js` directly.
- There is **no test framework** and no linting configuration.
- The only external dependency is `transfer-elements@1.0.7` loaded from the jsdelivr CDN (used for responsive header element repositioning).
- All 5 pages (`index.html`, `about.html`, `catalog.html`, `product.html`, `cart.html`) can be accessed directly from the browser.
