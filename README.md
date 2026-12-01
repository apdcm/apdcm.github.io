# APDCM website

Static copy of the APDCM workshop site (formerly the DokuWiki at https://apdcm.iss-j.org/),
served by GitHub Pages.

- `index.html` forwards to the current workshop page (`apdcm2027.html`). When a new
  year's page is added, change the target in `index.html`.
- `404.html` forwards old DokuWiki URLs (`/doku.php?id=X`, `/lib/exe/fetch.php?media=X`)
  to `X.html` / `media/X`.
- `media/` holds images, PDFs and slides; `assets/` holds the DokuWiki stylesheet and icons.
