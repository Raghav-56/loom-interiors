# AGENTS.md

Loom Interiors is a static React and Vite demo site, cleaned up from a friend's industrial-training project. The README covers the features, the structure and the demo's limits.

## Deploys on push to main

`.github/workflows/pages.yml` ("Check and deploy") runs the tests on every push to `main` and on manual dispatch, then publishes `dist/` to the public GitHub Pages site <https://raghav-56.github.io/loom-interiors/>. Merging a PR is a deploy, and so is running that workflow by hand. The workflow does not run on pull requests, so check a PR locally before you merge it.

## Test

Node 22.12 or newer.

```sh
npm ci
npm test          # builds, serves the build on port 4173, runs 10 Playwright tests (about 25 s)
npm run build     # production build into dist/ (base './', so it works under the Pages subpath)
npm audit
```

`npm test` uses Playwright's bundled Chromium. If it is missing, run `npx playwright install chromium` first.

Outside CI, `playwright.config.js` reuses a server that already answers at `http://localhost:4173`. Playwright follows redirects and counts a final 2xx, 3xx or 400–403 response as answering. After a 404 it also tries `/index.html`. If another project serves there, the tests run against it instead of this checkout. Check with `ss -ltn 'sport = :4173'` first. `CI=1 npm test` refuses to reuse: Playwright stops with an error if that URL answers, and otherwise starts a fresh server.

For manual work, `npm run dev` starts Vite. The camera needs localhost or HTTPS, so do not open `index.html` directly.

## Layout

- `src/pages/Home.jsx` composes the page from `src/components/`. Sample data and image paths live in `src/data/projects.js`.
- `css/style.css` holds all the styles. `src/index.css` only imports it.
- `assets/images/`: the supplied photographs, resized. Their creators and licence are unknown (see the README's attribution section).
- `tests/site.spec.js`: browser checks at 1440, 1000, 640 and 400 px widths.
- `docs/`: presentation guide, report alignment, research and verification notes, and the README screenshots.

## Rules

- The repo is public. Do not add the original archive (`*.rar`), the PDF report, chat screenshots or migration backups. The README says why.
- Content is sample content, not business claims. The chat is rule-based, and the form never sends data anywhere. Keep it that way unless the user asks.
- When you change visible behaviour, update `tests/site.spec.js`, and refresh `docs/screenshots/` if the README image no longer matches.
