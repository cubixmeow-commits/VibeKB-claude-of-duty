---
id: constraints
type: project
title: Boundaries and constraints
summary: Hard engine-contract rules: subsystem ownership, no cross-imports, three-only dependency, deterministic RNG, allocation discipline, and capture reproducibility.
updated: 2026-07-26
---

## Hard constraints (from ARCHITECTURE.md)

- Own your directory; never edit others.
- Never import another subsystem's module — use `ctx.get`.
- `three` only; no CDN art/audio/models.
- Deterministic randomness via `ctx.rng` / forks.
- Preallocate; dispose GPU objects.
- Keep capture harness green.

## Soft constraints

- Quality presets in `src/core/config.js` gate expensive passes.
- Point-light visible count is a shader permutation key — must stay stable (`world._stabiliseLightCount`, `fx` intensity fade).
- Pre-warm must stay pixel-neutral vs `tools/baseline.mjs` + `imagediff.mjs`.
