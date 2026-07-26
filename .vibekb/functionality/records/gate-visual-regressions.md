---
id: gate-visual-regressions
type: functionality
title: Gate visual regressions with imagediff
area: tooling
summary: Per-pixel PNG comparison exits non-zero if any pixel moved — the enforcement mechanism for optimization-must-not-change-the-image.
status: implemented
verification: verified-from-source
user_facing: false
trigger: Developer runs node tools/imagediff.mjs against baseline and candidate shot directories.
updated: 2026-07-26
tags: [tooling, qa]
files: [tools/imagediff.mjs, tools/baseline.mjs]
reads: []
writes: []
config: []
depends_on: [capture-deterministic-shots]
related_memory: [discovery:shotset-was-not-reproducible]
---

## In one sentence
If a change claims to be pixel-neutral, imagediff is the proof — not an assertion in prose.

## Current behavior
Used to prove pre-warm neutrality and optimization passes. Depends on reproducible baselines from `baseline.mjs`, not `shotset.mjs`.
