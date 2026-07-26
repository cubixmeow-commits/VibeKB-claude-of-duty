---
id: build-static-bvh
type: functionality
title: Build the static world BVH
area: physics
summary: Builds a binned-SAH BVH over the level triangle soup so raycasts and capsule sweeps are fast and deterministic.
status: implemented
verification: verified-from-source
user_facing: false
trigger: World (and others) call physics.addStatic / addStaticGroup; BVH rebuilds as static geometry is registered.
updated: 2026-07-26
tags: [physics]
files: [src/physics/bvh.js, src/physics/index.js, src/physics/math.js]
reads: []
writes: []
config: []
depends_on: []
related_memory: [constraint:deterministic-rng-only]
---

## In one sentence
No physics library — a custom BVH is the broadphase for the whole game.

## Current behavior
Public query API: raycast, sphereCast, capsuleCast, lineOfSight, groundHeight, etc. Hit records come from a ring pool (do not stash). Header comments claim ~29k tris → ~14k nodes in ~22 ms.
