---
version: alpha
name: Softr
description: "Light interface measured from softr.io: Satoshi Variable type with Inter, vivid pink accents, tonal surfaces and 12px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#030712"
  on-background: "#030712"
  on-surface-variant: "#374151"
  on-surface-muted: "#6B7280"
  on-surface-subtle: "#9CA3AF"
  surface-container-low: "#FFFFF4"
  surface-container: "#FFF8F9"
  surface-container-high: "#F7F9FF"
  outline: "#E5E7EB"
  outline-variant: "#F3F4F6"
  primary: "#F53878"
  on-primary: "#000000"
  secondary: "#264CEA"
  tertiary: "#FFF485"
typography:
  headline-display:
    fontFamily: Satoshi Variable
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.11
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Satoshi Variable
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.17
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Satoshi Variable
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Satoshi Variable
    fontSize: 26px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  title-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: -0.01em
  body-md:
    fontFamily: Satoshi Variable
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Satoshi Variable
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: -0.01em
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: -0.01em
  label-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: -0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: -0.01em
  headline-display-mobile:
    fontFamily: Satoshi Variable
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Satoshi Variable
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.13
    letterSpacing: -0.01em
rounded:
  sm: 8px
  md: 10px
  lg: 12px
  xl: 20px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 24px
  xl: 48px
  gutter: 12px
components:
  button-primary:
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 9px 15px
    height: 44px
  button-primary-hover:
    textColor: "{colors.on-surface-variant}"
  button-secondary:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
    height: 38px
  button-secondary-hover:
    backgroundColor: "{colors.outline-variant}"
    textColor: "{colors.on-surface-variant}"
  button-tertiary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
    height: 38px
  button-ghost:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 8px 32px 8px 12px
  card:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.body-md}"
    rounded: 48px
    padding: 48px
  link:
    textColor: "{colors.background}"
---

# Softr Design System

## Overview

Softr describes itself as: “Build and launch secure business apps and internal tools in minutes. Describe what you need and Softr will build it with the security, permissions and workflows that you need from day 1.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#030712)** text, and **Vivid Pink (#F53878)** as the main accent.

Type is set in **Satoshi Variable** and **Inter**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from soft drop shadows. Corners are mostly 12px.

Measured from [softr.io](https://www.softr.io/) on November 29, 2026 at 1440×900 and 390×844 from 431 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles, plus gradient stops #386AF5, #264CEA, #111827, #1F2937.

- **White (#FFFFFF):** Page background, seen 61 times. Token `background`, CSS `--_theme---tooltip--text`.
- **Near Black (#030712):** Primary text and headings, seen 44 times. Token `on-surface`, CSS `--_theme---text-link--text`.
- **Dark Blue (#374151):** Secondary text, seen 25 times. Token `on-surface-variant`.
- **Cool Slate (#6B7280):** Muted text and metadata, seen 43 times. Token `on-surface-muted`.
- **Blue (#9CA3AF):** Subtle text and placeholders, seen 5 times. Token `on-surface-subtle`.
- **Warm Snow (#FFFFF4):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`.
- **Warm Snow (#FFF8F9):** Cards and panels, seen 3 times. Token `surface-container`.
- **Cool Snow (#F7F9FF):** Hover and pressed fills, seen 6 times. Token `surface-container-high`.
- **Cool Mist (#E5E7EB):** Borders and dividers, seen 47 times. Token `outline`, CSS `--_apps---colors--border`.
- **Snow (#F3F4F6):** Secondary dividers, seen 31 times. Token `outline-variant`, CSS `--_theme---button-primary--text-hover`.
- **Vivid Pink (#F53878):** Brand accent (CSS variable), seen 3 times. Token `primary`, CSS `--_apps---charts--chart-1-dark`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Vivid Indigo (#264CEA):** Accent in text, fills and borders, seen 10 times. Token `secondary`.
- **Light Yellow (#FFF485):** Accent in text, fills and borders, seen 3 times. Token `tertiary`.

## Typography

**Satoshi Variable** and **Inter** share the interface. Fallback stack: `Satoshi Variable, Arial, sans-serif`. Other loaded fonts: webflow-icons.

- **headline-display:** Satoshi Variable 72px at weight 700, line height 1.11, tracking -0.01em (40px on mobile). Page title (h1).
- **headline-lg:** Satoshi Variable 48px at weight 700, line height 1.17, tracking -0.01em (32px on mobile). Section headings (h2).
- **headline-md:** Satoshi Variable 40px at weight 700, line height 1.2, tracking -0.01em. Sub-section headings.
- **headline-sm:** Satoshi Variable 26px at weight 700, line height 1.15, tracking -0.01em. Card and feature titles.
- **title-lg:** Inter 20px at weight 500, line height 1.5, tracking -0.01em. Small titles.
- **body-md:** Satoshi Variable 14px at weight 400, line height 1.43, tracking -0.01em. Body text.
- **body-lg:** Satoshi Variable 18px at weight 500, line height 1.5, tracking -0.01em. Lead paragraphs.
- **body-sm:** Inter 13px at weight 400, line height 1.4, tracking -0.01em. Secondary and small text.
- **label-md:** Inter 16px at weight 600, line height 1.5, tracking -0.01em. Buttons, navigation and labels.
- **label-sm:** Inter 14px at weight 500, line height 1.43, tracking -0.01em. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 70% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 12px, lg 24px, xl 48px.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Breakpoints:** 479px, 767px, 768px, 991px, 992px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(16, 24, 40, 0.05) 0px 1px 2px 0px, rgba(16, 24, 40, 0.08) 0px 4px 12px -4px`
- `rgba(0, 0, 0, 0.2) 0px 20px 20px -16px`
- `rgba(16, 24, 40, 0.08) 0px 1px 2px 0px`

## Shapes

Most elements use 12px corners. Measured radii, most used first:

- **lg (12px):** 200 elements.
- **sm (8px):** 156 elements.
- **md (10px):** 48 elements.
- **xl (20px):** 48 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“CRM”):** transparent fill, #6B7280 text, 16px/500, 8px radius, padding 9px 15px, border 1px solid #F3F4F6.
- **button-primary-hover:** background #00000000, text #374151 on hover.
- **button-secondary (“Book a demo”):** #FFFFFF fill, #030712 text, 14px/500, 8px radius, padding 8px 16px, border 1px solid #E5E7EB.
- **button-secondary-hover:** background #F3F4F6, text #374151 on hover.
- **button-tertiary (“Start for free”):** #030712 fill, #FFFFFF text, 14px/500, 8px radius, padding 8px 16px, border 1px solid #1F2937.
- **button-ghost (“Product”):** transparent fill, #374151 text, 14px/500, 8px radius, padding 8px 32px 8px 12px.
- **card:** #030712 fill, #FFFFFF text, 14px/400, 48px radius, padding 48px, border 1px solid #1F2937.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #FFFFF4, #FFF8F9, #F7F9FF.
- Do keep text in 4 levels: #030712, #374151, #6B7280, #9CA3AF.
- Do use #F53878 as the brand accent: header, logo and key highlights.
- Do set headlines in Satoshi Variable with tight tracking (-0.01em).
- Do reuse the measured spacing steps (8px, 12px, 24px).
- Do use 12px corners on most elements; larger surfaces also use 8px, 10px and 20px.
- Don't use #9CA3AF for body text; it reaches 2.54:1 on #FFFFFF. Keep it for large text or metadata.
- Don't introduce new font families beyond Satoshi Variable and Inter.
- Don't use #F53878 for large backgrounds or body text.
- Don't make interface transitions slower than 0.45s.

## Motion

Interface transitions are quick: 0.3s, 0.2s, 0.35s, 0.45s.

- **Easing:** `ease`, `ease-out`, `cubic-bezier(0.22, 1, 0.36, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/softr.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
