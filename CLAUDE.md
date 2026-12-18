# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Vanilla JS + HTML5 Canvas, with no dependencies, `package.json`, build step, linter or tests. Keep it that way unless asked otherwise.

```powershell
start index.html               # open directly
python -m http.server 8000     # or serve at http://localhost:8000
node --check game.js           # syntax check only
```

Behavior changes have to be verified by playing the game in a browser.

## Language

The project is written for Spanish speakers: the README and the in-game messages (`PAUSA`, `Puntuación`, `Reiniciar`) are in Spanish. HUD labels (`SCORE`, `LINES`, `LEVEL`, `NEXT`) and code identifiers are in English.

## Architecture

All logic is in `game.js`, loaded as a classic script (not a module) that calls `init()` on load. State lives in module-level `let` variables, which `init()` resets on both first load and restart, so new state needs to be reset there too.

- **One number encodes piece type and color.** `board` is a `ROWS × COLS` matrix of `0` or `1–7`. The nonzero cells inside each `PIECES[type]` matrix use that same number, which indexes `COLORS`. Adding a piece means updating `PIECES`, `COLORS` and the hard-coded `7` in `randomPiece()`.
- **`collide(shape, x, y)` is the single validity check** for movement, rotation wall kicks (`tryRotate`), the ghost piece (`ghostY`), gravity and game-over detection (`spawn`).
- **Piece lifecycle:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. It is reached from gravity in `loop()`, `softDrop()` and `hardDrop()`, so `endGame()` can fire from inside any of them.
- **Two drivers mutate state:** the `requestAnimationFrame` loop (gravity and `draw()`) and the `keydown` handler. Pause and game over stop the loop with `cancelAnimationFrame(animId)`.
- **HUD and preview are not redrawn by `draw()`.** `updateHUD()` and `drawNext()` must be called when their data changes.

## Coupled values

- The `#board` canvas `width`/`height` in `index.html` must equal `COLS × BLOCK` by `ROWS × BLOCK`.
- `drawNext()` assumes a 4×4 preview of 30px cells, matching the 120×120 `#next-canvas`.
- The initial drop speed (`1000` ms) appears both in `init()` and in the level formula in `clearLines()`.
- Controls are listed in the `keydown` handler, the panel in `index.html` and the README table.
