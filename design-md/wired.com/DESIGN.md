---
version: alpha
name: WIRED
description: "Dark monochrome interface measured from wired.com: WiredDisplaySlab type with WiredDisplay, flat surfaces and 4px corners."
colors:
  background: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  overlay: "#000000D9"
  outline: "#333333"
  primary: "#FFFFFF"
  on-primary: "#000000"
typography:
  headline-display:
    fontFamily: WiredDisplaySlab
    fontSize: 84px
    fontWeight: 400
    lineHeight: 0.88
  headline-lg:
    fontFamily: WiredDisplay
    fontSize: 58px
    fontWeight: 400
    lineHeight: 0.93
    letterSpacing: -0.009em
  headline-md:
    fontFamily: WiredDisplay
    fontSize: 44px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.005em
  headline-sm:
    fontFamily: WiredDisplay
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.08
  title-lg:
    fontFamily: Apercu
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: Apercu
    fontSize: 17px
    fontWeight: 700
    lineHeight: 1.29
    letterSpacing: -0.006em
  body-sm:
    fontFamily: Proxima Nova
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
  caption:
    fontFamily: Proxima Nova
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.45
  label-md:
    fontFamily: Breve Text
    fontSize: 19px
    fontWeight: 400
    lineHeight: 1.47
    letterSpacing: 0.005em
  label-sm:
    fontFamily: Apercu
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.13
    letterSpacing: 0.019em
  code:
    fontFamily: WIRED Mono
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.23
rounded:
  md: 4px
spacing:
  xs: 4px
  sm: 8px
  md: 14.11px
  lg: 24px
  xl: 64px
  gutter: 8px
  margin: 64px
  container: 1600px
components:
  button-ghost:
    textColor: "{colors.on-primary}"
    typography: "{typography.code}"
    rounded: 0px
    padding: 12px 8px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-sm}"
    rounded: 0px
    padding: 8px
  link:
    textColor: "#999999"
---

# WIRED Design System

## Overview

WIRED describes itself as: “We bring you the future as it happens. From the latest in science and technology to the big stories in business and culture, we've got you covered.” The interface is dark, built on **Near Black (#000000)** with **White (#FFFFFF)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **WiredDisplaySlab** and **WiredDisplay**, with **WIRED Mono** for code. Headlines run large; body text is 17px. The surface language is flat. Corners are mostly 4px.

Measured from [wired.com](https://www.wired.com/) on December 27, 2026 at 1440×900 and 390×844 from 465 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 6 roles.

- **Near Black (#000000):** Page background, seen 19 times. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 13 times. Token `on-surface`, CSS `--fides-overlay-gpc-applied-text-color`.
- **Near Black 85% (#000000D9):** Translucent fill for cards and controls, seen 15 times. Token `overlay`.
- **Graphite (#333333):** Borders and dividers, seen 1 time. Token `outline`.
- **White (#FFFFFF):** Primary actions (the main text color; the palette is monochrome), seen 52 times. Token `primary`, CSS `--fides-overlay-gpc-applied-text-color`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.

## Typography

**WiredDisplaySlab**, **WiredDisplay**, **Apercu**, **Proxima Nova**, **Breve Text** and **WIRED Mono** (monospace) share the interface. Fallback stack: `WiredDisplaySlab, helvetica, sans-serif`.

- **headline-display:** WiredDisplaySlab 84px at weight 400, line height 0.88. Page title (h1).
- **headline-lg:** WiredDisplay 58px at weight 400, line height 0.93, tracking -0.009em. Section headings (h2).
- **headline-md:** WiredDisplay 44px at weight 400, line height 1, tracking -0.005em. Sub-section headings.
- **headline-sm:** WiredDisplay 26px at weight 400, line height 1.08. Card and feature titles.
- **title-lg:** Apercu 20px at weight 700, line height 1.2. Small titles.
- **body-md:** Apercu 17px at weight 700, line height 1.29, tracking -0.006em. Body text.
- **body-sm:** Proxima Nova 12px at weight 400, line height 1.33. Secondary and small text.
- **caption:** Proxima Nova 11px at weight 400, line height 1.45. Captions and fine print.
- **label-md:** Breve Text 19px at weight 400, line height 1.47, tracking 0.005em. Buttons, navigation and labels.
- **label-sm:** Apercu 16px at weight 700, line height 1.13, tracking 0.019em. Small labels and badges.
- **code:** WIRED Mono 13px at weight 700, line height 1.23. Code and technical values.

## Layout

Spacing is mostly on a 4px grid (76% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 14.11px, lg 24px, xl 64px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1600px.
- **Page margin:** 64px on each side of full-width sections.
- **Breakpoints:** 0px, 320px, 767px, 768px, 1023px, 1024px, 1025px, 1280px, 1600px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from color contrast and #333333 borders.

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **md (4px):** 60 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-ghost (“Menu”):** transparent fill, #000000 text, 13px/400, padding 12px 8px.
- **card:** #000000 fill, #FFFFFF text, 12px/400, padding 8px.
- **link:** transparent fill, #999999 text, padding 0px.

## Do's and Don'ts

- Do use #000000 for the page.
- Do let contrast carry emphasis; primary actions use #FFFFFF on #000000.
- Do reuse the measured spacing steps (8px, 14.11px, 24px).
- Do use 4px corners on most elements.
- Don't add drop shadows for depth; use borders and contrast.
- Don't introduce new font families beyond WiredDisplaySlab, WiredDisplay, Apercu, Proxima Nova, Breve Text and WIRED Mono.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s, 0.1s. Longer ambient animations run 1s.

- **Easing:** `ease-in-out`, `ease-out`, `cubic-bezier(0.37, 0, 0.63, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/wired.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
