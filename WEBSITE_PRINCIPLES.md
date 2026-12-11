# Website Architecture Playbook

This document records how this site is built and why, for future (AI-assisted)
maintenance. It follows the build specification at
<https://gking.harvard.edu/mysite/files/ACADEMIC_SITE_PROMPT.md>; read that
first when making structural changes.

## Stack

| Layer | Choice |
|-------|--------|
| Generator | Hugo extended (pinned in CI: see `HUGO_VERSION` in `.github/workflows/deploy.yml`) |
| Theme | Hugo Blox `blox-tailwind` v0.10.0, vendored in `_vendor/` via `hugo mod vendor` |
| CSS | Tailwind v4 (via theme + npm `@tailwindcss/cli`) + `assets/css/custom.css` for all project styles |
| Search | Pagefind (WASM, static), built in CI after Hugo, loaded lazily by the search modal |
| Hosting | GitHub Pages project site, deployed by GitHub Actions on every push to `main` |

Local build: `npm install` once, then
`hugo server` (dev; search falls back to Google) or
`hugo --gc --minify && npx pagefind --site public` (production).

## Design

The visual model is <https://j-hai.github.io/> (al-folio): white background,
near-black text, hairline dividers, generous whitespace, dense single-line
citations. The accent is Stanford cardinal `#8c1515` (also the old site's link
color), used only for links, active tabs, buttons, and the monogram favicon.
All tokens are CSS custom properties at the top of `assets/css/custom.css`.
The site is forced light mode. A custom Hugo Blox color theme lives at
`assets/css/themes/cardinal.css` (`appearance.color: cardinal` in `hugo.yaml`).

## Content model

- Every publication is a directory `content/publication/<slug>/index.md`.
  **The directory name is the permanent URL slug — never rename it.**
- Structured citation fields: `authors`, `et_al` (adds ", et al." — used for the
  four large-team Facebook/Instagram Election Study papers, matching how the
  C.V. cites them), `editor` (renders "(editor)"), `journal`, `volume`,
  `number`, `pages`, `publisher` (books), `doi`, `links`, `tags`.
- `status` is optional and **replaces the year** wherever a citation shows one
  (`citation_row.html`, `publication/single.html`, See Also). Use it for
  forthcoming work: `status: "In press"`. The page still needs a `date` —
  Hugo sorts on it — but that date is then never displayed.
- `tags` carry the research-area name; `data/research_areas.json` maps each of
  the six areas to its featured publication slugs. The homepage accordions
  read that file — a publication not listed there is only reachable through
  search and "See Also".
- There is intentionally **no publications list page and no People page** (the
  owner asked for both to be removed on 2026-07-12). `content/publication/_index.md`
  has `build.render: never`; individual publication pages still render and are
  linked from the homepage accordions.
- Books use `publication_types: ["book"]` and a `featured.jpg` cover in the
  bundle (auto-discovered by templates). Ordering is by `weight` (lowest
  first); newest book gets `weight: 1` and the others shift down.
- The Books grid is two columns. When the book count is **odd**, the first
  (newest) card gets `nm-book-wide` and spans the full width, so the grid never
  ends in a half-empty row. This is computed from `len $books`, so it keeps
  working as books are added — nothing to adjust by hand.
- The site intentionally features only representative works (per the owner's
  information form). The complete list lives in the C.V. PDF.

## Key templates (all in `layouts/`)

| File | Role |
|------|------|
| `landing/home.html` | Hero (photo left / text right, stacked on mobile) + Books + research-area accordions (`<details>`; each has a stable `id="area-<slug>"`, and a small inline script closes any the browser reopened through state restoration — the markup itself is closed, so no-JS visitors are unaffected) with a "Representative Publications" subtitle. Anchors `#books`, `#research-areas` have `scroll-margin-top`. |
| `publication/single.html` | Citation header, cover, link buttons, See Also. Publication-type labels are deliberately not shown. |
| `majorityopinions/single.html` | Data archive for *Majority Opinions*: cover + publisher's summary, citation request (via `citation_row.html`), then files grouped as Survey Data / Questionnaires / Codebook. Waves come from the page's front matter; file sizes from `os.ReadDir` at build time. |
| `_partials/filesize.html` | Bytes to a human string (`KB` under 1 MB, else `MB`). Context: an integer. |
| `_partials/citation_row.html` | Single source of the dense citation line (owner's name bolded; books italic + publisher, articles quoted + journal). |
| `_partials/related_finder.html` | Build-time "See Also": explicit `related_*` overrides win, then scoring (+2 shared title token, +1 shared author last name, +2 shared tag), threshold 4, cap 8, title-dedup. |
| `_partials/components/headers/navbar.html` | Brand = owner's name (links home), nav right, search = icon only, CSS-checkbox hamburger on mobile. |
| `_partials/components/search-modal.html` | Pagefind modal, `Ctrl/Cmd-K`, lazy import via `relURL`, Google `site:` fallback. |
| `_partials/site_footer.html` | Footer; "Created using GaryKing.org/mysite" credit gated by `params.mysite.credit` (currently **false**). |
| `_partials/hooks/head-end/mysite.html` | favicon.ico link + discovery metadata (`meta generator` + homepage JSON-LD Person) gated by `params.mysite.discovery` (currently **false**). |
| `_shortcodes/staticrel.html` | Subpath-safe static URLs in content: `{{</* staticrel "files/cv.pdf" */>}}`. |

## Subpath safety (GitHub Pages project site)

The site lives under `/<repo>/`, so absolute paths starting with `/` break.
Rules: use `relURL` **without** a leading slash in templates; use the
`staticrel` shortcode in Markdown; never lead `links:` URLs with `/`. CI passes
`--baseURL` from `configure-pages`, so the deployed base path is always right
even if the repo is renamed or moved to a user site.

## Things future maintainers must not do

- Don't rename publication directories (URLs are permanent).
- Don't put the same text on the homepage intro and the Bio page.
- Don't show `publication_types` labels on publication pages.
- Don't add process/sourcing commentary to any rendered text — flags go in
  HTML comments.
- Don't hand-maintain related links; they are computed at build time.
- Don't bypass the theme override convention: copy from
  `_vendor/.../layouts/_partials/<path>` to `layouts/_partials/<path>` and edit
  the copy.

## Known flags from the initial build (July 2026)

- The information form described González-Bailón et al. (2023) as a *Nature*
  article; it appeared in *Science* (verified via Crossref and the C.V.). The
  site links the Science DOI; a comment sits in that page's Markdown.
- The old site's bio contained the typo "Rosenbrg", fixed to "Rosenberg" here.
- 2026-07-12 owner revisions: removed the Writings list page and the People
  page, dropped the phone number from Contact, obfuscated the email address,
  replaced the C.V. PDF, and added the "Representative Publications" subtitle
  under Research Areas.

## Later revisions

- 2026-12-11, follow-up: a visitor reported the first accordion open on
  arrival although the served HTML had no `open` attribute. Cause: browsers
  restore `<details>` state by position, so the newly inserted first area
  inherited what the previous first area (Business and Society, which
  carried `open` until 2026-08-26) had saved. Fixed two ways — stable
  per-area `id`s so restoration keys on identity, and an inline script that
  closes any area that comes back open. **Don't reintroduce `open` here.**

- 2026-12-11: Replaced the C.V. PDF. Added a **Recent Publications** area, first
  in `data/research_areas.json`, holding four 2025/forthcoming articles. Added
  the optional `status` field described above so "In press" shows where a year
  normally would.
  One flag: the C.V. entry for Iyengar et al., "Affective Polarization: Recent
  Developments and Future Directions" (*Annual Review of Political Science*),
  carries "22: 129-146" — the volume and pages of the authors' **2019** review
  in the same journal, which is already on this site as
  `content/publication/affective-polarization/`. Annual Reviews lists the new
  one as forthcoming in Vol. 30 (review-in-advance posted 2 December 2026), so
  it is published here with no volume or pages. Worth fixing in the C.V.

- 2026-08-26: Research Areas accordions now all start **closed** (the first one
  previously carried `open`). Added the third book, *Majority Opinions*
  (Jessee, Malhotra, and Sen; Cambridge University Press, 2026), and introduced
  the odd-count full-width Books card described above. Author lists now use an
  Oxford comma for 3+ authors in `landing/home.html` and
  `publication/single.html`, matching `citation_row.html`.
  Two things to check if they ever matter: (a) the cover was fetched from
  Amazon's image CDN because `assets.cambridge.org` was unreachable — it is the
  same Cambridge cover art, credited to the publisher; (b) `publisher:` says
  "New York: Cambridge University Press" to match the other Cambridge book, but
  the place of publication was not verified for this title.
- 2026-08-26, second round: Amazon links added to all three books.
  New data archive at `/majorityopinions/` (files in
  `static/data/majority-opinions/`, ~14.9 MB total). `links:` URLs in
  publication front matter may now be **internal** — anything not starting with
  `http` is passed through `relURL` in both `landing/home.html` and
  `publication/single.html`, so it stays subpath-safe. Archive filenames: the
  `.dta` files keep the authors' original names (they are what the codebook and
  any replication materials refer to); the questionnaires were renamed from
  "`2020 Questionnaire.pdf`" to `2020-questionnaire.pdf` only to get spaces out
  of the URLs.
- The owner described "four survey wave questionnaires", but five were supplied
  (2020&ndash;2024, one per data wave); all five are published.
- *Majority Opinions* is deliberately **not** in any
  `data/research_areas.json` area — its subject (Supreme Court representation
  of public opinion) does not fit the six existing areas, and inventing a
  seventh was left to the owner.
