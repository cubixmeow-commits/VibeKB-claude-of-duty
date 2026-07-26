---
id: capture-deterministic-shots
type: functionality
title: Capture deterministic screenshots
area: tooling
summary: "Playwright harness boots Vite, waits for window.__READY__, applies named shots from src/dev/shots.js, and writes PNGs \u2014 with a lockstep mode for reproducibility."
status: implemented
verification: verified-from-source
user_facing: false
trigger: Developer runs node tools/capture.mjs or tools/baseline.mjs / shotset.mjs.
updated: 2026-07-26
tags: [tooling, qa]
files: [tools/capture.mjs, tools/baseline.mjs, tools/shotset.mjs, src/dev/shots.js, src/main.js, vite.config.js]
reads: []
writes: []
config: []
depends_on: [boot-game, prewarm-shaders]
related_memory: [discovery:shotset-was-not-reproducible]
---

## In one sentence
Screenshots are a first-class engine feature — not a manual PrintScreen workflow.

## Current behavior
`baseline.mjs` isolates each shot in a fresh page with a fixed frame budget (bit-identical across runs). `shotset.mjs` reuses one page (faster, leaky). Vite binds 127.0.0.1; `OW_NO_HMR=1` disables HMR during capture. These tools were not executed in this analysis session.
