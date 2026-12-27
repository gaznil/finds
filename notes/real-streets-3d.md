# Real streets in a browser 3D world (checked 28 December 2026)

**Short answer:** no tool copies a whole street exactly from phone photos into a light browser game. What works is a modelled kit of building parts on good materials, placed with OpenStreetMap.

## Take from
- [malparit-bcn](https://github.com/orbitaloop/malparit-bcn), MIT: `facade-kit.ts` (windows, balconies, shutters), `facade-ground.ts` (shop fronts, signs), `facade-material.ts` (`fRoom` = room behind glass, streaks, soot, repairs), `facade-textures.ts` (materials drawn at start), `facade-bake.ts` (cheap far version). Written for WebGL and GLSL: port it for WebGPU.
- three-fenestra (MIT): rooms behind windows. ez-tree (MIT): trees. three-gpu-baker (MIT): baked light. glTF-Transform and meshoptimizer: smaller models.
- One straight photo per building on a simple box, corrected for angle, is the best route when own photos exist.
- Loop: build, take a picture from the same spot, let a different model compare it with real photos, two rounds, then change the approach.

## Limits
- Scans (splats): heavy on laptop graphics, no clean collision, hard to relight. Spark draws them in WebGL only.
- Dense photo scanning in COLMAP, RealityScan desktop and TRELLIS need an NVIDIA card.
- Google Maps, Street View and 3D tiles: the terms forbid tracing, extracting and making 3D models, also for free projects.
- Avoid for reuse: Hunyuan3D (licence), openMVS (AGPL), SuGaR, free Tripo output, any repo without a licence. Free Meshy output needs credit (CC BY 4.0).
