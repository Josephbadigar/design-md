---
version: alpha
name: Redis
description: "Dark interface measured from redis.io: primaryFont type with Space Grotesk, vivid red accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#091A23"
  surface: "#091A23"
  on-surface: "#B9C2C6"
  on-background: "#B9C2C6"
  on-surface-strong: "#FFFFFF"
  surface-container-low: "#0D212C"
  surface-container: "#351D22"
  outline: "#163341"
  outline-variant: "#2D4754"
  primary: "#FF4438"
  on-primary: "#000000"
  inverse-surface: "#5C707A"
  secondary: "#DCFF1E"
typography:
  headline-display:
    fontFamily: primaryFont
    fontSize: 100px
    fontWeight: 700
    lineHeight: 0.9
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.2
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.2
  headline-sm:
    fontFamily: Space Grotesk
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.5
  body-md:
    fontFamily: Times New Roman
    fontSize: 16px
    fontWeight: 400
  body-sm:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
  code:
    fontFamily: Space Mono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.107em
  headline-display-mobile:
    fontFamily: primaryFont
    fontSize: 64px
    fontWeight: 700
    lineHeight: 0.9
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.2
rounded:
  sm: 4px
  md: 10px
  lg: 200px
  full: 9999px
spacing:
  xs: 2px
  sm: 8px
  md: 10px
  lg: 32px
  xl: 40px
  gutter: 8px
  section: 72px
components:
  button-outline:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: 1px
    height: 33px
  button-outline-hover:
    backgroundColor: "#8A221C"
  button-secondary:
    backgroundColor: "{colors.outline}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.label-md}"
    rounded: 5px
    padding: 12px 40px
    height: 47px
  button-secondary-hover:
    backgroundColor: "{colors.outline-variant}"
  button-ghost:
    textColor: "{colors.on-surface}"
    rounded: "{rounded.sm}"
    padding: 10px 20px
    height: 43px
  input-field:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "#D9D9D9"
    rounded: 5px
    padding: 0px
  card:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 32px
  link:
    textColor: "{colors.on-surface-strong}"
---

# Redis Design System

## Overview

Redis describes itself as: “Developers love Redis. Unlock the full potential of the Redis database with Redis Enterprise and start building blazing fast apps.” The interface is dark, built on **Deep Blue (#091A23)** with **Cool Silver (#B9C2C6)** text, and **Vivid Red (#FF4438)** as the main accent.

Type is set in **primaryFont** and **Space Grotesk**, with **Space Mono** for code. Headlines run large with tight negative tracking; body text is 16px. The surface language is flat. Controls are pill-shaped.

Measured from [redis.io](https://redis.io/) on December 24, 2026 at 1440×900 and 390×844 from 303 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles, plus gradient stops #091A23.

- **Deep Blue (#091A23):** Page background, seen 11 times. Token `background`.
- **Cool Silver (#B9C2C6):** Primary text and headings, seen 38 times. Token `on-surface`.
- **White (#FFFFFF):** Headings and emphasis, seen 35 times. Token `on-surface-strong`.
- **Deep Blue (#0D212C):** Raised areas one step from the page, seen 8 times. Token `surface-container-low`.
- **Deep Red (#351D22):** Cards and panels, seen 4 times. Token `surface-container`.
- **Deep Cyan (#163341):** Borders and dividers, seen 25 times. Token `outline`.
- **Dark Blue (#2D4754):** Secondary dividers, seen 3 times. Token `outline-variant`.
- **Vivid Red (#FF4438):** Brand color in the logo, seen 23 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Blue (#5C707A):** High-contrast fills, seen 12 times. Token `inverse-surface`.
- **Vivid Lime (#DCFF1E):** Accent in text, fills and borders, seen 10 times. Token `secondary`.

## Typography

**primaryFont**, **Space Grotesk**, **Times New Roman** and **Space Mono** (monospace) share the interface. Fallback stack: `primaryFont, primaryFont Fallback, sans-serif`.

- **headline-display:** primaryFont 100px at weight 700, line height 0.9, tracking -0.01em, uppercase (64px on mobile). Page title (h1).
- **headline-lg:** Space Grotesk 32px at weight 500, line height 1.2 (24px on mobile). Section headings (h2).
- **headline-md:** Space Grotesk 24px at weight 500, line height 1.2. Sub-section headings.
- **headline-sm:** Space Grotesk 20px at weight 500, line height 1.5. Card and feature titles.
- **body-md:** Times New Roman 16px at weight 400. Body text.
- **body-sm:** Space Grotesk 14px at weight 400, line height 1.5. Secondary and small text.
- **label-md:** Space Grotesk 14px at weight 500, line height 1.5. Buttons, navigation and labels.
- **code:** Space Mono 14px at weight 400, line height 1.2, tracking 0.107em. Code and technical values.

## Layout

Spacing does not follow a strict grid: 61% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 8px, md 10px, lg 32px, xl 40px.
- **Sections:** 72px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 399px, 499px, 540px, 659px, 768px, 769px, 899px, 900px, 1024px, 1025px, 1140px, 1259px, 1260px, 1599px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#0D212C → #351D22) and #163341 borders.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **sm (4px):** 72 elements.
- **full (9999px):** 60 elements.
- **md (10px):** 20 elements.
- **lg (200px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“Redis Iris”):** #351D22 fill, #FFFFFF text, 14px/500, 200px radius, padding 1px.
- **button-outline-hover:** background #8A221C, text #FFFFFF on hover.
- **button-secondary (“Get a demo”):** #163341 fill, #FFFFFF text, 14px/500, 5px radius, padding 12px 40px, border 1px solid #2D4754.
- **button-secondary-hover:** background #2D4754, text #FFFFFF on hover.
- **button-ghost (“Inconsistent answers”):** transparent fill, #B9C2C6 text, 13.3333px/400, 4px radius, padding 10px 20px, border 1px solid #163341.
- **input-field (“Switch language”):** #0D212C fill, #D9D9D9 text, 12px/400, 5px radius, padding 0px.
- **card:** #0D212C fill, #FFFFFF text, 16px/400, 10px radius, padding 32px, border 1px solid #163341.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #091A23 for the page and lift surfaces in small steps: #0D212C, #351D22.
- Do keep text in 2 levels: #B9C2C6, #FFFFFF.
- Do use #FF4438 as the brand accent: header, logo and key highlights.
- Do set headlines in primaryFont with tight tracking (-0.01em).
- Do reuse the measured spacing steps (8px, 10px, 32px).
- Do make buttons and chips fully rounded (9999px); most other elements use 4px corners.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond primaryFont, Space Grotesk, Times New Roman and Space Mono.
- Don't use #FF4438 for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.2s, 0.3s, 0.15s, 0.4s. Longer ambient animations run 0.8s.

- **Easing:** `ease`, `ease-in-out`, `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/redis.io/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
