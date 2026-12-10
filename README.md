# Zheng Wei — Personal Website

A single-page personal website built with pure HTML, CSS, and vanilla JavaScript — no build step, no dependencies, no framework. Just push and it works.

![Desktop preview](docs/preview-desktop.png)

## Live Demo

Once GitHub Pages is enabled, the site will be available at:

```
https://<your-username>.github.io/<repo-name>/
```

## Project Structure

```
.
├── index.html              # The entire website (HTML + CSS + JS inline)
├── photo.png               # Profile photo
├── docs/
│   ├── preview-desktop.png # Desktop screenshot (used in this README)
│   └── preview-mobile.png  # Mobile screenshot
├── .nojekyll               # Tells GitHub Pages not to run Jekyll
├── .gitignore
└── README.md
```

## Features

- **Zero dependencies** — no npm install, no build pipeline, no CDN lock-in
- **Fully responsive** — desktop, tablet, and mobile layouts with a hamburger menu
- **Sticky navigation** with smooth anchor scrolling
- **Scroll-triggered animations** — cards fade in, skill bars fill, metric counters count up
- **Accessibility-aware** — respects `prefers-reduced-motion`, semantic landmarks, ARIA attributes on the nav toggle
- **Fast** — single HTML file under 30 KB plus one image

## Sections

| Section     | Content                                                             |
| ----------- | ------------------------------------------------------------------- |
| Hero        | Name, role, contact links, profile photo                            |
| At a Glance | Key metrics (growth, views, followers, internships)                 |
| Education   | HKU MSc Marketing, RUC B.Econ + honours                             |
| Experience  | Glodon, Siemens, Adfaith internships                                |
| Projects    | ESG greenwashing research, farmer income study, campus group-buying |
| Leadership  | Sunshine Admission Studio, RUC                                      |
| Skills      | Proficiency bars + toolkit chips                                    |

## Deploy to GitHub Pages

### Option 1 — Web UI (simplest)

1. Create a new repository on GitHub (e.g. `zheng-wei-site`).
2. Upload all files from this folder — `index.html` must be at the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
5. Choose branch `main` and folder `/ (root)`, then click **Save**.
6. Wait 1–2 minutes; the site goes live at `https://<username>.github.io/<repo-name>/`.

### Option 2 — Command line

```bash
cd github-export
git init
git add .
git commit -m "Initial commit: personal website"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then enable Pages in **Settings → Pages** as described above.

### Option 3 — User site (root domain)

If you want the site at `https://<username>.github.io/` directly, name the repository exactly `<username>.github.io` and push the same files to `main`.

## Local Preview

Open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Customization

Everything lives in `index.html`. The color palette is defined once at the top in `:root`:

```css
:root {
  --bg: #f3f4f6;          /* page background */
  --card: #ffffff;        /* card surfaces */
  --ink: #111827;         /* primary text */
  --muted: #6b7280;       /* secondary text */
  --accent: #0f172a;      /* dark hero + footer */
  --accent-2: #2563eb;    /* links, dates, skill bars */
  --border: #e5e7eb;
}
```

To swap the photo, replace `photo.png` with another square image (keep the same filename, or update the `<img src>`).

## Browser Support

Modern evergreen browsers (Chrome, Edge, Firefox, Safari). Uses `IntersectionObserver`, CSS Grid, and CSS custom properties — all widely supported. Graceful fallback: content renders fully even if JavaScript is disabled.

---

© Zheng Wei. All rights reserved.
