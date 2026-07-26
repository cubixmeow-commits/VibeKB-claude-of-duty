---
id: render-physical-sky
type: functionality
title: Render physical sky and fog
area: look
summary: "Builds atmospheric scattering, time-of-day celestial bodies, PMREM env maps, volumetric fog and light shafts for IBL and backdrop."
status: implemented
verification: verified-from-source
user_facing: true
trigger: SkySystem.init/update after render+materials; env map consumed by render materials.
updated: 2026-07-26
tags: [sky, lighting]
files: [src/sky/index.js, src/sky/atmosphere.js, src/sky/celestial.js, src/sky/volumetrics.js, src/sky/clouds.js, src/sky/dome.js, src/sky/stars.js, src/render/env.js]
reads: []
writes: []
config: []
depends_on: [forge-procedural-materials, render-hdr-frame]
related_memory: []
---

## In one sentence
Sky is both backdrop and lighting — it feeds PMREM for material reflections.

## Current behavior
Volumetrics gated by quality. Indirect light remains an approximation (README: not real GI).
