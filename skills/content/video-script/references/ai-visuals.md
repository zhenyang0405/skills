# Generated visuals (Higgsfield and similar tools)

Read this when a script beat has nothing real to show, when making thumbnail drafts, or when the
creator asks to generate B-roll, images or an AI presenter. The examples use the Higgsfield MCP
tools because that is what this creator has connected; the rules apply to any generator.

## The one rule: generated visuals illustrate, they never prove

A tech audience watches for proof: the real demo, the real output, the real error. Generated
footage can set a scene or make an abstract idea visible. It can't stand in for something the
video claims happened. If a viewer could reasonably think a generated shot is evidence, it doesn't
go in.

| Good uses | Never generate |
|---|---|
| A visual metaphor for an abstract idea ("embeddings as points in a city at night") | A demo, terminal output, app UI or chat transcript the video presents as real |
| A scene-setting cold open or transition (2-5 s) | A benchmark chart, a screenshot of a tweet, a news headline or a doc page |
| Thumbnail backgrounds and composition drafts | A realistic person reacting, unless it's clearly the creator's own disclosed AI likeness |
| A stylized character or mascot that is obviously not real | Any real person other than the creator, or the creator saying things they didn't say |
| An animated loop or GIF for a title card | Logos and product shots of real companies' products in situations that didn't happen |

Two more reasons to use it sparingly: viewers in this niche spot "AI slop" quickly, and a channel
that is mostly generated footage over a voiceover is the kind YouTube treats as inauthentic,
mass-produced content (see `content-strategy` → `references/platforms.md`). The creator's own
screen, face and results are the value. Generated shots are seasoning.

## Marking generated shots in the script

In the script table, a generated shot's **Show** cell starts with `[GEN-n]` and a one-line
description, e.g. `[GEN-1] slow push-in on a glowing city map, points lighting up as the line says
"similar"`. Proof rows (the demo, the result) are never `[GEN]`.

Then, in the script file's **Generated assets** section, one entry per shot:

```markdown
- GEN-1 · row 0:12 · video · 9:16 · 5 s · silent
  - Prompt: <subject, action, camera move, setting, lighting, style>. No text or logos in frame.
  - References: <media ids or "none">
  - Model: <id from models_explore> · Estimated cost: <credits> · Job: <id once generated>
  - Disclosure needed: <yes / no, and why>
```

Writing prompts that come out usable:

- **One shot, one action, one camera move.** "Slow dolly toward a laptop on a desk at night, screen
  glow on the wall" beats a paragraph describing a whole scene.
- **Ask for no text, add text in the editor.** Generators garble words, code and UI. Any on-screen
  text, code or numbers come from the real screen or the edit.
- **Match the beat.** Aspect ratio 9:16 for Shorts/TikTok/Reels, 16:9 for long-form. Duration as
  long as the beat, usually 4-6 s; video models generate short clips (check the model's range).
- **Turn generated audio off for B-roll** under a voiceover (`generate_audio: false` where the model
  has it). It saves cleanup and avoids random sounds under the creator's voice.
- **Keep a series consistent.** Reuse the same model, style words and reference image across a
  video's shots, and record them so a retake matches.

## The Higgsfield workflow

Credits are the creator's money, so nothing is generated without a price and a yes.

1. **Pick the model at run time.** Call `models_explore` with `action: "list"` and the type (`image`
   or `video`). Use the first model of that type unless another entry's `purpose` fits the shot
   better (e.g. a vector or logo model for an icon, a text-to-image people model only for a clearly
   fictional person). Don't hard-code model names from this file; the catalog changes.
2. **Check constraints** with `models_explore` `action: "get"` for durations, aspect ratios,
   reference roles and audio options.
3. **Price everything first.** `estimate_image_cost` / `estimate_video_cost` for each asset and
   `balance` for what's available. Show the user a table: asset, model, settings, credits, total.
   Generate only after an explicit yes for that total. Ask again if a retake would exceed it.
4. **Draft cheap, then finalize.** Use low quality or a draft mode where the model offers one (some
   video models have a 480p draft that can be finalized later), pick the winners, then render those
   at full quality.
5. **Generate.** `generate_image` / `generate_video` for one asset (count 2-4 for variants of the
   same prompt); `generate_image_batch` / `generate_video_batch` for several different shots; then
   `jobs_wait` and show the results once. Real reference images (the creator's photo, a screenshot
   they took) are uploaded with `media_upload` + `media_confirm` and passed by media id, not URL.
6. **Review every output before it goes in the edit**: wrong hands or faces, garbled text or logos,
   anything that looks like a real product's UI, anything that changes the meaning of the beat.
   Reject and regenerate rather than "fix it in post".
7. **Record the job id** in the Generated assets entry so the shot can be found, finalized or
   remade, and note whether it needs a disclosure label.

If the user asks for free generations or an unlimited allowance, follow the tool's own
`use_unlim` / free-generation flow and never fall back to credits without asking.

## Thumbnails

- Start from the thumbnail concept in step 3 of the skill (at most 3 words, doesn't repeat the
  title, shows something true about the video).
- Generate **backgrounds and composition drafts**, not the whole thumbnail. The face should be the
  creator's real photo (upload it as a reference and use an editing-capable image model, or
  composite it in the editor). The result shown must be the video's real result.
- Make 2 versions that differ in one thing, for YouTube's thumbnail A/B test.
- Text on the thumbnail: a text-capable image model can draft it, but check every letter, or add it
  in the editor.

## An AI presenter or "AI influencer" version of the creator

Higgsfield can build a consistent AI character (`ai_influencer_prepare` → `ai_influencer_generate`)
or train a likeness from the creator's photos (Soul ID). Treat this as a strategy decision, not a
script detail:

- Only when the creator explicitly chooses it, ideally recorded in `creator.md` under On camera.
- A personal brand is built on trust in a real person. An AI presenter fits clearly labeled
  experiments ("I let my AI twin present this, can you tell?") better than everyday videos.
- A realistic AI version of a person needs the platform's AI label on every post where it appears.
- Never generate a likeness of anyone other than the creator.

## Disclosure, posting and what stays manual

- Realistic generated people, places or events a viewer could mistake for real → switch on the
  platform's AI label when posting (YouTube "altered or synthetic content", TikTok's AI-generated
  label, Instagram's AI info). Obvious stylized art, animation and visual metaphors usually don't
  need it; when unsure, label. Disclosure doesn't reduce reach.
- Higgsfield also has tools that publish to TikTok and predict virality. This pack never publishes:
  the creator posts. A virality prediction on a finished cut is an optional pre-post opinion, not
  data; `content-retro` judges a video only by its real numbers against the creator's own median.
