---
version: alpha
name: Slate Auto
description: "Dark interface measured from slate.auto: slateGeneralFont type, vivid orange accents, tonal surfaces and 8px corners."
colors:
  background: "#050505"
  surface: "#050505"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#F9F9F9"
  on-surface-muted: "#DED9D7"
  on-surface-subtle: "#CFCFCF"
  surface-container-low: "#000000"
  surface-container: "#262626"
  primary: "#FF4F00"
  on-primary: "#262626"
  inverse-surface: "#6A6A6A"
typography:
  headline-display:
    fontFamily: slateGeneralFont
    fontSize: 80px
    fontWeight: 900
    lineHeight: 1
  headline-lg:
    fontFamily: slateGeneralFont
    fontSize: 48px
    fontWeight: 900
    lineHeight: 1
  headline-md:
    fontFamily: slateGeneralFont
    fontSize: 32px
    fontWeight: 900
    lineHeight: 1.13
  body-md:
    fontFamily: slateGeneralFont
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.44
  body-sm:
    fontFamily: slateGeneralFont
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.57
  label-md:
    fontFamily: slateGeneralFont
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-sm:
    fontFamily: slateGeneralFont
    fontSize: 14px
    fontWeight: 900
    lineHeight: 1.14
    letterSpacing: 0.071em
  headline-display-mobile:
    fontFamily: slateGeneralFont
    fontSize: 40px
    fontWeight: 900
    lineHeight: 1
  headline-lg-mobile:
    fontFamily: slateGeneralFont
    fontSize: 32px
    fontWeight: 900
    lineHeight: 1
  headline-md-mobile:
    fontFamily: slateGeneralFont
    fontSize: 24px
    fontWeight: 900
    lineHeight: 1.17
rounded:
  sm: 1px
  md: 4px
  lg: 8px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 40px
  gutter: 8px
  section: 96px
  container: 1920px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.lg}"
    padding: 12px 16px
    height: 34px
  button-outline:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.lg}"
    padding: 12px 16px
    height: 34px
  button-ghost:
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  input-field:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 0px 0px 0px 16px
  link:
    textColor: "{colors.on-surface-variant}"
---

# Slate Auto Design System

## Overview

Slate Auto describes itself as: “Slate is a $24,950 electric pickup with 205 miles of range that converts to an SUV. Wrap it, accessorize it, build it your way. Order now.” The interface is dark, built on **Near Black (#050505)** with **White (#FFFFFF)** text, and **Vivid Orange (#FF4F00)** as the main accent.

Type is set in **slateGeneralFont**. Headlines run large; body text is 18px. The surface language is flat. Corners are mostly 8px.

Measured from [slate.auto/en](https://www.slate.auto/en) (the site sent our reader to its /en version; slate.auto was asked for) on November 29, 2026 at 1440×900 and 390×844 from 377 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles.

- **Near Black (#050505):** Page background. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 72 times. Token `on-surface`, CSS `--tw-ring-offset-color`.
- **Snow (#F9F9F9):** Secondary text, seen 25 times. Token `on-surface-variant`.
- **Warm Silver (#DED9D7):** Muted text and metadata, seen 14 times. Token `on-surface-muted`.
- **Silver (#CFCFCF):** Subtle text and placeholders, seen 4 times. Token `on-surface-subtle`.
- **Near Black (#000000):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Graphite (#262626):** Cards and panels, seen 9 times. Token `surface-container`.
- **Vivid Orange (#FF4F00):** Primary buttons and calls to action, seen 5 times. Token `primary`.
- **Graphite (#262626):** Text and icons on primary. Token `on-primary`.
- **Slate (#6A6A6A):** High-contrast fills, seen 14 times. Token `inverse-surface`.

## Typography

**slateGeneralFont** carries the whole interface. Fallback stack: `__slateGeneralFont_636fef, __slateGeneralFont_Fallback_636fef`. Other loaded fonts: __slateGeneralFont_636fef.

- **headline-display:** slateGeneralFont 80px at weight 900, line height 1, uppercase (40px on mobile). Page title (h1).
- **headline-lg:** slateGeneralFont 48px at weight 900, line height 1, uppercase (32px on mobile). Section headings (h2).
- **headline-md:** slateGeneralFont 32px at weight 900, line height 1.13, uppercase (24px on mobile). Sub-section headings.
- **body-md:** slateGeneralFont 18px at weight 400, line height 1.44. Body text.
- **body-sm:** slateGeneralFont 14px at weight 400, line height 1.57. Secondary and small text.
- **label-md:** slateGeneralFont 16px at weight 400, line height 1.5. Buttons, navigation and labels.
- **label-sm:** slateGeneralFont 14px at weight 900, line height 1.14, tracking 0.071em. Small labels and badges.

## Layout

Spacing follows a 4px grid: 94% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 32px, xl 40px.
- **Sections:** 96px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1920px.
- **Breakpoints:** 599px, 640px, 800px, 980px, 1024px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#000000 → #262626).

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **lg (8px):** 144 elements.
- **sm (1px):** 60 elements.
- **md (4px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Preorder”):** #FF4F00 fill, #262626 text, 14px/900, 8px radius, padding 12px 16px.
- **button-outline (“Sign in”):** transparent fill, #F9F9F9 text, 14px/900, 8px radius, padding 12px 16px, border 1px solid #F9F9F9.
- **button-ghost (“×”):** transparent fill, #262626 text, 16px/400, padding 0px.
- **input-field (“Email”):** #FFFFFF fill, #050505 text, 18px/400, padding 0px 0px 0px 16px, border 1px solid #535353.
- **link:** transparent fill, #F9F9F9 text, padding 0px.

## Do's and Don'ts

- Do use #050505 for the page and lift surfaces in small steps: #000000, #262626.
- Do keep text in 4 levels: #FFFFFF, #F9F9F9, #DED9D7, #CFCFCF.
- Do reserve #FF4F00 for primary actions and key highlights.
- Do keep spacing on the 4px grid.
- Do use 8px corners on most elements; larger surfaces also use 1px and 4px.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond slateGeneralFont.
- Don't use #FF4F00 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.15s, 0.3s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/slate.auto/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
