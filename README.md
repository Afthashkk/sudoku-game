# Sudoku Studio

A polished, responsive Sudoku game built with vanilla HTML, CSS and JavaScript. No framework or build step required.

## Features
- Easy, Medium, Hard and Expert puzzle generation with a uniqueness check
- Daily seeded challenge
- Pencil notes / candidate mode
- Undo and redo
- Smart row, column, box, matching-number and conflict highlighting
- Hints, erase, pause/resume, timer and mistake counter
- Optional automatic mistake highlighting and sound effects
- Light and dark themes
- Local game resume, statistics, history, streaks and achievements
- Installable PWA with service-worker offline caching
- Keyboard support: 1–9 to enter, Backspace/Delete to erase, arrows to move, N for notes, Ctrl/Cmd+Z to undo, Ctrl/Cmd+Y to redo

## Run locally
Open `index.html` in a modern browser. For PWA/offline testing, serve the folder from localhost (for example, `python -m http.server 8000`).

## Publish with GitHub Pages
Repository Settings → Pages → Deploy from a branch → `main` → `/(root)`.

## Privacy
Game state and statistics are stored in the browser's localStorage. There is no account, server-side leaderboard, analytics or cross-device synchronization.
