---
name: barang-awet-flow-animation
description: Produce Barang Awet household-tip shorts as living Flow image-to-video animation, not still-image slideshows. Use for every Barang Awet video: lock one reference object and scene stills first, write one Flow Frame-mode motion prompt per scene, verify each generated clip, then assemble voice, subtitles, watermark, and music in one QC'd render.
---

# Barang Awet Flow Animation

Adapted from the house `tracelog_flow_production` and
`explainer-video` skills for the Barang Awet brand
(@barangawetid): why household goods break fast and how to
make them last. Owner verdict 2026-12-21: a still-image
zoom/pan render is not alive like Flow animation, the
watermark looked plain, and the AI voice sounded stiff.
This skill exists so that render is never repeated as final.

## The non-negotiable distinction

- Muse assembling still images can only zoom/pan the camera.
  The object, hands, and tools inside the image do not move.
  That is a slideshow draft, never a final animated video.
- Living motion comes from Flow/Veo image-to-video: the fan
  blades spin, hands clean, a lubricant drop falls, paper
  slips from a gasket. State this limit before rendering,
  not after presenting a slideshow as a video.
- Never rate a still-image assembly near final (no inflated
  8.5/10). Lead the judgment with the worst defects first:
  no object motion, stiff voice, plain watermark, flat pacing.

## Pipeline

### 1. Lock the reference and stills first
- One reference image locks the object: same model, colour,
  size, room, technician hands (dark-teal shirt, orange
  piping), warm Indonesian home/workshop, morning light.
- Generate scene stills in small batches (4 at a time) with
  the reference image attached, never prompt alone. A new
  Gemini session that has not seen the reference will drift
  in object size/model; re-attach reference + scene 1.
- Verify every still by looking at it: literal action,
  consistent object, no face, no text/logo/watermark in the
  generated image, no extra fingers. Reject and regenerate
  wrong-action scenes (e.g. paper across the fridge front
  instead of pinched in the gasket seam) before animating.
- No animation credit is spent on an unlocked still.

### 2. Write one Flow motion prompt per scene
Each prompt is copyable, in Indonesian, and contains:
- Start frame: "Gunakan gambar adegan ini sebagai frame awal."
- One main object motion, literal and physical: what moves,
  direction, speed (slow/fast), and end state.
- Camera: mostly locked or very slow push-in; no wild moves,
  no cuts inside the clip.
- Consistency lock: same object model/colour/size, same room,
  same hands/shirt, same anime style, vertical 9:16.
- Negative lock: no face, no text, no logo, no watermark,
  no extra fingers, no morphing object, no new objects.
- Duration target 2-4 seconds per scene; one clip per
  generate, never batch several scenes in one generate.
- Safety in motion: hands never touch spinning blades or
  live parts; unplug before opening; motion must not teach
  an unsafe action.

### 3. Verify each clip before assembly
- Watch/extract frames from every generated clip. Check:
  object actually moves, object does not morph or change
  size/model, hands stay correct, action matches the line.
- A failed clip is regenerated or the scene is cut; joining
  weak clips only makes a longer weak video. Never call the
  assembly final when a source clip already fails.
- Stop after two failed attempts on the same scene and
  report the limit instead of burning credits.

### 4. Voice that does not sound stiff
- Never generate voiceover as isolated short fragments;
  that produces broken intonation. Write one flowing
  narration script with natural pauses, then split audio
  to scenes only after recording/generation.
- Conversational Indonesian, short sentences, one idea per
  breath. Read it aloud mentally: if it sounds like a list,
  rewrite it.
- Prefer the owner's recorded voice when he offers it;
  synthetic voice is the fallback and must be judged
  honestly. If it sounds stiff, say so before delivery.
- Normalize loudness to about -16 LUFS, music ducked under
  voice, no loop seam audible.

### 5. Watermark spec
- Small, semi-transparent `@barangawetid`, bottom corner or
  faint centre, never a plain solid text block competing
  with subtitles. Same size/position/opacity every video.
- Subtitles: bold white, dark outline or soft dark box,
  short phrases, synced to spoken words, inside safe zones
  (away from top ~250px and bottom ~350px platform UI).

### 6. Assemble once, QC, honest rating
- Assemble clips + voice + subtitles + watermark + music
  in one render. Label any render missing an element an
  incomplete draft.
- Extract a contact sheet across the whole render and read
  it before sending: literal action per scene, subtitle
  exactness/sync, watermark spec, no clipped text.
- Rate plainly with deductions named. Owner taste verdict
  is final; when he says it is not alive, abandon that
  render/format instead of defending it with small tweaks.
- No publish without owner approval for that specific
  video/account/caption. AI-generated label ON when posting.
- Only own/generated/licensed media; never repost others'
  video without written permission.

## Pair with
`explainer-video` (script/storyboard), `tracelog_flow_production`
(Flow production discipline), `capcut-editor` (edit/QC),
`tiktok-video-publishing` (posting), `social-content` (caption).

## Veo/Flow prompt anatomy (adapted)

Adapted with attribution from `veo-flow-prompting` by
raphaelbgr (MIT, vetted 2026-12-21: instructions-only,
49 installs), https://github.com/raphaelbgr/ai-video-prompting.
Summarized in own words; house rules above win.

- Every clip prompt is self-contained: the generator never
  sees other clips. Restate object, setting, hands/shirt,
  and style in full in every prompt. A base card in the
  script document is human reference only.
- Field order per clip: LOOK (subject + setting + light)
  -> CAMERA (exactly one move) -> ACTION (max 2 beats)
  -> FIDELITY (same object, no morphing) -> AUDIO
  (ambient/SFX directed per clip) -> EXCLUSIONS (clean
  frame: no subtitles, captions, on-screen text, logos,
  watermark; written as positive description of the clean
  frame, because negative prompting alone still burns in
  garbled captions).
- Complexity budget: max 2 action beats per clip, exactly
  one camera move; for a locked frame say "static shot,
  camera completely still" (omitting camera does not lock
  it). More beats = split into two clips. No invisible
  micro-props; imply through timing. State changes only
  at the very end of the clip.
- Prompt length about 100-200 words, beats of 4-8 seconds
  (Veo 3.1 caps at 8s). Validate identity/object with one
  cheap calm clip before committing to a whole sequence;
  credits are spent per generation, no free re-rolls.
- Directions in English for visual control; any spoken
  line in Indonesian with the language named, 1-2 short
  lines, colon form (`Teknisi berkata: ...`), no ellipsis
  or mid-sentence periods. Barang Awet default is silent
  clips plus post voiceover: no speech cues at all,
  positively specify ambient workshop/kitchen sound, add
  "no dialogue, no speech". Never mention mouth/lips in a
  silent clip.
- On-screen text renders garbled: generate plates clean,
  add subtitles/watermark in post only. SynthID is always
  on; label AI-generated where the platform requires it.
- If the UI already sets 9:16, do not also write the ratio
  in the prompt text.
- Mark unconfirmed model behaviour as unverified out loud;
  model behaviour and credit costs change fast.
- Owner correction 2026-12-21: watermark must not be too
  big and must be dim ("jangan terlalu besar dan sedikit
  redup"). Final spec: about 285px wide on 1080x1920,
  white at about 95/255 opacity, faint teal shadow,
  bottom corner inside safe zone.
- Owner rule 2026-12-21: always prioritize QC. After
  finishing a video, review it again before reporting:
  extract frames at least every 0.5s across the whole
  render, check action direction, object anatomy/count,
  subtitle sync, watermark, and logic of the work
  sequence. Never rate or call it final before this
  second review passes.

## Barang Awet Process Series (adapted 2026-12-21)

Adapted with attribution from the storytelling structure of
`camuy30/seri-sungai-video` (read 2026-12-21), rewritten for
Barang Awet. Do not copy its river-cooking world, reference
video, contact sheet, assets, or audio. House rules above win.

### Series identity
- One recognisable world: warm Indonesian home kitchen or
  small home workshop, sage/cream walls, wood, tropical
  plants, morning light, teal/orange/cream palette.
- One recognisable host when a face helps: the Barang Awet
  technician/mimin in teal cap and teal shirt with orange
  piping. Hands-only process shots use the same sleeves.
- One appliance/problem per episode. The object model,
  colour, room, host, and lighting stay locked across scenes.

### Episode rhythm
1. **Hook in the first 3 seconds:** show the symptom moving,
   not a greeting card. Examples: fan slowing to a stop,
   washing machine walking, steam escaping a rice-cooker lid,
   paper slipping from a fridge gasket.
2. **Cause revealed:** open or point to the dirty, loose,
   blocked, dry, or unbalanced part.
3. **Safe preparation:** switch off and unplug before opening
   or cleaning whenever the real repair requires it.
4. **One clean action per beat:** remove, wipe, rinse, dry,
   lubricate only when appropriate, level, reseat, or refit.
   Finish the action before cutting to the next.
5. **Visible transformation:** the peak is the before/after
   change in motion, sound, colour, gloss, steam, airflow,
   stability, or seal.
6. **Result and question:** calm final shot of the appliance
   working, host thumbs-up or wave when present, then one
   experience question for comments.

### Sound
- Build new sound design for every episode; never copy a
  reference video's audio.
- Prefer literal process sounds timed to the picture: switch
  click, plug removal, brush on dust, water, cloth, lid click,
  fan airflow, drum settling, compressor hum.
- Music is optional and low. It must never cover speech or
  the process sound that proves the result.
- Talking-host clips may use Indonesian dialogue in Flow.
  Split dialogue across 8-second clips before generation;
  verify the spoken words by transcription after download.

### Episode template
```text
Title:
Appliance/problem:
Hook (0-3s):
Cause revealed:
Safe preparation:
Process beats:
Visible transformation:
Final result shot:
Closing question:
Cover text:
Caption:
Hashtags:
Pinned comment:
Shorts title:
QA risks:
```

### Posting package
Prepare outside the video frames: cover, caption, hashtags,
pinned comment, Shorts title, AI disclosure, and platform
schedule. YouTube is for videos; morning greeting/checklist
posts belong to Facebook and Instagram unless the owner
changes the plan. Morning host copy uses the warm mimin voice,
for example: "Pagi semuanya.. Mimin hari ini ada tips menarik
lagi tentang Barang Awet. Hari ini kalian ada keluhan apa nih?"
