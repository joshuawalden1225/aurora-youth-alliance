# Aurora — Youth Alliance for the Future World

Aurora （极光 · 오로라 · オーロラ）is a youth alliance community website for the future world,
modelled on the structure of liaoyehack.top (hero + programs + alliance recruitment + FAQ),
in four languages: English, 中文（简体）, 한국어, 日本語.

## Files

- `index.html` — the whole site in one self-contained file (HTML + CSS + JS, no external
  images or fonts, so it works as-is on GitHub Pages). Open it in any browser to preview.
- Language switching is done in JavaScript with a built-in dictionary (`I18N` in the file).
  It detects the visitor's browser language on first visit, remembers the choice, and also
  honours `?lang=zh|ko|ja|en` in the URL.

## Sections

Hero → About (Create / Connect / Change) → Programs (Future Challenge 48h hackathon,
Exchange, Lab workshops) → Join (3 steps + email) → FAQ → footer.

## Before launch — placeholders to replace

- Contact email is `joshuawalden1225@gmail.com` (in the Join button's `mailto:` link).
- Ages 8–18, free membership, and the program descriptions are starting points —
  adjust them to the real plan before announcing.

## Deploy to GitHub Pages (first home)

1. On GitHub, create a **public** repository named `aurora-youth-alliance`
   (the GitHub App cannot create repositories — the owner creates it in the GitHub web UI).
2. Push this folder's contents to the repo's `main` branch (text files go through the
   normal snapshot push; there are no binary files in this project).
3. In the repo: Settings → Pages → Build and deployment → Source: **Deploy from a branch**,
   Branch: `main`, Folder: `/ (root)`. Save.
4. The site goes live at `https://joshuawalden1225.github.io/aurora-youth-alliance/`
   (allow a few minutes for the first build).

## Later — moving to a server

When the project matures, the same single `index.html` can be served from any static host
or server unchanged; only the domain/DNS changes. No rebuild is needed.
