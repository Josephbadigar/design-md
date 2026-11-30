---
version: alpha
name: rabbit
description: "Light interface measured from rabbit.tech: powerGroteskFont type, vivid orange accents, flat surfaces and pill-shaped controls."
colors:
  background: "#D5D8DC"
  surface: "#D5D8DC"
  on-surface: "#000000"
  on-background: "#000000"
  outline: "#B8BCC2"
  primary: "#FF5705"
  on-primary: "#000000"
  secondary: "#FF4612"
typography:
  headline-display:
    fontFamily: powerGroteskFont
    fontSize: 128px
    fontWeight: 200
    lineHeight: 0.9
  headline-lg:
    fontFamily: powerGroteskFont
    fontSize: 72px
    fontWeight: 200
    lineHeight: 0.93
  headline-md:
    fontFamily: powerGroteskFont
    fontSize: 68px
    fontWeight: 200
    lineHeight: 0.95
  headline-sm:
    fontFamily: powerGroteskFont
    fontSize: 28px
    fontWeight: 300
    lineHeight: 1.3
  body-md:
    fontFamily: powerGroteskFont
    fontSize: 24px
    fontWeight: 300
    lineHeight: 1.5
  body-sm:
    fontFamily: powerGroteskFont
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  caption:
    fontFamily: powerGroteskFont
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.71
    letterSpacing: 0.029em
  label-md:
    fontFamily: powerGroteskFont
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  headline-display-mobile:
    fontFamily: powerGroteskFont
    fontSize: 64.5px
    fontWeight: 200
    lineHeight: 0.9
  headline-lg-mobile:
    fontFamily: powerGroteskFont
    fontSize: 39px
    fontWeight: 200
    lineHeight: 0.93
rounded:
  md: 9px
  full: 9999px
spacing:
  md: 16px
  lg: 30px
  xl: 44px
  gutter: 16px
  section: 80px
  margin: 16px
components:
  button-primary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: 9.54px 32.86px
    height: 72px
  button-primary-hover:
    backgroundColor: "#FF6B2E"
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.caption}"
    rounded: 0px
    padding: 0px
---

# rabbit Design System

## Overview

rabbit describes itself as: “say what you want to make, find or finish. OS3 works through the steps — on the web, in Telegram, on r1, and on the computers you connect. start free with the rabbit-hosted model, no API key needed.” The interface is light, built on **Cool Silver (#D5D8DC)** with **Near Black (#000000)** text, and **Vivid Orange (#FF5705)** as the main accent.

Type is set in **powerGroteskFont**. Headlines run large; body text is 24px. The surface language is flat. Controls are pill-shaped.

Measured from [rabbit.tech](https://rabbit.tech/) on November 29, 2026 at 1440×900 and 390×844 from 349 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 6 roles.

- **Cool Silver (#D5D8DC):** Page background, seen 2 times. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 120 times. Token `on-surface`.
- **Cool Silver (#B8BCC2):** Borders and dividers, seen 4 times. Token `outline`.
- **Vivid Orange (#FF5705):** Brand color in the header, seen 1 time. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Vivid Red (#FF4612):** Secondary buttons, seen 3 times. Token `secondary`.

## Typography

**powerGroteskFont** carries the whole interface. Fallback stack: `__powerGroteskFont_859336, __powerGroteskFont_Fallback_859336`. Other loaded fonts: __archivoFont_931059, __powerGroteskFont_859336.

- **headline-display:** powerGroteskFont 128px at weight 200, line height 0.9 (64.5px on mobile). Page title (h1).
- **headline-lg:** powerGroteskFont 72px at weight 200, line height 0.93 (39px on mobile). Section headings (h2).
- **headline-md:** powerGroteskFont 68px at weight 200, line height 0.95. Sub-section headings.
- **headline-sm:** powerGroteskFont 28px at weight 300, line height 1.3. Card and feature titles.
- **body-md:** powerGroteskFont 24px at weight 300, line height 1.5. Body text.
- **body-sm:** powerGroteskFont 16px at weight 400, line height 1.5. Secondary and small text.
- **caption:** powerGroteskFont 14px at weight 400, line height 1.71, tracking 0.029em. Captions and fine print.
- **label-md:** powerGroteskFont 14px at weight 500, line height 1.43. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 47% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** md 16px, lg 30px, xl 44px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Page margin:** 16px on each side of full-width sections.
- **Breakpoints:** 640px, 767px, 768px, 1024px, 1280px, 1536px, 1600px, 1750px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from color contrast and #B8BCC2 borders.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **md (9px):** 32 elements.
- **full (9999px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“try OS3”):** #FF4612 fill, #000000 text, 53px/200, 9999px radius, padding 9.54px 32.86px.
- **button-primary-hover:** background #FF6B2E, text #000000 on hover.
- **button-ghost (“View cart”):** transparent fill, #000000 text, 14px/400, padding 0px.

## Do's and Don'ts

- Do use #D5D8DC for the page.
- Do use #FF5705 as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (16px, 30px).
- Do make buttons and chips fully rounded (9999px); most other elements use 9px corners.
- Don't add drop shadows for depth; use borders and contrast.
- Don't introduce new font families beyond powerGroteskFont.
- Don't use #FF5705 for large backgrounds or body text.
- Don't make interface transitions slower than 0.45s.

## Motion

Interface transitions are quick: 0.32s, 0.45s. Longer ambient animations run 0.7s.

- **Easing:** `cubic-bezier(0.16, 1, 0.3, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/rabbit.tech/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
