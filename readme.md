# TROLL DEVIL

A self-contained 2D pixel-art troll platformer made with vanilla HTML, CSS and JavaScript. Clear 100 troll levels across five worlds, defeat the first boss, then face the deliberately unbeatable second boss.

## Features

- 100 platforming levels across five worlds
- Start button dodges ten attempts before giving in
- Fake loading screen, narrator taunts and surprise traps
- First boss: The False King, with five stomp hits to defeat
- Second boss: The Impossible Devil, with instant regeneration and no victory condition
- Landscape-only presentation on mobile and desktop, with a rotate-device prompt in portrait
- Desktop keyboard controls and mobile touch controls
- Locally saved progress and offline PWA caching

## Files

- `index.html` — game, styling and gameplay code
- `manifest.json` — installable PWA settings
- `sw.js` — offline caching, including the app icon
- `readme.md` — this file
- `icon.png` — 192×192 pixel-art app icon

## Play

Open `index.html` in a modern browser. For PWA installation and offline caching, publish the folder to an HTTPS host such as GitHub Pages.

### Controls

- Move: `A` / `D` or `←` / `→`
- Jump: `W`, `↑` or `Space`
- Pause: `P` or `Esc`
- Restart: `R` or the Restart button
- Mobile: use the on-screen left, right and jump buttons
- Rotate the device to landscape; portrait mode shows a rotation prompt

Progress is saved locally in the browser. No account, external library or remote asset is required for gameplay.
