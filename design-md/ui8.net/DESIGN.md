---
version: alpha
name: UI8
description: "Dark interface measured from ui8.net: CircularXX type, vivid blue accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#121212"
  surface: "#121212"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#ECECEC"
  on-surface-muted: "#ADB7BE"
  on-surface-subtle: "#5C5C5C"
  surface-container-low: "#2A2A2D"
  overlay: "#FFFFFF33"
  primary: "#2D68FF"
  on-primary: "#FFFFFF"
  secondary: "#2997FF"
typography:
  headline-display:
    fontFamily: CircularXX
    fontSize: 48px
    fontWeight: 450
    lineHeight: 1.08
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: CircularXX
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -0.02em
  headline-md:
    fontFamily: CircularXX
    fontSize: 34px
    fontWeight: 450
    lineHeight: 1.18
    letterSpacing: -0.008em
  body-md:
    fontFamily: CircularXX
    fontSize: 14px
    fontWeight: 400
    letterSpacing: -0.02em
  body-lg:
    fontFamily: CircularXX
    fontSize: 15px
    fontWeight: 450
    lineHeight: 1.33
    letterSpacing: -0.019em
  body-sm:
    fontFamily: CircularXX
    fontSize: 13px
    fontWeight: 450
    lineHeight: 1.08
    letterSpacing: -0.022em
  label-lg:
    fontFamily: CircularXX
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.25
  label-md:
    fontFamily: CircularXX
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.01em
  label-sm:
    fontFamily: CircularXX
    fontSize: 11px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0.05em
  headline-display-mobile:
    fontFamily: CircularXX
    fontSize: 26px
    fontWeight: 450
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline-md-mobile:
    fontFamily: CircularXX
    fontSize: 20px
    fontWeight: 450
    lineHeight: 1.4
    letterSpacing: -0.014em
  headline-lg-mobile:
    fontFamily: CircularXX
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -0.02em
rounded:
  sm: 10px
  md: 28px
  lg: 99px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 24px
  xl: 56px
  gutter: 10px
  section: 200px
components:
  button-primary:
    textColor: "#C3CBD2"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
    height: 48px
  button-ghost:
    textColor: "#C3CBD2"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  input-field:
    textColor: "#F8F8F8"
    typography: "{typography.label-lg}"
    rounded: "{rounded.lg}"
    padding: 0px 48px 0px 22px
  card:
    textColor: "#0000EE"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 56px 56px 0px 56px
  link:
    textColor: "{colors.on-surface-muted}"
---

# UI8 Design System

## Overview

UI8 describes itself as: “Discover premium UI kits, templates, and design resources tailored for designers, developers, and startups.” The interface is dark, built on **Charcoal (#121212)** with **White (#FFFFFF)** text, and **Vivid Blue (#2D68FF)** as the main accent.

Type is set in **CircularXX**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from hairline borders and inset highlights rather than drop shadows. Controls are pill-shaped.

Measured from [ui8.net](https://ui8.net/) on November 29, 2026 at 1440×900 and 390×844 from 265 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles, plus gradient stops #93C5FD, #D8B4FE, #FCA5A5.

- **Charcoal (#121212):** Page background, seen 1 time. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 45 times. Token `on-surface`.
- **Mist (#ECECEC):** Secondary text, seen 12 times. Token `on-surface-variant`.
- **Cool Gray (#ADB7BE):** Muted text and metadata, seen 54 times. Token `on-surface-muted`.
- **Slate (#5C5C5C):** Subtle text and placeholders, seen 9 times. Token `on-surface-subtle`.
- **Graphite (#2A2A2D):** Raised areas one step from the page, seen 7 times. Token `surface-container-low`.
- **White 20% (#FFFFFF33):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Vivid Blue (#2D68FF):** Primary buttons and calls to action, seen 18 times. Token `primary`, CSS `--accent`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Blue (#2997FF):** Accent in text, fills and borders, seen 4 times. Token `secondary`.

## Typography

**CircularXX** carries the whole interface. Fallback stack: `CircularXX, sans-serif`.

- **headline-display:** CircularXX 48px at weight 450, line height 1.08, tracking -0.02em (26px on mobile). Page title (h1).
- **headline-lg:** CircularXX 40px at weight 500, line height 1.1, tracking -0.02em (28px on mobile). Section headings (h2).
- **headline-md:** CircularXX 34px at weight 450, line height 1.18, tracking -0.008em (20px on mobile). Sub-section headings.
- **body-md:** CircularXX 14px at weight 400, tracking -0.02em. Body text.
- **body-lg:** CircularXX 15px at weight 450, line height 1.33, tracking -0.019em. Lead paragraphs.
- **body-sm:** CircularXX 13px at weight 450, line height 1.08, tracking -0.022em. Secondary and small text.
- **label-lg:** CircularXX 16px at weight 500, line height 1.25. Large buttons and tabs.
- **label-md:** CircularXX 14px at weight 500, line height 1, tracking -0.01em. Buttons, navigation and labels.
- **label-sm:** CircularXX 11px at weight 500, line height 1.5, tracking 0.05em, uppercase. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (79% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 10px, lg 24px, xl 56px.
- **Sections:** 200px vertical padding between major sections.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Breakpoints:** 667px, 767px, 1023px, 1024px, 1199px, 1259px, 1408px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#2A2A2D):

- `rgb(31, 31, 33) 0px 0px 0px 3px, rgba(255, 255, 255, 0.08) 0px 1px 0px 0px inset`
- `rgba(255, 255, 255, 0.07) 0px 1px 0px 0px inset, rgba(255, 255, 255, 0.04) 0px 0px 0px 1px`
- `rgba(255, 255, 255, 0.06) 0px 1px 0px 0px inset, rgba(255, 255, 255, 0.04) 0px 0px 0px 1px inset`

A few raised panels add a soft drop shadow: `rgba(0, 0, 0, 0.3) 0px -2px 0px 0px inset, rgba(255, 255, 255, 0.06) 0px 0px 0px 1px, rgba(0, 0, 0, 0.3) 0px 12px 24px -6px`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 104 elements.
- **sm (10px):** 16 elements.
- **md (28px):** 8 elements.
- **lg (99px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Featured”):** transparent fill, #C3CBD2 text, 14px/500, padding 0px.
- **button-ghost (“Featured”):** transparent fill, #C3CBD2 text, 14px/500, padding 0px.
- **input-field:** transparent fill, #F8F8F8 text, 16px/400, 99px radius, padding 0px 48px 0px 22px, shadow `rgba(0, 0, 0, 0.3) 0px -2px 0px 0px inset, rgba(255, 255, 255, 0.06) 0px 0px 0px 1px, rgba(0, 0, 0, 0.3) 0px 12px 24px -6px`.
- **card:** transparent fill, #0000EE text, 14px/400, 28px radius, padding 56px 56px 0px 56px, shadow `rgba(255, 255, 255, 0.06) 0px 1px 0px 0px inset, rgba(255, 255, 255, 0.04) 0px 0px 0px 1px inset`.
- **link:** transparent fill, #ADB7BE text, padding 0px.

## Do's and Don'ts

- Do use #121212 for the page and lift surfaces in small steps: #2A2A2D.
- Do keep text in 4 levels: #FFFFFF, #ECECEC, #ADB7BE, #5C5C5C.
- Do reserve #2D68FF for primary actions and key highlights.
- Do set headlines in CircularXX with tight tracking (-0.02em).
- Do reuse the measured spacing steps (8px, 10px, 24px).
- Do make buttons and chips fully rounded (9999px); most other elements use 10px corners.
- Don't use #5C5C5C for body text; it reaches 2.80:1 on #121212. Keep it for large text or metadata.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond CircularXX.
- Don't use #2D68FF for large backgrounds or body text.
- Don't make interface transitions slower than 0.35s.

## Motion

Interface transitions are quick: 0.2s, 0.3s, 0.35s. Longer ambient animations run 8s, 1.6s, 4.6s.

- **Easing:** `ease`, `ease-in-out`, `linear`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/ui8.net/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
