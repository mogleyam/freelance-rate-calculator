# Freelance Rate Calculator — GitHub Pages deploy

Static site published from this folder via GitHub Pages (branch `main`, root `/`).
Live URL: https://mogleyam.github.io/freelance-rate-calculator/

Tools (all static, offline-first, no third-party requests):
- `/` — Freelance Margin and Tax Calculator (`index.html`)
- `/invoice-calculator/` — Freelance Hourly Rate & Invoice Calculator (`invoice-calculator/index.html`)
- `/fx-lot-tracker/` — FX Lot Tracker (`fx-lot-tracker/index.html`)
- `/compound-interest/` — Compound Interest & Savings Goal Calculator (`compound-interest/index.html`)

Supporting files: `privacy.html`, `favicon.svg`, `robots.txt`, `sitemap.xml`, `.nojekyll`.

Notes:
- GitHub Pages serves static files and ignores Cloudflare Pages' `_headers` file, so it was
  not included here. Security headers (including the Content-Security-Policy) are therefore
  not applied by GitHub Pages; the site itself makes no third-party requests.
- When Google AdSense code is added later, the CSP note from the Cloudflare `_headers` file no
  longer applies because that file is not served here.
- Verification scripts and screenshots (`local_verify*.py`, `live_verify*.py`, `*.png`, `*.json`,
  `*-output.txt`) live in the staging folder only and are not pushed to the repo.
