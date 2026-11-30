---
version: alpha
name: unDraw
description: "Light interface measured from undraw.co: Mulish type, indigo accents, flat surfaces and 6px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#111827"
  on-background: "#111827"
  on-surface-strong: "#030712"
  on-surface-variant: "#374151"
  on-surface-muted: "#6B7280"
  overlay: "#FFFFFFBF"
  outline: "#D1D5DB"
  outline-variant: "#E5E7EB"
  primary: "#665DF5"
  on-primary: "#FFFFFF"
  secondary: "#FAAFB2"
  tertiary: "#EC9C9F"
typography:
  headline-display:
    fontFamily: Mulish
    fontSize: 36px
    fontWeight: 800
    lineHeight: 1.25
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: Mulish
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.38
    letterSpacing: -0.013em
  body-md:
    fontFamily: Mulish
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Mulish
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Mulish
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  headline-display-mobile:
    fontFamily: Mulish
    fontSize: 30px
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: -0.025em
  headline-lg-mobile:
    fontFamily: Mulish
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.38
    letterSpacing: -0.013em
rounded:
  md: 6px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 32px
  xl: 48px
  gutter: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 12px 80px
    height: 48px
  button-primary-hover:
    backgroundColor: "#665DF5E6"
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
  link:
    textColor: "{colors.on-surface}"
---

# unDraw Design System

## Overview

unDraw describes itself as: “Open-source illustrations for any idea you can imagine and create. Build beautiful websites, products and applications with your color, for free.” The interface is light, built on **White (#FFFFFF)** with **Deep Blue (#111827)** text, and **Indigo (#665DF5)** as the main accent.

Type is set in **Mulish**. Headlines run large with tight negative tracking; body text is 16px. The surface language is flat. Corners are mostly 6px.

Measured from [undraw.co](https://undraw.co/) on November 29, 2026 at 1440×900 and 390×844 from 148 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles, plus gradient stops #3B82F6, #665DF5.

- **White (#FFFFFF):** Page background, seen 1 time. Token `background`, CSS `--tw-ring-offset-color`.
- **Deep Blue (#111827):** Primary text and headings, seen 16 times. Token `on-surface`.
- **Near Black (#030712):** Headings and emphasis, seen 3 times. Token `on-surface-strong`.
- **Dark Blue (#374151):** Secondary text, seen 6 times. Token `on-surface-variant`.
- **Cool Slate (#6B7280):** Muted text and metadata, seen 8 times. Token `on-surface-muted`.
- **White 75% (#FFFFFFBF):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Cool Silver (#D1D5DB):** Borders and dividers, seen 1 time. Token `outline`.
- **Cool Mist (#E5E7EB):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Indigo (#665DF5):** Primary buttons and calls to action, seen 3 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Light Red (#FAAFB2):** Accent, seen 18 times. Token `secondary`.
- **Light Red (#EC9C9F):** Accent, seen 5 times. Token `tertiary`.

## Typography

**Mulish** carries the whole interface. Fallback stack: `Mulish, Mulish Fallback`.

- **headline-display:** Mulish 36px at weight 800, line height 1.25, tracking -0.025em (30px on mobile). Page title (h1).
- **headline-lg:** Mulish 22px at weight 700, line height 1.38, tracking -0.013em (18px on mobile). Section headings (h2).
- **body-md:** Mulish 16px at weight 400, line height 1.5. Body text.
- **body-sm:** Mulish 15px at weight 400, line height 1.6. Secondary and small text.
- **label-md:** Mulish 14px at weight 400, line height 1.43. Buttons, navigation and labels.

## Layout

Spacing is mostly on a 4px grid (80% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 12px, lg 32px, xl 48px.
- **Gaps:** 32px is the most common gap in flex and grid layouts.
- **Breakpoints:** 600px, 640px, 768px, 1024px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from color contrast and #D1D5DB borders.

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **md (6px):** 20 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Browse now”):** #665DF5 fill, #FFFFFF text, 14px/700, 6px radius, padding 12px 80px.
- **button-primary-hover:** background #665DF5E6, text #FFFFFF on hover.
- **button-ghost (“More”):** transparent fill, #111827 text, 14px/400, 6px radius, padding 8px 16px.
- **link:** transparent fill, #111827 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page.
- Do keep text in 4 levels: #111827, #030712, #374151, #6B7280.
- Do reserve #665DF5 for primary actions and key highlights.
- Do set headlines in Mulish with tight tracking (-0.025em).
- Do reuse the measured spacing steps (8px, 12px, 32px).
- Do use 6px corners on most elements.
- Don't add drop shadows for depth; use borders and contrast.
- Don't introduce new font families beyond Mulish.
- Don't use #665DF5 for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s, 0.15s. Longer ambient animations run 7.5s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `ease`, `ease-in-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/undraw.co/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
