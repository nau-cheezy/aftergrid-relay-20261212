# Aftergrid Relay

[![make.fun](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/nau-cheezy/aftergrid-relay-20261212/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/nau-cheezy/aftergrid-relay-20261212/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

The city grid died at midnight. You are Pip, the last relay courier: run the
dark service maze, grab the charge keys, open the sealed gates and relight
the exit beacon before par time.

A single self-contained `game/index.html` (canvas 2D, inline CSS/JS, no
network requests, works offline). Open it in a desktop browser, or serve the
folder with any static file server.

## How to play

- **Move:** WASD or arrow keys, or click a cell and Pip walks there.
- **Goal:** collect each sector's charge keys, spend them on the sealed pink
  gates, and reach the glowing green EXIT beacon.
- **Relay map:** the minimap fills in as you explore; the beacon always pings.
- **Shards** (cyan diamonds) are worth +60 and reward detours.
- **Sentries** (red) patrol corridors; contact costs 8 seconds and 40 points.
- **Score:** keys +150, gates +100, shards +60, sector clear +500 plus a
  time bonus for beating par.
- **Keys:** `P` pause, `R` restart sector, `M` mute, `1`–`3` jump to a sector,
  `Enter` start / next sector. Sound is generated with WebAudio and stays
  silent until your first input.

Three sectors grow from 17×13 to 25×17 with more gates, shards and sentries.

## URL parameters

- `?seed=7` — deterministic maze seed (same seed, same maze, every sector).
- `?seed=7&state=play` — believable mid-run state (explored map, timer, steps).
- `?seed=7&state=near-exit` — late run, gates open, beacon in reach.
- `?seed=7&state=win` — sector-clear screen with stats.
- `?seed=7&state=level3` — mid-run in sector 3, The Long Dark.

Screenshot presets freeze the clock until your first input, so captures are
reproducible.

## Packaging

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
into the output directory and writes `dossier.json` using the vendored
library in `vendor/`. Local check:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Running it twice produces byte-identical output. Screenshots live in
`screenshots/`; the first by name is the cover.

## License

MIT — see `LICENSE`.
