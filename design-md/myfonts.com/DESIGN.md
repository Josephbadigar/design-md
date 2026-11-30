---
version: alpha
name: MyFonts
description: "Light interface measured from myfonts.com: HelveticaNowMTText type with HelveticaNowMTDisplayMedium, vivid blue accents, tonal surfaces and 4px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#313945"
  on-background: "#313945"
  on-surface-strong: "#1E242C"
  on-surface-variant: "#4A4A4A"
  on-surface-muted: "#576579"
  surface-container-low: "#F4F4F4"
  surface-container: "#E7EAEE"
  surface-container-high: "#D6D6D6"
  outline: "#DFDEDE"
  outline-variant: "#E7EAEE"
  primary: "#1B73E8"
  on-primary: "#FFFFFF"
  inverse-surface: "#0E1013"
  secondary: "#1459B3"
  link: "#1A73E8"
typography:
  display-hero:
    fontFamily: HelveticaNowMTText
    fontSize: 40px
    fontWeight: 400
  headline-display:
    fontFamily: HelveticaNowMTDisplayMedium
    fontSize: 33px
    fontWeight: 500
    lineHeight: 1.21
  headline-lg:
    fontFamily: HelveticaNowMTText
    fontSize: 23px
    fontWeight: 400
    lineHeight: 1.39
  body-md:
    fontFamily: HelveticaNowMTText
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.02em
  body-sm:
    fontFamily: HelveticaNowMTText
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.23
  label-md:
    fontFamily: HelveticaNowMTText
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
  label-sm:
    fontFamily: HelveticaNowMTTextMedium
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.23
  headline-display-mobile:
    fontFamily: HelveticaNowMTDisplayMedium
    fontSize: 19px
    fontWeight: 500
    lineHeight: 1.26
rounded:
  sm: 4px
  md: 8px
  lg: 30px
spacing:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 20px
  xl: 48px
  gutter: 10px
  section: 60px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: 0px
    padding: 5px 6px 6px 6px
    height: 40px
  button-secondary:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: 0px
    padding: 16px 48px
    height: 49px
  button-tertiary:
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px
    height: 36px
  button-ghost:
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px
  input-field:
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 16px 0px 17px 48px
  link:
    textColor: "{colors.link}"
---

# MyFonts Design System

## Overview

MyFonts describes itself as: “Welcome to MyFonts, the #1 place to download great @font-face webfonts and desktop fonts: classics (Baskerville, Futura, Garamond) alongside hot new fonts (TT Fellows, Hernandez Bros,Phonk Sans).” The interface is light, built on **White (#FFFFFF)** with **Dark Blue (#313945)** text, and **Vivid Blue (#1B73E8)** as the main accent.

Type is set in **HelveticaNowMTText** and **HelveticaNowMTDisplayMedium**. Headlines run large; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 4px.

Measured from [myfonts.com](https://www.myfonts.com/) on November 29, 2026 at 1440×900 and 390×844 from 310 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 15 roles, plus gradient stops #1A73E8, #D52377.

- **White (#FFFFFF):** Page background, seen 7 times. Token `background`.
- **Dark Blue (#313945):** Primary text and headings, seen 74 times. Token `on-surface`, CSS `--c-spirits-800`.
- **Cool Graphite (#1E242C):** Headings and emphasis, seen 2 times. Token `on-surface-strong`.
- **Graphite (#4A4A4A):** Secondary text, seen 3 times. Token `on-surface-variant`.
- **Blue (#576579):** Muted text and metadata, seen 15 times. Token `on-surface-muted`.
- **Snow (#F4F4F4):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **Cool Mist (#E7EAEE):** Cards and panels, seen 20 times. Token `surface-container`, CSS `--c-spirits-200`.
- **Silver (#D6D6D6):** Hover and pressed fills, seen 1 time. Token `surface-container-high`.
- **Silver (#DFDEDE):** Borders and dividers, seen 3 times. Token `outline`.
- **Cool Mist (#E7EAEE):** Secondary dividers, seen 1 time. Token `outline-variant`, CSS `--c-spirits-200`.
- **Vivid Blue (#1B73E8):** Primary buttons and calls to action, seen 42 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Charcoal (#0E1013):** High-contrast fills, seen 1 time. Token `inverse-surface`.
- **Blue (#1459B3):** Accent in text, fills and borders, seen 2 times. Token `secondary`.
- **Vivid Blue (#1A73E8):** Inline links, seen 30 times. Token `link`.

## Typography

**HelveticaNowMTText**, **HelveticaNowMTDisplayMedium** and **HelveticaNowMTTextMedium** share the interface. Fallback stack: `HelveticaNowMTText, HelveticaNowMTText Fallback, Lucida Sans, Lucida Grande`. Other loaded fonts: HelveticaNowMTTextBold, HelveticaNowMTMicro, HelveticaNowMTMicroMedium, HelveticaNowMTTextRegular.

- **display-hero:** HelveticaNowMTText 40px at weight 400. Oversized hero statements.
- **headline-display:** HelveticaNowMTDisplayMedium 33px at weight 500, line height 1.21 (19px on mobile). Page title (h1).
- **headline-lg:** HelveticaNowMTText 23px at weight 400, line height 1.39. Section headings (h2).
- **body-md:** HelveticaNowMTText 16px at weight 400, line height 1.5, tracking -0.02em. Body text.
- **body-sm:** HelveticaNowMTText 13px at weight 400, line height 1.23. Secondary and small text.
- **label-md:** HelveticaNowMTText 16px at weight 500, line height 1.3. Buttons, navigation and labels.
- **label-sm:** HelveticaNowMTTextMedium 13px at weight 500, line height 1.23. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 60% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 10px, lg 20px, xl 48px.
- **Sections:** 60px vertical padding between major sections.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Breakpoints:** 600px, 767px, 768px, 867px, 878px, 1024px, 1050px, 1130px, 1280px, 1368px, 1440px, 1441px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps (#F4F4F4 → #E7EAEE → #D6D6D6) and hairline rings:

- `rgb(49, 57, 69) 0px 0px 0px 0px`

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **sm (4px):** 134 elements.
- **md (8px):** 8 elements.
- **lg (30px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Submit”):** #1B73E8 fill, #FFFFFF text, 20px/400, padding 5px 6px 6px 6px.
- **button-secondary (“Enterprise solutions”):** #0E1013 fill, #FFFFFF text, 13px/400, padding 16px 48px.
- **button-tertiary (“AI Search”):** transparent fill, #1E242C text, 16px/400, 8px radius, padding 10px.
- **button-ghost (“AI Search”):** transparent fill, #576579 text, 16px/400, 8px radius, padding 10px.
- **input-field (“Search 400K+ fonts & foundries”):** transparent fill, #1E242C text, 16px/400, padding 16px 0px 17px 48px.
- **link:** transparent fill, #1A73E8 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F4F4F4, #E7EAEE, #D6D6D6.
- Do keep text in 4 levels: #313945, #1E242C, #4A4A4A, #576579.
- Do reserve #1B73E8 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 10px, 20px).
- Do use 4px corners on most elements; larger surfaces also use 8px and 30px.
- Don't add drop shadows for depth; use hairline rings and tonal surfaces.
- Don't introduce new font families beyond HelveticaNowMTText, HelveticaNowMTDisplayMedium and HelveticaNowMTTextMedium.
- Don't use #1B73E8 for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.4s, 0.2s, 0.25s.

- **Easing:** `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/myfonts.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
