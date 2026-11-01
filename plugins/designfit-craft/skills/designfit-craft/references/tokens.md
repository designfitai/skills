# Token sheet

Fill this in before building, then use only these values. If the project already has tokens (a Tailwind theme, CSS variables, a design system package), copy them here instead of inventing new ones.

## Look

| Decision | Value | Why |
| --- | --- | --- |
| Mode | light / dark / both | |
| Personality in three words | e.g. calm, precise, warm | |
| Density | airy (marketing) / compact (tools) | |
| Corner radius | e.g. 8px controls, 16px cards | |
| Depth | hairline borders / soft shadows / none | |

## Colour

Name colours by job, not by hue, so the palette can change without renaming.

```css
:root {
  --bg: #ffffff;          /* page */
  --surface: #f6f6f7;     /* raised areas, inputs */
  --line: #e6e6e8;        /* hairlines */
  --text: #111111;        /* body and headings */
  --text-muted: #6b6b70;  /* secondary text, at least 4.5:1 on --bg */
  --accent: #2d5bff;      /* the one thing that matters */
  --accent-text: #ffffff; /* text on accent */
  --danger: #e5484d;
  --success: #30a46c;
}
```

Dark mode is not inverted light mode: lift surfaces slightly instead of using shadows, and lower the accent's saturation a little so it doesn't vibrate on black.

## Type

| Role | Size / line height | Weight | Tracking |
| --- | --- | --- | --- |
| Display | 56 / 1.05 | 600 | -0.03em |
| H1 | 40 / 1.1 | 600 | -0.02em |
| H2 | 28 / 1.2 | 600 | -0.015em |
| H3 | 20 / 1.3 | 600 | -0.01em |
| Body | 16 / 1.55 | 400 | 0 |
| Small | 14 / 1.5 | 400 | 0 |
| Label | 12 / 1.4 | 500 | +0.04em, uppercase |

Typeface: one for everything, or one for headings and one for body. If unsure, the system font stack is a good, fast default:
`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`.

## Space

`4, 8, 12, 16, 24, 32, 48, 64, 96, 128` and nothing else.

## Motion

| Token | Value |
| --- | --- |
| fast | 120ms |
| base | 200ms |
| slow | 320ms |
| ease-out (enter) | cubic-bezier(0.22, 1, 0.36, 1) |
| ease-in (exit) | cubic-bezier(0.55, 0, 1, 0.45) |
| ease-in-out (move) | cubic-bezier(0.65, 0, 0.35, 1) |
