---
id: forge-procedural-materials
type: functionality
title: Forge procedural PBR materials
area: look
summary: "GPU texture forge generates tiling PBR sets (concrete, brick, metal, wood, fabric, \u2026) with noise, Sobel normals, parallax, and triplanar helpers \u2014 no image files."
status: implemented
verification: verified-from-source
user_facing: true
trigger: MaterialSystem.init before world/weapons/sky consumers need the library.
updated: 2026-07-26
tags: [materials]
files: [src/materials/index.js, src/materials/generator.js, src/materials/library.js, src/materials/shader.js, src/materials/masks.js, src/materials/glsl/surfaces-arch.js, src/materials/glsl/surfaces-metal.js, src/materials/glsl/surfaces-ground.js, src/materials/glsl/surfaces-organic.js, src/materials/glsl/noise.js]
reads: []
writes: []
config: []
depends_on: [render-hdr-frame]
related_memory: [assumption:procedural-art-ceiling]
---

## In one sentence
Every surface is synthesized — the ceiling of code-made texture is a known visual limit.

## Current behavior
Shared library consumed by world and others. Respects anisotropy from quality preset. README notes close-range surfaces still read as procedural noise vs photographed reality.
