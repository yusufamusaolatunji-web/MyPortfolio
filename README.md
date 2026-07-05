# Amusa Yusuf Olatunji — Portfolio

A single-page portfolio site: finance/tax background on one side, graphic design work on the other.

## Files
- `index.html` — all page content
- `styles.css` — all styling
- `script.js` — mobile nav toggle
- `images/` — the three Kathra AI design assets
- `assets/` — downloadable résumé (.docx)

No build step, no dependencies. It's plain HTML/CSS/JS.

## Host it on GitHub Pages (free)

1. Create a new GitHub repository (e.g. `portfolio` or `amusa-portfolio`).
2. Upload all files in this folder to the repo, keeping the folder structure
   (`images/` and `assets/` must stay as folders, not flattened).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Pick the **main** branch and the **/ (root)** folder, then **Save**.
6. Wait 1–2 minutes. GitHub will give you a live URL like:
   `https://<username>.github.io/<repo-name>/`

## Updating content later
- Contact info, bio text, and experience are all plain text inside `index.html` — search for the relevant section by its `<!-- COMMENT -->` label.
- To swap or add a design piece, drop a new image into `images/` and add a matching `<figure class="work-card">` block in the Work section of `index.html`.
- To update the résumé download, replace the file in `assets/` and keep the same filename (or update the `href` in `index.html` and the footer to match a new filename).
