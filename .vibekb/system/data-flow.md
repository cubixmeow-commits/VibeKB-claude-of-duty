---
id: data-flow
type: system
title: Data flow
summary: Almost all runtime state is in-memory on the Engine context; subsystems publish via getters and the EventBus; no network APIs in gameplay.
updated: 2026-07-26
---

## In-memory state

- `ctx.time`, `ctx.input`, `ctx.rng`, `ctx.config`
- World meshes / lights in `ctx.scene` and `ctx.viewScene`
- Physics BVH, characters, bodies, ragdolls
- Weapon ammo/ADS state, player health/movement, AI agents

## Events (canonical)

Documented in `ARCHITECTURE.md`: `weapon:*`, `bullet:*`, `damage:*`, `actor:death`, `player:*`, `explosion`, `resize`.

## Not present

No gameplay `fetch`, WebSocket, or backend. Tooling talks to a local Vite server only.
