---
version: alpha
name: MongoDB
description: "Dark interface measured from mongodb.com: Sohne Condensed type with Sohne, vivid green accents, flat surfaces and pill-shaped controls."
colors:
  background: "#061621"
  surface: "#061621"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#E5E8DC"
  on-surface-muted: "#B8C4C2"
  on-surface-subtle: "#3D4F58"
  overlay: "#FFFFFF12"
  outline: "#3D4F58"
  outline-variant: "#001E2B"
  primary: "#00ED64"
  on-primary: "#001E2B"
  inverse-surface: "#F3F5E6"
  secondary: "#016BF8"
  tertiary: "#05B861"
  success: "#00684A"
typography:
  headline-display:
    fontFamily: Sohne Condensed
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.13
  headline-lg:
    fontFamily: Sohne
    fontSize: 36px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0.01em
  headline-md:
    fontFamily: Sohne Condensed
    fontSize: 32px
    fontWeight: 700
    lineHeight: 0.95
  headline-sm:
    fontFamily: Sohne Condensed
    fontSize: 24px
    fontWeight: 700
    lineHeight: 0.95
  body-md:
    fontFamily: Sohne
    fontSize: 16px
    fontWeight: 400
  body-lg:
    fontFamily: Sohne
    fontSize: 18px
    fontWeight: 500
  body-sm:
    fontFamily: Sohne
    fontSize: 14px
    fontWeight: 400
  label-lg:
    fontFamily: Sohne
    fontSize: 16px
    fontWeight: 500
    lineHeight: 2
  label-md:
    fontFamily: Sohne
    fontSize: 14px
    fontWeight: 500
  label-sm:
    fontFamily: Sohne
    fontSize: 11px
    fontWeight: 600
  code:
    fontFamily: Sohne Mono
    fontSize: 14px
    fontWeight: 400
    letterSpacing: 0.024em
  headline-sm-mobile:
    fontFamily: Sohne Condensed
    fontSize: 18px
    fontWeight: 700
    lineHeight: 0.95
rounded:
  xs: 2px
  sm: 4px
  md: 8px
  lg: 16px
  xl: 48px
  full: 9999px
spacing:
  xs: 2px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 56px
  gutter: 8px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    padding: 16px 32px
    height: 50px
  button-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.background}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    padding: 15px 24px
    height: 48px
  button-tertiary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 38px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 0px
  input-field:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 0px
  card:
    backgroundColor: "#FDFEEC"
    textColor: "{colors.background}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 16px
  link:
    textColor: "{colors.on-surface}"
---

# MongoDB Design System

## Overview

MongoDB describes itself as: “MongoDB is the intelligent data platform for the AI era. Get your ideas to market faster with flexible, real-time data that scales across any cloud.” The interface is dark, built on **Deep Blue (#061621)** with **White (#FFFFFF)** text, and **Vivid Green (#00ED64)** as the main accent.

Type is set in **Sohne Condensed** and **Sohne**, with **Sohne Mono** for code. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [mongodb.com](https://www.mongodb.com/) on December 31, 2026 at 1440×900 and 390×844 from 333 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles, plus gradient stops #B1FF05, #00ED64.

- **Deep Blue (#061621):** Page background, seen 3 times. Token `background`, CSS `--color-link-inline-hover`.
- **White (#FFFFFF):** Primary text and headings, seen 18 times. Token `on-surface`, CSS `--color-background-panel`.
- **Mist (#E5E8DC):** Secondary text, seen 7 times. Token `on-surface-variant`, CSS `--color-background-surface-tertiary`.
- **Silver (#B8C4C2):** Muted text and metadata, seen 6 times. Token `on-surface-muted`, CSS `--mdb-gray-2`.
- **Dark Blue (#3D4F58):** Subtle text and placeholders, seen 6 times. Token `on-surface-subtle`.
- **White 7% (#FFFFFF12):** Translucent fill for cards and controls, seen 5 times. Token `overlay`.
- **Dark Blue (#3D4F58):** Borders and dividers, seen 12 times. Token `outline`.
- **Deep Cyan (#001E2B):** Secondary dividers, seen 1 time. Token `outline-variant`, CSS `--color-blue-80`.
- **Vivid Green (#00ED64):** Primary buttons and calls to action, seen 18 times. Token `primary`, CSS `--mdb-br-spring`.
- **Deep Cyan (#001E2B):** Text and icons on primary. Token `on-primary`.
- **Warm Mist (#F3F5E6):** High-contrast fills, seen 28 times. Token `inverse-surface`, CSS `--color-background-surface-secondary`.
- **Vivid Blue (#016BF8):** Secondary buttons, seen 3 times. Token `secondary`.
- **Dark Teal (#05B861):** Accent on large areas, seen 5 times. Token `tertiary`.
- **Deep Teal (#00684A):** Success and positive states, seen 10 times. Token `success`, CSS `--color-state-link-cta-hover`.

## Typography

**Sohne Condensed**, **Sohne** and **Sohne Mono** (monospace) share the interface. Fallback stack: `Sohne Condensed, Helvetica Neue, Helvetica, Arial`. Other loaded fonts: MongoDB Value Serif, Noto Sans KR.

- **headline-display:** Sohne Condensed 64px at weight 700, line height 1.13. Page title (h1).
- **headline-lg:** Sohne 36px at weight 700, line height 0.95, tracking 0.01em. Section headings (h2).
- **headline-md:** Sohne Condensed 32px at weight 700, line height 0.95. Sub-section headings.
- **headline-sm:** Sohne Condensed 24px at weight 700, line height 0.95 (18px on mobile). Card and feature titles.
- **body-md:** Sohne 16px at weight 400. Body text.
- **body-lg:** Sohne 18px at weight 500. Lead paragraphs.
- **body-sm:** Sohne 14px at weight 400. Secondary and small text.
- **label-lg:** Sohne 16px at weight 500, line height 2. Large buttons and tabs.
- **label-md:** Sohne 14px at weight 500. Buttons, navigation and labels.
- **label-sm:** Sohne 11px at weight 600. Small labels and badges.
- **code:** Sohne Mono 14px at weight 400, tracking 0.024em. Code and technical values.

## Layout

Spacing is mostly on a 4px grid (85% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 2px, sm 8px, md 16px, lg 24px, xl 56px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 460px, 768px, 1024px, 1025px, 1280px, 1281px, 1374px, 1440px, 1511px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 30, 43, 0.12) 0px 26px 44px 0px, rgba(0, 0, 0, 0.13) 0px 7px 13px 0px`
- `rgba(0, 0, 0, 0.13) 0px 7px 12px 0px`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **lg (16px):** 120 elements.
- **full (9999px):** 56 elements.
- **xs (2px):** 24 elements.
- **sm (4px):** 24 elements.
- **xl (48px):** 20 elements.
- **md (8px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get Started”):** #00ED64 fill, #001E2B text, 16px/500, 4px radius, padding 16px 32px, border 1px solid #00684A.
- **button-secondary (“Get Started”):** #00ED64 fill, #061621 text, 16px/500, 4px radius, padding 15px 24px, border 1px solid #00ED64.
- **button-tertiary (“Builder”):** #016BF8 fill, #FFFFFF text, 14px/500, 8px radius, padding 8px 16px.
- **button-ghost (“Products”):** transparent fill, #FFFFFF text, 16px/400, padding 0px.
- **input-field (“Ask MongoDB Assistant”):** transparent fill, #FFFFFF text, 16px/400, padding 0px.
- **card:** #FDFEEC fill, #061621 text, 16px/400, 48px radius, padding 16px, border 1px solid #3D4F58, shadow `rgba(0, 30, 43, 0.12) 0px 26px 44px 0px, rgba(0, 0, 0, 0.13) 0px 7px 13px 0px`.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #061621 for the page.
- Do keep text in 4 levels: #FFFFFF, #E5E8DC, #B8C4C2, #3D4F58.
- Do reserve #00ED64 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 24px).
- Do make buttons and chips fully rounded (9999px); most other elements use 16px corners.
- Don't use #3D4F58 for body text; it reaches 2.15:1 on #061621. Keep it for large text or metadata.
- Don't introduce new font families beyond Sohne Condensed, Sohne and Sohne Mono.
- Don't use #00ED64 for large backgrounds or body text.
- Don't make interface transitions slower than 0.6s.

## Motion

Interface transitions are quick: 0.3s, 0.2s, 0.6s, 0.25s. Longer ambient animations run 3s, 0.7s.

- **Easing:** `ease`, `ease-in-out`, `ease-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/mongodb.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
