---
id: intent
type: project
title: Why this software exists
summary: Prove that a AAA-aspiring browser FPS can be built with no art assets and a strict multi-agent ownership contract, while remaining offline and reproducible.
updated: 2026-07-26
---

## Intent

Match the *visual and tactile quality* of a modern Call of Duty inside the
browser, under hard constraints from `ARCHITECTURE.md`:

1. Directory ownership — agents never edit outside their subsystem.
2. No cross-subsystem imports — only `ctx.get(id)`.
3. No new npm dependencies beyond `three`.
4. No `Math.random()` in gameplay/visuals — use `ctx.rng`.
5. No per-frame allocations; dispose GPU resources.
6. `npm run build` and `tools/capture.mjs` must keep working.

## Must not become

- A generic Three.js demo dump or asset-store mashup.
- A networked game or service with secrets/backends.
- A system where subsystems import each other and destroy parallel ownership.
