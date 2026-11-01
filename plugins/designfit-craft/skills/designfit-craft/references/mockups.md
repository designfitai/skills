# Faux product UI

Product illustrations, hero demos, feature cards and bento grids are built in code but are not the product. They should look like the product, simplified to the one idea the viewer needs.

## Too much, too little

- **Too much:** every cell has real text, every menu item is written out, the whole app is there. The viewer can't find the point.
- **Too little:** grey boxes and lines. It reads as a wireframe, not a product.
- **Right:** real chrome, real structure, real words only where the eye lands (the title, the thing that changes, the one number), and placeholder bars (rounded, muted, varying widths) for everything else.

## Before you build

1. **Medium:** still or animated? Looping or played once? Where on the page, at what size? On a phone, what's left?
2. **Look:** light or dark, the accent, the product's real chrome, icons and type. Mock-ups of an existing product should use its real look.
3. **Story:** what does it feel like to use? Pick three to five beats. "Open the menu, pick a teammate, the avatar lands on the card, the count goes up."
4. **Crop:** decide the frame before building. What's in, what runs off the edge.

## Framing

- **Crop on purpose.** Let a window, a phone or a sidebar run off the edge. It reads as "this is a bigger product" and gives you room for the part that matters.
- **Don't shrink the whole app into a card.** Tiny, complete screens look like pasted screenshots.
- **Match the chrome.** A web app gets a browser frame; a native Mac app gets a title bar and no address bar; a phone gets a status bar and no cursor. Keep window controls in the same place across every mock-up on the site.
- **Zoom for detail.** To show something small, push in on it and ease back out, rather than making everything bigger.

## Cursors and touch

- **The cursor moves like a hand:** a shallow arc, faster in the middle, timed by distance (longer moves take longer, about 400 to 800ms).
- **Show presses:** a slight scale-down of the cursor and a pressed state on the target.
- **The cursor changes shape:** pointer over links and buttons, text beam over inputs, grab and grabbing while dragging.
- **One cursor style per site.**
- **Phones use touch**, not a cursor: a soft circle for taps, momentum on swipes.

## Choreography

- **One cause per change.** The cursor clicks, then the thing happens. Nothing changes on its own unless it's clearly data arriving.
- **Overlap beats slightly** (the next one starts as the last settles) so it flows instead of stepping.
- **Hold on the payoff** for a second or two before looping.
- **End where you started** so the loop has no seam.
- **Keep parts mounted** and move them in and out; don't swap them.
- **Target elements by measuring them**, not by hard-coded coordinates, so the cursor still lands right at every size.

## Annotations

Use sparingly. The product is the subject. Each label says one thing, in a few words, pointing at one element.

## Bento grids

- Plan the grid as one composition, not a list of tiles.
- Only a third to a half of tiles should show UI; the rest carry a number, a short line or an image.
- Show window chrome once, not on every tile.
- Don't put two similar tiles next to each other.

## Check

Record it (screen recording, or screenshots every 100ms) and look at every frame: hops, blank frames, the loop seam, text overflowing at phone width. A settled screenshot hides all of these.
