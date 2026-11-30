---
version: alpha
name: Foundation
description: "Light interface measured from get.foundation: Proxima Nova type with Proxima Nova Condensed, vivid blue accents, flat surfaces and 3px corners."
colors:
  background: "#FEFEFE"
  surface: "#FEFEFE"
  on-surface: "#0A0A0A"
  on-background: "#0A0A0A"
  on-surface-strong: "#000000"
  on-surface-variant: "#333333"
  on-surface-muted: "#727272"
  primary: "#1583CC"
  on-primary: "#FFFFFF"
  inverse-surface: "#2C3840"
  secondary: "#1779BA"
typography:
  headline-display:
    fontFamily: Proxima Nova
    fontSize: 46px
    fontWeight: 200
    lineHeight: 1
  headline-lg:
    fontFamily: Proxima Nova
    fontSize: 40px
    fontWeight: 200
    lineHeight: 1.4
  headline-md:
    fontFamily: Proxima Nova
    fontSize: 28px
    fontWeight: 200
    lineHeight: 1.4
  headline-sm:
    fontFamily: Proxima Nova
    fontSize: 25px
    fontWeight: 400
    lineHeight: 1.4
  title-lg:
    fontFamily: Proxima Nova
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Proxima Nova
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  body-lg:
    fontFamily: Proxima Nova
    fontSize: 18px
    fontWeight: 600
    lineHeight: 2.11
  body-sm:
    fontFamily: Proxima Nova
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
  caption:
    fontFamily: Proxima Nova
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.156em
  label-md:
    fontFamily: Proxima Nova Condensed
    fontSize: 14.5px
    fontWeight: 700
    lineHeight: 1.8
  label-sm:
    fontFamily: Proxima Nova
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.6
  headline-display-mobile:
    fontFamily: Proxima Nova
    fontSize: 30px
    fontWeight: 200
    lineHeight: 1
  headline-lg-mobile:
    fontFamily: Proxima Nova
    fontSize: 20px
    fontWeight: 200
    lineHeight: 1.4
rounded:
  md: 3px
spacing:
  xs: 3.2px
  sm: 6.4px
  md: 15px
  lg: 20px
  xl: 48px
  section: 180px
  margin: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.md}"
    padding: 17px 20px
    height: 54px
  button-primary-hover:
    backgroundColor: "#126FAD"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "#F5F5F5"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px 16px
    height: 45px
  button-secondary-hover:
    backgroundColor: "#115B8D"
  link:
    textColor: "{colors.on-primary}"
---

# Foundation Design System

## Overview

The interface is light, built on **White (#FEFEFE)** with **Near Black (#0A0A0A)** text, and **Vivid Blue (#1583CC)** as the main accent.

Type is set in **Proxima Nova** and **Proxima Nova Condensed**. Headlines run large; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 3px.

Measured from [get.foundation](https://get.foundation/) on November 29, 2026 at 1440×900 and 390×844 from 173 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles.

- **White (#FEFEFE):** Page background, seen 1 time. Token `background`.
- **Near Black (#0A0A0A):** Primary text and headings, seen 15 times. Token `on-surface`.
- **Near Black (#000000):** Headings and emphasis, seen 4 times. Token `on-surface-strong`.
- **Graphite (#333333):** Secondary text, seen 5 times. Token `on-surface-variant`.
- **Slate (#727272):** Muted text and metadata, seen 6 times. Token `on-surface-muted`.
- **Vivid Blue (#1583CC):** Primary buttons and calls to action, seen 1 time. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Deep Blue (#2C3840):** High-contrast fills, seen 7 times. Token `inverse-surface`.
- **Blue (#1779BA):** Secondary buttons, seen 4 times. Token `secondary`.

## Typography

**Proxima Nova** and **Proxima Nova Condensed** share the interface. Fallback stack: `Proxima Nova, proxima-nova, Helvetica Neue, Helvetica`. Other loaded fonts: zurb-logo, FontAwesome.

- **headline-display:** Proxima Nova 46px at weight 200, line height 1 (30px on mobile). Page title (h1).
- **headline-lg:** Proxima Nova 40px at weight 200, line height 1.4 (20px on mobile). Section headings (h2).
- **headline-md:** Proxima Nova 28px at weight 200, line height 1.4. Sub-section headings.
- **headline-sm:** Proxima Nova 25px at weight 400, line height 1.4. Card and feature titles.
- **title-lg:** Proxima Nova 20px at weight 400, line height 1.6. Small titles.
- **body-md:** Proxima Nova 16px at weight 400, line height 1.6. Body text.
- **body-lg:** Proxima Nova 18px at weight 600, line height 2.11. Lead paragraphs.
- **body-sm:** Proxima Nova 15px at weight 400, line height 1.6. Secondary and small text.
- **caption:** Proxima Nova 13px at weight 400, line height 1.4, tracking 0.156em. Captions and fine print.
- **label-md:** Proxima Nova Condensed 14.5px at weight 700, line height 1.8, uppercase. Buttons, navigation and labels.
- **label-sm:** Proxima Nova 13px at weight 700, line height 1.6. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 35% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 3.2px, sm 6.4px, md 15px, lg 20px, xl 48px.
- **Sections:** 180px vertical padding between major sections.
- **Page margin:** 32px on each side of full-width sections.
- **Breakpoints:** 675px, 676px, 680px, 767px, 768px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps and hairline rings:

- `rgba(0, 0, 0, 0.2) 0px -2px 0px 0px inset`

## Shapes

Most elements use 3px corners. Measured radii, most used first:

- **md (3px):** 16 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Download Foundation 6”):** #1583CC fill, #FFFFFF text, 20px/700, 3px radius, padding 17px 20px, shadow `rgba(0, 0, 0, 0.2) 0px -2px 0px 0px inset`.
- **button-primary-hover:** background #126FAD, text #FFFFFF on hover.
- **button-secondary (“Getting Started”):** #1779BA fill, #F5F5F5 text, 14.4px/700, padding 0px 16px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px`.
- **button-secondary-hover:** background #115B8D, text #F5F5F5 on hover.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #FEFEFE for the page.
- Do keep text in 4 levels: #0A0A0A, #000000, #333333, #727272.
- Do reserve #1583CC for primary actions and key highlights.
- Do reuse the measured spacing steps (6.4px, 15px, 20px).
- Do use 3px corners on most elements.
- Don't add drop shadows for depth; use hairline rings and borders and contrast.
- Don't introduce new font families beyond Proxima Nova and Proxima Nova Condensed.
- Don't use #1583CC for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.25s, 0.3s.

- **Easing:** `ease-out`, `ease`, `ease-in-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/get.foundation/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
