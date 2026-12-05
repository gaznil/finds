# Creator skill packs and guides (checked 5 Dec 2026)

Skill packs and PDFs shared by motion / short-form creators. Read, not installed. Licences unclear on most:
learn the ideas, don't republish the files. Local copies (private): reference/creator-skills/ on Gaznil's PC.

## motion-design (pynk.ai) - code-built motion ads
- Gated process: brief -> assets -> ending/CTA -> numbered storyboard stills -> build -> stills contact sheet -> 4K -> sound.
- Every cut is a shape morph: outgoing key object grows into the next shot (flood next bg colour, ease 93->100%, ~8% squash first).
- Camera: one continuous curve, never reverses, fast then slow for longer, always something moving. First drafts too fast.
- "Each example in a series should feel different (camera grammar, look), not the same move again."
- Text word-by-word blur->sharp + small rise, 0.06-0.09 s stagger. No bounce/scale pop.
- Sound synced from code: page exposes window.EVENTS from the same timing constants; cues name events, so re-timing
  re-times sound. Whooshes only for movement; cuts get a pop/tick. SFX stem ~-20 LUFS, music 8-10 dB under.
- All beat times in one block at the top of the page -> a timing note is a one-line edit.
Helps: any code-made motion video, product/app promos, launch films.

## Sam John - UI Animation Style Bible (Apple-feel UI motion)
- Enter = scale 85-92% -> 100% with opacity 0->1, same end frame; anchor bottom/centre, never a corner.
- Enter 500-800 ms, exit 250-400 ms (cubic-bezier(0.32,0,0.67,0)). Stagger 50-150 ms by group size.
- Springs: standard 180/20/1, soft pop 260/22/1.1, heavy 140/24/1.3; overshoot 3-8% max.
- Shadow grows/softens while rising, tightens on landing; 1.5-3 px blur only at peak speed. Own curve per property.
- Sound peaks at SETTLE, not start; exits peak 30% in; -12 to -24 dB; hero = sub + pop + light whoosh within 40 ms.
- Text #1d1d1f not #000; never flat backgrounds; one material world per shot.
Helps: app/UI demos, websites (micro-interactions), real-UI moments in reels.

## TOON guide - hand-inked cartoon shorts drawn in code
- Fixed per channel: ink style, 4-5 colour lock, finish pass, caption style. NEW per video: cast, sets, props.
  "Do not reuse a cast or a set from one story in the next, or the videos will look mass produced."
- 10-second test first (one character, one set, one change, captions) before any full build.
- Pace: picture changes ~2.3 s, something new ~1 s, motion in 95% of frames. Shot cycle close/wide/prop/reaction.
- Every clause = who + expression + action + camera move; every noun gets a visual.
- Ink as variable-width filled polygons (Catmull-Rom, pressure, taper, wobble), seeded jitter per body part.
- Old-cartoon finish pass on whole frame, caption burned on after. Honest % closeness check vs refs, never round up.
Helps: faceless explainers, story shorts, any drawn-in-code animation.

## humanscope - anti-AI story structure (StoryScope paper)
- AI fingerprint is the story SHAPE, not the words; prose polishing barely moves detection.
- Decide 10 structure choices before drafting; break only 3-4 on purpose; aim for human rates, not the opposite.
- Cut the closing line that explains the moral; sometimes name feelings plainly; name real specific things.
Helps: reel scripts, blog posts, captions, client copy, any narrative writing.

## story-reel-animator - warm 2D story reels in SVG
- Story shape: one everyday object, open on a ritual, quiet sacrifice, time jump, role reversal, 1-5 word payoff, callback end card.
- Mix 5 shot types (wide, medium, hands close-up, top-down, text insert); one light mood + grade per scene.
- QA list: anatomy, contrast skin vs bg, props in frame, captions clear of faces, every shot moving.
Helps: regional nostalgic story reels, faceless channels.

## Kallaway (short-form) - Story Audit skill + PDFs
- Story audit: one winner-vs-loser finding with evidence across 20+ videos (needs Sandcastles MCP, paid).
- Text hooks: max 2 lines, subject repeater + pain / dream / change, specific numbers, no punctuation, on screen for the
  whole first sentence. Formats: hero's journey, epiphany, case study, live build, hypothetical.
- Scripts: curiosity = contrast vs expectation; speed to value (~5 s); value density.
Helps: any Instagram/YouTube account, client social, script writing.

## video-prompt-builder (Seedance)
- For AI video prompts. Reusable idea: effects inventory + density map + energy arc sheet to plan variety per video.
Helps: Seedance/AI films; variety planning anywhere.

## Balaraman "Claude Video Editor" guide
- Whisper + HyperFrames + FFmpeg + yt-dlp; style-sheet.md from 3-5 refs with numbers; storyboard then OK; -14 LUFS.
Helps: beginners' reel-editing setup; nothing new for an existing pipeline.
