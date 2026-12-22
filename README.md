# Tic Tac Toe — Chalkboard Edition

A lightweight, single-file Tic Tac Toe game styled like a hand-drawn chalkboard — playable in your browser with zero build step or dependencies.

## Preview

![Tic Tac Toe Chalkboard Edition showing winning line and chalk dust burst](assets/preview.png)

## Features

- **Board Sizes & Win Lengths:** Play classic **3×3** (3 in a row), **4×4** (3 or 4 in a row), or **5×5** (3, 4, or 5 in a row) with dynamically generated hand-drawn SVG chalk grids.
- **Two Game Modes:** Local **2P** or solo **vs AI** with your choice of mark (**X** or **O**).
- **Smart AI Opponent:**
  - **Easy** — random moves for casual play.
  - **Med** — takes immediate wins, blocks immediate losses, and mixes in imperfect moves.
  - **Hard** — exact unbeatable alpha-beta minimax on `3×3`, and depth-limited alpha-beta minimax with heuristic line/center evaluation on `4×4` and `5×5`.
- **Player Tools:**
  - **Smart Undo (`U` / `Ctrl+Z`)** — rolls back 1 move in `2P` or the last pair of moves in `vs AI`, including rolling back completed round scores/stats.
  - **Hint (`H`)** — highlights the solver's recommended cell with a chalk pulse.
- **Stats & History Modal (`S`):** Collapsible drawer tracking Total Rounds, Win Rate, Avg Moves / Round, Current & Best Streak, and Recent Rounds history (persisted in `localStorage`).
- **Chalkboard Polish & Audio:** Slate grain texture, animated hand-drawn **X**/**O** marks, hover ghost previews, dimming of non-winning cells, animated chalk strike-through line, **chalk dust particle burst** on win, and synthesized Web Audio chalk sound effects (mute toggle).
- **Accessibility:** Dynamic cell `aria-label`s, live status announcements (`aria-live="polite"`), `aria-pressed` toggle states, visible focus rings, `prefers-reduced-motion` support, and full keyboard controls.

## Controls

| Action | Key / Input |
| --- | --- |
| Place mark | Click/tap cell, or `Enter` / `Space` |
| Move focus across board | Arrow keys, `Home`, `End` |
| Undo last move(s) | `U` or `Ctrl`/`Cmd` + `Z` |
| Show recommended move | `H` (or **Hint** button) |
| Start a new round | `R` (or **New Round** button) |
| Open Stats & History | `S` (or Stats icon) |
| Toggle sound effects | `M` (or speaker icon) |
| Close modal | `Escape` |

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
