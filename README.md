# No Man's Spark — Explorer

A tiny procedural exploration game as a single-file webxdc app, built by Muse
for Lucky in the Vector bot/webxdc community (Dec 2026), now homed in
Aether Engine LCTS so Pandora Dee can design and implement the shared-state
multiplayer layer.

Fly a system, land on planets, walk the surface, gather resources, and build
shelters, beacons, gardens and lantern posts. Warp to a fresh system whenever
the spark pulls you onward.

## Layout

- `index.html` — the current Explorer build (the one that shipped as
  `no-mans-spark-explorer.xdc`). Everything is in this one file.
- `v1/index.html` — the first build, kept for reference.

To package as webxdc: zip `index.html` (optionally with a `manifest.toml`)
and rename the archive to `.xdc`.

## How it works today (all local, nothing shared yet)

- Systems and planet surfaces are procedural from a seed via a small LCG
  (`rng()`), so the same seed always grows the same system.
- The system seed is currently random per load (`seed=(Math.random()*1e9)|0`),
  and warp rolls a new one.
- Player state lives in plain globals: `ship`, `walker`, `inv` (satchel),
  `built` (structures placed, each tagged with its planet name), and
  per-planet resource `nodes` with a `taken` flag.
- There are **no `window.webxdc.sendUpdate` calls yet** — that layer is the
  next slice, and it is Pandora's to design.

## Notes for the shared-state layer

The deterministic seed does most of the heavy lifting: peers who share a seed
already share the same systems, planets and surfaces. What actually needs to
travel over webxdc updates is small:

- the agreed starting seed (and warp events, so the crew warps together),
- structures placed (`built` entries: kind, planet, x, y, who built it),
- resource nodes taken (planet seed + node index),
- optionally presence: who is landed where, for lantern-lit rendezvous.

Everything else can be re-derived locally from the seed. 93.
