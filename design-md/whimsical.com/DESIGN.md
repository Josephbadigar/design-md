---
version: alpha
name: Whimsical
description: "Light interface measured from whimsical.com: Dinsical type, deep violet accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#E9BDED"
  surface: "#E9BDED"
  on-surface: "#250835"
  on-background: "#250835"
  on-surface-variant: "#473054"
  on-surface-muted: "#6A5B72"
  surface-container-low: "#EFE3ED"
  surface-container: "#F5F4F5"
  surface-container-high: "#FFFFFF"
  overlay: "#220A330D"
  primary: "#250835"
  on-primary: "#FFFFFF"
  secondary: "#AB2FED"
  tertiary: "#F919DE"
typography:
  headline-display:
    fontFamily: Dinsical
    fontSize: 96px
    fontWeight: 700
    lineHeight: 1
  headline-lg:
    fontFamily: Dinsical
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.1
  headline-md:
    fontFamily: Dinsical
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
  headline-sm:
    fontFamily: Dinsical
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.1
  body-md:
    fontFamily: Dinsical
    fontSize: 16px
    fontWeight: 400
  body-lg:
    fontFamily: Dinsical
    fontSize: 19px
    fontWeight: 700
  body-sm:
    fontFamily: Dinsical
    fontSize: 14px
    fontWeight: 450
    lineHeight: 1.4
    letterSpacing: 0.01em
  label-md:
    fontFamily: Dinsical
    fontSize: 16px
    fontWeight: 550
    lineHeight: 1
  label-sm:
    fontFamily: Dinsical
    fontSize: 9px
    fontWeight: 550
    lineHeight: 1.2
    letterSpacing: 0.15em
  headline-lg-mobile:
    fontFamily: Dinsical
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
rounded:
  sm: 8px
  md: 12px
  lg: 16px
  full: 9999px
spacing:
  xs: 2px
  sm: 8px
  md: 11px
  lg: 24px
  xl: 40px
  gutter: 8px
  section: 64px
  margin: 40px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 4px 12px
    height: 48px
  button-primary-hover:
    backgroundColor: "#11001B"
  button-ghost:
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 0px 16px
  card:
    backgroundColor: "{colors.surface-container-high}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  link:
    textColor: "{colors.on-surface-variant}"
---

# Whimsical Design System

## Overview

Whimsical describes itself as: “Shape ideas into plans with your team and the AI agents you already use.” The interface is light, built on **Light Purple (#E9BDED)** with **Deep Violet (#250835)** text, and **Deep Violet (#250835)** as the main accent.

Type is set in **Dinsical**. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [whimsical.com](https://whimsical.com/) on November 29, 2026 at 1440×900 and 390×844 from 328 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles, plus gradient stops #BA59FF, #FF59F1, #3CA1FF, #C852FF.

- **Light Purple (#E9BDED):** Page background. Token `background`.
- **Deep Violet (#250835):** Primary text and headings, seen 27 times. Token `on-surface`.
- **Dark Violet (#473054):** Secondary text, seen 6 times. Token `on-surface-variant`.
- **Violet (#6A5B72):** Muted text and metadata, seen 8 times. Token `on-surface-muted`.
- **Mist (#EFE3ED):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Snow (#F5F4F5):** Cards and panels, seen 7 times. Token `surface-container`.
- **White (#FFFFFF):** Hover and pressed fills, seen 7 times. Token `surface-container-high`.
- **Deep Violet 5% (#220A330D):** Translucent fill for cards and controls, seen 7 times. Token `overlay`.
- **Deep Violet (#250835):** Primary buttons and calls to action, seen 38 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Violet (#AB2FED):** Accent in text, fills and borders, seen 11 times. Token `secondary`.
- **Vivid Purple (#F919DE):** Accent, seen 3 times. Token `tertiary`.

## Typography

**Dinsical** carries the whole interface. Fallback stack: `Dinsical-d8441dda61e9c8ae, Dinsical-d8441dda61e9c8ae fallback: Arial, Helvetica Neue, Helvetica`. Other loaded fonts: Dinsical-d8441dda61e9c8ae.

- **headline-display:** Dinsical 96px at weight 700, line height 1. Page title (h1).
- **headline-lg:** Dinsical 64px at weight 700, line height 1.1 (48px on mobile). Section headings (h2).
- **headline-md:** Dinsical 48px at weight 700, line height 1.1. Sub-section headings.
- **headline-sm:** Dinsical 24px at weight 700, line height 1.1. Card and feature titles.
- **body-md:** Dinsical 16px at weight 400. Body text.
- **body-lg:** Dinsical 19px at weight 700. Lead paragraphs.
- **body-sm:** Dinsical 14px at weight 450, line height 1.4, tracking 0.01em. Secondary and small text.
- **label-md:** Dinsical 16px at weight 550, line height 1. Buttons, navigation and labels.
- **label-sm:** Dinsical 9px at weight 550, line height 1.2, tracking 0.15em, uppercase. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 70% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 8px, md 11px, lg 24px, xl 40px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Page margin:** 40px on each side of full-width sections.
- **Breakpoints:** 0px, 374px, 375px, 420px, 479px, 720px, 860px, 991px, 992px, 1100px, 1280px, 1440px, 1800px, 2200px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(37, 8, 53, 0.06) 0px 16px 32px -4px`
- `rgba(37, 8, 53, 0.2) 0px 12px 16px -4px`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **sm (8px):** 48 elements.
- **md (12px):** 40 elements.
- **full (9999px):** 28 elements.
- **lg (16px):** 24 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #250835 fill, #FFFFFF text, 16px/550, 12px radius, padding 4px 12px.
- **button-primary-hover:** background #11001B, text #FFFFFF on hover.
- **button-ghost (“Product”):** transparent fill, 16px/550, 12px radius, padding 0px 16px.
- **card:** #FFFFFF fill, 16px/400, 16px radius, padding 24px, shadow `rgba(37, 8, 53, 0.06) 0px 16px 32px -4px`.
- **link:** transparent fill, #473054 text, padding 0px.

## Do's and Don'ts

- Do use #E9BDED for the page and lift surfaces in small steps: #EFE3ED, #F5F4F5, #FFFFFF.
- Do keep text in 3 levels: #250835, #473054, #6A5B72.
- Do reserve #250835 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 11px, 24px).
- Do make buttons and chips fully rounded (9999px); most other elements use 8px corners.
- Don't use #6A5B72 for body text; it reaches 3.87:1 on #E9BDED. Keep it for large text or metadata.
- Don't introduce new font families beyond Dinsical.
- Don't use #250835 for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.2s, 0.1s, 0.4s. Longer ambient animations run 1.2s.

- **Easing:** `cubic-bezier(0.3, 0.1, 0, 1)`, `cubic-bezier(0.23, 1.01, 0.6, 0.95)`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/whimsical.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
