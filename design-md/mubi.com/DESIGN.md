---
version: alpha
name: MUBI
description: "Light interface measured from mubi.com: Riforma type, vivid yellow accents, tonal surfaces and square corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#666666"
  on-surface-muted: "#7D7D7D"
  surface-container-low: "#EAEAEA"
  outline: "#FEE300"
  outline-variant: "#C8C8C8"
  primary: "#FEE300"
  on-primary: "#000000"
  secondary: "#001489"
  tertiary: "#FFA49B"
typography:
  headline-display:
    fontFamily: Riforma
    fontSize: 60px
    fontWeight: 500
    lineHeight: 1.4
  headline-lg:
    fontFamily: Riforma
    fontSize: 34px
    fontWeight: 300
    lineHeight: 1
  headline-md:
    fontFamily: Riforma
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.5
  body-md:
    fontFamily: Riforma
    fontSize: 14px
    fontWeight: 300
  body-lg:
    fontFamily: Riforma
    fontSize: 16px
    fontWeight: 400
  body-sm:
    fontFamily: Riforma
    fontSize: 12px
    fontWeight: 300
    lineHeight: 1.4
  label-md:
    fontFamily: Riforma
    fontSize: 10px
    fontWeight: 500
    lineHeight: 1.4
  headline-md-mobile:
    fontFamily: Riforma
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1
rounded:
  none: 0px
spacing:
  sm: 8px
  md: 15px
  lg: 21px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.headline-md}"
    rounded: "{rounded.none}"
    padding: 13px 25px
    height: 64px
  button-primary-hover:
    backgroundColor: "#FBE725"
  button-ghost:
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 0px
  input-field:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.none}"
    padding: 21px 16px
  link:
    textColor: "{colors.on-surface-muted}"
---

# MUBI Design System

## Overview

MUBI describes itself as: “Watch truly great cinema. Wherever you are. From iconic, award-winning directors to emerging auteurs. Transformative films from all over the world. Stream Now. Download to watch Offline. Start your free 7 day trial now.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text, and **Vivid Yellow (#FEE300)** as the main accent.

Type is set in **Riforma**. Headlines run large; body text is 14px. The surface language is flat. Corners are square.

Measured from [mubi.com](https://mubi.com/en/us) on November 29, 2026 at 1440×900 and 390×844 from 162 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **White (#FFFFFF):** Page background, seen 2 times. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 6 times. Token `on-surface`.
- **Slate (#666666):** Secondary text, seen 2 times. Token `on-surface-variant`.
- **Slate (#7D7D7D):** Muted text and metadata, seen 18 times. Token `on-surface-muted`.
- **Mist (#EAEAEA):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Vivid Yellow (#FEE300):** Borders and dividers, seen 2 times. Token `outline`.
- **Silver (#C8C8C8):** Secondary dividers, seen 2 times. Token `outline-variant`.
- **Vivid Yellow (#FEE300):** Primary buttons and calls to action, seen 4 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Dark Indigo (#001489):** Accent in text, fills and borders, seen 5 times. Token `secondary`.
- **Light Red (#FFA49B):** Accent in text, fills and borders, seen 3 times. Token `tertiary`.

## Typography

**Riforma** carries the whole interface. Fallback stack: `Riforma, Riforma Fallback, Helvetica, Arial`.

- **headline-display:** Riforma 60px at weight 500, line height 1.4, uppercase. Page title (h1).
- **headline-lg:** Riforma 34px at weight 300, line height 1. Section headings (h2).
- **headline-md:** Riforma 24px at weight 500, line height 1.5, uppercase (16px on mobile). Sub-section headings.
- **body-md:** Riforma 14px at weight 300. Body text.
- **body-lg:** Riforma 16px at weight 400. Lead paragraphs.
- **body-sm:** Riforma 12px at weight 300, line height 1.4. Secondary and small text.
- **label-md:** Riforma 10px at weight 500, line height 1.4. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 33% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** sm 8px, md 15px, lg 21px.
- **Breakpoints:** 352px, 380px, 425px, 440px, 480px, 576px, 768px, 810px, 845px, 1186px, 1562px, 1938px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#EAEAEA) and #FEE300 borders.

## Shapes

Corners are square. Measured radii, most used first:

- **none (0px):** measured.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“REDEEM OFFER”):** #FEE300 fill, #000000 text, 24px/500, padding 13px 25px, border 1px solid #FEE300.
- **button-primary-hover:** background #FBE725, text #000000 on hover.
- **button-ghost (“Help”):** transparent fill, #7D7D7D text, 14px/400, padding 0px.
- **input-field (“Email address”):** #FFFFFF fill, #000000 text, 16px/400, padding 21px 16px, border 1px solid #C8C8C8.
- **link:** transparent fill, #7D7D7D text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #EAEAEA.
- Do keep text in 3 levels: #000000, #666666, #7D7D7D.
- Do reserve #FEE300 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 15px, 21px).
- Don't use #7D7D7D for body text; it reaches 4.12:1 on #FFFFFF. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Riforma.
- Don't use #FEE300 for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.2s, 0.3s, 0.4s. Longer ambient animations run 0.7s, 1s.

- **Easing:** `ease`, `ease-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/mubi.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
