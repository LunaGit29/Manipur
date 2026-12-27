# Manipur — Wikipedia clone (static)

A static HTML/CSS recreation of the Wikipedia article
[Manipur](https://en.wikipedia.org/wiki/Manipur) (Vector 2022 layout), built for GitHub Pages.

## Attribution / licence

- **Text:** adapted from Wikipedia, “Manipur”, retrieved 27 December 2026, licensed
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Reuse rule:** any copy or adaptation you publish must credit the source, link to the
  licence, and stay under CC BY-SA 4.0.
- **Wikipedia / Wikimedia marks:** the Wikipedia logo and wordmark are trademarks of the
  Wikimedia Foundation. This clone does not use the logo image and states prominently that
  it is not affiliated with or endorsed by the Foundation.
- **Images:** none are bundled. If you add images, download them from
  [Wikimedia Commons](https://commons.wikimedia.org/) and record for each one:
  file name, author, licence (e.g. CC BY-SA 4.0 / public domain), and the Commons file page URL.
  Put those credits in the caption and in an `images/CREDITS.md`.

## Files

- `index.html` — the whole page (CSS embedded, no build step)
- `images/` — optional, for downloaded images

## Publish with GitHub Pages

1. Create a repo, e.g. `manipur-clone`.
2. Upload `index.html` (and `README.md`).
3. Repo → **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main`, folder `/ (root)` → Save.
4. After ~1 minute the site is at `https://<username>.github.io/<repo>/`.
5. For a root site, name the repo `<username>.github.io`.

## Known gaps

- The article's full body is roughly 10× this length; this copy covers the lead, infobox,
  history, Imphal, demographics tables, transportation and see-also. Remaining sections
  (arts and culture, economy, government, districts list, references) are stubs.
- Wikipedia's real page pulls images from Commons; paste image tags from the source article
  into the `.thumb-placeholder` blocks when you have the files.
