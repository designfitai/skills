# DesignFIT skills for AI agents

Free skills from [DesignFIT](https://designfit.ai), the design studio by SearchFIT.

## designfit-craft

Your coding agent can already build screens that work. This skill helps it build screens that look like a designer was involved. It gives the agent a seven-step workflow, names the six usual ways AI-made screens go wrong, and lists 36 rules, each with the reason behind it. It also has a review checklist and a small script that screenshots your page at three widths and points out layout breaks.

More about it, with before and after examples: https://designfit.ai/resources/design-skill

### Install in Claude Code

```
/plugin marketplace add designfitai/skills
/plugin install designfit-craft@designfit
```

### Other agents

Copy `plugins/designfit-craft/skills/designfit-craft` into the skills folder your agent reads (for example `.agents/skills/`), or download the zip from https://designfit.ai/resources/design-skill.

### Make it yours

When your agent gets something wrong, add the fix to `SKILL.md` under a "House rules" heading with a line on why, so it doesn't repeat the mistake.

Would you rather we designed it for you? https://designfit.ai/start
