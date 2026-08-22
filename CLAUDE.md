# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla Tetris. Three files, no dependencies, no build step: `index.html`, `style.css`, `game.js`. No `package.json`, no bundler, no test suite.

## Running

No install/compile needed.

```bash
start index.html       # Windows, open directly
# or
npx serve .             # local static server (also: python3 -m http.server 8000)
```

## Architecture

All game logic lives in `game.js` (~300 lines), driven by global mutable state (`board, current, next, score, lines, level, paused, gameOver, dropInterval, ...`) reset in `init()`.

- **Board model**: `ROWS × COLS` (20×10) matrix; each cell is `0` (empty) or a color index 1–7 identifying which piece locked there.
- **Pieces**: `PIECES` are square matrices; rotation is done via `rotateCW` (transpose + reverse), not by storing rotation states.
- **Collision** (`collide`): bounds + board-overlap check, used for movement, rotation, and ghost-piece projection.
- **Wall kicks** (`tryRotate`): after rotating, tries x-offsets `[0, -1, 1, -2, 2]` and takes the first that doesn't collide.
- **Game loop** (`loop`): `requestAnimationFrame`-driven; accumulates `dt`, drops the piece one row when `dropAccum >= dropInterval`, otherwise calls `lockPiece()`.
- **Locking** (`lockPiece`): `merge()` piece into board → `clearLines()` → `spawn()` next piece (game over triggers here if the new piece immediately collides).
- **Scoring**: `LINE_SCORES = [0, 100, 300, 500, 800]` × current `level`; hard drop = 2 pts/cell dropped, soft drop = 1 pt/row.
- **Level/speed**: level = `floor(lines / 10) + 1`; `dropInterval = max(100, 1000 - (level-1) * 90)` ms.
- **Rendering**: `draw()` clears and redraws grid + locked board + ghost piece (`globalAlpha = 0.2`, via `ghostY()`) + current piece each frame onto `#board` canvas; `drawNext()` renders the preview piece onto the separate `#next-canvas`.

Tunable constants at top of `game.js`: `COLS`, `ROWS`, `BLOCK`, `COLORS`, `LINE_SCORES`. If `COLS`/`ROWS`/`BLOCK` change, update the `#board` canvas `width`/`height` in `index.html` to match (`COLS × BLOCK`, `ROWS × BLOCK`).

Controls (keydown handler at bottom of `game.js`): arrows move/soft-drop, `↑`/`X` rotate, `Space` hard drop, `P` pause.
