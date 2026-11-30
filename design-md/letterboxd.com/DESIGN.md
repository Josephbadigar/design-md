---
version: alpha
name: Letterboxd
description: "Dark interface measured from letterboxd.com: GraphikWeb type with TiemposTextWeb, dark green accents, tonal surfaces and 3px corners."
colors:
  background: "#14181C"
  surface: "#14181C"
  on-surface: "#99AABB"
  on-background: "#99AABB"
  on-surface-strong: "#FFFFFF"
  on-surface-variant: "#DDEEFF"
  on-surface-muted: "#667788"
  surface-container-low: "#2C3440"
  overlay: "#FFFFFF40"
  outline: "#FFFFFF40"
  outline-variant: "#445566"
  primary: "#00AC1C"
  on-primary: "#FFFFFF"
  secondary: "#FF8000"
  tertiary: "#00C030"
  success: "#00E054"
typography:
  headline-display:
    fontFamily: GraphikWeb
    fontSize: 26px
    fontWeight: 300
    lineHeight: 1.23
  headline-lg:
    fontFamily: GraphikWeb
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1
  headline-md:
    fontFamily: TiemposTextWeb
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: GraphikWeb
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1
  body-lg:
    fontFamily: GraphikWeb
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.25
  body-sm:
    fontFamily: GraphikWeb
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
  caption:
    fontFamily: GraphikWeb
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: GraphikWeb
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.25
  label-md:
    fontFamily: GraphikWeb
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.75
  label-sm:
    fontFamily: GraphikWeb
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0.083em
rounded:
  sm: 3px
  md: 12px
  lg: 15px
spacing:
  xs: 3.88px
  sm: 5px
  md: 15px
  lg: 20px
  xl: 40px
  gutter: 20px
  section: 48px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: 4px
    padding: 0px 24px
    height: 42px
  button-primary-hover:
    backgroundColor: "#009D1A"
  button-secondary:
    backgroundColor: "#556677"
    textColor: "#C8D4E0"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 3.88px 12px
    height: 24px
  button-ghost:
    textColor: "#C8D4E0"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 3.88px 12px
  input-field:
    backgroundColor: "{colors.overlay}"
    textColor: "#556677"
    typography: "{typography.caption}"
    rounded: "{rounded.lg}"
    padding: 6px 30px 6px 10px
  link:
    textColor: "{colors.on-surface-muted}"
---

# Letterboxd Design System

## Overview

Letterboxd describes itself as: “Letterboxd is a social platform for sharing your taste in film. Use it as a diary to record your opinion about films as you watch them, or just to keep track of films you’ve seen in the past. Rate, review and tag films a” The interface is dark, built on **Cool Charcoal (#14181C)** with **Blue (#99AABB)** text, and **Dark Green (#00AC1C)** as the main accent.

Type is set in **GraphikWeb** and **TiemposTextWeb**. Headlines run large; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 3px.

Measured from [letterboxd.com](https://letterboxd.com/) on November 29, 2026 at 1440×900 and 390×844 from 456 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles.

- **Cool Charcoal (#14181C):** Page background, seen 2 times. Token `background`.
- **Blue (#99AABB):** Primary text and headings, seen 26 times. Token `on-surface`, CSS `--theme-button-destructive-text-content-color`.
- **White (#FFFFFF):** Headings and emphasis, seen 12 times. Token `on-surface-strong`, CSS `--theme-interactable-hover-content-color`.
- **Pale Blue (#DDEEFF):** Secondary text, seen 9 times. Token `on-surface-variant`, CSS `--theme-interactable-content-color`.
- **Blue (#667788):** Muted text and metadata, seen 9 times. Token `on-surface-muted`.
- **Deep Blue (#2C3440):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **White 25% (#FFFFFF40):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **White 25% (#FFFFFF40):** Borders and dividers, seen 9 times. Token `outline`.
- **Dark Blue (#445566):** Secondary dividers, seen 7 times. Token `outline-variant`, CSS `--panel-background`.
- **Dark Green (#00AC1C):** Primary buttons and calls to action, seen 1 time. Token `primary`, CSS `--theme-button-primary-surface-color`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Orange (#FF8000):** Accent (CSS variable). Token `secondary`.
- **Dark Green (#00C030):** Accent, seen 27 times. Token `tertiary`, CSS `--theme-watched-icon-color`.
- **Vivid Green (#00E054):** Success and positive states, seen 28 times. Token `success`, CSS `--poster-overlay-default-border-tint`.

## Typography

**GraphikWeb** and **TiemposTextWeb** share the interface. Fallback stack: `GraphikWeb, -apple-system, BlinkMacSystemFont, Segoe UI`. Other loaded fonts: TiemposHeadlineWeb, ColorEmoji.

- **headline-display:** GraphikWeb 26px at weight 300, line height 1.23. Page title (h1).
- **headline-lg:** GraphikWeb 24px at weight 400, line height 1. Section headings (h2).
- **headline-md:** TiemposTextWeb 22px at weight 700, line height 1.2. Sub-section headings.
- **body-md:** GraphikWeb 16px at weight 400, line height 1. Body text.
- **body-lg:** GraphikWeb 18px at weight 700, line height 1.25. Lead paragraphs.
- **body-sm:** GraphikWeb 13px at weight 400, line height 1.5. Secondary and small text.
- **caption:** GraphikWeb 12px at weight 400, line height 1.5. Captions and fine print.
- **label-lg:** GraphikWeb 16px at weight 700, line height 1.25. Large buttons and tabs.
- **label-md:** GraphikWeb 13px at weight 700, line height 1.75. Buttons, navigation and labels.
- **label-sm:** GraphikWeb 12px at weight 700, line height 1, tracking 0.083em. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 26% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 3.88px, sm 5px, md 15px, lg 20px, xl 40px.
- **Sections:** 48px vertical padding between major sections.
- **Gaps:** 20px is the most common gap in flex and grid layouts.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#2C3440):

- `rgba(221, 238, 255, 0.25) 0px 0px 0px 1px inset`
- `rgba(20, 24, 28, 0.125) 0px 0px 1px 1px inset`
- `rgba(255, 255, 255, 0.1) 0px 1px 0px 0px inset`

A few raised panels add a soft drop shadow: `color(srgb 1 1 1 / 0.1) 0px 1px 0px 0px inset, color(srgb 0 0 0 / 0.25) 0px 1px 2px 0px`.

## Shapes

Most elements use 3px corners. Measured radii, most used first:

- **sm (3px):** 92 elements.
- **md (12px):** 4 elements.
- **lg (15px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started — it‘s free!”):** #00AC1C fill, #FFFFFF text, 18px/700, 4px radius, padding 0px 24px, shadow `rgba(255, 255, 255, 0.1) 0px 1px 0px 0px inset`.
- **button-primary-hover:** background #009D1A, text #FFFFFF on hover.
- **button-secondary (“Browse shelves”):** #556677 fill, #C8D4E0 text, 13px/700, 12px radius, padding 3.88px 12px, shadow `color(srgb 1 1 1 / 0.1) 0px 1px 0px 0px inset, color(srgb 0 0 0 / 0.25) 0px 1px 2px 0px`.
- **button-ghost (“Browse shelves”):** transparent fill, #C8D4E0 text, 13px/700, 12px radius, padding 3.88px 12px, shadow `color(srgb 1 1 1 / 0.1) 0px 1px 0px 0px inset, color(srgb 0 0 0 / 0.25) 0px 1px 2px 0px`.
- **input-field:** #FFFFFF40 fill, #556677 text, 12px/400, 15px radius, padding 6px 30px 6px 10px.
- **link:** transparent fill, #667788 text, padding 0px.

## Do's and Don'ts

- Do use #14181C for the page and lift surfaces in small steps: #2C3440.
- Do keep text in 4 levels: #99AABB, #FFFFFF, #DDEEFF, #667788.
- Do reserve #00AC1C for primary actions and key highlights.
- Do reuse the measured spacing steps (5px, 15px, 20px).
- Do use 3px corners on most elements; larger surfaces also use 12px and 15px.
- Don't use #667788 for body text; it reaches 3.87:1 on #14181C. Keep it for large text or metadata.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond GraphikWeb and TiemposTextWeb.
- Don't use #00AC1C for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.5s, 0.1s, 0.333333s, 0.2s.

- **Easing:** `cubic-bezier(0.19, 1, 0.22, 1)`, `ease-in`, `linear`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/letterboxd.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
