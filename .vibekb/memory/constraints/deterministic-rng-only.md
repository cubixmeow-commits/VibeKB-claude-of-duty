---
id: deterministic-rng-only
type: constraint
title: No Math.random in gameplay or visuals
summary: Use ctx.rng or a fork so capture baselines can be bit-identical.
status: active
verification: verified-from-source
updated: 2026-07-26
functionality: [run-frame-loop, capture-deterministic-shots, build-static-bvh]
files: [ARCHITECTURE.md, src/core/rng.js, src/core/engine.js]
---

## Source
ARCHITECTURE.md hard rule #4. Engine seeds RNG from a fixed constant when `config.deterministic` is true (capture mode); otherwise seeds from Math.random once at construction.
