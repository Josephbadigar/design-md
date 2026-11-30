---
version: alpha
name: coss.com
description: "Light monochrome interface measured from coss.com: fontCalSans type with fontText, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#181818"
  on-background: "#181818"
  on-surface-variant: "#626262"
  on-surface-muted: "#696969"
  on-surface-subtle: "#939393"
  surface-container-low: "#FFFFFFE6"
  surface-container: "#F5F5F5"
  surface-container-high: "#F0F0F0"
  overlay: "#FFFFFF0A"
  overlay-strong: "#FFFFFF29"
  outline: "#E6E6E6"
  outline-variant: "#FFFFFF1A"
  primary: "#181818"
  on-primary: "#FFFFFF"
  secondary: "#2B7FFF"
  success: "#00BC7D"
typography:
  headline-display:
    fontFamily: fontCalSans
    fontSize: 80px
    fontWeight: 600
    lineHeight: 1.04
    letterSpacing: -0.018em
  headline-lg:
    fontFamily: fontCalSans
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.01em
  headline-md:
    fontFamily: fontCalSans
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.01em
  body-md:
    fontFamily: fontText
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: -0.023em
  body-lg:
    fontFamily: fontText
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.02em
  label-md:
    fontFamily: fontText
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: -0.023em
  code:
    fontFamily: fontMono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.63
  headline-display-mobile:
    fontFamily: fontCalSans
    fontSize: 44px
    fontWeight: 600
    lineHeight: 1.04
    letterSpacing: -0.018em
  headline-md-mobile:
    fontFamily: fontCalSans
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.01em
rounded:
  sm: 9.6px
  md: 20px
  lg: 22px
  xl: 28px
  full: 9999px
spacing:
  xs: 4px
  sm: 6px
  md: 16px
  lg: 20px
  xl: 48px
  gutter: 8px
  section: 96px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 0px 9px
    height: 28px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 0px 11px
    height: 32px
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 0px 20px
    height: 36px
  card:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.xl}"
    padding: 6px
  link:
    textColor: "{colors.on-surface-muted}"
---

# coss.com Design System

## Overview

coss.com describes itself as: “One API key and one SDK for email, AI agent inboxes, SMS, one-time codes, e-signatures, forms, scheduling, webhooks and risk checks.” The interface is light, built on **White (#FFFFFF)** with **Charcoal (#181818)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **fontCalSans** and **fontText**, with **fontMono** for code. Headlines run large with tight negative tracking; body text is 14px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [coss.com](https://coss.com/) on November 29, 2026 at 1440×900 and 390×844 from 426 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 16 roles.

- **White (#FFFFFF):** Page background, seen 21 times. Token `background`, CSS `--sidebar-primary-foreground`.
- **Charcoal (#181818):** Primary text and headings, seen 73 times. Token `on-surface`, CSS `--color-card-foreground`.
- **Slate (#626262):** Secondary text, seen 5 times. Token `on-surface-variant`.
- **Slate (#696969):** Muted text and metadata, seen 67 times. Token `on-surface-muted`.
- **Gray (#939393):** Subtle text and placeholders, seen 6 times. Token `on-surface-subtle`.
- **White 90% (#FFFFFFE6):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Snow (#F5F5F5):** Cards and panels, seen 12 times. Token `surface-container`.
- **Mist (#F0F0F0):** Hover and pressed fills, seen 5 times. Token `surface-container-high`, CSS `--color-fd-secondary`.
- **White 4% (#FFFFFF0A):** Translucent fill for cards and controls, seen 2 times. Token `overlay`.
- **White 16% (#FFFFFF29):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Mist (#E6E6E6):** Borders and dividers, seen 13 times. Token `outline`, CSS `--border`.
- **White 10% (#FFFFFF1A):** Secondary dividers, seen 4 times. Token `outline-variant`.
- **Charcoal (#181818):** Primary buttons and calls to action, seen 97 times. Token `primary`, CSS `--color-card-foreground`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Blue (#2B7FFF):** Accent in text, fills and borders, seen 2 times. Token `secondary`.
- **Dark Teal (#00BC7D):** Success and positive states, seen 4 times. Token `success`.

## Typography

**fontCalSans**, **fontText** and **fontMono** (monospace) share the interface. Fallback stack: `fontCalSans, fontCalSans Fallback`.

- **headline-display:** fontCalSans 80px at weight 600, line height 1.04, tracking -0.018em (44px on mobile). Page title (h1).
- **headline-lg:** fontCalSans 48px at weight 600, line height 1.1, tracking -0.01em. Section headings (h2).
- **headline-md:** fontCalSans 40px at weight 600, line height 1.1, tracking -0.01em (30px on mobile). Sub-section headings.
- **body-md:** fontText 14px at weight 400, line height 1.43, tracking -0.023em. Body text.
- **body-lg:** fontText 16px at weight 400, line height 1.5, tracking -0.02em. Lead paragraphs.
- **label-md:** fontText 14px at weight 500, line height 1.43, tracking -0.023em. Buttons, navigation and labels.
- **code:** fontMono 13px at weight 400, line height 1.63. Code and technical values.

## Layout

Spacing does not follow a strict grid: 53% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 6px, md 16px, lg 20px, xl 48px.
- **Sections:** 96px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 1600px, 2000px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgb(230, 230, 230) 0px 0px 0px 1px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`
- `rgba(0, 0, 0, 0.08) 0px 1px 2px 0px, rgba(0, 0, 0, 0.04) 0px 0px 0px 1px`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklab(0.999994 0.0000455678 0.0000200868 / 0.1) 0px 0px 0px 1px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **sm (9.6px):** 105 elements.
- **full (9999px):** 56 elements.
- **md (20px):** 40 elements.
- **lg (22px):** 20 elements.
- **xl (28px):** 20 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #181818 fill, #FFFFFF text, 14px/500, 9999px radius, padding 0px 9px, border 1px solid #181818.
- **button-outline (“Search Ctrl K”):** #FFFFFF fill, #696969 text, 14px/500, 9999px radius, padding 0px 11px, border 1px solid #DEDEDE.
- **button-ghost (“Quickstart”):** #FFFFFF fill, #181818 text, 14px/500, 9999px radius, padding 0px 20px, border 1px solid #DEDEDE.
- **card:** #F5F5F5 fill, #181818 text, 16px/400, 28px radius, padding 6px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 1px 2px 0px, rgba(0, 0, 0, 0.16) 0px 12px 32px -12px`.
- **link:** transparent fill, #696969 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #FFFFFFE6, #F5F5F5, #F0F0F0.
- Do keep text in 4 levels: #181818, #626262, #696969, #939393.
- Do let contrast carry emphasis; primary actions use #181818 on #FFFFFF.
- Do set headlines in fontCalSans with tight tracking (-0.018em).
- Do reuse the measured spacing steps (6px, 16px, 20px).
- Do make buttons and chips fully rounded (9999px); most other elements use 9.6px corners.
- Don't use #939393 for body text; it reaches 3.07:1 on #FFFFFF. Keep it for large text or metadata.
- Don't introduce new font families beyond fontCalSans, fontText and fontMono.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.15s, 0.3s, 0.24s, 0.2s.

- **Easing:** `ease`, `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0.2, 0.8, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/coss.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
