---
version: alpha
name: Builder.io
description: "Dark interface measured from builder.io: Geist type, vivid cyan accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#0A0A0A"
  surface: "#0A0A0A"
  on-surface: "#AEADAC"
  on-background: "#AEADAC"
  on-surface-strong: "#FAF9F5"
  on-surface-variant: "#9C9C9C"
  on-surface-muted: "#5E5E5E"
  surface-container-low: "#0A0A0AE6"
  surface-container: "#0F0F0F"
  surface-container-high: "#1A1A1A"
  surface-container-highest: "#2E2E2E"
  outline: "#141414"
  primary: "#01C8F1"
  on-primary: "#0A0A0A"
  secondary: "#0FDFBA"
  tertiary: "#00DFF6"
typography:
  headline-display:
    fontFamily: Geist
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 46px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: 500
    letterSpacing: -0.02em
  title-lg:
    fontFamily: Geist
    fontSize: 23px
    fontWeight: 500
    letterSpacing: -0.01em
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: 400
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.01em
  body-sm:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
  caption:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: 400
  label-md:
    fontFamily: Geist
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.4
  code:
    fontFamily: Geist Mono
    fontSize: 14px
    fontWeight: 600
    letterSpacing: 0.02em
  headline-display-mobile:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -0.02em
  headline-md-mobile:
    fontFamily: Geist
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.02em
rounded:
  sm: 3px
  md: 6px
  full: 9999px
spacing:
  xs: 2px
  sm: 6px
  md: 9px
  lg: 20px
  xl: 40px
  gutter: 12px
  margin: 40px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: 9px 15px
    height: 38px
  button-primary-hover:
    backgroundColor: "{colors.tertiary}"
  button-secondary:
    textColor: "#BEF0F5"
    typography: "{typography.code}"
    rounded: 0px
    padding: 20px 40px
    height: 58px
  button-outline:
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: 9px 15px
    height: 38px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 4px 8px
  input-field:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 9px 15px
  card:
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px
  link:
    textColor: "{colors.on-surface}"
---

# Builder.io Design System

## Overview

Builder.io describes itself as: “One codebase for engineers, designers, PMs, and marketers. Everyone works from one source of truth, on brand and in code, with no handoffs to clean up.” The interface is dark, built on **Near Black (#0A0A0A)** with **Gray (#AEADAC)** text, and **Vivid Cyan (#01C8F1)** as the main accent.

Type is set in **Geist**, with **Geist Mono** for code. Headlines run large with tight negative tracking; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Controls are pill-shaped.

Measured from [builder.io](https://www.builder.io/) on November 29, 2026 at 1440×900 and 390×844 from 380 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles.

- **Near Black (#0A0A0A):** Page background, seen 11 times. Token `background`.
- **Gray (#AEADAC):** Primary text and headings, seen 100 times. Token `on-surface`.
- **Snow (#FAF9F5):** Headings and emphasis, seen 35 times. Token `on-surface-strong`.
- **Gray (#9C9C9C):** Secondary text, seen 5 times. Token `on-surface-variant`.
- **Slate (#5E5E5E):** Muted text and metadata, seen 9 times. Token `on-surface-muted`.
- **Near Black 90% (#0A0A0AE6):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Charcoal (#0F0F0F):** Cards and panels, seen 1 time. Token `surface-container`.
- **Charcoal (#1A1A1A):** Hover and pressed fills, seen 1 time. Token `surface-container-high`.
- **Graphite (#2E2E2E):** Highest raised elements, seen 1 time. Token `surface-container-highest`.
- **Charcoal (#141414):** Borders and dividers, seen 5 times. Token `outline`.
- **Vivid Cyan (#01C8F1):** Primary buttons and calls to action, seen 6 times. Token `primary`.
- **Near Black (#0A0A0A):** Text and icons on primary. Token `on-primary`.
- **Vivid Teal (#0FDFBA):** Accent in text, fills and borders, seen 5 times. Token `secondary`.
- **Vivid Cyan (#00DFF6):** Accent, seen 4 times. Token `tertiary`.

## Typography

**Geist** and **Geist Mono** (monospace) share the interface. Fallback stack: `Geist, system-ui, sans-serif`.

- **headline-display:** Geist 56px at weight 500, line height 1.05, tracking -0.02em (32px on mobile). Page title (h1).
- **headline-lg:** Geist 46px at weight 500, line height 1.1, tracking -0.02em (28px on mobile). Section headings (h2).
- **headline-md:** Geist 32px at weight 500, line height 1.15, tracking -0.02em (22px on mobile). Sub-section headings.
- **headline-sm:** Geist 28px at weight 500, tracking -0.02em. Card and feature titles.
- **title-lg:** Geist 23px at weight 500, tracking -0.01em. Small titles.
- **body-md:** Geist 16px at weight 400. Body text.
- **body-lg:** Geist 18px at weight 500, line height 1.15, tracking -0.01em. Lead paragraphs.
- **body-sm:** Geist 14px at weight 400, line height 1.4. Secondary and small text.
- **caption:** Geist 12px at weight 400. Captions and fine print.
- **label-md:** Geist 15px at weight 500, line height 1.4. Buttons, navigation and labels.
- **code:** Geist Mono 14px at weight 600, tracking 0.02em, uppercase. Code and technical values.

## Layout

Spacing does not follow a strict grid: 41% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 6px, md 9px, lg 20px, xl 40px.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Page margin:** 40px on each side of full-width sections.
- **Breakpoints:** 640px, 768px, 800px, 899px, 900px, 1049px, 1099px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps (#0A0A0AE6 → #0F0F0F → #1A1A1A → #2E2E2E) and hairline rings:

- `rgb(1, 200, 241) 0px -2px 0px 0px inset`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **md (6px):** 88 elements.
- **full (9999px):** 24 elements.
- **sm (3px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“START BUILDING”):** #01C8F1 fill, #0A0A0A text, 14px/600, 6px radius, padding 9px 15px, border 1px solid #00DFF6.
- **button-primary-hover:** background #00DFF6, text #0A0A0A on hover.
- **button-secondary (“ENGINEERS”):** transparent fill, #BEF0F5 text, 14px/600, padding 20px 40px, shadow `rgb(1, 200, 241) 0px -2px 0px 0px inset`.
- **button-outline (“CONTACT SALES”):** transparent fill, #FAF9F5 text, 14px/600, 6px radius, padding 9px 15px, border 1px solid #5E5E5E.
- **button-ghost (“Platform”):** transparent fill, #AEADAC text, 15px/500, 6px radius, padding 4px 8px.
- **input-field (“Enter your email”):** #1A1A1A fill, #FAF9F5 text, 14px/400, 6px radius, padding 9px 15px.
- **card:** transparent fill, #FAF9F5 text, 16px/400, 6px radius, padding 0px, border 1px solid #5E5E5E.
- **link:** transparent fill, #AEADAC text, padding 0px.

## Do's and Don'ts

- Do use #0A0A0A for the page and lift surfaces in small steps: #0A0A0AE6, #0F0F0F, #1A1A1A, #2E2E2E.
- Do keep text in 4 levels: #AEADAC, #FAF9F5, #9C9C9C, #5E5E5E.
- Do reserve #01C8F1 for primary actions and key highlights.
- Do set headlines in Geist with tight tracking (-0.02em).
- Do reuse the measured spacing steps (6px, 9px, 20px).
- Do make buttons and chips fully rounded (9999px); most other elements use 6px corners.
- Don't use #5E5E5E for body text; it reaches 3.05:1 on #0A0A0A. Keep it for large text or metadata.
- Don't add drop shadows for depth; use hairline rings and tonal surfaces.
- Don't introduce new font families beyond Geist and Geist Mono.
- Don't use #01C8F1 for large backgrounds or body text.
- Don't make interface transitions slower than 0.36s.

## Motion

Interface transitions are quick: 0.15s, 0.2s, 0.35s, 0.36s. Longer ambient animations run 0.8s, 6s.

- **Easing:** `ease`, `ease-out`, `ease-in-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/builder.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
