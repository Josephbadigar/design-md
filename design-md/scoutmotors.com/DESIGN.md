---
version: alpha
name: Scout Motors
description: "Dark interface measured from scoutmotors.com: scout-sans-wide-medium type with scout-sans-medium, vivid red accents, tonal surfaces and 6px corners."
colors:
  background: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#EAEAEA"
  on-surface-muted: "#849EAE"
  on-surface-subtle: "#585856"
  surface-container-low: "#11232F"
  outline: "#01010133"
  primary: "#FF5432"
  on-primary: "#000000"
  inverse-surface: "#EDE9E8"
typography:
  headline-display:
    fontFamily: scout-sans-wide-medium
    fontSize: 72px
    fontWeight: 400
    lineHeight: 0.9
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: scout-sans-medium
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.02em
  headline-md:
    fontFamily: scout-sans-medium
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.25
  body-md:
    fontFamily: scout-sans-regular
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: scout-sans-regular
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.25
  code:
    fontFamily: scout-ibm-plex-mono
    fontSize: 10px
    fontWeight: 500
    lineHeight: 1.2
  headline-display-mobile:
    fontFamily: scout-sans-wide-medium
    fontSize: 42px
    fontWeight: 400
    lineHeight: 0.9
  headline-md-mobile:
    fontFamily: scout-sans-medium
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: -0.02em
rounded:
  sm: 2px
  md: 6px
spacing:
  xs: 4px
  sm: 5px
  md: 12px
  lg: 20px
  xl: 55.95px
  gutter: 55.95px
  margin: 100px
components:
  button-primary:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.surface-container-low}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px
    height: 32px
  button-ghost:
    textColor: "#1C1C1A"
    rounded: "{rounded.md}"
    padding: 14px 55.95px 12px 55.95px
  link:
    textColor: "#1C1C1A"
---

# Scout Motors Design System

## Overview

Scout Motors describes itself as: “We're designing, engineering, and building the next generation of electric trucks and rugged SUVs for the doers, makers, and explorers. The new Scout® Traveler™ and Terra™ models are here, born from the original legend, ” The interface is dark, built on **Near Black (#000000)** with **White (#FFFFFF)** text, and **Vivid Red (#FF5432)** as the main accent.

Type is set in **scout-sans-wide-medium** and **scout-sans-medium**, with **scout-ibm-plex-mono** for code. Headlines run large with tight negative tracking; body text is 16px. The surface language is flat. Corners are mostly 6px.

Measured from [scoutmotors.com](https://www.scoutmotors.com/) on November 29, 2026 at 1440×900 and 390×844 from 129 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles.

- **Near Black (#000000):** Page background. Token `background`, CSS `--button-color-active`.
- **White (#FFFFFF):** Primary text and headings, seen 12 times. Token `on-surface`, CSS `--color-bg`.
- **Mist (#EAEAEA):** Secondary text, seen 7 times. Token `on-surface-variant`.
- **Blue (#849EAE):** Muted text and metadata, seen 6 times. Token `on-surface-muted`.
- **Slate (#585856):** Subtle text and placeholders, seen 3 times. Token `on-surface-subtle`.
- **Deep Blue (#11232F):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Near Black 20% (#01010133):** Borders and dividers, seen 6 times. Token `outline`.
- **Vivid Red (#FF5432):** Brand color on large areas, seen 1 time. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Mist (#EDE9E8):** High-contrast fills, seen 2 times. Token `inverse-surface`.

## Typography

**scout-sans-wide-medium**, **scout-sans-medium**, **scout-sans-regular** and **scout-ibm-plex-mono** (monospace) share the interface. Fallback stack: `scout-sans-wide-medium, ui-sans-serif, system-ui, sans-serif`. Other loaded fonts: scout-sans-semicond-bold, Source Sans Pro.

- **headline-display:** scout-sans-wide-medium 72px at weight 400, line height 0.9, tracking -0.02em (42px on mobile). Page title (h1).
- **headline-lg:** scout-sans-medium 28px at weight 400, line height 1.1, tracking -0.02em. Section headings (h2).
- **headline-md:** scout-sans-medium 20px at weight 400, line height 1.25 (16px on mobile). Sub-section headings.
- **body-md:** scout-sans-regular 16px at weight 400, line height 1.5. Body text.
- **body-sm:** scout-sans-regular 14px at weight 400, line height 1.25. Secondary and small text.
- **code:** scout-ibm-plex-mono 10px at weight 500, line height 1.2, uppercase. Code and technical values.

## Layout

Spacing does not follow a strict grid: 40% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 5px, md 12px, lg 20px, xl 55.95px.
- **Gaps:** 55.95px is the most common gap in flex and grid layouts.
- **Page margin:** 100px on each side of full-width sections.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#11232F) and #01010133 borders.

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **md (6px):** 16 elements.
- **sm (2px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Menu”):** #EDE9E8 fill, #11232F text, 14px/500, 6px radius, padding 0px.
- **button-ghost (“TRAVELER SUV”):** transparent fill, #1C1C1A text, 12px/500, 6px radius, padding 14px 55.95px 12px 55.95px.
- **link:** transparent fill, #1C1C1A text, padding 0px.

## Do's and Don'ts

- Do use #000000 for the page and lift surfaces in small steps: #11232F.
- Do keep text in 4 levels: #FFFFFF, #EAEAEA, #849EAE, #585856.
- Do use #FF5432 as the brand accent: header, logo and key highlights.
- Do set headlines in scout-sans-wide-medium with tight tracking (-0.02em).
- Do reuse the measured spacing steps (5px, 12px, 20px).
- Do use 6px corners on most elements; larger surfaces also use 2px.
- Don't use #585856 for body text; it reaches 2.95:1 on #000000. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond scout-sans-wide-medium, scout-sans-medium, scout-sans-regular and scout-ibm-plex-mono.
- Don't use #FF5432 for large backgrounds or body text.
- Don't make interface transitions slower than 0.6s.

## Motion

Interface transitions are quick: 0.2s, 0.6s.

- **Easing:** `cubic-bezier(0.38, 0.005, 0.215, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/scoutmotors.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
