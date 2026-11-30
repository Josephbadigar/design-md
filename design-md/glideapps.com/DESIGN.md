---
version: alpha
name: Glide
description: "Light monochrome interface measured from glideapps.com: bootonFont type with affairsFont, tonal surfaces and 8px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#2E2E2B"
  on-surface-muted: "#5E5E5C"
  on-surface-subtle: "#707070"
  surface-container-low: "#EBEBEB"
  overlay: "#FFFFFFCC"
  overlay-strong: "#0000000F"
  outline: "#0000001A"
  outline-variant: "#FFFFFF1A"
  primary: "#000000"
  on-primary: "#FFFFFF"
  secondary: "#1D6F42"
typography:
  headline-display:
    fontFamily: bootonFont
    fontSize: 60px
    fontWeight: 575
    lineHeight: 1
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: bootonFont
    fontSize: 48px
    fontWeight: 575
    lineHeight: 1
    letterSpacing: -0.02em
  headline-md:
    fontFamily: affairsFont
    fontSize: 27px
    fontWeight: 450
    lineHeight: 1.2
  body-md:
    fontFamily: bootonFont
    fontSize: 14px
    fontWeight: 450
    lineHeight: 1.3
    letterSpacing: -0.01em
  body-lg:
    fontFamily: bootonFont
    fontSize: 19px
    fontWeight: 525
    lineHeight: 1.2
  body-sm:
    fontFamily: bootonFont
    fontSize: 12px
    fontWeight: 450
    lineHeight: 1.45
  label-lg:
    fontFamily: bootonFont
    fontSize: 16px
    fontWeight: 450
    lineHeight: 1.5
  label-md:
    fontFamily: bootonFont
    fontSize: 14px
    fontWeight: 575
    lineHeight: 1.3
    letterSpacing: -0.01em
  label-sm:
    fontFamily: bootonFont
    fontSize: 12px
    fontWeight: 575
    lineHeight: 1.3
    letterSpacing: -0.01em
  headline-display-mobile:
    fontFamily: bootonFont
    fontSize: 36px
    fontWeight: 575
    lineHeight: 1.11
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: bootonFont
    fontSize: 30px
    fontWeight: 575
    lineHeight: 1.2
    letterSpacing: -0.02em
rounded:
  sm: 6px
  md: 8px
  lg: 13.61px
  xl: 16px
spacing:
  xs: 4px
  sm: 5px
  md: 12px
  lg: 20px
  xl: 48px
  gutter: 12px
  section: 80px
  margin: 52px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    padding: 8px 20px
    height: 40px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    padding: 8px 20px
    height: 40px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    padding: 0px 16px
  link:
    textColor: "{colors.on-surface-variant}"
---

# Glide Design System

## Overview

Glide describes itself as: “Build custom business apps & agents with AI from a spreadsheet or a prompt. Ready in minutes, not months. Start free.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **bootonFont** and **affairsFont**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from soft drop shadows. Corners are mostly 8px.

Measured from [glideapps.com](https://www.glideapps.com/) on November 29, 2026 at 1440×900 and 390×844 from 370 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 13 roles.

- **White (#FFFFFF):** Page background, seen 10 times. Token `background`, CSS `--background-primary`.
- **Near Black (#000000):** Primary text and headings, seen 54 times. Token `on-surface`, CSS `--sentiment-text-on-positive`.
- **Graphite (#2E2E2B):** Secondary text, seen 38 times. Token `on-surface-variant`.
- **Slate (#5E5E5C):** Muted text and metadata, seen 6 times. Token `on-surface-muted`.
- **Slate (#707070):** Subtle text and placeholders, seen 8 times. Token `on-surface-subtle`.
- **Mist (#EBEBEB):** Raised areas one step from the page, seen 7 times. Token `surface-container-low`.
- **White 80% (#FFFFFFCC):** Translucent fill for cards and controls, seen 10 times. Token `overlay`.
- **Near Black 6% (#0000000F):** Stronger translucent fill, seen 6 times. Token `overlay-strong`, CSS `--background-alpha-standard`.
- **Near Black 10% (#0000001A):** Borders and dividers, seen 6 times. Token `outline`, CSS `--border-standard`.
- **White 10% (#FFFFFF1A):** Secondary dividers, seen 5 times. Token `outline-variant`.
- **Near Black (#000000):** Primary buttons and calls to action, seen 66 times. Token `primary`, CSS `--sentiment-text-on-positive`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Dark Green (#1D6F42):** Accent, seen 1 time. Token `secondary`.

## Typography

**bootonFont** and **affairsFont** share the interface. Fallback stack: `bootonFont, bootonFont Fallback`.

- **headline-display:** bootonFont 60px at weight 575, line height 1, tracking -0.02em (36px on mobile). Page title (h1).
- **headline-lg:** bootonFont 48px at weight 575, line height 1, tracking -0.02em (30px on mobile). Section headings (h2).
- **headline-md:** affairsFont 27px at weight 450, line height 1.2. Sub-section headings.
- **body-md:** bootonFont 14px at weight 450, line height 1.3, tracking -0.01em. Body text.
- **body-lg:** bootonFont 19px at weight 525, line height 1.2. Lead paragraphs.
- **body-sm:** bootonFont 12px at weight 450, line height 1.45. Secondary and small text.
- **label-lg:** bootonFont 16px at weight 450, line height 1.5. Large buttons and tabs.
- **label-md:** bootonFont 14px at weight 575, line height 1.3, tracking -0.01em. Buttons, navigation and labels.
- **label-sm:** bootonFont 12px at weight 575, line height 1.3, tracking -0.01em. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 55% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 5px, md 12px, lg 20px, xl 48px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Page margin:** 52px on each side of full-width sections.
- **Breakpoints:** 375px, 500px, 511px, 512px, 900px, 1104px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.16) 0px 0px 1px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px, rgba(255, 255, 255, 0.6) 0px 0.5px 0px 0px inset`

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **md (8px):** 48 elements.
- **lg (13.61px):** 28 elements.
- **sm (6px):** 16 elements.
- **xl (16px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Start for free”):** #000000 fill, #FFFFFF text, 14px/575, 3.35544e+07px radius, padding 8px 20px.
- **button-outline (“Contact sales”):** #FFFFFF fill, #000000 text, 14px/575, 3.35544e+07px radius, padding 8px 20px, border 1px solid #0000001A.
- **button-ghost (“Product”):** transparent fill, #000000 text, 14px/450, 3.35544e+07px radius, padding 0px 16px.
- **link:** transparent fill, #2E2E2B text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #EBEBEB.
- Do keep text in 4 levels: #000000, #2E2E2B, #5E5E5C, #707070.
- Do let contrast carry emphasis; primary actions use #000000 on #FFFFFF.
- Do set headlines in bootonFont with tight tracking (-0.02em).
- Do reuse the measured spacing steps (5px, 12px, 20px).
- Do use 8px corners on most elements; larger surfaces also use 13.61px, 6px and 16px.
- Don't introduce new font families beyond bootonFont and affairsFont.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.15s, 0.3s. Longer ambient animations run 1s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0.23, 1, 0.32, 1)`, `cubic-bezier(0, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/glideapps.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
