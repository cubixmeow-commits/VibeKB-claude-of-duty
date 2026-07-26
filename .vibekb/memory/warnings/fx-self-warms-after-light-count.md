---
id: fx-self-warms-after-light-count
type: warning
title: FX must self-warm after light count settles
summary: Calling fx.prewarmMaterials from core prewarm compiles the wrong permutation and can reintroduce first-shot hitches.
severity: high
verification: verified-from-source
updated: 2026-07-26
functionality: [prewarm-shaders, spawn-combat-fx, stabilise-point-lights]
files: [src/core/prewarm.js, src/fx/index.js]
---

## Landmine
Do not move FX into the core prewarm hook list. Measured: 12 programs / ~150 ms on the first trigger pull if warmed too early.

## Safe next action
Keep SELF_WARMING exclusion; if changing light settle timing, re-verify first-shot program counts.
