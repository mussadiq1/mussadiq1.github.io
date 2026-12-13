# Faculty homepage: Dr. Mussadiq Abdul Rahim

A static, single-page academic homepage with no build step. It is ready for GitHub Pages.

## Files

```
index.html                      the whole site (HTML, CSS and JS in one file)
assets/img/profile.jpg          ← ADD YOUR PHOTO HERE
assets/img/favicon.svg          tab icon
assets/fonts/                   self-hosted web fonts (SIL Open Font License)
.nojekyll                       tells GitHub Pages to serve files as-is
```

## 1. Add the photo

Save a portrait as **`assets/img/profile.jpg`**.
- Use a 4:5 ratio (portrait). About 900 × 1125 px works well.
- Keep it under about 300 KB.
- The crop favours the upper part of the image (faces).

Until the file exists, the page shows a "MAR" monogram in the same frame. Nothing breaks.

## 2. Deploy on GitHub Pages

**Option A: personal site at `https://<username>.github.io`**
1. Create a public repository named exactly `<username>.github.io`.
2. Upload every file and folder in this package to the repository root, including `.nojekyll`.
3. In the repository, open **Settings → Pages**. Under **Source**, choose *Deploy from a branch*, then `main` and `/ (root)`. Save.
4. The site goes live at `https://<username>.github.io` within a minute or two.

**Option B: project site at `https://<username>.github.io/<repo>`**
Follow the same steps with any repository name. All paths are relative, so the site works there too.

From the command line:
```bash
git init && git add . && git commit -m "Faculty homepage"
git branch -M main
git remote add origin https://github.com/<username>/<username>.github.io.git
git push -u origin main
```

**Custom domain (optional):** add a `CNAME` file that holds your domain, such as `mussadiq.example.com`. Then set the domain under Settings → Pages.

## 3. Common edits (all in `index.html`)

| To change… | Search for |
|---|---|
| LinkedIn button | `linkedin.com/in` |
| Headline stats | `class="bento"` |
| Add a publication | copy any `<li class="pub" …>` block. Use `data-type="journal"` or `"conference"`, and add `data-first="1"` if first or sole author |
| Add a student project | copy any `<article class="card hover proj">` block inside `panel-ms`, `panel-fydp` or `panel-icat`, then update the count in the matching tab button |
| Mark a thesis as completed | remove `<span class="pill live">In progress</span>` |
| Prospective-students note | `Prospective students` |
| Footer "last updated" date | `Last updated` |

## Features
- Light and dark themes that follow the system setting, with a toggle that remembers the choice
- Sticky navigation with active-section highlighting and a reading-progress bar
- Publications you can filter (journal, conference, first author) and search live
- Tabbed supervision showcase (MS theses, FYDP, ICAT) with gold-medal highlights
- Responsive from phones to wide screens; print-friendly; respects reduced-motion settings
- SEO and sharing metadata (Open Graph and schema.org `Person`)
