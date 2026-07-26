---
id: boot-game
type: functionality
title: Boot the game
area: boot-engine
summary: "Loads index.html, creates the Engine with canvas/config, awaits subsystem init, optionally prewarms, then starts the frame loop \u2014 or shows a full-screen boot failure."
status: implemented
verification: verified-from-source
user_facing: true
trigger: "The browser loads index.html, which imports src/main.js as a module."
updated: 2026-07-26
tags: [boot, entry]
files: [index.html, src/main.js, src/core/engine.js, src/core/config.js]
reads: []
writes: []
config: []
depends_on: [register-subsystems, select-quality-preset]
related_memory: [decision:subsystem-ownership-contract]
---

## In one sentence
`src/main.js` is the composition root: it constructs the engine, registers eleven subsystems, initializes them, pre-warms shaders, and starts rendering.

## Current behavior
Query params drive mode: `?capture=1` enables deterministic config; `?lockstep=1` (with capture) disables free-running frames for the pixel gate; `?q=` selects a quality preset; `?prewarm=0` opts out of shader pre-warm. Init failures render a fixed error `<pre>` and rethrow.

## Step-by-step flow
1. Read URL search params and build config via `createConfig`.
2. Construct `Engine({ canvas, config })` and `.add()` each subsystem class.
3. `await engine.init()` — registry topo-sorts deps and awaits each `init`.
4. Install the shot API (`src/dev/shots.js`).
5. Run `prewarm(engine)` unless disabled.
6. `engine.start()`; in lockstep mode pump `BOOT_FRAMES` then set `window.__READY__`.

## Implementation map
- `index.html` — canvas `#game`, UI mount `#ui`, module entry.
- `src/main.js` — registration order (irrelevant — Registry sorts), boot handshake.
- `src/core/engine.js` — shared scenes/cameras/time/rng/events/input.

## Failure cases
Subsystem `init` throw → boot failure overlay; game does not start.
