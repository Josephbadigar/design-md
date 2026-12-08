---
version: alpha
name: Netlify
description: "Light interface measured from netlify.com: Systemia type, vivid cyan accents, tonal surfaces and 360px corners."
colors:
  background: "#ECEAFF"
  surface: "#ECEAFF"
  on-surface: "#131619"
  on-background: "#131619"
  on-surface-variant: "#56534C"
  surface-container-low: "#F0EEEA"
  surface-container: "#E7E5E0"
  surface-container-high: "#F7F6F4"
  surface-container-highest: "#FFFFFF"
  overlay: "#3FB66B2E"
  outline: "#E7E5E0"
  outline-variant: "#01D4E5"
  primary: "#01D4E5"
  on-primary: "#131619"
  secondary: "#FFBC8A"
  tertiary: "#10DDC4"
typography:
  headline-display:
    fontFamily: Systemia
    fontSize: 80px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Systemia
    fontSize: 60px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.04em
  headline-md:
    fontFamily: Systemia
    fontSize: 45.5px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.04em
  headline-sm:
    fontFamily: Systemia
    fontSize: 42px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.04em
  title-lg:
    fontFamily: Systemia
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.02em
  body-md:
    fontFamily: Systemia
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Systemia
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
  caption:
    fontFamily: Systemia
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.35
  label-lg:
    fontFamily: Systemia
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: Systemia
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1
  label-sm:
    fontFamily: Systemia
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0.02em
  code:
    fontFamily: IBM Plex Mono
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.08em
  headline-display-mobile:
    fontFamily: Systemia
    fontSize: 49px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.04em
  headline-lg-mobile:
    fontFamily: Systemia
    fontSize: 41px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.04em
rounded:
  xs: 11.26px
  sm: 20px
  md: 30px
  lg: 52.3px
  xl: 360px
spacing:
  xs: 2.64px
  sm: 8px
  md: 12.66px
  lg: 24px
  xl: 45.36px
  gutter: 12px
  section: 86.4px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.xl}"
    padding: 10px 17px
    height: 39px
  button-primary-hover:
    backgroundColor: "#60DEEC"
  button-secondary:
    backgroundColor: "{colors.on-surface}"
    textColor: "#0000EE"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 0px
    height: 24px
  button-outline:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.xl}"
    padding: 11px 18px
    height: 39px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.caption}"
    rounded: 0px
    padding: 0px
  input-field:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 8px
  card:
    backgroundColor: "{colors.surface-container-highest}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 37px
    padding: 16px
  link:
    textColor: "{colors.on-surface}"
---

# Netlify Design System

## Overview

Netlify describes itself as: “Start with a prompt, agent, or code. Netlify gives you everything you need to create, share, and run your app at any scale.” The interface is light, built on **Pale Indigo (#ECEAFF)** with **Cool Charcoal (#131619)** text, and **Vivid Cyan (#01D4E5)** as the main accent.

Type is set in **Systemia**, with **IBM Plex Mono** for code. Headlines run large with tight negative tracking; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 360px.

Measured from [netlify.com](https://www.netlify.com/) on December 8, 2026 at 1440×900 and 390×844 from 376 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles.

- **Pale Indigo (#ECEAFF):** Page background. Token `background`.
- **Cool Charcoal (#131619):** Primary text and headings, seen 106 times. Token `on-surface`, CSS `--ntl-button-primary-text-color`.
- **Warm Slate (#56534C):** Secondary text, seen 32 times. Token `on-surface-variant`.
- **Warm Mist (#F0EEEA):** Raised areas one step from the page, seen 4 times. Token `surface-container-low`, CSS `--ntl-hues-warm-gray-100`.
- **Warm Mist (#E7E5E0):** Cards and panels, seen 1 time. Token `surface-container`, CSS `--ntl-color-bg-3`.
- **Snow (#F7F6F4):** Hover and pressed fills, seen 12 times. Token `surface-container-high`.
- **White (#FFFFFF):** Highest raised elements, seen 8 times. Token `surface-container-highest`.
- **Green 18% (#3FB66B2E):** Translucent fill for cards and controls, seen 5 times. Token `overlay`.
- **Warm Mist (#E7E5E0):** Borders and dividers, seen 21 times. Token `outline`, CSS `--ntl-color-bg-3`.
- **Vivid Cyan (#01D4E5):** Secondary dividers, seen 6 times. Token `outline-variant`, CSS `--search-loading-color`.
- **Vivid Cyan (#01D4E5):** Primary buttons and calls to action, seen 48 times. Token `primary`, CSS `--search-loading-color`.
- **Cool Charcoal (#131619):** Text and icons on primary. Token `on-primary`.
- **Light Orange (#FFBC8A):** Accent in the header, seen 1 time. Token `secondary`.
- **Vivid Teal (#10DDC4):** Accent (CSS variable). Token `tertiary`.

## Typography

**Systemia** and **IBM Plex Mono** (monospace) share the interface. Fallback stack: `Systemia, system-ui, Helvetica, sans-serif`.

- **headline-display:** Systemia 80px at weight 600, line height 1, tracking -0.04em (49px on mobile). Page title (h1).
- **headline-lg:** Systemia 60px at weight 600, line height 1, tracking -0.04em (41px on mobile). Section headings (h2).
- **headline-md:** Systemia 45.5px at weight 600, line height 1, tracking -0.04em. Sub-section headings.
- **headline-sm:** Systemia 42px at weight 600, line height 1, tracking -0.04em. Card and feature titles.
- **title-lg:** Systemia 32px at weight 600, line height 1, tracking -0.02em. Small titles.
- **body-md:** Systemia 16px at weight 400, line height 1.5. Body text.
- **body-sm:** Systemia 15px at weight 400, line height 1.5. Secondary and small text.
- **caption:** Systemia 14px at weight 400, line height 1.35. Captions and fine print.
- **label-lg:** Systemia 16px at weight 500, line height 1.5. Large buttons and tabs.
- **label-md:** Systemia 15px at weight 500, line height 1. Buttons, navigation and labels.
- **label-sm:** Systemia 14px at weight 500, line height 1.5, tracking 0.02em. Small labels and badges.
- **code:** IBM Plex Mono 10px at weight 400, line height 1.5, tracking 0.08em. Code and technical values.

## Layout

Spacing does not follow a strict grid: 45% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2.64px, sm 8px, md 12.66px, lg 24px, xl 45.36px.
- **Sections:** 86.4px vertical padding between major sections.
- **Gaps:** 12px is the most common gap in flex and grid layouts.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(19, 22, 25, 0.12) 0px 12px 40px -12px`
- `rgba(19, 22, 25, 0.06) 0px 10px 20px -5px`

## Shapes

Most elements use 360px corners. Measured radii, most used first:

- **xl (360px):** 176 elements.
- **xs (11.26px):** 24 elements.
- **lg (52.3px):** 16 elements.
- **sm (20px):** 12 elements.
- **md (30px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #01D4E5 fill, #131619 text, 15px/500, 360px radius, padding 10px 17px, border 2px solid #01D4E5.
- **button-primary-hover:** background #60DEEC, text #131619 on hover.
- **button-secondary (“Netlify”):** #131619 fill, #0000EE text, 16px/400, padding 0px.
- **button-outline (“Contact sales”):** transparent fill, #131619 text, 15px/500, 360px radius, padding 11px 18px, border 1px solid #131619.
- **button-ghost (“Close announcement bar”):** transparent fill, #131619 text, 14px/400, padding 0px.
- **input-field:** transparent fill, #131619 text, 16px/400, padding 8px.
- **card:** #FFFFFF fill, #131619 text, 16px/400, 37px radius, padding 16px, border 1px solid #E7E5E0, shadow `rgba(19, 22, 25, 0.06) 0px 10px 20px -5px`.
- **link:** transparent fill, #131619 text, padding 0px.

## Do's and Don'ts

- Do use #ECEAFF for the page and lift surfaces in small steps: #F0EEEA, #E7E5E0, #F7F6F4, #FFFFFF.
- Do keep text in 2 levels: #131619, #56534C.
- Do reserve #01D4E5 for primary actions and key highlights.
- Do set headlines in Systemia with tight tracking (-0.04em).
- Do reuse the measured spacing steps (8px, 12.66px, 24px).
- Do use 360px corners on most elements; larger surfaces also use 11.26px, 52.3px and 20px.
- Don't introduce new font families beyond Systemia and IBM Plex Mono.
- Don't use #01D4E5 for large backgrounds or body text.
- Don't make interface transitions slower than 0.6s.

## Motion

Interface transitions are quick: 0.06s, 0.2s, 0.1s, 0.6s.

- **Easing:** `linear`, `cubic-bezier(0.25, 0.1, 0.25, 1)`, `cubic-bezier(0.33, 1, 0.68, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/netlify.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
