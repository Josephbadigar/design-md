---
version: alpha
name: "charity: water"
description: "Dark interface measured from charitywater.org: freight-neo-pro type with the-seasons, vivid amber accents, flat surfaces and 4px corners."
colors:
  background: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#9B9B94"
  on-surface-muted: "#71716C"
  overlay: "#00000070"
  overlay-strong: "#00000061"
  primary: "#FFCA0A"
  on-primary: "#222520"
  secondary: "#003366"
  tertiary: "#5493D3"
typography:
  headline-display:
    fontFamily: freight-neo-pro
    fontSize: 82px
    fontWeight: 500
    lineHeight: 1.07
    letterSpacing: 0.195em
  headline-lg:
    fontFamily: the-seasons
    fontSize: 42px
    fontWeight: 700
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
    lineHeight: 1.3
  label-lg:
    fontFamily: Proxima Nova
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: Proxima Nova
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.013em
  label-sm:
    fontFamily: Proxima Nova
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.14
    letterSpacing: 0.143em
  headline-display-mobile:
    fontFamily: freight-neo-pro
    fontSize: 52px
    fontWeight: 500
    lineHeight: 1.13
    letterSpacing: 0.308em
  headline-lg-mobile:
    fontFamily: the-seasons
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.25
rounded:
  md: 4px
spacing:
  xs: 2px
  sm: 8px
  md: 12px
  lg: 24px
  xl: 60px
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
  button-ghost:
    textColor: "#2D2D2D"
    rounded: 0px
    padding: 0px
  input-field:
    backgroundColor: "{colors.on-surface}"
    textColor: "#333232"
    typography: "{typography.label-lg}"
    rounded: "{rounded.md}"
    padding: 13px 10px 13px 40px
  link:
    textColor: "{colors.on-surface-muted}"
---

# charity: water Design System

## Overview

charity: water describes itself as: “charity: water is a global nonprofit organization on a mission to end the water crisis by bringing clean and safe water to communities in need.” The interface is dark, built on **Near Black (#000000)** with **White (#FFFFFF)** text, and **Vivid Amber (#FFCA0A)** as the main accent.

Type is set in **freight-neo-pro** and **the-seasons**. Headlines run large; body text is 15px. The surface language is flat. Corners are mostly 4px.

Measured from [charitywater.org](https://www.charitywater.org/) on December 10, 2026 at 1440×900 and 390×844 from 155 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles.

- **Near Black (#000000):** Page background, seen 1 time. Token `background`, CSS `--ds-v1-cw-black`.
- **White (#FFFFFF):** Primary text and headings, seen 19 times. Token `on-surface`, CSS `--ds-v1-nav-bg`.
- **Warm Gray (#9B9B94):** Secondary text, seen 2 times. Token `on-surface-variant`.
- **Slate (#71716C):** Muted text and metadata, seen 36 times. Token `on-surface-muted`.
- **Near Black 44% (#00000070):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Near Black 38% (#00000061):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Vivid Amber (#FFCA0A):** Brand color in the header, seen 1 time. Token `primary`, CSS `--ds-v1-cw-primary`.
- **Charcoal (#222520):** Text and icons on primary. Token `on-primary`.
- **Deep Blue (#003366):** Accent in the header, seen 4 times. Token `secondary`.
- **Blue (#5493D3):** Accent (CSS variable). Token `tertiary`.

## Typography

**freight-neo-pro**, **the-seasons** and **Proxima Nova** share the interface. Fallback stack: `freight-neo-pro, Georgia, serif`. Other loaded fonts: cw-icons, specter.

- **headline-display:** freight-neo-pro 82px at weight 500, line height 1.07, tracking 0.195em, uppercase (52px on mobile). Page title (h1).
- **headline-lg:** the-seasons 42px at weight 700, line height 1.14 (32px on mobile). Section headings (h2).
- **body-md:** Proxima Nova 15px at weight 400, line height 1.2, tracking 0.013em. Body text.
- **body-lg:** Proxima Nova 20px at weight 400, line height 1.5. Lead paragraphs.
- **body-sm:** Proxima Nova 14px at weight 400, line height 1.3. Secondary and small text.
- **label-lg:** Proxima Nova 16px at weight 500, line height 1.5. Large buttons and tabs.
- **label-md:** Proxima Nova 15px at weight 500, line height 1.2, tracking 0.013em. Buttons, navigation and labels.
- **label-sm:** Proxima Nova 14px at weight 500, line height 1.14, tracking 0.143em. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (84% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 2px, sm 8px, md 12px, lg 24px, xl 60px.
- **Sections:** 60px vertical padding between major sections.
- **Container:** content is capped at 1248px.
- **Page margin:** 24px on each side of full-width sections.
- **Breakpoints:** 0px, 374px, 500px, 640px, 641px, 991px, 1025px, 1281px, 1441px, 1919px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from color contrast.

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **md (4px):** 16 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“GIVE”):** #FFCA0A fill, #222520 text, 15px/500, 4px radius, padding 8px 16px.
- **button-primary-hover:** background #FFD539, text #222520 on hover.
- **button-ghost (“×”):** transparent fill, #2D2D2D text, 29px/100, padding 0px.
- **input-field:** #FFFFFF fill, #333232 text, 16px/400, 4px radius, padding 13px 10px 13px 40px, border 1px solid #C1C1BA.
- **link:** transparent fill, #71716C text, padding 0px.

## Do's and Don'ts

- Do use #000000 for the page.
- Do keep text in 3 levels: #FFFFFF, #9B9B94, #71716C.
- Do use #FFCA0A as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (8px, 12px, 24px).
- Do use 4px corners on most elements.
- Don't use #71716C for body text; it reaches 4.28:1 on #000000. Keep it for large text or metadata.
- Don't add drop shadows for depth; use borders and contrast.
- Don't introduce new font families beyond freight-neo-pro, the-seasons and Proxima Nova.
- Don't use #FFCA0A for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.15s, 0.5s, 0.1s.

- **Easing:** `linear`, `ease-in-out`, `ease-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/charitywater.org/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
