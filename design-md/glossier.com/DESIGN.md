---
version: alpha
name: Glossier
description: "Light interface measured from glossier.com: Apercu type, vivid indigo accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#666666"
  surface-container-low: "#F7F7F7"
  surface-container: "#FAF2F4"
  surface-container-high: "#F0F0F0"
  surface-container-highest: "#E8E8E8"
  outline: "#E8E8E8"
  outline-variant: "#0000000F"
  primary: "#0600FF"
  on-primary: "#FFFFFF"
  inverse-surface: "#464545"
  secondary: "#E00B1A"
typography:
  headline-display:
    fontFamily: Apercu
    fontSize: 32px
    fontWeight: 500
    lineHeight: 0.61
  body-md:
    fontFamily: Apercu
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.23
  body-sm:
    fontFamily: Apercu
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.67
    letterSpacing: 0.003em
  caption:
    fontFamily: Apercu
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.78
  label-md:
    fontFamily: Apercu
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
rounded:
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 21px
  xl: 41px
  gutter: 9px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 8px 16px
    height: 40px
  button-secondary:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 8px 16px
    height: 40px
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
    height: 42px
  button-outline-hover:
    backgroundColor: "#E2E2E2"
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  input-field:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 22px 8px 6px 8px
  link:
    textColor: "{colors.on-surface}"
---

# Glossier Design System

## Overview

Glossier describes itself as: “Glossier” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text, and **Vivid Indigo (#0600FF)** as the main accent.

Type is set in **Apercu**. Headlines run large; body text is 16px. The surface language is flat. Controls are pill-shaped.

Measured from [glossier.com](https://www.glossier.com/) on December 22, 2026 at 1440×900 and 390×844 from 353 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 13 roles.

- **White (#FFFFFF):** Page background, seen 18 times. Token `background`, CSS `--promo-badge-text-color`.
- **Near Black (#000000):** Primary text and headings, seen 136 times. Token `on-surface`, CSS `--rc-active-color`.
- **Slate (#666666):** Secondary text, seen 12 times. Token `on-surface-variant`.
- **Snow (#F7F7F7):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Warm Snow (#FAF2F4):** Cards and panels, seen 1 time. Token `surface-container`.
- **Mist (#F0F0F0):** Hover and pressed fills, seen 5 times. Token `surface-container-high`.
- **Mist (#E8E8E8):** Highest raised elements, seen 7 times. Token `surface-container-highest`.
- **Mist (#E8E8E8):** Borders and dividers, seen 2 times. Token `outline`.
- **Near Black 6% (#0000000F):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Vivid Indigo (#0600FF):** Brand color in the header, seen 2 times. Token `primary`, CSS `--promo-badge-background-color`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Graphite (#464545):** High-contrast fills, seen 16 times. Token `inverse-surface`.
- **Vivid Red (#E00B1A):** Accent, seen 1 time. Token `secondary`.

## Typography

**Apercu** carries the whole interface. Fallback stack: `Apercu, Gill Sans, sans-serif`. Other loaded fonts: Apercu Mono, Apercu Pro.

- **headline-display:** Apercu 32px at weight 500, line height 0.61. Page title (h1).
- **body-md:** Apercu 16px at weight 400, line height 1.23. Body text.
- **body-sm:** Apercu 12px at weight 400, line height 1.67, tracking 0.003em. Secondary and small text.
- **caption:** Apercu 11px at weight 400, line height 1.78. Captions and fine print.
- **label-md:** Apercu 14px at weight 400, line height 1.4. Buttons, navigation and labels.

## Layout

Spacing is mostly on a 4px grid (72% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 21px, xl 41px.
- **Gaps:** 9px is the most common gap in flex and grid layouts.
- **Breakpoints:** 374px, 413px, 480px, 767px, 768px, 834px, 979px, 980px, 1024px, 1025px, 1280px, 1281px, 1400px, 1401px, 1921px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#F7F7F7 → #FAF2F4 → #F0F0F0 → #E8E8E8) and #E8E8E8 borders.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 52 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Shop now”):** #0600FF fill, #FFFFFF text, 14px/400, padding 8px 16px.
- **button-secondary (“Shop now”):** #FFFFFF fill, #000000 text, 14px/400, padding 8px 16px.
- **button-outline (“Sign up”):** #F7F7F7 fill, #000000 text, 14px/400, padding 0px, border 1px solid #000000.
- **button-outline-hover:** background #E2E2E2, text #000000 on hover.
- **button-ghost (“Previous Slide”):** transparent fill, #000000 text, 14px/400, padding 0px.
- **input-field (“Email Address”):** #FFFFFF fill, #666666 text, 14px/400, padding 22px 8px 6px 8px, border 1px solid #E8E8E8.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F7F7F7, #FAF2F4, #F0F0F0, #E8E8E8.
- Do keep text in 2 levels: #000000, #666666.
- Do use #0600FF as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 21px).
- Do make buttons and chips fully rounded (9999px).
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Apercu.
- Don't use #0600FF for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.4s, 0.5s, 0.2s, 0.1s.

- **Easing:** `ease-in-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/glossier.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
