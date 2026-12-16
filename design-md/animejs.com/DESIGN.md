---
version: alpha
name: Anime.js
description: "Dark interface measured from animejs.com: DIN type, vivid red accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#151514"
  surface: "#151514"
  on-surface: "#9C9A99"
  on-background: "#9C9A99"
  on-surface-strong: "#D3D1CF"
  on-surface-variant: "#908E8D"
  on-surface-muted: "#615F5E"
  surface-container-low: "#1D1C1B"
  surface-container: "#222120"
  surface-container-high: "#2D2C2B"
  outline: "#222120"
  outline-variant: "#4B4948"
  primary: "#EE4948"
  on-primary: "#9C9A99"
  secondary: "#ED9D2B"
  tertiary: "#EDD22E"
typography:
  headline-display:
    fontFamily: DIN
    fontSize: 56px
    fontWeight: 700
    lineHeight: 0.86
  body-md:
    fontFamily: DIN
    fontSize: 16px
    fontWeight: 400
  body-lg:
    fontFamily: DIN
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
  body-sm:
    fontFamily: DIN
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.25
  label-md:
    fontFamily: DIN
    fontSize: 16px
    fontWeight: 500
  label-sm:
    fontFamily: DIN
    fontSize: 12px
    fontWeight: 600
    letterSpacing: 0.01em
  code:
    fontFamily: Mono
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0.01em
rounded:
  sm: 4px
  md: 12px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 28px
  xl: 64px
  gutter: 16px
  margin: 64px
  container: 1500px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 12px
    height: 70px
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 12px
    height: 70px
  button-tertiary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 12px
    height: 70px
  button-ghost:
    typography: "{typography.label-sm}"
    rounded: 0px
    padding: 0px
  card:
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 12px
  link:
    textColor: "{colors.on-surface}"
---

# Anime.js Design System

## Overview

Anime.js describes itself as: “A fast, multipurpose and lightweight JavaScript animation library” The interface is dark, built on **Charcoal (#151514)** with **Gray (#9C9A99)** text, and **Vivid Red (#EE4948)** as the main accent.

Type is set in **DIN**, with **Mono** for code. Headlines run large; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Controls are pill-shaped.

Measured from [animejs.com](https://animejs.com/) on December 15, 2026 at 1440×900 and 390×844 from 394 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles, plus gradient stops #FF4B4B, #FF7D36, #FFA828, #FFE22A.

- **Charcoal (#151514):** Page background, seen 1 time. Token `background`.
- **Gray (#9C9A99):** Primary text and headings, seen 64 times. Token `on-surface`.
- **Silver (#D3D1CF):** Headings and emphasis, seen 16 times. Token `on-surface-strong`, CSS `--hex-fg-2`.
- **Gray (#908E8D):** Secondary text, seen 21 times. Token `on-surface-variant`.
- **Slate (#615F5E):** Muted text and metadata, seen 7 times. Token `on-surface-muted`.
- **Charcoal (#1D1C1B):** Raised areas one step from the page, seen 4 times. Token `surface-container-low`.
- **Charcoal (#222120):** Cards and panels, seen 13 times. Token `surface-container`, CSS `--hex-bg-7`.
- **Graphite (#2D2C2B):** Hover and pressed fills, seen 2 times. Token `surface-container-high`, CSS `--hex-bg-5`.
- **Charcoal (#222120):** Borders and dividers, seen 12 times. Token `outline`, CSS `--hex-bg-7`.
- **Graphite (#4B4948):** Secondary dividers, seen 2 times. Token `outline-variant`.
- **Vivid Red (#EE4948):** Primary buttons and calls to action, seen 2 times. Token `primary`.
- **Gray (#9C9A99):** Text and icons on primary. Token `on-primary`.
- **Vivid Orange (#ED9D2B):** Secondary buttons, seen 2 times. Token `secondary`.
- **Vivid Amber (#EDD22E):** Secondary buttons, seen 2 times. Token `tertiary`, CSS `--hex-yellow-2`.

## Typography

**DIN** and **Mono** (monospace) share the interface. Fallback stack: `DIN, Helvetica Neue, Helvetica, Arial`.

- **headline-display:** DIN 56px at weight 700, line height 0.86. Page title (h1).
- **body-md:** DIN 16px at weight 400. Body text.
- **body-lg:** DIN 20px at weight 600, line height 1.25. Lead paragraphs.
- **body-sm:** DIN 12px at weight 400, line height 1.25. Secondary and small text.
- **label-md:** DIN 16px at weight 500. Buttons, navigation and labels.
- **label-sm:** DIN 12px at weight 600, tracking 0.01em, uppercase. Small labels and badges.
- **code:** Mono 12px at weight 600, line height 1.5, tracking 0.01em, uppercase. Code and technical values.

## Layout

Spacing is mostly on a 4px grid (89% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 12px, lg 28px, xl 64px.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1500px.
- **Page margin:** 64px on each side of full-width sections.
- **Breakpoints:** 699px, 899px, 900px, 1199px, 1200px, 1500px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps (#1D1C1B → #222120 → #2D2C2B) and hairline rings:

- `oklab(0.271622 0.000967598 0.00233544) 0px 0px 0px 1px`
- `oklab(0.293851 0.00097947 0.00236274) 1px 0px 0px 0px inset`
- `rgb(29, 28, 27) 0px 0px 0px 1440px`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 68 elements.
- **md (12px):** 54 elements.
- **sm (4px):** 42 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Getting started ENGINE”):** #EE4948 fill, #9C9A99 text, 16px/400, padding 12px.
- **button-secondary (“Animation ENGINE”):** #ED9D2B fill, #9C9A99 text, 16px/400, padding 12px.
- **button-tertiary (“Timeline ENGINE”):** #EDD22E fill, #9C9A99 text, 16px/400, padding 12px.
- **button-ghost (“Search”):** transparent fill, 12px/600, padding 0px.
- **card:** transparent fill, 16px/400, 12px radius, padding 12px, shadow `oklab(0.271622 0.000967598 0.00233544) 0px 0px 0px 1px`.
- **link:** transparent fill, #9C9A99 text, padding 0px.

## Do's and Don'ts

- Do use #151514 for the page and lift surfaces in small steps: #1D1C1B, #222120, #2D2C2B.
- Do keep text in 4 levels: #9C9A99, #D3D1CF, #908E8D, #615F5E.
- Do reserve #EE4948 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 12px, 28px).
- Do make buttons and chips fully rounded (9999px); most other elements use 12px corners.
- Don't use #615F5E for body text; it reaches 2.88:1 on #151514. Keep it for large text or metadata.
- Don't add drop shadows for depth; use hairline rings and tonal surfaces.
- Don't introduce new font families beyond DIN and Mono.
- Don't use #EE4948 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.125s, 0.3s.

- **Easing:** `ease-out`, `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/animejs.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
