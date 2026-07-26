---
id: combat-signal-flow
type: diagram
title: Combat signal flow
summary: How a shot becomes impacts, damage, and presentation across weapons, physics, the target, FX, audio, and UI.
diagram_type: request-flow
group: runtime
svg: combat-signal-flow.svg
topology: combat-signal-flow.json
functionality: [fire-weapon, simulate-ballistics, penetrate-surfaces, track-player-health, spawn-combat-fx, synthesize-audio, render-hud]
files: [src/weapons/index.js, src/weapons/ballistics.js, src/physics/index.js, src/player/health.js, src/fx/index.js, src/audio/index.js, src/ui/index.js]
warnings: [viewmodel-light-rig-overbright]
status: implemented
verification: verified-from-source
provenance: traced from event emits/listeners in weapons, physics, player, fx, audio, ui
last_verified: 2026-07-26
uncertainty: Exact damage numbers and AI accuracy tuning were not runtime-verified.
updated: 2026-07-26
---

## What am I looking at?

A single combat chain: **intent (fire) → authority (physics) → target application → presentation**.

## Why it matters

Editing the wrong side of this chain causes double-damage, silent hits, or HUD lies. Presentation systems must not authorize hits.

## What is uncertain
Balance values and feel were not playtested in this session.
