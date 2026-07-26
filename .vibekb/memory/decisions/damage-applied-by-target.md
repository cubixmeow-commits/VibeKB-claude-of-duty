---
id: damage-applied-by-target
type: decision
title: Damage is applied by the target listener
summary: Emitters send damage:dealt; the target applies health changes and may emit damage:taken — never both sides subtract.
status: active
verification: verified-from-source
updated: 2026-07-26
functionality: [track-player-health, spawn-drive-ai, render-hud, simulate-ballistics]
files: [ARCHITECTURE.md, src/player/index.js, src/player/health.js, src/ui/index.js, src/ai/index.js]
alternatives: [Emitter applies damage directly]
---

## Context
Double-application bugs are easy when AI, physics, and UI all see the same hit.

## Decision
Canonical rule in ARCHITECTURE.md: damage is applied by the target's listener. UI must filter player-targeted `damage:dealt` before hitmarkers.
