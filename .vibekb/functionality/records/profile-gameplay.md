---
id: profile-gameplay
type: functionality
title: Profile real gameplay performance
area: tooling
summary: Runs a gameplay profiler at real device pixel ratio and reports frame-time distributions plus hitch attribution via per-frame WebGL program counts.
status: implemented
verification: verified-from-source
user_facing: false
trigger: Developer runs node tools/profile.mjs (and related perf tools).
updated: 2026-07-26
tags: [tooling, performance]
files: [tools/profile.mjs, tools/perf.mjs, tools/playtest.mjs]
reads: []
writes: []
config: []
depends_on: [boot-game]
related_memory: [discovery:median-fps-hides-shader-stalls]
---

## In one sentence
Median FPS lied — the profiler exists because multi-second shader stalls hid behind high static-camera averages.

## Current behavior
Attributes hitches to program compiles and other counters. Playtest script exercises movement/fire smoke. Not executed in this session.
