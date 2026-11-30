---
version: alpha
name: Vectary
description: "Light interface measured from vectary.com: Fira Sans type with Inter, vivid amber accents, tonal surfaces and 8px corners."
colors:
  background: "#F0F0F0"
  surface: "#F0F0F0"
  on-surface: "#252525"
  on-background: "#252525"
  on-surface-strong: "#000000"
  on-surface-variant: "#313131"
  on-surface-muted: "#949494"
  surface-container-low: "#FFFFFF"
  primary: "#FBD302"
  on-primary: "#000000"
  secondary: "#18A0FB"
typography:
  headline-display:
    fontFamily: Fira Sans
    fontSize: 60px
    fontWeight: 300
    lineHeight: 1
    letterSpacing: -0.033em
  headline-lg:
    fontFamily: Fira Sans
    fontSize: 36px
    fontWeight: 300
    lineHeight: 1.25
    letterSpacing: -0.027em
  headline-md:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.09
    letterSpacing: -0.025em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: -0.035em
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.039em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.03em
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: -0.03em
  headline-display-mobile:
    fontFamily: Fira Sans
    fontSize: 40px
    fontWeight: 300
    lineHeight: 1
    letterSpacing: -0.05em
rounded:
  md: 8px
  full: 9999px
spacing:
  xs: 4px
  sm: 6px
  md: 10px
  lg: 20px
  xl: 60px
  gutter: 12px
components:
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 6px 16px
    height: 35px
  button-secondary:
    backgroundColor: "#222222"
    textColor: "#F7F7F7"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 6px 16px
    height: 35px
  button-tertiary:
    backgroundColor: "{colors.on-surface-variant}"
    textColor: "#F7F7F7"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 6px 16px
    height: 35px
---

# Vectary Design System

## Overview

Vectary describes itself as: “With Vectary, concepts evolve fast in an AI canvas, come to life as interactive 3D presentations or AR experiences, and reach anyone through a single link.” The interface is light, built on **Mist (#F0F0F0)** with **Graphite (#252525)** text, and **Vivid Amber (#FBD302)** as the main accent.

Type is set in **Fira Sans** and **Inter**. Headlines run large with tight negative tracking; body text is 14px. The surface language is flat. Corners are mostly 8px.

Measured from [vectary.com](https://www.vectary.com/) on November 29, 2026 at 1440×900 and 390×844 from 148 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles.

- **Mist (#F0F0F0):** Page background, seen 2 times. Token `background`.
- **Graphite (#252525):** Primary text and headings, seen 14 times. Token `on-surface`, CSS `--light--text-title`.
- **Near Black (#000000):** Headings and emphasis, seen 14 times. Token `on-surface-strong`, CSS `--pure-black`.
- **Graphite (#313131):** Secondary text, seen 3 times. Token `on-surface-variant`, CSS `--black`.
- **Gray (#949494):** Muted text and metadata, seen 40 times. Token `on-surface-muted`, CSS `--dark--text-subtitle`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 4 times. Token `surface-container-low`, CSS `--white`.
- **Vivid Amber (#FBD302):** Brand color in the header, seen 1 time. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Vivid Blue (#18A0FB):** Accent (CSS variable). Token `secondary`.

## Typography

**Fira Sans** and **Inter** share the interface. Fallback stack: `Fira Sans, sans-serif`.

- **headline-display:** Fira Sans 60px at weight 300, line height 1, tracking -0.033em (40px on mobile). Page title (h1).
- **headline-lg:** Fira Sans 36px at weight 300, line height 1.25, tracking -0.027em. Section headings (h2).
- **headline-md:** Inter 22px at weight 400, line height 1.09, tracking -0.025em. Sub-section headings.
- **headline-sm:** Inter 20px at weight 500, line height 1.4, tracking -0.035em. Card and feature titles.
- **body-md:** Inter 14px at weight 400, line height 1.5, tracking -0.039em. Body text.
- **body-lg:** Inter 18px at weight 400, line height 1.5, tracking -0.03em. Lead paragraphs.
- **label-md:** Inter 14px at weight 500, line height 1.5, tracking -0.03em. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 50% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 6px, md 10px, lg 20px, xl 60px.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Breakpoints:** 400px, 426px, 479px, 600px, 767px, 768px, 800px, 896px, 991px, 992px, 1150px, 1250px, 1440px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF).

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **md (8px):** 24 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“Sign up”):** #FFFFFF fill, #252525 text, 14px/400, 8px radius, padding 6px 16px, border 1px solid #949494.
- **button-secondary (“Create account”):** #222222 fill, #F7F7F7 text, 14px/400, 8px radius, padding 6px 16px, border 1px solid #222222.
- **button-tertiary (“Login”):** #313131 fill, #F7F7F7 text, 14px/400, 8px radius, padding 6px 16px, border 1px solid #252525.

## Do's and Don'ts

- Do use #F0F0F0 for the page and lift surfaces in small steps: #FFFFFF.
- Do keep text in 4 levels: #252525, #000000, #313131, #949494.
- Do use #FBD302 as the brand accent: header, logo and key highlights.
- Do set headlines in Fira Sans with tight tracking (-0.033em).
- Do reuse the measured spacing steps (6px, 10px, 20px).
- Do use 8px corners on most elements.
- Don't use #949494 for body text; it reaches 2.66:1 on #F0F0F0. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Fira Sans and Inter.
- Don't use #FBD302 for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s.

- **Easing:** `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/vectary.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
