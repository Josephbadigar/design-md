---
version: alpha
name: Pixlr
description: "Light interface measured from pixlr.com: DM Sans type, cyan accents, flat surfaces and 6px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#333333"
  on-background: "#333333"
  overlay: "#FFFFFF0D"
  overlay-strong: "#0000001A"
  outline: "#FFFFFF0D"
  outline-variant: "#FFFFFF80"
  primary: "#0099CC"
  on-primary: "#000000"
  inverse-surface: "#292929"
  secondary: "#7E3299"
typography:
  display-hero:
    fontFamily: DM Sans
    fontSize: 35px
    fontWeight: 800
  headline-display:
    fontFamily: DM Sans
    fontSize: 28px
    fontWeight: 700
  body-md:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
  label-lg:
    fontFamily: DM Sans
    fontSize: 15px
    fontWeight: 600
  label-md:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.29
  label-sm:
    fontFamily: DM Sans
    fontSize: 13px
    fontWeight: 600
  headline-display-mobile:
    fontFamily: DM Sans
    fontSize: 22.5px
    fontWeight: 700
  display-hero-mobile:
    fontFamily: DM Sans
    fontSize: 25.5px
    fontWeight: 800
rounded:
  xs: 4px
  sm: 6px
  md: 10px
  lg: 14px
  xl: 450px
spacing:
  xs: 2px
  sm: 6px
  md: 10px
  lg: 20px
  xl: 60px
  gutter: 10px
  section: 60px
  container: 1200px
components:
  button-outline:
    backgroundColor: "#FEFEFE"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.xs}"
    padding: 0px 14px
    height: 42px
  button-secondary:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.background}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.xl}"
    padding: 0px 20px
    height: 40px
  button-ghost:
    textColor: "{colors.background}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.xl}"
    padding: 0px 20px
    height: 34px
  input-field:
    textColor: "{colors.background}"
    rounded: 0px
    padding: 0px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: 8px
    padding: 10px 12px
  link:
    textColor: "{colors.background}"
---

# Pixlr Design System

## Overview

Pixlr describes itself as: “Pixlr is a free online AI photo editor and image generator. Edit photos, generate AI images and videos, swap faces, remove backgrounds, make collages — powered by Flux, Kling, Veo & more. No install needed.” The interface is light, built on **White (#FFFFFF)** with **Graphite (#333333)** text, and **Cyan (#0099CC)** as the main accent.

Type is set in **DM Sans**. Headlines run large; body text is 12px. The surface language is flat. Corners are mostly 6px.

Measured from [pixlr.com](https://pixlr.com/) on November 29, 2026 at 1440×900 and 390×844 from 313 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles.

- **White (#FFFFFF):** Page background, seen 2 times. Token `background`, CSS `--text-opaque`.
- **Graphite (#333333):** Primary text and headings, seen 2 times. Token `on-surface`.
- **White 5% (#FFFFFF0D):** Translucent fill for cards and controls, seen 12 times. Token `overlay`, CSS `--component-dim`.
- **Near Black 10% (#0000001A):** Stronger translucent fill, seen 1 time. Token `overlay-strong`, CSS `--component-shade`.
- **White 5% (#FFFFFF0D):** Borders and dividers, seen 3 times. Token `outline`, CSS `--component-dim`.
- **White 50% (#FFFFFF80):** Secondary dividers, seen 3 times. Token `outline-variant`, CSS `--component-border`.
- **Cyan (#0099CC):** Brand accent (CSS variable), seen 4 times. Token `primary`, CSS `--accent-color`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Graphite (#292929):** High-contrast fills, seen 5 times. Token `inverse-surface`, CSS `--group-color`.
- **Purple (#7E3299):** Accent in text, fills and borders, seen 2 times. Token `secondary`.

## Typography

**DM Sans** carries the whole interface. Fallback stack: `DM Sans, Segoe UI, sans-serif`.

- **display-hero:** DM Sans 35px at weight 800 (25.5px on mobile). Oversized hero statements.
- **headline-display:** DM Sans 28px at weight 700 (22.5px on mobile). Page title (h1).
- **body-md:** DM Sans 12px at weight 400, line height 1.4. Body text.
- **label-lg:** DM Sans 15px at weight 600. Large buttons and tabs.
- **label-md:** DM Sans 14px at weight 500, line height 1.29. Buttons, navigation and labels.
- **label-sm:** DM Sans 13px at weight 600. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 39% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 6px, md 10px, lg 20px, xl 60px.
- **Sections:** 60px vertical padding between major sections.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1200px.
- **Breakpoints:** 600px, 650px, 651px, 768px, 800px, 825px, 826px, 900px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from color contrast and #FFFFFF0D borders.

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **sm (6px):** 44 elements.
- **lg (14px):** 40 elements.
- **xs (4px):** 24 elements.
- **xl (450px):** 24 elements.
- **md (10px):** 16 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“Pixlr Express”):** #FEFEFE fill, #FFFFFF99 text, 14px/500, 4px radius, padding 0px 14px.
- **button-secondary (“TRY IT NOW”):** #000000 fill, #FFFFFF text, 13px/500, 450px radius, padding 0px 20px.
- **button-ghost (“AI Instruct Editor”):** transparent fill, #FFFFFF99 text, 13px/500, 450px radius, padding 0px 20px, border 1px solid #FFFFFF80.
- **input-field (“Describe what you want to create”):** transparent fill, #FFFFFFE6 text, 16px/400, padding 0px.
- **card:** #FFFFFF0D fill, #FFFFFF99 text, 14px/500, 8px radius, padding 10px 12px.
- **link:** transparent fill, #FFFFFFE6 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page.
- Do use #0099CC as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (6px, 10px, 20px).
- Do use 6px corners on most elements; larger surfaces also use 14px, 4px and 450px.
- Don't add drop shadows for depth; use borders and contrast.
- Don't introduce new font families beyond DM Sans.
- Don't use #0099CC for large backgrounds or body text.
- Don't make interface transitions slower than 0.25s.

## Motion

Interface transitions are quick: 0.15s, 0.1s, 0.25s.

- **Easing:** `ease`, `linear`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/pixlr.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
