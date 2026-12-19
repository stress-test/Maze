# Maze Paint — Hardcore Edition

A mobile-first maze painting puzzle built with plain HTML, CSS and JavaScript. No framework or build step is required.

## Play locally
Open `index.html` in a modern browser.

## Controls
- Swipe on the board, or use the four arrow buttons.
- Keyboard: arrow keys or WASD.
- Undo: button or Z.
- Hint: points toward the nearest unpainted tile.

## Gameplay
- Each level generates a connected maze using randomized depth-first carving.
- Paint every walkable tile to complete the level.
- Reaching later levels increases maze size and adds more loops.
- Move count, timer, progress and star rating are tracked during play.
- Progress is intentionally session-based in this first release.

## GitHub Pages
The workflow in `.github/workflows/pages.yml` publishes the static game when code is pushed to `main`. In repository Settings → Pages, set the build/deployment source to **GitHub Actions** if it is not already selected.
