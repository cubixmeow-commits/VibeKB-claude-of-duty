---
id: run-frame-loop
type: functionality
title: Run the fixed-timestep frame loop
area: boot-engine
summary: "Each animation frame begins input, steps physics at 120 Hz with a spiral-of-death cap, runs update/lateUpdate, then asks render to draw."
status: implemented
verification: verified-from-source
user_facing: true
trigger: "requestAnimationFrame after engine.start(), or Engine.step() pumped by the capture harness."
updated: 2026-07-26
tags: [engine, loop]
files: [src/core/engine.js, src/core/config.js]
reads: []
writes: []
config: []
depends_on: [register-subsystems, handle-pointer-input]
related_memory: []
---

## In one sentence
The Engine owns sequencing only — it does not know what any subsystem does.

## Frame order
1. `input.beginFrame()`
2. `fixedUpdate(FIXED_DT)` up to `MAX_SUBSTEPS` (8) at 120 Hz
3. `update(dt)` then `lateUpdate(dt)`
4. `renderSystem.render(ctx)`
5. `input.endFrame()`

## Notes
`time.alpha` interpolates between physics steps. Raw dt is clamped to 0.1s. Capture lockstep uses `step()` without scheduling its own rAF loop.
