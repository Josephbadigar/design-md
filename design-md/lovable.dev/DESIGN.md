---
version: alpha
name: Lovable
description: "Light interface measured from lovable.dev: Camera Plain Variable type, blue accents, tonal surfaces and 4px corners."
colors:
  background: "#FBFAF8"
  surface: "#FBFAF8"
  on-surface: "#1B1B1B"
  on-background: "#1B1B1B"
  on-surface-strong: "#030303"
  on-surface-variant: "#2E2E2B"
  surface-container-low: "#F7F6F1"
  surface-container: "#FFFFFFE6"
  surface-container-high: "#FFFFFF"
  overlay: "#F7F4ED80"
  overlay-strong: "#1B1B1B0F"
  outline: "#1B1B1B14"
  outline-variant: "#1B1B1B0A"
  primary: "#4B73FF"
  on-primary: "#000000"
  secondary: "#FF66F4"
typography:
  headline-display:
    fontFamily: Camera Plain Variable
    fontSize: 52px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Camera Plain Variable
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.16
    letterSpacing: -0.03em
  body-md:
    fontFamily: Camera Plain Variable
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Camera Plain Variable
    fontSize: 18px
    fontWeight: 480
    lineHeight: 1.2
  body-sm:
    fontFamily: Camera Plain Variable
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.73
  label-md:
    fontFamily: Camera Plain Variable
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: Camera Plain Variable
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.16
    letterSpacing: -0.03em
rounded:
  xs: 2.4px
  sm: 4px
  md: 11.2px
  lg: 19px
  xl: 20px
spacing:
  xs: 2px
  sm: 6px
  md: 12px
  lg: 28px
  xl: 48px
  gutter: 16px
  section: 80px
components:
  button-outline:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    padding: 0px 16px
    height: 32px
  button-ghost:
    typography: "{typography.label-md}"
    padding: 6px 10px
  link:
    textColor: "#FFFFFF99"
---

# Lovable Design System

## Overview

Lovable describes itself as: “Describe what you want in plain language and Lovable builds it: full-stack apps, websites and internal tools. Start free.” The interface is light, built on **Snow (#FBFAF8)** with **Charcoal (#1B1B1B)** text, and **Blue (#4B73FF)** as the main accent.

Type is set in **Camera Plain Variable**. Headlines run large with tight negative tracking; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 4px.

Measured from [lovable.dev](https://lovable.dev/) on December 12, 2026 at 1440×900 and 390×844 from 394 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles.

- **Snow (#FBFAF8):** Page background, seen 8 times. Token `background`.
- **Charcoal (#1B1B1B):** Primary text and headings, seen 21 times. Token `on-surface`.
- **Near Black (#030303):** Headings and emphasis, seen 6 times. Token `on-surface-strong`.
- **Graphite (#2E2E2B):** Secondary text, seen 7 times. Token `on-surface-variant`.
- **Warm Snow (#F7F6F1):** Raised areas one step from the page, seen 13 times. Token `surface-container-low`.
- **White 90% (#FFFFFFE6):** Cards and panels, seen 1 time. Token `surface-container`.
- **White (#FFFFFF):** Hover and pressed fills, seen 11 times. Token `surface-container-high`.
- **Warm Mist 50% (#F7F4ED80):** Translucent fill for cards and controls, seen 12 times. Token `overlay`.
- **Charcoal 6% (#1B1B1B0F):** Stronger translucent fill, seen 11 times. Token `overlay-strong`.
- **Charcoal 8% (#1B1B1B14):** Borders and dividers, seen 5 times. Token `outline`.
- **Charcoal 4% (#1B1B1B0A):** Secondary dividers, seen 5 times. Token `outline-variant`.
- **Blue (#4B73FF):** Most used accent color, seen 5 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Purple (#FF66F4):** Accent, seen 1 time. Token `secondary`.

## Typography

**Camera Plain Variable** carries the whole interface. Fallback stack: `Camera Plain Variable, ui-sans-serif, system-ui, sans-serif`.

- **headline-display:** Camera Plain Variable 52px at weight 600, line height 1, tracking -0.04em (36px on mobile). Page title (h1).
- **headline-lg:** Camera Plain Variable 36px at weight 600, line height 1.16, tracking -0.03em. Section headings (h2).
- **body-md:** Camera Plain Variable 16px at weight 400, line height 1.5. Body text.
- **body-lg:** Camera Plain Variable 18px at weight 480, line height 1.2. Lead paragraphs.
- **body-sm:** Camera Plain Variable 11px at weight 400, line height 1.73. Secondary and small text.
- **label-md:** Camera Plain Variable 14px at weight 400, line height 1.5. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 46% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 6px, md 12px, lg 28px, xl 48px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklch(0.5674 0.009 106.68 / 0.28) 0px 0px 0px 0.5px, oklch(0 0 0 / 0.04) 0px 1px 1px 0px, oklch(1 0 0) 0px 0px 0px 0.5px inset`
- `oklch(0 0 0 / 0.04) 0px 2px 2px -1px, oklch(0 0 0 / 0.02) 0px 4px 4px -2px`

Hairline rings and inset highlights also appear: `oklch(0 0 0 / 0.16) 0px 0px 0px 1px inset`.

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **sm (4px):** 231 elements.
- **xs (2.4px):** 144 elements.
- **md (11.2px):** 32 elements.
- **lg (19px):** 21 elements.
- **xl (20px):** 20 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“Log in”):** #FFFFFF fill, #1B1B1B text, 14px/400, 3.35544e+07px radius, padding 0px 16px.
- **button-ghost (“Manage preferences”):** transparent fill, 14px/400, 3.35544e+07px radius, padding 6px 10px.
- **link:** transparent fill, #FFFFFF99 text, padding 0px.

## Do's and Don'ts

- Do use #FBFAF8 for the page and lift surfaces in small steps: #F7F6F1, #FFFFFFE6, #FFFFFF.
- Do keep text in 3 levels: #1B1B1B, #030303, #2E2E2B.
- Do reserve #4B73FF for primary actions and key highlights.
- Do set headlines in Camera Plain Variable with tight tracking (-0.04em).
- Do reuse the measured spacing steps (6px, 12px, 28px).
- Do use 4px corners on most elements; larger surfaces also use 2.4px, 11.2px and 19px.
- Don't introduce new font families beyond Camera Plain Variable.
- Don't use #4B73FF for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.15s, 0.5s, 0.3s, 0.4s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `ease`, `cubic-bezier(0.22, 1, 0.36, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/lovable.dev/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
