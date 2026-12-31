---
version: alpha
name: Warp
description: "Light interface measured from warp.dev: matter type with Matter, vivid indigo accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#FBF9FE"
  surface: "#FBF9FE"
  on-surface: "#1A1522"
  on-background: "#1A1522"
  on-surface-strong: "#070707"
  surface-container-low: "#F8F8F9"
  surface-container: "#FBFDFD"
  surface-container-high: "#EEF7FA"
  overlay: "#322C3B8C"
  overlay-strong: "#29233359"
  outline: "#1A15221F"
  outline-variant: "#1A152212"
  primary: "#2A1EFF"
  on-primary: "#FFFFFF"
  inverse-surface: "#211B2B"
  secondary: "#5744A4"
typography:
  headline-display:
    fontFamily: azeretSemiMono
    fontSize: 54px
    fontWeight: 400
    lineHeight: 1.18
  body-md:
    fontFamily: matter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: matter
    fontSize: 19px
    fontWeight: 400
    lineHeight: 1.55
  body-sm:
    fontFamily: matter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
  label-md:
    fontFamily: Matter
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.5
  label-sm:
    fontFamily: Matter
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.54
  code:
    fontFamily: azeretSemiMono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1
  headline-display-mobile:
    fontFamily: azeretSemiMono
    fontSize: 34px
    fontWeight: 400
    lineHeight: 1.18
rounded:
  sm: 4px
  md: 8px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 32px
  xl: 56px
  gutter: 8px
  section: 56px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: 0px
    padding: 7px 12px
    height: 34px
  button-outline:
    backgroundColor: "#F1F1F1"
    textColor: "#171717"
    typography: "{typography.body-md}"
    rounded: 6px
    padding: 10px 12px
    height: 42px
  button-secondary:
    backgroundColor: "{colors.on-surface-strong}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: 6px 16px
    height: 30px
  button-ghost:
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: 4px 8px
  input-field:
    textColor: "#F0EBF7"
    rounded: 5px
    padding: 0px 10px 0px 32px
  link:
    textColor: "#444444"
---

# Warp Design System

## Overview

Warp describes itself as: “Build your software factory on Warp: factories as code, any model or harness, with evals, benchmarks, and self-improvement built in.” The interface is light, built on **Snow (#FBF9FE)** with **Cool Charcoal (#1A1522)** text, and **Vivid Indigo (#2A1EFF)** as the main accent.

Type is set in **matter** and **Matter**, with **azeretSemiMono** for code. Headlines run large; body text is 16px. The surface language is flat. Controls are pill-shaped.

Measured from [warp.dev](https://www.warp.dev/) on December 30, 2026 at 1440×900 and 390×844 from 469 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles.

- **Snow (#FBF9FE):** Page background, seen 1 time. Token `background`.
- **Cool Charcoal (#1A1522):** Primary text and headings, seen 31 times. Token `on-surface`.
- **Near Black (#070707):** Headings and emphasis, seen 11 times. Token `on-surface-strong`.
- **Snow (#F8F8F9):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Snow (#FBFDFD):** Cards and panels, seen 6 times. Token `surface-container`.
- **Cool Snow (#EEF7FA):** Hover and pressed fills, seen 1 time. Token `surface-container-high`.
- **Cool Graphite 55% (#322C3B8C):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Cool Graphite 35% (#29233359):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Cool Charcoal 12% (#1A15221F):** Borders and dividers, seen 17 times. Token `outline`.
- **Cool Charcoal 7% (#1A152212):** Secondary dividers, seen 7 times. Token `outline-variant`.
- **Vivid Indigo (#2A1EFF):** Primary buttons and calls to action, seen 20 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Cool Charcoal (#211B2B):** High-contrast fills, seen 3 times. Token `inverse-surface`.
- **Indigo (#5744A4):** Accent, seen 5 times. Token `secondary`.

## Typography

**azeretSemiMono** (monospace), **matter** and **Matter** share the interface. Fallback stack: `azeretSemiMono, azeretSemiMono Fallback, Azeret SemiMono, ui-monospace`. Other loaded fonts: Hack, Agent CLI JetBrains Mono.

- **headline-display:** azeretSemiMono 54px at weight 400, line height 1.18 (34px on mobile). Page title (h1).
- **body-md:** matter 16px at weight 400, line height 1.5. Body text.
- **body-lg:** matter 19px at weight 400, line height 1.55. Lead paragraphs.
- **body-sm:** matter 14px at weight 400, line height 1.55. Secondary and small text.
- **label-md:** Matter 14px at weight 600, line height 1.5. Buttons, navigation and labels.
- **label-sm:** Matter 13px at weight 500, line height 1.54. Small labels and badges.
- **code:** azeretSemiMono 14px at weight 400, line height 1. Code and technical values.

## Layout

Spacing follows a 4px grid: 91% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 12px, lg 32px, xl 56px.
- **Sections:** 56px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 620px, 900px, 901px, 980px, 1100px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#F8F8F9 → #FBFDFD → #EEF7FA) and #1A15221F borders.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **md (8px):** 20 elements.
- **full (9999px):** 16 elements.
- **sm (4px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“factory.yaml”):** #2A1EFF fill, #FFFFFF text, 13px/400, padding 7px 12px.
- **button-outline (“Triage 6 runs”):** #F1F1F1 fill, #171717 text, 16px/400, 6px radius, padding 10px 12px, border 1px solid #A1A1A1, shadow `rgba(0, 0, 0, 0.05) 0px 1px 1px 0px`.
- **button-secondary (“BUILD A FACTORY”):** #070707 fill, #FFFFFF text, 12px/500, 999px radius, padding 6px 16px, border 1px solid #A1A1AA.
- **button-ghost (“PRODUCTS”):** transparent fill, #FFFFFF text, 12px/500, 8px radius, padding 4px 8px.
- **input-field (“Search sessions...”):** transparent fill, #F0EBF7 text, 12px/400, 5px radius, padding 0px 10px 0px 32px.
- **link:** transparent fill, #444444 text, padding 0px.

## Do's and Don'ts

- Do use #FBF9FE for the page and lift surfaces in small steps: #F8F8F9, #FBFDFD, #EEF7FA.
- Do keep text in 2 levels: #1A1522, #070707.
- Do reserve #2A1EFF for primary actions and key highlights.
- Do keep spacing on the 4px grid.
- Do make buttons and chips fully rounded (9999px); most other elements use 8px corners.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond azeretSemiMono, matter and Matter.
- Don't use #2A1EFF for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.3s, 0.15s, 0.1s, 0.12s. Longer ambient animations run 1.8s.

- **Easing:** `ease`, `cubic-bezier(0.2, 0, 0, 1)`, `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/warp.dev/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
