# Browser 3D games built fast with AI agents (researched 27 Dec 2026)

## Proven builds
- Sumiro: about 24 h, Opus 5.5 + Flux 3 Max + GPT Image + Tripo + Blender + three.js. Order: reference video (locks the look) -> rebuild world from its frames in Blender -> character -> playtest the prototype BEFORE adding more -> concept image per level -> build, play, fix loop. Readme: github.com/1anc6/Sumiro
- 23 games in 5 days (reddit r/aigamedev 1yqt1cv): 14 of 23 had to be rebuilt because they looked flat. One reference picture per game; scripted playtests with real input before release.
- Counter-example: github.com/gyctoghost-create/mullurkara-open-world. Real Kerala map (43 km2, OSM), but block people and cars. No licence file = ideas only, do not copy code. Lesson: small and beautiful beats big.

## Tools
- ThreeNative engine (MIT, created Aug 2026, young): three.js + WebGPU + Rapier physics, 37 templates incl. open-world (car, traffic, pedestrians), AI playtests, asset search MCP. Their figure on an Intel Gen12 laptop chip: 64 fps vs 53 plain three.js in a stress scene. Its Midway demo looked superb on Iris Xe but showed about 13 fps WHILE STILL LOADING (not a fair final number).
- majidmanzarpour/threejs-game-skills (MIT, 4k stars): 10 skills, director + graphics + QA.
- ch-bas/rocketbox-threejs (MIT): 115 realistic rigged humans, about 1.1 MB each at mid, lip-sync + face shapes, 25 clips. Clothes are mostly western. Clips have no run, dance or drive.
- hh-hang/three-player-controller (MIT), isaac-mason/navcat (MIT, walking paths), dgreenheck/ez-tree (MIT), met4citizen/TalkingHead (MIT, lip-sync).
- Claude-Code-Game-Studios (MIT, 44k stars): 49 agents, 75 skills. Too heavy for a 1-day build.
- "Game Forge": only match found is agent-game-forge, which is a 2D game IDE. Not useful for 3D.

## Free online play (Cloudflare docs, 27 Dec 2026)
- Durable Objects free: 100,000 requests/day; 20 incoming WebSocket messages = 1 request; outgoing free.
- Realtime voice: first 1,000 GB/month free, then $0.05/GB.
- Netlify free: a well-known demo (kuro-hana) was offline for hitting usage limits.

## Real places in a browser game (checked 27 Dec 2026)
- Google Maps / 3D Tiles / Street View: terms forbid tracing, making models from it, storing it or using it offline (terms 3.2.3). Google's coverage table shows no Maps 3D for India; whether its 3D mesh covers a given Indian town was not confirmed.
- OpenStreetMap (ODbL, credit needed) is the legal route. World Explorer (github.com/axieyangb/world-explorer, MIT) builds any place from it, with walking, driving and traffic. On Iris Xe at an Indian town: about 7 fps on foot, plain at street level.
- Godot only, useless for three.js: Terrain3D, godot_voxel. Browser versions exist for Jolt (JoltPhysics.js), Recast (recast-navigation-js) and Effekseer. three.quarks = particles made for three.js.
- gamedev-skills/awesome-gamedev-agent-skills (Apache-2.0, 18k stars): 82 skills over 12 engines, only 3 for three.js + 1 browser playtest. Install a few, not all.

## Multi-model workflow + visual terms (added 27 Dec 2026)
- Full method: github.com/gaznil/average-sunday, docs/WORKFLOW.md and docs/LOOK.md. Equal leads, one graphics-chip user at a time, one finished corner before the rest, photo overlay check, bake static light.
- "Say these 12 words" reels (jet, rally, pirate): the terms are real techniques. LOOK.md maps each to live play or film mode.
- OpenAI "Building games with Astra": concept images first, named test scenes, state counters on window, Playwright.
- ThreeNative on Iris Xe: its own notes give 25 ms GPU at 1080p medium in one kit. A second GPU job turned 58 ms into 158 ms.
- Dead ends: Reddit blocks Firecrawl, Playwright (captcha) and Agent Reach without login. hyw007726/multi-agent-orchestrator-skill (MIT, 6 stars, quiet since May 2026) not needed.
