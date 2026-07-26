---
id: spawn-drive-ai
type: functionality
title: Spawn and drive enemy AI
area: ai
summary: "Builds skinned procedural soldiers with perception, state machines, weapons, hit zones, and squad behaviours, emitting combat events into the shared bus."
status: implemented
verification: verified-from-source
user_facing: true
trigger: AiSystem.init builds materials/nav; populate/spawn places agents (skipped or reduced under deterministic capture unless forced).
updated: 2026-07-26
tags: [ai]
files: [src/ai/index.js, src/ai/agent.js, src/ai/soldier.js, src/ai/squad.js, src/ai/animator.js, src/ai/weapon.js, src/ai/rig.js, src/ai/parts.js, src/ai/textures.js]
reads: []
writes: []
config: []
depends_on: [navigate-ai, build-market-street, simulate-ragdolls]
related_memory: [assumption:ai-garrison-in-capture-mode]
---

## In one sentence
Enemies are full agents on the event bus — they shoot with the same event types as the player.

## Current behavior
Emits `weapon:fire`, `bullet:tracer`, `damage:dealt`, `actor:death`. LOD drops animation rate and `owNoShadow` when irrelevant. Characters still read as mannequins at distance (README). Capture mode may not populate the garrison by default (`forcePopulate` exists).
