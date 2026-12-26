# Tom Armstrong — personal website

A dependency-free static site for Tom Armstrong, ecologist and environmental technologist, served by GitHub Pages from `main`.

## Structure

- `index.html`, `about.html`, `projects.html`, `cv.html`, `contact.html`, `404.html` — main pages
- `projects/` — project case studies
- `content/notes/` — Markdown source for the workbench notes; `notes/` is generated from it (see `content/README.md`)
- `tools/build_notes.py` — builds the notes pages, feeds, homepage timeline and sitemap entries
- `writing.html`, `writing/` — an earlier writing section, `noindex` and not linked from the navigation
- `assets/css/style.css` — the whole design system; colour tokens at the top come from the brand kit
- `assets/js/main.js` — navigation, filters, lightbox and the dashboard showcase tabs
- `assets/brand/` — logo marks, favicons and the social preview image used by the site
- `assets/fonts/` — Inter v4.1 web fonts, self-hosted, with their licence
- `assets/project_pics/` — project images as WebP at 1600, 800 and 400 px wide
- `assets/partners/` — partner logos (OekoFor, UNE, REWI)
- `favicon.ico`, `site.webmanifest` — kept at the root, where browsers look for them
- `TA_Sensor_Complete_Brand_Kit/` — the source brand kit (logos, favicons, style guide). Copy files from here into `assets/brand/` rather than linking to the kit directly.

## Local preview

```bash
python3 serve.py
```

Then open `http://localhost:8000/`. `serve.py` is a plain static file server.

## Changing the site

- **Workbench notes:** add or edit a file in `content/notes/`, then run `python3 tools/build_notes.py`. Pushing to `main` also triggers `.github/workflows/build-notes.yml`, which rebuilds and commits the generated files.
- **Images:** add a 1600 px WebP and smaller `-800` and `-400` versions next to it, and reference them with `srcset`. Keep large originals out of the repo; everything here is published.
- **Brand colours:** change the `--ta-*` tokens at the top of `assets/css/style.css`.

## Project status badges

Every project uses one of these badges, with the same wording on the homepage, `projects.html` and its own page. The badge says how far along the project is, not what kind of work it is.

| Badge | Class | Use it when |
|---|---|---|
| In planning | `status-chip--prototype` | Nothing is built yet |
| In design | `status-chip--prototype` | Schematics, layout or software design are under way |
| In testing | `status-chip--prototype` | Something is built and being tested on the bench |
| Field trials | `status-chip--prototype` | It is running outdoors on a trial basis |
| Live | `status-chip--active` | People are using it for real, even if development continues |

## Validation

```bash
npx --yes html-validate "*.html" "projects/*.html" "writing/*.html" "notes/*.html"
npx --yes csstree-validator assets/css/style.css
node --check assets/js/main.js
git diff --check
```

The notes build is the only generated part. There is no other compile, type-check or bundling step: GitHub Pages serves the checked-in files directly.
