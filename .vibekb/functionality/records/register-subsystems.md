---
id: register-subsystems
type: functionality
title: Register and resolve subsystems
area: boot-engine
summary: Each gameplay domain is a class with static id/deps; the Registry topo-sorts them and exposes runtime lookup via ctx.get without cross-imports.
status: implemented
verification: verified-from-source
user_facing: false
trigger: Engine.add(SystemClass) during boot; Registry.resolve() during engine.init().
updated: 2026-07-26
tags: [architecture]
files: [src/core/registry.js, src/main.js, ARCHITECTURE.md]
reads: []
writes: []
config: []
depends_on: []
related_memory: [decision:subsystem-ownership-contract, constraint:no-cross-subsystem-imports]
---

## In one sentence
Subsystems never import each other; they declare `static deps` and fetch peers through `ctx.get(id)`.

## Current behavior
`Registry.add` rejects duplicate ids. `resolve()` DFS-topo-sorts, throwing on cycles or missing deps. `with(method)` caches systems implementing a lifecycle method in dependency order.

## Systems registered
render, materials, sky, world, physics, player, weapons, fx, ai, ui, audio — as listed in `src/main.js` and `ARCHITECTURE.md`.
