---
version: alpha
name: Element Plus
description: "Light interface measured from element-plus.org: Inter type, blue accents, tonal surfaces and 6px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#303133"
  on-background: "#303133"
  on-surface-variant: "#606266"
  on-surface-muted: "#99A9BF"
  surface-container-low: "#ECF5FF"
  surface-container: "#F2F2F2"
  overlay: "#FFFFFFCC"
  outline: "#DCDFE6"
  outline-variant: "#E4E7ED"
  primary: "#409EFF"
  on-primary: "#000000"
  secondary: "#C7DEFF"
  tertiary: "#022EB9"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 800
    lineHeight: 1.25
  headline-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.4
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.25
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.7
  label-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 2
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.8
  headline-display-mobile:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: 800
    lineHeight: 1.25
rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 10px
  xl: 20px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 48px
  gutter: 16px
  section: 55px
  container: 1200px
components:
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "#909399"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px 8px
    height: 38px
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-md}"
    rounded: "{rounded.xl}"
    padding: 8px 15px
    height: 32px
  button-ghost-hover:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.primary}"
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 5px
    padding: 0px
  link:
    textColor: "{colors.primary}"
---

# Element Plus Design System

## Overview

Element Plus describes itself as: “A Vue 3 based component library for designers and developers” The interface is light, built on **White (#FFFFFF)** with **Graphite (#303133)** text, and **Blue (#409EFF)** as the main accent.

Type is set in **Inter**. Headlines run large; body text is 16px. The surface language is flat. Corners are mostly 6px.

Measured from [element-plus.org](https://element-plus.org/) on November 29, 2026 at 1440×900 and 390×844 from 181 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 13 roles.

- **White (#FFFFFF):** Page background, seen 10 times. Token `background`, CSS `--vp-button-brand-active-text`.
- **Graphite (#303133):** Primary text and headings, seen 17 times. Token `on-surface`.
- **Cool Slate (#606266):** Secondary text, seen 17 times. Token `on-surface-variant`.
- **Blue (#99A9BF):** Muted text and metadata, seen 3 times. Token `on-surface-muted`.
- **Pale Blue (#ECF5FF):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Mist (#F2F2F2):** Cards and panels, seen 1 time. Token `surface-container`.
- **White 80% (#FFFFFFCC):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Cool Mist (#DCDFE6):** Borders and dividers, seen 6 times. Token `outline`.
- **Cool Mist (#E4E7ED):** Secondary dividers, seen 3 times. Token `outline-variant`.
- **Blue (#409EFF):** Most used accent color, seen 8 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Pale Blue (#C7DEFF):** Accent (CSS variable). Token `secondary`.
- **Dark Blue (#022EB9):** Accent (CSS variable). Token `tertiary`.

## Typography

**Inter** carries the whole interface. Fallback stack: `Inter, sans-serif`.

- **headline-display:** Inter 48px at weight 800, line height 1.25 (36px on mobile). Page title (h1).
- **headline-lg:** Inter 20px at weight 600, line height 1.4. Section headings (h2).
- **body-md:** Inter 16px at weight 400, line height 1.4. Body text.
- **body-lg:** Inter 18px at weight 400, line height 1.25. Lead paragraphs.
- **body-sm:** Inter 14px at weight 400, line height 1.43. Secondary and small text.
- **caption:** Inter 12px at weight 400, line height 1.7. Captions and fine print.
- **label-lg:** Inter 16px at weight 500, line height 1.4. Large buttons and tabs.
- **label-md:** Inter 14px at weight 500, line height 2. Buttons, navigation and labels.
- **label-sm:** Inter 12px at weight 500, line height 1.8. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (75% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 20px, xl 48px.
- **Sections:** 55px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1200px.
- **Breakpoints:** 480px, 639px, 640px, 767px, 768px, 960px, 992px, 1200px, 1280px, 1440px, 1680px, 1920px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#ECF5FF → #F2F2F2) and #DCDFE6 borders.

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **sm (6px):** 28 elements.
- **xs (4px):** 4 elements.
- **md (8px):** 4 elements.
- **lg (10px):** 4 elements.
- **xl (20px):** 4 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“Search Ctrl K”):** #FFFFFFCC fill, #909399 text, 16px/400, 8px radius, padding 0px 8px, border 1px solid #DCDFE6.
- **button-ghost (“Become a Sponsor!”):** #FFFFFF fill, #606266 text, 14px/500, 20px radius, padding 8px 15px, border 1px solid #DCDFE6.
- **button-ghost-hover:** background #ECF5FF, text #409EFF on hover.
- **card:** #FFFFFF fill, #303133 text, 16px/400, 5px radius, padding 0px, border 1px solid #DCDFE6.
- **link:** transparent fill, #409EFF text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #ECF5FF, #F2F2F2.
- Do keep text in 3 levels: #303133, #606266, #99A9BF.
- Do reserve #409EFF for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 20px).
- Do use 6px corners on most elements; larger surfaces also use 4px, 8px and 10px.
- Don't use #99A9BF for body text; it reaches 2.39:1 on #FFFFFF. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Inter.
- Don't use #409EFF for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.3s, 0.2s, 0.1s.

- **Easing:** `ease`, `ease-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/element-plus.org/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
