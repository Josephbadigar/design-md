---
version: alpha
name: WordPress.com
description: "Dark interface measured from wordpress.com: recoleta-web type with inter-variable-web, vivid indigo accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#0D1A12"
  surface: "#0D1A12"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#787C82"
  on-surface-muted: "#646970"
  surface-container-low: "#101517"
  outline: "#101517"
  outline-variant: "#1D1D1D1A"
  primary: "#3858E9"
  on-primary: "#FFFFFF"
  inverse-surface: "#E4E2D1"
  secondary: "#D8A45F"
typography:
  headline-display:
    fontFamily: recoleta-web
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
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: inter-variable-web
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.33
  body-sm:
    fontFamily: inter-variable-web
    fontSize: 14px
    fontWeight: 400
    lineHeight: 2
    letterSpacing: 0.01em
  caption:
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
    fontFamily: recoleta-web
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.05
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
  lg: 17px
  xl: 36px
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
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 0px 24px
    height: 48px
  button-outline-hover:
    backgroundColor: "#2C3338"
  button-secondary:
    backgroundColor: "#EBEEFD"
    textColor: "#1D1D1D"
    typography: "{typography.body-md}"
    padding: 0px
    height: 44px
  button-ghost:
    textColor: "{colors.surface-container-low}"
    typography: "{typography.label-sm}"
    rounded: 0px
    padding: 0px 8px
  input-field:
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.caption}"
    rounded: 0px
    padding: 0px 32px 0px 0px
  link:
    textColor: "{colors.on-surface-muted}"
---

# WordPress.com Design System

## Overview

WordPress.com describes itself as: “Create your WordPress website with built-in hosting, premium themes, and powerful tools. No technical setup required. Start building today—free plan available.” The interface is dark, built on **Charcoal (#0D1A12)** with **White (#FFFFFF)** text, and **Vivid Indigo (#3858E9)** as the main accent.

Type is set in **recoleta-web** and **inter-variable-web**. Headlines run large; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Controls are pill-shaped.

Measured from [wordpress.com](https://wordpress.com/) on December 29, 2026 at 1440×900 and 390×844 from 416 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles, plus gradient stops #3858E9.

- **Charcoal (#0D1A12):** Page background. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 37 times. Token `on-surface`.
- **Cool Slate (#787C82):** Secondary text, seen 4 times. Token `on-surface-variant`.
- **Cool Slate (#646970):** Muted text and metadata, seen 85 times. Token `on-surface-muted`, CSS `--studio-gray-50`.
- **Cool Charcoal (#101517):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Cool Charcoal (#101517):** Borders and dividers, seen 2 times. Token `outline`.
- **Charcoal 10% (#1D1D1D1A):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Vivid Indigo (#3858E9):** Primary buttons and calls to action, seen 40 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Light Yellow (#E4E2D1):** High-contrast fills, seen 8 times. Token `inverse-surface`.
- **Orange (#D8A45F):** Accent, seen 2 times. Token `secondary`.

## Typography

**recoleta-web** and **inter-variable-web** share the interface. Fallback stack: `recoleta-web, Recoleta, Georgia, serif`. Other loaded fonts: Instrument Serif.

- **headline-display:** recoleta-web 80px at weight 400, line height 1 (48px on mobile). Page title (h1).
- **headline-lg:** recoleta-web 56px at weight 400, line height 1.1, tracking 0.004em (40px on mobile). Section headings (h2).
- **headline-md:** recoleta-web 50px at weight 400, line height 1.04. Sub-section headings.
- **headline-sm:** recoleta-web 48px at weight 400, line height 1.1, tracking -0.01em. Card and feature titles.
- **title-lg:** inter-variable-web 22px at weight 400, line height 1.09, tracking -0.003em. Small titles.
- **body-md:** inter-variable-web 16px at weight 400, line height 1.5. Body text.
- **body-lg:** inter-variable-web 18px at weight 400, line height 1.33. Lead paragraphs.
- **body-sm:** inter-variable-web 14px at weight 400, line height 2, tracking 0.01em. Secondary and small text.
- **caption:** inter-variable-web 12px at weight 400, line height 2.17, tracking 0.01em. Captions and fine print.
- **label-md:** inter-variable-web 16px at weight 500, line height 1.5. Buttons, navigation and labels.
- **label-sm:** inter-variable-web 13px at weight 500, line height 1.54. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 56% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** sm 8px, md 16px, lg 17px, xl 36px.
- **Sections:** 84px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Page margin:** 36px on each side of full-width sections.
- **Breakpoints:** 343px, 479px, 480px, 599px, 600px, 660px, 672px, 767px, 768px, 782px, 1151px, 1152px, 1224px, 1312px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#101517):

- `rgb(56, 88, 233) 0px 0px 0px 1px inset`
- `rgb(167, 170, 173) 0px 0px 0px 1px inset`
- `rgb(140, 143, 148) 0px 0px 0px 1px inset`

A few raised panels add a soft drop shadow: `color(srgb 0.113725 0.113725 0.113725 / 0.00999999) 0px 4px 4px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.02) 0px 3px 3px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.02) 0px 1px 2px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.03) 0px 1px 1px 0px`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **md (16px):** 72 elements.
- **full (9999px):** 64 elements.
- **sm (4px):** 44 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started”):** #3858E9 fill, #FFFFFF text, 13px/500, 3px radius, padding 0px 48px 0px 24px.
- **button-outline (“Connect ChatGPT”):** #101517 fill, #FFFFFF text, 16px/500, 4px radius, padding 0px 24px.
- **button-outline-hover:** background #2C3338, text #FFFFFF on hover.
- **button-secondary (“Help”):** #EBEEFD fill, #1D1D1D text, 16px/400, 50% radius, padding 0px, border 1px solid #1D1D1D1A, shadow `color(srgb 0.113725 0.113725 0.113725 / 0.00999999) 0px 4px 4px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.02) 0px 3px 3px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.02) 0px 1px 2px 0px, color(srgb 0.113725 0.113725 0.113725 / 0.03) 0px 1px 1px 0px`.
- **button-ghost (“Products”):** transparent fill, #101517 text, 13px/500, padding 0px 8px.
- **input-field:** transparent fill, #646970 text, 12px/400, padding 0px 32px 0px 0px.
- **link:** transparent fill, #646970 text, padding 0px.

## Do's and Don'ts

- Do use #0D1A12 for the page and lift surfaces in small steps: #101517.
- Do keep text in 3 levels: #FFFFFF, #787C82, #646970.
- Do reserve #3858E9 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 17px).
- Do make buttons and chips fully rounded (9999px); most other elements use 16px corners.
- Don't use #787C82 for body text; it reaches 4.26:1 on #0D1A12. Keep it for large text or metadata.
- Don't use #646970 for body text; it reaches 3.23:1 on #0D1A12. Keep it for large text or metadata.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond recoleta-web and inter-variable-web.
- Don't use #3858E9 for large backgrounds or body text.
- Don't make interface transitions slower than 0.25s.

## Motion

Interface transitions are quick: 0.15s, 0.001s, 0.22s, 0.25s. Longer ambient animations run 12s, 144s, 48s.

- **Easing:** `ease-out`, `ease`, `ease-in-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/wordpress.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
