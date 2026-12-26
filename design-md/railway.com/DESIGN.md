---
version: alpha
name: Railway
description: "Dark monochrome interface measured from railway.com: Inter type, tonal surfaces and 4px corners."
colors:
  background: "#0C1837"
  surface: "#0C1837"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#F7F7F8"
  on-surface-muted: "#A1A0AB"
  on-surface-subtle: "#8888A0"
  surface-container-low: "#1C1A29"
  surface-container: "#13111C"
  surface-container-high: "#252134"
  overlay: "#4B92961F"
  overlay-strong: "#BF92EC3D"
  outline: "#312C45"
  outline-variant: "#FFFFFF26"
  primary: "#F7F7F8"
  on-primary: "#13111C"
  secondary: "#6B42C2"
  tertiary: "#A667E4"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 450
    lineHeight: 1.17
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: 450
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: 450
    lineHeight: 1.33
    letterSpacing: -0.02em
  body-md:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: -0.005em
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.54
  label-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.63
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  label-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.54
  code:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0.08em
  headline-display-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: 450
    lineHeight: 1.25
    letterSpacing: -0.02em
rounded:
  sm: 2px
  md: 4px
  lg: 6px
  xl: 8px
  full: 9999px
spacing:
  xs: 2px
  sm: 6px
  md: 16px
  lg: 32px
  xl: 64px
  gutter: 8px
  section: 64px
  margin: 16px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: 35px
    padding: 12px 20px
    height: 50px
  button-primary-hover:
    backgroundColor: "#E0E0E2"
  button-outline:
    backgroundColor: "#00000033"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-lg}"
    rounded: 35px
    padding: 12px 20px
    height: 50px
  button-outline-hover:
    backgroundColor: "{colors.primary}"
    textColor: "#1C1A28"
  button-ghost:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.lg}"
    padding: 6px 12px
  link:
    textColor: "{colors.on-surface-subtle}"
---

# Railway Design System

## Overview

Railway describes itself as: “Railway is a full-stack cloud for deploying web apps, servers, databases, and more with automatic scaling, monitoring, and security.” The interface is dark, built on **Deep Blue (#0C1837)** with **White (#FFFFFF)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Inter**, with **JetBrains Mono** for code. Headlines run large with tight negative tracking; body text is 18px. Depth comes from soft drop shadows. Corners are mostly 4px.

Measured from [railway.com](https://railway.com/) on December 25, 2026 at 1440×900 and 390×844 from 413 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 16 roles.

- **Deep Blue (#0C1837):** Page background. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 20 times. Token `on-surface`, CSS `--osano-button-reject-all-foreground-color`.
- **Snow (#F7F7F8):** Secondary text, seen 26 times. Token `on-surface-variant`, CSS `--gray-950`.
- **Cool Gray (#A1A0AB):** Muted text and metadata, seen 20 times. Token `on-surface-muted`, CSS `--gray-600`.
- **Indigo (#8888A0):** Subtle text and placeholders, seen 37 times. Token `on-surface-subtle`.
- **Cool Charcoal (#1C1A29):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`, CSS `--agents-float`.
- **Cool Charcoal (#13111C):** Cards and panels, seen 2 times. Token `surface-container`, CSS `--osano-toggle-on-thumb-color`.
- **Deep Violet (#252134):** Hover and pressed fills, seen 1 time. Token `surface-container-high`.
- **Cyan 12% (#4B92961F):** Translucent fill for cards and controls, seen 3 times. Token `overlay`.
- **Light Violet 24% (#BF92EC3D):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Dark Violet (#312C45):** Borders and dividers, seen 3 times. Token `outline`.
- **White 15% (#FFFFFF26):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Snow (#F7F7F8):** Primary buttons and calls to action, seen 46 times. Token `primary`, CSS `--gray-950`.
- **Cool Charcoal (#13111C):** Text and icons on primary. Token `on-primary`.
- **Violet (#6B42C2):** Accent on large areas. Token `secondary`.
- **Violet (#A667E4):** Accent in text, fills and borders, seen 3 times. Token `tertiary`, CSS `--pink-600`.

## Typography

**Inter** and **JetBrains Mono** (monospace) share the interface. Fallback stack: `Inter, -apple-system, BlinkMacSystemFont, Segoe UI`.

- **headline-display:** Inter 48px at weight 450, line height 1.17, tracking -0.02em (32px on mobile). Page title (h1).
- **headline-lg:** Inter 40px at weight 450, line height 1.2, tracking -0.02em. Section headings (h2).
- **headline-md:** Inter 36px at weight 450, line height 1.33, tracking -0.02em. Sub-section headings.
- **body-md:** Inter 18px at weight 500, line height 1.6, tracking -0.005em. Body text.
- **body-sm:** Inter 13px at weight 400, line height 1.54. Secondary and small text.
- **label-lg:** Inter 16px at weight 400, line height 1.63. Large buttons and tabs.
- **label-md:** Inter 14px at weight 500, line height 1.43. Buttons, navigation and labels.
- **label-sm:** Inter 13px at weight 500, line height 1.54. Small labels and badges.
- **code:** JetBrains Mono 12px at weight 400, line height 1, tracking 0.08em. Code and technical values.

## Layout

Spacing does not follow a strict grid: 60% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 6px, md 16px, lg 32px, xl 64px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Page margin:** 16px on each side of full-width sections.
- **Breakpoints:** 376px, 768px, 1200px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **md (4px):** 268 elements.
- **lg (6px):** 72 elements.
- **xl (8px):** 20 elements.
- **sm (2px):** 12 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Deploy”):** #F7F7F8 fill, #13111C text, 16px/500, 35px radius, padding 12px 20px, shadow `rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`.
- **button-primary-hover:** background #E0E0E2, text #13111C on hover.
- **button-outline (“Connect your agent”):** #00000033 fill, #F7F7F8 text, 16px/500, 35px radius, padding 12px 20px, border 1px solid #F7F7F8.
- **button-outline-hover:** background #F7F7F8, text #1C1A28 on hover.
- **button-ghost (“Product”):** transparent fill, #F7F7F8 text, 16px/400, 6px radius, padding 6px 12px.
- **link:** transparent fill, #8888A0 text, padding 0px.

## Do's and Don'ts

- Do use #0C1837 for the page and lift surfaces in small steps: #1C1A29, #13111C, #252134.
- Do keep text in 4 levels: #FFFFFF, #F7F7F8, #A1A0AB, #8888A0.
- Do let contrast carry emphasis; primary actions use #F7F7F8 on #0C1837.
- Do set headlines in Inter with tight tracking (-0.02em).
- Do reuse the measured spacing steps (6px, 16px, 32px).
- Do use 4px corners on most elements; larger surfaces also use 6px, 8px and 2px.
- Don't introduce new font families beyond Inter and JetBrains Mono.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s, 0.15s, 0.05s. Longer ambient animations run 3s.

- **Easing:** `ease`, `cubic-bezier(0.4, 0, 0.2, 1)`, `ease-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/railway.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
