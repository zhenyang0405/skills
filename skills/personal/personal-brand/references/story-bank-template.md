# Story bank template

Copy this into the `my-context` skill as `references/story-bank.private.md` (gitignored). Writing
skills read it before drafting so they draw on real material instead of asking every time, or
worse, making something up.

Good entries are specific: a date, a number with what it measures, a name (or "anonymous"), and the
user's own phrasing. Compare:

- Useful: "Cut our RAG eval run from 40 min to 6 by caching embeddings, Mar 2026, team of 3."
- Useless: "Improved pipeline efficiency significantly."

```markdown
# Story bank

- Updated: YYYY-MM-DD
- Thin sections: <list, so the next interview starts there>

## 1. Work timeline
- <role, where (or "anonymous"), from-to, what you were actually responsible for>

## 2. Proof: numbers you can state without checking
- <number, what it measures, when, whose>

## 3. Things you built or shipped
- <what, your part, what it cost or returned>

## 4. Hands-on with AI
What you tried yourself: models, tools, agents, evals, costs, what broke. First-hand beats news.
- <what you tried, when, what happened, what you'd tell someone trying it>

## 5. Turning points and mistakes
- <what happened, what you believed before, what you believe now, what it cost>

## 6. Positions
- <claim; who disagrees; why you hold it anyway; what holding it costs>

## 7. Stories you already tell
- <the story in two lines; the point it makes>

## 8. Questions people ask you
Recurring questions from colleagues, friends, DMs. Each is a post someone already wants.
- <question, who asks, your short answer>

## 9. Naming
- Free to name: <people, employers, clients, tools>
- Ask first: <...>
- Never name: <...>

## 10. Off limits
- <subjects that stay out regardless of reach>
```

## How the other skills use it

- `post-ideas` turns entries into ideas and marks which entry each idea rests on.
- `social-post` takes its one concrete detail from sections 2-4 and its argument from section 6.
  Anything it can't source here, it asks about or leaves out.
- `linkedin-profile` takes Experience outcomes from sections 2-3 and checks names against section 9.
