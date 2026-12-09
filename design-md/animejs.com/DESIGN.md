---
version: alpha
name: Anime.js
description: "Dark interface measured from animejs.com: DIN type, vivid amber accents, tonal surfaces and 4px corners."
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
  outline: "#4B4948"
  primary: "#EDD22E"
  on-primary: "#000000"
  secondary: "#EE4948"
  tertiary: "#ED9D2B"
typography:
  headline-display:
    fontFamily: DIN
    fontSize: 64px
    fontWeight: 700
    lineHeight: 0.86
  headline-lg:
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
  headline-display-mobile:
    fontFamily: DIN
    fontSize: 40px
    fontWeight: 700
    lineHeight: 0.86
rounded:
  sm: 4px
  md: 12px
spacing:
  base: 4px
  xs: 4px
  md: 12px
  lg: 32px
  xl: 64px
  gutter: 16px
  margin: 24px
  container: 1500px
components:
  button-outline:
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 0px 12px
    height: 32px
  button-outline-hover:
    textColor: "#F6F4F2"
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 0px 12px
    height: 32px
  button-ghost-hover:
    textColor: "{colors.on-surface-strong}"
  card:
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 32px
  link:
    textColor: "{colors.on-surface}"
---

# Anime.js Design System

## Overview

Anime.js describes itself as: “A fast, multipurpose and lightweight JavaScript animation library” The interface is dark, built on **Charcoal (#151514)** with **Gray (#9C9A99)** text, and **Vivid Amber (#EDD22E)** as the main accent.

Type is set in **DIN**, with **Mono** for code. Headlines run large; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 4px.

Measured from [animejs.com](https://animejs.com/) on December 9, 2026 at 1440×900 and 390×844 from 207 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 13 roles, plus gradient stops #FF4B4B, #FF7D36, #FFA828, #FFE22A.

- **Charcoal (#151514):** Page background, seen 1 time. Token `background`.
- **Gray (#9C9A99):** Primary text and headings, seen 23 times. Token `on-surface`.
- **Silver (#D3D1CF):** Headings and emphasis, seen 7 times. Token `on-surface-strong`, CSS `--hex-fg-2`.
- **Gray (#908E8D):** Secondary text, seen 9 times. Token `on-surface-variant`.
- **Slate (#615F5E):** Muted text and metadata, seen 7 times. Token `on-surface-muted`.
- **Charcoal (#1D1C1B):** Raised areas one step from the page, seen 4 times. Token `surface-container-low`.
- **Charcoal (#222120):** Cards and panels, seen 2 times. Token `surface-container`, CSS `--hex-bg-7`.
- **Graphite (#2D2C2B):** Hover and pressed fills, seen 1 time. Token `surface-container-high`, CSS `--hex-bg-5`.
- **Graphite (#4B4948):** Borders and dividers, seen 2 times. Token `outline`.
- **Vivid Amber (#EDD22E):** Primary buttons and calls to action. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Vivid Red (#EE4948):** Secondary buttons. Token `secondary`.
- **Vivid Orange (#ED9D2B):** Secondary buttons. Token `tertiary`.

## Typography

**DIN** and **Mono** (monospace) share the interface. Fallback stack: `DIN, Helvetica Neue, Helvetica, Arial`.

- **headline-display:** DIN 64px at weight 700, line height 0.86 (40px on mobile). Page title (h1).
- **headline-lg:** DIN 56px at weight 700, line height 0.86. Section headings (h2).
- **body-md:** DIN 16px at weight 400. Body text.
- **body-lg:** DIN 20px at weight 600, line height 1.25. Lead paragraphs.
- **body-sm:** DIN 12px at weight 400, line height 1.25. Secondary and small text.
- **label-md:** DIN 16px at weight 500. Buttons, navigation and labels.
- **label-sm:** DIN 12px at weight 600, tracking 0.01em, uppercase. Small labels and badges.
- **code:** Mono 12px at weight 600, line height 1.5, tracking 0.01em, uppercase. Code and technical values.

## Layout

Spacing follows a 4px grid: 92% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, md 12px, lg 32px, xl 64px.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1500px.
- **Page margin:** 24px on each side of full-width sections.
- **Breakpoints:** 699px, 899px, 900px, 1199px, 1200px, 1500px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps (#1D1C1B → #222120 → #2D2C2B) and hairline rings:

- `oklab(0.271622 0.000967598 0.00233544) 0px 0px 0px 1px`
- `rgb(29, 28, 27) 0px 0px 0px 1440px`

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **sm (4px):** 42 elements.
- **md (12px):** 10 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“YOUR LOGO HERE”):** transparent fill, #D3D1CF text, 12px/600, 4px radius, padding 0px 12px, border 1px dashed #615F5E.
- **button-outline-hover:** background #00000000, text #F6F4F2 on hover.
- **button-ghost (“LEARN MORE”):** transparent fill, #9C9A99 text, 12px/600, 4px radius, padding 0px 12px, border 1px solid #4B4948.
- **button-ghost-hover:** background #00000000, text #D3D1CF on hover.
- **card:** transparent fill, 16px/400, 12px radius, padding 32px, shadow `oklab(0.271622 0.000967598 0.00233544) 0px 0px 0px 1px`.
- **link:** transparent fill, #9C9A99 text, padding 0px.

## Do's and Don'ts

- Do use #151514 for the page and lift surfaces in small steps: #1D1C1B, #222120, #2D2C2B.
- Do keep text in 4 levels: #9C9A99, #D3D1CF, #908E8D, #615F5E.
- Do reserve #EDD22E for primary actions and key highlights.
- Do keep spacing on the 4px grid.
- Do use 4px corners on most elements; larger surfaces also use 12px.
- Don't use #615F5E for body text; it reaches 2.88:1 on #151514. Keep it for large text or metadata.
- Don't add drop shadows for depth; use hairline rings and tonal surfaces.
- Don't introduce new font families beyond DIN and Mono.
- Don't use #EDD22E for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.125s, 0.3s.

- **Easing:** `ease-out`, `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/animejs.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
