---
version: alpha
name: Claude
description: "Light interface measured from claude.com: anthropicSerif type with anthropicSans, red accents, tonal surfaces and 8px corners."
colors:
  background: "#FAF9F5"
  surface: "#FAF9F5"
  on-surface: "#141413"
  on-background: "#141413"
  on-surface-variant: "#30302E"
  on-surface-muted: "#5E5D59"
  on-surface-subtle: "#87867F"
  surface-container-low: "#FFFFFF"
  outline: "#DEDCD1"
  outline-variant: "#D1CFC5"
  primary: "#D97757"
  on-primary: "#000000"
  secondary: "#EBC9B7"
typography:
  headline-display:
    fontFamily: anthropicSerif
    fontSize: 56px
    fontWeight: 400
    lineHeight: 1.15
  headline-lg:
    fontFamily: anthropicSerif
    fontSize: 52px
    fontWeight: 500
    lineHeight: 1.2
  headline-md:
    fontFamily: anthropicSerif
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.1
  headline-sm:
    fontFamily: anthropicSans
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.6
  body-md:
    fontFamily: anthropicSans
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: anthropicSans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.01em
  label-md:
    fontFamily: anthropicSans
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: anthropicSerif
    fontSize: 51px
    fontWeight: 400
    lineHeight: 1.15
  headline-md-mobile:
    fontFamily: anthropicSerif
    fontSize: 23.5px
    fontWeight: 500
    lineHeight: 1.1
rounded:
  xs: 4px
  sm: 8px
  md: 9.6px
  lg: 12px
  xl: 24px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 48px
  gutter: 8px
  section: 128px
components:
  button-primary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
    height: 36px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 20px
    height: 44px
  button-outline-hover:
    backgroundColor: "#F5F4ED"
  button-ghost:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 8px 8px 8px 12px
  input-field:
    textColor: "{colors.background}"
    typography: "{typography.body-sm}"
    rounded: 0px
    padding: 4px 0px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 32px
    padding: 28px
  link:
    textColor: "{colors.background}"
---

# Claude Design System

## Overview

Claude describes itself as: “Claude is an AI assistant built by Anthropic and designed to be helpful, honest, and harmless, so you can do your best work.” The interface is light, built on **Snow (#FAF9F5)** with **Charcoal (#141413)** text, and **Red (#D97757)** as the main accent.

Type is set in **anthropicSerif** and **anthropicSans**. Headlines run large; body text is 17px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 8px.

Measured from [claude.com](https://claude.com/) on November 29, 2026 at 1440×900 and 390×844 from 390 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **Snow (#FAF9F5):** Page background, seen 14 times. Token `background`, CSS `--theme-background-primary`.
- **Charcoal (#141413):** Primary text and headings, seen 27 times. Token `on-surface`, CSS `--theme-tab-selected-fg`.
- **Graphite (#30302E):** Secondary text, seen 32 times. Token `on-surface-variant`, CSS `--theme-foreground-secondary`.
- **Slate (#5E5D59):** Muted text and metadata, seen 18 times. Token `on-surface-muted`.
- **Warm Gray (#87867F):** Subtle text and placeholders, seen 15 times. Token `on-surface-subtle`, CSS `--color-gray-500`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 5 times. Token `surface-container-low`, CSS `--theme-button-clay-fg`.
- **Warm Silver (#DEDCD1):** Borders and dividers, seen 4 times. Token `outline`, CSS `--theme-brand-gray`.
- **Warm Silver (#D1CFC5):** Secondary dividers, seen 3 times. Token `outline-variant`, CSS `--color-gray-300`.
- **Red (#D97757):** Brand color in the logo, seen 1 time. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Light Orange (#EBC9B7):** Accent (CSS variable). Token `secondary`.

## Typography

**anthropicSerif** and **anthropicSans** share the interface. Fallback stack: `anthropicSerif, anthropicSerif Fallback, Georgia, serif`.

- **headline-display:** anthropicSerif 56px at weight 400, line height 1.15 (51px on mobile). Page title (h1).
- **headline-lg:** anthropicSerif 52px at weight 500, line height 1.2. Section headings (h2).
- **headline-md:** anthropicSerif 32px at weight 500, line height 1.1 (23.5px on mobile). Sub-section headings.
- **headline-sm:** anthropicSans 24px at weight 600, line height 1.6. Card and feature titles.
- **body-md:** anthropicSans 17px at weight 400, line height 1.6. Body text.
- **body-sm:** anthropicSans 12px at weight 400, line height 1.6, tracking 0.01em. Secondary and small text.
- **label-md:** anthropicSans 15px at weight 400, line height 1.5. Buttons, navigation and labels.

## Layout

Spacing follows a 4px grid: 97% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 32px, xl 48px.
- **Sections:** 128px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#FFFFFF):

- `rgb(20, 20, 19) 0px 0px 0px 0px`
- `rgb(250, 249, 245) 0px 0px 0px 0px, rgb(209, 207, 197) 0px 0px 0px 1px`
- `rgb(198, 97, 63) 0px 0px 0px 0px`

A few raised panels add a soft drop shadow: `rgba(98, 158, 218, 0.16) 0px 4px 20px 0px`.

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **sm (8px):** 32 elements.
- **xs (4px):** 16 elements.
- **xl (24px):** 16 elements.
- **md (9.6px):** 12 elements.
- **lg (12px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Try Claude”):** #141413 fill, #FAF9F5 text, 15px/500, 8px radius, padding 8px 16px, shadow `rgb(20, 20, 19) 0px 0px 0px 0px`.
- **button-outline (“Continue with Google”):** #FAF9F5 fill, #141413 text, 17px/400, 9.6px radius, padding 8px 20px, border 1px solid #D1CFC5.
- **button-outline-hover:** background #F5F4ED, text #141413 on hover.
- **button-ghost (“Product”):** transparent fill, #30302E text, 15px/400, padding 8px 8px 8px 12px.
- **input-field (“How can I help you today?”):** transparent fill, #FAF9F5 text, 12px/400, padding 4px 0px.
- **card:** #FAF9F5 fill, #141413 text, 15px/400, 32px radius, padding 28px, border 1px solid #D1CFC5, shadow `rgba(0, 0, 0, 0.016) 0px 4px 24px 0px, rgba(0, 0, 0, 0.016) 0px 4px 32px 0px, rgba(0, 0, 0, 0.01) 0px 2px 64px 0px, rgba(0, 0, 0, 0.01) 0px 16px 32px 0px`.
- **link:** transparent fill, #FAF9F5 text, padding 0px.

## Do's and Don'ts

- Do use #FAF9F5 for the page and lift surfaces in small steps: #FFFFFF.
- Do keep text in 4 levels: #141413, #30302E, #5E5D59, #87867F.
- Do use #D97757 as the brand accent: header, logo and key highlights.
- Do keep spacing on the 4px grid.
- Do use 8px corners on most elements; larger surfaces also use 4px, 24px and 9.6px.
- Don't use #87867F for body text; it reaches 3.47:1 on #FAF9F5. Keep it for large text or metadata.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond anthropicSerif and anthropicSans.
- Don't use #D97757 for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.2s, 0.5s, 0.1s, 0.25s. Longer ambient animations run 1s, 0.75s.

- **Easing:** `ease`, `ease-in-out`, `cubic-bezier(0.19, 1, 0.22, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/claude.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
