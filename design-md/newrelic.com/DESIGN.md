---
version: alpha
name: New Relic
description: "Light interface measured from newrelic.com: Mona Sans type with Inter, vivid teal accents, tonal surfaces and 32px corners."
colors:
  background: "#F1F0E4"
  surface: "#F1F0E4"
  on-surface: "#080F11"
  on-background: "#080F11"
  on-surface-variant: "#898E91"
  surface-container-low: "#E5E4D8"
  overlay: "#080F1114"
  overlay-strong: "#F1F0E40D"
  outline: "#FFFFFF1A"
  outline-variant: "#F1F0E466"
  primary: "#1CE783"
  on-primary: "#080F11"
  secondary: "#FF7F4D"
typography:
  headline-display:
    fontFamily: Mona Sans
    fontSize: 132px
    fontWeight: 864
    lineHeight: 0.82
    letterSpacing: -0.03em
  body-md:
    fontFamily: Inter
    fontSize: 21px
    fontWeight: 600
    lineHeight: 1.14
    letterSpacing: -0.048em
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.036em
  label-md:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.33
    letterSpacing: -0.028em
  label-sm:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.027em
  code:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.39
    letterSpacing: 0.077em
  headline-display-mobile:
    fontFamily: Mona Sans
    fontSize: 60px
    fontWeight: 864
    lineHeight: 0.8
    letterSpacing: -0.029em
rounded:
  sm: 4px
  md: 32px
  lg: 36px
  xl: 40px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 36px
  gutter: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: 31px
    height: 64px
  button-primary-hover:
    backgroundColor: "#AAF2CE"
  button-secondary:
    backgroundColor: "#000000"
    textColor: "{colors.surface-container-low}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 22px 64px
    height: 64px
  button-outline:
    backgroundColor: "{colors.overlay}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: 31px
    height: 64px
  button-ghost:
    textColor: "{colors.surface-container-low}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.lg}"
    padding: 31px
  link:
    textColor: "{colors.background}"
---

# New Relic Design System

## Overview

New Relic describes itself as: “New Relic is an AI-powered observability platform that correlates your telemetry across your entire stack, so you can isolate the root cause and reduce MTTR.” The interface is light, built on **Warm Mist (#F1F0E4)** with **Cool Charcoal (#080F11)** text, and **Vivid Teal (#1CE783)** as the main accent.

Type is set in **Mona Sans** and **Inter**, with **Geist Mono** for code. Headlines run large with tight negative tracking; body text is 21px. Depth comes from soft drop shadows. Corners are mostly 32px.

Measured from [newrelic.com](https://newrelic.com/) on November 29, 2026 at 1440×900 and 390×844 from 370 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **Warm Mist (#F1F0E4):** Page background. Token `background`.
- **Cool Charcoal (#080F11):** Primary text and headings, seen 26 times. Token `on-surface`.
- **Cool Gray (#898E91):** Secondary text, seen 11 times. Token `on-surface-variant`.
- **Warm Silver (#E5E4D8):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Cool Charcoal 8% (#080F1114):** Translucent fill for cards and controls, seen 3 times. Token `overlay`.
- **Warm Mist 5% (#F1F0E40D):** Stronger translucent fill, seen 2 times. Token `overlay-strong`.
- **White 10% (#FFFFFF1A):** Borders and dividers, seen 2 times. Token `outline`.
- **Warm Mist 40% (#F1F0E466):** Secondary dividers, seen 2 times. Token `outline-variant`.
- **Vivid Teal (#1CE783):** Primary buttons and calls to action, seen 7 times. Token `primary`, CSS `--osano-button-background-color`.
- **Cool Charcoal (#080F11):** Text and icons on primary. Token `on-primary`.
- **Orange (#FF7F4D):** Accent in text, fills and borders, seen 2 times. Token `secondary`.

## Typography

**Mona Sans**, **Inter** and **Geist Mono** (monospace) share the interface. Fallback stack: `Mona Sans, -apple-system, BlinkMacSystemFont, Segoe UI`.

- **headline-display:** Mona Sans 132px at weight 864, line height 0.82, tracking -0.03em, uppercase (60px on mobile). Page title (h1).
- **body-md:** Inter 21px at weight 600, line height 1.14, tracking -0.048em. Body text.
- **body-sm:** Inter 14px at weight 400, line height 1.5, tracking -0.036em. Secondary and small text.
- **label-md:** Inter 18px at weight 500, line height 1.33, tracking -0.028em. Buttons, navigation and labels.
- **label-sm:** Inter 15px at weight 500, line height 1.2, tracking -0.027em. Small labels and badges.
- **code:** Geist Mono 13px at weight 500, line height 1.39, tracking 0.077em. Code and technical values.

## Layout

Spacing does not follow a strict grid: 66% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 16px, lg 32px, xl 36px.
- **Gaps:** 32px is the most common gap in flex and grid layouts.
- **Breakpoints:** 376px, 768px, 991px, 1200px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(29, 37, 44, 0.24) 0px 8px 24px -12px`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.25) 0px 4px 16px -16px`

## Shapes

Most elements use 32px corners. Measured radii, most used first:

- **md (32px):** 112 elements.
- **lg (36px):** 44 elements.
- **full (9999px):** 44 elements.
- **sm (4px):** 10 elements.
- **xl (40px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get Started Free”):** #1CE783 fill, #080F11 text, 18px/500, 36px radius, padding 31px, border 1px solid #080F11.
- **button-primary-hover:** background #AAF2CE, text #080F11 on hover.
- **button-secondary (“APM”):** #000000 fill, #E5E4D8 text, 18px/500, 9999px 9999px 0px 0px radius, padding 22px 64px.
- **button-outline (“Get Demo”):** #080F1114 fill, #080F11 text, 18px/500, 36px radius, padding 31px, border 1px solid #080F118C.
- **button-ghost (“Customers”):** transparent fill, #E5E4D8 text, 15px/500, 36px radius, padding 31px.
- **link:** transparent fill, #F1F0E4 text, padding 0px.

## Do's and Don'ts

- Do use #F1F0E4 for the page and lift surfaces in small steps: #E5E4D8.
- Do keep text in 2 levels: #080F11, #898E91.
- Do reserve #1CE783 for primary actions and key highlights.
- Do set headlines in Mona Sans with tight tracking (-0.03em).
- Do reuse the measured spacing steps (8px, 16px, 32px).
- Do use 32px corners on most elements; larger surfaces also use 36px, 4px and 40px.
- Don't use #898E91 for body text; it reaches 2.89:1 on #F1F0E4. Keep it for large text or metadata.
- Don't introduce new font families beyond Mona Sans, Inter and Geist Mono.
- Don't use #1CE783 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.175s, 0.3s, 0.2s, 0.15s.

- **Easing:** `ease-in-out`, `ease`, `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/newrelic.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
