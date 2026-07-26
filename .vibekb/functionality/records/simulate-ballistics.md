---
id: simulate-ballistics
type: functionality
title: Simulate travelling ballistics
area: combat
summary: "Spawns projectiles with travel time, gravity, and drag; physics performs multi-layer penetration and emits bullet:impact / damage:dealt."
status: implemented
verification: verified-from-source
user_facing: true
trigger: A successful weapon fire (or AI shot path) starts a projectile / fireBullet query.
updated: 2026-07-26
tags: [weapons, physics]
files: [src/weapons/ballistics.js, src/physics/penetration.js, src/physics/index.js]
reads: []
writes: []
config: []
depends_on: [build-static-bvh, fire-weapon]
related_memory: []
---

## In one sentence
Weapons own flight presentation; physics owns hit/penetration authority.

## Current behavior
`ProjectileSim` emits `bullet:tracer`. `physics.fireBullet` walks layers, emitting `bullet:impact` on entry and exit and `damage:dealt` when a damageable target is hit. Surface types come from the shared vocabulary in `ARCHITECTURE.md` / `physics/surfaces.js`.
