---
id: aim-down-sights
type: functionality
title: Aim down sights
area: combat
summary: "Blends the viewmodel and FOV into an ADS pose, scales sensitivity, and can engage the render ADS depth-of-field path while sights are up."
status: implemented
verification: verified-from-source
user_facing: true
trigger: "Player holds RMB / ads action while not sliding, mantling, or dead."
updated: 2026-07-26
tags: [weapons, ads]
files: [src/weapons/viewmodel.js, src/weapons/index.js, src/player/index.js, src/core/config.js, src/render/dof.js]
reads: []
writes: []
config: []
depends_on: [build-procedural-weapons, feel-camera]
related_memory: []
---

## In one sentence
ADS is a shared pose signal — weapons animate it, player gates it, render may blur backgrounds.

## Current behavior
`adsProgress` 0..1 drives viewmodel and FOV (`adsFovScale`). Player publishes `ads` on `player:state`. Optic geometry carefully budgets aperture so ADS does not read as a drainpipe (documented in parts/models).
