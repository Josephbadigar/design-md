---
version: alpha
name: Airtable
description: "Light interface measured from airtable.com: Archivo type, blue accents, tonal surfaces and 12px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#181D26"
  on-background: "#181D26"
  on-surface-variant: "#333840"
  on-surface-muted: "#41454D"
  on-surface-subtle: "#525965"
  surface-container-low: "#F8FAFC"
  surface-container: "#CCCCCC"
  outline: "#E0E2E6"
  outline-variant: "#F8FAFC"
  primary: "#5AA2FF"
  on-primary: "#000000"
  secondary: "#CADCFF"
  tertiary: "#F85C0E"
typography:
  headline-display:
    fontFamily: Archivo
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.2
  headline-lg:
    fontFamily: Archivo
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.3
  headline-md:
    fontFamily: Archivo
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.25
  headline-sm:
    fontFamily: Archivo
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.005em
  body-md:
    fontFamily: Archivo
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0.01em
  body-lg:
    fontFamily: Archivo
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0.01em
  body-sm:
    fontFamily: Archivo
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.63
    letterSpacing: 0.007em
  label-md:
    fontFamily: Archivo
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Archivo
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0.02em
  headline-display-mobile:
    fontFamily: Archivo
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.25
  headline-md-mobile:
    fontFamily: Archivo
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0.01em
rounded:
  xs: 10px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  full: 9999px
spacing:
  xs: 2px
  sm: 6px
  md: 16px
  lg: 32px
  xl: 48px
  gutter: 16px
  section: 64px
components:
  button-primary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 16px 24px
    height: 55px
  button-primary-hover:
    backgroundColor: "{colors.on-surface-subtle}"
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 16px 24px
    height: 56px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 16px 24px
    height: 55px
  card:
    backgroundColor: "#FCAB79"
    textColor: "#AA2D00"
    typography: "{typography.headline-sm}"
    rounded: "{rounded.xl}"
    padding: 24px 0px 0px 0px
  link:
    textColor: "{colors.on-surface-variant}"
---

# Airtable Design System

## Overview

Airtable describes itself as: “500,000+ brands use Airtable to enable real-time collaboration, automate repetitive tasks & manual work, and streamline business processes in minutes. Join them.” The interface is light, built on **White (#FFFFFF)** with **Cool Charcoal (#181D26)** text, and **Blue (#5AA2FF)** as the main accent.

Type is set in **Archivo**. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 12px.

Measured from [airtable.com](https://www.airtable.com/) on December 22, 2026 at 1440×900 and 390×844 from 363 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 13 roles, plus gradient stops #065FE5, #7C39ED, #FFA981.

- **White (#FFFFFF):** Page background, seen 16 times. Token `background`, CSS `--color-text-inverse-primary`.
- **Cool Charcoal (#181D26):** Primary text and headings, seen 32 times. Token `on-surface`, CSS `--color-icon-primary`.
- **Cool Graphite (#333840):** Secondary text, seen 21 times. Token `on-surface-variant`, CSS `--theme_text`.
- **Cool Graphite (#41454D):** Muted text and metadata, seen 15 times. Token `on-surface-muted`.
- **Dark Blue (#525965):** Subtle text and placeholders, seen 4 times. Token `on-surface-subtle`, CSS `--theme_button-text-secondary-loading`.
- **Snow (#F8FAFC):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`.
- **Silver (#CCCCCC):** Cards and panels, seen 1 time. Token `surface-container`.
- **Cool Mist (#E0E2E6):** Borders and dividers, seen 5 times. Token `outline`, CSS `--theme_button-background-primary-disabled`.
- **Snow (#F8FAFC):** Secondary dividers, seen 4 times. Token `outline-variant`.
- **Blue (#5AA2FF):** Brand accent (CSS variable). Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Pale Blue (#CADCFF):** Accent (CSS variable). Token `secondary`.
- **Vivid Orange (#F85C0E):** Accent (CSS variable). Token `tertiary`.

## Typography

**Archivo** carries the whole interface. Fallback stack: `Archivo, -apple-system, BlinkMacSystemFont, Segoe UI`. Other loaded fonts: Archivo Display, Source Sans 3.

- **headline-display:** Archivo 40px at weight 400, line height 1.2 (32px on mobile). Page title (h1).
- **headline-lg:** Archivo 32px at weight 400, line height 1.3. Section headings (h2).
- **headline-md:** Archivo 24px at weight 400, line height 1.25 (18px on mobile). Sub-section headings.
- **headline-sm:** Archivo 20px at weight 400, line height 1.5, tracking 0.005em. Card and feature titles.
- **body-md:** Archivo 16px at weight 400, line height 1.35, tracking 0.01em. Body text.
- **body-lg:** Archivo 18px at weight 400, line height 1.35, tracking 0.01em. Lead paragraphs.
- **body-sm:** Archivo 14px at weight 400, line height 1.63, tracking 0.007em. Secondary and small text.
- **label-md:** Archivo 16px at weight 500, line height 1.35, tracking 0.01em. Buttons, navigation and labels.
- **label-sm:** Archivo 14px at weight 500, line height 1.35, tracking 0.02em. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (87% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 2px, sm 6px, md 16px, lg 32px, xl 48px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Breakpoints:** 640px, 768px, 1024px, 1080px, 1184px, 1319px, 1536px, 1600px, 1664px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.32) 0px 0px 1px 0px, rgba(0, 0, 0, 0.08) 0px 0px 2px 0px, rgba(45, 127, 249, 0.28) 0px 1px 3px 0px, rgba(0, 0, 0, 0.06) 0px 0px 0px 0.5px inset`
- `rgba(0, 0, 0, 0.32) 0px 0px 1px 0px, rgba(0, 0, 0, 0.08) 0px 0px 2px 0px, rgba(0, 0, 0, 0.08) 0px 1px 3px 0px, rgba(1, 20, 53, 0.12) 0px 0px 0px 1px inset`
- `rgba(15, 48, 106, 0.05) 0px 0px 20px 0px`

## Shapes

Most elements use 12px corners. Measured radii, most used first:

- **sm (12px):** 40 elements.
- **xl (32px):** 16 elements.
- **md (16px):** 12 elements.
- **lg (24px):** 12 elements.
- **xs (10px):** 4 elements.
- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up for free”):** #181D26 fill, #FFFFFF text, 16px/500, 12px radius, padding 16px 24px, border 1px solid #181D26.
- **button-primary-hover:** background #040E20B0, text #FFFFFF on hover.
- **button-outline (“Learn more”):** #FFFFFF fill, #181D26 text, 16px/500, 12px radius, padding 16px 24px, border 1px solid #FFFFFF.
- **button-ghost (“Book Demo”):** transparent fill, #181D26 text, 16px/500, 12px radius, padding 16px 24px, border 1px solid #181D26.
- **card:** #FCAB79 fill, #AA2D00 text, 20px/400, 32px radius, padding 24px 0px 0px 0px.
- **link:** transparent fill, #333840 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F8FAFC, #CCCCCC.
- Do keep text in 4 levels: #181D26, #333840, #41454D, #525965.
- Do use #5AA2FF as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (6px, 16px, 32px).
- Do use 12px corners on most elements; larger surfaces also use 32px, 16px and 24px.
- Don't introduce new font families beyond Archivo.
- Don't use #5AA2FF for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.15s, 0.25s, 0.2s, 0.3s.

- **Easing:** `ease-in`, `linear`, `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/airtable.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
