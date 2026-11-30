---
version: alpha
name: Zeplin
description: "Light interface measured from zeplin.io: SF Pro Display type with Biro Script Plus, vivid blue accents, tonal surfaces and 2px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#71717A"
  on-background: "#71717A"
  on-surface-strong: "#000000"
  on-surface-variant: "#3F3F46"
  surface-container-low: "#FBFBFB"
  surface-container: "#F7F7F7"
  surface-container-high: "#EDECED"
  overlay: "#97919726"
  outline: "#97919726"
  outline-variant: "#3989F933"
  primary: "#3989F9"
  on-primary: "#FFFFFF"
  secondary: "#2865EB"
  tertiary: "#0DCFDA"
typography:
  headline-display:
    fontFamily: SF Pro Display
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Biro Script Plus
    fontSize: 30px
    fontWeight: 400
    lineHeight: 0.8
    letterSpacing: 0.018em
  headline-md:
    fontFamily: SF Pro Display
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.17
    letterSpacing: 0.029em
  headline-sm:
    fontFamily: SF Pro Display
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.17
    letterSpacing: 0.03em
  body-md:
    fontFamily: SF Pro Display
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0.039em
  body-lg:
    fontFamily: SF Pro Display
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.33
    letterSpacing: 0.03em
  body-sm:
    fontFamily: SF Pro Display
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.17
    letterSpacing: 0.045em
  caption:
    fontFamily: Arial
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0.054em
  label-md:
    fontFamily: SF Pro Display
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0.039em
  headline-display-mobile:
    fontFamily: SF Pro Display
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.17
    letterSpacing: 0.02em
  headline-lg-mobile:
    fontFamily: Biro Script Plus
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.21
    letterSpacing: 0.019em
  headline-sm-mobile:
    fontFamily: SF Pro Display
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0.029em
rounded:
  sm: 2px
  md: 8px
  full: 9999px
spacing:
  xs: 2px
  sm: 8px
  md: 16px
  lg: 23px
  xl: 48px
  gutter: 16px
  section: 48px
  margin: 48px
  container: 1264px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 2px 6px
    height: 24px
  button-primary-hover:
    backgroundColor: "#448FE1"
  button-outline:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
    height: 40px
  button-outline-hover:
    backgroundColor: "#E6E7E7"
  button-ghost:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 2px 6px
  link:
    textColor: "{colors.on-surface}"
---

# Zeplin Design System

## Overview

Zeplin describes itself as: “Document designs, map user flows, track version changes — deliver with confidence without changing how you design.” The interface is light, built on **White (#FFFFFF)** with **Cool Slate (#71717A)** text, and **Vivid Blue (#3989F9)** as the main accent.

Type is set in **SF Pro Display** and **Biro Script Plus**. Headlines run large; body text is 14px. The surface language is flat. Corners are mostly 2px.

Measured from [zeplin.io](https://zeplin.io/) on November 29, 2026 at 1440×900 and 390×844 from 339 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles.

- **White (#FFFFFF):** Page background, seen 1 time. Token `background`, CSS `--tw-ring-offset-color`.
- **Cool Slate (#71717A):** Primary text and headings, seen 48 times. Token `on-surface`.
- **Near Black (#000000):** Headings and emphasis, seen 7 times. Token `on-surface-strong`.
- **Cool Graphite (#3F3F46):** Secondary text, seen 47 times. Token `on-surface-variant`.
- **Snow (#FBFBFB):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **Snow (#F7F7F7):** Cards and panels, seen 2 times. Token `surface-container`.
- **Mist (#EDECED):** Hover and pressed fills, seen 3 times. Token `surface-container-high`.
- **Gray 15% (#97919726):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Gray 15% (#97919726):** Borders and dividers, seen 3 times. Token `outline`.
- **Vivid Blue 20% (#3989F933):** Secondary dividers, seen 2 times. Token `outline-variant`.
- **Vivid Blue (#3989F9):** Primary buttons and calls to action, seen 5 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Blue (#2865EB):** Accent in text, fills and borders, seen 23 times. Token `secondary`.
- **Vivid Cyan (#0DCFDA):** Accent on large areas. Token `tertiary`.

## Typography

**SF Pro Display**, **Biro Script Plus** and **Arial** share the interface. Fallback stack: `SF Pro Display, sans-serif`. Other loaded fonts: VideoJS.

- **headline-display:** SF Pro Display 40px at weight 500, line height 1.1, tracking 0.02em (24px on mobile). Page title (h1).
- **headline-lg:** Biro Script Plus 30px at weight 400, line height 0.8, tracking 0.018em (24px on mobile). Section headings (h2).
- **headline-md:** SF Pro Display 24px at weight 400, line height 1.17, tracking 0.029em. Sub-section headings.
- **headline-sm:** SF Pro Display 18px at weight 400, line height 1.17, tracking 0.03em (16px on mobile). Card and feature titles.
- **body-md:** SF Pro Display 14px at weight 400, line height 1.43, tracking 0.039em. Body text.
- **body-lg:** SF Pro Display 18px at weight 500, line height 1.33, tracking 0.03em. Lead paragraphs.
- **body-sm:** SF Pro Display 12px at weight 400, line height 1.17, tracking 0.045em. Secondary and small text.
- **caption:** Arial 10px at weight 400, line height 1, tracking 0.054em. Captions and fine print.
- **label-md:** SF Pro Display 14px at weight 500, line height 1.43, tracking 0.039em. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 53% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 8px, md 16px, lg 23px, xl 48px.
- **Sections:** 48px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1264px.
- **Page margin:** 48px on each side of full-width sections.
- **Breakpoints:** 361px, 376px, 421px, 465px, 480px, 501px, 514px, 515px, 520px, 601px, 640px, 667px, 767px, 768px, 769px, 1023px, 1024px, 1095px, 1096px, 1280px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FBFBFB → #F7F7F7 → #EDECED) and #97919726 borders.

## Shapes

Most elements use 2px corners. Measured radii, most used first:

- **sm (2px):** 128 elements.
- **full (9999px):** 24 elements.
- **md (8px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started”):** #3989F9 fill, #FFFFFF text, 14px/400, 2px radius, padding 2px 6px.
- **button-primary-hover:** background #448FE1, text #FFFFFF on hover.
- **button-outline (“Watch demo”):** #EDECED fill, #3F3F46 text, 18px/500, 2px radius, padding 8px 16px.
- **button-outline-hover:** background #E6E7E7, text #3F3F46 on hover.
- **button-ghost (“Products”):** transparent fill, #3F3F46 text, 14px/400, 2px radius, padding 2px 6px.
- **link:** transparent fill, #71717A text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #FBFBFB, #F7F7F7, #EDECED.
- Do keep text in 3 levels: #71717A, #000000, #3F3F46.
- Do reserve #3989F9 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 23px).
- Do use 2px corners on most elements; larger surfaces also use 8px.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond SF Pro Display, Biro Script Plus and Arial.
- Don't use #3989F9 for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.3s, 0.4s. Longer ambient animations run 1s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `ease`, `ease-in-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/zeplin.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
