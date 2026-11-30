---
version: alpha
name: Vitra
description: "Dark monochrome interface measured from vitra.com: vitraFuturaV2 type with vitraFutura, tonal surfaces and square corners."
colors:
  background: "#101010"
  surface: "#101010"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#767676"
  surface-container-low: "#333333"
  outline: "#333333"
  primary: "#333333"
  on-primary: "#FFFFFF"
  secondary: "#D80027"
typography:
  headline-display:
    fontFamily: vitraFuturaV2
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.1
  body-md:
    fontFamily: vitraFuturaV2
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.9
  body-lg:
    fontFamily: vitraFuturaV2
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: vitraFuturaV2
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.88
  label-lg:
    fontFamily: vitraFutura
    fontSize: 15px
    fontWeight: 500
    lineHeight: 2.15
  label-md:
    fontFamily: vitraFutura
    fontSize: 14px
    fontWeight: 600
    letterSpacing: 0.15em
  label-sm:
    fontFamily: vitraFutura
    fontSize: 13px
    fontWeight: 500
  headline-display-mobile:
    fontFamily: vitraFuturaV2
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.1
rounded:
  none: 0px
spacing:
  sm: 6px
  md: 10px
  lg: 21px
  xl: 40px
  gutter: 20px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: 9.07px 21px
    height: 50px
  button-ghost:
    textColor: "{colors.background}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 0px
  link:
    textColor: "{colors.primary}"
---

# Vitra Design System

## Overview

Vitra describes itself as: “Vitra is a Swiss company dedicated to improving the quality of homes, offices and public spaces through the power of design.” The interface is dark, built on **Charcoal (#101010)** with **White (#FFFFFF)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **vitraFuturaV2** and **vitraFutura**. Headlines run large; body text is 17px. The surface language is flat. Corners are square.

Measured from [vitra.com](https://www.vitra.com/en-us/home) on November 29, 2026 at 1440×900 and 390×844 from 232 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 8 roles.

- **Charcoal (#101010):** Page background. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 9 times. Token `on-surface`.
- **Slate (#767676):** Secondary text, seen 8 times. Token `on-surface-variant`.
- **Graphite (#333333):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`.
- **Graphite (#333333):** Borders and dividers, seen 8 times. Token `outline`.
- **Graphite (#333333):** Primary buttons and calls to action, seen 73 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Red (#D80027):** Accent, seen 4 times. Token `secondary`.

## Typography

**vitraFuturaV2** and **vitraFutura** share the interface. Fallback stack: `vitraFuturaV2, Futura, Arial, sans-serif`.

- **headline-display:** vitraFuturaV2 40px at weight 400, line height 1.1 (32px on mobile). Page title (h1).
- **body-md:** vitraFuturaV2 17px at weight 400, line height 1.9. Body text.
- **body-lg:** vitraFuturaV2 20px at weight 400, line height 1.4. Lead paragraphs.
- **body-sm:** vitraFuturaV2 16px at weight 400, line height 1.88. Secondary and small text.
- **label-lg:** vitraFutura 15px at weight 500, line height 2.15. Large buttons and tabs.
- **label-md:** vitraFutura 14px at weight 600, tracking 0.15em. Buttons, navigation and labels.
- **label-sm:** vitraFutura 13px at weight 500. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 12% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** sm 6px, md 10px, lg 21px, xl 40px.
- **Gaps:** 20px is the most common gap in flex and grid layouts.
- **Breakpoints:** 768px, 769px, 820px, 1023px, 1024px, 1200px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#333333) and #333333 borders.

## Shapes

Corners are square. Measured radii, most used first:

- **none (0px):** measured.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“SKIP TO CONTENT”):** #333333 fill, #FFFFFF text, 14px/600, padding 9.07px 21px.
- **button-ghost (“Discover our in stock products V”):** transparent fill, #101010 text, 17px/400, padding 0px.
- **link:** transparent fill, #333333 text, padding 0px.

## Do's and Don'ts

- Do use #101010 for the page and lift surfaces in small steps: #333333.
- Do keep text in 2 levels: #FFFFFF, #767676.
- Do let contrast carry emphasis; primary actions use #333333 on #101010.
- Do reuse the measured spacing steps (6px, 10px, 21px).
- Don't use #767676 for body text; it reaches 4.19:1 on #101010. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond vitraFuturaV2 and vitraFutura.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.2s, 0.1s, 0.15s, 0.5s.

- **Easing:** `ease`, `linear`, `ease-in-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/vitra.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
