# Rachel Wong — Academic Website

This is a plain HTML/CSS site with no build step. It is hosted free on GitHub Pages.

| File | Page |
|---|---|
| `index.html` | Home: bio, contact, appointments, education, honors |
| `research.html` | Research themes and selected publications |
| `publications.html` | Publication list |
| `teaching.html` | Teaching and mentorship |
| `css/style.css` | All styling. The accent colour is `--accent` at the top. |
| `images/` | Profile photo |
| `files/` | Optional: put `CV.pdf` here |

## Before going live: fill in the placeholders
Search the files for `TODO`:
1. **Photo:** add `images/profile.jpg`, ideally about 440×520 px in portrait orientation. Then change `src="images/profile.svg"` to `src="images/profile.jpg"` in `index.html`.
2. **Contact:** in `index.html`, replace `[email]`, `[office / room]` and `[phone]`.
3. **Profile links:** in `index.html` and `publications.html`, uncomment the Google Scholar, PubMed, LinkedIn and CV links and fill them in.

## Deploy to GitHub Pages (one time, about 10 minutes)
1. Sign in to https://github.com, or create a free account. The username becomes the web address, e.g. `rachelwongmd` gives `https://rachelwongmd.github.io`.
2. Click **+ → New repository**.
   - Name it **exactly** `<username>.github.io`.
   - Make it **Public**.
   - Click **Create repository**.
3. On the new repo page, click **uploading an existing file**. Drag in **everything inside this folder**, including the `css`, `images` and `files` folders and the `.nojekyll` file, then click **Commit changes**.
   - Tip: on a Mac, press Cmd+Shift+. in Finder to show `.nojekyll`.
4. Go to **Settings → Pages**. Under "Build and deployment", set:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ (root)**

   Then click **Save**.
5. After about 1 minute, the site is live at `https://<username>.github.io`.

Optional: link the new site from her Stony Brook faculty profile and ORCID record.

## Updating later
- **To add a publication:** in `publications.html`, copy an existing `<li>…</li>` block, paste it at the top of the right section, and edit it.
- **To edit in the browser:** on GitHub, open the file, click the ✏️ pencil icon, make the change and commit. The site updates in about a minute.

## Preview locally
```bash
cd rachel-wong-website
python3 -m http.server 8000
# open http://localhost:8000
```
