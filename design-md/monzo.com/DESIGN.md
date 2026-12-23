---
version: alpha
name: Monzo
description: "Light interface measured from monzo.com: MonzoSansDisplay type with MonzoSansText, red accents, tonal surfaces and 128px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#091723"
  on-background: "#091723"
  on-surface-strong: "#000000"
  on-surface-variant: "#6B747B"
  surface-container-low: "#F2F8F3"
  outline: "#0917231A"
  primary: "#FF4F40"
  on-primary: "#000000"
  secondary: "#F73935"
  tertiary: "#EA560D"
typography:
  headline-display:
    fontFamily: MonzoSansDisplay
    fontSize: 49px
    fontWeight: 800
    lineHeight: 1.2
  headline-lg:
    fontFamily: MonzoSansDisplay
    fontSize: 44px
    fontWeight: 800
    lineHeight: 1.2
  headline-md:
    fontFamily: MonzoSansDisplay
    fontSize: 39px
    fontWeight: 800
    lineHeight: 1.2
  headline-sm:
    fontFamily: MonzoSansDisplay
    fontSize: 31px
    fontWeight: 700
    lineHeight: 1.2
  title-lg:
    fontFamily: MonzoSansDisplay
    fontSize: 25px
    fontWeight: 700
    lineHeight: 1.4
  body-md:
    fontFamily: MonzoSansText
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: MonzoSansText
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
  headline-display-mobile:
    fontFamily: MonzoSansDisplay
    fontSize: 41px
    fontWeight: 800
    lineHeight: 1.2
  headline-md-mobile:
    fontFamily: MonzoSansDisplay
    fontSize: 34px
    fontWeight: 800
    lineHeight: 1.2
  title-lg-mobile:
    fontFamily: MonzoSansDisplay
    fontSize: 23px
    fontWeight: 700
    lineHeight: 1.26
rounded:
  xs: 4px
  sm: 16px
  md: 32px
  lg: 64px
  xl: 128px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 64px
  gutter: 24px
  section: 64px
  margin: 24px
  container: 1568px
components:
  button-primary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 12px 24px
    height: 51px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 12px
    padding: 0px
    height: 48px
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-md}"
    rounded: 100px
    padding: 0px
    height: 40px
  link:
    textColor: "{colors.background}"
---

# Monzo Design System

## Overview

Monzo describes itself as: “Your salary sorted into Pots. Your spare change turned into savings. Your money, doing what it should with Monzo.” The interface is light, built on **White (#FFFFFF)** with **Deep Blue (#091723)** text, and **Red (#FF4F40)** as the main accent.

Type is set in **MonzoSansDisplay** and **MonzoSansText**. Headlines run large; body text is 13px. The surface language is flat. Corners are mostly 128px.

Measured from [monzo.com](https://monzo.com/) on December 22, 2026 at 1440×900 and 390×844 from 481 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles.

- **White (#FFFFFF):** Page background, seen 12 times. Token `background`.
- **Deep Blue (#091723):** Primary text and headings, seen 55 times. Token `on-surface`.
- **Near Black (#000000):** Headings and emphasis, seen 2 times. Token `on-surface-strong`.
- **Cool Slate (#6B747B):** Secondary text, seen 54 times. Token `on-surface-variant`.
- **Snow (#F2F8F3):** Raised areas one step from the page, seen 15 times. Token `surface-container-low`.
- **Deep Blue 10% (#0917231A):** Borders and dividers, seen 3 times. Token `outline`.
- **Red (#FF4F40):** Brand color in the logo, seen 10 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Vivid Red (#F73935):** Accent, seen 6 times. Token `secondary`.
- **Vivid Orange (#EA560D):** Accent, seen 4 times. Token `tertiary`.

## Typography

**MonzoSansDisplay** and **MonzoSansText** share the interface. Fallback stack: `MonzoSansDisplay, sans-serif`.

- **headline-display:** MonzoSansDisplay 49px at weight 800, line height 1.2 (41px on mobile). Page title (h1).
- **headline-lg:** MonzoSansDisplay 44px at weight 800, line height 1.2. Section headings (h2).
- **headline-md:** MonzoSansDisplay 39px at weight 800, line height 1.2 (34px on mobile). Sub-section headings.
- **headline-sm:** MonzoSansDisplay 31px at weight 700, line height 1.2. Card and feature titles.
- **title-lg:** MonzoSansDisplay 25px at weight 700, line height 1.4 (23px on mobile). Small titles.
- **body-md:** MonzoSansText 13px at weight 400, line height 1.4. Body text.
- **label-md:** MonzoSansText 16px at weight 400, line height 1.4. Buttons, navigation and labels.

## Layout

Spacing follows a 4px grid: 99% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 24px, xl 64px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 24px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1568px.
- **Page margin:** 24px on each side of full-width sections.
- **Breakpoints:** 1440px, 1567px, 1568px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#F2F8F3) and #0917231A borders.

## Shapes

Most elements use 128px corners. Measured radii, most used first:

- **xl (128px):** 148 elements.
- **xs (4px):** 120 elements.
- **md (32px):** 52 elements.
- **sm (16px):** 40 elements.
- **lg (64px):** 30 elements.
- **full (9999px):** 20 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Join Monzo”):** #091723 fill, #FFFFFF text, 16px/600, 500px radius, padding 12px 24px, border 1px solid #091723.
- **button-outline (“Switch to Belgium”):** #FFFFFF fill, #091723 text, 16px/400, 12px radius, padding 0px, border 2px solid #0917231A.
- **button-ghost (“Personal”):** #FFFFFF fill, #09172399 text, 16px/400, 100px radius, padding 0px.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F2F8F3.
- Do keep text in 3 levels: #091723, #000000, #6B747B.
- Do use #FF4F40 as the brand accent: header, logo and key highlights.
- Do keep spacing on the 4px grid.
- Do use 128px corners on most elements; larger surfaces also use 4px, 32px and 16px.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond MonzoSansDisplay and MonzoSansText.
- Don't use #FF4F40 for large backgrounds or body text.
- Don't make interface transitions slower than 0.6s.

## Motion

Interface transitions are quick: 0.3s, 0.2s, 0.6s, 0.1s.

- **Easing:** `cubic-bezier(0, 0, 1, 1)`, `cubic-bezier(0.22, 0, 0.12, 1)`, `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/monzo.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
