---
version: alpha
name: Ark UI
description: "Light interface measured from ark-ui.com: Wix Madefor Text type, vivid red accents, tonal surfaces and 6px corners."
colors:
  background: "#FDFDFC"
  surface: "#FDFDFC"
  on-surface: "#21201C"
  on-background: "#21201C"
  on-surface-variant: "#63635E"
  on-surface-muted: "#B5B3AD"
  surface-container-low: "#FFFFFF"
  outline: "#E9E8E6"
  outline-variant: "#19140035"
  primary: "#EB5E41"
  on-primary: "#FFFFFF"
  secondary: "#FF7B72"
  tertiary: "#79C0FF"
typography:
  headline-display:
    fontFamily: Wix Madefor Text
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Wix Madefor Text
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.22
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Wix Madefor Text
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.33
  headline-sm:
    fontFamily: Wix Madefor Text
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: Wix Madefor Text
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Wix Madefor Text
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.56
  body-sm:
    fontFamily: Wix Madefor Text
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  label-md:
    fontFamily: Wix Madefor Text
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
  label-sm:
    fontFamily: Wix Madefor Text
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  code:
    fontFamily: ui-monospace
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: Wix Madefor Text
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Wix Madefor Text
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.27
rounded:
  sm: 4px
  md: 6px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 48px
  gutter: 8px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.sm}"
    padding: 0px 28px
    height: 64px
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 0px 12px
    height: 36px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.sm}"
    padding: 0px 28px
    height: 64px
  card:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px
---

# Ark UI Design System

## Overview

Ark UI describes itself as: “A headless UI library with over 45+ components designed to build reusable, scalable Design Systems that works for a wide range of JS frameworks.” The interface is light, built on **Snow (#FDFDFC)** with **Charcoal (#21201C)** text, and **Vivid Red (#EB5E41)** as the main accent.

Type is set in **Wix Madefor Text**, with **ui-monospace** for code. Headlines run large with tight negative tracking; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 6px.

Measured from [ark-ui.com](https://ark-ui.com/) on November 29, 2026 at 1440×900 and 390×844 from 314 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **Snow (#FDFDFC):** Page background, seen 1 time. Token `background`.
- **Charcoal (#21201C):** Primary text and headings, seen 31 times. Token `on-surface`, CSS `--colors-gray-12`.
- **Slate (#63635E):** Secondary text, seen 32 times. Token `on-surface-variant`, CSS `--colors-gray-light-11`.
- **Warm Gray (#B5B3AD):** Muted text and metadata, seen 3 times. Token `on-surface-muted`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 18 times. Token `surface-container-low`, CSS `--colors-coral-fg`.
- **Mist (#E9E8E6):** Borders and dividers, seen 17 times. Token `outline`, CSS `--colors-gray-4`.
- **Deep Amber 21% (#19140035):** Secondary dividers, seen 2 times. Token `outline-variant`.
- **Vivid Red (#EB5E41):** Primary buttons and calls to action, seen 22 times. Token `primary`, CSS `--colors-coral-9`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Light Red (#FF7B72):** Accent in text, fills and borders, seen 22 times. Token `secondary`.
- **Light Blue (#79C0FF):** Accent in text, fills and borders, seen 9 times. Token `tertiary`.

## Typography

**Wix Madefor Text** and **ui-monospace** (monospace) share the interface. Fallback stack: `Wix Madefor Text, Wix Madefor Text Fallback, ui-sans-serif, system-ui`. Other loaded fonts: Roboto Mono.

- **headline-display:** Wix Madefor Text 60px at weight 700, line height 1.2, tracking -0.02em (36px on mobile). Page title (h1).
- **headline-lg:** Wix Madefor Text 36px at weight 600, line height 1.22, tracking -0.02em (30px on mobile). Section headings (h2).
- **headline-md:** Wix Madefor Text 24px at weight 600, line height 1.33. Sub-section headings.
- **headline-sm:** Wix Madefor Text 20px at weight 400, line height 1.5. Card and feature titles.
- **body-md:** Wix Madefor Text 16px at weight 400, line height 1.5. Body text.
- **body-lg:** Wix Madefor Text 18px at weight 600, line height 1.56. Lead paragraphs.
- **body-sm:** Wix Madefor Text 14px at weight 400, line height 1.43. Secondary and small text.
- **label-md:** Wix Madefor Text 16px at weight 600, line height 1.5, capitalize. Buttons, navigation and labels.
- **label-sm:** Wix Madefor Text 14px at weight 500, line height 1.43. Small labels and badges.
- **code:** ui-monospace 13px at weight 400, line height 1.5. Code and technical values.

## Layout

Spacing follows a 4px grid: 95% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 20px, xl 48px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(31, 24, 0, 0.13) 0px 1px 2px 0px, rgba(25, 20, 0, 0.208) 0px 0px 1px 0px`
- `rgba(32, 16, 0, 0.063) 0px 8px 16px 0px, rgba(25, 20, 0, 0.208) 0px 0px 1px 0px`

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **md (6px):** 136 elements.
- **sm (4px):** 32 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get Started”):** #EB5E41 fill, #FFFFFF text, 18px/600, 4px radius, padding 0px 28px.
- **button-outline (“Search Ctrl K”):** #FFFFFF fill, #63635E text, 14px/500, 4px radius, padding 0px 12px, shadow `rgba(31, 24, 0, 0.13) 0px 1px 2px 0px, rgba(25, 20, 0, 0.208) 0px 0px 1px 0px`.
- **button-ghost (“Show Components”):** transparent fill, #21201C text, 18px/600, 4px radius, padding 0px 28px, border 1px solid #19140035.
- **card:** #FFFFFF fill, #21201C text, 16px/400, 6px radius, padding 0px.

## Do's and Don'ts

- Do use #FDFDFC for the page and lift surfaces in small steps: #FFFFFF.
- Do keep text in 3 levels: #21201C, #63635E, #B5B3AD.
- Do reserve #EB5E41 for primary actions and key highlights.
- Do set headlines in Wix Madefor Text with tight tracking (-0.02em).
- Do keep spacing on the 4px grid.
- Do use 6px corners on most elements; larger surfaces also use 4px.
- Don't use #B5B3AD for body text; it reaches 2.06:1 on #FDFDFC. Keep it for large text or metadata.
- Don't introduce new font families beyond Wix Madefor Text and ui-monospace.
- Don't use #EB5E41 for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s, 0.15s.

- **Easing:** `cubic-bezier(0.2, 0, 0, 1)`, `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/ark-ui.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
