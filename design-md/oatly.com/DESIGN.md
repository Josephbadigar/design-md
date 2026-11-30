---
version: alpha
name: Oatly
description: "Light interface measured from oatly.com: Margo Pro Regular type, light orange accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  surface-container-low: "#FFFEF6"
  surface-container: "#C6C6C6"
  primary: "#FDCF85"
  on-primary: "#000000"
  secondary: "#A0632D"
typography:
  headline-display:
    fontFamily: Margo Pro Regular
    fontSize: 30px
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: Margo Pro Regular
    fontSize: 23px
    fontWeight: 400
    lineHeight: 1.2
  headline-md:
    fontFamily: Margo Pro Regular
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.3
  body-md:
    fontFamily: Margo Pro Regular
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.2
  body-lg:
    fontFamily: Margo Pro Regular
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.3
  body-sm:
    fontFamily: Margo Pro Regular
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.14
  headline-display-mobile:
    fontFamily: Margo Pro Regular
    fontSize: 21px
    fontWeight: 400
    lineHeight: 1
  headline-md-mobile:
    fontFamily: Margo Pro Regular
    fontSize: 17.5px
    fontWeight: 400
    lineHeight: 1.3
rounded:
  full: 9999px
spacing:
  sm: 8px
  md: 16px
  lg: 24px
  gutter: 8px
components:
  button-primary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.body-sm}"
    rounded: 0px
    padding: 12px 16px
    height: 56px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    rounded: 0px
    padding: 12px 16px
    height: 43px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 6px 0px
    height: 47px
  card:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.on-surface}"
---

# Oatly Design System

## Overview

Oatly describes itself as: “A site filled with everything you could possibly think of, and also probably not think of, related to an oat drink company called Oatly.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text, and **Light Orange (#FDCF85)** as the main accent.

Type is set in **Margo Pro Regular**. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [oatly.com](https://www.oatly.com/) on November 29, 2026 at 1440×900 and 390×844 from 159 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 7 roles.

- **White (#FFFFFF):** Page background, seen 26 times. Token `background`, CSS `--color-primary-white`.
- **Near Black (#000000):** Primary text and headings, seen 45 times. Token `on-surface`, CSS `--decline-text`.
- **Warm Snow (#FFFEF6):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Silver (#C6C6C6):** Cards and panels, seen 3 times. Token `surface-container`, CSS `--color-primary-gray`.
- **Light Orange (#FDCF85):** Brand accent (CSS variable), seen 6 times. Token `primary`, CSS `--color-primary-yellow`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Orange (#A0632D):** Accent (CSS variable). Token `secondary`.

## Typography

**Margo Pro Regular** carries the whole interface. Fallback stack: `Margo Pro Regular, sans-serif`. Other loaded fonts: Margo Pro Bold, oatly-icons.

- **headline-display:** Margo Pro Regular 30px at weight 400, line height 1, uppercase (21px on mobile). Page title (h1).
- **headline-lg:** Margo Pro Regular 23px at weight 400, line height 1.2. Section headings (h2).
- **headline-md:** Margo Pro Regular 20px at weight 400, line height 1.3 (17.5px on mobile). Sub-section headings.
- **body-md:** Margo Pro Regular 16px at weight 400, line height 1.2. Body text.
- **body-lg:** Margo Pro Regular 18px at weight 400, line height 1.3. Lead paragraphs.
- **body-sm:** Margo Pro Regular 14px at weight 400, line height 1.14. Secondary and small text.

## Layout

Spacing is mostly on a 4px grid (73% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** sm 8px, md 16px, lg 24px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 480px, 767px, 768px, 991px, 992px, 1199px, 1200px, 1439px, 1440px, 1680px, 1921px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgb(0, 0, 0) 2px 2px 0px 0px`

Hairline rings and inset highlights also appear: `rgb(0, 0, 0) 0px 0px 0px 1px inset`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“TAKE ME TO UNITED STATES”):** #000000 fill, #FFFFFF text, 14px/400, padding 12px 16px.
- **button-outline (“READ MORE →”):** #FFFFFF fill, #000000 text, 19.4737px/400, padding 12px 16px, shadow `rgb(0, 0, 0) 0px 0px 0px 1px inset`.
- **button-ghost (“PRODUCTS”):** transparent fill, #000000 text, 16px/400, padding 6px 0px, border 8px solid #FFFFFF.
- **card:** transparent fill, #000000 text, 16px/400, padding 0px, border 1px solid #000000, shadow `rgb(0, 0, 0) 2px 2px 0px 0px`.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #FFFEF6, #C6C6C6.
- Do use #FDCF85 as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 24px).
- Do make buttons and chips fully rounded (9999px).
- Don't introduce new font families beyond Margo Pro Regular.
- Don't use #FDCF85 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.3s.

- **Easing:** `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/oatly.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
