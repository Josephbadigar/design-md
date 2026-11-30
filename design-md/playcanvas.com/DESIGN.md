---
version: alpha
name: PlayCanvas
description: "Dark interface measured from playcanvas.com: Proxima Nova type, vivid orange accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#20292B"
  surface: "#20292B"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#B1B8BA"
  on-surface-muted: "#A2AAAC"
  on-surface-subtle: "#5B7073"
  surface-container-low: "#182326"
  surface-container: "#283538"
  surface-container-high: "#2C393C"
  surface-container-highest: "#000000"
  overlay: "#FFFFFF12"
  overlay-strong: "#181F2173"
  outline: "#151B1C"
  outline-variant: "#FFFFFF1F"
  primary: "#F16726"
  on-primary: "#FFFFFF"
  secondary: "#702F11"
  tertiary: "#D64E0E"
typography:
  headline-display:
    fontFamily: Proxima Nova
    fontSize: 64px
    fontWeight: 700
    lineHeight: 0.89
    letterSpacing: -0.016em
  headline-lg:
    fontFamily: Proxima Nova
    fontSize: 47px
    fontWeight: 700
    lineHeight: 0.94
    letterSpacing: -0.021em
  headline-md:
    fontFamily: Proxima Nova
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.2
  body-md:
    fontFamily: Proxima Nova
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.22
  body-lg:
    fontFamily: Proxima Nova
    fontSize: 19px
    fontWeight: 700
    lineHeight: 1.17
  body-sm:
    fontFamily: Proxima Nova
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  label-lg:
    fontFamily: Proxima Nova
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.69
  label-md:
    fontFamily: Proxima Nova
    fontSize: 13px
    fontWeight: 700
    lineHeight: 2.08
  label-sm:
    fontFamily: Proxima Nova
    fontSize: 12px
    fontWeight: 700
    letterSpacing: 0.042em
  headline-display-mobile:
    fontFamily: Proxima Nova
    fontSize: 36px
    fontWeight: 700
    lineHeight: 0.94
    letterSpacing: -0.028em
rounded:
  sm: 6px
  md: 8px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 18px
  xl: 60px
  gutter: 14px
  section: 96px
  margin: 72px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    padding: 0px
    height: 41px
  button-primary-hover:
    backgroundColor: "{colors.tertiary}"
  button-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-surface-subtle}"
    typography: "{typography.label-md}"
    rounded: 1px
    padding: 8px 12px 10px 12px
    height: 45px
  button-outline:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    padding: 0px
    height: 41px
  button-ghost:
    textColor: "{colors.on-surface-subtle}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px 10px 12px
  card:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.label-lg}"
    rounded: 0px
    padding: 0px
---

# PlayCanvas Design System

## Overview

PlayCanvas describes itself as: “Build stunning games, 3D visualizations, AR/VR experiences and playable ads with PlayCanvas, the open source JavaScript engine powered by WebGL and WebGPU.” The interface is dark, built on **Cool Graphite (#20292B)** with **White (#FFFFFF)** text, and **Vivid Orange (#F16726)** as the main accent.

Type is set in **Proxima Nova**. Headlines run large with tight negative tracking; body text is 18px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [playcanvas.com](https://playcanvas.com/) on November 29, 2026 at 1440×900 and 390×844 from 257 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 17 roles.

- **Cool Graphite (#20292B):** Page background, seen 4 times. Token `background`, CSS `--color-bg`.
- **White (#FFFFFF):** Primary text and headings, seen 51 times. Token `on-surface`, CSS `--cc-bg`.
- **Cool Gray (#B1B8BA):** Secondary text, seen 12 times. Token `on-surface-variant`.
- **Cool Gray (#A2AAAC):** Muted text and metadata, seen 24 times. Token `on-surface-muted`, CSS `--color-text-secondary`.
- **Cyan (#5B7073):** Subtle text and placeholders, seen 7 times. Token `on-surface-subtle`.
- **Cool Charcoal (#182326):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`, CSS `--color-bg-deep`.
- **Cool Graphite (#283538):** Cards and panels, seen 1 time. Token `surface-container`, CSS `--color-bg-alt`.
- **Cool Graphite (#2C393C):** Hover and pressed fills, seen 13 times. Token `surface-container-high`, CSS `--color-bg-card`.
- **Near Black (#000000):** Highest raised elements, seen 1 time. Token `surface-container-highest`, CSS `--cc-btn-primary-hover-border-color`.
- **White 7% (#FFFFFF12):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Cool Charcoal 45% (#181F2173):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Cool Charcoal (#151B1C):** Borders and dividers, seen 6 times. Token `outline`.
- **White 12% (#FFFFFF1F):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Vivid Orange (#F16726):** Primary buttons and calls to action, seen 37 times. Token `primary`, CSS `--color-accent`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Dark Orange (#702F11):** Accent (CSS variable). Token `secondary`.
- **Vivid Orange (#D64E0E):** Accent (CSS variable). Token `tertiary`.

## Typography

**Proxima Nova** carries the whole interface. Fallback stack: `Proxima Nova, helvetica, sans-serif`.

- **headline-display:** Proxima Nova 64px at weight 700, line height 0.89, tracking -0.016em, uppercase (36px on mobile). Page title (h1).
- **headline-lg:** Proxima Nova 47px at weight 700, line height 0.94, tracking -0.021em. Section headings (h2).
- **headline-md:** Proxima Nova 20px at weight 400, line height 1.2. Sub-section headings.
- **body-md:** Proxima Nova 18px at weight 700, line height 1.22. Body text.
- **body-lg:** Proxima Nova 19px at weight 700, line height 1.17. Lead paragraphs.
- **body-sm:** Proxima Nova 14px at weight 400, line height 1.43. Secondary and small text.
- **label-lg:** Proxima Nova 16px at weight 400, line height 1.69. Large buttons and tabs.
- **label-md:** Proxima Nova 13px at weight 700, line height 2.08. Buttons, navigation and labels.
- **label-sm:** Proxima Nova 12px at weight 700, tracking 0.042em. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 31% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 10px, lg 18px, xl 60px.
- **Sections:** 96px vertical padding between major sections.
- **Gaps:** 14px is the most common gap in flex and grid layouts.
- **Page margin:** 72px on each side of full-width sections.
- **Breakpoints:** 640px, 750px, 751px, 1024px, 1070px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(24, 31, 33, 0.6) 8px 8px 2px 0px`

Hairline rings and inset highlights also appear: `rgba(255, 255, 255, 0.25) 0px 0px 0px 1px inset`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **sm (6px):** 120 elements.
- **full (9999px):** 64 elements.
- **md (8px):** 16 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“SIGN UP”):** #F16726 fill, #FFFFFF text, 16px/400, 6px radius, padding 0px.
- **button-primary-hover:** background #D64E0E, text #FFFFFF on hover.
- **button-secondary (“Engine”):** #F16726 fill, #5B7073 text, 13px/700, 1px radius, padding 8px 12px 10px 12px.
- **button-outline (“GET STARTED”):** #2C393C fill, #FFFFFF text, 16px/400, 6px radius, padding 0px.
- **button-ghost (“Engine”):** transparent fill, #5B7073 text, 13px/700, 8px radius, padding 8px 12px 10px 12px.
- **card:** #2C393C fill, #A2AAAC text, 16px/400, padding 0px, shadow `rgba(24, 31, 33, 0.6) 8px 8px 2px 0px`.

## Do's and Don'ts

- Do use #20292B for the page and lift surfaces in small steps: #182326, #283538, #2C393C, #000000.
- Do keep text in 4 levels: #FFFFFF, #B1B8BA, #A2AAAC, #5B7073.
- Do reserve #F16726 for primary actions and key highlights.
- Do set headlines in Proxima Nova with tight tracking (-0.016em).
- Do reuse the measured spacing steps (8px, 10px, 18px).
- Do make buttons and chips fully rounded (9999px); most other elements use 6px corners.
- Don't use #5B7073 for body text; it reaches 2.84:1 on #20292B. Keep it for large text or metadata.
- Don't introduce new font families beyond Proxima Nova.
- Don't use #F16726 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.2s, 0.1s, 0.25s, 0.15s. Longer ambient animations run 1s, 2s.

- **Easing:** `ease`, `ease-in-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/playcanvas.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
