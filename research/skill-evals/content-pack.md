# content pack: evaluation log

Covers `content-strategy`, `content-ideas`, `video-script` and `content-retro`. Test cases live in
each skill's `evals/` folder (two per skill, one of them a don't-over-react case).

| Round | Date | What ran | Result |
|---|---|---|---|
| 0 | 2026-11-28 | Dry run: each skill walked step by step against one sample creator and topic | 10 gaps found and fixed (below). No with/without benchmark yet |

## Round 0: dry run

**Sample creator:** a backend developer (Python, 6 years) with ~6 h/week, face + screen, building
in public. **Sample topic:** "I built RAG search over 2,000 notes in one evening, and the chunking
bug that made it miss obvious answers." Higgsfield connected for generation.

What each skill produced on paper, and what broke:

- **content-strategy.** The interview, positioning sentence, pillars and the cross-posted Shorts
  default all worked for this creator (6 h/week → 2 Shorts/week with the time maths shown).
  Gaps: nothing captured which AI generation tools and credit budget the creator has, and nothing
  covered "can an AI twin present for me?". Fixed: an interview question and a `creator.md` line
  for AI generation, and an AI presenter / generated B-roll note in the angles reference.
- **content-ideas.** The four wells and the gate produced good ideas (the chunking bug, the
  Slack bot's model downgrade). Gaps: the sources reference said "read in step 3" but is used in
  step 1; the Angle score assumed the agent can search YouTube, which it often can't. Fixed both
  (paste the top results, or score 3 and mark unchecked).
- **video-script.** Hooks, the Say/Show table and the To-fill placeholders worked; the "how long
  did the fix take" number correctly became a placeholder. Gaps: the explainer beat ("why
  splitting a heading from its paragraph breaks retrieval") had nothing real to show and no
  guidance on generated visuals; nothing stopped "just generate the demo"; no format for
  recording generated shots; thumbnail drafts with image generation were only a future idea.
  Fixed: `references/ai-visuals.md` (illustrate, never prove; `[GEN-n]` shots; prompt tips; a
  priced Higgsfield workflow with a yes before spending credits; thumbnails; AI presenters;
  disclosure), a generate mode, a Generated assets section in the script file, done-when and
  rationalization rows.
- **content-retro.** The four-rung ladder diagnosed a sample Short (swipe-away high, retention
  normal → hook) correctly. Gaps: `log.md` had no entry format, so medians couldn't be computed
  consistently, and "a multiple of the median" didn't say of which metric. Fixed: a log entry
  format (one entry per platform, includes whether `[GEN]` shots were used so that can be
  compared later) and per-rung-metric multiples.

## Open items

- Run the eight cases with and without the skills (skill-creator loop) and record round 1 here.
  Until then the pack is marked in testing.
- The `generate-fake-demo-request` case needs the Higgsfield tools available to the run, or it
  only tests the reply.
- LinkedIn and X write-ups belong to the `personal` pack's text-post skills. Whichever of the two packs merges second should merge `brand.md` and `creator.md` into one profile.
