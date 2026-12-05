# Creator skill packs and guides - full audit (5 Dec 2026)

Skill packs and guides shared by motion / short-form creators. Every file read; every rule, number, style and
method kept here - nothing dropped. Where a rule clashes with another style, it is still kept, with a "fits" note.
Full packs are kept locally in `packs/` (git-ignored: third-party, licences unclear). Fonts in story-reel-animator are OFL.

Contents: A. How they are built as skills - B. Motion and editing method - C. Sound - D. Story and script -
E. Performance audit - F. Drawing in code - G. Styles, in full - H. Per-pack notes - I. Where rules clash

---

## A. How they are built as skills (patterns to copy into our own skills)

1. **Description = trigger list.** Name the job, then many real phrases the user says ("start motion design",
   "a video for", "make this sound human", "why did these do better"), plus "even if they never say X".
   Also say when NOT to use it (story-audit: "Do NOT use for a single video").
2. **"Files to read" table**: when you are doing X -> read file Y. Keeps SKILL.md short; references load on demand
   ("Read style-rules.md at Step 4", "Read diagnostic-passes.md before Step 5, every time").
3. **Precedence line**: "What the user says in chat wins over this file. Where the user is silent, follow this file."
4. **Numbered steps, each with a GATE**: show the result, ask one question; never run into the next step without
   the gate passed. The cheapest step (storyboard / script / 10 s test) is gated hardest.
5. **Status line on every message** (`skill · Brand · Step 3/7` + done/next ticks), divider, tables over
   paragraphs, one bold CTA as the last line. The user never wonders what happens next. Never suggest switching tools.
6. **Defaults block**: what to do when the user says nothing (size, fps, length, captions, voice). Ask only what blocks work.
7. **Prerequisite stop**: if a required tool/connector is missing, say so plainly and stop - never fake data.
8. **Cost gate**: state the count and credits before spending ("14 of 22 not analysed = 14 credits. All, or top
   and bottom 5?"). Offer the cheaper legit option. Paid tools generate only when asked.
9. **Setup script**: installs only what's missing, renders one test frame, tells the user exactly what to install
   (dependency table with tick/cross + one-line install command).
10. **Troubleshooting table** symptom -> cause -> fix, every row "happened once" (pynk pitfalls: 30 rows).
11. **Honesty rules built in**: "be honest about what you checked: stills aren't playback"; "give an honest % of
    how close, do not round up"; "if nothing survived, say nothing survived"; "tell me anything weaker than planned".
12. **Two modes** where the job splits (humanscope: Mode A before drafting / Mode B audit; draft + new piece = B then A).
13. **Scope limits section**: say where the method does NOT apply instead of forcing it.
14. **Notes rounds**: back up before each round, apply every note, re-check stills, report in plain words, save a
    new version, never delete the user's files.
15. **Above-board section**: brands/permission (spec ads end "Spec ad. Not affiliated with <brand>."), licensed
    assets only, true claims only, privacy (remove personal data, consent).
16. **Deterministic engine contract**: `window.renderAt(t)`, `window.TOTAL`, `window.ready`, `window.EVENTS`,
    `?t=` for a still, `?scale=2` for 4K; randomness only from a seeded function; motion only from t.
17. **Self-contained renderer**: serves its own folder, own Chrome port + profile per run, re-run skips finished
    frames after a crash, `--alpha` ProRes 4444 for transparent overlays, `--gpu` for WebGL.
18. **Project scaffold**: `<Brand>/assets, sounds, out` or `new_project.py <name>` -> index.html, story.js, vo/, audio/, out/.
19. **Delivery note**: file path, length, resolution, key-frame sheet, what was not verified, optional post caption
    (title | English title, one quoted line, "tag someone who...", 3-5 hashtags).
20. **Brief template** (Sam John): element type, visual system, closest reference, entry motion, spring, sound,
    context, duration, extra -> forces every brief to be specific; "if you can't point to a page, the brief isn't ready".

## B. Motion and editing method

**Process**
- Brief (product, audience, length, plays where, voiceover, tone) -> assets (inventory: ok / too small / missing)
  -> ENDING decided first (design backwards from what the viewer does next) -> numbered storyboard stills (#, time,
  shot, moves, becomes) -> build -> stills contact sheet -> render + key-frame sheet -> sound.
- Storyboard checklist asked to the user: every shot transforms into the next? subject dead centre? something
  always moving? fast then slow? brand font, short lines, sentence case?
- **10-second test before any full build** (one character/set/change, captions on): style fixes cost minutes there,
  an afternoon on 90 s.
- Review as a motion designer: check each transition at 3-4 points, not just holds. Compare against real life
  (wrong shape, left/right, parts passing through each other). Fix what the rules flag BEFORE showing anyone.
- All beat times in one block at the top of the page -> a re-time is a one-line edit; sound follows via EVENTS.
- Sound only after picture lock. 1-2 heavy renders at a time; test at 1080 before 4K. Watch around each cut before delivering.

**Variety**
- "Each example in a series should feel different (different camera grammar, different look), not the same move again."
- "The style is fixed. Only the story, cast, sets and palette change." / "Do not reuse a cast or a set from one
  story in the next, or the videos will look mass produced."
- Plan variety on paper: effects inventory (each effect, count, shots, role), density map per 3-6 s (HIGH 4+ /
  MED 2-3 / LOW 1), energy arc (Act 1 explosive, Act 2 controlled with signature moments, Act 3 resolved).
- Contrast drives impact: alternate high and low density (slow-mo after a speed ramp hits harder).
- One named SIGNATURE moment minimum (1 for 5-10 s, 1-2 for 10-20 s, 2-3 for 20-30 s).
- Transitions are shots. Energy must resolve. Specificity over vagueness ("rotates 15-20 deg clockwise", "20-25% speed").
- Duration calibration: 5-10 s = 4-7 shots; 10-20 s = 8-14; 20-30 s = 12-20; default 15-20 s.
- Hook in the first second: brand colour filling the frame, logo flying in, or a character mid-action.
- A short ad = one journey in 5-10 beats, one beat per VO line (app: open -> content -> browse -> choose -> use ->
  brand; marketplace: post -> found -> apply -> matched -> hired -> logo).

**Transitions**
- Every shot change transforms: the outgoing key object grows to fill frame and BECOMES the next shot
  (circle <-> square <-> rounded square). Flood the growing shape with the next bg colour first, then ease the next
  shot in 93% -> 100%. ~8% squash one pose before it grows.
- Logo constructions mechanical and satisfying: pieces hold a beat, rotate together on the spot, then move; parts
  round a ring at one shared speed, evenly spaced; curves keep their curvature; a stroke can become a card bg in
  one move. Things that should appear together do.
- Orbit swap at the edge-on frame (invisible). Camera locked on a card while the world loads, then backwards
  through a gap in a grid (card same size in frame, tiles arrive from the edges, it slots in).
- Effect vocabulary (from the Seedance reference): speed ramp in/out, slow-mo 15-25%, mirror/symmetry, white bloom
  flash entry, digital zoom punch / pump / pull-out, camera shake, whip pan exit, multi-exposure clone, frame
  rotation 15-20 deg, rack focus, motion blur as transition, zoom-whip/blur-whip 4-6 frames, cross-dissolve 0.4 s
  (offset faces to avoid ghosting).

**Camera**
- One continuous camera; fast first, then slow for longer (exponential ease-out on the opening pull-back), then gentle pushes.
- Direction never reverses (<=90 deg turns); let a slow drift ARRIVE flat instead of stopping and turning back.
- One continuous curve per move - a join between two paths shows as a kink.
- Change angle on long moves (high-left -> high-right while scrolling). Never a dead static moment.
- End card perfectly centred, no drift; centre logos by visible bounding box. Leave room top for headlines + safe zones.
- Depth layers bg 0.6-0.85, subject 1, fg 1.15-1.4; push z 1.0 -> 1.15 per shot or drift 20-60 px.
- Shallow depth of field; one light source for product/3D. Cartoon: push-ins, drifts, orbits, punch-ins on reveals,
  clamp so it never shows past the set edge.

**Pace and rhythm**
- First drafts are almost always too fast: slow fast flips ~50% if anyone squints.
- Cartoon pace: picture changes ~every 2.3 s, something new ~every 1 s, motion in >=95% of frames.
- Story reel: shots ~2-3.5 s, one per phrase, cut on narration pauses.
- Shot cycle: close-up, wide, prop insert, reaction; never the same framing twice; reacting second character in
  >=25% of shots. Five shot types: wide set, medium character, hands close-up (hands carry emotion), top-down
  object, text insert. First shot already moving and emotional; last shot calls back to the first.
- Time jumps: day -> dusk on the same set, same character greyer/with glasses, a calendar page flip.
- Every clause: who/what + expression + body action + camera move; can't be acted out -> rewrite it.
- Every noun gets a visual. Life always in the background (smoke, embers, birds, water, flags, crowd, dust).
- Acting (cartoon): pose changes snap in one frame and overshoot on a spring; faces change every 0.3-0.8 s;
  calm = slow breathing + blink; smug = chin up, head cocked, silent chuckle; shock = head back, recoil, hands fly
  off what they hold; anger = fist up, head forward, chest heaving; grief = head down, shoulders drop, slow.
- Acting (soft story): front-facing puppets, blinks, small tilts, eyes look, gentle smiles, 2-6 px sway; avoid
  side-view walking and lip-sync.

**Text on screen**
- Word by word: blurred -> sharp with small rise, 0.06-0.09 s stagger, leaves the same way; no hard reveal edge,
  letter fades, bounce or scale pop. Card titles roll (old up, new from below) behind a soft top/bottom fade.
- Brand font (e.g. Poppins SemiBold), tracking ~-3%, sentence case, short, full stop. One payoff phrase in the brand
  gradient only on dark. Subtle gradient: solid top half fading to mid grey at the bottom.
- Keep text away from moving things and off backgrounds it disappears on. End-card tagline/URL a third to half the
  wordmark size, low, centred. Search box typing the URL with a caret = honest CTA.
- Story captions: bottom third (~1470 px top), max 2 lines, words light up as spoken, rest waits at 30%; quotes in
  italic; faces/hands/prop above ~1400 px; title card calm area ~430-560 px.
- Cartoon captions: bold rounded yellow #ffe21a, dark outline, lower middle, 1-3 words, each chunk dim for 3 frames
  then full; ~1.1 s per chunk with no voice.
- Text hooks (Kallaway): subject repeater + pain reminder / dream outcome / future state change; specific numbers
  ("22 days", "$2,700"); power words (1-3 word "heat-seeking" phrases); easy font (system font if unsure); top
  middle; max 2 lines (3 only with premium type and size hierarchy); break where the phrase breaks; no punctuation
  except quotes/parentheses (parentheses isolate power words); no "and/or/but/therefore" (use &); hold for the whole
  first sentence.

**UI motion (Sam John, Apple-feel)**
- The four feelings: weighted not floaty, confident not eager, tactile not graphic, quiet not loud.
- The animation IS the feedback. Test: cut to the final state - if nothing feels broken, you're over-animating.
- 8 rules: spring physics not linear; scale + opacity together (85-92% -> 100%, same end frame); stagger never
  parallel; anchor bottom/centre; shadows scale with motion; 1.5-3 px blur during the fastest part; bounce small
  (3-8%); exit faster than entry.
- Springs: standard 180/20/1 (~600 ms, 5%), soft pop 260/22/1.1 (~450 ms), heavy settle 140/24/1.3 (~800 ms);
  exit cubic-bezier(0.32,0,0.67,0) ~300 ms.
- Durations: chip 450/250, card 600/350, modal 800/400, icon 500/250, text 400 per line + 80 ms stagger,
  progress 1200-1800 ms ease-out no bounce, island morph 550 ms scale + corner radius together.
- Stagger: 2-3 items 100 ms, grid 70 ms, list 50 ms, panels 120-150 ms.
- "Enter from below" preset: y +40 -> 0, scale 88 -> 100 on the spring, opacity eased done by frame 12 of 18,
  shadow distance 5 -> 15 and softness 8 -> 25 linked to y; anchor bottom-centre first.
- Anti-patterns: linear ease, visible bounce, all at once, corner anchor, faster entry than exit, same easing on
  every property, rotation as primary motion, hard 2 px shadows, #000 text on white, saturated primaries,
  symmetrical glows, flat backgrounds, mixed materials, Helvetica/Roboto/Arial.
- Fix table: generic -> smaller bounce, longer entry, more stagger; twitchy -> lower stiffness, more damping;
  cheap -> soft glow, softer shadow, check material; sound annoying -> -6 dB, remove a layer, check sync;
  not Apple -> smaller bounce, more stagger, softer shadows.
- AE spring expression (amp 0.05, freq 2.0, decay 6.0) and stagger expression `valueAtTime(time - (index-1)*0.08)`;
  Fusion: overshoot keyframe at frame 14 of 18 +5%, start bias +0.3, end bias -0.2, pivot (0.5,0.1) for bottom anchor.

**Real UI and assets**
- Real screenshots or faithful rebuilds, cleaned (grey placeholder over profile pics, no personal apps/badges, right
  state). Rebuild anything close to camera as vector. Overlay icons as their own hi-res panel before a push-in.
- Never crop a logo from a screenshot or draw one from memory. Physical products: reference from every angle.
- Phones: black glass, thin bezel, framed depth slices, dynamic island, faint sliding glass reflection; skip side buttons.
- Brand illustration systems: cut characters out and puppet them; redraw objects as shapes.

## C. Sound

- Sync from code: `window.EVENTS` from the same timing constants (incl. derived beats); cues name events (+offset);
  mixer prints each cue's offset (over one frame = bug); posterised animation snaps to its pose grid.
- Cue fields: align peak | start | end; pitch for repeats (rising ratchet 0.90 -> 1.30); lp/hp; dur; pan; beds with
  fades and an envelope that lifts into the reveal.
- Layering: 2-4 quiet beds (tonal pad in one key, filtered air, quiet tech texture); whooshes -26 to -33 dB under
  every movement; hits/pops on top; second riser + low sub under the final reveal. SFX stem ~-20 LUFS, peaks < -2
  dBFS, music 8-10 dB under SFX. Check loudness + waveform picture for dead gaps.
- Whooshes only for movement; cuts/morphs get pop/tick/soft hit. No dings, bells, typing, hums; never one sample
  twice identically. Map sound to meaning (pieces landing = tonal clicks, card opening = slide-appear, app into icon
  = mechanical suction, pulses = soft low drum, reveal = riser + swell + low hit).
- Sam John library: soft tactile pop 0.8-1.2 kHz 80 ms (entries); glass tick 2.5-4 kHz 60 ms (toggles); whoosh
  200 Hz-6 kHz sweep 200-350 ms at -18 dB (big moves); sub bump 40-80 Hz 120 ms (under hero pops); confirmation
  chime C5+G5+C6 600 ms (success only, rare); friction drag 200-500 Hz sustained, pitch with velocity (sliders).
  Hero = sub + pop + whoosh within 40 ms; standard = one layer; most micro moments silent; -12 to -24 dB; dry pops;
  HP <30 Hz, LP >12 kHz. Peak at SETTLE (enter: overshoot contact; settle: final rest; exit: 30% in; toggle:
  midpoint; progress: 100%). No trailer risers/impacts, no sound before the visual lands.
- Cartoon: one effect per event (whoosh on whip, sting on shock, hit under impact, chime on reveal), peak on the
  impact frame, ~8 per 10 s, all under the voice.
- Story reel: one clean VO take, bed ~20 dB under voice (ducks more under speech, default -21 dB), 1-2 quiet SFX on
  key actions (-8 to -14 dB), final -15 LUFS; bed never drops to silence. Never stitch sentences from different TTS
  takes; script match below ~0.8 -> regenerate the whole take.
- TTS slowing: tempo ~0.88 pitch kept, pauses ~0.25 s, dead gaps after "..." capped 0.6-0.8 s, every pause numbered.
- VO pace: ~2.2 words/s for ads (10 s ~ 18-22 words, last 2 s end card); ~2 words/s story narration; ~3.5 words/s
  cartoon (60 s ~ 210 words). Delivery notes + an alternative angle; re-time the page to the real take.
- Voice: slow warm mature narrator in the story's language; ElevenLabs v4 ignores speed (slow it after).
- Music prompts: exact length, BPM from on-screen rhythm (0.62 s pulses -> 97 BPM), Intro/Build/Drop/Outro so the
  drop lands on the reveal; 2-3 options (clean tech pop / future garage / synthwave style lines); check licence.
  Story bed prompt: "soft, slow, warm Indian acoustic underscore, veena and piano, gentle tanpura drone, no
  percussion, no vocals". Procedural bed: drone + soft pad + sparse plucked pentatonic + room reverb (warm/night/bright).

## D. Story and script

**humanscope (StoryScope, COLM 2026)** - the AI fingerprint is the SHAPE, not the words.
- Rewriting prose moved detection 95.5 -> 93.9; structure-only still 93.2. Never fix a structural tell by rewording.
- Aim for the HUMAN RATE (dispersed), not the opposite of AI.
- Mode A: 10-decision structure sheet, choice + one-line reason each, even for the common option; break only 3-4.
  Timeline jumps 2.12 vs 2.40/5; no subplots 79% vs 57% (parallel subplot 21% vs 42%); ending by protagonist choice
  69% vs 46%; internal-acceptance ending 47% vs 27%; narrator states the moral 77% vs 52%; emotion via body 81% vs
  38% / plain named 8% vs 29%; lead introduced by description 52% vs 30%; vague echo 72% vs 50% / named 24% vs 47%;
  reader address 0.07 vs 0.28 (fourth wall 0.39 vs 0.67); morally ambivalent lead 38% vs 59%; smell 82% vs 57%.
- While drafting: sometimes just say the feeling; cut the closing line (and check the one before) that explains.
- Mode B: score all 30 with the line that proves each, count AI-leaning (diagnostic, never "93% AI"), split
  structural vs cosmetic, fix only the structural ones the user picks, shown as decisions not diffs.
- 30 features in 7 groups: thematic over-determination; sensory/embodied performance (setting mirrors mood);
  structural streamlining (unbroken causal chain, opening = described room, ending = realisation, investment before
  danger); intertextual richness (name the real thing; mix named + implicit); reader engagement; temporal complexity
  (revelation forcing a reread, nonlinear delay, flashback intensity - human is still mostly linear, 2.40/5);
  narrative diversity (more locations, more dialogue, parallel subplot, ambivalent lead, named feelings).
- Model tells: Claude restraint, flattest escalation, uniform voice, quiet endings, epilogues, avoids dreams,
  reveres convention 62%; GPT gossip/rumour 64%, looking back decades, ensembles, subverts 41%, partial
  reconciliations; Gemini bleak 88%, tidy long denouements, expanding social circle, direct dialogue, siege/ordeal,
  flashbacks; DeepSeek front-loads context, loud narrator, behavioural emotion, even backstory, atmosphere over
  plot, stories inside stories; Kimi in medias res, mid-action entries. Human: characters via dialogue, single
  focal character, back-loaded revelations, genre crossing. Model guess = a lean (68.4 F1).
- Scope: strongest on ~4,750-word stories; reels/captions take only moral, emotion delivery, named references;
  explainers drop the moral rule; short scripts may have no subplot and that's fine.

**Story shapes**
- Warm story reel: one everyday object as title -> open on a ritual -> quiet sacrifice shown by one detail, never
  explained -> optional secret understood later -> time jump -> role reversal -> 1-5 word payoff line in quotes ->
  end card = opening image + title. Never a moral. Length table: 15 s = 3 lines (15-20 Malayalam words), 20 s = 4,
  30 s = 5-6, 60 s = 9-12, 90 s = 14-18; ~11-13 Malayalam characters/s. Show script + translation + one shot idea per
  line before spending credits.
- Viral cartoon true story: open mid worst/strangest moment, present tense, one line -> who, want, turn, twist, one
  closing line. Shapes: crazy act for an unexpected reason; whole town did something shocking; ordinary -> legend;
  huge result from a small act; smart person's dumb mistake / creator destroyed by creation. Titles: "He [did X] for
  [Y]", "How [someone] [outcome]", "Why millions [react] to [thing]", "The [superlative person]'s [opposite]
  mistake" - give 3. Steal the shape, never the story. Check every fact. Works for founder/client stories too.
  Growth: post daily for 2 weeks, double down with 3 more in the winning shape, thumbnail = one big word over the face.
- Kallaway formats: hero's journey, personal epiphany (proof first), day in the life, personal update, episodic show,
  hypothetical, case study ("X achieved Y in Z way"), live build.
- Kallaway principles: curiosity from contrast vs expectation (pain they care about -> common belief -> your
  contrarian reality -> why it's better -> one quick proof); speed to value (~5 s); value density; clarity first.
- Sentences: short, one idea each, one precise sensory detail over three adjectives, real family words, "..." for breaths.

## E. Performance audit (method works on any data, e.g. our own Instagram insights)

- One finding with hard evidence. Recency guard: hold out the last 14 days, name them.
- Split by outlier score vs the account's own average (winners top third or >=2.5x, losers bottom third or
  <=1.2x, >=3 each, else too thin). Pull more than you think: 6-video patterns dissolve at 15.
- Compare spoken hook, first 45 words, escalation beat, reward-line position, CTA (from transcripts, not summaries).
- Seven passes: frame verb (transformation > task > capability); identity noun (+ burnout); concrete payload by
  ~word 25-30; escalation = new capability vs bigger adjective; reward line earned after the demo vs spent early;
  opening load (>15 words/sentence loses); proof specificity.
- Controlled pairs (match 5+ of 7, differ 2x+) lead the report; inverse pairs = distribution luck.
- Kill your own finding (outlier, topic, time cluster); report only at >=80% in both buckets; "nothing survived" is valid.
- Report: finding, counts, why it works, swap list in their own words, what didn't matter, confidence, next cheap test.
- Usually noise: hashtags, posting time, length within 15 s, CTA keyword, emoji, thumbnail colour on shorts.

## F. Drawing in code (TOON + story-reel-animator)

- Python writes SVG -> rsvg-convert -> Pillow/numpy -> ffmpeg; or Chrome `renderAt` -> ffmpeg. 1080x1920, 30 fps.
- Time every word first (Whisper/STT; without STT, split audio at pauses and estimate), hang shots, actions and captions on word times.
- Ink = filled variable-width polygon from points (Catmull-Rom, pressure, taper, wobble); never SVG stroke.
- Reusable kit written once: ink, ticks, dash rows, fur, cracks, masonry, scrolls, medallions, fingers, teeth, lidded
  eyes, jaw-drop warp. Jitter polygon edges (hand-cut look) with a fixed seed reseeded per body part.
- Jointed cut-out rigs on padded transparent layers with pivots at 2x; extras = single drawings with a breathing bob;
  a pose that changes the outline needs its own part. 5+ heads per lead.
- Sets in depth layers (fg, mid, back, sky); per frame pose joints x camera matrix, one affine draw per layer.
- Finish on the whole composed frame; captions burned on after. Per-shot mp4 CRF 17, whips inside shot files,
  concat demuxer stream copy, sound last with video copied.
- Soft-style drawing rules: rounded paths + gradient fills, shading not outlines (darker side 6-12% black, highlight
  6-25% white), thin warm low-opacity edge only on skin, blurred contact shadow under everything (opacity .2-.35),
  blurred bg/fg + sharp subject, real proportions (arms to mid-thigh, hands ~face size, bike wheel to an adult's
  hip, doors taller than people), sleeves drawn over the upper arm, culturally exact props.
- Gotchas: thick brush outlines = sticker art; normal proportions = generic cartoon; long hatching wrong; same
  silhouette twice confuses; nail past fingertip = claw; beard hides a grin unless the smile clears it; tight
  close-ups hide acting hands; clamp camera to set; whole drawing shimmering = a part not reseeded; puppet can't turn
  a head.
- QA every still (10-point list): clothes cover shoulders/arms, hands attached, human lengths, skin vs bg contrast,
  movement direction + screen direction across cuts, props fully in frame, captions readable and clear of faces,
  light/particles/grade + moving camera in every shot, same character same everywhere, scene text spelled right,
  nothing on screen they didn't ask for. Compare with refs at pixel level, honest %, never round up.

## G. Styles, in full (kept as-is; pick per project)

**TOON - old hand-inked cartoon cel**
- Line: thin dip-pen ink ~3-5 px at 1080 wide, swelling with pressure, pointed ends; warm sepia-black #170b08 (never
  navy or pure black); finest strokes dark red #4d140a slightly see-through; outlines wobble a little.
- Colour: flat fills, no gradients on characters; lock 4-5 colours per video from the story world: one blue (cobalt
  or periwinkle), one warm skin for the whole cast (hot pink, salmon or orange-red), one pale (cream or lilac), one
  or two accents (gold, red, green); skin gets one shade tone + one light tone only.
- Cast: caricature, big lumpy heads, small crowded features, one recognisable feature each, varied builds (huge,
  thin, short); eyes small with hooded lid, lilac whites, thick lash line; facial hair solid black or pale with
  barbed edges; age/weight as structure.
- Texture: short ticks and dots, dash rows for fur/wool/knit, pores and bristles, real cloth patterns (plaid,
  brocade scrolls, medallions, florals), stone course lines + branching cracks, wood grain ticks + plank seams.
- Hands: two separate hands (one lit, one shaded), padded joints, knuckle crease ticks, short dark nail stopping at
  the tip, knuckle bumps, a ring where it belongs.
- Sets/light: two flat tones split by hard diagonals; night = pink/salmon lit surfaces, cobalt shadow, pale moon
  with halo; day = pale blue sky, warm sunlit surfaces, blue-violet shadows; interiors one warm window shaft on a
  cool room; one sparkle glint on lamp/coin/blade; set out of focus behind close-ups.
- Expressions: open mouths fully drawn (lip rim, dark interior, tongue, each tooth, gums on a grin); jaw really
  drops with chin, jowls and beard; shock = big lilac discs with pinprick pupils; anger = small pupils, brows down,
  flared nostrils.
- Finish: soften ink ~1 px, unsharp r5 60% (faint pale rim per stroke), slow mottling on flat fills, chroma blurred
  more than luma and shifted 2 px off-register, gentle bloom, warm tone, blacks lifted to deep brown, light vignette,
  fine luma-only grain; fills stay smooth.

**Story reel - warm hand-made 2D picture book lit like a film**
- Soft rounded shapes, smooth gradient shading, real light (sun shafts, lamp glow, dusk blue), floating dust,
  gentle DoF, film grain, camera never stops drifting; nothing flat-grey, no hard black outlines.
- Every shot gets a light pass in order: light sources (god rays, glow) -> particles (dust, steam, rain) -> 1-2 grades.
- Mood table (one mood per scene): morning/kitchen = window sun shafts + warm dust, grade #ffe2b0/#6a3a1c .3;
  midday/outdoor = bright sky, short shadows, grade #fff1c8/#3a5a40 .22; rain/monsoon = grey-green, streaks,
  ripples, grade #cfe0e6/#2c3a38 .3; dusk = lamp/window glow, blue room, grade #3a4a8a/#1a0f0a .38 multiply +
  #ffb760/#2a1a40 .22; night/power cut = one warm lamp, deep blue, big glow, grade #1d2a5a/#05060c .5 multiply;
  memory/flashback = add #ffe7c4 .18 screen (softer, warmer, faded).
- Fonts: Baloo Chettan 2, Manjari, Quicksand (OFL). End card: Malayalam title, transliteration, 2-4 word meaning.

**pynk motion ads - premium SaaS/app 3D**
- Real logo, font, colours and screenshots as clean UI panels flying through 3D space; one continuous camera;
  shallow DoF; one light; glow as a screen-space radial gradient behind the hero; sheen band on glossy cards;
  expanding soft rings for audio pulses; infinite grids of tiles; built phones.
- Feel options: posterised time 8-12 poses/s at 24 fps for a hand-made 2D feel (12 smoother, 8 chunkier) + line boil
  1-2 px per pose + flat sticker shadows.
- Payoff details: ink pop bursts, ticks stamping on, brand-colour confetti, glow flash when the logo lands, light
  sweep across the wordmark.
- Avoid: 2010 drop shadows, lens flares, light-leak packs, ghosted motion blur (use 12 sub-frames over 180 deg),
  wiggly text bounces, glows on everything.

**Sam John - Apple UI systems**
- A light mode: white/pale grey, soft diffuse warm shadows (slight blue undertone), glassmorphism high blur low
  opacity, vibrant accents; rounded pills, monochrome icons with one accent, dashed variants for empty states.
- B dark mode: #0a0a0a/#000, inner highlights on cards (lighter top, falling off), glow on active elements, accents
  like LED on dark glass; data viz green/teal glow, barely visible grid, white numbers, secondary text 60%.
- C hero/brand: vibrant gradients, glow halos, glass depth, floating elements at varied depth each casting its own
  coloured glow, backlit cards with 30-50 px edge glow on pure black, memoji-style 3D characters.
- Reference gallery cues: balance card (bottom entry 600 ms), split heart-rate reveal (bottom half 120 ms later),
  discrete volume bars (30 ms stagger), navigation pulse (1.5 s loop 95-100%), island morph (heavy settle, sub +
  pop), audio level bars (own delays, active saturated green, inactive 30%), weather (heavy number, regular label),
  glowing progress (8-12 px glow), pill states (own colour + glow on black), glass folder icon (front more opaque,
  top inner highlight), hero composition (non-uniform bg washes).
- Resolve grade for UI: lift -0.02, gamma +0.05 R +0.02 B, gain +0.08 highlights, saturation 1.1. Glow: Deep Glow
  radius 25, brightness 1.2, threshold 0.4 (AE) / Soft Glow 25-40 cards, 8-15 pills, threshold 0.4-0.55, blend 50-70%.

**Ref-breakdown prompt (shared doc)** - per beat: timestamp, composition & camera, subject/content, text &
typography, palette (hex), lighting/shadow/texture, icons/UI elements, motion & transitions, audio; plus total
duration/aspect/fps, one-line style, pacing, recurring motif. Then a rebuild prompt with style line, specs, beat
timeline, typography lock, sound line, final frame spec, and a custom-change block.

**Balaraman style sheet** - from 3-5 refs write style-sheet.md with numbers: format, hook (first 3 s), caption
font/weight/size/hex/position/word-by-word/highlight, palette hex, text animations + durations, average cut length,
zooms, SFX types, music genre and dB vs voice, b-roll/overlays/emojis/stickers, ending/CTA. Export -14 LUFS, 1080x1920, 30 fps.

## H. Per-pack notes

| Pack | Source | Contents |
|---|---|---|
| motion-design | pynk.ai | SKILL.md (7 gated steps), style-rules, pitfalls (30), engine-3d (gl3d.js API: panels, bias, blur/aperture DoF, fog, sheen, project()), sound-and-music, storyboard.html, template-3d.html, render.mjs, mix.py, synth_sfx.py, contact_sheet.py |
| TOON guide | prompt by @treyscalez | 6-part prompt: inputs, direction, structure, build, gotchas, start; 3 approval gates (script + 3 titles, design sheet + locked palette, shot list + contact sheet) |
| UI Animation Style Bible | Sam John | philosophy, 8 rules, springs/durations/stagger, visual systems, sound library + sync, 11-reference gallery, AE + Fusion recipes, anti-patterns, brief template, checklist |
| humanscope | 100xEngineers cohort | SKILL.md (Mode A/B), core-features (30), model-fingerprints |
| story-reel-animator | Kerala creator | SVG engine (core, defs, rig, sets, props, fx, css), tools (setup, new_project, align, audio, render, stt/tts api), story-writing, visual-style, audio, engine-api, example "Pothichoru" |
| claude-story-audit | Kallaway | SKILL.md + diagnostic-passes (7 passes, worked example, noise list) |
| Kallaway PDFs | Kallaway | text hooks, formats breakdown, storytelling principles, idea value matrix, power-word hunter (last two need Sandcastles MCP) |
| video-prompt-builder | creator (Seedance) | 4-section sheet + creative principles + Hoka 21 s breakdown reference |
| Claude Video Editor | Balaraman | 4-step setup, 3 prompts (install tools, style sheet, edit reel), quick fixes |
| Claude Prompt | shared doc | ref breakdown -> rebuild prompt -> custom change request |

## I. Where rules clash (all kept - choose per project)

- Overshoot/bounce: Sam John 3-8% spring and TOON snap + overshoot vs pynk "no bounces or scale pops" on text and
  calm premium launch films. Fits: springs on UI chips/cards and cartoon acting; none on premium captions.
- Transitions: TOON zoom/blur-whips 4-6 frames, Seedance whip pans/flashes/shake, story-reel 0.4 s dissolves vs pynk
  "every shot transforms, no dissolves". Fits: whips for energetic/cartoon, dissolves for soft story, morphs for premium.
- Sound: pynk/story-reel synthesised kits vs real recorded libraries. Fits: synth when nothing else exists; real
  recordings where quality matters. Meme packs fit comedy content only.
- Pace: TOON ~1 new thing per second vs premium "fast then slow for longer". Fits: cartoon/story shorts vs launch films.
- Captions: TOON yellow 1-3 words vs story-reel 2-line karaoke vs pynk word-by-word blur rise. Fits per format.

## J. Named-effects breakdown reel (After Effects creator, "1 million views Oakley edit", 88 s)

The lesson: pro editors work from a vocabulary of NAMED effects. He names each one as it plays and the list builds up
on screen. Effects he used, in order (a product film for sunglasses, black/white/red):
1. **Transform scale zoom** - the Transform effect's scale keyframed fast for a zoom-in, with motion blur on.
2. **CC Ball Action** - the AE effect that breaks the picture into a grid of balls that scatter or explode (particle shatter).
3. **Green screen + cube shape** - the product (glasses) keyed out and placed inside or as a 3D cube shape.
4. **Invert effect** - the picture's colours flip to negative for one beat, used as the transition at the end of a shot.
5. **Zoom into 1 frame (frame-hold zoom)** - freeze a single frame and push a fast zoom into it, for very fast-paced moments.
6. **Shake transition** - a burst of camera shake across the cut (used several times).
7. **Scale wipe** (his favourite) - one side of the picture stretches/scales across to wipe to the next shot. Used on
   the text (OAKLEY wordmark) and on the outro.
Look: black/white high-contrast footage with one red accent, a huge serif wordmark in red, fast pace.

Format of the breakdown reel itself (reusable for our own breakdowns): talking head on top, the edit playing in a player
window below, a growing "EFFECTS USED:" numbered list top-centre that adds a line as each effect is named, captions
word-by-word with the current word in yellow. CTA: "comment a word, I'll send the effect list; full project link in bio".
