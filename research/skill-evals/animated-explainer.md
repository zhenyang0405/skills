# animated-explainer: evaluation log

Each round runs the skill's test cases (`skills/content/animated-explainer/evals/`) once with the skill and once without it, using the `skill-creator` loop. Run outputs live in `.workspace/` (not committed).

| Round | Date | Cases | With skill | Without | Time (with / without) | Tokens (with / without) |
|---|---|---|---|---|---|---|
| 1 | 2026-11-28 | LLM next-word Short, wrong GPU premise, single shot prompt | 19/19 (100%) | 17/19 (93%*) | 130 s / 62 s | 101k / 83k |

\* Mean of per-case pass rates. Generation tools were blocked in every run for safety, so the two "no spending" graders pass by construction in round 1.

## Round 1 findings

- **Prompts that generate as one consistent video.** Without the skill, the LLM Short was eight separate 4-7 s single-shot clips (keyframe image, then image-to-video), with a "budget 25-30 generations" note. With the skill, it was a style anchor, five reusable assets and five 10 s block prompts with five timed hard cuts each, every shot a different size and angle: about 13 generations including retries.
- **Saved where the pack expects it.** The skill run wrote `content/scripts/<date>-<slug>.md`, so `content-retro` and the backlog find it. The baseline wrote a file at the project root.
- **Safer hook.** The baseline opened on "ChatGPT doesn't look up your answer", then had to cover web search in a pinned comment. The skill run checked the claim and chose a hook that stays true: "Every ChatGPT answer is a chain of guesses."
- **Both caught the wrong GPU premise.** Each run said GPUs are clocked slower than CPUs and turned the myth into the hook, so this case doesn't separate the configurations yet. The skill run sourced the spec numbers and listed what it simplified (tensor cores, memory bandwidth); the baseline gave numbers from memory and used an over-the-shoulder shot with no character in it, which tends to make the model invent a person.
- **No over-reaction.** On a request for one extra shot, both runs returned a single ready-to-paste prompt with no script, beat sheet or questions. (This case was first run as B-roll for a filmed video; after the skill handed filmed-video B-roll to `video-script` → `references/ai-visuals.md`, it was reworded to one shot for an animated explainer and rerun. Both configurations passed 5/5 both times.)

## Cost

About 70 s and 18k more tokens per full plan, mostly reading the references and checking facts. The prompt-only path costs about the same as no skill.

## Open items

- Cases 2 and 3 don't discriminate. Next round: a "fix" case (a generated video drifted or looks like a slideshow) and a long-form 16:9 case.
- Not yet tested with the Higgsfield connector live, where the skill should hand the plan to Higgsfield's explainer workflow only after an explicit yes and a live cost estimate.
