---
version: alpha
name: Plasmic
description: "Light monochrome interface measured from plasmic.app: Inter type, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#0D0D12"
  on-background: "#0D0D12"
  on-surface-variant: "#666C7F"
  surface-container-low: "#ECEFF3"
  overlay: "#FFFFFFCC"
  outline: "#ECEFF3"
  primary: "#0D0D12"
  on-primary: "#EDEDEC"
  inverse-surface: "#060317"
  secondary: "#7F4AFD"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 80px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.037em
  headline-lg:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: 600
    lineHeight: 1.11
  headline-md:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 500
    lineHeight: 1.17
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.8
    letterSpacing: -0.01em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: -0.01em
  headline-display-mobile:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.17
    letterSpacing: -0.021em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 44px
    fontWeight: 600
    lineHeight: 1.18
  headline-md-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.2
  headline-sm-mobile:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.01em
rounded:
  sm: 6px
  md: 32px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  xl: 64px
  gutter: 8px
  section: 72px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.headline-sm}"
    rounded: "{rounded.full}"
    padding: 1px
    height: 50px
  button-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.headline-sm}"
    rounded: "{rounded.full}"
    padding: 1px
    height: 39px
  button-tertiary:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.headline-sm}"
    rounded: "{rounded.full}"
    padding: 1px
    height: 50px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.headline-sm}"
    rounded: "{rounded.full}"
    padding: 1px
---

# Plasmic Design System

## Overview

Plasmic describes itself as: “Plasmic lets you build powerful web apps super fast, from internal tools to user facing products. Integrate with your codebase for unlimited possibilities.” The interface is light, built on **White (#FFFFFF)** with **Charcoal (#0D0D12)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Inter**. Headlines run large with tight negative tracking; body text is 16px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [plasmic.app](https://www.plasmic.app/) on November 29, 2026 at 1440×900 and 390×844 from 203 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles, plus gradient stops #8636F8, #00AAFF, #F020B3, #F8475E.

- **White (#FFFFFF):** Page background, seen 2 times. Token `background`.
- **Charcoal (#0D0D12):** Primary text and headings, seen 53 times. Token `on-surface`.
- **Blue (#666C7F):** Secondary text, seen 6 times. Token `on-surface-variant`.
- **Cool Mist (#ECEFF3):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **White 80% (#FFFFFFCC):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Cool Mist (#ECEFF3):** Borders and dividers, seen 1 time. Token `outline`.
- **Charcoal (#0D0D12):** Primary buttons and calls to action, seen 63 times. Token `primary`.
- **Mist (#EDEDEC):** Text and icons on primary. Token `on-primary`.
- **Deep Indigo (#060317):** High-contrast fills, seen 1 time. Token `inverse-surface`.
- **Violet (#7F4AFD):** Accent in text, fills and borders, seen 3 times. Token `secondary`.

## Typography

**Inter** carries the whole interface. Fallback stack: `Inter, sans-serif`.

- **headline-display:** Inter 80px at weight 600, line height 1.1, tracking -0.037em (48px on mobile). Page title (h1).
- **headline-lg:** Inter 72px at weight 600, line height 1.11 (44px on mobile). Section headings (h2).
- **headline-md:** Inter 48px at weight 500, line height 1.17 (40px on mobile). Sub-section headings.
- **headline-sm:** Inter 20px at weight 400, line height 1.8, tracking -0.01em (16px on mobile). Card and feature titles.
- **body-md:** Inter 16px at weight 400, line height 1.5. Body text.
- **body-sm:** Inter 12px at weight 400, line height 1.33. Secondary and small text.
- **label-md:** Inter 14px at weight 500, line height 1.43, tracking -0.01em. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 63% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 12px, xl 64px.
- **Sections:** 72px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 0px, 400px, 628px, 640px, 750px, 768px, 1024px, 1065px, 1400px, 2000px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.22) 0px 8px 32px -8px, rgba(0, 0, 0, 0.14) 0px 8px 20px -16px`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 60 elements.
- **sm (6px):** 4 elements.
- **md (32px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started free”):** #0D0D12 fill, #EDEDEC text, 20px/400, 999px radius, padding 1px.
- **button-secondary (“Sign Up”):** #0D0D12 fill, #EDEDEC text, 20px/400, 999px radius, padding 1px.
- **button-tertiary (“Explore Plasmic AI”):** #FFFFFF fill, #0D0D12 text, 20px/400, 999px radius, padding 1px.
- **button-ghost (“Product”):** transparent fill, #0D0D12 text, 20px/400, 999px radius, padding 1px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #ECEFF3.
- Do keep text in 2 levels: #0D0D12, #666C7F.
- Do let contrast carry emphasis; primary actions use #0D0D12 on #FFFFFF.
- Do set headlines in Inter with tight tracking (-0.037em).
- Do reuse the measured spacing steps (8px, 12px).
- Do make buttons and chips fully rounded (9999px); most other elements use 6px corners.
- Don't introduce new font families beyond Inter.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.233s.

## Motion

Interface transitions are quick: 0.2s, 0.233s.

- **Easing:** `ease-out`, `ease-in-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/plasmic.app/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
