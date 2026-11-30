# The Golden Line + world-taste (read 30 Nov 2026)

Repos (both MIT, credit if reused): github.com/StarKnightt/golden-line (3D steam train ride, three.js on WebGPU,
~23k lines, zero image/model/audio files, built by Claude Sonnet Next in Claude Code) and
github.com/StarKnightt/world-taste (the art-direction skill it was built with). Found via an X post by @prasenx.
Looks genuinely film-grade (media/reel.webp).

## What made it good (the method, not the engine)
1. Short brief = the FEELING ("opening shot of a movie", "realism over cartoon", "beautiful in the first second") + a
   goal with a stop rule ("critic finds nothing major, or 5 rounds").
2. Declare block before code: WORLD / TIME / HERO SHOT / DIRECTION / CAMERA / dials REALISM, DENSITY, LIFE.
3. 2-3 REAL PHOTOS per shot (10-25 total), saved in refs/ with credits. Not other people's renders.
4. Observations file written BEFORE building (world-taste references/observations-example.md = the standard): per shot
   and per system, plain words + hex colours sampled from the photos + brightness ratios + proportions + what to avoid.
   Their own words: "the most important file behind that build". Match relationships (warm vs cool, light vs dark)
   before exact values.
5. A SEPARATE critic compares screenshots beside the real photos, lists what looks fake. Max 2 fix rounds per system,
   then change approach (no endless tweak loops).
6. Consistency by construction: one sun for every shadow; sky, haze, water reflection all call ONE atmosphere function,
   so far things fade into exactly the colour behind them. Shadows carry sky colour, never grey/black.
7. Short slop list (light, colour, surfaces, placement, motion, frame). Motion test: play at 0.25x.
8. Film rendered frame by frame from the live code, drawn at 4K and scaled to 1080p (kills shimmer), sound rendered
   offline from the same frames.

## Limits
- Needs WebGPU + NVIDIA GPU (built on RTX 4060; its capture tools refuse non-NVIDIA). A laptop with built-in graphics can't run its
  tools or real-time 3D at this level. Offline frame-by-frame on Iris Xe = untested.
- world-taste says itself: "Not for 2D UI, charts or flat illustration." Use the method, not the 3D engine.

## Other uses (beyond explainers)
- three.js websites (scroll sites, product pages): one shared atmosphere function, one sun, shadows tinted by sky,
  near/middle/far in every hero frame, ?cam=hero + ?hud=0 for clean recordings.
- Promo/launch films in code: "director" that picks the next shot early and cuts when ready; render frame by frame at
  2x and scale down; sound rendered offline from the same frames, levelled to -14 LUFS.
- Procedural sound with zero samples (Web Audio, impulses computed at load) - an option when no CC0 recording fits.
- Any AI build: brief = the feeling + a goal with a stop rule; separate critic vs real photos; max 2 fix rounds.
