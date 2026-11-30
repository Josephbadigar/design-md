---
version: alpha
name: The Light Phone
description: "Light monochrome interface measured from thelightphone.com: futura-pt type with AkkuratLL, tonal surfaces and square corners."
colors:
  background: "#EDEDED"
  surface: "#EDEDED"
  on-surface: "#555555"
  on-background: "#555555"
  surface-container-low: "#FFFFFF"
  outline: "#FFFFFF"
  outline-variant: "#55555566"
  primary: "#555555"
  on-primary: "#FFFFFF"
  inverse-surface: "#171614"
typography:
  headline-display:
    fontFamily: futura-pt
    fontSize: 34px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0.01em
  headline-lg:
    fontFamily: futura-pt
    fontSize: 22px
    fontWeight: 500
    letterSpacing: 0.02em
  headline-md:
    fontFamily: futura-pt
    fontSize: 20px
    fontWeight: 500
  body-md:
    fontFamily: AkkuratLL
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: futura-pt
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: futura-pt
    fontSize: 16px
    fontWeight: 500
  code:
    fontFamily: courier-std
    fontSize: 24px
    fontWeight: 400
  headline-display-mobile:
    fontFamily: futura-pt
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.25
  headline-lg-mobile:
    fontFamily: AkkuratLL
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.7
rounded:
  none: 0px
spacing:
  xs: 2px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 64px
  gutter: 20px
components:
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.headline-lg}"
    rounded: "{rounded.none}"
    padding: 8px 24px
    height: 49px
  button-outline-hover:
    textColor: "#222222"
  button-ghost:
    textColor: "{colors.on-primary}"
    typography: "{typography.headline-lg}"
    rounded: "{rounded.none}"
    padding: 0px
  input-field:
    textColor: "{colors.on-primary}"
    typography: "{typography.code}"
    rounded: "{rounded.none}"
    padding: 1px 2px
---

# The Light Phone Design System

## Overview

The Light Phone describes itself as: “Light is a radically different technology company. We design beautiful tools that respect and empower our users and our first product is The Light Phone.” The interface is light, built on **Mist (#EDEDED)** with **Slate (#555555)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **futura-pt** and **AkkuratLL**, with **courier-std** for code. Headlines run large; body text is 16px. The surface language is flat. Corners are square.

Measured from [thelightphone.com](https://www.thelightphone.com/) on November 29, 2026 at 1440×900 and 390×844 from 143 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 8 roles.

- **Mist (#EDEDED):** Page background. Token `background`.
- **Slate (#555555):** Primary text and headings, seen 28 times. Token `on-surface`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`.
- **White (#FFFFFF):** Borders and dividers, seen 6 times. Token `outline`.
- **Slate 40% (#55555566):** Secondary dividers, seen 2 times. Token `outline-variant`.
- **Slate (#555555):** Primary actions (the main text color; the palette is monochrome), seen 32 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Charcoal (#171614):** High-contrast fills, seen 1 time. Token `inverse-surface`.

## Typography

**futura-pt**, **AkkuratLL** and **courier-std** (monospace) share the interface. Fallback stack: `futura-pt, sans-serif`.

- **headline-display:** futura-pt 34px at weight 500, line height 1.25, tracking 0.01em (22px on mobile). Page title (h1).
- **headline-lg:** futura-pt 22px at weight 500, tracking 0.02em (15px on mobile). Section headings (h2).
- **headline-md:** futura-pt 20px at weight 500. Sub-section headings.
- **body-md:** AkkuratLL 16px at weight 400, line height 1.4. Body text.
- **body-sm:** futura-pt 15px at weight 400, line height 1.4. Secondary and small text.
- **label-md:** futura-pt 16px at weight 500. Buttons, navigation and labels.
- **code:** courier-std 24px at weight 400. Code and technical values.

## Layout

Spacing is mostly on a 4px grid (88% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 2px, sm 8px, md 16px, lg 32px, xl 64px.
- **Gaps:** 20px is the most common gap in flex and grid layouts.
- **Breakpoints:** 330px, 374px, 480px, 600px, 640px, 749px, 750px, 1024px, 1130px, 1152px, 1400px, 2000px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF) and #FFFFFF borders.

## Shapes

Corners are square. Measured radii, most used first:

- **none (0px):** measured.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“shop”):** #FFFFFF fill, #555555 text, 22px/500, padding 8px 24px, border 1px solid #FFFFFF.
- **button-outline-hover:** background #FFFFFF, text #222222 on hover.
- **button-ghost (“menu”):** transparent fill, #FFFFFF text, 22px/500, padding 0px.
- **input-field (“email”):** transparent fill, #FFFFFF text, 24px/400, padding 1px 2px.

## Do's and Don'ts

- Do use #EDEDED for the page and lift surfaces in small steps: #FFFFFF.
- Do let contrast carry emphasis; primary actions use #555555 on #EDEDED.
- Do reuse the measured spacing steps (8px, 16px, 32px).
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond futura-pt, AkkuratLL and courier-std.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.5s, 0.2s, 0.3s, 0.125s.

- **Easing:** `cubic-bezier(0.25, 0.2, 0, 1)`, `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/thelightphone.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
