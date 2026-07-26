---
id: simulate-ragdolls
type: functionality
title: Simulate ragdoll deaths
area: physics
summary: Creates PBD ragdolls (optionally from a skinned skeleton) on actor death and steps them with the impulse rigid-body world.
status: implemented
verification: verified-from-source
user_facing: true
trigger: "actor:death event or explicit physics.createRagdoll / createRagdollFromSkeleton."
updated: 2026-07-26
tags: [physics, ai]
files: [src/physics/ragdoll.js, src/physics/rigidbody.js, src/physics/index.js, src/ai/index.js]
reads: []
writes: []
config: []
depends_on: [build-static-bvh]
related_memory: []
---

## In one sentence
Death leaves a physical body — AI emits `actor:death`, physics can own the ragdoll unless told to ignore death events.

## Current behavior
Also supports debris rigid bodies for FX. All stepped deterministically off `ctx.rng` at 120 Hz.
