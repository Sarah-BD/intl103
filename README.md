# INTL-I103 Global Business — Fall 2026 course site

A Quarto website for the Fall 2026 M/W meeting pattern, built around **in-class group case write-ups** rather than individual take-home journals. Public pages (syllabus, schedule, lecture slides) are meant to be pushed to GitHub Pages; case write-up prompts and instructor materials are kept local-only (see **What's not published** below).

## What's here

| Path | Purpose |
|---|---|
| `_quarto.yml` | Site config — navbar, theme, and the explicit render list. **Anything not listed here doesn't get built**, even if the file exists in the project. |
| `theme.scss` / `styles.css` | IU crimson/cream theme + layout polish |
| `index.qmd` | Home page |
| `syllabus.qmd` | Full syllabus |
| `schedule.qmd` | Week-by-week M/W schedule, readings, case days |
| `assignments.qmd` | Case write-ups, midterm, final, community participation |
| `resources.qmd` | Course pack, student support, study help |
| `content/dayNN.qmd` | One page per class meeting (Day 1–29) — readings, embedded slides, and (for case days) a public **Overview** paragraph. No discussion questions live here; see below. |
| `slides/dayNN-*.qmd` | RevealJS lecture decks for Monday meetings |
| `case-overviews/` | Student-facing background PDFs for a subset of cases, built from `case-overviews/build.py` + `_template.py`. Linked from the relevant `content/dayNN.qmd` page. **Currently untracked in git — see "Before you publish."** |
| `syllabus-canvas.html` | Canvas-ready export of the syllabus. **Currently untracked in git — see "Before you publish."** |

### What's not published

These are excluded from both the Quarto build (via `_quarto.yml`'s render list) and the public repo (via `.gitignore`), so student "prep" tools can't scrape them:

| Path | Purpose |
|---|---|
| `cases/dayNN-*.qmd` | The actual in-class discussion questions/prompts, handed out or projected in class only |
| `cases/readings/` | Source PDFs for readings, staged locally |
| `teaching-notes/` | Instructor-only material, one folder per class day (`dayNN-topic/`): answer keys, grading templates, teaching notes, speaker notes, their build sources, and case teaching notes. Course-wide items in `_shared/`. See `teaching-notes/README.md`. |
| `_archive/` | Superseded content — nothing is ever deleted, just moved here. See its layout below. |
| `_archive/planning-notes/` | Fall 2026 planning trackers (`CASE-OVERVIEW-CHECKLIST_Fall2026-final.md`, `CONTENT-UPDATE-FLAGS_Fall2026-final.md`), retired 2026-12-15. Their open items now live in `../LESSONS_Fall2026.md` at the top of the course folder. |

### `_archive/` layout

Every superseded file is preserved with a suffix explaining why (`-ORIGINAL`, `-PRESWAP`, `-STALE-ORIGINAL`), mirroring the live folder structure:

- `_archive/content/`, `_archive/slides/`, `_archive/cases/`, `_archive/teaching-notes/` — retired or replaced versions of the corresponding live files
- `_archive/planning-notes/` — point-in-time planning docs whose recommendations have since been acted on (e.g. the original schedule-revision draft and thematic review that led to the current structure)

## How to render

```bash
cd "Fall 2026 Course Site"
quarto preview      # live local preview
quarto render       # build the static site into _site/
```

**Prerequisite:** the FontAwesome extension must be installed (`_extensions/quarto-ext/fontawesome/` — already present in this folder). If you ever clone the repo fresh, re-run `quarto add quarto-ext/fontawesome`.

The Week 1 slide deck (`slides/week01-intro.qmd`) and all later decks use `slides/custom.scss` and `slides/iu-trident.png` for a consistent trident-watermark title slide, fade transitions, and crimson dividers.

## Before you publish

- **Stage `case-overviews/` and `syllabus-canvas.html`.** Neither is gitignored, but neither has been committed yet either — if you push without them, the case-overview PDF links on Day 5/7/11/15 will 404 on the live site.
- **Check the carry-forward list in `../LESSONS_Fall2026.md`** for open items (verify-before-publish flags, cases needing refreshes, stale citations).
- **Run `quarto render`** and spot-check the output — this environment doesn't have Quarto installed everywhere changes get made, so a full local render is the last real check before pushing.

## Key facts baked in

- **Meets:** M/W 9:35–10:50, GISB 1112 · **Aug 24 – Dec 9, 2026**
- **No class (Fall 2026):** Labor Day (Sep 7); Thanksgiving week (Nov 23 & 25). IU's fall break is a single Friday and doesn't affect this M/W course. *Re-check against the registrar each year.*
- **29 class meetings**, ~50–60 undergraduates
- **Grading:** Case write-ups 40% · Final exam 25% · Midterm 20% · Attendance & participation 10% · Community participation 5%
