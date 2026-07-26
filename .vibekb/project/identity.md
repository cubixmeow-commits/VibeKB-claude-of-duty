---
id: identity
type: project
title: Claude of Duty (OVERWATCH)
one_liner: A browser first-person shooter with a custom engine of 11 subsystems, where every texture, mesh, animation, and sound is generated procedurally at load time.
summary: A WebGL2 / Three.js r180 first-person shooter whose visual and gameplay systems are built entirely from code — no art assets, no audio files, one runtime dependency (`three`).
updated: 2026-07-26
---

## What this software is

**Claude of Duty** (internal contract name **OVERWATCH**) is a browser FPS. The
player moves through a procedurally built ~120×120 m market street, fights AI
soldiers, and sees a modern HDR post stack — all from JavaScript modules under
`src/`.

It is for developers and agents studying how far a fleet of AI-authored
subsystems can push a Three.js FPS without external art.

## Scope

- **In scope:** local single-player combat loop, procedural world/materials/weapons/FX/audio, quality presets, deterministic capture tooling.
- **Out of scope:** multiplayer, accounts, servers, asset pipelines, monetization, native installers.

## What it is not

It is not a shipped Call of Duty competitor. The README's honest assessment and
adversarial critic scores document remaining visual gaps (hands, materials,
characters, GI, frame rate).
