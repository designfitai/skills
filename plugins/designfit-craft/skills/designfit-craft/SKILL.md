---
name: designfit-craft
description: Makes interfaces an agent builds look designed rather than generated. Use when building or restyling any screen, such as a landing page, dashboard, form, component, email or product mock-up, or when the user says a UI looks generic, cluttered, flat or "AI-made". Covers choosing a look, hierarchy, type, colour, spacing, copy, motion, faux product UI, and reviewing the result in screenshots before calling it done.
license: MIT. Free to use and share. Made by DesignFIT (https://designfit.ai).
compatibility: Any agent that writes front-end code (Claude Code, Cursor, Codex, Gemini CLI and others). The optional check script needs Node 18+ and Playwright.
metadata:
  author: DesignFIT
  version: "1.0"
  website: https://designfit.ai/resources
---

# DesignFIT craft

The standard: **every screen should look like a real product made by a team that cares, simplified to what the person needs, with one clear thing to look at first and a reason behind every pixel that moves.**

Agents write correct UI code easily. They rarely make it look designed, because the gap is in taste and in checking, not in syntax. This skill closes that gap with a short workflow, rules that each come with a reason, and a review you do by looking at screenshots.

## The six ways generated UI fails

Name the failure before you fix it. When something looks off, it is almost always one of these.

1. **Generic.** The template default: a purple-to-blue gradient, a centred hero, three icon cards, "Unlock the power of…". Nobody could tell whose product it is. *Fix: pick a look from the brief (step 2) and let it show in type, colour and layout.*
2. **Crowded.** Everything the product can do, on one screen, at the same size. *Fix: one job per screen. Cut, then group what's left.*
3. **Flat.** Every element has the same weight, so the eye has nowhere to land. *Fix: one primary element per view; step everything else down in size, weight or contrast.*
4. **Boxed.** Every block is a card with a border and a shadow, and the page becomes a grid of boxes. *Fix: use space and hairline dividers to group; keep cards for things that really are separate objects.*
5. **Off-brand.** The brief named colours, fonts or a tone, and the result ignores them. *Fix: build the token sheet first (references/tokens.md) and use only its values.*
6. **Twitchy.** Motion with no cause: things fade in on scroll for no reason, elements hop a few pixels, a loop jumps at the seam. *Fix: every motion answers "what caused this?" (references/motion.md).*

## Workflow

Do these in order. Steps 1 to 4 happen before you write any markup.

1. **Brief.** Write down in one line each: who is looking, what they must do or understand, where this appears (page, card, email, slide), and the size it appears at.
2. **Look.** Decide light or dark, the one accent colour and where it's allowed, the typeface pair, corner radius, and density. If the project has a design system or tokens, use them and nothing else. Otherwise fill in references/tokens.md. A look is a decision, so write it down.
3. **Hierarchy.** For each screen, name the one thing someone should see first, the second, and the third. Everything else is supporting. If you can't name the first thing, the screen is doing too much.
4. **Content.** Write the real headline, labels and button text before laying them out. Real words change layouts; lorem ipsum hides problems. In mock-ups, use a few real strings and grey placeholder bars for the rest.
5. **Build.** Lay out with the spacing scale, then type, then colour, in that order. Colour last stops you using it to fix weak hierarchy.
6. **Motion.** Add only motion that has a cause: a click, a state change, something arriving or leaving. Default to none.
7. **Review.** Look at it. Take screenshots at 375, 768 and 1440 px wide (the screenshot check in references/screenshot-check.md does this), in light and dark if both exist, with empty, loading, error and long-content states. Go through references/review.md. Fix, and look again. Never call a screen done from the code alone.

## Rules

Each rule has its reason. Keep the reason in mind more than the rule; when they conflict with a project's own system, the project wins.

### Layout and space
- **Use a spacing scale (4, 8, 12, 16, 24, 32, 48, 64, 96) and nothing between.** Odd values (13px, 22px) read as mistakes even when no one can say why.
- **Group with space before borders.** Items closer together read as related; a border is a heavier tool for when space isn't enough.
- **More space between groups than inside them.** If the gap between a label and its field equals the gap between fields, the form reads as a list of loose parts.
- **Align to a few edges.** Every new left edge is something the eye has to resolve. Fewer edges look calmer.
- **Let sections breathe at the top level (64 to 128px between page sections on desktop), and stay compact inside tools.** Marketing pages are read; dashboards are scanned.
- **Don't box the whole page.** A page inside a rounded card inside a page looks like a pasted screenshot.

### Type
- **Two typefaces at most, usually one.** Each extra face is another voice.
- **A clear scale with real jumps (for example 12, 14, 16, 20, 28, 40, 56).** Sizes 1 or 2px apart look like an accident, not a hierarchy.
- **Headings tight, body loose.** Large type needs negative tracking (about -0.02em) and line height near 1.1; body text needs 1.5 or so.
- **Lines of 45 to 75 characters.** Longer lines lose the reader on the way back.
- **Weight and colour before size.** A label in medium muted grey is often better than a smaller one.
- **Sentence case for headings and buttons.** Title Case and ALL CAPS shout; keep caps for tiny labels with added letter spacing.

### Colour
- **One accent, used for the one thing that matters on the screen.** If everything is blue, nothing is.
- **Neutrals do most of the work.** A good page is mostly background, text and one or two greys.
- **Text contrast at least 4.5:1, large text 3:1.** Low-contrast grey text is the most common reason a "clean" design is unreadable.
- **No gradients unless the brand has them.** A default gradient is the clearest sign of a generic result.
- **Status colours mean status.** Red is for errors and destructive actions, green for success; don't spend them on decoration.

### Components
- **One primary button per view.** Two primaries means you haven't decided what the screen is for.
- **Buttons say what happens ("Send invoice"), not "Submit" or "Click here".** The label is the last thing read before acting.
- **Inputs 40 to 48px tall, touch targets at least 44px.** Smaller targets fail on phones and for anyone with less precise hands.
- **Every interactive element has hover, focus, active and disabled states.** A missing focus ring is a bug, not a style.
- **Design the empty, loading and error states.** They're what new users see first.
- **Icons from one set, one stroke weight, one size per context.** Mixed icon sets look like a collage.

### Copy
- **Say the specific thing.** "Invoices paid in 2 days on average" beats "Streamline your workflow".
- **Short.** Headline under 10 words, supporting line under 25.
- **No filler phrases:** "unlock", "elevate", "seamless", "cutting-edge", "in today's fast-paced world". They mark text as generated.

### Motion
See references/motion.md for timings. The short version:
- **Every motion has a cause and a direction.** Things enter from where they came from and leave toward where they go.
- **Fast: 120 to 250ms for UI, up to 400ms for large moves.** Slow UI motion feels like lag.
- **Animate transform and opacity only.** Animating width, height or top causes jank and layout jumps.
- **Keep elements mounted while they animate out.** Removing them instantly is the pop you were trying to avoid.
- **Respect prefers-reduced-motion.** Replace movement with a short fade.

### Faux product UI (mock-ups, hero demos, feature cards)
See references/mockups.md. The short version:
- **It should read as a real product, simplified.** Too much detail is noise; too little is a wireframe.
- **Match the chrome to the product.** A native app has no address bar; a phone has no cursor.
- **Crop on purpose.** Let a window or phone run off the edge instead of shrinking the whole app into a card.
- **A few real strings, placeholder bars for the rest.** Real words where the eye lands; grey bars everywhere else.
- **Tell one small story in three to five beats, and end a loop where it started.**

## When the user corrects you

Write the correction down as a new rule with its reason, in the project's own notes (or append it to this skill under "House rules"). The same flaw should never come back twice. That is how this skill was made: by watching real attempts fail and turning each failure into a rule.

## Files

- references/tokens.md: a token sheet to fill in before building.
- references/motion.md: durations, easings and patterns.
- references/mockups.md: building product illustrations that look real.
- references/review.md: the checklist for the review step.
- references/screenshot-check.md: a script to save in the project and run; it screenshots a page at three widths and flags text that overflows its box and elements wider than the viewport.
