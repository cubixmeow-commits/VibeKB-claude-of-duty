---
id: current-state
type: project
title: What it does right now
summary: Boots eleven subsystems, pre-warms shaders, locks the pointer, and runs a local FPS combat loop with procedural rendering, weapons, AI, HUD, and synthesized audio; quality still trails real CoD frames.
updated: 2026-07-26
---

## Working today (from source)

- **Boot:** `index.html` → `src/main.js` creates `Engine`, registers 11 systems, inits, prewarms, starts the loop.
- **Play loop:** WASD/mouse FPS controls, weapons (rifle/SMG/pistol), ballistics via physics, AI garrison with nav/cover, DOM HUD, Web Audio synthesis.
- **Visuals:** HDR pipeline with CSM, GTAO, TAA, bloom, AgX composite; procedural PBR materials; physical sky; market-street world.
- **Tooling:** Playwright capture (`tools/capture.mjs`, `baseline.mjs`), pixel gate (`imagediff.mjs`), profiler (`profile.mjs`).

## Honest gaps (documented in README / source comments)

- Viewmodel light rig ~20× world irradiance; weapon albedos are crushed to compensate (`src/weapons/materials.js`).
- Critic scores peaked ~5.05/10 vs real CoD; hands, materials, characters, GI remain weak.
- ~28–30 fps p50 at Retina after optimization; still heavy.
- AI garrison is skipped or constrained in deterministic capture mode unless forced.
