# SLINGSHOT ISLES — Gravity Well Run

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/c/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/Luis-00004/flight-game-20261220/rank.svg)](https://make.fun/c/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/Luis-00004/flight-game-20261220/reward.svg)](https://make.fun/c/best-flight-game-20261219-1200)

Entry for the make.fun bounty: https://make.fun/c/best-flight-game-20261219-1200

A chase-view flight game over a sunset archipelago of floating islands. Your
mail plane's engine is deliberately weak — top speed on the throttle alone is
too slow, and full throttle burns the tank too fast, for the long legs between
the six gold rings. Every island is wrapped in a glowing **gravity well**: dive
into the ring, get captured into orbit, and let the well wind you up. A dashed
preview line shows your exit tangent and the **WELL CAPTURE** meter climbs —
release with `SPACE` at exactly the right tangent and you slingshot out at up
to ~290 kt toward the next ring. Release at the wrong angle and you fly off
into the cloud sea; hold a full capture too long and the well overcharges and
shakes the hull apart.

## How to play

- **W / S** — throttle up / down (fuel burn rises steeply with throttle)
- **A / D** or **mouse** — bank and steer (turn rate falls as speed rises)
- **↑ / ↓** (or E / Q) — pitch; climbing costs speed, slow flight stalls
- **SPACE** (or click) — release the orbit at the current tangent
- **P** — pause · **R** — restart leg · **1 / 2 / 3** — choose leg · **N** — next leg after a win

Thread all **6 rings** (each needs a fresh slingshot from the well before it),
then land on the **runway isle**: slow, low and centred scores best; too fast
and you bounce off the strip. Clipping an island or scraping a ring frame
damages the hull, telegraphed gusts shove you sideways, and the cloud sea
below is not a floor.

**Score is transparent and live:** rings ×1000 + slingshot quality (capture %
at release ×500) + landing up to 2000 + remaining fuel ×10, shown broken down
in the HUD.

Three legs with different pressure: **Dawn Run** (calm, full tank),
**Crosswind** (lateral wind + gusts, less fuel), **Dusk Final** (strong gusts,
tightest tank, deeper dusk).

## Run locally

The game is one static file with zero assets and no network requests:

```sh
# any static server works, or just open the file in a desktop browser
python3 -m http.server -d game 8080
# then open http://localhost:8080
```

Hand-in build (Node 22, standard library only) — copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` via the
vendored make.fun library:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Deterministic screenshot states of real gameplay are available as
`game/index.html?shot=1` … `?shot=4`, and `?auto=1` flies the full course on
autopilot (used to prove the loop closes headlessly).

## Tech

Canvas 2D pseudo-3D chase camera with painter-sorted floating islands,
vector-drawn plane and instrument panel (ALT/SPD/HDG gauges, compass strip,
course progress, capture meter), WebAudio-synthesised engine/boost/ring audio.
No libraries, no external assets, works offline. MIT licensed.
