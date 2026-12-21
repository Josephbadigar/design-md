---
version: alpha
name: Perplexity AI
description: "Light interface measured from perplexity.ai: pplxSans type, blue accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#FBFBFB"
  surface: "#FBFBFB"
  on-surface: "#0B2833"
  on-background: "#0B2833"
  on-surface-strong: "#000000"
  on-surface-variant: "#475D65"
  surface-container-low: "#FFFFFF"
  overlay: "#1C1C1C12"
  outline: "#0B283326"
  primary: "#3053B3"
  on-primary: "#FFFFFF"
  inverse-surface: "#252525"
  secondary: "#016A71"
typography:
  headline-display:
    fontFamily: pplxSans
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.005em
  body-md:
    fontFamily: pplxSans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: pplxSans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  caption:
    fontFamily: pplxSans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.38
  label-md:
    fontFamily: pplxSans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 2
  label-sm:
    fontFamily: pplxSans
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.33
rounded:
  sm: 8px
  md: 10px
  lg: 20px
  xl: 26px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  gutter: 10px
components:
  button-primary:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 0px 12px
    height: 32px
  button-outline:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: 0px 8px
    height: 24px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px 8px
---

# Perplexity AI Design System

## Overview

Perplexity AI describes itself as: “Perplexity is a free AI-powered answer engine that provides accurate, trusted, and real-time answers to any question.” The interface is light, built on **Snow (#FBFBFB)** with **Deep Cyan (#0B2833)** text, and **Blue (#3053B3)** as the main accent.

Type is set in **pplxSans**. Headlines run large with tight negative tracking; body text is 16px. The surface language is flat. Controls are pill-shaped.

Measured from [perplexity.ai](https://www.perplexity.ai/) on December 20, 2026 at 1440×900 and 390×844 from 151 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **Snow (#FBFBFB):** Page background, seen 1 time. Token `background`.
- **Deep Cyan (#0B2833):** Primary text and headings, seen 14 times. Token `on-surface`.
- **Near Black (#000000):** Headings and emphasis, seen 2 times. Token `on-surface-strong`.
- **Dark Cyan (#475D65):** Secondary text, seen 6 times. Token `on-surface-variant`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Charcoal 7% (#1C1C1C12):** Translucent fill for cards and controls, seen 2 times. Token `overlay`.
- **Deep Cyan 15% (#0B283326):** Borders and dividers, seen 1 time. Token `outline`.
- **Blue (#3053B3):** Brand accent (CSS variable). Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Graphite (#252525):** High-contrast fills, seen 2 times. Token `inverse-surface`.
- **Dark Cyan (#016A71):** Accent, seen 1 time. Token `secondary`, CSS `--action-bg-on`.

## Typography

**pplxSans** carries the whole interface. Fallback stack: `pplxSans, ui-sans-serif, system-ui, -apple-system`.

- **headline-display:** pplxSans 26px at weight 400, line height 1.5, tracking -0.005em. Page title (h1).
- **body-md:** pplxSans 16px at weight 400, line height 1.5. Body text.
- **body-sm:** pplxSans 14px at weight 400, line height 1.43. Secondary and small text.
- **caption:** pplxSans 12px at weight 400, line height 1.38. Captions and fine print.
- **label-md:** pplxSans 14px at weight 500, line height 2. Buttons, navigation and labels.
- **label-sm:** pplxSans 12px at weight 500, line height 1.33. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 62% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 12px.
- **Gaps:** 10px is the most common gap in flex and grid layouts.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF) and #0B283326 borders.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **md (10px):** 52 elements.
- **full (9999px):** 52 elements.
- **sm (8px):** 8 elements.
- **lg (20px):** 4 elements.
- **xl (26px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Got it”):** #252525 fill, #FBFBFB text, 14px/500, 10px radius, padding 0px 12px.
- **button-outline (“View plans”):** transparent fill, #0B2833 text, 12px/500, 9999px radius, padding 0px 8px, border 1px solid #0B283326.
- **button-ghost (“More”):** transparent fill, #0B2833 text, 14px/400, 10px radius, padding 0px 8px.

## Do's and Don'ts

- Do use #FBFBFB for the page and lift surfaces in small steps: #FFFFFF.
- Do keep text in 3 levels: #0B2833, #000000, #475D65.
- Do use #3053B3 as the brand accent: header, logo and key highlights.
- Do set headlines in pplxSans with tight tracking (-0.005em).
- Do reuse the measured spacing steps (8px, 12px).
- Do make buttons and chips fully rounded (9999px); most other elements use 10px corners.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond pplxSans.
- Don't use #3053B3 for large backgrounds or body text.
- Don't make interface transitions slower than 0.52s.

## Motion

Interface transitions are quick: 0.15s, 0.3s, 0.2s, 0.52s.

- **Easing:** `cubic-bezier(0, 0, 0.2, 1)`, `ease`, `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/perplexity.ai/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
