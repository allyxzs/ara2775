# Contributing to ARA 2775 — Tracker · Dogs

Thanks for helping this local-first, trilingual (EN/PT/ES) wildlife agent about dogs, written from a Tracker's point of view.

## Ground rules
- **Local-first, always.** No accounts, analytics, trackers, external fonts, CDNs or network calls. The app is a single self-contained `index.html`; user data lives only in `localStorage` under `ara2775:` keys.
- **i18n parity.** Every user-facing string must exist in English, Portuguese (PT-BR) and Spanish (ES) with the same keys. A fact, quiz question or label added in one language must be added in all three in the same change. Keep the three READMEs (`README.md`, `README.pt-BR.md`, `README.es.md`) in sync too.
- **Facts stay accurate and kind.** Dog facts should be verifiable, non-sensational and safe: never encourage chasing, cornering or handling unknown dogs. Tracker content teaches reading signs (prints, routes, scent marks) from a respectful distance.
- **Accessibility.** Keep semantic HTML, visible focus, sufficient contrast and keyboard-operable controls in all languages.

## Development
1. Open `index.html` directly in a browser — there is no build step and no dependency install.
2. Make your change, keeping the EN/PT/ES dictionaries aligned key-for-key.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   The tests check, among other things, the page structure, the six facts, i18n coverage and the banner asset. CI runs the same command on every push and pull request (`.github/workflows/ci.yml`).
4. Manually verify: switch EN → PT → ES, search facts, favorite one, add a note and a dated observation, reload, and confirm they persist locally.

## Documentation changes
- `docs/guide.md` is the detailed trilingual usage guide; `examples/scenarios.md` holds three worked scenarios with PT/ES summaries. Update all language sections together.
- Record user-visible changes in `CHANGELOG.md`.

## Pull requests
- One focused change per PR, with a clear title (for example `Add PT/ES parity for scent facts`).
- Describe what you tested, including the `node tests/run.mjs` output.
- Do not commit personal observation data, editor files or OS junk — see `.gitignore`.

## Reporting issues
Include the language selected, browser, steps to reproduce and whether local data (favorites/notes/observations) was involved. Never paste private notes you do not want public.
