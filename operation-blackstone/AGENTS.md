# AGENTS.md — instructions for AI coding assistants

- The game is one file: `index.html`. Keep it dependency-free (no build step, no CDN scripts beyond the Google Font).
- Rooms live in `ROOMS`. Each map is 18 rows of 32 tiles; spaces inside a row are ignored and exist only to make counting easier. A row of the wrong length logs a console warning.
- New rooms, enemies and items must not require changes to player movement or collision code (`updatePlay`, `collideX`, `collideY`).
- Adjacent rooms must line up: a right exit at rows 12–14 needs a matching left opening in the neighbour; a ladder exit needs the ladder in the same column in both rooms.
- Keep every mission item reachable. Jump height is about 3.3 tiles (100 px); safe fall is about 8 tiles.
- All art and audio are original and generated in code. Do not add assets from existing games.
- Test with Playwright: `window.BS` exposes `newGame(difficulty)`, `load(roomId)`, the player `P` and the current `room`/`game`.
