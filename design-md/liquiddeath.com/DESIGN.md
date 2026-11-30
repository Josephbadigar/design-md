---
version: alpha
name: Liquid Death
description: "Dark monochrome interface measured from liquiddeath.com: Acumin Pro type with acumin-pro-condensed, tonal surfaces and 5px corners."
colors:
  background: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#E6E6E6"
  surface-container-low: "#040404"
  primary: "#FFFFFF"
  on-primary: "#000000"
  secondary: "#8A6D35"
typography:
  headline-display:
    fontFamily: Acumin Pro
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1
  headline-lg:
    fontFamily: Acumin Pro
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1
  headline-md:
    fontFamily: Acumin Pro
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1
  headline-sm:
    fontFamily: Acumin Pro
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1
  title-lg:
    fontFamily: Acumin Pro
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1
  body-md:
    fontFamily: Acumin Pro
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1
  body-sm:
    fontFamily: Acumin Pro
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1
  caption:
    fontFamily: acumin-pro-condensed
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Acumin Pro
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-sm:
    fontFamily: Acumin Pro
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.29
  headline-md-mobile:
    fontFamily: Acumin Pro
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1
  title-lg-mobile:
    fontFamily: Acumin Pro
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1
rounded:
  md: 5px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 20px
  xl: 40px
  gutter: 16px
  section: 64px
  margin: 64px
  container: 1312px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 16px 40px
    height: 56px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 16px 40px
    height: 50px
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
    height: 48px
  input-field:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 8px 12px
  link:
    textColor: "#151515"
---

# Liquid Death Design System

## Overview

Liquid Death describes itself as: “A better-for-you beverage company with water, iced tea, and sparkling energy. Murder your thirst. Death to plastic bottles.” The interface is dark, built on **Near Black (#000000)** with **White (#FFFFFF)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Acumin Pro** and **acumin-pro-condensed**. Headlines run large; body text is 18px. The surface language is flat. Corners are mostly 5px.

Measured from [liquiddeath.com](https://liquiddeath.com/) on November 29, 2026 at 1440×900 and 390×844 from 332 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 7 roles.

- **Near Black (#000000):** Page background, seen 16 times. Token `background`, CSS `--rb-smart-search-quick-view-view-all-results-button-border-color`.
- **White (#FFFFFF):** Primary text and headings, seen 21 times. Token `on-surface`, CSS `--rb-smart-search-results-button-background-color`.
- **Mist (#E6E6E6):** Secondary text, seen 2 times. Token `on-surface-variant`.
- **Near Black (#040404):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **White (#FFFFFF):** Primary buttons and calls to action, seen 41 times. Token `primary`, CSS `--rb-smart-search-results-button-background-color`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Dark Orange (#8A6D35):** Accent in text, fills and borders, seen 4 times. Token `secondary`.

## Typography

**Acumin Pro** and **acumin-pro-condensed** share the interface. Fallback stack: `Acumin Pro, -apple-system, BlinkMacSystemFont, Segoe UI`. Other loaded fonts: swiper-icons, Font Awesome 5 Pro.

- **headline-display:** Acumin Pro 60px at weight 700, line height 1. Page title (h1).
- **headline-lg:** Acumin Pro 56px at weight 700, line height 1. Section headings (h2).
- **headline-md:** Acumin Pro 40px at weight 700, line height 1 (20px on mobile). Sub-section headings.
- **headline-sm:** Acumin Pro 32px at weight 700, line height 1. Card and feature titles.
- **title-lg:** Acumin Pro 24px at weight 700, line height 1, uppercase (20px on mobile). Small titles.
- **body-md:** Acumin Pro 18px at weight 400, line height 1. Body text.
- **body-sm:** Acumin Pro 14px at weight 400, line height 1. Secondary and small text.
- **caption:** acumin-pro-condensed 10px at weight 400, line height 1.5. Captions and fine print.
- **label-md:** Acumin Pro 16px at weight 400, line height 1.5. Buttons, navigation and labels.
- **label-sm:** Acumin Pro 14px at weight 500, line height 1.29. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (73% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 12px, lg 20px, xl 40px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1312px.
- **Page margin:** 64px on each side of full-width sections.
- **Breakpoints:** 400px, 640px, 767px, 768px, 850px, 1023px, 1024px, 1110px, 1280px, 1440px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#040404).

## Shapes

Most elements use 5px corners. Measured radii, most used first:

- **md (5px):** 84 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“WATCH VIDEO”):** #FFFFFF fill, #000000 text, 16px/700, padding 16px 40px.
- **button-outline (“SHOP NOW”):** #000000 fill, #FFFFFF text, 16px/700, padding 16px 40px, border 1px solid #000000.
- **button-ghost (“HELL YES”):** #000000 fill, #FFFFFF text, 16px/400, padding 0px, border 2px solid #FFFFFF.
- **input-field (“Enter Email”):** #FFFFFF fill, #000000 text, 16px/400, padding 8px 12px, border 1px solid #999999.
- **link:** transparent fill, #151515 text, padding 0px.

## Do's and Don'ts

- Do use #000000 for the page and lift surfaces in small steps: #040404.
- Do keep text in 2 levels: #FFFFFF, #E6E6E6.
- Do let contrast carry emphasis; primary actions use #FFFFFF on #000000.
- Do reuse the measured spacing steps (8px, 12px, 20px).
- Do use 5px corners on most elements.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Acumin Pro and acumin-pro-condensed.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.5s, 0.2s.

- **Easing:** `ease`, `cubic-bezier(0, 0, 0.2, 1)`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/liquiddeath.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
