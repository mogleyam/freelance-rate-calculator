# Freelance Rate Calculator — GitHub Pages deploy

Static site published from this folder via GitHub Pages (branch `main`, root `/`).
Live URL: https://mogleyam.github.io/freelance-rate-calculator/

Files: `index.html`, `privacy.html`, `favicon.svg`, `robots.txt`, `sitemap.xml`, `.nojekyll`.

Notes:
- GitHub Pages serves static files and ignores Cloudflare Pages' `_headers` file, so it was
  not included here. Security headers (including the Content-Security-Policy) are therefore
  not applied by GitHub Pages; the site itself makes no third-party requests.
- When Google AdSense code is added later, the CSP note from the Cloudflare `_headers` file no
  longer applies because that file is not served here.
