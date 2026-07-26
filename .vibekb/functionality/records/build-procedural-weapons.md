---
id: build-procedural-weapons
type: functionality
title: Build procedural weapon viewmodels
area: combat
summary: "Assembles rifle, SMG, and pistol from dimensioned hard-surface parts plus gloved hands, with no external mesh or texture files."
status: implemented
verification: verified-from-source
user_facing: true
trigger: "WeaponSystem.init builds materials, models, viewmodel rig, and ballistics sim."
updated: 2026-07-26
tags: [weapons]
files: [src/weapons/index.js, src/weapons/geometry.js, src/weapons/parts.js, src/weapons/models/rifle.js, src/weapons/models/smg.js, src/weapons/models/pistol.js, src/weapons/hands.js, src/weapons/viewmodel.js, src/weapons/materials.js]
reads: []
writes: []
config: []
depends_on: [forge-procedural-materials]
related_memory: [warning:viewmodel-light-rig-overbright]
---

## In one sentence
Weapons are code — kits of chamfered solids and published firearm dimensions merged into few draw calls.

## Current behavior
Three weapons (`rifle`, `smg`, `pistol`) with defs/tuning in `defs.js`. Viewmodel lives in `viewScene` so it never clips world geometry. Materials intentionally crush albedo because the viewmodel light rig is ~20× world irradiance.
