---
version: alpha
name: Iconify Design
description: "Light interface measured from iconify.design: Inter type, dark cyan accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#3C3C43"
  on-background: "#3C3C43"
  on-surface-variant: "#67676C"
  surface-container-low: "#F8F8F8"
  overlay: "#8E96AA24"
  outline: "#D7D7D7"
  outline-variant: "#E2E2E3"
  primary: "#026C9C"
  on-primary: "#FFFFFF"
  secondary: "#BA3329"
  tertiary: "#0282BB"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.5
  headline-lg:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.33
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
rounded:
  sm: 8px
  md: 11px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 20px
  xl: 64px
  gutter: 8px
  margin: 32px
  container: 976px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
    height: 42px
  button-primary-hover:
    backgroundColor: "{colors.secondary}"
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
    height: 42px
  button-outline-hover:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-primary}"
  button-ghost:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
    height: 42px
---

# Iconify Design Design System

## Overview

Iconify Design describes itself as: “All popular icon sets, one framework” The interface is light, built on **White (#FFFFFF)** with **Cool Graphite (#3C3C43)** text, and **Dark Cyan (#026C9C)** as the main accent.

Type is set in **Inter**. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [iconify.design](https://iconify.design/) on November 29, 2026 at 1440×900 and 390×844 from 126 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **White (#FFFFFF):** Page background, seen 4 times. Token `background`, CSS `--vp-local-nav-bg-color`.
- **Cool Graphite (#3C3C43):** Primary text and headings, seen 17 times. Token `on-surface`, CSS `--vp-code-tab-hover-text-color`.
- **Slate (#67676C):** Secondary text, seen 3 times. Token `on-surface-variant`.
- **Snow (#F8F8F8):** Raised areas one step from the page, seen 4 times. Token `surface-container-low`, CSS `--vp-c-mute-light`.
- **Blue 14% (#8E96AA24):** Translucent fill for cards and controls, seen 1 time. Token `overlay`, CSS `--vp-badge-info-bg`.
- **Silver (#D7D7D7):** Borders and dividers, seen 4 times. Token `outline`.
- **Mist (#E2E2E3):** Secondary dividers, seen 1 time. Token `outline-variant`, CSS `--vp-code-block-divider-color`.
- **Dark Cyan (#026C9C):** Primary buttons and calls to action, seen 18 times. Token `primary`, CSS `--vp-c-note-1`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Red (#BA3329):** Accent (CSS variable). Token `secondary`.
- **Dark Cyan (#0282BB):** Accent (CSS variable). Token `tertiary`.

## Typography

**Inter** carries the whole interface. Fallback stack: `Inter, ui-sans-serif, system-ui, sans-serif`.

- **headline-display:** Inter 32px at weight 700, line height 1.5. Page title (h1).
- **headline-lg:** Inter 24px at weight 500, line height 1.33. Section headings (h2).
- **body-md:** Inter 16px at weight 400, line height 1.5. Body text.
- **label-md:** Inter 16px at weight 600, line height 1.5. Buttons, navigation and labels.
- **label-sm:** Inter 14px at weight 500. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (86% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 12px, lg 20px, xl 64px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 976px.
- **Page margin:** 32px on each side of full-width sections.
- **Breakpoints:** 375px, 480px, 500px, 600px, 639px, 640px, 650px, 767px, 768px, 769px, 960px, 976px, 980px, 1280px, 1440px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.04) 0px 1px 2px 0px, rgba(0, 0, 0, 0.06) 0px 1px 2px 0px`
- `rgba(0, 0, 0, 0.1) 0px 12px 32px 0px, rgba(0, 0, 0, 0.08) 0px 2px 6px 0px`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **sm (8px):** 24 elements.
- **full (9999px):** 8 elements.
- **md (11px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Getting Started”):** #026C9C fill, #FFFFFF text, 16px/600, 8px radius, padding 8px 16px, border 1px solid #026C9C.
- **button-primary-hover:** background #BA3329, text #FFFFFF on hover.
- **button-outline (“Latest Updates”):** #F8F8F8 fill, #3C3C43 text, 16px/600, 8px radius, padding 8px 16px, border 1px solid #D7D7D7.
- **button-outline-hover:** background #BA3329, text #FFFFFF on hover.
- **button-ghost (“Browse Icons”):** #F8F8F8 fill, #FFFFFF text, 16px/600, 8px radius, padding 8px 16px, border 1px solid #D7D7D7.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F8F8F8.
- Do keep text in 2 levels: #3C3C43, #67676C.
- Do reserve #026C9C for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 12px, 20px).
- Do make buttons and chips fully rounded (9999px); most other elements use 8px corners.
- Don't introduce new font families beyond Inter.
- Don't use #026C9C for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.5s, 0.25s, 0.2s.

- **Easing:** `ease`, `ease-in-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/iconify.design/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
