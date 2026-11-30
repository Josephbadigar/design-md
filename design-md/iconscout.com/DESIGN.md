---
version: alpha
name: IconScout
description: "Light interface measured from iconscout.com: Averta type, vivid blue accents, tonal surfaces and 8px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#1B2026"
  on-surface-muted: "#50657F"
  on-surface-subtle: "#989FB3"
  surface-container-low: "#F5F7FD"
  surface-container: "#E7F7FE"
  surface-container-high: "#EBEDF5"
  overlay: "#FFFFFF24"
  outline: "#EBEDF5"
  outline-variant: "#D8DBEB"
  primary: "#2479FF"
  on-primary: "#FFFFFF"
  secondary: "#2356DB"
  tertiary: "#FFE973"
  link: "#135ED5"
typography:
  headline-display:
    fontFamily: Averta
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.21
    letterSpacing: -0.015em
  headline-lg:
    fontFamily: Averta
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Averta
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.14
  headline-sm:
    fontFamily: Averta
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.33
  title-lg:
    fontFamily: Averta
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.4
  body-md:
    fontFamily: Averta
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Averta
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.56
  body-sm:
    fontFamily: Averta
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.71
  label-lg:
    fontFamily: Averta
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.56
  label-md:
    fontFamily: Averta
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-sm:
    fontFamily: Averta
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.71
  headline-display-mobile:
    fontFamily: Averta
    fontSize: 36px
    fontWeight: 700
    letterSpacing: -0.015em
rounded:
  sm: 8px
  md: 16px
  lg: 20px
  xl: 99px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 32px
  xl: 48px
  gutter: 12px
  margin: 12px
  container: 1344px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: 4px
    padding: 8px 15.04px
    height: 40px
  button-primary-hover:
    backgroundColor: "{colors.link}"
  button-outline:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: 50px
    padding: 12px 23.04px
    height: 54px
  button-outline-hover:
    backgroundColor: "{colors.outline-variant}"
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 8px 12px
    height: 42px
  input-field:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-sm}"
    rounded: 4px
    padding: 4px 8px 4px 32px
  card:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.link}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 0px
  link:
    textColor: "{colors.link}"
---

# IconScout Design System

## Overview

IconScout describes itself as: “Access 15M+ royalty-free assets. Download curated Animated Icons, Stickers, Emojis & Logos for Figma, Adobe & Canva.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text, and **Vivid Blue (#2479FF)** as the main accent.

Type is set in **Averta**. Headlines run large with tight negative tracking; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 8px.

Measured from [iconscout.com](https://iconscout.com/) on November 29, 2026 at 1440×900 and 390×844 from 523 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 16 roles, plus gradient stops #E3F8FF, #00C6FF.

- **White (#FFFFFF):** Page background, seen 17 times. Token `background`, CSS `--white`.
- **Near Black (#000000):** Primary text and headings, seen 14 times. Token `on-surface`.
- **Cool Charcoal (#1B2026):** Secondary text, seen 53 times. Token `on-surface-variant`.
- **Blue (#50657F):** Muted text and metadata, seen 29 times. Token `on-surface-muted`.
- **Blue (#989FB3):** Subtle text and placeholders, seen 4 times. Token `on-surface-subtle`.
- **Cool Snow (#F5F7FD):** Raised areas one step from the page, seen 12 times. Token `surface-container-low`.
- **Pale Cyan (#E7F7FE):** Cards and panels, seen 1 time. Token `surface-container`.
- **Cool Mist (#EBEDF5):** Hover and pressed fills, seen 2 times. Token `surface-container-high`.
- **White 14% (#FFFFFF24):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Cool Mist (#EBEDF5):** Borders and dividers, seen 31 times. Token `outline`.
- **Pale Indigo (#D8DBEB):** Secondary dividers, seen 11 times. Token `outline-variant`.
- **Vivid Blue (#2479FF):** Primary buttons and calls to action, seen 5 times. Token `primary`, CSS `--primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Blue (#2356DB):** Secondary buttons, seen 1 time. Token `secondary`.
- **Light Amber (#FFE973):** Accent in the header. Token `tertiary`.
- **Vivid Blue (#135ED5):** Inline links, seen 85 times. Token `link`.

## Typography

**Averta** carries the whole interface. Fallback stack: `Averta, -apple-system, BlinkMacSystemFont, Segoe UI`.

- **headline-display:** Averta 48px at weight 700, line height 1.21, tracking -0.015em (36px on mobile). Page title (h1).
- **headline-lg:** Averta 36px at weight 700, line height 1.22, tracking -0.015em. Section headings (h2).
- **headline-md:** Averta 28px at weight 700, line height 1.14. Sub-section headings.
- **headline-sm:** Averta 24px at weight 700, line height 1.33. Card and feature titles.
- **title-lg:** Averta 20px at weight 700, line height 1.4. Small titles.
- **body-md:** Averta 16px at weight 400, line height 1.5. Body text.
- **body-lg:** Averta 18px at weight 700, line height 1.56. Lead paragraphs.
- **body-sm:** Averta 14px at weight 400, line height 1.71. Secondary and small text.
- **label-lg:** Averta 18px at weight 500, line height 1.56. Large buttons and tabs.
- **label-md:** Averta 16px at weight 500, line height 1.5. Buttons, navigation and labels.
- **label-sm:** Averta 14px at weight 500, line height 1.71. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (89% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 12px, lg 32px, xl 48px.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1344px.
- **Page margin:** 12px on each side of full-width sections.
- **Breakpoints:** 418px, 562px, 575.98px, 576px, 768px, 1023.98px, 1024px, 1279px, 1279.98px, 1280px, 1350px, 1399.98px, 1400px, 1499px, 1580px, 1800px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.08) 0px 1px 3px 0px, rgba(0, 0, 0, 0.04) 0px 4px 8px 0px`
- `rgba(18, 54, 153, 0.1) 0px 5px 10px 0px`
- `rgba(0, 0, 0, 0.05) 0px 1px 2px 0px, rgba(0, 0, 0, 0.04) 0px 2px 3px 0px`

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **sm (8px):** 344 elements.
- **md (16px):** 44 elements.
- **full (9999px):** 44 elements.
- **lg (20px):** 32 elements.
- **xl (99px):** 32 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #2479FF fill, #FFFFFF text, 14px/500, 4px radius, padding 8px 15.04px, border 1px solid #2479FF.
- **button-primary-hover:** background #135ED5, text #FFFFFF on hover.
- **button-outline (“All Assets”):** #EBEDF5 fill, #000000 text, 18px/500, 50px radius, padding 12px 23.04px, border 1px solid #EBEDF5.
- **button-outline-hover:** background #D8DBEB, text #000000 on hover.
- **button-ghost (“Flux.2 Pro”):** #FFFFFF fill, #1B2026 text, 16px/400, 99px radius, padding 8px 12px, border 1px solid #D8DBEB.
- **input-field (“Search assets”):** transparent fill, #000000 text, 14px/400, 4px radius, padding 4px 8px 4px 32px.
- **card:** #F5F7FD fill, #135ED5 text, 16px/400, 20px radius, padding 0px, shadow `rgba(0, 0, 0, 0.08) 0px 1px 3px 0px, rgba(0, 0, 0, 0.04) 0px 4px 8px 0px`.
- **link:** transparent fill, #135ED5 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F5F7FD, #E7F7FE, #EBEDF5.
- Do keep text in 4 levels: #000000, #1B2026, #50657F, #989FB3.
- Do reserve #2479FF for primary actions and key highlights.
- Do set headlines in Averta with tight tracking (-0.015em).
- Do reuse the measured spacing steps (8px, 12px, 32px).
- Do use 8px corners on most elements; larger surfaces also use 16px, 20px and 99px.
- Don't use #989FB3 for body text; it reaches 2.64:1 on #FFFFFF. Keep it for large text or metadata.
- Don't introduce new font families beyond Averta.
- Don't use #2479FF for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.2s, 0.15s, 0.3s, 0.1s.

- **Easing:** `ease`, `ease-in-out`, `cubic-bezier(0.2, 0.8, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/iconscout.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
