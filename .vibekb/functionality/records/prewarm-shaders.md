---
id: prewarm-shaders
type: functionality
title: Pre-warm shader programs before play
area: boot-engine
summary: Compiles WebGL program permutations during boot so gameplay does not hitch on first draw; intended to be pixel-neutral versus the baseline gate.
status: implemented
verification: verified-from-source
user_facing: false
trigger: src/main.js awaits prewarm(engine) after init unless ?prewarm=0.
updated: 2026-07-26
tags: [performance, webgl]
files: [src/core/prewarm.js, src/main.js, src/world/index.js, src/ai/index.js, src/render/index.js, src/fx/index.js]
reads: []
writes: []
config: []
depends_on: [boot-game, render-hdr-frame, stabilise-point-lights]
related_memory: [discovery:median-fps-hides-shader-stalls, warning:fx-self-warms-after-light-count]
---

## In one sentence
Move shader compilation to boot so Retina gameplay does not stall for multi-second lazy compiles.

## Current behavior
Uses `renderer.compileAsync` plus subsystem `prewarmMaterials()` hooks (render/world/ai). `fx` is excluded and self-warms on frame 2 because its cache key depends on the settled visible light count. `RENDER_SHADOW_WARM` is deliberately false — measured non-pixel-neutral when driven from core.

## Evidence from source comments
Without pre-warm, profiling saw 86 programs compiling in play and 3.1–3.9 s stalls. README reports 0 shader compiles during play after the fix.
