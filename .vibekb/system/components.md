---
id: components
type: system
title: Major components
summary: Eleven gameplay subsystems plus core (engine/registry/input/rng/config/prewarm) and a Node/Playwright tooling harness.
updated: 2026-07-26
---

## Core

| Component | Path | Role |
|---|---|---|
| Entry | `index.html`, `src/main.js` | Composition root |
| Engine | `src/core/engine.js` | Frame loop + shared context |
| Registry / events | `src/core/registry.js` | Dep sort + EventBus |
| Config / input / rng / prewarm | `src/core/*.js` | Cross-cutting services |

## Gameplay subsystems

render · materials · sky · world · physics · player · weapons · fx · ai · ui · audio

Each exports a class with `static id` / `static deps` from `src/<id>/index.js`.

## Tooling

`tools/*.mjs` — Vite + Playwright capture, baseline isolation, imagediff gate, profiling, playtest.
