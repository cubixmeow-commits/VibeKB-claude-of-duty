---
id: stabilise-point-lights
type: functionality
title: Keep visible point-light count stable
area: world
summary: Parks ballast lights and/or zeros intensity without toggling visibility so Three.js does not recompile every lit material when lamps cull.
status: implemented
verification: verified-from-source
user_facing: false
trigger: World lateUpdate calls _stabiliseLightCount; FX fades intensity instead of visible=false.
updated: 2026-07-26
tags: [performance, lighting]
files: [src/world/index.js, src/fx/lights.js, src/render/index.js, ARCHITECTURE.md]
reads: []
writes: []
config: []
depends_on: [build-market-street, render-hdr-frame]
related_memory: [warning:point-light-count-recompiles-shaders, warning:fx-self-warms-after-light-count]
---

## In one sentence
Visible point-light count is a shader permutation key — changing it mid-play causes multi-hundred-ms stalls.

## Current behavior
World mirrors the renderer fade test because cull runs after `lateUpdate`. FX drives intensity to 0 while leaving `visible` true. Measured: +33–36 programs and 640–900 ms when a lamp crosses its radius incorrectly.
