# Website plan

Goal: use this site to build my professional profile as a Machine Learning Research Engineer.

_Last updated: 2026-12-14_

**Legend:** ✅ done · 🟡 in progress · ⬜ not started
(Within a phase, `[x]` = done, `[ ]` = to do.)

| Phase | Topic | Status |
|---|---|---|
| 0 | Decisions | ✅ Done |
| 1 | Quick fixes | ✅ Done |
| 2 | Homepage redesign | 🟡 In progress |
| 3 | Projects as case studies | 🟡 In progress (structure done, content to write) |
| 4 | Technical notes / blog | ⬜ Not started |
| 5 | Extras | ⬜ Not started |

Suggested order: 0 → 1 → 3 → 2 → 4 → 5. The homepage (2) is better once real projects (3) exist.

---

## Phase 0: Decisions ✅

- [x] **Language strategy: English first.**
  - Homepage, About and CV exist in English, Korean and French.
  - Projects (and later, posts) are written **in English only**. Korean and French visitors see the same English pages.
  - Life Path is English only.
- [x] **Positioning.** I tried a separate one-liner and then removed it. The positioning now lives in the first sentence of the homepage presentation:
  > I work where information theory, statistics and machine learning meet.
- [x] **About vs CV.** About tells the story; the CV (PDF) holds the facts. Existing content is replaced, never just deleted.

## Phase 1: Quick fixes ✅

- [x] Header lines under my name: "Machine Learning Research Engineer" / "Ph.D. in Signal Processing" (the old typo "Devloper" is gone)
- [x] Real site `description` and `keywords` for search engines and link previews (all three languages)
- [x] Korean and French menus no longer lead to 404 pages (kr/fr About and CV pages added; Projects falls back to English)
- [x] Projects entry added to the French menu
- [x] About page: template Experience/Education replaced by "My path", "What I work on" and "Research" (all three languages)
- [x] Life Path page turned into a timeline (2013 → today)
- [x] CV page: "Download PDF" button above the embedded PDF (helps on phones)
- [x] _Extra:_ `public/` and `resources/` no longer tracked in git (`.gitignore`)
- [x] _Extra:_ GitHub Actions deploy fixed: installs Dart Sass and pins Hugo to the local version

## Phase 2: Homepage redesign 🟡

- [x] Short presentation under the header, stacked and in a wider column (~720px)
- [x] Selected projects shown on the homepage (`selected = true`), same English projects in every language
- [ ] Turn the selected projects into a proper card grid with a one-line description
- [ ] Fix the homepage card title size (currently ~12px)
- [ ] "Latest posts" list (needs Phase 4)
- [ ] Optional "Now: currently working on…" line
- [ ] Short call to action (e.g. "Open to research collaborations, reach out")
- [ ] Move the remaining inline styles (`home.html`, `projects/list.html`) into `assets/scss/custom.scss`
- [ ] Choose an accent colour and font so the site stops looking like the stock theme

## Phase 3: Projects as case studies 🟡

Structure (done):

- [x] Project template: `hugo new content projects/<name>.md` gives Problem → Approach → Results → What I learned, plus commented front matter
- [x] Project page layout: description, period/role, tags, link buttons (Code / Paper / Slides / Demo, hidden when empty), cover image, optional LaTeX (`math = true`), "← All projects" link
- [x] Projects page: bigger card text (title ~18px, description ~15px)

Content (my part):

| Project | File | Status | To do |
|---|---|---|---|
| ML Surrogate Models for Injection Molding | `content/projects/graph-ml.md` | Live, on homepage | Period, predicted outputs, model family, data size, a figure, **Results**, **What I learned** |
| Information Theory for Financial Data (Ph.D.) | `content/projects/phd-information-theory.md` | Draft | Link to the ITW 2022 paper, a figure, key findings, **Results**, **What I learned** |
| Insurance Claims Prediction & Decision Support (AXA) | `content/projects/insurance-claims-prediction.md` | Draft | Models and tools used, who used the tool, a cover image, **Results**, **What I learned** |

- [ ] Fill in the TODOs above (search for `TODO` in each file)
- [ ] Publish the drafts (`draft = false`) once they're complete

## Phase 4: Technical notes / blog ⬜

- [ ] `posts/` section with a "Notes" menu entry (labels in all three languages)
- [ ] Math: enable KaTeX site-wide and Hugo's goldmark **passthrough** extension, so LaTeX like `$x_i^2$` isn't broken by Markdown
- [ ] Post template (tags, series)
- [ ] First post, e.g. "Intuition behind mutual information" or the Information Bottleneck
- [ ] Then aim for about one good post a month

## Phase 5: Extras ⬜

- [ ] Publications & talks page (the two 2022 papers are currently listed on About)
- [ ] "Now" page
- [ ] Open Graph image and meta tags for nice LinkedIn/link previews
- [ ] Privacy-friendly analytics (GoatCounter is free and supported by the theme)

---

## Open items

- [ ] Fix typos in `static/resume.pdf`: "EUDCATION", "Dimesionality"
- [ ] Use one email address everywhere: the site shows `pang.sh@hotmail.com`, the CV shows `pang.sungh@gmail.com`
- [ ] Review the Korean and French texts (homepage, About, CV pages)
- [ ] Optional: the site's Korean language key is `kr` but the theme's Korean strings are under `ko`, so built-in theme text (e.g. reading time on posts) shows in English on Korean pages
- [ ] Later: the theme prints Sass deprecation warnings at build time. They're harmless for now; watch for a theme update.

## Quick reference

| Task | Command / place |
|---|---|
| Preview the site | `hugo server` |
| Preview including drafts | `hugo server -D` |
| New project | `hugo new content projects/<name>.md` |
| Site settings, menus, header lines | `hugo.toml` |
| Custom styles | `assets/scss/custom.scss` (note: in this theme **1rem = 10px**) |
| Homepage layout | `layouts/_partials/home.html` |
| Projects list / project page | `layouts/projects/list.html`, `layouts/projects/single.html` |
| Deploy | Push to `main`; GitHub Actions builds and publishes |
