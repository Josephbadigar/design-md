---
version: alpha
name: Zoho
description: "Light interface measured from zoho.com: Zoho Puvi Regular type with Zoho Puvi Medium, vivid amber accents, tonal surfaces and 2px corners."
colors:
  background: "#F8F9FB"
  surface: "#F8F9FB"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#333333"
  on-surface-muted: "#4A4A4A"
  surface-container-low: "#F3F5F9"
  surface-container: "#FFFFFF"
  surface-container-high: "#E0EDFD"
  surface-container-highest: "#EFE4FB"
  outline: "#CCCCCC"
  outline-variant: "#FFFFFF"
  primary: "#FED600"
  on-primary: "#000000"
  secondary: "#056CB8"
  tertiary: "#0047FF"
  error: "#EE0014"
typography:
  display-hero:
    fontFamily: Zoho Puvi Regular
    fontSize: 50px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.034em
  headline-display:
    fontFamily: Zoho Puvi Regular
    fontSize: 44px
    fontWeight: 400
    lineHeight: 1.26
    letterSpacing: -0.045em
  headline-lg:
    fontFamily: Zoho Puvi Regular
    fontSize: 30px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Zoho Puvi Medium
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: -0.019em
  headline-sm:
    fontFamily: Zoho Puvi Regular
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: -0.012em
  title-lg:
    fontFamily: Zoho Puvi Regular
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: -0.014em
  body-md:
    fontFamily: Zoho Puvi Regular
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Zoho Puvi Regular
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: Zoho Puvi Regular
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  caption:
    fontFamily: Zoho Puvi Regular
    fontSize: 13px
    fontWeight: 400
    lineHeight: 0.92
  headline-display-mobile:
    fontFamily: Zoho Puvi Regular
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.26
    letterSpacing: -0.031em
  headline-md-mobile:
    fontFamily: Zoho Puvi Medium
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: -0.008em
  headline-sm-mobile:
    fontFamily: Zoho Puvi Regular
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: -0.017em
rounded:
  sm: 2px
  md: 6px
  full: 9999px
spacing:
  sm: 5px
  md: 10px
  lg: 20px
  xl: 40px
  gutter: 9px
  section: 90px
components:
  button-primary:
    backgroundColor: "{colors.error}"
    textColor: "{colors.surface-container}"
    rounded: "{rounded.sm}"
    padding: 18px 40px 18px 25px
    height: 50px
  button-outline:
    textColor: "{colors.secondary}"
    rounded: "{rounded.sm}"
    padding: 18px 45px 18px 25px
    height: 52px
  button-ghost:
    textColor: "{colors.error}"
    rounded: "{rounded.sm}"
    padding: 8px 13px
    height: 33px
  link:
    textColor: "{colors.on-surface-variant}"
---

# Zoho Design System

## Overview

Zoho describes itself as: “A unique and powerful software suite trusted by millions of businesses worldwide. Zoho covers your end-to-end business needs, from sales and marketing to finance, HR, and beyond.” The interface is light, built on **Snow (#F8F9FB)** with **Near Black (#000000)** text, and **Vivid Amber (#FED600)** as the main accent.

Type is set in **Zoho Puvi Regular** and **Zoho Puvi Medium**. Headlines run large with tight negative tracking; body text is 17px. The surface language is flat. Corners are mostly 2px.

Measured from [zoho.com](https://www.zoho.com/) on November 29, 2026 at 1440×900 and 390×844 from 234 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 15 roles, plus gradient stops #2B6ECB, #1E448B, #F84848, #582467.

- **Snow (#F8F9FB):** Page background, seen 4 times. Token `background`, CSS `--bg-light`.
- **Near Black (#000000):** Primary text and headings, seen 26 times. Token `on-surface`.
- **Graphite (#333333):** Secondary text, seen 66 times. Token `on-surface-variant`.
- **Graphite (#4A4A4A):** Muted text and metadata, seen 6 times. Token `on-surface-muted`.
- **Cool Snow (#F3F5F9):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **White (#FFFFFF):** Cards and panels, seen 2 times. Token `surface-container`, CSS `--zsiqf-primary-bg`.
- **Pale Blue (#E0EDFD):** Hover and pressed fills, seen 1 time. Token `surface-container-high`.
- **Pale Violet (#EFE4FB):** Highest raised elements, seen 1 time. Token `surface-container-highest`.
- **Silver (#CCCCCC):** Borders and dividers, seen 11 times. Token `outline`.
- **White (#FFFFFF):** Secondary dividers, seen 8 times. Token `outline-variant`, CSS `--zsiqf-primary-bg`.
- **Vivid Amber (#FED600):** Brand color on large areas, seen 2 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Dark Blue (#056CB8):** Accent in text, fills and borders, seen 12 times. Token `secondary`.
- **Vivid Blue (#0047FF):** Accent (CSS variable). Token `tertiary`.
- **Vivid Red (#EE0014):** Errors and destructive states, seen 10 times. Token `error`.

## Typography

**Zoho Puvi Regular** and **Zoho Puvi Medium** share the interface. Fallback stack: `Zoho_Puvi_Regular`. Other loaded fonts: Zoho_Puvi_Regular, Zoho_Puvi_Medium, Zoho_Puvi_SemiBold, Zoho_Puvi_Bold.

- **display-hero:** Zoho Puvi Regular 50px at weight 400, line height 1, tracking -0.034em. Oversized hero statements.
- **headline-display:** Zoho Puvi Regular 44px at weight 400, line height 1.26, tracking -0.045em (32px on mobile). Page title (h1).
- **headline-lg:** Zoho Puvi Regular 30px at weight 400, line height 1.2, tracking -0.02em. Section headings (h2).
- **headline-md:** Zoho Puvi Medium 26px at weight 400, line height 1.25, tracking -0.019em (24px on mobile). Sub-section headings.
- **headline-sm:** Zoho Puvi Regular 24px at weight 400, line height 1.25, tracking -0.012em (18px on mobile). Card and feature titles.
- **title-lg:** Zoho Puvi Regular 22px at weight 400, line height 1.6, tracking -0.014em. Small titles.
- **body-md:** Zoho Puvi Regular 17px at weight 400, line height 1.5. Body text.
- **body-lg:** Zoho Puvi Regular 18px at weight 400, line height 1.6. Lead paragraphs.
- **body-sm:** Zoho Puvi Regular 16px at weight 400, line height 1.5. Secondary and small text.
- **caption:** Zoho Puvi Regular 13px at weight 400, line height 0.92. Captions and fine print.

## Layout

Spacing does not follow a strict grid: 13% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** sm 5px, md 10px, lg 20px, xl 40px.
- **Sections:** 90px vertical padding between major sections.
- **Gaps:** 9px is the most common gap in flex and grid layouts.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#F3F5F9 → #FFFFFF → #E0EDFD → #EFE4FB) and #CCCCCC borders.

## Shapes

Most elements use 2px corners. Measured radii, most used first:

- **sm (2px):** 32 elements.
- **md (6px):** 14 elements.
- **full (9999px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“GET STARTED FOR FREE”):** #EE0014 fill, #FFFFFF text, 14px/400, 2px radius, padding 18px 40px 18px 25px.
- **button-outline (“LEARN MORE”):** transparent fill, #056CB8 text, 14px/400, 2px radius, padding 18px 45px 18px 25px, border 1px solid #056CB8.
- **button-ghost (“Sign Up”):** transparent fill, #EE0014 text, 15px/400, 2px radius, padding 8px 13px, border 1px solid #EE0014.
- **link:** transparent fill, #333333 text, padding 0px.

## Do's and Don'ts

- Do use #F8F9FB for the page and lift surfaces in small steps: #F3F5F9, #FFFFFF, #E0EDFD, #EFE4FB.
- Do keep text in 3 levels: #000000, #333333, #4A4A4A.
- Do use #FED600 as the brand accent: header, logo and key highlights.
- Do set headlines in Zoho Puvi Regular with tight tracking (-0.045em).
- Do reuse the measured spacing steps (5px, 10px, 20px).
- Do use 2px corners on most elements; larger surfaces also use 6px.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Zoho Puvi Regular and Zoho Puvi Medium.
- Don't use #FED600 for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.3s, 0.4s.

- **Easing:** `ease`, `ease-in-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/zoho.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
