---
id: handle-pointer-input
type: functionality
title: Handle pointer lock and controls
area: boot-engine
summary: "Binds keyboard/mouse to named actions, requests pointer lock on click, and exposes per-frame pressed/held/axis state to subsystems."
status: implemented
verification: verified-from-source
user_facing: true
trigger: User clicks the canvas or presses a bound key after Input.attach().
updated: 2026-07-26
tags: [input]
files: [src/core/input.js]
reads: []
writes: []
config: []
depends_on: []
related_memory: []
---

## In one sentence
`Input` translates DOM events into an action map used by player, weapons, and UI.

## Current behavior
WASD/arrows move; mouse look while pointer-locked; LMB fire, RMB ADS, R reload, Shift sprint, Ctrl crouch, Space jump, Q/E lean, Esc releases lock (UI treats as pause). Left-click requests pointer lock when unlocked.
