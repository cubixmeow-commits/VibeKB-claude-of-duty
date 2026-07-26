---
id: request-flow
type: system
title: Runtime flow
summary: There is no HTTP request cycle — a boot path and a per-frame path, plus an optional capture handshake.
updated: 2026-07-26
---

## Boot path

Browser → `index.html` → `src/main.js` → `Engine.init` (topo-sorted subsystem init) → optional `prewarm` → `engine.start` → `__READY__` for harness.

## Frame path

`rAF`/`step` → input → fixed physics steps → update → lateUpdate → `render.render` → input end.

## Combat signal path

weapons/AI `weapon:fire` → ballistics/physics `bullet:impact` + `damage:dealt` → target applies damage → `damage:taken` → UI/audio/FX present.
