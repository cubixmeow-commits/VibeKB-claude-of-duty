---
id: control-character-capsule
type: functionality
title: Control character capsules
area: physics
summary: Provides swept-capsule character controllers with step/slope handling used by the player (and available to AI).
status: implemented
verification: verified-from-source
user_facing: false
trigger: player/ai call physics.createCharacter and CharacterController.move each fixed step.
updated: 2026-07-26
tags: [physics, player]
files: [src/physics/character.js, src/physics/index.js]
reads: []
writes: []
config: []
depends_on: [build-static-bvh]
related_memory: []
---

## In one sentence
Locomotion asks to move; the capsule controller reports grounded state, blocked moves, and landing speed.

## Current behavior
Supports resize for crouch, teleport, ground surface name for footsteps/FX. Stepped at 120 Hz from `fixedUpdate`.
