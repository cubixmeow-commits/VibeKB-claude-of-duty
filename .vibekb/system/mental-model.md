---
id: mental-model
type: system
title: Mental model
summary: An Engine sequences eleven isolated subsystems that communicate only through a shared context and a small event bus; art and audio are code; tooling proves visual changes.
updated: 2026-07-26
---

## One paragraph

Think of OVERWATCH as a **mini game engine in the browser**: `Engine` owns time, input, scenes, and the frame graph order; each of the eleven subsystems owns one directory and is reached only via `ctx.get(id)`. Gameplay truth for hits lives in **physics**; weapons/AI **emit intents**; FX/audio/UI **present**. There is no asset pipeline and no backend — boot synthesizes the world, then the capture harness can freeze time to compare pixels.
