---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Write this up for LinkedIn and X please. Our agent kept calling the same search tool in a loop and burned $340 of API credit overnight before our alert fired at 6am. Fix was boring: a max-steps limit (25) and a per-run budget cap ($2). Lesson: agents need the same limits you'd give a cron job. I want to link Anthropic's "Building effective agents" post: https://www.anthropic.com/engineering/building-effective-agents. No Premium on X.
