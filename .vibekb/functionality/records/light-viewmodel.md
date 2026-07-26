---
id: light-viewmodel
type: functionality
title: Light the viewmodel separately
area: rendering
summary: Draws hands/weapon in viewScene with a dedicated light rig and cleared depth so the gun never clips world geometry — at the cost of large irradiance mismatch vs the world.
status: partial
verification: verified-from-source
user_facing: true
trigger: Render graph viewmodel pass when viewScene has children (weapon/FX attachments).
updated: 2026-07-26
tags: [render, weapons]
files: [src/render/index.js, src/weapons/materials.js, src/fx/index.js]
reads: []
writes: []
config: []
depends_on: [render-hdr-frame, build-procedural-weapons]
related_memory: [warning:viewmodel-light-rig-overbright]
---

## In one sentence
Separate view lighting fixes clipping and sun-behind-gun blackouts, but over-lights the gun.

## Current behavior
Source comments and `weapons/materials.js` state the rig delivers ~20× irradiance per unit albedo vs the world; weapon albedos are crushed (~1/3) to compensate, capping material separation on the most-looked-at object. Status **partial**: feature works, visual fidelity intentionally compromised.
