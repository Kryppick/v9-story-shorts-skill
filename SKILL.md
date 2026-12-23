---
name: v9-story-shorts
description: Make a ~55-80 s vertical cartoon story short in the "v9" style — flat bean-head 2D cartoon characters with ink outlines and long stick limbs acting inside a colourful procedural 3D world (painted textures, ink outlines, saturated sky, gliding cameras), with voice narration, word captions, background music and punchline SFX. Rendered with three.js inside Remotion at 1080x1920, 30 fps. Use when the user asks for a cartoon story short, an animated story video, or a short "in the v9 style".
---

# v9 story shorts (2D characters in a 3D world)

Everything is procedural code — no external 3D models, no stock photos, no
photo-zoom slideshows. The world, props, textures and characters are drawn by
the code in `src/`, so a new story is mostly a new script + shot plan.

## The look (non-negotiable)
- **All animation.** Characters are drawn and move inside the frame; never a
  still image with a slow zoom.
- **Bean-head billboard characters**: big round head, small torso with detailed
  clothing, long thin stick arms and legs, dot eyes, small line mouth, dark
  plum ink outline. Full body, acting with the whole body.
- **Detailed 3D world** like a miniature game level: textured ground, houses,
  props, saturated sky. Backgrounds match the narration and are instantly
  recognisable as the place being described (a street looks like a street).
- **Literal acting**: every narration sentence is acted out — body position,
  movement and props match the words. Idle bouncing in place while the
  narration describes an action is a failure.
- **Mouths move only during dialogue** between characters, never lip-syncing
  to narration. Eyes blink normally.
- **Captions**: 1-3 words at a time, bold white with black outline, never
  covering a face. No infographic label pills.
- **Audio**: narration on top; background music clearly audible in the gaps
  under narration; sound effects only on punchlines and clearly below the
  narration. Use linear gain + limiter, not dynamic loudness normalisation
  (it pumps the music bed up to narration level).

## Pipeline
1. **Story first.** Write the full story and show it before rendering.
   Relatable everyday premise first ("oh, that happens to me too"), absurdity
   as escalation, consequences that pile up, a twist/punchline, and a short
   closing moral for longer pieces. Vary the opening and structure every time.
2. **Script** ~55-80 s of narration. One steady narrator voice, one take.
   Generate or record `voice.wav` and word timings `words.json` (any
   speech-to-text with word times). Everything is timed to the words.
3. **Shot plan** in `story.ts`: copy `src/videos/template/` to
   `src/videos/<name>/`, register the composition in `src/Root.tsx`.
   Shots, crossfades, camera keys (glides, cuts on big jumps, small rolls),
   impact kicks on punchlines, depth-of-field per beat. Every visual reaction
   lands 0-3 frames before its word.
4. **World** (`build.ts`, `paint.ts`, `world.ts`, `lights.ts`, `shade.ts`):
   procedural town/props with hand-painted Canvas2D textures, sky shader,
   fog = horizon colour, two-tone shading, sight-line culling so cameras
   never end up inside a building.
5. **Characters** (`toon.ts`, `cast.ts`, `cardshade.ts`): Canvas2D drawing
   API, camera-facing billboards lit by the scene light, walk cycles, blinks,
   expression library, contact shadows.
6. **Post** (`Bridge.tsx`, `ink.ts`, `grade.ts`): ink outline pass first,
   then lens/bloom/grade. Pixel parameters scale with output height / 1920.
7. **Sound**: narration + music bed + punchline SFX, mixed with linear gains
   and a limiter. Verify per segment with `ffmpeg volumedetect`: music
   audible in gaps, SFX peak clearly below voice peak.
8. **Frame-check before delivery**: extract frames at 1 fps from the final
   MP4 at full resolution and read every one. One bad frame (empty scene,
   caption over a face, leftover prop from a previous story, wrong
   background) means fix and re-render.
9. **Render**: `npx remotion render src/index.ts <Comp> out/video.mp4
   --codec h264 --crf 16`, then mux audio with `-map 0:v:0 -map 1:a:0`
   (Remotion writes a silent audio track).

## Look values that work
- Day light: sky top #3e7fd2 → horizon #b8d0ec, fog = horizon colour,
  saturation ~1.08. Golden: backlit low sun, peach horizon, violet-blue shade.
- Ink: near-black, ~5 px near → ~3 px far at 1080x1920; character cards carry
  their own plum ink (#241726) and skip the world ink pass.
- Characters ~3.5 head-heights, legs ~1.4 HH, stick limbs, bean head
  (h/w ~0.94), no blush, no eye highlights.
- Camera: hard cuts on big jumps, smootherstep glides 18-40 frames, every
  hold creeps (no static hold), 4-5° rolls, impact shakes decaying over
  ~7 frames.
- Asphalt/ground colours natural and dark, never blue-tinted. Props sized
  proportionally to characters.

## Gotchas
- Remotion bundles copy `public/` into a temp folder every render and never
  clean up — point `TEMP`/`TMP` at a big drive and clean old bundle folders.
- Ink in the same effect pass as depth-of-field gets overwritten; ink must be
  its own pass before blur.
- CPU-only rendering is slow: expect minutes per chunk of video on a small
  VM. Render one video at a time to avoid running out of memory, in chunks
  if needed, and resume automatically if a render stops.
- A foreground prop cut by the frame edge reads as a random blob — it must be
  recognisable or removed.
- Check every prop near a moving camera; near props become huge cut-off
  shapes at the frame edge.

## Example prompt
"Use the v9 story shorts skill. Story: I lent my charger to a neighbour
'for a minute' and it came back three days later after touring the whole
street. ~70 seconds, funny, everyday, punchline at the end."
