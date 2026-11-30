---
version: alpha
name: "charity: water"
description: "Light interface measured from charitywater.org: Kazimir Text type with Proxima Nova, vivid amber accents, tonal surfaces and 4px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#71716C"
  on-background: "#71716C"
  on-surface-strong: "#222520"
  on-surface-variant: "#333232"
  on-surface-muted: "#9B9B94"
  surface-container-low: "#E9EAE4"
  outline: "#C1C1BA"
  outline-variant: "#DFDFD7"
  primary: "#FFCA0A"
  on-primary: "#222520"
  secondary: "#0194A6"
  tertiary: "#5493D3"
typography:
  headline-display:
    fontFamily: Kazimir Text
    fontSize: 46px
    fontWeight: 400
    lineHeight: 1.13
  headline-lg:
    fontFamily: Kazimir Text
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.14
  body-md:
    fontFamily: Proxima Nova
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.013em
  body-lg:
    fontFamily: Proxima Nova
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Proxima Nova
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  caption:
    fontFamily: Helvetica Neue
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.67
  label-lg:
    fontFamily: Proxima Nova
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0.09em
  label-md:
    fontFamily: Proxima Nova
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.33
    letterSpacing: 0.09em
  label-sm:
    fontFamily: Proxima Nova
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.14
    letterSpacing: 0.143em
  headline-lg-mobile:
    fontFamily: Kazimir Text
    fontSize: 35px
    fontWeight: 400
    lineHeight: 1.14
  headline-display-mobile:
    fontFamily: Kazimir Text
    fontSize: 35px
    fontWeight: 400
    lineHeight: 1.14
rounded:
  md: 4px
spacing:
  xs: 2px
  sm: 5px
  md: 10px
  lg: 24px
  xl: 40px
  section: 60px
  margin: 24px
  container: 1248px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 48px
  button-primary-hover:
    backgroundColor: "#FFD539"
  input-field:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.md}"
    padding: 13px 10px
  link:
    textColor: "{colors.on-surface}"
---

# charity: water Design System

## Overview

charity: water describes itself as: “charity: water is a global nonprofit organization on a mission to end the water crisis by bringing clean and safe water to communities in need.” The interface is light, built on **White (#FFFFFF)** with **Slate (#71716C)** text, and **Vivid Amber (#FFCA0A)** as the main accent.

Type is set in **Kazimir Text** and **Proxima Nova**. Headlines run large; body text is 15px. The surface language is flat. Corners are mostly 4px.

Measured from [charitywater.org](https://www.charitywater.org/) on November 29, 2026 at 1440×900 and 390×844 from 224 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles.

- **White (#FFFFFF):** Page background, seen 11 times. Token `background`, CSS `--ds-v1-nav-bg`.
- **Slate (#71716C):** Primary text and headings, seen 36 times. Token `on-surface`.
- **Charcoal (#222520):** Headings and emphasis, seen 25 times. Token `on-surface-strong`, CSS `--ds-v1-text-default`.
- **Graphite (#333232):** Secondary text, seen 12 times. Token `on-surface-variant`.
- **Warm Gray (#9B9B94):** Muted text and metadata, seen 12 times. Token `on-surface-muted`.
- **Mist (#E9EAE4):** Raised areas one step from the page, seen 4 times. Token `surface-container-low`.
- **Warm Silver (#C1C1BA):** Borders and dividers, seen 9 times. Token `outline`, CSS `--ds-v1-nav-border`.
- **Warm Silver (#DFDFD7):** Secondary dividers, seen 5 times. Token `outline-variant`.
- **Vivid Amber (#FFCA0A):** Primary buttons and calls to action, seen 6 times. Token `primary`, CSS `--ds-v1-cw-primary`.
- **Charcoal (#222520):** Text and icons on primary. Token `on-primary`.
- **Dark Cyan (#0194A6):** Accent in logos and imagery. Token `secondary`.
- **Blue (#5493D3):** Accent (CSS variable). Token `tertiary`.

## Typography

**Kazimir Text**, **Proxima Nova** and **Helvetica Neue** share the interface. Fallback stack: `Kazimir Text, serif`. Other loaded fonts: cw-icons.

- **headline-display:** Kazimir Text 46px at weight 400, line height 1.13 (35px on mobile). Page title (h1).
- **headline-lg:** Kazimir Text 28px at weight 400, line height 1.14 (35px on mobile). Section headings (h2).
- **body-md:** Proxima Nova 15px at weight 400, line height 1.2, tracking 0.013em. Body text.
- **body-lg:** Proxima Nova 20px at weight 400, line height 1.5. Lead paragraphs.
- **body-sm:** Proxima Nova 14px at weight 400, line height 1.43. Secondary and small text.
- **caption:** Helvetica Neue 12px at weight 400, line height 1.67. Captions and fine print.
- **label-lg:** Proxima Nova 16px at weight 500, line height 1.25, tracking 0.09em. Large buttons and tabs.
- **label-md:** Proxima Nova 15px at weight 500, line height 1.33, tracking 0.09em, uppercase. Buttons, navigation and labels.
- **label-sm:** Proxima Nova 14px at weight 500, line height 1.14, tracking 0.143em. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 58% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 5px, md 10px, lg 24px, xl 40px.
- **Sections:** 60px vertical padding between major sections.
- **Container:** content is capped at 1248px.
- **Page margin:** 24px on each side of full-width sections.
- **Breakpoints:** 0px, 374px, 500px, 640px, 641px, 991px, 1025px, 1281px, 1441px, 1919px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#E9EAE4) and #C1C1BA borders.

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **md (4px):** 62 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“GIVE”):** #FFCA0A fill, #222520 text, 15px/500, 4px radius, padding 8px 16px.
- **button-primary-hover:** background #FFD539, text #222520 on hover.
- **input-field:** #FFFFFF fill, #333232 text, 16px/400, 4px radius, padding 13px 10px, border 1px solid #C1C1BA.
- **link:** transparent fill, #71716C text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #E9EAE4.
- Do keep text in 4 levels: #71716C, #222520, #333232, #9B9B94.
- Do reserve #FFCA0A for primary actions and key highlights.
- Do reuse the measured spacing steps (5px, 10px, 24px).
- Do use 4px corners on most elements.
- Don't use #9B9B94 for body text; it reaches 2.80:1 on #FFFFFF. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Kazimir Text, Proxima Nova and Helvetica Neue.
- Don't use #FFCA0A for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.15s, 0.5s.

- **Easing:** `linear`, `ease-in-out`, `ease-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/charitywater.org/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
