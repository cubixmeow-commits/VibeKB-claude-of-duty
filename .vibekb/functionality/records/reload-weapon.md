---
id: reload-weapon
type: functionality
title: Reload the current weapon
area: combat
summary: "Plays a phased reload clip, emits weapon:reload phase events, and restocks the magazine from reserve when the clip completes."
status: implemented
verification: verified-from-source
user_facing: true
trigger: Player presses reload (R) with reserve ammo and a non-full magazine.
updated: 2026-07-26
tags: [weapons]
files: [src/weapons/index.js, src/weapons/clips.js, src/weapons/viewmodel.js]
reads: []
writes: []
config: []
depends_on: [build-procedural-weapons]
related_memory: []
---

## In one sentence
Reload is a timeline of phases (`start`/`magout`/`magin`/`end`) other systems can hear.

## Current behavior
No-op if full or out of reserve. Audio and UI subscribe to phase events for foley and prompts.
