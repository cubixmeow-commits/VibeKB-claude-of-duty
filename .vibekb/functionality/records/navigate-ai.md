---
id: navigate-ai
type: functionality
title: Navigate AI on a nav grid
area: ai
summary: "Extracts a walkability grid and cover points from the physics BVH, then rations A* / string-pulling path solves per frame."
status: implemented
verification: verified-from-source
user_facing: false
trigger: Built during AiSystem.init (not on first gameplay frame); agents request paths during update.
updated: 2026-07-26
tags: [ai, navigation]
files: [src/ai/nav.js, src/ai/index.js, src/ai/agent.js]
reads: []
writes: []
config: []
depends_on: [build-static-bvh, build-market-street]
related_memory: []
---

## In one sentence
Navigation is derived from the same static world the player collides with — one source of truth.

## Current behavior
`pathsPerFrame` budget prevents AI from blowing the frame. Cover map scores peek positions for squad tactics.
