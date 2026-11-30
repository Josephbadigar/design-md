---
version: alpha
name: Analogue
description: "Light monochrome interface measured from analogue.co: circularXx type, tonal surfaces and square corners."
colors:
  background: "#EAEAEA"
  surface: "#EAEAEA"
  on-surface: "#000000"
  on-background: "#000000"
  surface-container-low: "#FFFFFF"
  primary: "#000000"
  on-primary: "#FFFFFF"
  secondary: "#E00000"
typography:
  display-hero:
    fontFamily: circularXx
    fontSize: 53px
    fontWeight: 500
    lineHeight: 1.11
    letterSpacing: -0.022em
  headline-display:
    fontFamily: circularXx
    fontSize: 47px
    fontWeight: 500
    lineHeight: 1
  body-md:
    fontFamily: circularXx
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: circularXx
    fontSize: 17.5px
    fontWeight: 400
    lineHeight: 1
  body-sm:
    fontFamily: circularXx
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.02em
  label-md:
    fontFamily: circularXx
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: circularXx
    fontSize: 24.5px
    fontWeight: 500
    lineHeight: 1.05
  display-hero-mobile:
    fontFamily: circularXx
    fontSize: 33px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.019em
rounded:
  none: 0px
spacing:
  sm: 5.88px
  md: 11.75px
  lg: 29.39px
  xl: 47.02px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    padding: 11.75px 47.02px
    height: 41px
  button-ghost:
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: 0px 7.2px 0px 0px
  input-field:
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: 0px
  link:
    textColor: "{colors.on-primary}"
---

# Analogue Design System

## Overview

Analogue describes itself as: “We make products to celebrate and explore the history of video games with the respect it deserves.” The interface is light, built on **Mist (#EAEAEA)** with **Near Black (#000000)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **circularXx**. Headlines run large; body text is 16px. The surface language is flat. Corners are square.

Measured from [analogue.co](https://www.analogue.co/) on November 29, 2026 at 1440×900 and 390×844 from 228 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 6 roles.

- **Mist (#EAEAEA):** Page background. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 6 times. Token `on-surface`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`, CSS `--tw-ring-offset-color`.
- **Near Black (#000000):** Primary buttons and calls to action, seen 20 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Red (#E00000):** Accent, seen 1 time. Token `secondary`.

## Typography

**circularXx** carries the whole interface. Fallback stack: `circularXx, circularXx Fallback`.

- **display-hero:** circularXx 53px at weight 500, line height 1.11, tracking -0.022em (33px on mobile). Oversized hero statements.
- **headline-display:** circularXx 47px at weight 500, line height 1 (24.5px on mobile). Page title (h1).
- **body-md:** circularXx 16px at weight 400, line height 1.5. Body text.
- **body-lg:** circularXx 17.5px at weight 400, line height 1. Lead paragraphs.
- **body-sm:** circularXx 15px at weight 400, line height 1.2, tracking -0.02em. Secondary and small text.
- **label-md:** circularXx 13px at weight 400, line height 1.5. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 0% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** sm 5.88px, md 11.75px, lg 29.39px, xl 47.02px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF).

## Shapes

Corners are square. Measured radii, most used first:

- **none (0px):** measured.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Buy Now”):** #000000 fill, #FFFFFF text, 17.6256px/400, 3.35544e+07px radius, padding 11.75px 47.02px.
- **button-ghost (“Subscribe”):** transparent fill, #FFFFFF text, 13.2192px/400, padding 0px 7.2px 0px 0px.
- **input-field (“E-Mail”):** transparent fill, #FFFFFF text, 13.2192px/400, padding 0px.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #EAEAEA for the page and lift surfaces in small steps: #FFFFFF.
- Do let contrast carry emphasis; primary actions use #000000 on #EAEAEA.
- Do reuse the measured spacing steps (5.88px, 11.75px, 29.39px).
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond circularXx.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.15s.

## Motion

Interface transitions are quick: 0.15s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/analogue.co/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
