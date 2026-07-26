---
id: feel-camera
type: functionality
title: Apply first-person camera feel
area: player
summary: Springs and camera rig produce recoil/land/ADS-responsive view bob and feel on top of the player capsule eye position.
status: implemented
verification: verified-from-source
user_facing: true
trigger: Every player update after movement integrates camera springs into ctx.camera.
updated: 2026-07-26
tags: [player, camera]
files: [src/player/camera.js, src/player/springs.js, src/player/index.js]
reads: []
writes: []
config: []
depends_on: [move-player]
related_memory: []
---

## In one sentence
Camera feel is a presentation layer on the movement rig — not a second physics body.

## Current behavior
Reads movement/health/ADS state; writes camera pose used by render and the separate viewmodel camera for the weapon scene.
