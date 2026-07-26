---
id: spawn-combat-fx
type: functionality
title: Spawn combat FX
area: presentation
summary: "Listens for weapon/impact/explosion events and renders GPU particles, decals, tracers, muzzle flash, shells, and local lights within quality budgets."
status: implemented
verification: verified-from-source
user_facing: true
trigger: "Canonical events such as weapon:fire, bullet:impact, bullet:tracer, explosion, actor:death."
updated: 2026-07-26
tags: [fx]
files: [src/fx/index.js, src/fx/particles.js, src/fx/decals.js, src/fx/tracers.js, src/fx/muzzle.js, src/fx/impacts.js, src/fx/explosions.js, src/fx/shells.js, src/fx/lights.js, src/fx/atlas.js]
reads: []
writes: []
config: []
depends_on: [fire-weapon, penetrate-surfaces, render-hdr-frame, stabilise-point-lights]
related_memory: [warning:fx-self-warms-after-light-count]
---

## In one sentence
FX is event-driven presentation — it never authorizes hits.

## Current behavior
Budgets from `config.q.particleBudget` / `decalBudget`. Self-warms materials on frame 2 after light count stabilizes. Attaches some layers to viewScene when a viewmodel is present without changing the visible light permutation mid-frame incorrectly.
