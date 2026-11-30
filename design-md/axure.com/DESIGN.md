---
version: alpha
name: Axure
description: "Light interface measured from axure.com: Inter type, vivid blue accents, flat surfaces and 6px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#101828"
  on-background: "#101828"
  on-surface-variant: "#314158"
  on-surface-muted: "#6A7282"
  on-surface-subtle: "#99A1AF"
  outline: "#CAD5E2"
  outline-variant: "#E5E7EB"
  primary: "#155DFC"
  on-primary: "#FFFFFF"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: -0.025em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.33
    letterSpacing: -0.025em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.56
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.71
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 400
    lineHeight: 2
  label-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.71
  headline-display-mobile:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.025em
rounded:
  sm: 6px
  md: 8px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 48px
  gutter: 32px
  margin: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: 6px 14px
    height: 34px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: 6px 14px
    height: 34px
  link:
    textColor: "{colors.on-surface-subtle}"
---

# Axure Design System

## Overview

Axure describes itself as: “All-in-one software design tool for creating prototypes, specifications, and diagrams” The interface is light, built on **White (#FFFFFF)** with **Deep Blue (#101828)** text, and **Vivid Blue (#155DFC)** as the main accent.

Type is set in **Inter**. Headlines run large with tight negative tracking; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 6px.

Measured from [axure.com](https://www.axure.com/) on November 29, 2026 at 1440×900 and 390×844 from 181 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles, plus gradient stops #2B7FFF, #615FFF, #2A6FF6, #9C2AF6.

- **White (#FFFFFF):** Page background, seen 6 times. Token `background`, CSS `--tw-ring-offset-color`.
- **Deep Blue (#101828):** Primary text and headings, seen 21 times. Token `on-surface`.
- **Dark Blue (#314158):** Secondary text, seen 4 times. Token `on-surface-variant`.
- **Blue (#6A7282):** Muted text and metadata, seen 4 times. Token `on-surface-muted`.
- **Blue (#99A1AF):** Subtle text and placeholders, seen 37 times. Token `on-surface-subtle`.
- **Light Blue (#CAD5E2):** Borders and dividers, seen 4 times. Token `outline`.
- **Cool Mist (#E5E7EB):** Secondary dividers, seen 4 times. Token `outline-variant`.
- **Vivid Blue (#155DFC):** Primary buttons and calls to action, seen 17 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.

## Typography

**Inter** carries the whole interface. Fallback stack: `Inter, sans-serif`.

- **headline-display:** Inter 72px at weight 600, line height 1, tracking -0.025em (48px on mobile). Page title (h1).
- **headline-lg:** Inter 48px at weight 700, line height 1, tracking -0.025em. Section headings (h2).
- **headline-md:** Inter 24px at weight 500, line height 1.33, tracking -0.025em. Sub-section headings.
- **body-md:** Inter 16px at weight 400, line height 1.5. Body text.
- **body-lg:** Inter 18px at weight 400, line height 1.56. Lead paragraphs.
- **body-sm:** Inter 14px at weight 400, line height 1.71. Secondary and small text.
- **caption:** Inter 12px at weight 400, line height 2. Captions and fine print.
- **label-md:** Inter 16px at weight 500, line height 1.5. Buttons, navigation and labels.
- **label-sm:** Inter 14px at weight 600, line height 1.71. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (88% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 32px, xl 48px.
- **Gaps:** 32px is the most common gap in flex and grid layouts.
- **Page margin:** 32px on each side of full-width sections.
- **Breakpoints:** 319px, 500px, 1080px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **sm (6px):** 32 elements.
- **md (8px):** 16 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Try Axure RP”):** #155DFC fill, #FFFFFF text, 14px/500, 6px radius, padding 6px 14px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`.
- **button-outline (“Sign in”):** #FFFFFF fill, #314158 text, 14px/500, 6px radius, padding 6px 14px, border 1px solid #CAD5E2, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`.
- **link:** transparent fill, #99A1AF text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page.
- Do keep text in 4 levels: #101828, #314158, #6A7282, #99A1AF.
- Do reserve #155DFC for primary actions and key highlights.
- Do set headlines in Inter with tight tracking (-0.025em).
- Do reuse the measured spacing steps (8px, 16px, 32px).
- Do use 6px corners on most elements; larger surfaces also use 8px.
- Don't use #99A1AF for body text; it reaches 2.60:1 on #FFFFFF. Keep it for large text or metadata.
- Don't introduce new font families beyond Inter.
- Don't use #155DFC for large backgrounds or body text.

Generated by [Sitepeel](https://sitepeel.dev/design-md/axure.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
