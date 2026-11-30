---
version: alpha
name: Daylight
description: "Light interface measured from daylightcomputer.com: abcArizonaFlareFont type with abcRoomFont, vivid orange accents, tonal surfaces and 14.5px corners."
colors:
  background: "#FAF5F2"
  surface: "#FAF5F2"
  on-surface: "#17190F"
  on-background: "#17190F"
  surface-container-low: "#FFFFFF"
  overlay: "#18190F33"
  overlay-strong: "#FAF4F2CC"
  outline: "#0000001A"
  primary: "#FF9D00"
  on-primary: "#18190F"
typography:
  headline-display:
    fontFamily: abcArizonaFlareFont
    fontSize: 60px
    fontWeight: 300
    lineHeight: 0.97
    letterSpacing: -0.07em
  headline-lg:
    fontFamily: abcArizonaFlareFont
    fontSize: 29.5px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: -0.07em
  headline-md:
    fontFamily: abcArizonaFlareFont
    fontSize: 27.5px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: -0.07em
  body-md:
    fontFamily: abcRoomFont
    fontSize: 21px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.05em
  body-sm:
    fontFamily: abcRoomFont
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.05em
  caption:
    fontFamily: abcRoomFont
    fontSize: 15.5px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.067em
  label-lg:
    fontFamily: abcRoomFont
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: abcRoomFont
    fontSize: 14.5px
    fontWeight: 500
    lineHeight: 1.66
  label-sm:
    fontFamily: abcRoomFont
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: -0.05em
  headline-display-mobile:
    fontFamily: abcArizonaFlareFont
    fontSize: 40px
    fontWeight: 300
    lineHeight: 0.97
    letterSpacing: -0.07em
rounded:
  xs: 3.6px
  sm: 8px
  md: 10px
  lg: 14px
  xl: 14.5px
  full: 9999px
spacing:
  xs: 4px
  sm: 5.85px
  md: 12px
  lg: 18px
  xl: 60px
  gutter: 60px
  section: 168px
  margin: 12px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 0px
    height: 47px
  button-outline:
    backgroundColor: "{colors.overlay-strong}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.md}"
    padding: 0px
    height: 44px
  button-ghost:
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: 0px
    padding: 0px 32px 0px 0px
  input-field:
    textColor: "{colors.surface-container-low}"
    typography: "{typography.label-lg}"
    rounded: 0px
    padding: 0px 0px 0px 24px
  link:
    textColor: "{colors.surface-container-low}"
---

# Daylight Design System

## Overview

Daylight describes itself as: “Daylight Computer (DC1) is a new kind of calm computer, designed for deep work and health.” The interface is light, built on **Warm Snow (#FAF5F2)** with **Charcoal (#17190F)** text, and **Vivid Orange (#FF9D00)** as the main accent.

Type is set in **abcArizonaFlareFont** and **abcRoomFont**. Headlines run large with tight negative tracking; body text is 21px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 14.5px.

Measured from [daylightcomputer.com](https://daylightcomputer.com/) on November 29, 2026 at 1440×900 and 390×844 from 249 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 8 roles.

- **Warm Snow (#FAF5F2):** Page background, seen 2 times. Token `background`, CSS `--color-cream`.
- **Charcoal (#17190F):** Primary text and headings, seen 24 times. Token `on-surface`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 7 times. Token `surface-container-low`, CSS `--tw-ring-offset-color`.
- **Warm Charcoal 20% (#18190F33):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Warm Snow 80% (#FAF4F2CC):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Near Black 10% (#0000001A):** Borders and dividers, seen 2 times. Token `outline`.
- **Vivid Orange (#FF9D00):** Primary buttons and calls to action, seen 13 times. Token `primary`, CSS `--color-amber`.
- **Warm Charcoal (#18190F):** Text and icons on primary. Token `on-primary`.

## Typography

**abcArizonaFlareFont** and **abcRoomFont** share the interface. Fallback stack: `__abcArizonaFlareFont_498f8e, __abcArizonaFlareFont_Fallback_498f8e, ui-serif, Georgia`. Other loaded fonts: __abcRoomFont_38b1ae, __abcRoomExtendedFont_412c3c, __abcArizonaFlareFont_498f8e.

- **headline-display:** abcArizonaFlareFont 60px at weight 300, line height 0.97, tracking -0.07em (40px on mobile). Page title (h1).
- **headline-lg:** abcArizonaFlareFont 29.5px at weight 500, line height 1.25, tracking -0.07em. Section headings (h2).
- **headline-md:** abcArizonaFlareFont 27.5px at weight 500, line height 1.25, tracking -0.07em. Sub-section headings.
- **body-md:** abcRoomFont 21px at weight 400, line height 1.1, tracking -0.05em. Body text.
- **body-sm:** abcRoomFont 18px at weight 400, line height 1.1, tracking -0.05em. Secondary and small text.
- **caption:** abcRoomFont 15.5px at weight 400, line height 1.1, tracking -0.067em. Captions and fine print.
- **label-lg:** abcRoomFont 16px at weight 400, line height 1.5. Large buttons and tabs.
- **label-md:** abcRoomFont 14.5px at weight 500, line height 1.66. Buttons, navigation and labels.
- **label-sm:** abcRoomFont 14px at weight 500, line height 1.25, tracking -0.05em. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 57% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 5.85px, md 12px, lg 18px, xl 60px.
- **Sections:** 168px vertical padding between major sections.
- **Gaps:** 60px is the most common gap in flex and grid layouts.
- **Page margin:** 12px on each side of full-width sections.
- **Breakpoints:** 640px, 768px, 1024px, 1280px, 1440px, 1536px, 1920px, 2000px, 2048px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps (#FFFFFF) and hairline rings:

- `rgba(249, 157, 4, 0.565) 0px 0px 0px 0px`

## Shapes

Most elements use 14.5px corners. Measured radii, most used first:

- **xl (14.5px):** 8 elements.
- **xs (3.6px):** 4 elements.
- **sm (8px):** 4 elements.
- **md (10px):** 4 elements.
- **lg (14px):** 4 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“ORDER NOW”):** #FF9D00 fill, #18190F text, 14px/500, 8px radius, padding 0px, shadow `rgba(249, 157, 4, 0.565) 0px 0px 0px 0px`.
- **button-outline (“Home”):** #FAF4F2CC fill, #17190F text, 16px/400, 10px radius, padding 0px.
- **button-ghost (“Newsletter GET UPDATES · NO SPAM”):** transparent fill, #18190F text, 16px/400, padding 0px 32px 0px 0px.
- **input-field (“E-MAIL”):** transparent fill, #FFFFFF text, 16px/400, padding 0px 0px 0px 24px.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #FAF5F2 for the page and lift surfaces in small steps: #FFFFFF.
- Do reserve #FF9D00 for primary actions and key highlights.
- Do set headlines in abcArizonaFlareFont with tight tracking (-0.07em).
- Do reuse the measured spacing steps (5.85px, 12px, 18px).
- Do use 14.5px corners on most elements; larger surfaces also use 3.6px, 8px and 10px.
- Don't add drop shadows for depth; use hairline rings and tonal surfaces.
- Don't introduce new font families beyond abcArizonaFlareFont and abcRoomFont.
- Don't use #FF9D00 for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.3s, 0.15s, 0.2s, 0.4s.

- **Easing:** `ease-out`, `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/daylightcomputer.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
