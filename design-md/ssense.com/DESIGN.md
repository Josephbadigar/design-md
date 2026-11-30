---
version: alpha
name: SSENSE
description: "Light monochrome interface measured from ssense.com: Favorit SSENSE Inter1 type with JHA Times Now, flat surfaces and 10px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#333333"
  on-surface-muted: "#888888"
  primary: "#000000"
  on-primary: "#FFFFFF"
typography:
  headline-display:
    fontFamily: Favorit SSENSE Inter1
    fontSize: 66.5px
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: JHA Times Now
    fontSize: 56px
    fontWeight: 400
    lineHeight: 1.07
    letterSpacing: -0.04em
  headline-md:
    fontFamily: Favorit SSENSE Inter1
    fontSize: 28.5px
    fontWeight: 100
    lineHeight: 1.19
    letterSpacing: -0.018em
  headline-sm:
    fontFamily: Favorit SSENSE Inter
    fontSize: 22px
    fontWeight: 400
    lineHeight: 0.91
  body-md:
    fontFamily: JHA Times Now
    fontSize: 20px
    fontWeight: 100
    lineHeight: 1.3
    letterSpacing: -0.003em
  body-sm:
    fontFamily: Favorit SSENSE Inter
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.36
rounded:
  md: 10px
spacing:
  xs: 2px
  sm: 5px
  md: 10px
  lg: 20px
  xl: 40px
  margin: 20px
components:
  button-outline:
    textColor: "{colors.on-surface-variant}"
    rounded: "{rounded.md}"
    padding: 0px 20px
    height: 40px
  link:
    textColor: "{colors.primary}"
---

# SSENSE Design System

## Overview

The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Favorit SSENSE Inter1** and **JHA Times Now**. Headlines run large with tight negative tracking; body text is 20px. The surface language is flat. Corners are mostly 10px.

Measured from [ssense.com](https://www.ssense.com/) on November 29, 2026 at 1440×900 and 390×844 from 198 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 6 roles.

- **White (#FFFFFF):** Page background, seen 2 times. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 24 times. Token `on-surface`.
- **Graphite (#333333):** Secondary text, seen 61 times. Token `on-surface-variant`.
- **Gray (#888888):** Muted text and metadata, seen 5 times. Token `on-surface-muted`.
- **Near Black (#000000):** Primary actions (the main text color; the palette is monochrome), seen 25 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.

## Typography

**Favorit SSENSE Inter1**, **JHA Times Now** and **Favorit SSENSE Inter** share the interface. Fallback stack: `Favorit SSENSE Inter1`. Other loaded fonts: ssense-fonts.

- **headline-display:** Favorit SSENSE Inter1 66.5px at weight 400, line height 1.08, tracking -0.03em. Page title (h1).
- **headline-lg:** JHA Times Now 56px at weight 400, line height 1.07, tracking -0.04em. Section headings (h2).
- **headline-md:** Favorit SSENSE Inter1 28.5px at weight 100, line height 1.19, tracking -0.018em. Sub-section headings.
- **headline-sm:** Favorit SSENSE Inter 22px at weight 400, line height 0.91. Card and feature titles.
- **body-md:** JHA Times Now 20px at weight 100, line height 1.3, tracking -0.003em. Body text.
- **body-sm:** Favorit SSENSE Inter 11px at weight 400, line height 1.36. Secondary and small text.

## Layout

Spacing does not follow a strict grid: 50% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 5px, md 10px, lg 20px, xl 40px.
- **Page margin:** 20px on each side of full-width sections.
- **Breakpoints:** 375px, 479px, 480px, 568px, 736px, 767px, 768px, 769px, 950px, 979px, 1024px, 1025px, 1100px, 1280px, 1500px, 1920px, 2309px, 2310px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from color contrast.

## Shapes

Most elements use 10px corners. Measured radii, most used first:

- **md (10px):** 20 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“SHOP MENSWEAR”):** transparent fill, #333333 text, 0px/100, 10px radius, padding 0px 20px, border 1px solid #979797.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page.
- Do keep text in 3 levels: #000000, #333333, #888888.
- Do let contrast carry emphasis; primary actions use #000000 on #FFFFFF.
- Do set headlines in Favorit SSENSE Inter1 with tight tracking (-0.03em).
- Do reuse the measured spacing steps (5px, 10px, 20px).
- Do use 10px corners on most elements.
- Don't use #888888 for body text; it reaches 3.54:1 on #FFFFFF. Keep it for large text or metadata.
- Don't add drop shadows for depth; use borders and contrast.
- Don't introduce new font families beyond Favorit SSENSE Inter1, JHA Times Now and Favorit SSENSE Inter.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.35s.

## Motion

Interface transitions are quick: 0.35s.

- **Easing:** `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/ssense.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
