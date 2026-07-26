---
id: penetrate-surfaces
type: functionality
title: Penetrate multi-layer surfaces
area: physics
summary: "Bullet queries continue through materials with penetration budgets, tagging each impact with surface type for FX and audio."
status: implemented
verification: verified-from-source
user_facing: true
trigger: physics.fireBullet / Ballistics after a shot is authorized.
updated: 2026-07-26
tags: [physics, combat]
files: [src/physics/penetration.js, src/physics/surfaces.js, src/physics/index.js]
reads: []
writes: []
config: []
depends_on: [build-static-bvh]
related_memory: []
---

## In one sentence
Entry and exit impacts are first-class — cover and thin walls are not binary blockers.

## Current behavior
Emits `bullet:impact` with point/normal/surface/incident/damage. Surface vocabulary shared with FX/audio/footsteps.
