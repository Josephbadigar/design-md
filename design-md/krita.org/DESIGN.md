---
version: alpha
name: Krita
description: "Light interface measured from krita.org: Quicksand type with Inter, blue accents, tonal surfaces and 2.88px corners."
colors:
  background: "#FCFCFC"
  surface: "#FCFCFC"
  on-surface: "#403F58"
  on-background: "#403F58"
  surface-container-low: "#FFFFFF"
  outline: "#C8F1FF"
  primary: "#347296"
  on-primary: "#FFFFFF"
  inverse-surface: "#324148"
  secondary: "#369DC5"
  tertiary: "#54A3D8"
typography:
  headline-display:
    fontFamily: Quicksand
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.2
  headline-lg:
    fontFamily: Quicksand
    fontSize: 25px
    fontWeight: 400
    lineHeight: 1.2
  body-md:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 300
    lineHeight: 1.25
  body-lg:
    fontFamily: Quicksand
    fontSize: 21.5px
    fontWeight: 300
    lineHeight: 1.2
  label-md:
    fontFamily: Inter
    fontSize: 14.5px
    fontWeight: 600
    lineHeight: 1.88
    letterSpacing: 0.02em
rounded:
  sm: 2.88px
  md: 6.75px
spacing:
  xs: 2.5px
  sm: 5px
  md: 9px
  lg: 18px
  xl: 54px
  margin: 18px
components:
  button-primary:
    textColor: "{colors.on-primary}"
    rounded: 3.2px
    padding: 18px 27px
    height: 63px
  button-secondary:
    textColor: "{colors.on-primary}"
    rounded: 3.2px
    padding: 9px 18px
    height: 45px
  button-outline:
    textColor: "{colors.secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 9px 27px
    height: 49px
  button-ghost:
    textColor: "{colors.on-primary}"
    rounded: 3.2px
    padding: 9px 18px
  card:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.primary}"
---

# Krita Design System

## Overview

Krita describes itself as: “Krita is a professional FREE and open source painting program. It is made by artists that want to see affordable art tools for everyone.” The interface is light, built on **Snow (#FCFCFC)** with **Dark Indigo (#403F58)** text, and **Blue (#347296)** as the main accent.

Type is set in **Quicksand** and **Inter**. Headlines run large; body text is 18px. Depth comes from soft drop shadows. Corners are mostly 2.88px.

Measured from [krita.org/en](https://krita.org/en/) (the site sent our reader to its /en version; krita.org was asked for) on November 29, 2026 at 1440×900 and 390×844 from 188 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles, plus gradient stops #E3FAF7, #FE4B9C, #FD7BB0, #39A3F2.

- **Snow (#FCFCFC):** Page background, seen 1 time. Token `background`.
- **Dark Indigo (#403F58):** Primary text and headings, seen 46 times. Token `on-surface`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 6 times. Token `surface-container-low`, CSS `--bs-white`.
- **Pale Cyan (#C8F1FF):** Borders and dividers, seen 3 times. Token `outline`.
- **Blue (#347296):** Links and interactive text, seen 5 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Dark Cyan (#324148):** High-contrast fills, seen 1 time. Token `inverse-surface`.
- **Cyan (#369DC5):** Accent in text, fills and borders, seen 42 times. Token `secondary`.
- **Blue (#54A3D8):** Accent (CSS variable). Token `tertiary`.

## Typography

**Quicksand** and **Inter** share the interface. Fallback stack: `Quicksand, Inter, -apple-system, BlinkMacSystemFont`. Other loaded fonts: InterVariable.

- **headline-display:** Quicksand 36px at weight 400, line height 1.2. Page title (h1).
- **headline-lg:** Quicksand 25px at weight 400, line height 1.2. Section headings (h2).
- **body-md:** Inter 18px at weight 300, line height 1.25. Body text.
- **body-lg:** Quicksand 21.5px at weight 300, line height 1.2. Lead paragraphs.
- **label-md:** Inter 14.5px at weight 600, line height 1.88, tracking 0.02em, uppercase. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 8% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2.5px, sm 5px, md 9px, lg 18px, xl 54px.
- **Page margin:** 18px on each side of full-width sections.
- **Breakpoints:** 575.98px, 576px, 767.98px, 768px, 991.98px, 992px, 1140px, 1199.98px, 1200px, 1399.98px, 1400px, 1700px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(4, 6, 7, 0.4) 3px 5px 10px 0px`
- `rgba(70, 68, 96, 0.7) 3px 3px 4px 0px`
- `rgb(128, 128, 128) 0px 0px 4px 0px`

## Shapes

Most elements use 2.88px corners. Measured radii, most used first:

- **sm (2.88px):** 88 elements.
- **md (6.75px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“DOWNLOAD”):** transparent fill, #FFFFFF text, 16px/600, 3.2px radius, padding 18px 27px, shadow `rgba(4, 6, 7, 0.4) 3px 5px 10px 0px`.
- **button-secondary (“♥ DONATE”):** transparent fill, #FFFFFF text, 16px/400, 3.2px radius, padding 9px 18px, shadow `rgba(4, 6, 7, 0.4) 3px 5px 10px 0px`.
- **button-outline (“SEE ALL”):** transparent fill, #369DC5 text, 14.4px/600, 2.88px radius, padding 9px 27px, border 2px solid #369DC5.
- **button-ghost (“♥ DONATE”):** transparent fill, #FFFFFF text, 16px/400, 3.2px radius, padding 9px 18px, shadow `rgba(4, 6, 7, 0.4) 3px 5px 10px 0px`.
- **card:** transparent fill, #403F58 text, 18px/300, padding 0px, border 1px solid #C8F1FF.
- **link:** transparent fill, #347296 text, padding 0px.

## Do's and Don'ts

- Do use #FCFCFC for the page and lift surfaces in small steps: #FFFFFF.
- Do use #347296 for links and interactive text.
- Do reuse the measured spacing steps (5px, 9px, 18px).
- Do use 2.88px corners on most elements; larger surfaces also use 6.75px.
- Don't introduce new font families beyond Quicksand and Inter.
- Don't use #347296 for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.5s, 0.15s, 0.2s.

- **Easing:** `ease`, `ease-in-out`, `linear`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/krita.org/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
