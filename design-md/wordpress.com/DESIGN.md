---
version: alpha
name: WordPress.com
description: "Light interface measured from wordpress.com: Recoleta type with recoleta-web, vivid indigo accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#101517"
  on-background: "#101517"
  on-surface-strong: "#000000"
  on-surface-variant: "#646970"
  on-surface-muted: "#787C82"
  surface-container-low: "#EBEEFD"
  surface-container: "#E4E2D1"
  outline: "#C3C4C7"
  outline-variant: "#DCDCDE"
  primary: "#3858E9"
  on-primary: "#FFFFFF"
  secondary: "#D8A45F"
typography:
  headline-display:
    fontFamily: Recoleta
    fontSize: 80px
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: recoleta-web
    fontSize: 56px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 0.004em
  headline-md:
    fontFamily: recoleta-web
    fontSize: 50px
    fontWeight: 400
    lineHeight: 1.04
  headline-sm:
    fontFamily: recoleta-web
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.01em
  title-lg:
    fontFamily: inter-variable-web
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.09
    letterSpacing: -0.003em
  body-md:
    fontFamily: inter-variable-web
    fontSize: 14px
    fontWeight: 400
    lineHeight: 2
  body-lg:
    fontFamily: inter-variable-web
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: inter-variable-web
    fontSize: 12px
    fontWeight: 400
    lineHeight: 2.17
    letterSpacing: 0.01em
  label-md:
    fontFamily: inter-variable-web
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-sm:
    fontFamily: inter-variable-web
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.54
  headline-display-mobile:
    fontFamily: Recoleta
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.08
  headline-lg-mobile:
    fontFamily: recoleta-web
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 0.005em
rounded:
  sm: 4px
  md: 16px
  full: 9999px
spacing:
  sm: 8px
  md: 16px
  lg: 19.8px
  xl: 62px
  gutter: 16px
  section: 84px
  margin: 36px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: 3px
    padding: 0px 48px 0px 24px
    height: 64px
  button-secondary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 0px 24px
    height: 48px
  button-secondary-hover:
    backgroundColor: "#2C3338"
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "#1D1D1D"
    typography: "{typography.body-lg}"
    padding: 0px
    height: 44px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: 0px
    padding: 0px 8px
  input-field:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-sm}"
    rounded: 0px
    padding: 0px 32px 0px 0px
  link:
    textColor: "{colors.on-surface-variant}"
---

# WordPress.com Design System

## Overview

WordPress.com describes itself as: “Create your WordPress website with built-in hosting, premium themes, and powerful tools. No technical setup required. Start building today—free plan available.” The interface is light, built on **White (#FFFFFF)** with **Cool Charcoal (#101517)** text, and **Vivid Indigo (#3858E9)** as the main accent.

Type is set in **Recoleta** and **recoleta-web**. Headlines run large; body text is 14px. Depth comes from hairline borders and inset highlights rather than drop shadows. Controls are pill-shaped.

Measured from [wordpress.com](https://wordpress.com/) on November 29, 2026 at 1440×900 and 390×844 from 435 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles, plus gradient stops #3858E9.

- **White (#FFFFFF):** Page background, seen 2 times. Token `background`.
- **Cool Charcoal (#101517):** Primary text and headings, seen 55 times. Token `on-surface`.
- **Near Black (#000000):** Headings and emphasis, seen 17 times. Token `on-surface-strong`.
- **Cool Slate (#646970):** Secondary text, seen 85 times. Token `on-surface-variant`, CSS `--studio-gray-50`.
- **Cool Slate (#787C82):** Muted text and metadata, seen 5 times. Token `on-surface-muted`.
- **Pale Indigo (#EBEEFD):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Light Yellow (#E4E2D1):** Cards and panels, seen 14 times. Token `surface-container`.
- **Silver (#C3C4C7):** Borders and dividers, seen 5 times. Token `outline`.
- **Silver (#DCDCDE):** Secondary dividers, seen 2 times. Token `outline-variant`, CSS `--studio-gray-5`.
- **Vivid Indigo (#3858E9):** Primary buttons and calls to action, seen 47 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Orange (#D8A45F):** Accent, seen 2 times. Token `secondary`.

## Typography

**Recoleta**, **recoleta-web** and **inter-variable-web** share the interface. Fallback stack: `Recoleta, Recoleta Fallback, serif`. Other loaded fonts: Instrument Serif.

- **headline-display:** Recoleta 80px at weight 400, line height 1 (48px on mobile). Page title (h1).
- **headline-lg:** recoleta-web 56px at weight 400, line height 1.1, tracking 0.004em (40px on mobile). Section headings (h2).
- **headline-md:** recoleta-web 50px at weight 400, line height 1.04. Sub-section headings.
- **headline-sm:** recoleta-web 48px at weight 400, line height 1.1, tracking -0.01em. Card and feature titles.
- **title-lg:** inter-variable-web 22px at weight 400, line height 1.09, tracking -0.003em. Small titles.
- **body-md:** inter-variable-web 14px at weight 400, line height 2. Body text.
- **body-lg:** inter-variable-web 16px at weight 400, line height 1.5. Lead paragraphs.
- **body-sm:** inter-variable-web 12px at weight 400, line height 2.17, tracking 0.01em. Secondary and small text.
- **label-md:** inter-variable-web 16px at weight 500, line height 1.5. Buttons, navigation and labels.
- **label-sm:** inter-variable-web 13px at weight 500, line height 1.54. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 52% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** sm 8px, md 16px, lg 19.8px, xl 62px.
- **Sections:** 84px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Page margin:** 36px on each side of full-width sections.
- **Breakpoints:** 343px, 479px, 480px, 599px, 600px, 660px, 672px, 767px, 768px, 782px, 1151px, 1152px, 1224px, 1312px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#EBEEFD → #E4E2D1):

- `rgb(167, 170, 173) 0px 0px 0px 1px inset`
- `rgb(140, 143, 148) 0px 0px 0px 1px inset`
- `rgb(56, 88, 233) 0px 0px 0px 1px inset`

A few raised panels add a soft drop shadow: `color(srgb 0.113725 0.113725 0.113725 / 0.00999999) 0px 4px 4px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.02) 0px 3px 3px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.02) 0px 1px 2px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.03) 0px 1px 1px 0px`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **md (16px):** 80 elements.
- **full (9999px):** 64 elements.
- **sm (4px):** 52 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started”):** #3858E9 fill, #FFFFFF text, 13px/500, 3px radius, padding 0px 48px 0px 24px.
- **button-secondary (“Connect ChatGPT”):** #101517 fill, #FFFFFF text, 16px/500, 4px radius, padding 0px 24px.
- **button-secondary-hover:** background #2C3338, text #FFFFFF on hover.
- **button-outline (“Help”):** #EBEEFD fill, #1D1D1D text, 16px/400, 50% radius, padding 0px, border 1px solid #1D1D1D1A, shadow `color(srgb 0.113725 0.113725 0.113725 / 0.00999999) 0px 4px 4px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.02) 0px 3px 3px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.02) 0px 1px 2px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.03) 0px 1px 1px 0px`.
- **button-ghost (“Products”):** transparent fill, #101517 text, 13px/500, padding 0px 8px.
- **input-field:** transparent fill, #646970 text, 12px/400, padding 0px 32px 0px 0px.
- **link:** transparent fill, #646970 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #EBEEFD, #E4E2D1.
- Do keep text in 4 levels: #101517, #000000, #646970, #787C82.
- Do reserve #3858E9 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 19.8px).
- Do make buttons and chips fully rounded (9999px); most other elements use 16px corners.
- Don't use #787C82 for body text; it reaches 4.20:1 on #FFFFFF. Keep it for large text or metadata.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond Recoleta, recoleta-web and inter-variable-web.
- Don't use #3858E9 for large backgrounds or body text.
- Don't make interface transitions slower than 0.25s.

## Motion

Interface transitions are quick: 0.15s, 0.22s, 0.25s. Longer ambient animations run 12s, 2.2s, 144s.

- **Easing:** `ease-out`, `ease`, `ease-in-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/wordpress.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
