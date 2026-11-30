---
version: alpha
name: Polestar
description: "Light monochrome interface measured from polestar.com: Polestar Unica type, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#666666"
  surface-container-low: "#F0F0F0"
  primary: "#000000"
  on-primary: "#FFFFFF"
typography:
  headline-display:
    fontFamily: Polestar Unica
    fontSize: 30px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.04em
  body-md:
    fontFamily: Polestar Unica
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.17
    letterSpacing: -0.008em
  label-md:
    fontFamily: Polestar Unica
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.13
    letterSpacing: -0.019em
rounded:
  full: 9999px
spacing:
  xs: 2px
  sm: 5px
  md: 16px
  lg: 32px
  xl: 40px
  gutter: 8px
  margin: 32px
  container: 1984px
components:
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.primary}"
---

# Polestar Design System

## Overview

Polestar describes itself as: “We are an electric performance car brand, determined to improve the society we live in. We innovate to drive progress and create a better future.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Polestar Unica**. Headlines run large with tight negative tracking; body text is 12px. Depth comes from hairline borders and inset highlights rather than drop shadows. Controls are pill-shaped.

Measured from [polestar.com/us](https://www.polestar.com/us/) (the site sent our reader to its /us version; polestar.com was asked for) on November 29, 2026 at 1440×900 and 390×844 from 294 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 6 roles.

- **White (#FFFFFF):** Page background, seen 2 times. Token `background`, CSS `--eswIconFillColor`.
- **Near Black (#000000):** Primary text and headings, seen 75 times. Token `on-surface`.
- **Slate (#666666):** Secondary text, seen 9 times. Token `on-surface-variant`.
- **Mist (#F0F0F0):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **Near Black (#000000):** Primary actions (the main text color; the palette is monochrome), seen 107 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.

## Typography

**Polestar Unica** carries the whole interface. Fallback stack: `Polestar Unica, Helvetica Neue, Helvetica, Arial`.

- **headline-display:** Polestar Unica 30px at weight 400, line height 1, tracking -0.04em. Page title (h1).
- **body-md:** Polestar Unica 12px at weight 400, line height 1.17, tracking -0.008em. Body text.
- **label-md:** Polestar Unica 16px at weight 400, line height 1.13, tracking -0.019em. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 21% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 5px, md 16px, lg 32px, xl 40px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1984px.
- **Page margin:** 32px on each side of full-width sections.
- **Breakpoints:** 0px, 400px, 426px, 460px, 600px, 767px, 768px, 896px, 959px, 960px, 1248px, 1600px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps (#F0F0F0) and hairline rings:

- `rgb(0, 0, 0) 0px 0px 0px 1px inset`
- `rgb(255, 255, 255) 0px 0px 0px 1px inset`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-ghost (“Do Not Sell My Personal Informat”):** transparent fill, #000000 text, 12px/400, padding 0px.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F0F0F0.
- Do keep text in 2 levels: #000000, #666666.
- Do let contrast carry emphasis; primary actions use #000000 on #FFFFFF.
- Do set headlines in Polestar Unica with tight tracking (-0.04em).
- Do reuse the measured spacing steps (5px, 16px, 32px).
- Do make buttons and chips fully rounded (9999px).
- Don't add drop shadows for depth; use hairline rings and tonal surfaces.
- Don't introduce new font families beyond Polestar Unica.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.2s, 0.15s, 0.3s.

- **Easing:** `ease`, `cubic-bezier(0, 0, 1, 1)`, `cubic-bezier(0.65, 0, 0, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/polestar.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
