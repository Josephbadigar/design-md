---
version: alpha
name: Rapha
description: "Light monochrome interface measured from rapha.cc: tradeGothic20 type with trade-gothic-next, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#595959"
  on-surface-muted: "#767676"
  surface-container-low: "#F2F2F2"
  primary: "#000000"
  on-primary: "#FFFFFF"
typography:
  headline-display:
    fontFamily: tradeGothic20
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
  headline-lg:
    fontFamily: tradeGothic20
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
  body-md:
    fontFamily: trade-gothic-next
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.7
  label-lg:
    fontFamily: trade-gothic-next
    fontSize: 16px
    fontWeight: 400
  label-md:
    fontFamily: tradeGothic20
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
  label-sm:
    fontFamily: tradeGothic20
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
  headline-display-mobile:
    fontFamily: tradeGothic20
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
rounded:
  full: 9999px
spacing:
  xs: 2px
  sm: 8px
  md: 12px
  lg: 24px
  xl: 64px
  gutter: 8px
  section: 64px
  margin: 48px
components:
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: 0px
    padding: 1px 6px
  link:
    textColor: "{colors.primary}"
---

# Rapha Design System

## Overview

Rapha describes itself as: “We exist to inspire the world to live life by bike, because it’s never just a ride. Shop the world’s finest riding apparel, made by cyclists, for cyclists.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **tradeGothic20** and **trade-gothic-next**. Headlines run large; body text is 14px. The surface language is flat. Controls are pill-shaped.

Measured from [rapha.cc](https://www.rapha.cc/us/en) on November 29, 2026 at 1440×900 and 390×844 from 260 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 7 roles.

- **White (#FFFFFF):** Page background, seen 6 times. Token `background`, CSS `--_1r5fuqt2t`.
- **Near Black (#000000):** Primary text and headings, seen 61 times. Token `on-surface`, CSS `--_1r5fuqt2q`.
- **Slate (#595959):** Secondary text, seen 5 times. Token `on-surface-variant`, CSS `--_1r5fuqt8`.
- **Slate (#767676):** Muted text and metadata, seen 19 times. Token `on-surface-muted`.
- **Mist (#F2F2F2):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`, CSS `--_1r5fuqt1`.
- **Near Black (#000000):** Primary actions (the main text color; the palette is monochrome), seen 87 times. Token `primary`, CSS `--_1r5fuqt2q`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.

## Typography

**tradeGothic20** and **trade-gothic-next** share the interface. Fallback stack: `tradeGothic20, tradeGothic20 Fallback, trade-gothic-next-condensed, raphaSansCondensed`. Other loaded fonts: Rapha Serif Text.

- **headline-display:** tradeGothic20 44px at weight 700, line height 1.2, tracking 0.05em, uppercase (32px on mobile). Page title (h1).
- **headline-lg:** tradeGothic20 24px at weight 700, line height 1.2, tracking 0.05em. Section headings (h2).
- **body-md:** trade-gothic-next 14px at weight 400, line height 1.7. Body text.
- **label-lg:** trade-gothic-next 16px at weight 400. Large buttons and tabs.
- **label-md:** tradeGothic20 15px at weight 700, line height 1.2, tracking 0.05em. Buttons, navigation and labels.
- **label-sm:** tradeGothic20 14px at weight 700, line height 1.2, tracking 0.05em, uppercase. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 60% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 8px, md 12px, lg 24px, xl 64px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Page margin:** 48px on each side of full-width sections.
- **Breakpoints:** 360px, 480px, 600px, 767px, 767.98px, 768px, 991px, 991.98px, 992px, 1199.98px, 1200px, 1400px, 1440px, 1600px, 1900px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#F2F2F2).

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-ghost (“Play”):** transparent fill, #000000 text, 16px/400, padding 1px 6px.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F2F2F2.
- Do keep text in 3 levels: #000000, #595959, #767676.
- Do let contrast carry emphasis; primary actions use #000000 on #FFFFFF.
- Do reuse the measured spacing steps (8px, 12px, 24px).
- Do make buttons and chips fully rounded (9999px).
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond tradeGothic20 and trade-gothic-next.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.15s, 0.2s, 0.3s, 0.4s.

- **Easing:** `ease-in-out`, `ease`, `ease-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/rapha.cc/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
