---
version: alpha
name: Higgsfield
description: "Dark interface measured from higgsfield.ai: Space Grotesk type with Inter, vivid lime accents, tonal surfaces and 10px corners."
colors:
  background: "#0F1113"
  surface: "#0F1113"
  on-surface: "#F7F7F8"
  on-background: "#F7F7F8"
  on-surface-strong: "#FFFFFF"
  on-surface-variant: "#9FA0A1"
  on-surface-muted: "#898A8B"
  surface-container-low: "#000000"
  surface-container: "#1C1E21"
  surface-container-high: "#23262A"
  surface-container-highest: "#383E46"
  overlay: "#0000004D"
  overlay-strong: "#FFFFFF0D"
  outline: "#FFFFFF0D"
  outline-variant: "#FFFFFF1A"
  primary: "#D1FE17"
  on-primary: "#0A0A0A"
  secondary: "#FF005B"
typography:
  headline-display:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.17
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.29
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: -0.022em
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0.007em
  label-sm:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.5
rounded:
  xs: 6px
  sm: 8px
  md: 10px
  lg: 12px
  xl: 16px
  full: 9999px
spacing:
  xs: 2px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 64px
  gutter: 12px
  section: 64px
  margin: 24px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px 18px
    height: 40px
  button-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "#1A1A1A"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px 14px
    height: 32px
  button-tertiary:
    backgroundColor: "{colors.primary}"
    textColor: "#1A1A1A"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px 10px 12px
    height: 40px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    padding: 3px 5px
  link:
    textColor: "#131517"
---

# Higgsfield Design System

## Overview

Higgsfield describes itself as: “Create images, videos, and voice content with Higgsfield AI from text prompts or references. Edit and upscale media, automate creative workflows with its AI agent, and generate content on web and mobile.” The interface is dark, built on **Charcoal (#0F1113)** with **Snow (#F7F7F8)** text, and **Vivid Lime (#D1FE17)** as the main accent.

Type is set in **Space Grotesk** and **Inter**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 10px.

Measured from [higgsfield.ai](https://higgsfield.ai/) on November 29, 2026 at 1440×900 and 390×844 from 495 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 16 roles, plus gradient stops #B7AEC8, #D1FE17, #FFFF14, #4FC9DC.

- **Charcoal (#0F1113):** Page background, seen 6 times. Token `background`, CSS `--color-surface-tertiary`.
- **Snow (#F7F7F8):** Primary text and headings, seen 9 times. Token `on-surface`.
- **White (#FFFFFF):** Headings and emphasis, seen 24 times. Token `on-surface-strong`, CSS `--hf-color-transparent-light-100`.
- **Gray (#9FA0A1):** Secondary text, seen 2 times. Token `on-surface-variant`.
- **Gray (#898A8B):** Muted text and metadata, seen 10 times. Token `on-surface-muted`.
- **Near Black (#000000):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **Charcoal (#1C1E21):** Cards and panels, seen 50 times. Token `surface-container`.
- **Cool Graphite (#23262A):** Hover and pressed fills, seen 5 times. Token `surface-container-high`.
- **Cool Graphite (#383E46):** Highest raised elements, seen 1 time. Token `surface-container-highest`.
- **Near Black 30% (#0000004D):** Translucent fill for cards and controls, seen 7 times. Token `overlay`.
- **White 5% (#FFFFFF0D):** Stronger translucent fill, seen 6 times. Token `overlay-strong`.
- **White 5% (#FFFFFF0D):** Borders and dividers, seen 7 times. Token `outline`.
- **White 10% (#FFFFFF1A):** Secondary dividers, seen 4 times. Token `outline-variant`.
- **Vivid Lime (#D1FE17):** Primary buttons and calls to action, seen 24 times. Token `primary`.
- **Near Black (#0A0A0A):** Text and icons on primary. Token `on-primary`.
- **Vivid Pink (#FF005B):** Accent, seen 1 time. Token `secondary`.

## Typography

**Space Grotesk** and **Inter** share the interface. Fallback stack: `Space Grotesk, ui-sans-serif, system-ui, sans-serif`. Other loaded fonts: Space Mono, SG Full, Saira Semi Condensed.

- **headline-display:** Space Grotesk 48px at weight 700, line height 1.17, tracking -0.04em. Page title (h1).
- **headline-lg:** Space Grotesk 28px at weight 700, line height 1.29. Section headings (h2).
- **body-md:** Inter 14px at weight 400, line height 1.43. Body text.
- **body-lg:** Inter 18px at weight 600, line height 1.33, tracking -0.022em. Lead paragraphs.
- **body-sm:** Inter 12px at weight 400, line height 1.5. Secondary and small text.
- **label-lg:** Inter 16px at weight 500, line height 1.5. Large buttons and tabs.
- **label-md:** Inter 14px at weight 500, line height 1.43, tracking 0.007em. Buttons, navigation and labels.
- **label-sm:** Space Grotesk 12px at weight 700, line height 1.5. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 66% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 8px, md 16px, lg 24px, xl 64px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Page margin:** 24px on each side of full-width sections.
- **Breakpoints:** 480px, 600px, 767px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#000000 → #1C1E21 → #23262A → #383E46):

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(255, 255, 255, 0.15) 0px 0px 0px 2px inset, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px`
- `rgba(255, 255, 255, 0.05) 0px 2px 3px 0px inset`
- `rgba(255, 255, 255, 0.1) 0px 0px 0px 1px inset`

A few raised panels add a soft drop shadow: `rgba(0, 0, 0, 0.32) 0px -3px 0px 0px inset, rgba(0, 0, 0, 0.25) 0px 6px 4px 0px, rgba(0, 0, 0, 0.15) 0px 32px 24px 0px`.

## Shapes

Most elements use 10px corners. Measured radii, most used first:

- **md (10px):** 312 elements.
- **lg (12px):** 184 elements.
- **sm (8px):** 152 elements.
- **xl (16px):** 84 elements.
- **xs (6px):** 24 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get up to 75% off”):** #D1FE17 fill, #0A0A0A text, 14px/600, 10px radius, padding 0px 18px, shadow `rgba(0, 0, 0, 0.32) 0px -3px 0px 0px inset, rgba(0, 0, 0, 0.25) 0px 6px 4px 0px, rgba(0, 0, 0, 0.15) 0px 32px 24px 0px`.
- **button-secondary (“Get started”):** #D1FE17 fill, #1A1A1A text, 14px/600, 10px radius, padding 0px 14px.
- **button-tertiary (“Try MAGI-2”):** #D1FE17 fill, #1A1A1A text, 14px/600, 10px radius, padding 8px 12px 10px 12px, shadow `rgb(130, 155, 25) 0px -3px 0px 0px inset, rgba(0, 0, 0, 0.25) 0px 6px 4px 0px, rgba(0, 0, 0, 0.15) 0px 32px 24px 0px`.
- **button-ghost (“New drops 5 New”):** transparent fill, #F7F7F8 text, 16px/400, 8px radius, padding 3px 5px.
- **link:** transparent fill, #131517 text, padding 0px.

## Do's and Don'ts

- Do use #0F1113 for the page and lift surfaces in small steps: #000000, #1C1E21, #23262A, #383E46.
- Do keep text in 4 levels: #F7F7F8, #FFFFFF, #9FA0A1, #898A8B.
- Do reserve #D1FE17 for primary actions and key highlights.
- Do set headlines in Space Grotesk with tight tracking (-0.04em).
- Do reuse the measured spacing steps (8px, 16px, 24px).
- Do use 10px corners on most elements; larger surfaces also use 12px, 8px and 16px.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond Space Grotesk and Inter.
- Don't use #D1FE17 for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.1s, 0.15s, 0.3s, 0.4s. Longer ambient animations run 2s.

- **Easing:** `ease`, `cubic-bezier(0, 0, 0.2, 1)`, `cubic-bezier(0.2, 0.8, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/higgsfield.ai/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
