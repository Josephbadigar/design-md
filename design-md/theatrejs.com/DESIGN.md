---
version: alpha
name: Theatre.js
description: "Dark monochrome interface measured from theatrejs.com: Inter type, flat surfaces and 12px corners."
colors:
  background: "#14181C"
  surface: "#14181C"
  on-surface: "#B9BABB"
  on-background: "#B9BABB"
  on-surface-strong: "#FFFFFF"
  on-surface-variant: "#A1A3A4"
  outline: "#FFFFFF0D"
  outline-variant: "#1F2124"
  primary: "#FFFFFF"
  on-primary: "#000000"
  success: "#4ADE80"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.11
    letterSpacing: -0.025em
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: 0.025em
rounded:
  sm: 6px
  md: 12px
spacing:
  base: 4px
  sm: 8px
  md: 12px
  lg: 24px
  xl: 48px
  gutter: 24px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.md}"
    padding: 12px 32px
    height: 56px
  link:
    textColor: "#FFFFFF80"
---

# Theatre.js Design System

## Overview

Theatre.js describes itself as: “Theatre.js is an animation editor with a visual interface.” The interface is dark, built on **Cool Charcoal (#14181C)** with **Silver (#B9BABB)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Inter**. Headlines run large with tight negative tracking; body text is 14px. The surface language is flat. Corners are mostly 12px.

Measured from [theatrejs.com](https://www.theatrejs.com/) on November 29, 2026 at 1440×900 and 390×844 from 181 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles.

- **Cool Charcoal (#14181C):** Page background, seen 11 times. Token `background`.
- **Silver (#B9BABB):** Primary text and headings. Token `on-surface`.
- **White (#FFFFFF):** Headings and emphasis, seen 13 times. Token `on-surface-strong`, CSS `--primary-color`.
- **Gray (#A1A3A4):** Secondary text, seen 4 times. Token `on-surface-variant`.
- **White 5% (#FFFFFF0D):** Borders and dividers, seen 10 times. Token `outline`.
- **Charcoal (#1F2124):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **White (#FFFFFF):** Primary buttons and calls to action, seen 37 times. Token `primary`, CSS `--primary-color`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Green (#4ADE80):** Success and positive states, seen 3 times. Token `success`.

## Typography

**Inter** carries the whole interface. Fallback stack: `Inter, -apple-system, BlinkMacSystemFont, Segoe UI`.

- **headline-display:** Inter 36px at weight 700, line height 1.11, tracking -0.025em. Page title (h1).
- **body-md:** Inter 14px at weight 400, line height 1.43. Body text.
- **body-lg:** Inter 16px at weight 400, line height 1.5. Lead paragraphs.
- **label-lg:** Inter 16px at weight 600, line height 1.5. Large buttons and tabs.
- **label-md:** Inter 14px at weight 500, line height 1. Buttons, navigation and labels.
- **label-sm:** Inter 12px at weight 600, line height 1.33, tracking 0.025em. Small labels and badges.

## Layout

Spacing follows a 4px grid: 100% of measured gaps and paddings are multiples of 4px.

- **Scale:** sm 8px, md 12px, lg 24px, xl 48px.
- **Gaps:** 24px is the most common gap in flex and grid layouts.
- **Breakpoints:** 640px, 768px, 1024px, 1280px, 1440px, 1536px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from color contrast and #FFFFFF0D borders.

## Shapes

Most elements use 12px corners. Measured radii, most used first:

- **md (12px):** 48 elements.
- **sm (6px):** 20 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started with Theatre.js”):** #FFFFFF fill, #000000 text, 16px/700, 12px radius, padding 12px 32px, border 4px solid #FFFFFF4D.
- **link:** transparent fill, #FFFFFF80 text, padding 0px.

## Do's and Don'ts

- Do use #14181C for the page.
- Do keep text in 3 levels: #B9BABB, #FFFFFF, #A1A3A4.
- Do let contrast carry emphasis; primary actions use #FFFFFF on #14181C.
- Do set headlines in Inter with tight tracking (-0.025em).
- Do keep spacing on the 4px grid.
- Do use 12px corners on most elements; larger surfaces also use 6px.
- Don't add drop shadows for depth; use borders and contrast.
- Don't introduce new font families beyond Inter.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.15s.

## Motion

Interface transitions are quick: 0.15s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/theatrejs.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
