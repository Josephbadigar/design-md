---
version: alpha
name: Analogue
description: "Dark monochrome interface measured from analogue.co: circularXx type, flat surfaces and square corners."
colors:
  background: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  primary: "#FFFFFF"
  on-primary: "#000000"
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
    fontSize: 19px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.038em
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
    padding: 11.76px 41.14px
    height: 46px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: 0px 7.2px 0px 0px
  input-field:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: 0px
  link:
    textColor: "{colors.primary}"
---

# Analogue Design System

## Overview

Analogue describes itself as: “We make products to celebrate and explore the history of video games with the respect it deserves.” The interface is dark, built on **Near Black (#000000)** with **White (#FFFFFF)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **circularXx**. Headlines run large; body text is 16px. The surface language is flat. Corners are square.

Measured from [analogue.co](https://www.analogue.co/) on December 29, 2026 at 1440×900 and 390×844 from 233 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 5 roles.

- **Near Black (#000000):** Page background, seen 4 times. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 58 times. Token `on-surface`, CSS `--tw-ring-offset-color`.
- **White (#FFFFFF):** Primary buttons and calls to action, seen 135 times. Token `primary`, CSS `--tw-ring-offset-color`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Vivid Red (#E00000):** Accent, seen 1 time. Token `secondary`.

## Typography

**circularXx** carries the whole interface. Fallback stack: `circularXx, circularXx Fallback`.

- **display-hero:** circularXx 53px at weight 500, line height 1.11, tracking -0.022em (33px on mobile). Oversized hero statements.
- **headline-display:** circularXx 47px at weight 500, line height 1 (24.5px on mobile). Page title (h1).
- **body-md:** circularXx 16px at weight 400, line height 1.5. Body text.
- **body-lg:** circularXx 19px at weight 400, line height 1.15, tracking -0.038em. Lead paragraphs.
- **body-sm:** circularXx 15px at weight 400, line height 1.2, tracking -0.02em. Secondary and small text.
- **label-md:** circularXx 13px at weight 400, line height 1.5. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 0% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** sm 5.88px, md 11.75px, lg 29.39px, xl 47.02px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from color contrast.

## Shapes

Corners are square. Measured radii, most used first:

- **none (0px):** measured.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Available Now”):** #FFFFFF fill, #000000 text, 19.1021px/450, 3.35544e+07px radius, padding 11.76px 41.14px.
- **button-ghost (“Subscribe”):** transparent fill, #FFFFFF text, 13.2192px/400, padding 0px 7.2px 0px 0px.
- **input-field (“E-Mail”):** transparent fill, #FFFFFF text, 13.2192px/400, padding 0px.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #000000 for the page.
- Do let contrast carry emphasis; primary actions use #FFFFFF on #000000.
- Do reuse the measured spacing steps (5.88px, 11.75px, 29.39px).
- Don't add drop shadows for depth; use borders and contrast.
- Don't introduce new font families beyond circularXx.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.15s.

## Motion

Interface transitions are quick: 0.15s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/analogue.co/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
