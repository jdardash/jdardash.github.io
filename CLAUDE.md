# jdardash.github.io

Josh Dardashti's personal portfolio, a GitHub Pages user site at https://jdardash.github.io/. It is one hand-written `index.html` with inline CSS and no JavaScript beyond an inline JSON-LD block. There is no framework, package manifest, build step, test suite, linter or CI workflow, so none of those commands exist.

## Commands

- Preview: `python -m http.server 8000` from the repo root, then open http://localhost:8000/
- Test, lint, build: none
- Deploy: push to `main` (see below)

## Layout

- `index.html`: the whole page. Sections by id: `projects`, `skills`, `education`, `contact`. Styles are one `<style>` block using CSS custom properties on `:root`, with a `prefers-color-scheme: dark` override and a `prefers-reduced-motion` guard.
- `Josh_Dardashti_Resume.pdf`: the public resume, linked from the nav, hero and footer.
- `og.png`: the share image, 1200 by 630, matching the `og:image:width` and `og:image:height` tags.
- `favicon.svg`, `robots.txt`, `sitemap.xml`: static SEO files. `robots.txt` points at the sitemap.

## Conventions

- The footer states "no analytics, no external requests", and the head uses a system font stack instead of Google Fonts on purpose. Do not add third-party fonts, scripts, images or trackers; that would make the claim false.
- Colors and contrast were tuned to 4.5:1 in both light and dark themes. Check both when changing a color token.
- The page has a skip link and `focus-visible` outlines; keep them when editing nav or buttons.

## Gotchas

- Dates are hand-kept in two places and must move together: `dateModified` in the JSON-LD block (`index.html`, line 26) and `<lastmod>` in `sitemap.xml`. Both currently read 2026-08-07.
- The resume PDF is a sanitized build: header carries email, LinkedIn, GitHub and the site URL only, no phone number or street address (commit 681a02b). Do not swap in the full resume.
- Figures on the project cards ("over 200 automated tests", "7.6 GB Parquet lake", the Plan Lab and Crossbook descriptions) describe other repos and are typed by hand, so they drift when those repos change.
- Deploy: GitHub Pages, legacy build from `main` at the repo root. A push to `main` publishes; there is no preview environment.
- `jdardash/languages` and `jdardash/sqlserver-plan-lab` also publish under this domain, at `/languages/` and `/sqlserver-plan-lab/`, from their own repos. Do not create folders with those names here.
