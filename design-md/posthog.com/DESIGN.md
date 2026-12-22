---
version: alpha
name: PostHog
description: "Light interface measured from posthog.com: RoundHog type, purple accents, tonal surfaces and 4px corners."
colors:
  background: "#EEEFE9"
  surface: "#EEEFE9"
  on-surface: "#374151"
  on-background: "#374151"
  on-surface-strong: "#111111"
  on-surface-variant: "#111827"
  on-surface-muted: "#65675E"
  surface-container-low: "#E5E7E0"
  surface-container: "#FDFDF8"
  surface-container-high: "#FFFFFF"
  overlay: "#EB9D2A1A"
  overlay-strong: "#2F80FA1A"
  outline: "#BFC1B7"
  outline-variant: "#D2D3CC"
  primary: "#B62AD9"
  on-primary: "#FFFFFF"
  secondary: "#CD8407"
  tertiary: "#EB9D2A"
  warning: "#B17816"
typography:
  headline-display:
    fontFamily: RoundHog
    fontSize: 36px
    fontWeight: 800
    lineHeight: 1.11
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: RoundHog
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.33
    letterSpacing: -0.025em
  body-md:
    fontFamily: RoundHog
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: RoundHog
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.56
    letterSpacing: -0.025em
  body-sm:
    fontFamily: RoundHog
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  caption:
    fontFamily: RoundHog
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: RoundHog
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.78
  label-md:
    fontFamily: RoundHog
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-sm:
    fontFamily: RoundHog
    fontSize: 15.5px
    fontWeight: 600
    lineHeight: 1.38
  code:
    fontFamily: Source Code Pro
    fontSize: 15.5px
    fontWeight: 500
    lineHeight: 1.55
  headline-display-mobile:
    fontFamily: RoundHog
    fontSize: 30px
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: -0.025em
rounded:
  sm: 2px
  md: 4px
  lg: 6px
  xl: 8px
  full: 9999px
spacing:
  xs: 2px
  sm: 6px
  md: 12px
  lg: 32px
  xl: 44px
  gutter: 12px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 10px 12px
    height: 40px
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "#000000"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 0px
    height: 32px
  button-tertiary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.xl}"
    padding: 0px
    height: 47px
  button-ghost:
    textColor: "#23251D"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    padding: 2px 8px
  card:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-sm}"
    rounded: 0px
    padding: 28px 32px
  link:
    textColor: "{colors.on-surface}"
---

# PostHog Design System

## Overview

PostHog describes itself as: “PostHog automatically diagnoses problems, fixes bugs, and generates pull requests – all without you having to prompt it.” The interface is light, built on **Warm Mist (#EEEFE9)** with **Dark Blue (#374151)** text, and **Purple (#B62AD9)** as the main accent.

Type is set in **RoundHog**, with **Source Code Pro** for code. Headlines run large with tight negative tracking; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 4px.

Measured from [posthog.com](https://posthog.com/) on December 22, 2026 at 1440×900 and 390×844 from 426 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 17 roles.

- **Warm Mist (#EEEFE9):** Page background, seen 1 time. Token `background`.
- **Dark Blue (#374151):** Primary text and headings, seen 39 times. Token `on-surface`.
- **Charcoal (#111111):** Headings and emphasis, seen 9 times. Token `on-surface-strong`.
- **Deep Blue (#111827):** Secondary text, seen 16 times. Token `on-surface-variant`.
- **Slate (#65675E):** Muted text and metadata, seen 7 times. Token `on-surface-muted`.
- **Mist (#E5E7E0):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **Snow (#FDFDF8):** Cards and panels, seen 3 times. Token `surface-container`.
- **White (#FFFFFF):** Hover and pressed fills, seen 4 times. Token `surface-container-high`, CSS `--tw-ring-offset-color`.
- **Vivid Orange 10% (#EB9D2A1A):** Translucent fill for cards and controls, seen 5 times. Token `overlay`.
- **Vivid Blue 10% (#2F80FA1A):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Silver (#BFC1B7):** Borders and dividers, seen 18 times. Token `outline`.
- **Warm Silver (#D2D3CC):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Purple (#B62AD9):** Brand color on large areas, seen 1 time. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Orange (#CD8407):** Secondary buttons, seen 3 times. Token `secondary`.
- **Vivid Orange (#EB9D2A):** Secondary buttons, seen 3 times. Token `tertiary`.
- **Orange (#B17816):** Warnings and highlights, seen 7 times. Token `warning`.

## Typography

**RoundHog** and **Source Code Pro** (monospace) share the interface. Fallback stack: `RoundHog, sans-serif`. Other loaded fonts: Reenie Beanie.

- **headline-display:** RoundHog 36px at weight 800, line height 1.11, tracking -0.025em (30px on mobile). Page title (h1).
- **headline-lg:** RoundHog 30px at weight 700, line height 1.33, tracking -0.025em. Section headings (h2).
- **body-md:** RoundHog 16px at weight 400, line height 1.5. Body text.
- **body-lg:** RoundHog 18px at weight 600, line height 1.56, tracking -0.025em. Lead paragraphs.
- **body-sm:** RoundHog 14px at weight 400, line height 1.43. Secondary and small text.
- **caption:** RoundHog 13px at weight 400, line height 1.5. Captions and fine print.
- **label-lg:** RoundHog 18px at weight 500, line height 1.78. Large buttons and tabs.
- **label-md:** RoundHog 16px at weight 500, line height 1.5. Buttons, navigation and labels.
- **label-sm:** RoundHog 15.5px at weight 600, line height 1.38. Small labels and badges.
- **code:** Source Code Pro 15.5px at weight 500, line height 1.55. Code and technical values.

## Layout

Spacing does not follow a strict grid: 48% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 6px, md 12px, lg 32px, xl 44px.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Breakpoints:** 1px, 425px, 482px, 640px, 767px, 768px, 800px, 900px, 1024px, 1160px, 1280px, 1536px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.25) 0px 25px 50px -12px`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 4px 6px -1px, rgba(0, 0, 0, 0.1) 0px 2px 4px -2px`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.25) 0px 1px 0px 0px, rgba(0, 0, 0, 0.08) 0px 1px 2px -1px`

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **md (4px):** 100 elements.
- **sm (2px):** 60 elements.
- **lg (6px):** 30 elements.
- **xl (8px):** 20 elements.
- **full (9999px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Ask PostHog anything”):** #B62AD9 fill, #FFFFFF text, 14px/600, 6px 6px 0px 0px radius, padding 10px 12px.
- **button-secondary (“Get started – free”):** #CD8407 fill, #000000 text, 16px/400, 6px radius, padding 0px, border 1px solid #B17816.
- **button-tertiary (“Install with AI”):** #EB9D2A fill, #111111 text, 18px/500, 8px radius, padding 0px, border 1px solid #B17816.
- **button-ghost (“Products”):** transparent fill, #23251D text, 13px/500, 4px radius, padding 2px 8px.
- **card:** #FFFFFF fill, #111111 text, 14px/500, padding 28px 32px.
- **link:** transparent fill, #374151 text, padding 0px.

## Do's and Don'ts

- Do use #EEEFE9 for the page and lift surfaces in small steps: #E5E7E0, #FDFDF8, #FFFFFF.
- Do keep text in 4 levels: #374151, #111111, #111827, #65675E.
- Do use #B62AD9 as the brand accent: header, logo and key highlights.
- Do set headlines in RoundHog with tight tracking (-0.025em).
- Do reuse the measured spacing steps (6px, 12px, 32px).
- Do use 4px corners on most elements; larger surfaces also use 2px, 6px and 8px.
- Don't introduce new font families beyond RoundHog and Source Code Pro.
- Don't use #B62AD9 for large backgrounds or body text.
- Don't make interface transitions slower than 0.28s.

## Motion

Interface transitions are quick: 0.15s, 0.2s, 0.28s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0, 0, 0.2, 1)`, `cubic-bezier(0.22, 1, 0.36, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/posthog.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
