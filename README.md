# Maze of the Lantern Keeper

[![make.fun](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/woke8811/maze-of-the-lantern-keeper/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/woke8811/maze-of-the-lantern-keeper/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

A lantern-lit procedural maze game for the make.fun **Best Maze Game** bounty.
Each level the halls rearrange themselves: carry your lantern through the fog,
chart every corridor on the minimap as you explore, pocket the coins hidden in
the dead ends, and find the brass key — only then will the glowing exit door
let you out. Every run is timed and move-counted, and each next level is bigger.

![Title screen](screenshots/1-title.png)
![Exploring with the chart filling in](screenshots/2-exploring.png)

## How to play

- **W A S D / arrow keys** — walk the halls
- **Mouse click** — click any charted (explored) hall and the keeper strolls there
- **R** restart level · **P** pause · **M** mute · **Enter** begin / next level

Find the brass key (a dead end, far from both start and door), gather coins for
score and stars, and reach the EXIT door. The minimap ("Chart of the Deep")
fills in as your lantern reveals new halls; unexplored halls stay in fog, with
only a faint rumour of light where the door waits. Win screens rate you with
stars for a short route and thorough coin gathering.

Levels are seeded and grow from 17×12 halls upward, with braided loops so
there is rarely only one way through. Add `?seed=123&level=3` to the URL to
replay a particular maze.

## Run it

Static files, no build step, no network requests. Serve `game/` with any
static server and open it in desktop Chrome:

```sh
python3 -m http.server -d game 8080
# then open http://localhost:8080
```

## Entry hand-in

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to `/output` and writes `/output/dossier.json` via `buildDossier` from
`vendor/makefun-game.ts`. Locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
