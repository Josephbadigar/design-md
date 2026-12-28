---
version: alpha
name: Coinbase
description: "Dark monochrome interface measured from coinbase.com: CoinbaseDisplay type with CoinbaseSans, flat surfaces and pill-shaped controls."
colors:
  background: "#0052FF"
  surface: "#0052FF"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#0A0B0D"
  on-surface-muted: "#8A919E"
  outline: "#8A919E33"
  outline-variant: "#5B616EA8"
  primary: "#EEF0F3"
  on-primary: "#0A0B0D"
  secondary: "#11206B"
typography:
  headline-display:
    fontFamily: CoinbaseDisplay
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: CoinbaseDisplay
    fontSize: 52px
    fontWeight: 400
    lineHeight: 1
  headline-md:
    fontFamily: CoinbaseSans
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.13
  body-md:
    fontFamily: CoinbaseText
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: CoinbaseText
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.56
  body-sm:
    fontFamily: CoinbaseText
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.54
  label-md:
    fontFamily: CoinbaseSans
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.15
  headline-display-mobile:
    fontFamily: CoinbaseDisplay
    fontSize: 44px
    fontWeight: 400
    lineHeight: 1
  headline-lg-mobile:
    fontFamily: CoinbaseDisplay
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1
rounded:
  sm: 8px
  md: 56px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 6px
  md: 12px
  lg: 24px
  xl: 48px
  gutter: 12px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 0px
    height: 44px
  button-primary-hover:
    backgroundColor: "#E5E7EAE0"
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 0px 24px
    height: 44px
  button-outline-hover:
    backgroundColor: "#0048E0E0"
  button-secondary:
    backgroundColor: "{colors.on-surface-variant}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 16px 32px
    height: 56px
  button-ghost:
    textColor: "#000000"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 12px 24px
  input-field:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 16px
  link:
    textColor: "#5B616E"
---

# Coinbase Design System

## Overview

Coinbase describes itself as: “Trade crypto, stocks and more, grow your money, and connect your AI agent with limits you set.” The interface is dark, built on **Vivid Blue (#0052FF)** with **White (#FFFFFF)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **CoinbaseDisplay** and **CoinbaseSans**. Headlines run large; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Controls are pill-shaped.

Measured from [coinbase.com](https://www.coinbase.com/) on December 27, 2026 at 1440×900 and 390×844 from 224 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles.

- **Vivid Blue (#0052FF):** Page background, seen 3 times. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 18 times. Token `on-surface`.
- **Charcoal (#0A0B0D):** Secondary text, seen 34 times. Token `on-surface-variant`.
- **Cool Gray (#8A919E):** Muted text and metadata, seen 4 times. Token `on-surface-muted`.
- **Cool Gray 20% (#8A919E33):** Borders and dividers, seen 3 times. Token `outline`.
- **Cool Slate 66% (#5B616EA8):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Mist (#EEF0F3):** Primary buttons and calls to action, seen 11 times. Token `primary`.
- **Charcoal (#0A0B0D):** Text and icons on primary. Token `on-primary`.
- **Dark Indigo (#11206B):** Accent, seen 1 time. Token `secondary`.

## Typography

**CoinbaseDisplay**, **CoinbaseSans** and **CoinbaseText** share the interface. Fallback stack: `CoinbaseDisplay, -apple-system, BlinkMacSystemFont, Segoe UI`. Other loaded fonts: CoinbaseIcons.

- **headline-display:** CoinbaseDisplay 64px at weight 400, line height 1 (44px on mobile). Page title (h1).
- **headline-lg:** CoinbaseDisplay 52px at weight 400, line height 1 (40px on mobile). Section headings (h2).
- **headline-md:** CoinbaseSans 32px at weight 400, line height 1.13. Sub-section headings.
- **body-md:** CoinbaseText 16px at weight 400, line height 1.5. Body text.
- **body-lg:** CoinbaseText 18px at weight 400, line height 1.56. Lead paragraphs.
- **body-sm:** CoinbaseText 13px at weight 400, line height 1.54. Secondary and small text.
- **label-md:** CoinbaseSans 16px at weight 600, line height 1.15. Buttons, navigation and labels.

## Layout

Spacing follows a 4px grid: 94% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 6px, md 12px, lg 24px, xl 48px.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Breakpoints:** 400px, 425px, 426px, 500px, 550px, 560px, 576px, 600px, 640px, 767px, 768px, 896px, 1024px, 1279px, 1280px, 1439px, 1600px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps and hairline rings:

- `rgb(255, 255, 255) 0px 0px 0px 1px inset`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 52 elements.
- **md (56px):** 48 elements.
- **sm (8px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“󰝊”):** #EEF0F3 fill, #0A0B0D text, 16px/600, 56px radius, padding 0px.
- **button-primary-hover:** background #E5E7EAE0, text #0A0B0D on hover.
- **button-outline (“Sign up”):** #0052FF fill, #FFFFFF text, 16px/600, 56px radius, padding 0px 24px.
- **button-outline-hover:** background #0048E0E0, text #FFFFFF on hover.
- **button-secondary (“Sign up”):** #0A0B0D fill, #FFFFFF text, 16px/600, 56px radius, padding 16px 32px.
- **button-ghost (“Individuals”):** transparent fill, #000000 text, 16px/400, 100000px radius, padding 12px 24px.
- **input-field (“Enter email address”):** #FFFFFF fill, #0A0B0D text, 16px/400, 8px radius, padding 16px.
- **link:** transparent fill, #5B616E text, padding 0px.

## Do's and Don'ts

- Do use #0052FF for the page.
- Do keep text in 3 levels: #FFFFFF, #0A0B0D, #8A919E.
- Do let contrast carry emphasis; primary actions use #EEF0F3 on #0052FF.
- Do keep spacing on the 4px grid.
- Do make buttons and chips fully rounded (9999px); most other elements use 56px corners.
- Don't use #0A0B0D for body text; it reaches 3.42:1 on #0052FF. Keep it for large text or metadata.
- Don't use #8A919E for body text; it reaches 1.81:1 on #0052FF. Keep it for large text or metadata.
- Don't add drop shadows for depth; use hairline rings and borders and contrast.
- Don't introduce new font families beyond CoinbaseDisplay, CoinbaseSans and CoinbaseText.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s.

- **Easing:** `cubic-bezier(0.33, 0, 0, 1)`, `ease-in-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/coinbase.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
