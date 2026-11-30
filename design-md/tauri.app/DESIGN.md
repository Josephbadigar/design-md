---
version: alpha
name: Tauri
description: "Light interface measured from tauri.app: system-ui type, dark blue accents, tonal surfaces and 8px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#23262F"
  on-background: "#23262F"
  on-surface-strong: "#111111"
  on-surface-variant: "#17181C"
  on-surface-muted: "#555962"
  surface-container-low: "#F6F7F9"
  surface-container: "#FCE8EF"
  surface-container-high: "#F7ECD4"
  surface-container-highest: "#F6E8FC"
  outline: "#D5D7DD"
  outline-variant: "#EDEEF3"
  primary: "#0963B5"
  on-primary: "#FFFFFF"
  secondary: "#3B61B0"
  tertiary: "#0000EE"
typography:
  headline-display:
    fontFamily: system-ui
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.75
  headline-lg:
    fontFamily: system-ui
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
  headline-md:
    fontFamily: system-ui
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.75
  body-md:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.75
  label-lg:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.2
  label-md:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.75
  label-sm:
    fontFamily: system-ui
    fontSize: 10.5px
    fontWeight: 600
    lineHeight: 1.75
rounded:
  sm: 4px
  md: 8px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 40px
  gutter: 8px
  margin: 24px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 15px 20px
    height: 56px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 1px 8px 1px 12px
    height: 40px
  button-outline-hover:
    textColor: "{colors.on-surface-variant}"
  button-ghost:
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 15px 20px
  input-field:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 10px 32px 10px 26px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 40px
  link:
    textColor: "{colors.on-surface-muted}"
---

# Tauri Design System

## Overview

Tauri describes itself as: “The cross-platform app building toolkit” The interface is light, built on **White (#FFFFFF)** with **Cool Graphite (#23262F)** text, and **Dark Blue (#0963B5)** as the main accent.

Type is set in **system-ui**. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 8px.

Measured from [tauri.app](https://tauri.app/) on November 29, 2026 at 1440×900 and 390×844 from 255 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 15 roles.

- **White (#FFFFFF):** Page background, seen 7 times. Token `background`, CSS `--sl-badge-success-text`.
- **Cool Graphite (#23262F):** Primary text and headings, seen 13 times. Token `on-surface`, CSS `--ec-frm-inlBtnBrd`.
- **Charcoal (#111111):** Headings and emphasis, seen 2 times. Token `on-surface-strong`.
- **Charcoal (#17181C):** Secondary text, seen 11 times. Token `on-surface-variant`.
- **Cool Slate (#555962):** Muted text and metadata, seen 8 times. Token `on-surface-muted`.
- **Snow (#F6F7F9):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`, CSS `--ec-codeBg`.
- **Pale Pink (#FCE8EF):** Cards and panels, seen 1 time. Token `surface-container`, CSS `--sl-color-red-low`.
- **Pale Amber (#F7ECD4):** Hover and pressed fills, seen 2 times. Token `surface-container-high`.
- **Pale Purple (#F6E8FC):** Highest raised elements, seen 1 time. Token `surface-container-highest`, CSS `--sl-color-purple-low`.
- **Cool Silver (#D5D7DD):** Borders and dividers, seen 6 times. Token `outline`.
- **Cool Mist (#EDEEF3):** Secondary dividers, seen 3 times. Token `outline-variant`, CSS `--sl-color-hairline-shade`.
- **Dark Blue (#0963B5):** Primary buttons and calls to action, seen 15 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Blue (#3B61B0):** Accent in text, fills and borders, seen 3 times. Token `secondary`.
- **Vivid Indigo (#0000EE):** Accent in text, fills and borders, seen 3 times. Token `tertiary`.

## Typography

**system-ui** carries the whole interface. Fallback stack: `-apple-system, BlinkMacSystemFont, Segoe UI, Roboto`.

- **headline-display:** system-ui 32px at weight 600, line height 1.75. Page title (h1).
- **headline-lg:** system-ui 24px at weight 600, line height 1.2. Section headings (h2).
- **headline-md:** system-ui 20px at weight 600, line height 1.75. Sub-section headings.
- **body-md:** system-ui 16px at weight 400, line height 1.75. Body text.
- **label-lg:** system-ui 16px at weight 600, line height 1.2. Large buttons and tabs.
- **label-md:** system-ui 14px at weight 400, line height 1.75. Buttons, navigation and labels.
- **label-sm:** system-ui 10.5px at weight 600, line height 1.75. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (81% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 20px, xl 40px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Page margin:** 24px on each side of full-width sections.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgb(213, 215, 221) 0px 2px 0px 0px`
- `oklch(0.5 0.15 253) 0px 2px 0px 0px`

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **md (8px):** 28 elements.
- **sm (4px):** 24 elements.
- **full (9999px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started”):** #0963B5 fill, #FFFFFF text, 16px/400, 15984px radius, padding 15px 20px, border 1px solid #0963B5.
- **button-outline (“Search Ctrl K”):** #FFFFFF fill, #23262F text, 14px/400, 8px radius, padding 1px 8px 1px 12px, border 1px solid #D5D7DD.
- **button-outline-hover:** background #FFFFFF, text #17181C on hover.
- **button-ghost (“Get started”):** transparent fill, #FFFFFF text, 16px/400, 15984px radius, padding 15px 20px.
- **input-field:** transparent fill, #23262F text, 14px/400, padding 10px 32px 10px 26px.
- **card:** #FFFFFF fill, #23262F text, 16px/400, 8px radius, padding 40px, border 1px solid #D5D7DD.
- **link:** transparent fill, #555962 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F6F7F9, #FCE8EF, #F7ECD4, #F6E8FC.
- Do keep text in 4 levels: #23262F, #111111, #17181C, #555962.
- Do reserve #0963B5 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 20px).
- Do use 8px corners on most elements; larger surfaces also use 4px.
- Don't introduce new font families beyond system-ui.
- Don't use #0963B5 for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s. Longer ambient animations run 1s, 3s.

- **Easing:** `ease`, `cubic-bezier(0.25, 0.46, 0.45, 0.94)`, `ease-in-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/tauri.app/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
