---
id: select-quality-preset
type: functionality
title: Select a quality preset
area: boot-engine
summary: "Maps low/medium/high/ultra presets to render-scale, shadows, TAA/GTAO/SSR/volumetrics, and particle/decal budgets that every subsystem must respect."
status: implemented
verification: verified-from-source
user_facing: false
trigger: "createConfig({ quality }) at boot, typically from ?q= URL param (default ultra)."
updated: 2026-07-26
tags: [config, quality]
files: [src/core/config.js]
reads: []
writes: []
config: []
depends_on: []
related_memory: []
---

## In one sentence
`config.q` is the single quality surface — subsystems must not exceed its budgets.

## Current behavior
Presets toggle expensive passes and set `particleBudget` / `decalBudget` / `shadowMapSize` / `cascades`. Capture uses the same path so shots are reproducible under a chosen preset.
