---
id: handoff
type: handoff
title: Current handoff
summary: VibeKB model for Claude of Duty is populated from source at d9b237b. Next agent should fix the viewmodel lighting mismatch or re-verify capture baselines — not refactor subsystems.
updated: 2026-07-26
verification_state: verified-from-source
---

## Current state
- Game is a Three.js r180 browser FPS with 11 isolated subsystems and procedural art/audio.
- VibeKB installed under `.vibekb/` with Cursor adapter `.cursor/rules/vibekb.mdc`.
- Model records functionality, systems, files, warnings, and two explainable diagrams.
- Static guide intended at `/docs` for GitHub Pages.

## Completed
- Official VibeKB 0.2.0 install + model population from source.
- Landmines documented: viewmodel over-bright rig, point-light permutation stalls, FX self-warm ordering.

## Verification
- Source-traced only in this session (no gameplay runtime, no Playwright captures executed here).
- Treat performance numbers and critic scores as **reported-by-developer** via README unless re-measured.

## Exact next recommended action
Retune the viewmodel light rig and weapon materials together (`src/render/index.js` + `src/weapons/materials.js`) so albedo no longer needs a ~3× crush, then prove neutrality/improvement with `tools/baseline.mjs` + `tools/imagediff.mjs` on weapon/ADS shots.
