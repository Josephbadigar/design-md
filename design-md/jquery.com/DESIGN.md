---
version: alpha
name: jQuery
description: "Light interface measured from jquery.com: Cairo type with Helvetica Neue, dark blue accents, tonal surfaces and 5px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#333333"
  on-background: "#333333"
  on-surface-variant: "#4D4D4D"
  on-surface-muted: "#AAAAAA"
  on-surface-subtle: "#B3B3B3"
  surface-container-low: "#EFEFEF"
  surface-container: "#ECECEC"
  overlay: "#0000002E"
  outline: "#00000059"
  outline-variant: "#FFFFFF19"
  primary: "#0769AD"
  on-primary: "#FFFFFF"
  inverse-surface: "#232323"
  secondary: "#D18F4F"
  tertiary: "#B24926"
typography:
  headline-display:
    fontFamily: Cairo
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1
  headline-lg:
    fontFamily: Cairo
    fontSize: 22.5px
    fontWeight: 700
    lineHeight: 1
  headline-md:
    fontFamily: Cairo
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1
  body-md:
    fontFamily: Helvetica Neue
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Helvetica Neue
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
  label-lg:
    fontFamily: Cairo
    fontSize: 16px
    fontWeight: 700
    lineHeight: 2
  label-md:
    fontFamily: sans-serif
    fontSize: 15px
    fontWeight: 400
  label-sm:
    fontFamily: Helvetica Neue
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.31
  code:
    fontFamily: Consolas
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.1
rounded:
  md: 5px
spacing:
  xs: 2px
  sm: 8px
  md: 10px
  lg: 20px
  xl: 36.8px
  gutter: 10px
components:
  button-primary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.headline-md}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 63px
  button-primary-hover:
    backgroundColor: "#CC8540"
  input-field:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: 12.8px 36.8px 12.8px 37.6px
  link:
    textColor: "{colors.on-surface-muted}"
---

# jQuery Design System

## Overview

jQuery describes itself as: “jQuery: The Write Less, Do More, JavaScript Library” The interface is light, built on **White (#FFFFFF)** with **Graphite (#333333)** text, and **Dark Blue (#0769AD)** as the main accent.

Type is set in **Cairo** and **Helvetica Neue**, with **Consolas** for code. Headlines run large; body text is 15px. Depth comes from soft drop shadows. Corners are mostly 5px.

Measured from [jquery.com](https://jquery.com/) on November 29, 2026 at 1440×900 and 390×844 from 146 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 15 roles.

- **White (#FFFFFF):** Page background. Token `background`.
- **Graphite (#333333):** Primary text and headings, seen 19 times. Token `on-surface`.
- **Slate (#4D4D4D):** Secondary text, seen 4 times. Token `on-surface-variant`.
- **Gray (#AAAAAA):** Muted text and metadata, seen 22 times. Token `on-surface-muted`.
- **Gray (#B3B3B3):** Subtle text and placeholders, seen 4 times. Token `on-surface-subtle`.
- **Mist (#EFEFEF):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Mist (#ECECEC):** Cards and panels, seen 4 times. Token `surface-container`.
- **Near Black 18% (#0000002E):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Near Black 35% (#00000059):** Borders and dividers, seen 9 times. Token `outline`.
- **White 10% (#FFFFFF19):** Secondary dividers, seen 8 times. Token `outline-variant`.
- **Dark Blue (#0769AD):** Brand color on large areas, seen 1 time. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Charcoal (#232323):** High-contrast fills, seen 2 times. Token `inverse-surface`.
- **Orange (#D18F4F):** Secondary buttons, seen 1 time. Token `secondary`.
- **Orange (#B24926):** Accent in text, fills and borders, seen 12 times. Token `tertiary`.

## Typography

**Cairo**, **Helvetica Neue**, **sans-serif** and **Consolas** (monospace) share the interface. Fallback stack: `Cairo, Helvetica Neue, Helvetica, Arial`. Other loaded fonts: FontAwesome.

- **headline-display:** Cairo 24px at weight 700, line height 1. Page title (h1).
- **headline-lg:** Cairo 22.5px at weight 700, line height 1. Section headings (h2).
- **headline-md:** Cairo 20px at weight 700, line height 1. Sub-section headings.
- **body-md:** Helvetica Neue 15px at weight 400, line height 1.5. Body text.
- **body-sm:** Helvetica Neue 11px at weight 400, line height 1.3. Secondary and small text.
- **label-lg:** Cairo 16px at weight 700, line height 2. Large buttons and tabs.
- **label-md:** sans-serif 15px at weight 400. Buttons, navigation and labels.
- **label-sm:** Helvetica Neue 13px at weight 700, line height 1.31. Small labels and badges.
- **code:** Consolas 15px at weight 400, line height 1.1. Code and technical values.

## Layout

Spacing does not follow a strict grid: 41% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 8px, md 10px, lg 20px, xl 36.8px.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Breakpoints:** 480px, 700px, 767px, 807px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.28) 0px 0px 5px 0px, rgba(255, 255, 255, 0.45) 0px 1px 0px 0px inset, rgba(255, 255, 255, 0.45) 0px -1px 0px 0px inset, rgba(255, 255, 255, 0.45) 1px 0px 0px 0px inset, rgba(255, 255, 255, 0.45) -1px 1px 0px 0px inset`
- `rgba(1, 1, 1, 0.7) 0px 0px 5px 0px`

## Shapes

Most elements use 5px corners. Measured radii, most used first:

- **md (5px):** 10 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Download jQuery v4.1.0”):** #D18F4F fill, #FFFFFF text, 20px/700, 5px radius, padding 12px 20px, border 1px solid #999999, shadow `rgba(0, 0, 0, 0.28) 0px 0px 5px 0px, rgba(255, 255, 255, 0.45) 0px 1px 0px 0px inset, rgba(255, 255, 255, 0.45) 0px -1px 0px 0px inset, rgba(255, 255, 255, 0.45) 1px 0px 0px 0px inset, rgba(255, 255, 255, 0.45) -1px 1px 0px 0px inset`.
- **button-primary-hover:** background #CC8540, text #FFFFFF on hover.
- **input-field (“Search”):** #0769AD fill, #FFFFFF text, 12px/400, 5px radius, padding 12.8px 36.8px 12.8px 37.6px.
- **link:** transparent fill, #AAAAAA text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #EFEFEF, #ECECEC.
- Do keep text in 4 levels: #333333, #4D4D4D, #AAAAAA, #B3B3B3.
- Do use #0769AD as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (8px, 10px, 20px).
- Do use 5px corners on most elements.
- Don't use #AAAAAA for body text; it reaches 2.32:1 on #FFFFFF. Keep it for large text or metadata.
- Don't use #B3B3B3 for body text; it reaches 2.10:1 on #FFFFFF. Keep it for large text or metadata.
- Don't introduce new font families beyond Cairo, Helvetica Neue, sans-serif and Consolas.
- Don't use #0769AD for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s.

- **Easing:** `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/jquery.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
