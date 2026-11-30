---
version: alpha
name: Haikei
description: "Dark interface measured from haikei.app: system-ui type, light indigo accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#0C0D0F"
  surface: "#0C0D0F"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#BCC0C4"
  on-surface-muted: "#787D87"
  surface-container-low: "#191B1F"
  outline: "#22252A"
  primary: "#8B7AF4"
  on-primary: "#FFFFFF"
  secondary: "#A092F6"
typography:
  headline-display:
    fontFamily: system-ui
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.06
  headline-lg:
    fontFamily: system-ui
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.07
  headline-md:
    fontFamily: system-ui
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.13
  headline-sm:
    fontFamily: system-ui
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.42
  body-md:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: system-ui
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.33
  body-sm:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.71
  label-md:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: system-ui
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.08
  headline-lg-mobile:
    fontFamily: system-ui
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
rounded:
  md: 4px
  full: 9999px
spacing:
  base: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 36px
  margin: 48px
  container: 1440px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: 0px 36px
    height: 48px
  button-primary-hover:
    backgroundColor: "#6147C6"
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface-variant}"
    rounded: "{rounded.full}"
    padding: 0px 32px
    height: 48px
  button-outline-hover:
    backgroundColor: "{colors.outline}"
  input-field:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.full}"
    padding: 0px 32px
  link:
    textColor: "{colors.on-surface-variant}"
---

# Haikei Design System

## Overview

Haikei describes itself as: “A web-based design tool to generate unique SVG design assets for websites, social media, blog posts, desktop and mobile wallpapers, posters, and more! Our generators let you discover, customize, randomize, and export gen” The interface is dark, built on **Charcoal (#0C0D0F)** with **White (#FFFFFF)** text, and **Light Indigo (#8B7AF4)** as the main accent.

Type is set in **system-ui**. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [haikei.app](https://haikei.app/) on November 29, 2026 at 1440×900 and 390×844 from 89 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles.

- **Charcoal (#0C0D0F):** Page background, seen 1 time. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 16 times. Token `on-surface`.
- **Cool Silver (#BCC0C4):** Secondary text, seen 16 times. Token `on-surface-variant`, CSS `--chakra-colors-gray-300`.
- **Cool Slate (#787D87):** Muted text and metadata, seen 12 times. Token `on-surface-muted`, CSS `--chakra-colors-gray-500`.
- **Cool Charcoal (#191B1F):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Cool Graphite (#22252A):** Borders and dividers, seen 3 times. Token `outline`.
- **Light Indigo (#8B7AF4):** Primary buttons and calls to action, seen 6 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Light Indigo (#A092F6):** Accent, seen 2 times. Token `secondary`.

## Typography

**system-ui** carries the whole interface. Fallback stack: `-apple-system, BlinkMacSystemFont, Segoe UI, Helvetica`.

- **headline-display:** system-ui 72px at weight 700, line height 1.06 (48px on mobile). Page title (h1).
- **headline-lg:** system-ui 56px at weight 700, line height 1.07 (40px on mobile). Section headings (h2).
- **headline-md:** system-ui 32px at weight 700, line height 1.13. Sub-section headings.
- **headline-sm:** system-ui 24px at weight 600, line height 1.42. Card and feature titles.
- **body-md:** system-ui 16px at weight 400, line height 1.5. Body text.
- **body-lg:** system-ui 18px at weight 500, line height 1.33. Lead paragraphs.
- **body-sm:** system-ui 14px at weight 400, line height 1.71. Secondary and small text.
- **label-md:** system-ui 16px at weight 500, line height 1.5. Buttons, navigation and labels.

## Layout

Spacing follows a 4px grid: 98% of measured gaps and paddings are multiples of 4px.

- **Scale:** sm 8px, md 16px, lg 32px, xl 36px.
- **Container:** content is capped at 1440px.
- **Page margin:** 48px on each side of full-width sections.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.1) 0px 4px 6px -1px, rgba(0, 0, 0, 0.06) 0px 2px 4px -1px`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 24 elements.
- **md (4px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Try it for free”):** #8B7AF4 fill, #FFFFFF text, 20px/600, 9999px radius, padding 0px 36px.
- **button-primary-hover:** background #6147C6, text #FFFFFF on hover.
- **button-outline (“Share”):** #191B1F fill, #BCC0C4 text, 20px/600, 9999px radius, padding 0px 32px.
- **button-outline-hover:** background #22252A, text #BCC0C4 on hover.
- **input-field (“Your email”):** #A092F6 fill, #FFFFFF text, 20px/400, 9999px radius, padding 0px 32px, border 1px solid #A092F6.
- **link:** transparent fill, #BCC0C4 text, padding 0px.

## Do's and Don'ts

- Do use #0C0D0F for the page and lift surfaces in small steps: #191B1F.
- Do keep text in 3 levels: #FFFFFF, #BCC0C4, #787D87.
- Do reserve #8B7AF4 for primary actions and key highlights.
- Do keep spacing on the 4px grid.
- Do make buttons and chips fully rounded (9999px); most other elements use 4px corners.
- Don't introduce new font families beyond system-ui.
- Don't use #8B7AF4 for large backgrounds or body text.
- Don't make interface transitions slower than 0.25s.

## Motion

Interface transitions are quick: 0.25s, 0.2s, 0.15s, 0.1s.

- **Easing:** `ease`, `ease-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/haikei.app/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
