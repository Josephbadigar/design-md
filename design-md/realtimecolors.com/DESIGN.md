---
version: alpha
name: Realtime Colors
description: "Light interface measured from realtimecolors.com: Inter type, indigo accents, tonal surfaces and 8px corners."
colors:
  background: "#FBFBFE"
  surface: "#FBFBFE"
  on-surface: "#050315"
  on-background: "#050315"
  surface-container-low: "#DEDCFF"
  overlay: "#2F27CE0D"
  overlay-strong: "#DDDBFF1A"
  outline: "#0000001A"
  primary: "#2F27CE"
  on-primary: "#FBFBFE"
  secondary: "#433BFF"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 67.5px
    fontWeight: 700
    lineHeight: 1.3
  headline-lg:
    fontFamily: Inter
    fontSize: 50.5px
    fontWeight: 700
    lineHeight: 1.5
  headline-md:
    fontFamily: Inter
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1.5
  headline-sm:
    fontFamily: Inter
    fontSize: 28.5px
    fontWeight: 700
    lineHeight: 1.5
  title-lg:
    fontFamily: Inter
    fontSize: 21px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
  headline-display-mobile:
    fontFamily: Inter
    fontSize: 40.5px
    fontWeight: 700
    lineHeight: 1.3
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 40.5px
    fontWeight: 700
    lineHeight: 1.5
  headline-md-mobile:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.5
rounded:
  sm: 8px
  md: 16px
spacing:
  xs: 3px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 40px
  gutter: 10px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 8px 32px
    height: 52px
  button-secondary:
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 3px 0px
    height: 42px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 10px
    padding: 8px 11.2px 8px 16px
  card:
    backgroundColor: "{colors.overlay}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 40px
  link:
    textColor: "{colors.on-surface}"
---

# Realtime Colors Design System

## Overview

Realtime Colors describes itself as: “Visualize your colors and fonts on a real website.” The interface is light, built on **Snow (#FBFBFE)** with **Deep Indigo (#050315)** text, and **Indigo (#2F27CE)** as the main accent.

Type is set in **Inter**. Headlines run large; body text is compact. The surface language is flat. Corners are mostly 8px.

Measured from [realtimecolors.com](https://www.realtimecolors.com/?colors=050315-fbfbfe-2f27ce-dedcff-433bff&fonts=Inter-Inter) on November 29, 2026 at 1440×900 and 390×844 from 254 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles, plus gradient stops #433BFF, #2F27CE.

- **Snow (#FBFBFE):** Page background, seen 1 time. Token `background`, CSS `--bg`.
- **Deep Indigo (#050315):** Primary text and headings, seen 100 times. Token `on-surface`.
- **Pale Indigo (#DEDCFF):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Indigo 5% (#2F27CE0D):** Translucent fill for cards and controls, seen 6 times. Token `overlay`.
- **Pale Indigo 10% (#DDDBFF1A):** Stronger translucent fill, seen 5 times. Token `overlay-strong`.
- **Near Black 10% (#0000001A):** Borders and dividers, seen 1 time. Token `outline`.
- **Indigo (#2F27CE):** Primary buttons and calls to action, seen 10 times. Token `primary`.
- **Snow (#FBFBFE):** Text and icons on primary. Token `on-primary`.
- **Vivid Indigo (#433BFF):** Accent (CSS variable), seen 35 times. Token `secondary`, CSS `--accent`.

## Typography

**Inter** carries the whole interface. Fallback stack: `Inter, ui-sans-serif`. Other loaded fonts: Quicksand.

- **headline-display:** Inter 67.5px at weight 700, line height 1.3 (40.5px on mobile). Page title (h1).
- **headline-lg:** Inter 50.5px at weight 700, line height 1.5 (40.5px on mobile). Section headings (h2).
- **headline-md:** Inter 38px at weight 700, line height 1.5 (30px on mobile). Sub-section headings.
- **headline-sm:** Inter 28.5px at weight 700, line height 1.5. Card and feature titles.
- **title-lg:** Inter 21px at weight 400, line height 1.5. Small titles.
- **label-md:** Inter 16px at weight 400. Buttons, navigation and labels.

## Layout

Spacing is mostly on a 4px grid (73% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 3px, sm 8px, md 16px, lg 20px, xl 40px.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Breakpoints:** 1000px, 1200px, 1500px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#DEDCFF) and #0000001A borders.

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **sm (8px):** 96 elements.
- **md (16px):** 64 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get Started”):** #2F27CE fill, #FBFBFE text, 16px/400, 8px radius, padding 8px 32px.
- **button-secondary (“Check it out on Figma”):** transparent fill, #FBFBFE text, 16px/400, padding 3px 0px.
- **button-ghost (“Templates”):** transparent fill, #050315 text, 16px/400, 10px radius, padding 8px 11.2px 8px 16px, border 1px solid #0000001A.
- **card:** #2F27CE0D fill, #050315 text, 16px/400, 16px radius, padding 40px.
- **link:** transparent fill, #050315 text, padding 0px.

## Do's and Don'ts

- Do use #FBFBFE for the page and lift surfaces in small steps: #DEDCFF.
- Do reserve #2F27CE for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 20px).
- Do use 8px corners on most elements; larger surfaces also use 16px.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Inter.
- Don't use #2F27CE for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.2s, 0.3s, 0.1s.

- **Easing:** `ease`, `ease-in-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/realtimecolors.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
