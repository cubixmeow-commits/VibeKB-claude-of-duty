---
id: synthesize-audio
type: functionality
title: Synthesize game audio
area: presentation
summary: "Builds a Web Audio graph after a user gesture and synthesizes weapons, foley, voice barks, ambience, HRTF spatialisation, convolution reverb, and occlusion \u2014 with zero audio files."
status: implemented
verification: verified-from-source
user_facing: true
trigger: First user gesture starts AudioContext; thereafter canonical game events drive voices.
updated: 2026-07-26
tags: [audio]
files: [src/audio/index.js, src/audio/dsp.js, src/audio/mixer.js, src/audio/spatial.js, src/audio/weapons.js, src/audio/foley.js, src/audio/ambience.js, src/audio/vox.js, src/audio/ir.js]
reads: []
writes: []
config: []
depends_on: [handle-pointer-input]
related_memory: []
---

## In one sentence
If it makes sound, it was synthesized — there are no audio assets in the repo.

## Current behavior
All public play methods are no-ops (never throws) before the graph exists. Uses physics probes for occlusion/space classification. Buses: weapons/ui/voice/ambience/etc.
