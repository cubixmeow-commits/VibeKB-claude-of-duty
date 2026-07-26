---
id: build-market-street
type: functionality
title: Build the market-street world
area: world
summary: "Procedurally assembles an enterable ~120\u00d7120 m market street from a modular building kit, interiors, ground, and instanced props, then registers collision."
status: implemented
verification: verified-from-source
user_facing: true
trigger: WorldSystem.init after materials and physics are available.
updated: 2026-07-26
tags: [world]
files: [src/world/index.js, src/world/layout.js, src/world/builder.js, src/world/buildings.js, src/world/interiors.js, src/world/props.js, src/world/ground.js, src/world/kit.js, src/world/dressing.js]
reads: []
writes: []
config: []
depends_on: [forge-procedural-materials, build-static-bvh]
related_memory: []
---

## In one sentence
The level is a kitbash generated at boot — not a glTF scene.

## Current behavior
Depends on `materials` + `physics`. Adds meshes to `ctx.scene`, registers static colliders with surface tags, places practical lights through the render light budget, and exposes spawn points for the player.
