---
version: alpha
name: Python.org
description: "Dark interface measured from python.org: Flux-Regular type with SourceSansProBold, dark blue accents, flat surfaces and 6px corners."
colors:
  background: "#2B5B84"
  surface: "#2B5B84"
  on-surface: "#E6E8EA"
  on-background: "#E6E8EA"
  on-surface-variant: "#DDDDDD"
  on-surface-muted: "#BBBBBB"
  on-surface-subtle: "#999999"
  outline: "#3776AB"
  outline-variant: "#00000033"
  primary: "#1C3B56"
  on-primary: "#FFFFFF"
  secondary: "#275379"
  tertiary: "#0D870D"
  warning: "#FFD343"
typography:
  headline-display:
    fontFamily: Flux-Regular
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.25
  headline-lg:
    fontFamily: SourceSansProBold
    fontSize: 21px
    fontWeight: 400
    lineHeight: 1
  body-md:
    fontFamily: SourceSansProRegular
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.63
  body-lg:
    fontFamily: SourceSansProRegular
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.63
  body-sm:
    fontFamily: SourceSansProRegular
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.62
  caption:
    fontFamily: SourceSansProRegular
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.62
  label-md:
    fontFamily: SourceSansProRegular
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.63
rounded:
  sm: 6px
  md: 8px
  lg: 99px
spacing:
  xs: 2.63px
  sm: 5.25px
  md: 10.5px
  lg: 22.5px
components:
  button-primary:
    backgroundColor: "{colors.warning}"
    textColor: "#4D4D4D"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 6.4px 12px 5.6px 12px
    height: 32px
  button-primary-hover:
    textColor: "#1A1A1A"
  button-secondary:
    backgroundColor: "#1F2A32"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 8px 12px 6.4px 12px
    height: 42px
  button-tertiary:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 6.4px 12px 5.6px 12px
    height: 40px
  input-field:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 6.4px 8px 4.8px 8px
  link:
    textColor: "#666666"
---

# Python.org Design System

## Overview

Python.org describes itself as: “The official home of the Python Programming Language” The interface is dark, built on **Dark Blue (#2B5B84)** with **Mist (#E6E8EA)** text, and **Dark Blue (#1C3B56)** as the main accent.

Type is set in **Flux-Regular** and **SourceSansProBold**. Headlines run large; body text is 14px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 6px.

Measured from [python.org](https://www.python.org/) on December 24, 2026 at 1440×900 and 390×844 from 318 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles, plus gradient stops #3776AB, #2B5B84, #FFDF76, #FFD343.

- **Dark Blue (#2B5B84):** Page background, seen 8 times. Token `background`, CSS `--color-blue-medium`.
- **Mist (#E6E8EA):** Primary text and headings, seen 13 times. Token `on-surface`, CSS `--color-grey-lightest`.
- **Silver (#DDDDDD):** Secondary text, seen 2 times. Token `on-surface-variant`.
- **Silver (#BBBBBB):** Muted text and metadata, seen 3 times. Token `on-surface-muted`.
- **Gray (#999999):** Subtle text and placeholders, seen 20 times. Token `on-surface-subtle`, CSS `--color-grey-light`.
- **Blue (#3776AB):** Borders and dividers, seen 8 times. Token `outline`, CSS `--color-blue`.
- **Near Black 20% (#00000033):** Secondary dividers, seen 7 times. Token `outline-variant`.
- **Dark Blue (#1C3B56):** Brand color on large areas. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Dark Blue (#275379):** Accent in logos and imagery. Token `secondary`.
- **Dark Green (#0D870D):** Accent in text, fills and borders, seen 26 times. Token `tertiary`.
- **Amber (#FFD343):** Warnings and highlights, seen 15 times. Token `warning`, CSS `--color-yellow`.

## Typography

**Flux-Regular**, **SourceSansProBold** and **SourceSansProRegular** share the interface. Fallback stack: `Flux-Regular, SourceSansProRegular, Arial, sans-serif`. Other loaded fonts: Pythonicon, Flux-Bold, SourceSansProItalic, PSF Banner Open Sauce One.

- **headline-display:** Flux-Regular 24px at weight 400, line height 1.25. Page title (h1).
- **headline-lg:** SourceSansProBold 21px at weight 400, line height 1. Section headings (h2).
- **body-md:** SourceSansProRegular 14px at weight 400, line height 1.63. Body text.
- **body-lg:** SourceSansProRegular 15px at weight 400, line height 1.63. Lead paragraphs.
- **body-sm:** SourceSansProRegular 13px at weight 400, line height 1.62. Secondary and small text.
- **caption:** SourceSansProRegular 12px at weight 400, line height 1.62. Captions and fine print.
- **label-md:** SourceSansProRegular 16px at weight 400, line height 1.63. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 13% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2.63px, sm 5.25px, md 10.5px, lg 22.5px.
- **Breakpoints:** 640px, 768px, 860px, 1200px, 1320px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights:

- `rgba(55, 118, 171, 0.2) 0px 0px 5px 0px inset`
- `rgba(0, 0, 0, 0.03) 0px 0px 50px 0px inset, rgba(0, 0, 0, 0.03) 0px 0px 20px 0px inset`

A few raised panels add a soft drop shadow: `rgba(0, 0, 0, 0.05) 1px 1px 1px 0px, rgba(255, 255, 255, 0.5) 0px 0px 5px 0px inset`.

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **sm (6px):** 40 elements.
- **md (8px):** 4 elements.
- **lg (99px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Donate”):** #FFD343 fill, #4D4D4D text, 16px/400, 6px radius, padding 6.4px 12px 5.6px 12px, border 1px solid #DCA900, shadow `rgba(0, 0, 0, 0.05) 1px 1px 1px 0px, rgba(255, 255, 255, 0.5) 0px 0px 5px 0px inset`.
- **button-primary-hover:** background #FFD343, text #1A1A1A on hover.
- **button-secondary (“Python”):** #1F2A32 fill, #FFFFFF text, 16px/400, padding 8px 12px 6.4px 12px.
- **button-tertiary (“GO”):** #2B5B84 fill, #E6E8EA text, 16px/400, 6px radius, padding 6.4px 12px 5.6px 12px, border 1px solid #3D83BE, shadow `rgba(55, 118, 171, 0.2) 0px 0px 5px 0px inset`.
- **input-field (“Search”):** #FFFFFF fill, #BBBBBB text, 16px/400, padding 6.4px 8px 4.8px 8px.
- **link:** transparent fill, #666666 text, padding 0px.

## Do's and Don'ts

- Do use #2B5B84 for the page.
- Do keep text in 4 levels: #E6E8EA, #DDDDDD, #BBBBBB, #999999.
- Do use #1C3B56 as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (5.25px, 10.5px, 22.5px).
- Do use 6px corners on most elements; larger surfaces also use 8px and 99px.
- Don't use #BBBBBB for body text; it reaches 3.73:1 on #2B5B84. Keep it for large text or metadata.
- Don't use #999999 for body text; it reaches 2.51:1 on #2B5B84. Keep it for large text or metadata.
- Don't use heavy drop shadows; keep depth to hairline rings.
- Don't introduce new font families beyond Flux-Regular, SourceSansProBold and SourceSansProRegular.
- Don't use #1C3B56 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.3s.

- **Easing:** `ease-in-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/python.org/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
