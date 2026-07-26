---
id: point-light-count-recompiles-shaders
type: warning
title: Changing visible point-light count recompiles shaders
summary: Three bakes visible point-light count into program keys — culling with visible=false causes multi-hundred-ms hitches.
severity: critical
verification: verified-from-source
updated: 2026-07-26
functionality: [stabilise-point-lights, prewarm-shaders, spawn-combat-fx]
files: [ARCHITECTURE.md, src/world/index.js, src/fx/lights.js]
---

## Landmine
Any new distance-culled point light must keep the visible count constant (intensity fade or ballast slots).

## Safe next action
When adding lights, extend `_stabiliseLightCount` budget or fade intensity like FX; profile program counts during lamp transitions.
