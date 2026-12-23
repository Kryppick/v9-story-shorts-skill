# v9 Story Shorts Skill

An agent skill + procedural animation framework for making ~55-80 second
vertical cartoon story shorts (1080x1920, 30 fps): flat bean-head 2D cartoon
characters with long stick limbs acting inside a colourful 3D world, with
voice narration, word captions, background music and punchline SFX.

Everything is code — three.js + Canvas2D inside Remotion. No external 3D
models, no stock photos, no photo-zoom slideshows. A new story is mostly a
new script and shot plan on top of the included template.

## Use it with an AI agent

Point your agent (Muse or any agent that reads `SKILL.md` files) at this
repo and ask, for example:

> Use the v9 story shorts skill. Story: I lent my charger to a neighbour
> "for a minute" and it came back three days later after touring the whole
> street. ~70 seconds, funny, everyday, punchline at the end.

The agent follows `SKILL.md`: story first, narration + word timings, shot
plan, procedural world and characters, sound mix, frame-by-frame check, then
render.

## Run it yourself

```bash
npm install
npm run studio          # Remotion studio preview
npm run render:stills   # hero stills for look-dev
npm run render:video    # full render
```

Copy `src/videos/template/` to `src/videos/<your-story>/`, register the
composition in `src/Root.tsx`, and edit `story.ts` (shots/cameras),
`build.ts` (set/props) and `cast.ts` (characters). `src/videos/demo/` is a
complete worked example.

## Honest limitations

- **CPU rendering is slow.** On a small VM without a GPU, a 70-second short
  can take the better part of an hour, rendered in chunks. A GPU or a bigger
  machine helps a lot.
- Remotion copies `public/` into a temp bundle folder on every render and
  does not clean up; watch your disk (`TEMP`/`TMP` on a big drive).
- You supply your own narration voice (recorded or TTS) and music; no audio
  assets are included. Use music you have the rights to.
- Captions need word timings from your narration (`words.json`).

## Layout

```
SKILL.md        the agent skill (style rules + pipeline)
GUIDELINES.md   camera/lighting/architecture guidelines
src/            Remotion + three.js framework, demo + template stories
scripts/        render + procedural audio tooling
```

## License

MIT — see `LICENSE`. Dependencies (Remotion, three.js, React) keep their own
licenses; check Remotion's license terms for commercial use.
