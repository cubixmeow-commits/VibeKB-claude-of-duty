---
id: composite-post-effects
type: functionality
title: Composite post-processing
area: rendering
summary: "Applies GTAO, TAA with YCoCg variance clipping, motion blur, bloom pyramid, EV100 metering, grade LUT, and AgX tonemap per quality flags."
status: implemented
verification: verified-from-source
user_facing: true
trigger: End of render graph after world and viewmodel targets are available.
updated: 2026-07-26
tags: [render, post]
files: [src/render/gtao.js, src/render/taa.js, src/render/motionblur.js, src/render/bloom.js, src/render/exposure.js, src/render/lut.js, src/render/composite.js, src/render/dof.js]
reads: []
writes: []
config: []
depends_on: [render-hdr-frame]
related_memory: []
---

## In one sentence
Post is a budgeted stack — low preset disables most of it; ultra enables the full path.

## Current behavior
ADS can engage DoF. Contact hardening / GTAO feed the composite. Deterministic capture resets temporal history when the shot API asks.
