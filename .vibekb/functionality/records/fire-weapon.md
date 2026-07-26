---
id: fire-weapon
type: functionality
title: Fire the current weapon
area: combat
summary: "On fire input, respects fire mode and RPM, emits weapon:fire / weapon:shell, drives recoil and ballistics, and notifies FX/audio/UI through the event bus."
status: implemented
verification: verified-from-source
user_facing: true
trigger: "Player holds/presses fire while pointer-locked, not empty, not reloading/switching."
updated: 2026-07-26
tags: [weapons, combat]
files: [src/weapons/index.js, src/weapons/defs.js, src/weapons/viewmodel.js]
reads: []
writes: []
config: []
depends_on: [build-procedural-weapons, simulate-ballistics, handle-pointer-input]
related_memory: []
---

## In one sentence
Firing is an event — weapons emit `weapon:fire`; physics owns impacts.

## Current behavior
`tryFire()` honors auto/burst/semi, spread, and ammo. Emits canonical `weapon:fire` with origin/dir/seed and `weapon:shell` with case dimensions. Viewmodel plays recoil springs. Empty dry-fire still signals listeners.
