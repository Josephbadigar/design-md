---
version: alpha
name: Jupyter
description: "Light interface measured from jupyter.org: Myriad Pro type with Helvetica Neue, orange accents, tonal surfaces and 2px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#333333"
  on-background: "#333333"
  on-surface-strong: "#000000"
  on-surface-variant: "#616161"
  surface-container-low: "#F5F5F5"
  outline: "#B3B3B3"
  outline-variant: "#DCDCDC"
  primary: "#E46E2E"
  on-primary: "#FFFFFF"
  inverse-surface: "#4D4D4D"
  secondary: "#C5540B"
typography:
  headline-display:
    fontFamily: Myriad Pro
    fontSize: 26.5px
    fontWeight: 500
    lineHeight: 1.3
  body-md:
    fontFamily: Helvetica Neue
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  body-lg:
    fontFamily: Helvetica Neue
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.2
  body-sm:
    fontFamily: Myriad Pro
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Helvetica Neue
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.25
  headline-display-mobile:
    fontFamily: Myriad Pro
    fontSize: 25px
    fontWeight: 500
    lineHeight: 1.3
rounded:
  sm: 2px
  md: 5px
spacing:
  md: 12px
  lg: 28px
  xl: 43.19px
  section: 98px
  margin: 14px
  container: 2200px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: 12.6px 21px
    height: 49px
  button-primary-hover:
    backgroundColor: "#F27624"
  button-ghost:
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  input-field:
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: 0px
    padding: 10.8px 0px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px
  link:
    textColor: "{colors.secondary}"
---

# Jupyter Design System

## Overview

Jupyter describes itself as: “The Jupyter Notebook is a web-based interactive computing platform. The notebook combines live code, equations, narrative text, visualizations, interactive dashboards and other media.” The interface is light, built on **White (#FFFFFF)** with **Graphite (#333333)** text, and **Orange (#E46E2E)** as the main accent.

Type is set in **Myriad Pro** and **Helvetica Neue**. Headlines run large; body text is 14px. The surface language is flat. Corners are mostly 2px.

Measured from [jupyter.org](https://jupyter.org/) on November 29, 2026 at 1440×900 and 390×844 from 225 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **White (#FFFFFF):** Page background, seen 12 times. Token `background`.
- **Graphite (#333333):** Primary text and headings, seen 38 times. Token `on-surface`.
- **Near Black (#000000):** Headings and emphasis, seen 10 times. Token `on-surface-strong`.
- **Slate (#616161):** Secondary text, seen 6 times. Token `on-surface-variant`.
- **Snow (#F5F5F5):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`.
- **Gray (#B3B3B3):** Borders and dividers, seen 4 times. Token `outline`.
- **Silver (#DCDCDC):** Secondary dividers, seen 4 times. Token `outline-variant`.
- **Orange (#E46E2E):** Primary buttons and calls to action, seen 7 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Slate (#4D4D4D):** High-contrast fills, seen 2 times. Token `inverse-surface`.
- **Orange (#C5540B):** Links and interactive text, seen 2 times. Token `secondary`.

## Typography

**Myriad Pro** and **Helvetica Neue** share the interface. Fallback stack: `Myriad Pro, Helvetica Neue, Helvetica, Arial`. Other loaded fonts: anchorjs-icons.

- **headline-display:** Myriad Pro 26.5px at weight 500, line height 1.3 (25px on mobile). Page title (h1).
- **body-md:** Helvetica Neue 14px at weight 400, line height 1.43. Body text.
- **body-lg:** Helvetica Neue 18px at weight 400, line height 1.2. Lead paragraphs.
- **body-sm:** Myriad Pro 13px at weight 400, line height 1.5. Secondary and small text.
- **label-md:** Helvetica Neue 16px at weight 400, line height 1.25. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 19% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** md 12px, lg 28px, xl 43.19px.
- **Sections:** 98px vertical padding between major sections.
- **Container:** content is capped at 2200px.
- **Page margin:** 14px on each side of full-width sections.
- **Breakpoints:** 400px, 420px, 421px, 768px, 880px, 991px, 992px, 1200px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#F5F5F5) and #B3B3B3 borders.

## Shapes

Most elements use 2px corners. Measured radii, most used first:

- **sm (2px):** 28 elements.
- **md (5px):** 28 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Try it in your browser”):** #E46E2E fill, #FFFFFF text, 16.8px/400, 2px radius, padding 12.6px 21px.
- **button-primary-hover:** background #F27624, text #FFFFFF on hover.
- **button-ghost (“Subprojects”):** transparent fill, #000000 text, 16px/400, padding 0px.
- **input-field (“First name*”):** transparent fill, #FFFFFF text, 18px/400, padding 10.8px 0px.
- **card:** #FFFFFF fill, #333333 text, 14px/400, 5px radius, padding 0px, border 1px solid #9E9E9E.
- **link:** transparent fill, #C5540B text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F5F5F5.
- Do keep text in 3 levels: #333333, #000000, #616161.
- Do reserve #E46E2E for primary actions and key highlights.
- Do reuse the measured spacing steps (12px, 28px).
- Do use 2px corners on most elements; larger surfaces also use 5px.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Myriad Pro and Helvetica Neue.
- Don't use #E46E2E for large backgrounds or body text.
- Don't make interface transitions slower than 0.15s.

## Motion

Interface transitions are quick: 0.15s.

- **Easing:** `linear`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/jupyter.org/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
