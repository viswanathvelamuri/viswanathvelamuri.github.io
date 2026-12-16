# Viswanath Velamuri: personal website

A single-page academic site (plain HTML/CSS, no build step) for GitHub Pages.

## Put it online (about 5 minutes)

1. Sign in to GitHub and create a new **public** repository named exactly
   `<your-username>.github.io` (for example `vvelamuri.github.io`).
2. On the new repo page, click **uploading an existing file**, then drag in
   `index.html`, `README.md` and `.nojekyll` from this folder. Click **Commit changes**.
   (`.nojekyll` is hidden on some systems; the site works without it.)
3. Go to **Settings → Pages**. Under *Build and deployment*, choose
   **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two, the site is live at `https://<your-username>.github.io`.

## Editing

Everything is in `index.html`. Each section is marked with an `id`
(`research`, `projects`, `publications`, `experience`, `skills`, `contact`).
To add a paper, copy one `<li>` inside the `pubs` list and edit the text.
Edit directly on GitHub (pencil icon) and the site updates within a minute.

## Optional

- Add your CV as `cv.pdf` in the repo and link it with `<a href="cv.pdf">CV</a>`.
- Add a photo as `photo.jpg` and place `<img src="photo.jpg" alt="Viswanath Velamuri">` in the hero.
- Custom domain: Settings → Pages → Custom domain.
