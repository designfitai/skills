# DesignFIT craft: a design skill for AI agents

Makes the screens your coding agent builds look designed, not generated. Free from DesignFIT (https://designfit.ai/resources).

It follows the open Agent Skills format (https://agentskills.io), so it works in any agent that reads skills.

## Install

Unzip, then put the `designfit-craft` folder in your agent's skills folder:

- **Claude Code:** run `/plugin marketplace add designfitai/skills` then `/plugin install designfit-craft@designfit`, or copy this folder to `~/.claude/skills/designfit-craft` (every project) or `.claude/skills/designfit-craft` (one project)
- **Codex, Cursor, Gemini CLI, others:** the skills folder your agent reads (often `.agents/skills/` or the tool's own folder; see its docs)
- **Claude.ai:** Settings → Capabilities → Skills → upload the zip

Then ask for UI as usual ("build a pricing page", "this dashboard looks generic, fix it"). The agent loads the skill when the task matches.

## What's inside

- `SKILL.md`: the workflow, the six ways generated UI fails, and the rules, each with its reason
- `references/`: a token sheet, motion timings, faux product UI, the review checklist, and a screenshot check (code your agent saves and runs; it shoots a page at phone, tablet and desktop width and flags layout breaks, needs Node 18+ and Playwright)

## Make it yours

When your agent gets something wrong and you correct it, add the correction under a "House rules" heading in SKILL.md, with the reason. The skill gets better every time you use it.

Want it done for you? https://designfit.ai/start
