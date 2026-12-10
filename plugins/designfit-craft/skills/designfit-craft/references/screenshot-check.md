# Screenshot check

A quick check for broken layouts, done at the review step. It finds broken layouts, not dull ones, so look at the screenshots afterwards and go through review.md.

Use the browser or screenshot tool you already have in this session. If you have none, ask the person to take the screenshots and share them.

## Steps

1. Open the page you built (usually the project's own local preview).
2. Wait until fonts and images have loaded.
3. Take a full-page screenshot at three widths:
   - phone: 375 by 812
   - tablet: 768 by 1024
   - desktop: 1440 by 900
4. At each width, check three things:
   - **Sideways scrolling.** Is the whole page wider than the screen? On a phone this is the most common break.
   - **Elements wider than the screen.** Which blocks, images, tables or code samples run past the right edge (or start left of the left edge)? Ignore fixed headers and anything hidden.
   - **Text that spills out of its box.** Which labels, buttons, badges or table cells have text that runs past their own edge or is cut off without an ellipsis on purpose?
5. If your tool can read the page's layout, compare each element's box with the screen width, and each text element's content size with its own box. Otherwise judge from the screenshots, zoomed in on edges, buttons and tables.
6. Write down every problem with the width and the element (for example "phone: pricing table runs off the right edge"). Fix, shoot again, and check again until all three widths are clear.

## Then

Look at the screenshots as a whole and go through review.md. A page can pass this check and still look generic, crowded or flat.
