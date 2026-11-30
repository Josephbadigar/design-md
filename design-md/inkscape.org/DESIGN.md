---
version: alpha
name: Inkscape
description: "Light interface measured from inkscape.org: LinuxLibertineDisplayORegular type with EuphoriaScript, orange accents, tonal surfaces and 3px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#333333"
  on-background: "#333333"
  on-surface-strong: "#000000"
  on-surface-variant: "#666666"
  on-surface-muted: "#AAAAAA"
  surface-container-low: "#CCCCCC"
  overlay: "#000000BF"
  outline: "#CCCCCC"
  outline-variant: "#DDDDDD"
  primary: "#D55500"
  on-primary: "#000000"
  inverse-surface: "#111111"
  secondary: "#F7D6B5"
  tertiary: "#FF9999"
typography:
  headline-display:
    fontFamily: LinuxLibertineDisplayORegular
    fontSize: 30px
    fontWeight: 400
    lineHeight: 1.23
  headline-lg:
    fontFamily: EuphoriaScript
    fontSize: 22px
    fontWeight: 400
  headline-md:
    fontFamily: Trebuchet MS
    fontSize: 18.5px
    fontWeight: 400
    lineHeight: 0.98
  body-md:
    fontFamily: Ubuntu
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Ubuntu
    fontSize: 19px
    fontWeight: 400
    lineHeight: 0.94
  body-sm:
    fontFamily: Ubuntu
    fontSize: 13px
    fontWeight: 400
  caption:
    fontFamily: Ubuntu
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1
  label-md:
    fontFamily: Ubuntu
    fontSize: 14.5px
    fontWeight: 700
    lineHeight: 1.58
rounded:
  md: 3px
spacing:
  xs: 2px
  sm: 6px
  md: 10px
  lg: 19px
  xl: 60px
components:
  input-field:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.label-md}"
    rounded: 4px
    padding: 4px
  link:
    textColor: "{colors.primary}"
---

# Inkscape Design System

## Overview

Inkscape describes itself as: “Inkscape is professional vector graphics software which runs on Linux, macOS and Windows desktop computers.” The interface is light, built on **White (#FFFFFF)** with **Graphite (#333333)** text, and **Orange (#D55500)** as the main accent.

Type is set in **LinuxLibertineDisplayORegular** and **EuphoriaScript**. Headlines run large; body text is 15px. The surface language is flat. Corners are mostly 3px.

Measured from [inkscape.org](https://inkscape.org/) on November 29, 2026 at 1440×900 and 390×844 from 112 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles.

- **White (#FFFFFF):** Page background, seen 3 times. Token `background`.
- **Graphite (#333333):** Primary text and headings, seen 28 times. Token `on-surface`.
- **Near Black (#000000):** Headings and emphasis, seen 3 times. Token `on-surface-strong`.
- **Slate (#666666):** Secondary text, seen 5 times. Token `on-surface-variant`.
- **Gray (#AAAAAA):** Muted text and metadata, seen 5 times. Token `on-surface-muted`.
- **Silver (#CCCCCC):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`.
- **Near Black 75% (#000000BF):** Translucent fill for cards and controls, seen 2 times. Token `overlay`.
- **Silver (#CCCCCC):** Borders and dividers, seen 7 times. Token `outline`.
- **Silver (#DDDDDD):** Secondary dividers, seen 6 times. Token `outline-variant`.
- **Orange (#D55500):** Most used accent color, seen 17 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Charcoal (#111111):** High-contrast fills, seen 3 times. Token `inverse-surface`.
- **Light Orange (#F7D6B5):** Accent in logos and imagery. Token `secondary`.
- **Light Red (#FF9999):** Accent in the header, seen 1 time. Token `tertiary`.

## Typography

**LinuxLibertineDisplayORegular**, **EuphoriaScript**, **Trebuchet MS** and **Ubuntu** share the interface. Fallback stack: `LinuxLibertineDisplayORegular, Trebuchet MS, Ubuntu, Liberation Sans`.

- **headline-display:** LinuxLibertineDisplayORegular 30px at weight 400, line height 1.23. Page title (h1).
- **headline-lg:** EuphoriaScript 22px at weight 400. Section headings (h2).
- **headline-md:** Trebuchet MS 18.5px at weight 400, line height 0.98. Sub-section headings.
- **body-md:** Ubuntu 15px at weight 400, line height 1.5. Body text.
- **body-lg:** Ubuntu 19px at weight 400, line height 0.94. Lead paragraphs.
- **body-sm:** Ubuntu 13px at weight 400. Secondary and small text.
- **caption:** Ubuntu 12px at weight 400, line height 1. Captions and fine print.
- **label-md:** Ubuntu 14.5px at weight 700, line height 1.58. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 19% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 6px, md 10px, lg 19px, xl 60px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#CCCCCC) and #CCCCCC borders.

## Shapes

Most elements use 3px corners. Measured radii, most used first:

- **md (3px):** 24 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **input-field (“Search website”):** #FFFFFF fill, #000000 text, 14.4px/400, 4px 0px 0px 4px radius, padding 4px, border 1px solid #AAAAAA.
- **link:** transparent fill, #D55500 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #CCCCCC.
- Do keep text in 4 levels: #333333, #000000, #666666, #AAAAAA.
- Do reserve #D55500 for primary actions and key highlights.
- Do reuse the measured spacing steps (6px, 10px, 19px).
- Do use 3px corners on most elements.
- Don't use #AAAAAA for body text; it reaches 2.32:1 on #FFFFFF. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond LinuxLibertineDisplayORegular, EuphoriaScript, Trebuchet MS and Ubuntu.
- Don't use #D55500 for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s.

- **Easing:** `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/inkscape.org/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
