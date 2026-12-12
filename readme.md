# TROLL DEVIL

A self-contained 2D pixel-art troll platformer made with vanilla HTML, CSS and JavaScript.

## Features

- 100 platforming levels across five worlds
- Start button dodges ten attempts before giving in
- Fake looping loading screen and troll narrator
- Eight selectable evil themes: Inferno, Toxic Waste, Frostbite, The Void, Blood Moon, Neon Night, Deep Abyss and Cursed Gold
- Secret code panel: enter `hack1879` to unlock all 100 levels on this device
- Evil traps: pulsing lasers, chasing spike creatures, hidden shadow spikes, reversed controls, fake exits, fake floors and moving doors
- First boss: The False King, with five stomp hits to defeat
- Second boss: The Impossible Devil, with instant regeneration and no victory condition
- Full-screen landscape layout on desktop and mobile; portrait displays a rotate-device prompt
- Touch controls for touch devices and keyboard controls for desktop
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

Progress and theme choice are saved locally in the browser. No account, external library or remote asset is required for gameplay.
