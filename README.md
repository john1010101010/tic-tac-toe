# Tic Tac Toe — Chalkboard Edition

A lightweight, single-file Tic Tac Toe game styled like a hand-drawn chalkboard — playable in your browser with zero build step or dependencies.

## Screenshots

| 2 Players (Winning Round) | vs AI Mode (`Hard`) |
| --- | --- |
| ![2 Players winning round with diagonal chalk strike-through](assets/preview.png) | ![vs AI mode showing difficulty selector and chalkboard UI](assets/preview-ai.png) |

## Features

- **Two Game Modes:** Play locally with a friend (**2 Players**) or solo against an AI opponent (**vs AI**).
- **Three AI Difficulty Levels:**
  - **Easy** — random moves for casual play.
  - **Medium** — takes immediate wins, blocks immediate losses, and mixes in imperfect moves.
  - **Hard** — unbeatable minimax with alpha-beta pruning and depth-weighted scoring.
- **Hand-Drawn Chalkboard Aesthetic:** Textured slate background, wobbly SVG grid lines, animated hand-drawn **X** / **O** marks, subtle hover ghost previews, dimming of non-winning cells, and an animated chalk strike-through line on wins.
- **Synthesized Sound Effects:** Web Audio API chalk-scratch sounds for placing marks plus win/tie chimes, with a mute toggle (no external audio assets).
- **Smart Round Flow & Persistence:** Alternates the starting player each round, tracks scores (`X`, `Ties`, `O`), includes a **Reset Scores** button, and saves preferences and scores in `localStorage`.
- **Keyboard & Accessibility Support:** Dynamic cell `aria-label`s, live status announcements (`aria-live="polite"`), `aria-pressed` toggle states, visible focus rings, `prefers-reduced-motion` support (keeping winning lines visible without animation), and full keyboard controls.

## Controls

| Action | Key / Input |
| --- | --- |
| Place mark | Click/tap cell, or `Enter` / `Space` |
| Move focus across the board | Arrow keys, `Home`, `End` |
| Start a new round | `R` (or **New Round** button) |
| Toggle sound effects | `M` (or speaker icon) |
| Reset scoreboard & round counter | **Reset Scores** button |

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project Structure

- `index.html` — Complete self-contained HTML, CSS, and JavaScript game.
- `assets/preview.png` — Screenshot of a completed 2-player round.
- `assets/preview-ai.png` — Screenshot of single-player `vs AI` mode.
