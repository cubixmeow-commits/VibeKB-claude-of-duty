---
id: track-player-health
type: functionality
title: Track player health and damage
area: player
summary: "Applies incoming damage:dealt aimed at the local player, regenerates, emits damage:taken, and drives a low-health render pass."
status: implemented
verification: verified-from-source
user_facing: true
trigger: "Physics or AI emits damage:dealt with target player / isPlayer; Health.update runs each frame."
updated: 2026-07-26
tags: [player, combat]
files: [src/player/health.js, src/player/lowhealth.js, src/player/index.js]
reads: []
writes: []
config: []
depends_on: [move-player]
related_memory: [decision:damage-applied-by-target]
---

## In one sentence
Damage is applied by the target's listener — emitters must not also subtract health.

## Current behavior
Player sets `isPlayer = true`. Filters `damage:dealt` for self, applies Health.damage, emits `damage:taken` / `player:health`. Low-health post pass registers with render. Hitbox disabled when dead.
