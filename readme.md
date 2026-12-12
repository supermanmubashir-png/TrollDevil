# TROLL DEVIL

A self-contained 2D pixel-art troll platformer made with vanilla HTML, CSS and JavaScript.

## Features

- 100 platforming levels across five worlds
- Start button dodges ten attempts before giving in
- Fake looping loading screen and troll narrator
- Eight selectable evil themes: Inferno, Toxic Waste, Frostbite, The Void, Blood Moon, Neon Night, Deep Abyss and Cursed Gold
- Secret code `hack1879`: unlocks all 100 levels and toggles Devil Free Mode
- Devil Free Mode removes level traps and troll hazards, turns platforms safe, and enables free vertical flight
- Final boss: The Regeneration Devil, with four destroyable regeneration orbs
- Boss launches aimed fireballs; dodge them and shoot with a bow
- Desktop boss controls: aim and shoot with left mouse click
- Mobile boss controls: dedicated SHOOT button with automatic target aiming
- The boss can only take damage after all regeneration orbs are destroyed
- Full-viewport landscape layout with preserved game proportions; the camera view fits without stretching
- Portrait displays show a rotate-device prompt
- Touch controls for movement, jumping and flying; keyboard controls for desktop
- Locally saved progress, theme and Devil Free Mode; offline PWA caching

## Files

- `index.html` — game, styling and gameplay code
- `manifest.json` — installable PWA settings
- `sw.js` — offline caching, including the app icon
- `readme.md` — this file
- `icon.png` — 192×192 pixel-art app icon

## Controls

- Move: `A` / `D` or `←` / `→`
- Jump: `W`, `↑` or `Space`
- Fly up in Devil Free Mode: `W` / `↑` / `Space`
- Fly down in Devil Free Mode: `S` / `↓`
- Pause: `P` or `Esc`
- Restart: `R` or the Restart button
- Mobile: use the on-screen movement, jump/up and down buttons
- Boss bow: left mouse click on desktop; SHOOT button on mobile
- Rotate the device to landscape; portrait mode shows a rotation prompt

Enter `hack1879` again to toggle Devil Free Mode off. Level unlocks remain saved. Progress and settings are stored locally in the browser.

## Play

Open `index.html` in a modern browser. For PWA installation and offline caching, publish the folder to an HTTPS host such as GitHub Pages.


## Fullscreen controls update

The game now uses a fullscreen landscape layout with no top header. A floating bottom dock places movement buttons on the left, all options in the middle, and jump/fly/shoot actions on the right. The dock includes Levels, Themes, Code, Sound, Pause, Restart and a Fullscreen toggle. The canvas keeps its aspect ratio rather than stretching its characters. Phones in portrait orientation still receive the rotate-device prompt.

- Desktop: use keyboard movement and the bottom dock; left-click aims and shoots during the boss fight.
- Mobile: use the left-side arrows to move and the right-side buttons to jump, fly down or shoot during the boss fight.


## Browser installation screen

- Opening Troll Devil in a normal browser tab shows only the install screen; the game itself is shown when launched as an installed PWA.
- The install button dodges 20 times, then stops moving so it can be selected.
- Browsers that support the PWA install prompt show their native install confirmation.
- If the browser does not expose a direct install prompt, the screen explains how to use the browser menu's **Install app** or **Add to Home Screen** option.
- After installing, launch Troll Devil from the device's home screen.


## Browser install screen

- A normal browser visit shows only the Troll Devil install screen; the game interface is hidden until the app is launched in its installed PWA window.
- The install button dodges the pointer or finger 20 times, then stays still so it can be selected.
- Where the browser supports the PWA install prompt, the final selection opens that prompt. Otherwise, the screen explains how to use the browser menu's **Install app** or **Add to Home Screen** option.
- After installation, launch Troll Devil from the home screen or app launcher to enter the game directly.
- The service worker cache is versioned as `troll-devil-v7` so the install-screen update replaces older cached files.


## Final boss expansion and ending

- Player shield button on the left-side dock protects against boss and shadow attacks for 2.5 seconds, followed by an 8-second cooldown.
- The boss starts shielded behind four orbs. At health thresholds, its shield and four orbs return for three additional shield phases.
- Dying during the boss fight restarts the entire encounter with full health, all orbs, shields, attacks and arena state.
- The arena includes a fake healing chest, fake victory door, shadow-clone projectiles, collapsing platforms and betrayal platforms.
- After the boss is defeated, a glowing exit portal opens. Walk into it to trigger scrolling credits, with Play Again and Main Menu options.
- Service worker cache is `troll-devil-v8`.
