# YC Photography — Arangetram & classical dance

The arangetram and classical dance website of YC Photography, served by
GitHub Pages at <https://ychinthaluri53651.github.io/arangetram/>.
The main site, for weddings, celebrations and portraits, is a separate
repository: <https://ychinthaluri53651.github.io/ycphotography/>.

- **Static, no build step.** Pages: `index.html`, `thanks.html`,
  `privacy.html`, `404.html`. One stylesheet (`assets/css/site.css`), one
  script (`assets/js/site.js`) and self-hosted fonts. No cookies, tracking
  or third-party requests; the enquiry form posts to FormSubmit.
- **Photos** are the watermarked renditions from the main site:
  `assets/img/small` (600 px long edge), `thumb` (900 px) and `full`
  (1600 px). To add one, copy its three files from the main site's
  `assets/img/` folders and add a link for it to the gallery in
  `index.html`. Never upscale.
- **After changing CSS or JS**, run `python3 tools/stamp_assets.py` so
  browsers fetch the new files.
- `404.html` uses links that start with `/arangetram/`, because GitHub Pages
  shows it at any missing address. Every other link is relative.
