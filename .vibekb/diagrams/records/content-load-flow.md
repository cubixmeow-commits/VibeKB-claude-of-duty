---
id: content-load-flow
type: diagram
title: Boot and frame sequencing
summary: From index.html through Engine init and prewarm into the per-frame fixed-step loop that ends in render.
diagram_type: startup-flow
group: runtime
svg: content-load-flow.svg
topology: content-load-flow.json
functionality: [boot-game, register-subsystems, prewarm-shaders, run-frame-loop, render-hdr-frame]
files: [index.html, src/main.js, src/core/engine.js, src/core/registry.js, src/core/prewarm.js, src/render/index.js]
status: implemented
verification: verified-from-source
provenance: traced from src/main.js and src/core/engine.js
last_verified: 2026-07-26
uncertainty: Exact wall-clock boot duration varies by GPU/driver and was not re-measured in this session.
updated: 2026-07-26
---

## What am I looking at?

The left-to-right path is **boot**. The lower loop is **one frame** after `engine.start()`.

## Why it matters

Every subsystem edit hangs off this sequence. If init order, prewarm, or the fixed-step loop changes, capture determinism and hitch behaviour change with it.

## What is uncertain

Timing numbers in README are developer-reported; this diagram only claims the control flow present in source.
