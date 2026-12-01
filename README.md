# Voice Class Quiz

A static practice-quiz site for two Voice Class study guides.

- **Guide 1 · Chapters 1–8** has 100 easy and 200 hard questions drawn from the first study guide and *Vocal Technique* (Davids & LaTour, 2nd ed.).
- **Guide 2 · Weeks 6–9** has 50 knowledge checks and 50 rehearsal scenarios across eight topics. After each answer, the site shows English and Chinese explanations and the corresponding question numbers in the class guide. Open the site with `?guide=2` to start with this bank selected.
- Choose a difficulty (Easy, Hard, or Mixed) and a length (25, 50, 100, or all); questions are drawn at random, option order is reshuffled, and correct answers are spread evenly across A–D.
- Instant feedback with an explanation, per-unit breakdown, and a review of missed questions. Best scores are stored in `localStorage` for each guide, difficulty, and quiz length.

## Local preview

Questions are loaded with `fetch()`, so serve the folder (opening `index.html` directly won't work): run `python3 -m http.server` and visit http://localhost:8000.

## Editing questions

Guide 1 uses `data/unit1.json` through `data/unit8.json` and the unit titles in `app.js`. Guide 2 uses `data/guide2.json`, grouped by topic. Its `guideItems` numbers refer to the original class guide. Both banks use the same question, answer, distractor, explanation, and difficulty fields.

## Deploying on GitHub Pages

Pushing to `main` runs `.github/workflows/deploy.yml`, which publishes `index.html`, `style.css`, `app.js` and `data/` to the `gh-pages` branch.

One-time setup: **Settings → Pages → Build and deployment → Deploy from a branch → `gh-pages` / `(root)`** (the branch appears after the first workflow run).
