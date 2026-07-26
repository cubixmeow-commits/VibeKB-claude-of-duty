---
id: viewmodel-light-rig-overbright
type: warning
title: Viewmodel light rig is ~20× over-bright vs the world
summary: Separate view lighting fixes clipping but forces crushed weapon albedos and caps material richness on the gun.
severity: high
verification: verified-from-source
updated: 2026-07-26
functionality: [light-viewmodel, build-procedural-weapons, render-hdr-frame]
files: [src/render/index.js, src/weapons/materials.js, README.md]
---

## Landmine
Raising weapon albedo "to look textured" without fixing the rig will blow highlights. Lowering view lights without retuning materials will make guns too dark.

## Safe next action
Measure view vs world irradiance with a known albedo probe; retune `viewKeyScale` / fill bands and materials together; re-run baseline+imagediff on weapon/ADS shots.
