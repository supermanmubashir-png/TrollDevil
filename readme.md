# TROLL DEVIL

A 2D pixel-art troll platformer built with vanilla HTML, CSS and JavaScript.

## Main structure

- **Normal Mode only**.
- **200 levels** arranged into 20 themed Level Systems, with 10 levels in each system.
- Systems 1–10 cover Levels 1–100; systems 11–20 cover Levels 101–200.
- Each system has its own name, colour palette, atmosphere and ten named level twists.
- Level selector groups the 200 levels by system.
- Two boss battles: the first after Level 100 and the true final boss after Level 200.
- No boss battles at the ends of the other systems.

## Level Systems

1. Haunted Ruins — Haunted Purple
2. Glitch Dimension — Neon Glitch
3. Shadow Forest — Shadow Green
4. Trap Dungeon — Dungeon Ember
5. Cursed Kingdom — Cursed Gold
6. Devil's Arena — Demon Crimson
7. Disaster World — Storm Blue
8. Endless Maze — Maze Orange
9. Reality Breaker — Distorted Rainbow
10. Absolute Evil — Ultimate Black & Red
11. Frostbite Citadel — Glacier Cyan
12. Toxic Labyrinth — Toxic Acid
13. Clockwork Hell — Clockwork Copper
14. Abyssal Ocean — Deep Sea Blue
15. Infernal Carnival — Carnival Magenta
16. Broken Realms — Fractured Prism
17. Dragon Wastes — Dragonfire Orange
18. Phantom Metropolis — Midnight Neon
19. Void Emperor — Void Violet
20. Apocalypse Core — Apocalypse Gold

## Boss battles

### Boss 1 — The Regeneration Devil
- Encountered after Level 100.
- 10 HP, four regeneration orbs and returning shield phases.
- Defeating this boss unlocks Level 101 and the next 100 levels.
- Walk through the portal to continue; this is not the ending.

### Final Boss — The Void Emperor
- Encountered after Level 200.
- 18 HP, six regeneration orbs and three returning shield phases.
- Faster attacks and a more dangerous shadow volley.
- Defeating the Void Emperor opens the final credits portal.

### Boss persistence and player shield
- Player death during either boss fight does **not** reset boss HP, destroyed orbs or shield phase.
- The player respawns in the boss arena and active boss projectiles are cleared.
- The player shield is on the **right-side control dock**.
- Press and hold the shield button to activate it. Shield energy drains only while held.
- Releasing the button stops the shield and preserves unused energy.
- When the 2.5-second shield energy is exhausted, it recharges after an 8-second cooldown.
- The shield is active only while the button is held.

## Other features

- 100 original troll twists in the first half and 100 new twists in the second half.
- Eight selectable interface colour themes.
- Secret code `hack1879` toggles Devil Free Mode and unlocks all 200 levels.
- Devil Free Mode removes level hazards and enables vertical flight.
- Full-screen landscape layout with responsive touch controls and keyboard controls.
- Local progress saving and offline PWA caching.
- Browser visitors see the install screen; the game opens in the installed PWA.
- Final credits include **Created by Mubashir**.

## Controls

- Move: `A` / `D` or `←` / `→`
- Jump: `W`, `↑` or `Space`
- Fly up in Devil Free Mode: `W` / `↑` / `Space`
- Fly down in Devil Free Mode: `S` / `↓`
- Pause: `P` or `Esc`
- Restart: `R` or the Restart button
- Boss bow: left mouse click on desktop; SHOOT button on mobile
- Player shield: press and hold the shield button on the right-side dock
- Rotate the device to landscape

## Files

- `index.html` — game, styling and gameplay code
- `manifest.json` — installable PWA settings
- `sw.js` — offline caching
- `readme.md` — this file
- `icon.png` — app icon

The service worker cache is versioned as `troll-devil-v10`.
