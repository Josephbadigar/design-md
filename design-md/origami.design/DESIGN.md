---
version: alpha
name: Origami Studio
description: "Light interface measured from origami.design: Sf ui display type, vivid blue accents, tonal surfaces and 8px corners."
colors:
  background: "#ECECEC"
  surface: "#ECECEC"
  on-surface: "#232323"
  on-background: "#232323"
  on-surface-variant: "#5E5E5E"
  on-surface-muted: "#999999"
  surface-container-low: "#FFFFFF"
  outline: "#FFFFFF"
  primary: "#008EF4"
  on-primary: "#FFFFFF"
  inverse-surface: "#343739"
  secondary: "#0070C4"
typography:
  headline-display:
    fontFamily: Sf ui display
    fontSize: 78px
    fontWeight: 700
    lineHeight: 1.15
  headline-lg:
    fontFamily: Sf ui display
    fontSize: 54px
    fontWeight: 700
  headline-md:
    fontFamily: Sf ui display
    fontSize: 48px
    fontWeight: 800
    lineHeight: 1.15
  headline-sm:
    fontFamily: Sf ui display
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
  body-md:
    fontFamily: Sf ui display
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.15
  body-lg:
    fontFamily: Sf ui display
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.2
  body-sm:
    fontFamily: Sf ui display
    fontSize: 13px
    fontWeight: 400
    lineHeight: 2
  label-md:
    fontFamily: Sf ui display
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.15
  headline-display-mobile:
    fontFamily: Sf ui display
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.15
  headline-lg-mobile:
    fontFamily: Sf ui display
    fontSize: 28px
    fontWeight: 700
  headline-sm-mobile:
    fontFamily: Sf ui display
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.15
rounded:
  md: 8px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 40px
  gutter: 8px
  section: 80px
  margin: 20px
  container: 1280px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 14px 22px
    height: 46px
  button-primary-hover:
    backgroundColor: "#007EDA"
  button-outline:
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 14px 22px
    height: 48px
  button-outline-hover:
    textColor: "#007EDA"
  button-ghost:
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 14px 22px
  link:
    textColor: "{colors.on-primary}"
---

# Origami Studio Design System

## Overview

Origami Studio describes itself as: “With a new canvas interface, dynamic layout, Figma & Sketch support and a ton of peformance improvements and new patches.” The interface is light, built on **Mist (#ECECEC)** with **Charcoal (#232323)** text, and **Vivid Blue (#008EF4)** as the main accent.

Type is set in **Sf ui display**. Headlines run large; body text is 16px. The surface language is flat. Corners are mostly 8px.

Measured from [origami.design](https://origami.design/) on November 29, 2026 at 1440×900 and 390×844 from 115 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles, plus gradient stops #233348.

- **Mist (#ECECEC):** Page background, seen 1 time. Token `background`.
- **Charcoal (#232323):** Primary text and headings. Token `on-surface`.
- **Slate (#5E5E5E):** Secondary text, seen 5 times. Token `on-surface-variant`.
- **Gray (#999999):** Muted text and metadata, seen 8 times. Token `on-surface-muted`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **White (#FFFFFF):** Borders and dividers, seen 1 time. Token `outline`.
- **Vivid Blue (#008EF4):** Primary buttons and calls to action, seen 7 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Graphite (#343739):** High-contrast fills, seen 4 times. Token `inverse-surface`.
- **Blue (#0070C4):** Accent, seen 5 times. Token `secondary`.

## Typography

**Sf ui display** carries the whole interface. Fallback stack: `Sf ui display, -apple-system, system-ui, BlinkMacSystemFont`.

- **headline-display:** Sf ui display 78px at weight 700, line height 1.15 (42px on mobile). Page title (h1).
- **headline-lg:** Sf ui display 54px at weight 700 (28px on mobile). Section headings (h2).
- **headline-md:** Sf ui display 48px at weight 800, line height 1.15. Sub-section headings.
- **headline-sm:** Sf ui display 36px at weight 700, line height 1.15 (24px on mobile). Card and feature titles.
- **body-md:** Sf ui display 16px at weight 400, line height 1.15. Body text.
- **body-lg:** Sf ui display 24px at weight 400, line height 1.2. Lead paragraphs.
- **body-sm:** Sf ui display 13px at weight 400, line height 2. Secondary and small text.
- **label-md:** Sf ui display 16px at weight 700, line height 1.15. Buttons, navigation and labels.

## Layout

Spacing is mostly on a 4px grid (88% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 20px, xl 40px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1280px.
- **Page margin:** 20px on each side of full-width sections.
- **Breakpoints:** 667px, 767px, 1024px, 1120px, 1281px, 1320px, 1400px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF) and #FFFFFF borders.

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **md (8px):** 40 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Download Origami Studio”):** #008EF4 fill, #FFFFFF text, 16px/600, 8px radius, padding 14px 22px.
- **button-primary-hover:** background #007EDA, text #FFFFFF on hover.
- **button-outline (“Watch Tutorial”):** transparent fill, #008EF4 text, 16px/600, 8px radius, padding 14px 22px, border 1px solid #008EF4.
- **button-outline-hover:** background #00000000, text #007EDA on hover.
- **button-ghost (“Watch Tutorial”):** transparent fill, #008EF4 text, 16px/600, 8px radius, padding 14px 22px, border 1px solid #008EF4.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #ECECEC for the page and lift surfaces in small steps: #FFFFFF.
- Do keep text in 3 levels: #232323, #5E5E5E, #999999.
- Do reserve #008EF4 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 20px).
- Do use 8px corners on most elements.
- Don't use #999999 for body text; it reaches 2.41:1 on #ECECEC. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Sf ui display.
- Don't use #008EF4 for large backgrounds or body text.
- Don't make interface transitions slower than 0.25s.

## Motion

Interface transitions are quick: 0.15s, 0.25s.

- **Easing:** `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/origami.design/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
