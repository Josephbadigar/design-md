---
version: alpha
name: ElevenLabs
description: "Light monochrome interface measured from elevenlabs.io: Waldenburg type with Inter, tonal surfaces and pill-shaped controls."
colors:
  background: "#F5F3F1"
  surface: "#F5F3F1"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#777169"
  on-surface-muted: "#A59F97"
  surface-container-low: "#FDFCFC"
  overlay: "#00000033"
  outline: "#00000013"
  primary: "#000000"
  on-primary: "#FFFFFF"
  secondary: "#F41A2F"
  tertiary: "#0A59D2"
typography:
  headline-display:
    fontFamily: Waldenburg
    fontSize: 44px
    fontWeight: 300
    lineHeight: 1.09
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Waldenburg
    fontSize: 32px
    fontWeight: 300
    lineHeight: 1.13
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: -0.01em
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.47
    letterSpacing: 0.01em
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.38
    letterSpacing: 0.01em
  label-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.38
    letterSpacing: 0.01em
  headline-display-mobile:
    fontFamily: Waldenburg
    fontSize: 36px
    fontWeight: 300
    lineHeight: 1.17
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Waldenburg
    fontSize: 26px
    fontWeight: 300
    lineHeight: 1.23
rounded:
  sm: 2px
  md: 4px
  lg: 12px
  xl: 16px
  full: 9999px
spacing:
  xs: 4px
  sm: 6px
  md: 12px
  lg: 20px
  xl: 48px
  gutter: 8px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 0px 14px
    height: 36px
  button-outline:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 0px
    height: 32px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: 0px
    padding: 0px
  input-field:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: 0px
    padding: 0px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.xl}"
    padding: 0px 32px
  link:
    textColor: "{colors.primary}"
---

# ElevenLabs Design System

## Overview

ElevenLabs describes itself as: “Create lifelike speech with our AI voice generator and voice agents platform. Access 17,500+ voices in 90+ languages with secure APIs and SDKs.” The interface is light, built on **Mist (#F5F3F1)** with **Near Black (#000000)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Waldenburg** and **Inter**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [elevenlabs.io](https://elevenlabs.io/) on December 29, 2026 at 1440×900 and 390×844 from 453 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **Mist (#F5F3F1):** Page background, seen 18 times. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 70 times. Token `on-surface`.
- **Warm Slate (#777169):** Secondary text, seen 42 times. Token `on-surface-variant`.
- **Warm Gray (#A59F97):** Muted text and metadata, seen 7 times. Token `on-surface-muted`.
- **Snow (#FDFCFC):** Raised areas one step from the page, seen 22 times. Token `surface-container-low`.
- **Near Black 20% (#00000033):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Near Black 8% (#00000013):** Borders and dividers, seen 2 times. Token `outline`.
- **Near Black (#000000):** Primary buttons and calls to action, seen 108 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Red (#F41A2F):** Accent in text, fills and borders, seen 9 times. Token `secondary`.
- **Vivid Blue (#0A59D2):** Accent in text, fills and borders, seen 9 times. Token `tertiary`.

## Typography

**Waldenburg** and **Inter** share the interface. Fallback stack: `Waldenburg, Waldenburg Fallback`. Other loaded fonts: Geist Mono.

- **headline-display:** Waldenburg 44px at weight 300, line height 1.09, tracking -0.02em (36px on mobile). Page title (h1).
- **headline-lg:** Waldenburg 32px at weight 300, line height 1.13 (26px on mobile). Section headings (h2).
- **headline-md:** Inter 20px at weight 400, line height 1.35, tracking -0.01em. Sub-section headings.
- **body-md:** Inter 14px at weight 400, line height 1.5, tracking 0.01em. Body text.
- **body-lg:** Inter 15px at weight 400, line height 1.47, tracking 0.01em. Lead paragraphs.
- **body-sm:** Inter 13px at weight 400, line height 1.38, tracking 0.01em. Secondary and small text.
- **label-lg:** Inter 18px at weight 400, line height 1.6. Large buttons and tabs.
- **label-md:** Inter 14px at weight 500, line height 1.5, tracking 0.01em. Buttons, navigation and labels.
- **label-sm:** Inter 13px at weight 500, line height 1.38, tracking 0.01em. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (81% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 6px, md 12px, lg 20px, xl 48px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgb(255, 255, 255) 0px 0px 0px 0px, rgba(0, 0, 0, 0.125) 0px 0px 0px 0.5px, rgba(0, 0, 0, 0.04) 0px 1px 1px 0px, rgba(0, 0, 0, 0.04) 0px 2px 4px 0px`

Hairline rings and inset highlights also appear: `rgb(255, 255, 255) 0px 0px 0px 0px inset, rgba(0, 0, 0, 0.075) 0px 0px 0px 0.5px inset, rgba(0, 0, 0, 0) 0px 0px 0px 0px`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **xl (16px):** 153 elements.
- **full (9999px):** 132 elements.
- **md (4px):** 112 elements.
- **sm (2px):** 48 elements.
- **lg (12px):** 16 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #000000 fill, #FFFFFF text, 14px/400, 9999px radius, padding 0px 14px.
- **button-outline (“Subscribe”):** #FFFFFF fill, #000000 text, 13px/400, 9999px radius, padding 0px, shadow `rgb(255, 255, 255) 0px 0px 0px 0px, rgba(0, 0, 0, 0.125) 0px 0px 0px 0.5px, rgba(0, 0, 0, 0.04) 0px 1px 1px 0px, rgba(0, 0, 0, 0.04) 0px 2px 4px 0px`.
- **button-ghost (“Products”):** transparent fill, #000000 text, 18px/400, padding 0px.
- **input-field:** #FFFFFF fill, #000000 text, 18px/400, padding 0px.
- **card:** #F5F3F1 fill, #000000 text, 18px/400, 16px radius, padding 0px 32px.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #F5F3F1 for the page and lift surfaces in small steps: #FDFCFC.
- Do keep text in 3 levels: #000000, #777169, #A59F97.
- Do let contrast carry emphasis; primary actions use #000000 on #F5F3F1.
- Do set headlines in Waldenburg with tight tracking (-0.02em).
- Do reuse the measured spacing steps (6px, 12px, 20px).
- Do make buttons and chips fully rounded (9999px); most other elements use 16px corners.
- Don't use #777169 for body text; it reaches 4.36:1 on #F5F3F1. Keep it for large text or metadata.
- Don't use #A59F97 for body text; it reaches 2.37:1 on #F5F3F1. Keep it for large text or metadata.
- Don't introduce new font families beyond Waldenburg and Inter.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.15s, 0.2s, 0.3s, 0.5s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `ease`, `cubic-bezier(0, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/elevenlabs.io/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
