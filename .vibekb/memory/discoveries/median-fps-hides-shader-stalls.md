---
id: median-fps-hides-shader-stalls
type: discovery
title: Median frame time hid multi-second shader compile stalls
summary: Static-camera benches reported high FPS while real Retina gameplay hit 728–1236 ms frames from lazy WebGL program compiles.
verification: reported-by-developer
updated: 2026-07-26
functionality: [profile-gameplay, prewarm-shaders]
files: [README.md, tools/profile.mjs, src/core/prewarm.js]
changed_model: true
---

## Evidence
README performance section and comments in `src/core/prewarm.js`. Led to mandatory pre-warm and hitch-aware profiling.
