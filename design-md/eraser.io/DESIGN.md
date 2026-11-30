---
version: alpha
name: Eraser
description: "Light interface measured from eraser.io: Inter var type with system-ui, blue accents, tonal surfaces and 3px corners."
colors:
  background: "#FCFBF9"
  surface: "#FCFBF9"
  on-surface: "#242424"
  on-background: "#242424"
  on-surface-variant: "#3A3A3A"
  on-surface-muted: "#666666"
  on-surface-subtle: "#878787"
  surface-container-low: "#FDFDFD"
  surface-container: "#F2FAFB"
  surface-container-high: "#F2F6E8"
  surface-container-highest: "#D0D0D0"
  overlay: "#2866DF1C"
  overlay-strong: "#B4780A1C"
  outline: "#D0D0D0"
  outline-variant: "#ECECEC"
  primary: "#2866DF"
  on-primary: "#FFFFFF"
  inverse-surface: "#171717"
  secondary: "#EC2C40"
  tertiary: "#00A9E5"
typography:
  headline-display:
    fontFamily: Inter var
    fontSize: 78px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.045em
  headline-lg:
    fontFamily: Inter var
    fontSize: 44px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.035em
  body-md:
    fontFamily: Inter var
    fontSize: 21px
    fontWeight: 600
    lineHeight: 0.95
    letterSpacing: -0.02em
  body-sm:
    fontFamily: Inter var
    fontSize: 9px
    fontWeight: 400
    lineHeight: 1.3
  caption:
    fontFamily: system-ui
    fontSize: 8px
    fontWeight: 400
    lineHeight: 1.25
  label-lg:
    fontFamily: Inter var
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.33
  label-md:
    fontFamily: Inter var
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  label-sm:
    fontFamily: Inter var
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.25
  code:
    fontFamily: ui-monospace
    fontSize: 11px
    fontWeight: 500
    lineHeight: 1.82
    letterSpacing: 0.1em
  headline-display-mobile:
    fontFamily: Inter var
    fontSize: 58px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.045em
rounded:
  sm: 3px
  md: 5px
  lg: 8px
  xl: 12px
  full: 9999px
spacing:
  xs: 4px
  sm: 5px
  md: 10px
  lg: 26px
  xl: 40px
  gutter: 10px
  section: 88px
  margin: 40px
components:
  button-primary:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: 7px 14px
    height: 36px
  button-primary-hover:
    backgroundColor: "{colors.on-surface}"
  button-outline:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.lg}"
    padding: 10px 18px
    height: 42px
  button-outline-hover:
    backgroundColor: "#F6F6F6"
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: 7px 14px
    height: 36px
  card:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.xl}"
    padding: 26px
  link:
    textColor: "{colors.on-surface-muted}"
---

# Eraser Design System

## Overview

Eraser describes itself as: “Eraser is the AI-native architecture platform: models, maps, diagrams, harnesses and agents grounded in your cloud, code, network, CMDB and docs.” The interface is light, built on **Snow (#FCFBF9)** with **Graphite (#242424)** text, and **Blue (#2866DF)** as the main accent.

Type is set in **Inter var** and **system-ui**, with **ui-monospace** for code. Headlines run large with tight negative tracking; body text is 21px. Depth comes from soft drop shadows. Corners are mostly 3px.

Measured from [eraser.io](https://www.eraser.io/) on November 29, 2026 at 1440×900 and 390×844 from 406 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 18 roles.

- **Snow (#FCFBF9):** Page background, seen 2 times. Token `background`, CSS `--site-sheet`.
- **Graphite (#242424):** Primary text and headings, seen 37 times. Token `on-surface`, CSS `--grey-1500-constant`.
- **Graphite (#3A3A3A):** Secondary text, seen 38 times. Token `on-surface-variant`, CSS `--grey-1300`.
- **Slate (#666666):** Muted text and metadata, seen 56 times. Token `on-surface-muted`, CSS `--grey-1100-constant`.
- **Gray (#878787):** Subtle text and placeholders, seen 13 times. Token `on-surface-subtle`, CSS `--grey-1000-constant`.
- **Snow (#FDFDFD):** Raised areas one step from the page, seen 32 times. Token `surface-container-low`.
- **Cool Snow (#F2FAFB):** Cards and panels, seen 2 times. Token `surface-container`.
- **Mist (#F2F6E8):** Hover and pressed fills, seen 1 time. Token `surface-container-high`.
- **Silver (#D0D0D0):** Highest raised elements, seen 2 times. Token `surface-container-highest`.
- **Blue 11% (#2866DF1C):** Translucent fill for cards and controls, seen 2 times. Token `overlay`.
- **Dark Orange 11% (#B4780A1C):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Silver (#D0D0D0):** Borders and dividers, seen 27 times. Token `outline`.
- **Mist (#ECECEC):** Secondary dividers, seen 8 times. Token `outline-variant`, CSS `--grey-500-constant`.
- **Blue (#2866DF):** Brand accent (CSS variable), seen 5 times. Token `primary`, CSS `--blue-primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Charcoal (#171717):** High-contrast fills, seen 4 times. Token `inverse-surface`.
- **Vivid Red (#EC2C40):** Accent in the logo, seen 1 time. Token `secondary`, CSS `--red`.
- **Vivid Cyan (#00A9E5):** Accent in the logo, seen 1 time. Token `tertiary`, CSS `--blue-eraser`.

## Typography

**Inter var**, **system-ui** and **ui-monospace** (monospace) share the interface. Fallback stack: `Inter var, -apple-system, BlinkMacSystemFont, Segoe UI`.

- **headline-display:** Inter var 78px at weight 600, line height 1.05, tracking -0.045em (58px on mobile). Page title (h1).
- **headline-lg:** Inter var 44px at weight 600, line height 1.1, tracking -0.035em. Section headings (h2).
- **body-md:** Inter var 21px at weight 600, line height 0.95, tracking -0.02em. Body text.
- **body-sm:** Inter var 9px at weight 400, line height 1.3. Secondary and small text.
- **caption:** system-ui 8px at weight 400, line height 1.25. Captions and fine print.
- **label-lg:** Inter var 15px at weight 600, line height 1.33. Large buttons and tabs.
- **label-md:** Inter var 14px at weight 400, line height 1.43. Buttons, navigation and labels.
- **label-sm:** Inter var 12px at weight 600, line height 1.25. Small labels and badges.
- **code:** ui-monospace 11px at weight 500, line height 1.82, tracking 0.1em, uppercase. Code and technical values.

## Layout

Spacing does not follow a strict grid: 27% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 5px, md 10px, lg 26px, xl 40px.
- **Sections:** 88px vertical padding between major sections.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Page margin:** 40px on each side of full-width sections.
- **Breakpoints:** 767px, 768px, 991px, 992px, 1159px, 1199px, 1259px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(236, 236, 236, 0.5) 0px 1px 0px 0px, rgba(23, 23, 23, 0.05) 0px 0px 6px 0px`

## Shapes

Most elements use 3px corners. Measured radii, most used first:

- **sm (3px):** 64 elements.
- **xl (12px):** 60 elements.
- **lg (8px):** 48 elements.
- **md (5px):** 32 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Try Eraser”):** #171717 fill, #FFFFFF text, 14px/600, 8px radius, padding 7px 14px.
- **button-primary-hover:** background #242424, text #FFFFFF on hover.
- **button-outline (“Book a demo”):** transparent fill, #242424 text, 15px/600, 8px radius, padding 10px 18px, border 1px solid #171717.
- **button-outline-hover:** background #F6F6F6, text #242424 on hover.
- **button-ghost (“Book Demo”):** transparent fill, #242424 text, 14px/600, 8px radius, padding 7px 14px, border 1px solid #A5A5A5.
- **card:** #FFFFFF fill, #242424 text, 14px/400, 12px radius, padding 26px, border 1px solid #D0D0D0, shadow `rgba(236, 236, 236, 0.5) 0px 1px 0px 0px, rgba(23, 23, 23, 0.05) 0px 0px 6px 0px`.
- **link:** transparent fill, #666666 text, padding 0px.

## Do's and Don'ts

- Do use #FCFBF9 for the page and lift surfaces in small steps: #FDFDFD, #F2FAFB, #F2F6E8, #D0D0D0.
- Do keep text in 4 levels: #242424, #3A3A3A, #666666, #878787.
- Do use #2866DF as the brand accent: header, logo and key highlights.
- Do set headlines in Inter var with tight tracking (-0.045em).
- Do reuse the measured spacing steps (5px, 10px, 26px).
- Do use 3px corners on most elements; larger surfaces also use 12px, 8px and 5px.
- Don't use #878787 for body text; it reaches 3.47:1 on #FCFBF9. Keep it for large text or metadata.
- Don't introduce new font families beyond Inter var, system-ui and ui-monospace.
- Don't use #2866DF for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.15s, 0.2s. Longer ambient animations run 7s, 6s, 4s.

- **Easing:** `ease`, `ease-in-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/eraser.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
