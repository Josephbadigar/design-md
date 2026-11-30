---
version: alpha
name: Render
description: "Light interface measured from render.com: PPNeueMontreal type, vivid violet accents, tonal surfaces and 2px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#0D0D0D"
  on-background: "#0D0D0D"
  on-surface-variant: "#4D4D4D"
  surface-container-low: "#EDE7FE"
  overlay: "#FFFFFF94"
  overlay-strong: "#0B7D551F"
  outline: "#0D0D0D1A"
  outline-variant: "#E3E3E3"
  primary: "#6C35F5"
  on-primary: "#FFFFFF"
  secondary: "#581CCB"
  success: "#0B7D55"
typography:
  headline-display:
    fontFamily: PPNeueMontreal
    fontSize: 80px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: PPNeueMontreal
    fontSize: 64px
    fontWeight: 500
    lineHeight: 1.06
    letterSpacing: -0.03em
  headline-md:
    fontFamily: PPNeueMontreal
    fontSize: 48px
    fontWeight: 500
    lineHeight: 1.08
    letterSpacing: -0.025em
  headline-sm:
    fontFamily: PPNeueMontreal
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -0.025em
  title-lg:
    fontFamily: PPNeueMontreal
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.13
    letterSpacing: -0.02em
  body-md:
    fontFamily: PPNeueMontreal
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: PPNeueMontreal
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.44
    letterSpacing: 0.005em
  body-sm:
    fontFamily: PPNeueMontreal
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.02em
  label-md:
    fontFamily: PPNeueMontreal
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0.01em
  label-sm:
    fontFamily: PPNeueMontreal
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  code:
    fontFamily: PPNeueMontrealMono
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.67
  headline-display-mobile:
    fontFamily: PPNeueMontreal
    fontSize: 44px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.03em
  headline-lg-mobile:
    fontFamily: PPNeueMontreal
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.07
    letterSpacing: -0.03em
rounded:
  md: 2px
spacing:
  xs: 4px
  sm: 6.4px
  md: 16px
  lg: 20.8px
  xl: 44.8px
  gutter: 8px
  section: 64px
  margin: 32px
  container: 1440px
components:
  button-primary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.md}"
    padding: 0px 12px
    height: 36px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.md}"
    padding: 0px 12px
    height: 36px
  button-outline-hover:
    textColor: "{colors.on-primary}"
  button-ghost:
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px 6px
  link:
    textColor: "#6B6B6B"
---

# Render Design System

## Overview

Render describes itself as: “Deploy and scale any app or agent from your first user to your billionth. Build faster on intuitive cloud infrastructure for the modern web.” The interface is light, built on **White (#FFFFFF)** with **Charcoal (#0D0D0D)** text, and **Vivid Violet (#6C35F5)** as the main accent.

Type is set in **PPNeueMontreal**, with **PPNeueMontrealMono** for code. Headlines run large with tight negative tracking; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 2px.

Measured from [render.com](https://render.com/) on November 30, 2026 at 1440×900 and 390×844 from 424 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles, plus gradient stops #7E64FB, #E96770, #5C3031.

- **White (#FFFFFF):** Page background, seen 7 times. Token `background`, CSS `--osano-toggle-on-thumb-color`.
- **Charcoal (#0D0D0D):** Primary text and headings, seen 80 times. Token `on-surface`.
- **Slate (#4D4D4D):** Secondary text, seen 8 times. Token `on-surface-variant`, CSS `--color-text-secondary`.
- **Pale Violet (#EDE7FE):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **White 58% (#FFFFFF94):** Translucent fill for cards and controls, seen 52 times. Token `overlay`.
- **Dark Teal 12% (#0B7D551F):** Stronger translucent fill, seen 5 times. Token `overlay-strong`.
- **Charcoal 10% (#0D0D0D1A):** Borders and dividers, seen 52 times. Token `outline`.
- **Mist (#E3E3E3):** Secondary dividers, seen 4 times. Token `outline-variant`.
- **Vivid Violet (#6C35F5):** Brand accent (CSS variable), seen 3 times. Token `primary`, CSS `--color-product-accent`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Violet (#581CCB):** Accent in text, fills and borders, seen 22 times. Token `secondary`.
- **Dark Teal (#0B7D55):** Success and positive states, seen 5 times. Token `success`.

## Typography

**PPNeueMontreal** and **PPNeueMontrealMono** (monospace) share the interface. Fallback stack: `PPNeueMontreal, PPNeueMontreal Fallback, sans-serif`.

- **headline-display:** PPNeueMontreal 80px at weight 500, line height 1, tracking -0.03em (44px on mobile). Page title (h1).
- **headline-lg:** PPNeueMontreal 64px at weight 500, line height 1.06, tracking -0.03em (40px on mobile). Section headings (h2).
- **headline-md:** PPNeueMontreal 48px at weight 500, line height 1.08, tracking -0.025em. Sub-section headings.
- **headline-sm:** PPNeueMontreal 40px at weight 500, line height 1.1, tracking -0.025em. Card and feature titles.
- **title-lg:** PPNeueMontreal 32px at weight 500, line height 1.13, tracking -0.02em. Small titles.
- **body-md:** PPNeueMontreal 16px at weight 400, line height 1.5. Body text.
- **body-lg:** PPNeueMontreal 18px at weight 400, line height 1.44, tracking 0.005em. Lead paragraphs.
- **body-sm:** PPNeueMontreal 12px at weight 400, line height 1.5, tracking 0.02em. Secondary and small text.
- **label-md:** PPNeueMontreal 16px at weight 500, line height 1.5, tracking 0.01em. Buttons, navigation and labels.
- **label-sm:** PPNeueMontreal 14px at weight 500, line height 1.43. Small labels and badges.
- **code:** PPNeueMontrealMono 12px at weight 400, line height 1.67. Code and technical values.

## Layout

Spacing does not follow a strict grid: 39% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 6.4px, md 16px, lg 20.8px, xl 44.8px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1440px.
- **Page margin:** 32px on each side of full-width sections.
- **Breakpoints:** 376px, 420px, 600px, 640px, 768px, 1024px, 1180px, 1200px, 1440px, 1522px, 1600px, 1760px, 1920px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps (#EDE7FE) and hairline rings:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgb(227, 227, 227) 0px 0px 0px 1px inset`
- `color(srgb 0.423529 0.207843 0.960784 / 0.34) 0px 0px 0px 1px inset`

## Shapes

Most elements use 2px corners. Measured radii, most used first:

- **md (2px):** 316 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started”):** #0D0D0D fill, #FFFFFF text, 14px/500, 2px radius, padding 0px 12px.
- **button-outline (“Sign in”):** #FFFFFF fill, #0D0D0D text, 14px/500, 2px radius, padding 0px 12px, border 1px solid #0D0D0D.
- **button-outline-hover:** background #FFFFFF, text #FFFFFF on hover.
- **button-ghost (“Learn more”):** transparent fill, #581CCB text, 12px/400, 2px radius, padding 0px 6px, border 1px solid #581CCB.
- **link:** transparent fill, #6B6B6B text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #EDE7FE.
- Do keep text in 2 levels: #0D0D0D, #4D4D4D.
- Do use #6C35F5 as the brand accent: header, logo and key highlights.
- Do set headlines in PPNeueMontreal with tight tracking (-0.03em).
- Do reuse the measured spacing steps (6.4px, 16px, 20.8px).
- Do use 2px corners on most elements.
- Don't add drop shadows for depth; use hairline rings and tonal surfaces.
- Don't introduce new font families beyond PPNeueMontreal and PPNeueMontrealMono.
- Don't use #6C35F5 for large backgrounds or body text.
- Don't make interface transitions slower than 0.36s.

## Motion

Interface transitions are quick: 0.15s, 0.36s, 0.3s. Longer ambient animations run 0.7s, 1.1s, 0.9s.

- **Easing:** `cubic-bezier(0.16, 1, 0.3, 1)`, `cubic-bezier(0.3, 0.1, 0.25, 1)`, `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/render.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
