---
id: render-hud
type: functionality
title: Render the HUD and menus
area: presentation
summary: "Mounts a DOM/CSS HUD \u2014 crosshair, hitmarkers, damage indicators, health, ammo, compass, minimap, killfeed, prompts \u2014 and a pause menu tied to pointer-lock state."
status: implemented
verification: verified-from-source
user_facing: true
trigger: "UiSystem.init mounts into #ui; updates each frame from subsystem getters and events."
updated: 2026-07-26
tags: [ui]
files: [src/ui/index.js, src/ui/style.js, src/ui/crosshair.js, src/ui/hitmarkers.js, src/ui/damage.js, src/ui/health.js, src/ui/ammo.js, src/ui/compass.js, src/ui/minimap.js, src/ui/killfeed.js, src/ui/menu.js, src/ui/prompts.js]
reads: []
writes: []
config: []
depends_on: [fire-weapon, track-player-health, handle-pointer-input]
related_memory: [decision:damage-applied-by-target]
---

## In one sentence
UI is DOM on top of the WebGL canvas, driven by the same event vocabulary as audio/FX.

## Current behavior
Filters `damage:dealt` so player-targeted damage does not draw enemy hitmarkers. Minimap bakes asynchronously after a few frames. Pause opens when pointer lock is lost.
