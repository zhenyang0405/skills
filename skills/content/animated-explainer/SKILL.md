---
name: animated-explainer
description: Plan and script a short animated explainer video on AI, tech, science or engineering that makes viewers curious ("how does this actually work?") - a curiosity hook, the reveal, a visual beat sheet with one picture per idea, narration timed to the picture, and ready-to-paste shot prompts for Higgsfield AI video generation (style anchor, recurring assets, timed multi-shot blocks). Use when the user says "animated explainer", "explain how X works as a video", "faceless explainer", "make a Higgsfield video about...", "shot prompts for Higgsfield", "storyboard this concept", "turn this concept into an animation", or wants a Short/TikTok/Reel/YouTube video where AI-generated animation, not their face or screen, carries the explanation. Also for writing or fixing a single shot prompt for such a video. It plans and never spends generation credits without an explicit yes.
---

# Animated explainer

A good explainer opens a gap in what the viewer knows, makes them want it closed, and closes it
with one picture they'll remember. AI video can draw that picture cheaply, but only if the plan
says exactly what to draw, keeps the look consistent from shot to shot, and stays true to the
science. This skill turns one "how does X work?" topic into a plan file with the script, the
beat sheet and every prompt needed to generate it in Higgsfield.

## When to use

- **Plan**: one topic into a full explainer plan (Short, or a 1-3 min YouTube video).
- **Prompt only**: the user wants one or a few shots for an animated explainer. Skip to
  [Mode: prompt only](#mode-prompt-only); don't build a whole video around a single shot.
- **Fix**: a generated video drifted, looks samey or got the science wrong. Find which step
  caused it (style anchor, assets, shot prompt or script) and fix it there.

Do not use for: talking-head or screen-recording videos, including generated B-roll and thumbnail
drafts inside them (`video-script` and its `references/ai-visuals.md`), choosing what to make
(`content-ideas`), or reading a posted video's numbers (`content-retro`).

## Before you start

- Read `my-context` → `creator.md`: viewer, angle, voice, never-say list. If it's empty, assume a
  curious non-specialist viewer, say so in the plan, and don't block.
- Agree on **topic, format and length**: Short (30-60 s, 9:16, cross-posted to Shorts, TikTok
  and Reels) or long-form (90 s-3 min, 16:9). Each 10 s of video is one generation block.
- Know how the user will generate it: the Higgsfield web app (they paste prompts), or the
  Higgsfield connector in this session. Either way this skill only plans; generation is step 8.

## Steps

1. **Find the question and the misconception.** Write the one question the video answers, in
   the words a viewer would type ("How does ChatGPT know what to say next?"). Then write what
   most people wrongly believe about it, and the true answer in one plain sentence.
   - Explainers that name a wrong belief and then break it teach better than ones that just
     state facts, and the wrong belief is your hook material.
   - If the user's own premise is wrong, say so now and plan the video around the correct
     version. A confident video built on a false premise is worse than no video.
   - Checkpoint: question, misconception and true answer exist, each one sentence.

2. **Get the facts right.** List every claim the video will make. For each: a primary source
   (paper, official docs, a textbook, a standards body), the creator's own result, or a
   `{{placeholder}}` under **To fill**. Never invent a number to make a line land harder.
   - Note every simplification you make and what it leaves out ("tokens shown as whole words;
     really they're word pieces"). A simplification is fine; a false picture is not.
   - Checkpoint: no claim without a source, own result or placeholder.

3. **Choose the one picture.** Pick the central visual metaphor that makes the mechanism
   visible, and a **through-line object** that appears in every block and changes as the
   explanation builds (a token sliding along a conveyor belt, a photon bouncing off a mirror).
   Test the metaphor against step 2: where does it break? Say that out loud in the script
   if a viewer would be misled. See [references/visual-beats.md](references/visual-beats.md).

4. **Write the arc and the hook.** Use the curiosity arc in
   [references/curiosity.md](references/curiosity.md): hook, gap, build, turn, reveal, kicker.
   Write three hooks of different types; pick one with a one-line reason. The opening line is
   eight words or fewer and is about the viewer's world, not about the video.
   - Checkpoint: the reveal answers exactly the question the hook asked.

5. **Build the beat sheet**, one row per 10 s block:

   | Block | Arc role | Narration (20-23 words) | Picture (what the viewer sees) | Through-line state | Label added in edit |
   |---|---|---|---|---|---|

   - One idea per block. If two blocks can swap places with no loss, the build isn't
     building; rewrite one.
   - Narration and picture say the same thing at the same moment. The picture shows; the
     narration explains. Don't narrate what's on screen word for word.
   - Words that must be read (a number, a term) go in the **Label** column and are added in
     editing, because video models garble text. Keep each label to five words or fewer.
   - Word budget: 20-23 spoken words per 10 s block (about 2.2 words a second). A 45 s Short is
     roughly 100 words. Over budget? Cut a beat, don't speed up.

6. **Write the Higgsfield prompts** with [references/higgsfield-prompts.md](references/higgsfield-prompts.md):
   - one **style anchor** prompt (the look, palette, texture, lighting, what it is not);
   - an **asset roster**: one image prompt per recurring character, place and the through-line
     object, generated once and reused as references so nothing morphs between blocks;
   - one **block prompt** per row: five timed hard-cut shots of about 2 s each, every shot a
     different size and angle, motion from the first frame, which assets it uses, aspect ratio,
     and "no on-screen text, characters do not speak".
   - Checkpoint: every block names its assets, its aspect ratio and five shots that differ in
     size and angle from their neighbours.

7. **Check truth, sound and fit.**
   - Re-read narration against step 2. Hype the sources don't support gets toned down.
   - Read the narration aloud at speaking speed; fix any line that stumbles. Numbers written as
     spoken ("two hundred billion"), no filler, nothing from the creator's never-say list.
   - Disclosure: if any shot looks like real people, real places or real events, the
     platform's AI-content label must be switched on. Stylized animation usually doesn't need
     it; say which applies.
   - No real brand logos, product UIs or studio styles named in prompts; describe the look.
   - Generated pictures illustrate the mechanism; they never stand in for proof (a real demo,
     benchmark or screenshot). If the video claims something happened, show the real thing.
   - Is it the creator's video? Their angle, voice and the misconception they chose should be
     unmistakable. A channel of templated AI voiceover explainers is what YouTube's
     inauthentic-content rules target (`content-strategy` → `references/platforms.md`).
   - Estimate cost before anything is generated: number of style, asset and block generations,
     plus about one retry in five. If the connector is available, get the live estimate.

8. **Save and hand over.** Write `content/scripts/<YYYY-MM-DD>-<slug>.md` with, in order:
   question, misconception and true answer; format, length and aspect ratio; the chosen hook
   and the two runners-up; the beat sheet; style anchor, asset roster and block prompts as
   copyable blocks; labels and edit notes (captions, music bed, voice); To fill; simplifications;
   disclosure; cost estimate; sources. If the idea came from `content/ideas.md`, set its status to
   `scripted`. End with the To-fill list and: "Generate it, or change something first?"
   - Generating spends the user's credits, so it needs their explicit yes to this plan and this
     estimate. With the Higgsfield connector, follow its own explainer workflow and feed it this
     plan, pricing and model steps from `video-script` → `references/ai-visuals.md` ("The
     Higgsfield workflow"); without it, the user pastes the prompts in order (style, assets,
     blocks).

## Mode: prompt only

For one shot or a handful of shots for an animated explainer: ask nothing you can sensibly
assume. (B-roll for a filmed video follows `video-script` → `references/ai-visuals.md`.) Return each
prompt ready to paste (subject, action from the first frame, camera, look, lighting, aspect
ratio, duration, "no on-screen text"), plus one line on how to keep several shots consistent
(generate a style image first and attach it to each). No beat sheet, no hooks, no file unless
asked.

## Done when

- [ ] A plan file exists in `content/scripts/` with every section listed in step 8
- [ ] Question, misconception and true answer stated; a wrong premise from the user was corrected, not built on
- [ ] Every claim has a source, the creator's result or a `{{placeholder}}`; simplifications are listed
- [ ] The opening line is eight words or fewer; the reveal answers the hook's question
- [ ] Every beat has narration within 20-23 words, a picture and a through-line state
- [ ] One style anchor, an asset roster, and one block prompt per beat with five varied, timed shots, the aspect ratio and no generated text
- [ ] A cost estimate is given, and nothing was generated without the user's explicit yes

## Common rationalizations

| Excuse | Reality |
|---|---|
| "Start with a bit of context so it makes sense." | Context before curiosity is why viewers swipe. Open on the gap; give context once they want the answer. |
| "The model will keep the style consistent." | It won't on its own. Style anchor and asset references are what stop the character changing every block. |
| "Put the key number in the image prompt." | Video models misspell and warp text. Add labels in editing. |
| "Close enough for a 40-second video." | Short videos get shared most and corrected in the comments fastest. Wrong mechanisms spread; keep the simplification honest. |
| "One long shot per block is calmer." | A frame held 4-5 s reads as a slideshow. Five cuts per block, each a new size or angle. |
| "They asked for a video, so generate it." | Generation spends their credits. Plan, estimate, then wait for a yes. |
| "Pack in everything so it's thorough." | One question, one picture, one reveal. The rest is another video. |

## References

- [references/curiosity.md](references/curiosity.md): why curiosity works, hook types for
  how-it-works topics, the curiosity arc, the kicker, hooks to never write. Read in steps 1 and 4.
- [references/visual-beats.md](references/visual-beats.md): choosing the one picture and the
  through-line, metaphor checks, how narration and picture work together, pacing and shot
  variety, styles that suit tech and science. Read in steps 3 and 5.
- [references/higgsfield-prompts.md](references/higgsfield-prompts.md): style anchor, asset
  roster and block prompt templates, a worked example, common failures and fixes, cost and
  handover. Read in step 6 and for prompt-only mode.
