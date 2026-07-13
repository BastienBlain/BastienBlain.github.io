# Bastien Blain — academic website

A single-page static website (`index.html`). All styles and scripts are embedded,
so it renders correctly whether you open it locally or host it. The top navigation
scrolls to sections on the same page — no separate files to break.

## Add your profile photo
Save your photo as **`assets/img/profile.jpg`** (square works best).
Until a file is there, the site shows a "BB" placeholder circle automatically.

## Lab members' photos
These load directly from your existing Weebly image URLs, so they appear with no
extra work. If you ever take the Weebly site down, download those images into
`assets/img/` and update the `src` paths in `index.html` (each falls back to
initials if the image can't load).

## Put it on GitHub Pages

### Option A — no command line
1. Sign in at https://github.com → **+** (top right) → **New repository**.
2. Name it **`<your-username>.github.io`**, set **Public**, **Create repository**.
3. Click **uploading an existing file**.
4. Drag in `index.html`, the `assets` folder, and `.nojekyll`. **Commit changes**.
5. Live in ~1 minute at **https://<your-username>.github.io**.

### Option B — git
```bash
git init && git add -A && git commit -m "Website"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
git push -u origin main
```
Then **Settings → Pages** → Branch `main` / root → **Save**.

## Editing later
Everything is in `index.html`. To add a publication, copy one
`<li class="pub">…</li>` block and change the details.
