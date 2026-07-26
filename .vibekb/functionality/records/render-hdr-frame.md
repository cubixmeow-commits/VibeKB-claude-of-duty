---
id: render-hdr-frame
type: functionality
title: Render an HDR frame
area: rendering
summary: "Owns WebGLRenderer and the frame graph: prepass, shadows, forward/world, viewmodel, TAA, motion blur, bloom, exposure, and AgX composite."
status: implemented
verification: verified-from-source
user_facing: true
trigger: Engine calls renderSystem.render(ctx) once per frame after lateUpdate.
updated: 2026-07-26
tags: [render]
files: [src/render/index.js, src/render/prepass.js, src/render/composite.js, src/render/exposure.js, src/render/bloom.js, src/render/taa.js, src/render/motionblur.js, src/render/gtao.js, src/render/ssr.js, src/render/lut.js]
reads: []
writes: []
config: []
depends_on: [select-quality-preset, run-frame-loop]
related_memory: []
---

## In one sentence
Render is the only subsystem that draws — others register meshes, lights, and optional passes.

## Current behavior
Exposes `renderer`, `registerPass`, `addLight`, `requestEnvMap`, depth/velocity textures, `screenSize`. Honors `userData.owNoPrepass` / `owNoShadow`. Quality flags gate expensive passes.
