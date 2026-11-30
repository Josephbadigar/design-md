---
version: alpha
name: Bang & Olufsen
description: "Light monochrome interface measured from bang-olufsen.com: BeoSupreme type with BeoLogue, tonal surfaces and 40px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#191817"
  on-background: "#191817"
  on-surface-variant: "#555555"
  surface-container-low: "#FCFAEE"
  outline: "#E5E5E5"
  primary: "#191817"
  on-primary: "#FFFFFF"
  secondary: "#060DAA"
typography:
  headline-display:
    fontFamily: BeoSupreme
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.014em
  headline-lg:
    fontFamily: BeoSupreme
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: BeoSupreme
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.67
    letterSpacing: 0.008em
  label-md:
    fontFamily: BeoSupreme
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.15
  label-sm:
    fontFamily: BeoLogue
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.33
  headline-lg-mobile:
    fontFamily: BeoSupreme
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.56
  headline-display-mobile:
    fontFamily: BeoSupreme
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: -0.021em
rounded:
  sm: 2px
  md: 4px
  lg: 40px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  gutter: 8px
  section: 101px
  margin: 24px
components:
  button-outline:
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: 8px 32px
    height: 44px
  button-ghost:
    textColor: "#000000"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  input-field:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 1px 2px 1px 0px
  link:
    textColor: "{colors.surface-container-low}"
---

# Bang & Olufsen Design System

## Overview

Bang & Olufsen describes itself as: “Discover Bang & Olufsen – where sound meets design. Shop premium speakers, headphones, and televisions for home and travel.” The interface is light, built on **White (#FFFFFF)** with **Charcoal (#191817)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **BeoSupreme** and **BeoLogue**. Headlines run large with tight negative tracking; body text is 12px. The surface language is flat. Corners are mostly 40px.

Measured from [bang-olufsen.com](https://www.bang-olufsen.com/en/us) on November 29, 2026 at 1440×900 and 390×844 from 238 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 8 roles.

- **White (#FFFFFF):** Page background, seen 4 times. Token `background`.
- **Charcoal (#191817):** Primary text and headings, seen 31 times. Token `on-surface`.
- **Slate (#555555):** Secondary text, seen 17 times. Token `on-surface-variant`.
- **Warm Snow (#FCFAEE):** Raised areas one step from the page, seen 62 times. Token `surface-container-low`, CSS `--gle-alternative-color`.
- **Mist (#E5E5E5):** Borders and dividers, seen 3 times. Token `outline`.
- **Charcoal (#191817):** Primary actions (the main text color; the palette is monochrome), seen 36 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Dark Indigo (#060DAA):** Accent in text, fills and borders, seen 4 times. Token `secondary`.

## Typography

**BeoSupreme** and **BeoLogue** share the interface. Fallback stack: `BeoSupreme, Lexend Deca, Arial, Helvetica`.

- **headline-display:** BeoSupreme 36px at weight 400, line height 1.5, tracking -0.014em (24px on mobile). Page title (h1).
- **headline-lg:** BeoSupreme 24px at weight 400, line height 1.5 (18px on mobile). Section headings (h2).
- **body-md:** BeoSupreme 12px at weight 400, line height 1.67, tracking 0.008em. Body text.
- **label-md:** BeoSupreme 16px at weight 400, line height 1.15. Buttons, navigation and labels.
- **label-sm:** BeoLogue 12px at weight 500, line height 1.33. Small labels and badges.

## Layout

Spacing follows a 4px grid: 91% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 32px.
- **Sections:** 101px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Page margin:** 24px on each side of full-width sections.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FCFAEE) and #E5E5E5 borders.

## Shapes

Most elements use 40px corners. Measured radii, most used first:

- **lg (40px):** 20 elements.
- **sm (2px):** 12 elements.
- **md (4px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“Learn more”):** transparent fill, #FFFFFF text, 16px/500, 40px radius, padding 8px 32px, border 2px solid #FFFFFF.
- **button-ghost (“Menu”):** transparent fill, #000000 text, 16px/400, padding 0px.
- **input-field:** #FFFFFF fill, #191817 text, 16px/400, padding 1px 2px 1px 0px.
- **link:** transparent fill, #FCFAEE text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #FCFAEE.
- Do keep text in 2 levels: #191817, #555555.
- Do let contrast carry emphasis; primary actions use #191817 on #FFFFFF.
- Do set headlines in BeoSupreme with tight tracking (-0.014em).
- Do keep spacing on the 4px grid.
- Do use 40px corners on most elements; larger surfaces also use 2px and 4px.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond BeoSupreme and BeoLogue.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.2s, 0.4s, 0.3s, 0.5s.

- **Easing:** `cubic-bezier(0.165, 0.84, 0.44, 1)`, `ease-in-out`, `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/bang-olufsen.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
