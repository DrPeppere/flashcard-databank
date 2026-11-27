# flashcard-databank

Deck library for the flashcards app (github.com/DrPeppere/flashcards-app). The app reads these files straight
from GitHub: `https://raw.githubusercontent.com/DrPeppere/flashcard-databank/main/public/...`
so anything pushed to `main` is live in the app's Library at once. No build step is needed for decks.

## Layout
- `public/catalog.json` - list of library decks: `name`, `subject`, `doc` (short label), `file` (path under
  `public/`), `folder` (library folder, e.g. "Exam 1", "Lab Practical").
- `public/archive.json` - archived decks (same fields plus `archived` date). The app does not read it, so these
  are hidden from the Library; their deck files stay in `public/decks/`. To bring one back, move its entry
  back into `catalog.json` (drop `archived`).
- `public/decks/*.json` - one deck per file: an array of cards
  `{ "sec": "section label", "q": "front", "a": "back", "img": "optional image path" }`.
  - `a` may contain `\n` line breaks (the app shows them).
  - `img` (optional) is a path under `public/` (e.g. `images/eukaryotic-microbes/p03.jpg`) or a full URL.
    The app shows it on the front of the card and smaller on the back.
- `public/images/<deck>/` - card images (JPEG, ~1000-1400 px wide, keep each under ~150 KB).
- `src/` - a small Vite/React viewer (not used by the app).

## Adding a deck
1. Put the deck JSON in `public/decks/` and any images in `public/images/<deck>/`.
2. Add an entry to `public/catalog.json`.
3. Check the JSON parses, commit, push to `main`. Install it from the app's Library.

## Rules
- Pushing to GitHub is expected here (the app only sees what is on `main`).
- Don't rename or move existing deck files: the paths are in the catalog and installed decks.
