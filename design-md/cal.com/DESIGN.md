---
version: alpha
name: Cal.com
description: "Light monochrome interface measured from cal.com: calSans type with system-ui, tonal surfaces and 8px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#242424"
  on-background: "#242424"
  on-surface-strong: "#111111"
  on-surface-variant: "#5F6570"
  on-surface-muted: "#676B75"
  surface-container-low: "#FBFAF7"
  surface-container: "#F3F4F6"
  surface-container-high: "#E5E7EB"
  surface-container-highest: "#DEE1E6"
  overlay: "#FFFFFF0F"
  overlay-strong: "#0F234B0F"
  outline: "#E5E7EB"
  outline-variant: "#DEE1E6"
  primary: "#242424"
  on-primary: "#FFFFFF"
  secondary: "#CC4510"
typography:
  headline-display:
    fontFamily: calSans
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: calSans
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.01em
  body-md:
    fontFamily: calSans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.35
  body-lg:
    fontFamily: calSans
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.35
  body-sm:
    fontFamily: calSans
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.3
  caption:
    fontFamily: system-ui
    fontSize: 11.5px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: calSans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: calSans
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.38
  label-sm:
    fontFamily: calSans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: calSans
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: calSans
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.01em
rounded:
  xs: 3px
  sm: 8px
  md: 10px
  lg: 12px
  xl: 22px
spacing:
  xs: 4px
  sm: 8px
  md: 14px
  lg: 20px
  xl: 60px
  gutter: 8px
  section: 128px
  margin: 14px
  container: 1320px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.lg}"
    padding: 1px 14px 0px 14px
    height: 36px
  button-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    padding: 0px
    height: 26px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 0px 12px 0px 3px
    height: 32px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.md}"
    padding: 0px 14px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 18px
    padding: 0px
  link:
    textColor: "{colors.on-primary}"
---

# Cal.com Design System

## Overview

Cal.com describes itself as: “The highest-rated scheduling system that helps you grow your business and better find time.” The interface is light, built on **White (#FFFFFF)** with **Graphite (#242424)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **calSans** and **system-ui**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 8px.

Measured from [cal.com](https://cal.com/) on December 11, 2026 at 1440×900 and 390×844 from 454 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 16 roles.

- **White (#FFFFFF):** Page background, seen 29 times. Token `background`, CSS `--card`.
- **Graphite (#242424):** Primary text and headings, seen 67 times. Token `on-surface`, CSS `--color-hp-ink`.
- **Charcoal (#111111):** Headings and emphasis, seen 7 times. Token `on-surface-strong`.
- **Cool Slate (#5F6570):** Secondary text, seen 32 times. Token `on-surface-variant`, CSS `--color-hp-subtle`.
- **Cool Slate (#676B75):** Muted text and metadata, seen 14 times. Token `on-surface-muted`.
- **Snow (#FBFAF7):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`.
- **Snow (#F3F4F6):** Cards and panels, seen 11 times. Token `surface-container`, CSS `--muted`.
- **Cool Mist (#E5E7EB):** Hover and pressed fills, seen 1 time. Token `surface-container-high`, CSS `--border`.
- **Cool Mist (#DEE1E6):** Highest raised elements, seen 14 times. Token `surface-container-highest`.
- **White 6% (#FFFFFF0F):** Translucent fill for cards and controls, seen 8 times. Token `overlay`.
- **Deep Blue 6% (#0F234B0F):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Cool Mist (#E5E7EB):** Borders and dividers, seen 13 times. Token `outline`, CSS `--border`.
- **Cool Mist (#DEE1E6):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Graphite (#242424):** Primary buttons and calls to action, seen 165 times. Token `primary`, CSS `--color-hp-ink`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Orange (#CC4510):** Accent, seen 3 times. Token `secondary`.

## Typography

**calSans** and **system-ui** share the interface. Fallback stack: `calSans, calSans Fallback, system-ui, sans-serif`.

- **headline-display:** calSans 80px at weight 700, line height 1.08, tracking -0.01em (42px on mobile). Page title (h1).
- **headline-lg:** calSans 56px at weight 700, line height 1.05, tracking -0.01em (34px on mobile). Section headings (h2).
- **body-md:** calSans 14px at weight 400, line height 1.35. Body text.
- **body-lg:** calSans 24px at weight 500, line height 1.35. Lead paragraphs.
- **body-sm:** calSans 13px at weight 400, line height 1.3. Secondary and small text.
- **caption:** system-ui 11.5px at weight 400, line height 1.5. Captions and fine print.
- **label-lg:** calSans 16px at weight 400, line height 1.5. Large buttons and tabs.
- **label-md:** calSans 15px at weight 600, line height 1.38. Buttons, navigation and labels.
- **label-sm:** calSans 14px at weight 500, line height 1.5. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 64% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 14px, lg 20px, xl 60px.
- **Sections:** 128px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1320px.
- **Page margin:** 14px on each side of full-width sections.
- **Breakpoints:** 380px, 810px, 1200px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#FBFAF7 → #F3F4F6 → #E5E7EB → #DEE1E6):

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgb(229, 231, 235) 0px 0px 0px 1px inset`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(15, 35, 75, 0.07) 0px 0px 0px 1px inset`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgb(229, 231, 235) 0px -1px 0px 0px inset`

A few raised panels add a soft drop shadow: `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`.

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **sm (8px):** 224 elements.
- **md (10px):** 120 elements.
- **lg (12px):** 60 elements.
- **xl (22px):** 52 elements.
- **xs (3px):** 16 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started”):** #242424 fill, #FFFFFF text, 14px/500, 12px radius, padding 1px 14px 0px 14px, border 1px solid #242424, shadow `oklab(0.999994 0.0000455678 0.0000200868 / 0.16) 0px 1px 0px 0px inset, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`.
- **button-secondary (“Case study”):** #242424 fill, #242424 text, 16px/400, 3.35544e+07px radius, padding 0px.
- **button-outline (“NEW #1 Agentic scheduling platfo”):** #FFFFFF fill, #242424 text, 14px/500, 8px radius, padding 0px 12px 0px 3px, border 1px solid #E5E7EB.
- **button-ghost (“Products”):** transparent fill, #242424 text, 14px/500, 10px radius, padding 0px 14px.
- **card:** #FFFFFF fill, #242424 text, 14px/400, 18px radius, padding 0px, border 1px solid #E5E7EB, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`.
- **link:** transparent fill, #FFFFFF99 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #FBFAF7, #F3F4F6, #E5E7EB, #DEE1E6.
- Do keep text in 4 levels: #242424, #111111, #5F6570, #676B75.
- Do let contrast carry emphasis; primary actions use #242424 on #FFFFFF.
- Do set headlines in calSans with tight tracking (-0.01em).
- Do reuse the measured spacing steps (8px, 14px, 20px).
- Do use 8px corners on most elements; larger surfaces also use 10px, 12px and 22px.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond calSans and system-ui.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.6s.

## Motion

Interface transitions are quick: 0.15s, 0.1s, 0.2s, 0.6s.

- **Easing:** `cubic-bezier(0, 0, 0.2, 1)`, `cubic-bezier(0.19, 1, 0.22, 1)`, `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/cal.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
