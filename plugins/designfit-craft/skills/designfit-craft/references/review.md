# Review checklist

Do this by looking at screenshots, not by reading the code. Run the screenshot check (`node design-check.mjs <url>`, saved from screenshot-check.md) for screenshots at 375, 768 and 1440px, then go through the list. Fix, re-shoot, look again.

## Squint test
- [ ] Blur your eyes (or scale the screenshot to 25%). Is the one most important thing still the first thing you see?
- [ ] Is there a clear second and third, and is everything else quieter?

## The six failures
- [ ] **Generic:** could you tell whose product this is with the logo covered?
- [ ] **Crowded:** is there anything you could remove without losing the point?
- [ ] **Flat:** is there one primary element per view?
- [ ] **Boxed:** are cards used only for real objects, not for every group?
- [ ] **Off-brand:** does every colour, size and font come from the token sheet?
- [ ] **Twitchy:** does every motion have a cause?

## Detail
- [ ] Spacing only from the scale; gaps between groups bigger than gaps inside them.
- [ ] Text contrast at least 4.5:1 (3:1 for large text and icons).
- [ ] No line of body text over about 75 characters.
- [ ] One primary button per view, labelled with what it does.
- [ ] Focus states visible when tabbing through.
- [ ] Hover and pressed states on everything clickable.
- [ ] Icons from one set, one stroke weight.
- [ ] No orphans (one word alone on the last line of a headline).
- [ ] No filler words ("unlock", "seamless", "elevate", "cutting-edge").

## States
- [ ] Empty, loading, error and success states exist and look designed.
- [ ] Long names, long numbers and translated text don't break the layout.
- [ ] Dark mode (if any) checked on its own, not assumed.

## Phone width (375px)
- [ ] Nothing scrolls sideways.
- [ ] Touch targets at least 44px.
- [ ] Text at least 16px in inputs (smaller zooms the page on iOS).
- [ ] The first screen still says what this is and what to do.

## Motion
- [ ] Recorded and stepped through: no hops, blank frames or pops.
- [ ] Loops end where they started.
- [ ] Reduced motion respected.
