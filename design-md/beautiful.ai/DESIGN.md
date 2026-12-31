---
version: alpha
name: Beautiful
description: "Dark interface measured from beautiful.ai: Post Grotesk 2026 type with Post Grotesk, vivid cyan accents, tonal surfaces and 12px corners."
colors:
  background: "#001A24"
  surface: "#001A24"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#EEEEEE"
  on-surface-muted: "#B3BBBE"
  surface-container-low: "#00121A"
  overlay: "#D8DADAB3"
  overlay-strong: "#FFFFFF33"
  primary: "#00B9FF"
  on-primary: "#000000"
  secondary: "#52D0FF"
typography:
  headline-display:
    fontFamily: Post Grotesk 2026
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Post Grotesk 2026
    fontSize: 58px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.03em
  headline-md:
    fontFamily: Post Grotesk 2026
    fontSize: 46px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.03em
  headline-sm:
    fontFamily: Post Grotesk 2026
    fontSize: 37px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.01em
  title-lg:
    fontFamily: Post Grotesk 2026
    fontSize: 30px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.03em
  body-md:
    fontFamily: Post Grotesk
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: Post Grotesk
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Post Grotesk 2026
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-sm:
    fontFamily: Post Grotesk
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.2
  headline-display-mobile:
    fontFamily: Post Grotesk 2026
    fontSize: 36.5px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.01em
  headline-md-mobile:
    fontFamily: Post Grotesk 2026
    fontSize: 26px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.03em
  title-lg-mobile:
    fontFamily: Post Grotesk 2026
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.03em
rounded:
  xs: 6px
  sm: 8px
  md: 9.6px
  lg: 12px
  xl: 18px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 56.72px
  gutter: 16px
components:
  button-ghost:
    rounded: 4px
    padding: 10px 28px
  card:
    backgroundColor: "#F0F3F5"
    textColor: "{colors.background}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 0px
  link:
    textColor: "{colors.background}"
---

# Beautiful Design System

## Overview

Beautiful describes itself as: “The AI presentation platform built for enterprise teams. Beautiful.ai keeps every deck on-brand and ready to share across the whole company.” The interface is dark, built on **Deep Cyan (#001A24)** with **White (#FFFFFF)** text, and **Vivid Cyan (#00B9FF)** as the main accent.

Type is set in **Post Grotesk 2026** and **Post Grotesk**. Headlines run large with tight negative tracking; body text is 18px. Depth comes from soft drop shadows. Corners are mostly 12px.

Measured from [beautiful.ai](https://www.beautiful.ai/) on December 30, 2026 at 1440×900 and 390×844 from 477 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles.

- **Deep Cyan (#001A24):** Page background, seen 9 times. Token `background`, CSS `--_theme---text-link--text`.
- **White (#FFFFFF):** Primary text and headings, seen 68 times. Token `on-surface`, CSS `--color`.
- **Mist (#EEEEEE):** Secondary text, seen 21 times. Token `on-surface-variant`.
- **Cool Silver (#B3BBBE):** Muted text and metadata, seen 3 times. Token `on-surface-muted`.
- **Deep Cyan (#00121A):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Silver 70% (#D8DADAB3):** Translucent fill for cards and controls, seen 3 times. Token `overlay`.
- **White 20% (#FFFFFF33):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Vivid Cyan (#00B9FF):** Brand accent (CSS variable), seen 2 times. Token `primary`, CSS `--swatch--light-blue`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Cyan (#52D0FF):** Accent (CSS variable), seen 1 time. Token `secondary`.

## Typography

**Post Grotesk 2026** and **Post Grotesk** share the interface. Fallback stack: `Post Grotesk 2026, Arial, sans-serif`. Other loaded fonts: Post Grotesk Woff2, Post grotesk, Inter.

- **headline-display:** Post Grotesk 2026 72px at weight 500, line height 1, tracking -0.01em (36.5px on mobile). Page title (h1).
- **headline-lg:** Post Grotesk 2026 58px at weight 500, line height 1.15, tracking -0.03em. Section headings (h2).
- **headline-md:** Post Grotesk 2026 46px at weight 500, line height 1.2, tracking -0.03em (26px on mobile). Sub-section headings.
- **headline-sm:** Post Grotesk 2026 37px at weight 500, line height 1.3, tracking -0.01em. Card and feature titles.
- **title-lg:** Post Grotesk 2026 30px at weight 500, line height 1.3, tracking -0.03em (18px on mobile). Small titles.
- **body-md:** Post Grotesk 18px at weight 400, line height 1.4. Body text.
- **body-sm:** Post Grotesk 14px at weight 400, line height 1.5. Secondary and small text.
- **label-md:** Post Grotesk 2026 16px at weight 500, line height 1.5. Buttons, navigation and labels.
- **label-sm:** Post Grotesk 12px at weight 700, line height 1.2. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 68% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 16px, lg 24px, xl 56.72px.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Breakpoints:** 479px, 767px, 768px, 991px, 1280px, 1440px, 1920px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(193, 147, 167, 0.3) 14px 16px 70px 0px`

## Shapes

Most elements use 12px corners. Measured radii, most used first:

- **lg (12px):** 166 elements.
- **md (9.6px):** 40 elements.
- **xs (6px):** 24 elements.
- **sm (8px):** 16 elements.
- **xl (18px):** 16 elements.
- **full (9999px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-ghost (“Do Not Sell or Share My Personal”):** transparent fill, 13px/600, 4px radius, padding 10px 28px.
- **card:** #F0F3F5 fill, #001A24 text, 18px/400, 12px radius, padding 0px.
- **link:** transparent fill, #001A24 text, padding 0px.

## Do's and Don'ts

- Do use #001A24 for the page and lift surfaces in small steps: #00121A.
- Do keep text in 3 levels: #FFFFFF, #EEEEEE, #B3BBBE.
- Do use #00B9FF as the brand accent: header, logo and key highlights.
- Do set headlines in Post Grotesk 2026 with tight tracking (-0.01em).
- Do reuse the measured spacing steps (8px, 16px, 24px).
- Do use 12px corners on most elements; larger surfaces also use 9.6px, 6px and 8px.
- Don't introduce new font families beyond Post Grotesk 2026 and Post Grotesk.
- Don't use #00B9FF for large backgrounds or body text.
- Don't make interface transitions slower than 0.35s.

## Motion

Interface transitions are quick: 0.2s, 0.35s, 0.3s.

- **Easing:** `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/beautiful.ai/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
