# Starlight Town · 星光小镇

![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)
![rank](https://make.fun/badge/best-open-world-game-20261224-0000/jojo1233218888/starlight-town/rank.svg)
![reward](https://make.fun/badge/best-open-world-game-20261224-0000/jojo1233218888/starlight-town/reward.svg)

A cozy single-file open-world game built for the make.fun bounty
[Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000).

On Christmas Eve, wind scattered the 12 stars of the town tree across four
corners of a 2400×1800 open world. Cross the Christmas village, the pine
forest, the frozen Moon Lake and the snow hills on foot, follow the paths and
landmarks, ask the four NPCs for hints, and bring every star home. A minimap
with star markers, a per-zone quest tracker, day/night toggle, snowfall,
particles and a score/time HUD keep the route readable at a glance.

![Village square](screenshots/01-village-square.jpg)
![Pine forest](screenshots/02-pine-forest.jpg)
![Frozen lake at night](screenshots/03-frozen-lake-night.jpg)
![Snow hills](screenshots/04-snow-hills.jpg)

## How to play

Serve the `game/` folder with any static HTTP server (or run `node serve.ts`
and open http://localhost:8080), or open `game/index.html` directly in a
desktop browser. No build step, no network requests, no external resources,
no dependencies, no localStorage/cookies.

Controls:

- Arrow keys / WASD — walk (Shift — sprint)
- E — talk to a nearby NPC
- N — toggle day / night
- Touch joystick + buttons on mobile; 中文 / EN language toggle in the HUD

## Repository layout (make.fun kit format)

- `main.ts` — hand-in program: copies `game/` and `screenshots/` to `/output`
  (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via `buildDossier`
- `vendor/makefun-game.ts` — the official kit library, unchanged
- `game/index.html` — the complete playable game (HTML/CSS/JS in one file,
  ~41 KB, well under the 1 MiB cap)
- `screenshots/` — four real screenshots (1280×720 JPEG, each under 256 KiB)
  captured by running the game headlessly; the first by name is the cover
- `.makefun/owner.json` — claim file naming the entrant's Solana wallet
- `package.json` — no dependencies
- `LICENSE` — MIT (OSI-approved), from the starter kit
- `serve.ts`, `shots.json` — local serving / screenshot helpers from the kit
