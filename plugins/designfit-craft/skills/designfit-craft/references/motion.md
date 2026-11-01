# Motion

Motion explains change. If nothing changed and nobody acted, nothing should move.

## The test

Before adding any animation, answer:
1. **What caused it?** A click, a key, a drop, data arriving, a timer the user knows about.
2. **Where did it come from, and where is it going?** The motion should point there.
3. **Would the screen be clearer without it?** If yes, cut it.

## Durations

| What | Duration |
| --- | --- |
| Hover, press, colour change | 100 to 150ms |
| Dropdown, tooltip, small popover | 150 to 200ms |
| Modal, sheet, drawer | 200 to 300ms |
| Large move across the screen, page transition | 300 to 450ms |
| Anything over 500ms | only in demos and storytelling, never in a tool |

Exits are faster than entrances (about 70% of the time). People wait for things to arrive, not to leave.

## Easing

- **Entering: ease-out.** Fast start, gentle landing. `cubic-bezier(0.22, 1, 0.36, 1)`
- **Leaving: ease-in.** Gentle start, fast exit. `cubic-bezier(0.55, 0, 1, 0.45)`
- **Moving on screen: ease-in-out.** `cubic-bezier(0.65, 0, 0.35, 1)`
- **Direct manipulation (drag, swipe, toggles): springs.** Low bounce for UI (damping high enough that it settles in one overshoot or none). Carry the release velocity into the spring so a flick keeps its momentum.
- **Never linear** except for progress bars, spinners and continuous scrolling.

## Patterns that work

- **Stagger groups by 30 to 60ms.** Lists arriving at once feel heavy; staggered, they read as a set.
- **Roll only the digits that changed.** When a number goes from 1,240 to 1,250, only the tens digit should move.
- **Move, don't cross-fade, when an object changes place.** A card dragged to a column should travel there (a FLIP animation: measure first and last position, animate the difference with transform).
- **Scale from the trigger.** A menu opens from its button, so set transform-origin to that corner.
- **Small distances.** Enter from 4 to 12px away, not 50. Big slides feel like a slideshow.

## Bugs to look for

These only show in motion, never in a settled screenshot. Record the interaction or step through it frame by frame.
- **The hop:** an element jumps a few pixels when an animation starts or ends (usually a layout change, a font loading or a scrollbar appearing).
- **The blank frame:** for one frame, everything is gone between the old state and the new one. Keep the old one mounted until the new one is in.
- **The pop:** an element removed from the DOM before its exit animation ran.
- **The seam:** a loop whose last frame doesn't match its first, so it visibly jumps when it restarts.
- **Layout animation:** animating width, height, top or left. Use transform and opacity.

## Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Better still: keep short opacity fades and drop only the movement.
