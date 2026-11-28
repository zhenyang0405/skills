# Higgsfield prompts

Read in step 6 and for prompt-only mode.

Higgsfield runs several image and video models. Models and their limits change often, so
don't hard-code one in the plan: in the web app pick a current video model that takes
reference images; with the connector, check the live list (`models_explore`) and, for a full
narrated explainer, load Higgsfield's own explainer workflow and give it this plan.

The order of generation is always the same, because each step feeds the next:

```
style anchor (1 image) → asset roster (1 image each) → blocks (1 video per 10 s, assets attached) → voice, labels, music in the edit
```

## 1. Style anchor

One image that defines the whole look. Every later image and video is made with it attached,
so get it right before moving on.

```
Style anchor, [aspect ratio].
Look: [one sentence: e.g. flat editorial paper cut-outs with white edges and soft shadows].
Palette: [base colour], [ink colour], one accent [colour]. Nothing else.
Texture and light: [e.g. grainy cream paper, flat even light, no gloss].
Scene: [a representative frame from the video: the through-line object in its first location].
Not: photorealistic, 3D render, gradients, text, logos, watermarks.
```

If the Higgsfield connector offers explainer style presets, a preset's style image can serve
as the anchor; still write the palette and "Not" lines into every prompt.

## 2. Asset roster

One image per thing that recurs: each character, each location, and the through-line object.
Generate each with the style anchor attached, on a staged scene (not a blank white
background), and keep the list short. A video call takes a limited number of reference images
(plan for at most about seven), so a 60 s Short usually needs: 1-2 locations, 0-2
characters, the through-line object, maybe one prop.

```
[Asset name] for an animated explainer. Match the attached style image exactly: same palette,
texture, line weight and lighting.
[Description: shape, colours, distinguishing features, scale relative to a person].
Shown [in its location / on a simple stage], full view, [aspect ratio].
No text, no logos.
```

Name assets plainly (`loc-server-room`, `char-robot-courier`, `obj-word-tile`) and use the
same name in every block prompt.

## 3. Block prompt (one per 10 s beat)

Attach, in this order: the location, then characters, then props and the through-line object.
Only the assets that appear in this block.

```
10-second animated explainer clip, [aspect ratio], five hard cuts, about 2 seconds each.
Match the attached reference images exactly: same style, palette and designs. Motion starts on
the first frame.

SHOT 1 (0-2 s): [SIZE, ANGLE] [what happens].
HARD CUT. SHOT 2 (2-4 s): [SIZE, ANGLE] [what happens].
HARD CUT. SHOT 3 (4-6 s): [SIZE, ANGLE] [what happens].
HARD CUT. SHOT 4 (6-8 s): [SIZE, ANGLE] [what happens].
HARD CUT. SHOT 5 (8-10 s): [SIZE, ANGLE] [what happens].

Characters gesture and react but do not speak. Ambient sound only, no music, no voice.
No on-screen text, letters, numbers, logos or watermarks.
```

Rules for the shots:

- Each shot differs in **size** (wide, medium, close-up, extreme close-up, macro) and
  **angle** (eye level, low, high, top-down, side) from the shot before it.
- Only the first block in a location opens on a wide establishing shot.
- Over-the-shoulder only when a named character's shoulder is really in the foreground.
  For objects or diagrams, use top-down, macro or side views instead; otherwise the model
  invents a person.
- Describe action in plain physical terms ("the tile slides onto the scale and the scale
  tips left"), not ideas ("the model computes probability").
- Keep the through-line object's state as written in the beat sheet.

## Worked example (one block)

Topic: how a language model picks the next word. Block 3 of 6, build. 9:16.
Assets: `loc-tile-workshop`, `obj-word-tile`, `prop-brass-scale`.
Narration (21 words): "So it doesn't pick one word. It weighs every possible next word, and the most likely ones
get the heaviest weights."

```
10-second animated explainer clip, 9:16, five hard cuts, about 2 seconds each.
Match the attached reference images exactly: same style, palette and designs. Motion starts on
the first frame.

SHOT 1 (0-2 s): MEDIUM, eye level. Dozens of glowing word tiles pour out of a cloth bag onto
the workbench.
HARD CUT. SHOT 2 (2-4 s): TOP-DOWN, high. The tiles spread across the bench in a fan.
HARD CUT. SHOT 3 (4-6 s): CLOSE-UP, side. Three tiles drop onto the brass scale's pans.
HARD CUT. SHOT 4 (6-8 s): EXTREME CLOSE-UP, low. One pan sinks sharply; the tile on it glows
brighter.
HARD CUT. SHOT 5 (8-10 s): WIDE, slightly high. The whole bench, every tile now glowing at a
different brightness.

No characters. Ambient sound only, no music, no voice.
No on-screen text, letters, numbers, logos or watermarks.
```

Label in edit: "probabilities" over shot 4.

## Narration, labels and music

- **Voice**: one narrator voice for the whole video, recorded or generated separately and laid
  over the blocks. One line per block, 20-23 words, landing inside its 10 s window. If a line
  runs long, rewrite it shorter; don't speed up the audio.
- **Labels and captions**: added in the editor, never generated in the picture. Five words or
  fewer per label, on screen at the moment the narration names it.
- **Music**: an instrumental bed, low under the voice. Optional on Shorts.

## Common failures and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| Character or object changes design between blocks | Asset not attached, or too many references | Attach the asset image; drop extra props first, never the location or a visible character |
| Whole video looks like a slideshow | Too few cuts, shots held too long | Spell out all five timed shots; regenerate once |
| Every block looks the same | Same shot size and angle, same location | Vary size and angle per cut; rotate locations after ~20 s |
| Clip starts frozen, then moves | No motion asked for at the start | "Motion starts on the first frame"; describe the first action |
| Garbled words or fake logos | Text asked for, or brand named | Remove text from the prompt; add labels in the edit; describe looks instead of brands |
| Style drifts toward photoreal | Weak style lines | Re-attach the style anchor; keep the "Not" line |
| Rejected by the safety filter | Often a false positive | Resubmit once, then reword the flagged shot |

## Cost and handover

Before generating, count: 1 style anchor + N assets + B blocks (one per 10 s), plus about one
retry in five. In the web app, the generation screen shows the credit cost; with the
connector, price each step as in `video-script` → `references/ai-visuals.md` ("The Higgsfield
workflow"). Show the total and wait for the user's yes, since
credits are their money. After generation, check each block against the asset sheets and
the beat sheet (right object state, right number of cuts) before the voice goes on.
