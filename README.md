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

### What it runs and connects to

The skill is instructions and reference files in Markdown. It doesn't install anything, call any service or send any data.

The plugin ships no scripts or programs. `references/screenshot-check.md` holds the code of an optional screenshot check as text. At the review step your agent can save it in your project and run it, which needs Playwright (`npm i -D playwright`). It opens the page address you give it (usually your own local dev server) in a headless Chromium browser on your machine, saves screenshots to a local folder and prints a list of layout problems. It doesn't send anything to DesignFIT or anyone else, and it doesn't install anything itself.

### Make it yours

When your agent gets something wrong, add the fix to `SKILL.md` under a "House rules" heading with a line on why, so it doesn't repeat the mistake.

Would you rather we designed it for you? https://designfit.ai/start
