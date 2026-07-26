---
id: move-player
type: functionality
title: Move the player character
area: player
summary: "A 120 Hz interruptible movement state machine drives stand/crouch/prone/sprint/tactical-sprint/slide/jump/fall/mantle/vault plus lean, colliding through the physics capsule controller."
status: implemented
verification: verified-from-source
user_facing: true
trigger: Player fixedUpdate/update while control is enabled and the player is not dead.
updated: 2026-07-26
tags: [player, movement]
files: [src/player/index.js, src/player/movement.js, src/player/mantle.js, src/player/tuning.js]
reads: []
writes: []
config: []
depends_on: [control-character-capsule, handle-pointer-input, run-frame-loop]
related_memory: []
---

## In one sentence
Movement owns locomotion state; physics owns the swept capsule that makes it collide.

## Current behavior
Emits `player:state`, `player:land`, `player:footstep`, `player:jump`, `player:mantle`. Mantle uses physics capsule sweeps for ledge detection. Fall damage applies through Health when landing speed exceeds thresholds.
