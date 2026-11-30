---
version: alpha
name: Mural
description: "Light interface measured from mural.co: STK Bureau type with ABC Social, teal accents, tonal surfaces and 8px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#808080"
  on-surface-muted: "#8C8C8C"
  surface-container-low: "#FBFBFB"
  surface-container: "#F3F3F3"
  surface-container-high: "#D5F8E0"
  surface-container-highest: "#EEEEEE"
  outline: "#DCE1E5"
  primary: "#00C27A"
  on-primary: "#000000"
  secondary: "#B4F5C8"
  success: "#007B3B"
typography:
  headline-display:
    fontFamily: STK Bureau
    fontSize: 80px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.05em
  headline-lg:
    fontFamily: STK Bureau
    fontSize: 70px
    fontWeight: 300
    lineHeight: 1
    letterSpacing: -0.04em
  headline-md:
    fontFamily: STK Bureau
    fontSize: 54px
    fontWeight: 300
    lineHeight: 1.2
  headline-sm:
    fontFamily: STK Bureau
    fontSize: 40px
    fontWeight: 300
    lineHeight: 1.2
    letterSpacing: -0.04em
  title-lg:
    fontFamily: STK Bureau
    fontSize: 32px
    fontWeight: 300
    lineHeight: 1.5
  body-md:
    fontFamily: ABC Social
    fontSize: 16px
    fontWeight: 300
    lineHeight: 1.5
  body-lg:
    fontFamily: ABC Social
    fontSize: 18px
    fontWeight: 300
    lineHeight: 1.5
  body-sm:
    fontFamily: ABC Social
    fontSize: 14px
    fontWeight: 300
    lineHeight: 1.5
  caption:
    fontFamily: ABC Social
    fontSize: 11px
    fontWeight: 300
    lineHeight: 1
  label-md:
    fontFamily: ABC Social
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.1
  headline-display-mobile:
    fontFamily: STK Bureau
    fontSize: 48px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.05em
  headline-lg-mobile:
    fontFamily: STK Bureau
    fontSize: 32px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.087em
  headline-md-mobile:
    fontFamily: STK Bureau
    fontSize: 24px
    fontWeight: 300
    lineHeight: 1.2
    letterSpacing: -0.04em
rounded:
  sm: 8px
  md: 14px
  lg: 16px
  xl: 24px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40.8px
  gutter: 8px
  section: 112px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 9px 52.8px 9px 16px
    height: 40px
  button-primary-hover:
    backgroundColor: "#03AF6E"
  button-secondary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 0px
    height: 40px
  button-outline:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 0px
    height: 40px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
  input-field:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 11.04px 17.92px 22.08px 17.92px
  link:
    textColor: "{colors.on-surface}"
---

# Mural Design System

## Overview

Mural describes itself as: “Boost team collaboration and innovation with Mural, the AI-powered visual workspace. Plan, strategize, and execute projects seamlessly on one intuitive tool.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text, and **Teal (#00C27A)** as the main accent.

Type is set in **STK Bureau** and **ABC Social**. Headlines run large with tight negative tracking; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 8px.

Measured from [mural.co](https://www.mural.co/) on November 29, 2026 at 1440×900 and 390×844 from 289 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 13 roles.

- **White (#FFFFFF):** Page background, seen 16 times. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 87 times. Token `on-surface`, CSS `--_semantics---color--surface-inverse`.
- **Gray (#808080):** Secondary text, seen 2 times. Token `on-surface-variant`.
- **Gray (#8C8C8C):** Muted text and metadata, seen 2 times. Token `on-surface-muted`.
- **Snow (#FBFBFB):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`.
- **Mist (#F3F3F3):** Cards and panels, seen 4 times. Token `surface-container`.
- **Pale Green (#D5F8E0):** Hover and pressed fills, seen 2 times. Token `surface-container-high`.
- **Mist (#EEEEEE):** Highest raised elements, seen 7 times. Token `surface-container-highest`.
- **Cool Mist (#DCE1E5):** Borders and dividers, seen 18 times. Token `outline`, CSS `--_colors-v2---border-color-light`.
- **Teal (#00C27A):** Primary buttons and calls to action, seen 14 times. Token `primary`, CSS `--jade`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Light Green (#B4F5C8):** Accent in text, fills and borders, seen 2 times. Token `secondary`.
- **Dark Green (#007B3B):** Success and positive states, seen 2 times. Token `success`.

## Typography

**STK Bureau** and **ABC Social** share the interface. Fallback stack: `STK Bureau, Times New Roman, sans-serif`.

- **headline-display:** STK Bureau 80px at weight 300, line height 1.1, tracking -0.05em (48px on mobile). Page title (h1).
- **headline-lg:** STK Bureau 70px at weight 300, line height 1, tracking -0.04em (32px on mobile). Section headings (h2).
- **headline-md:** STK Bureau 54px at weight 300, line height 1.2 (24px on mobile). Sub-section headings.
- **headline-sm:** STK Bureau 40px at weight 300, line height 1.2, tracking -0.04em. Card and feature titles.
- **title-lg:** STK Bureau 32px at weight 300, line height 1.5. Small titles.
- **body-md:** ABC Social 16px at weight 300, line height 1.5. Body text.
- **body-lg:** ABC Social 18px at weight 300, line height 1.5. Lead paragraphs.
- **body-sm:** ABC Social 14px at weight 300, line height 1.5. Secondary and small text.
- **caption:** ABC Social 11px at weight 300, line height 1. Captions and fine print.
- **label-md:** ABC Social 16px at weight 500, line height 1.1. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 68% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 16px, lg 24px, xl 40.8px.
- **Sections:** 112px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 420px, 479px, 480px, 767px, 768px, 769px, 991px, 992px, 1024px, 1099px, 1100px, 1175px, 1229px, 1440px, 1920px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.08) 0px 4px 4px 0px`
- `rgba(0, 0, 0, 0.08) 0px 5.53px 7.38px 0px`

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **sm (8px):** 176 elements.
- **xl (24px):** 44 elements.
- **md (14px):** 16 elements.
- **lg (16px):** 12 elements.
- **full (9999px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get started free”):** #00C27A fill, #000000 text, 16px/500, 8px radius, padding 9px 52.8px 9px 16px.
- **button-primary-hover:** background #03AF6E, text #000000 on hover.
- **button-secondary (“Sign up free”):** #000000 fill, #FFFFFF text, 16px/300, 8px radius, padding 0px.
- **button-outline (“Book a demo”):** transparent fill, #000000 text, 16px/300, 8px radius, padding 0px, border 2px solid #DCE1E5.
- **button-ghost (“Product”):** transparent fill, #000000 text, 16px/300, 8px radius, padding 8px 16px.
- **input-field (“Enter your email”):** #000000 fill, #FFFFFF text, 16px/300, 8px radius, padding 8px 16px, border 2px solid #4F5457.
- **card:** #FFFFFF fill, #000000 text, 16px/300, 16px radius, padding 11.04px 17.92px 22.08px 17.92px, shadow `rgba(0, 0, 0, 0.08) 0px 5.53px 7.38px 0px`.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #FBFBFB, #F3F3F3, #D5F8E0, #EEEEEE.
- Do keep text in 3 levels: #000000, #808080, #8C8C8C.
- Do reserve #00C27A for primary actions and key highlights.
- Do set headlines in STK Bureau with tight tracking (-0.05em).
- Do reuse the measured spacing steps (8px, 16px, 24px).
- Do use 8px corners on most elements; larger surfaces also use 24px, 14px and 16px.
- Don't use #808080 for body text; it reaches 3.95:1 on #FFFFFF. Keep it for large text or metadata.
- Don't use #8C8C8C for body text; it reaches 3.36:1 on #FFFFFF. Keep it for large text or metadata.
- Don't introduce new font families beyond STK Bureau and ABC Social.
- Don't use #00C27A for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.3s, 0.2s.

- **Easing:** `cubic-bezier(0.23, 1, 0.32, 1)`, `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/mural.co/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
