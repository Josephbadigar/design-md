---
version: alpha
name: Flighty
description: "Light monochrome interface measured from flighty.com: system-ui type with sans-serif, flat surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#0D0021"
  on-surface-muted: "#4C4C4C"
  on-surface-subtle: "#595959"
  outline: "#0000001F"
  primary: "#000000"
  on-primary: "#FFFFFF"
  secondary: "#08A85B"
typography:
  headline-display:
    fontFamily: system-ui
    fontSize: 65px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.015em
  headline-lg:
    fontFamily: system-ui
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: -0.005em
  headline-md:
    fontFamily: system-ui
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.2
  headline-sm:
    fontFamily: system-ui
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
  title-lg:
    fontFamily: system-ui
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.1
  body-md:
    fontFamily: system-ui
    fontSize: 17px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.025em
  body-lg:
    fontFamily: system-ui
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.5
  body-sm:
    fontFamily: sans-serif
    fontSize: 12px
    fontWeight: 400
  label-lg:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
  label-md:
    fontFamily: system-ui
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
  label-sm:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.2
  headline-lg-mobile:
    fontFamily: system-ui
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.009em
  headline-sm-mobile:
    fontFamily: system-ui
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.1
rounded:
  sm: 40px
  md: 50px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 20px
  xl: 56px
  gutter: 10px
components:
  button-ghost:
    textColor: "#0000008C"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.primary}"
---

# Flighty Design System

## Overview

Flighty describes itself as: “The only app that tells you everything about your flight and tracks your lifetime of travel. Get real-time updates, the fastest alerts, and delay predictions, so you're always the first to know and rebook.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **system-ui** and **sans-serif**. Headlines run large with tight negative tracking; body text is 17px. The surface language is flat. Controls are pill-shaped.

Measured from [flighty.com](https://flighty.com/) on November 29, 2026 at 1440×900 and 390×844 from 295 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles.

- **White (#FFFFFF):** Page background, seen 2 times. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 44 times. Token `on-surface`.
- **Deep Violet (#0D0021):** Secondary text, seen 2 times. Token `on-surface-variant`.
- **Graphite (#4C4C4C):** Muted text and metadata, seen 5 times. Token `on-surface-muted`.
- **Slate (#595959):** Subtle text and placeholders, seen 4 times. Token `on-surface-subtle`.
- **Near Black 12% (#0000001F):** Borders and dividers, seen 1 time. Token `outline`.
- **Near Black (#000000):** Primary actions (the main text color; the palette is monochrome), seen 50 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Dark Teal (#08A85B):** Accent in text, fills and borders, seen 2 times. Token `secondary`.

## Typography

**system-ui** and **sans-serif** share the interface. Fallback stack: `system-ui, -apple-system, BlinkMacSystemFont, Segoe UI`. Other loaded fonts: EB Garamond, Indie Flower, SF Pro Text Regular, SF Pro Text Semibold.

- **headline-display:** system-ui 65px at weight 700, line height 1.2, tracking -0.015em. Page title (h1).
- **headline-lg:** system-ui 56px at weight 700, line height 1, tracking -0.005em (32px on mobile). Section headings (h2).
- **headline-md:** system-ui 48px at weight 700, line height 1.2. Sub-section headings.
- **headline-sm:** system-ui 44px at weight 700, line height 1.1 (32px on mobile). Card and feature titles.
- **title-lg:** system-ui 32px at weight 600, line height 1.1. Small titles.
- **body-md:** system-ui 17px at weight 500, line height 1.2, tracking -0.025em. Body text.
- **body-lg:** system-ui 18px at weight 500, line height 1.5. Lead paragraphs.
- **body-sm:** sans-serif 12px at weight 400. Secondary and small text.
- **label-lg:** system-ui 16px at weight 600, line height 1.5. Large buttons and tabs.
- **label-md:** system-ui 15px at weight 400, line height 1.5. Buttons, navigation and labels.
- **label-sm:** system-ui 14px at weight 500, line height 1.2. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 34% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 10px, lg 20px, xl 56px.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Breakpoints:** 789.98px, 790px, 809px, 1199.98px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from color contrast and #0000001F borders.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **sm (40px):** 8 elements.
- **md (50px):** 8 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-ghost (“Cookie Settings”):** transparent fill, #0000008C text, 15px/400, padding 0px.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page.
- Do keep text in 4 levels: #000000, #0D0021, #4C4C4C, #595959.
- Do let contrast carry emphasis; primary actions use #000000 on #FFFFFF.
- Do set headlines in system-ui with tight tracking (-0.015em).
- Do reuse the measured spacing steps (8px, 10px, 20px).
- Do make buttons and chips fully rounded (9999px); most other elements use 40px corners.
- Don't add drop shadows for depth; use borders and contrast.
- Don't introduce new font families beyond system-ui and sans-serif.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.

Generated by [Sitepeel](https://sitepeel.dev/design-md/flighty.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
