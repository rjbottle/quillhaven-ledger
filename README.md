# Quillhaven Ledger

A top-down pixel-art fantasy RPG that runs entirely in the browser. Everything is in `index.html`.

## Hosting

Deployed as a Render Static Site (publish directory `.`, no build command). Every push to `main` redeploys.

## Saves

Off claude.ai the game saves to the player's browser (`localStorage` key `quillhaven-rpg-v1`). Saves survive updates because the site address never changes. Menu > Save backup code gives a `QH1:` code that restores a hero on any device or on the Claude version.

## Updating

The Claude artifact is where the game is edited. To update this site, copy the artifact's latest `index.html` here (keeping the one-line save text tweak in the menu) and push.
