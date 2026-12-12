# TROLL DEVIL

A self-contained 2D pixel-art troll platformer made with vanilla HTML, CSS and JavaScript.

## Main structure

- **Normal Mode only** — no separate Nightmare Mode.
- 100 levels split into **10 Level Systems**, with 10 levels in each system.
- Every system has its own name, colour palette, environment mood and set of ten level-specific troll twists.
- The level selector groups all 100 levels under their system headings.
- The ten systems are Haunted Ruins, Glitch Dimension, Shadow Forest, Trap Dungeon, Cursed Kingdom, Devil's Arena, Disaster World, Endless Maze, Reality Breaker and Absolute Evil.
- The only boss is **The Regeneration Devil**, encountered after clearing Level 100.
- There are no bosses at the ends of the other nine systems.

## Evil mechanics

The 100 named level twists include fake walls, invisible bridges, moving tombstones, false safe zones, vanishing bridges, gravity chambers, fake checkpoints, crawling spikes, rotating ruins, fake exits, control glitches, delayed jumps, copycat shadows, teleport snares, falling ceilings, fake treasure, laser curtains, collapsing floors, fake achievements, fake victory screens, decoy threats, meteor showers, flood pulses, earthquakes, shifting mazes, fake shortcuts, disappearing exits, room rearrangement and a final combination gauntlet. System difficulty and trap pressure increase as the player progresses.

## Boss fight

- Final boss only: The Regeneration Devil.
- Four regeneration orbs must be destroyed before the boss can take damage.
- The boss shield returns at health thresholds, with another set of four orbs each time.
- The boss launches aimed fireballs.
- Player shield button on the left-side dock protects against boss and shadow attacks for 2.5 seconds, followed by an 8-second cooldown.
- Dying during the boss fight fully resets boss health, orbs, shields, attacks and arena state.
- After defeating the boss, a glowing portal opens. Walk into it to trigger scrolling credits, including **Created by Mubashir**, Play Again and Main Menu.

## Other features

- Start button dodges ten attempts before giving in.
- Eight selectable interface colour themes remain available.
- Secret code `hack1879`: unlocks all 100 levels and toggles Devil Free Mode.
- Devil Free Mode removes level traps and enables vertical flight.
- Full-viewport landscape layout with preserved game proportions; the canvas does not stretch.
- Portrait displays show a rotate-device prompt.
- Touch controls for movement, jumping, flying and boss actions; keyboard controls for desktop.
- Locally saved progress and offline PWA caching.
- Browser visitors see the install screen; the game opens in the installed PWA.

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

## Files

- `index.html` — game, styling and gameplay code
- `manifest.json` — installable PWA settings
- `sw.js` — offline caching
- `readme.md` — this file
- `icon.png` — app icon

## Publish

Publish the folder to an HTTPS host such as GitHub Pages for PWA installation and offline caching. The service worker cache is versioned as `troll-devil-v9`.
