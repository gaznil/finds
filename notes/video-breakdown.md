# Video breakdown / reverse-engineer-an-edit: skills + tools (5 Dec 2026)

Hunt: ~25 skill repos + ~40 tool repos opened (READMEs, SKILL.md). Nothing installed or run yet. Licences from GitHub API unless marked (UNVERIFIED).

**Result:** we built [reverse-edit](https://github.com/gaznil/reverse-edit) (MIT) from this hunt - it combines the measuring + method below; see its COMPARISON.md.

## Skills / methods (ranked)
| # | Repo | Licence | Take |
|---|---|---|---|
| 1 | github.com/0xpratzyy/dissect | MIT | Frame-exact blueprint: 4 sheets (hook 0.25 s steps, 1 frame/shot, **14-frame strips round every cut** with measured type+length, timeline); measured.md + timeline.json; `check` scores a rebuild /100 (cuts 35, brightness curve 20, motion 15, pace 10, loudness 10, format 10) with frame fixes ("cut 2 lands 4 f late, move to f127"). Traps list: count every word/card; shapes from strips not labels; big moves (x1.2 / 10% travel) as keyframes not "total + ease"; build to measured frame count; match the ref's LIGHT never its HUES; signature move never optional; "what this film avoids". |
| 2 | github.com/nexu-io/openmotion (`openmotion-recreate`, `reference-video.md`) | Apache-2.0 | HyperFrames-native. At every change read 4 things: where it comes from + how, how it changes, how it leaves, edge type. HyperFrames `measure` CLI: probe, cuts, events --map, frames --roi, **curve (start/end/duration/overshoot/closest GSAP ease)**, ink, look, extract. Rules: 1 fps overview is never motion evidence; reproduce what is there, add no polish; paired-cut audit ref vs render within ~3 f; coupled changes stay together; values tagged fitted/inferred/unknown; 2 failed fixes -> change approach once, then log and move on. |
| 3 | github.com/feitangyuan/onetake | PolyForm NC (ideas only) | Deconstruct before touching anything: energy map (1 char per 1/12 s), still %, cuts, bursts, longest quiet; numeric targets first. Shot-length CV >= 0.25 (else metronome); >= 25% dead-still; >= 1 burst (3 big changes in 1.5 s); vary shot length 4x. **Carry: at every boundary name what survives and moves; nothing survives = slide change.** "A reference's cuts are not part of its style." "Keep its language, change its idea." "Better never means slower." |
| 4 | github.com/unclejobs-ai/motion-video-skill | MIT | OpenCV numbers for ref AND final render, gate fails out of tolerance: cutsPerMin, shotCV, stillShare, holds, Farneback meanFlow/p90Flow, dominant direction, transition peak flow + time moving, blur along/across, all normalised to 1/30 s (fps-independent). LOOK (not PASS) for eye-only checks; new checks run warn-only first. |
| 5 | github.com/mrpaidsocial/mrpaidsocial-video-editor-agent (`reel-style-clone`) | none (ideas only) | **Register systems: two caption treatments -> find the switching condition; "the condition is the style".** Builds vs cuts: perceived pace ~2x cut rate - count pops inside shots. Once-per-video trick ("twice = template energy"). Every overlay: what is it FOR. Position text by the face, not pixels. Hook cuts ~2x body. Parallel forensic agents, "countable observations, no vibes"; verify against sheets not cited. |
| 6 | github.com/JuneYaooo/rea-video + VIDEO.md spec | Apache-2.0 | Layered token-cheap package (card 0.3k -> overview 2k -> timeline -> per shot); `~` marks inferred; narrative role per shot; split_suggestion; how each shot was made (filmed/3D/code/screen/AI). |
| 7 | github.com/kumarsashank/motiscope | MIT | Spec rows {target, start_ms, dur_ms, ease, bezier, props, source: timing measured / rest seen}. "Two estimators, or you have none"; say "not recoverable", never average; "is anything else moving?"; scroll clips -> ratios not seconds. |
| 8 | github.com/niazmorshed2007/reanimate | MIT | Timeline table # / element / property / from->to / start / dur / easing / stagger / source. start=first/fps, dur=(last-first+1)/fps. Midpoint rule: >half distance at 1/3 time = ease-out, <1/4 = ease-in. Overshoot >2% = spring/back. Note what does NOT move. Typical numbers table (fade-up 500-800 ms expo/quint, stagger 60-150; text reveal 20-50 ms/piece; scale-in from 0.9-0.96; exit shorter than enter). |
| 9 | github.com/dotslashsimran/simcraft (`reverse-engineer-video`) | MIT | Camera label + numbers per shot (pan %w/s, zoom factor, shake %); **zoom = no parallax, push-in = parallax**; camera path as keyframes; beat claims quote the chance rate; compare.py side-by-side / stack / blend. |
| 10 | github.com/hypit-ai/hypit | Apache-2.0 w/ conditions | A motion's name is a starting point - inspect path, scale, pace, settle, neighbours; things living across cuts are a system with a longer lifetime. |
| 11 | github.com/Ar9av/framesmith | NOASSERTION | Dimmed-keyframe animatic: timing matched before any design. Detector is a first draft (merge/split). Fix order: layout, type, colour, motion. |
| 12 | github.com/edenfunf/reelmimic | MIT | Fresh reviewer agent per shot ("nobody grades their own work"), before/after proof per fix; uses HyperFrames. |
| 13 | howseen-ai motion-design (skillsdirectory) | ? | Motion + design critics, read-only, default reject; no frozen frame except final hold; next shot enters already moving in the exit's direction; zoom interpolated in log space; flood circle clears farthest corner x1.05 in 0.3-0.35 s. |
| 14 | Bajanpunkw/reverse-engineer-video | MIT | Feasibility verdict first (can this be drawn in code?); per-second pulse check for dead zones. |
| 15 | het8802/opennolan | ? | 5 aspects per shot (subject, subject motion, scene, spatial framing over time, camera); overlays = own layer. |
| low | creatify-ai/video-ad-reverse-engineer (MIT), fortunto2/solo-factory video-reverse (MIT), sharon-laicc/viral-video-decomposer | | ad-template shapes; "describe what changes per shot"; recompressed file -> say "about". |

## Measuring tools (CPU laptop, no GPU)
| Need | Best pick | Notes |
|---|---|---|
| Motion -> easing curve | **github.com/sidart10/rem** (MIT) | masks + tracks each element, removes camera motion, t10/t50/t90, overshoot, stagger, fits GSAP eases by BIC (or "unknown"), recipe.json, then **re-measures the rebuild, pass/fail per claim**. Masking third-party video uses SAM 3 via fal (~$0.005/frame, caps); local for own renders + lines/glows. macOS-tested, `--self-test` free. |
| Web animation -> spec | reanimate (MIT), motiscope (MIT) | Bun+Playwright; DOM tracks. |
| Easing in engine | HyperFrames `velocityEaseFitter.ts`, `measure curve` (newer CLI / OpenMotion docs) | check our CLI version has `measure`. |
| Cuts | PySceneDetect (BSD-3, UNVERIFIED) adaptive+histogram+threshold; TransNetV2 (MIT?) for dissolves/wipes (ONNX on CPU); AutoShot best on short-form but weights on Baidu/Drive | no tool names transition TYPE - classify with flow + diff over the strip. |
| Camera | OpenCV features + RANSAC affine/homography -> tx, ty, rot, log-scale; shake = high-freq residual | CameraBench: VLMs can't tell zoom from dolly - never trust a VLM for camera. Fine-tuned qwen2.5-vl-7b-cam-motion as 2nd opinion only. |
| Point tracks | OpenCV trackers/LK; EfficientTAM (ONNX); CoTracker3 = **CC-BY-NC** (not for a sold kit) | |
| Text | PaddleOCR PP-OCRv6 tiny/small or RapidOCR on changed frames; word times from faster-whisper, not OCR | Tesseract unusable on burned-in captions. |
| Sound | librosa onsets on the SFX stem (demucs/stem split first) + PANNs SED (MIT) or CLAP labels; BeatNet for beats | madmom models NC + install pain; YAMNet too coarse. SFX usually leads picture 0-3 frames. |
| Colour | ffmpeg signalstats + k-means in Oklab per shot; isaacrowntree/color-grade-ai -> .cube LUT; copycat-lut ideas | Instagram compression -> LUT is a check, not truth. |
| Describe shot | ShotVL-3B (shot size/angle/light/composition; camera movement weak for all models); Claude/Gemini on frames for style | never VLM for timing or camera. |
| All-in-one | brightwayai/video-analyzer (MIT): PySceneDetect -> mid-frame -> Claude vision -> storyboard + pacing stats | no motion/easing/audio. |

Gap nobody filled: video -> AE keyframes / Lottie / full edit spec JSON. Combining cuts + strips + camera + element easing + captions + sound cues into one spec for HyperFrames is new.

## Dead ends
video-to-AE/Lottie searches (tutorials only); Tesseract; closed LUT web apps (mitte, fylm, imagen); andjoer/ai_color_grade_lut (dated); RAFT (GPU, not needed); YAMNet; SpliceKit scene detect; video-to-prompt / zuverse / replicate-video-ad / Chinese remix skills (AI-gen prompts, not motion specs); generic video MCPs; scriptscrypt/animation-reverse-engineering (no curve fitting yet).

## Unverified
Many licences (see UNVERIFIED), CPU speed on an Iris Xe laptop, Python 3.14 wheels (may need a 3.11/3.12 env), dissect/onetake scripts' internals not read.
