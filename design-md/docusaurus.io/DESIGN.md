---
version: alpha
name: Docusaurus
description: "Light interface measured from docusaurus.io: system-ui type, teal accents, tonal surfaces and 12.8px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#1C1E21"
  on-background: "#1C1E21"
  on-surface-strong: "#000000"
  on-surface-variant: "#606770"
  surface-container-low: "#EBEDF0"
  outline: "#D6D6E7"
  outline-variant: "#25C19F"
  primary: "#25C19F"
  on-primary: "#000000"
  secondary: "#54C7EC"
  tertiary: "#102445"
typography:
  headline-display:
    fontFamily: system-ui
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.25
  headline-lg:
    fontFamily: system-ui
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.25
  headline-md:
    fontFamily: system-ui
    fontSize: 22.5px
    fontWeight: 700
    lineHeight: 1.5
  headline-sm:
    fontFamily: system-ui
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.25
  body-md:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
  body-sm:
    fontFamily: system-ui
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.65
  label-md:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.65
  headline-display-mobile:
    fontFamily: system-ui
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.25
rounded:
  sm: 6.4px
  md: 8px
  lg: 12.8px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 38.4px
  margin: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.headline-md}"
    rounded: "{rounded.sm}"
    padding: 9.6px 38.4px
    height: 55px
  button-primary-hover:
    backgroundColor: "#21B091"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.headline-md}"
    rounded: "{rounded.sm}"
    padding: 9.6px 38.4px
    height: 55px
  button-secondary-hover:
    backgroundColor: "#4CB3D4"
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px 8px
    height: 38px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  card:
    backgroundColor: "{colors.on-surface-strong}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.surface-container-low}"
---

# Docusaurus Design System

## Overview

Docusaurus describes itself as: “An optimized site generator in React. Docusaurus helps you to move fast and write content. Build documentation websites, blogs, marketing pages, and more.” The interface is light, built on **White (#FFFFFF)** with **Charcoal (#1C1E21)** text, and **Teal (#25C19F)** as the main accent.

Type is set in **system-ui**. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 12.8px.

Measured from [docusaurus.io](https://docusaurus.io/) on November 29, 2026 at 1440×900 and 390×844 from 149 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles, plus gradient stops #833AB4, #FD1D1D, #FCB045.

- **White (#FFFFFF):** Page background, seen 12 times. Token `background`, CSS `--ifm-background-surface-color`.
- **Charcoal (#1C1E21):** Primary text and headings, seen 32 times. Token `on-surface`, CSS `--ifm-navbar-link-color`.
- **Near Black (#000000):** Headings and emphasis, seen 4 times. Token `on-surface-strong`.
- **Cool Slate (#606770):** Secondary text, seen 19 times. Token `on-surface-variant`.
- **Mist (#EBEDF0):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Cool Silver (#D6D6E7):** Borders and dividers, seen 1 time. Token `outline`.
- **Teal (#25C19F):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Teal (#25C19F):** Primary buttons and calls to action, seen 2 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Cyan (#54C7EC):** Secondary buttons, seen 2 times. Token `secondary`.
- **Deep Blue (#102445):** Accent (CSS variable). Token `tertiary`.

## Typography

**system-ui** carries the whole interface. Fallback stack: `-apple-system, BlinkMacSystemFont, Segoe UI, Ubuntu Sans`.

- **headline-display:** system-ui 60px at weight 700, line height 1.25 (36px on mobile). Page title (h1).
- **headline-lg:** system-ui 24px at weight 700, line height 1.25. Section headings (h2).
- **headline-md:** system-ui 22.5px at weight 700, line height 1.5. Sub-section headings.
- **headline-sm:** system-ui 20px at weight 700, line height 1.25. Card and feature titles.
- **body-md:** system-ui 16px at weight 400, line height 1.65. Body text.
- **body-sm:** system-ui 15px at weight 400, line height 1.65. Secondary and small text.
- **label-md:** system-ui 16px at weight 500, line height 1.65. Buttons, navigation and labels.

## Layout

Spacing follows a 4px grid: 92% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 32px, xl 38.4px.
- **Page margin:** 32px on each side of full-width sections.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.1) 0px 1px 2px 0px`

## Shapes

Most elements use 12.8px corners. Measured radii, most used first:

- **lg (12.8px):** 36 elements.
- **sm (6.4px):** 8 elements.
- **md (8px):** 4 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get Started”):** #25C19F fill, #000000 text, 22.4px/700, 6.4px radius, padding 9.6px 38.4px, border 1px solid #25C19F.
- **button-primary-hover:** background #21B091, text #000000 on hover.
- **button-secondary (“Try a Demo”):** #54C7EC fill, #000000 text, 22.4px/700, 6.4px radius, padding 9.6px 38.4px, border 1px solid #54C7EC.
- **button-secondary-hover:** background #4CB3D4, text #000000 on hover.
- **button-outline (“Search Ctrl K”):** #EBEDF0 fill, #606770 text, 16px/400, 8px radius, padding 0px 8px, border 1px solid #D6D6E7.
- **button-ghost (“3.10.2”):** transparent fill, #1C1E21 text, 16px/500, padding 0px.
- **card:** #000000 fill, #1C1E21 text, 16px/400, padding 0px.
- **link:** transparent fill, #EBEDF0 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #EBEDF0.
- Do keep text in 3 levels: #1C1E21, #000000, #606770.
- Do reserve #25C19F for primary actions and key highlights.
- Do keep spacing on the 4px grid.
- Do use 12.8px corners on most elements; larger surfaces also use 6.4px and 8px.
- Don't introduce new font families beyond system-ui.
- Don't use #25C19F for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s, 0.1s.

- **Easing:** `cubic-bezier(0.08, 0.52, 0.52, 1)`, `ease`, `cubic-bezier(0, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/docusaurus.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
