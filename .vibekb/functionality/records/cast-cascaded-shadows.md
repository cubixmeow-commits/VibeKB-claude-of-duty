---
id: cast-cascaded-shadows
type: functionality
title: Cast cascaded shadow maps
area: rendering
summary: Renders CSM into a sampler2DArray with texel snapping and PCSS-style contact hardening for the sun key light.
status: implemented
verification: verified-from-source
user_facing: true
trigger: Each frame inside the render graph when shadows are enabled by the quality preset.
updated: 2026-07-26
tags: [render, shadows]
files: [src/render/csm.js, src/render/index.js]
reads: []
writes: []
config: []
depends_on: [render-hdr-frame]
related_memory: []
---

## In one sentence
Cascades use override materials — `mesh.castShadow` is ignored; `owNoShadow` is the only opt-out.

## Current behavior
AI off-screen LOD relies on `owNoShadow`. Cascade count/size come from `config.q`.
