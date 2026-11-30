---
version: alpha
name: Shots
description: "Light interface measured from shots.so: Times New Roman type with Inter, vivid blue accents, tonal surfaces and 100px corners."
colors:
  background: "#C8C8C8"
  surface: "#C8C8C8"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#505050"
  surface-container-low: "#E1E1E1"
  surface-container: "#E6E6E6"
  surface-container-high: "#EBEBEB"
  surface-container-highest: "#FAFAFA"
  overlay: "#0000005C"
  overlay-strong: "#FF3B3B14"
  outline: "#00000033"
  outline-variant: "#F0F0F05C"
  primary: "#005AFF"
  on-primary: "#FFFFFF"
  secondary: "#FF4444"
typography:
  body-md:
    fontFamily: Times New Roman
    fontSize: 16px
    fontWeight: 400
  body-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.27
    letterSpacing: -0.018em
  label-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.33
    letterSpacing: -0.013em
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.29
    letterSpacing: -0.014em
rounded:
  sm: 2px
  md: 9px
  lg: 14px
  xl: 100px
spacing:
  xs: 4px
  sm: 7px
  md: 10px
  lg: 24px
  gutter: 8px
components:
  button-primary:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.md}"
    padding: 7px 10px
    height: 32px
  button-secondary:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.xl}"
    padding: 7px 10px
    height: 32px
  button-tertiary:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 8px 0px
    height: 56px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.xl}"
    padding: 7px 10px
  card:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 36px
    padding: 0px
---

# Shots Design System

## Overview

Shots describes itself as: “Create Amazing Mockups” The interface is light, built on **Silver (#C8C8C8)** with **Near Black (#000000)** text, and **Vivid Blue (#005AFF)** as the main accent.

Type is set in **Times New Roman** and **Inter**. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 100px.

Measured from [shots.so](https://shots.so/) on November 29, 2026 at 1440×900 and 390×844 from 235 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles.

- **Silver (#C8C8C8):** Page background, seen 1 time. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 17 times. Token `on-surface`.
- **Slate (#505050):** Secondary text, seen 23 times. Token `on-surface-variant`.
- **Mist (#E1E1E1):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **Mist (#E6E6E6):** Cards and panels, seen 1 time. Token `surface-container`.
- **Mist (#EBEBEB):** Hover and pressed fills, seen 3 times. Token `surface-container-high`.
- **Snow (#FAFAFA):** Highest raised elements, seen 1 time. Token `surface-container-highest`.
- **Near Black 36% (#0000005C):** Translucent fill for cards and controls, seen 3 times. Token `overlay`.
- **Vivid Red 8% (#FF3B3B14):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Near Black 20% (#00000033):** Borders and dividers, seen 4 times. Token `outline`, CSS `--glass-rim`.
- **Mist 36% (#F0F0F05C):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Vivid Blue (#005AFF):** Brand color in the logo, seen 2 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Red (#FF4444):** Accent, seen 2 times. Token `secondary`.

## Typography

**Times New Roman** and **Inter** share the interface. Fallback stack: `Times New Roman`.

- **body-md:** Times New Roman 16px at weight 400. Body text.
- **body-sm:** Inter 11px at weight 400, line height 1.27, tracking -0.018em. Secondary and small text.
- **label-md:** Inter 15px at weight 500, line height 1.33, tracking -0.013em. Buttons, navigation and labels.
- **label-sm:** Inter 14px at weight 500, line height 1.29, tracking -0.014em. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 28% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 7px, md 10px, lg 24px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 799px, 800px, 1199px, 1200px, 1920px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.4) 0px 1.5px 6px -3px`
- `rgba(0, 0, 0, 0.24) 0px 16px 32px 0px`

## Shapes

Most elements use 100px corners. Measured radii, most used first:

- **xl (100px):** 88 elements.
- **md (9px):** 48 elements.
- **sm (2px):** 12 elements.
- **lg (14px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Presets”):** #EBEBEB fill, #000000 text, 14px/500, 9px radius, padding 7px 10px.
- **button-secondary (“Zoom”):** #E1E1E1 fill, #000000 text, 14px/500, 100px radius, padding 7px 10px.
- **button-tertiary (“Curved”):** #FFFFFF fill, #000000 text, 15px/500, 9px radius, padding 8px 0px.
- **button-ghost (“Start over”):** transparent fill, #000000 text, 14px/500, 100px radius, padding 7px 10px.
- **card:** #FFFFFF fill, #000000 text, 16px/400, 36px radius, padding 0px, shadow `rgba(0, 0, 0, 0.24) 0px 16px 32px 0px`.

## Do's and Don'ts

- Do use #C8C8C8 for the page and lift surfaces in small steps: #E1E1E1, #E6E6E6, #EBEBEB, #FAFAFA.
- Do keep text in 2 levels: #000000, #505050.
- Do use #005AFF as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (7px, 10px, 24px).
- Do use 100px corners on most elements; larger surfaces also use 9px, 2px and 14px.
- Don't introduce new font families beyond Times New Roman and Inter.
- Don't use #005AFF for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s.

- **Easing:** `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/shots.so/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
