---
version: alpha
name: Shots
description: "Light interface measured from shots.so: Inter type with Times New Roman, dark red accents, tonal surfaces and 28px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#666666"
  surface-container-low: "#EBEBEB"
  surface-container: "#E6E6E6"
  surface-container-high: "#E1E1E1"
  surface-container-highest: "#C8C8C8"
  overlay: "#0000005C"
  overlay-strong: "#141416E0"
  primary: "#69232D"
  on-primary: "#FFFFFF"
  secondary: "#005AFF"
  tertiary: "#FF4444"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.21
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: Inter
    fontSize: 52px
    fontWeight: 600
    lineHeight: 1.23
    letterSpacing: -0.019em
  headline-md:
    fontFamily: Inter
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.29
    letterSpacing: -0.029em
  body-md:
    fontFamily: Inter
    fontSize: 17px
    fontWeight: 500
    lineHeight: 1.41
  body-lg:
    fontFamily: Inter
    fontSize: 21px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: -0.014em
  body-sm:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.38
    letterSpacing: -0.019em
  caption:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: -0.014em
  label-lg:
    fontFamily: Times New Roman
    fontSize: 16px
    fontWeight: 400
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
  headline-display-mobile:
    fontFamily: Inter
    fontSize: 33px
    fontWeight: 500
    lineHeight: 1.21
    letterSpacing: -0.033em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 33px
    fontWeight: 600
    lineHeight: 1.21
    letterSpacing: -0.033em
rounded:
  xs: 9px
  sm: 14px
  md: 20px
  lg: 28px
  xl: 100px
spacing:
  xs: 4px
  sm: 7px
  md: 10px
  lg: 32px
  gutter: 8px
components:
  button-primary:
    backgroundColor: "{colors.overlay-strong}"
    textColor: "#F5F5F7D6"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 14px 16px
    height: 52px
  button-primary-hover:
    backgroundColor: "#141416C7"
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.xs}"
    padding: 7px 10px
    height: 32px
  button-secondary:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.xl}"
    padding: 7px 10px
    height: 32px
  button-ghost:
    textColor: "{colors.on-surface-variant}"
    rounded: "{rounded.xl}"
    padding: 6px 9px
  card:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 0px
  link:
    textColor: "{colors.on-surface}"
---

# Shots Design System

## Overview

Shots describes itself as: “Free mockup generator in your browser. Put screenshots in iPhone, Android, MacBook and browser frames, then make animated mockups and app promo videos.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text, and **Dark Red (#69232D)** as the main accent.

Type is set in **Inter** and **Times New Roman**. Headlines run large with tight negative tracking; body text is 17px. The surface language is flat. Corners are mostly 28px.

Measured from [shots.so](https://shots.so/) on December 27, 2026 at 1440×900 and 390×844 from 334 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 13 roles.

- **White (#FFFFFF):** Page background, seen 1 time. Token `background`, CSS `--bar-color`.
- **Near Black (#000000):** Primary text and headings, seen 38 times. Token `on-surface`.
- **Slate (#666666):** Secondary text, seen 41 times. Token `on-surface-variant`.
- **Mist (#EBEBEB):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`.
- **Mist (#E6E6E6):** Cards and panels, seen 1 time. Token `surface-container`.
- **Mist (#E1E1E1):** Hover and pressed fills, seen 2 times. Token `surface-container-high`.
- **Silver (#C8C8C8):** Highest raised elements, seen 1 time. Token `surface-container-highest`.
- **Near Black 36% (#0000005C):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Charcoal 88% (#141416E0):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Dark Red (#69232D):** Brand color in logos and imagery. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Blue (#005AFF):** Accent in the logo, seen 2 times. Token `secondary`.
- **Red (#FF4444):** Accent, seen 3 times. Token `tertiary`.

## Typography

**Inter** and **Times New Roman** share the interface. Fallback stack: `Inter, sans-serif`.

- **headline-display:** Inter 56px at weight 500, line height 1.21, tracking -0.025em (33px on mobile). Page title (h1).
- **headline-lg:** Inter 52px at weight 600, line height 1.23, tracking -0.019em (33px on mobile). Section headings (h2).
- **headline-md:** Inter 34px at weight 600, line height 1.29, tracking -0.029em. Sub-section headings.
- **body-md:** Inter 17px at weight 500, line height 1.41. Body text.
- **body-lg:** Inter 21px at weight 600, line height 1.33, tracking -0.014em. Lead paragraphs.
- **body-sm:** Inter 16px at weight 400, line height 1.38, tracking -0.019em. Secondary and small text.
- **caption:** Inter 14px at weight 400, line height 1.43, tracking -0.014em. Captions and fine print.
- **label-lg:** Times New Roman 16px at weight 400. Large buttons and tabs.
- **label-md:** Inter 15px at weight 500, line height 1.33, tracking -0.013em. Buttons, navigation and labels.
- **label-sm:** Inter 14px at weight 500, line height 1.29, tracking -0.014em. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 49% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 7px, md 10px, lg 32px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 759px, 799px, 800px, 1100px, 1180px, 1199px, 1200px, 1630px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#EBEBEB → #E6E6E6 → #E1E1E1 → #C8C8C8).

## Shapes

Most elements use 28px corners. Measured radii, most used first:

- **lg (28px):** 116 elements.
- **xl (100px):** 84 elements.
- **xs (9px):** 24 elements.
- **md (20px):** 20 elements.
- **sm (14px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“See more Start Creating”):** #141416E0 fill, #F5F5F7D6 text, 17px/500, 100px radius, padding 14px 16px.
- **button-primary-hover:** background #141416C7, text #F5F5F7D6 on hover.
- **button-outline (“Presets”):** #EBEBEB fill, #000000 text, 14px/500, 9px radius, padding 7px 10px.
- **button-secondary (“Zoom”):** #E1E1E1 fill, #000000 text, 14px/500, 100px radius, padding 7px 10px.
- **button-ghost (“@ShotsAppHQ”):** transparent fill, #00000099 text, 12.5px/500, 100px radius, padding 6px 9px.
- **card:** #000000 fill, #000000 text, 16px/400, 28px radius, padding 0px.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #EBEBEB, #E6E6E6, #E1E1E1, #C8C8C8.
- Do keep text in 2 levels: #000000, #666666.
- Do use #69232D as the brand accent: header, logo and key highlights.
- Do set headlines in Inter with tight tracking (-0.025em).
- Do reuse the measured spacing steps (7px, 10px, 32px).
- Do use 28px corners on most elements; larger surfaces also use 100px, 9px and 20px.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Inter and Times New Roman.
- Don't use #69232D for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.2s, 0.3s, 0.4s, 0.15s.

- **Easing:** `ease`, `cubic-bezier(0.2, 0.8, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/shots.so/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
