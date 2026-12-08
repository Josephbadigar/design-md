---
version: alpha
name: Chase.com
description: "Light interface measured from chase.com: Open Sans type, dark blue accents, tonal surfaces and 4px corners."
colors:
  background: "#F5F7F8"
  surface: "#F5F7F8"
  on-surface: "#101820"
  on-background: "#101820"
  surface-container-low: "#FFFFFF"
  outline: "#C6C4C4"
  primary: "#005EB8"
  on-primary: "#FFFFFF"
  secondary: "#002F6C"
typography:
  headline-display:
    fontFamily: Open Sans
    fontSize: 32px
    fontWeight: 700
    lineHeight: 0.75
  headline-lg:
    fontFamily: Open Sans
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1
  body-md:
    fontFamily: Open Sans
    fontSize: 19px
    fontWeight: 700
    lineHeight: 1.28
  body-sm:
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
  label-md:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-sm:
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.33
rounded:
  md: 4px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 24px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 6px 16px
    height: 32px
  button-primary-hover:
    backgroundColor: "#004692"
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.primary}"
---

# Chase.com Design System

## Overview

Chase.com describes itself as: “To enjoy the best experience on chase.com, be sure your Web browser and operating system meet the recommendations.” The interface is light, built on **Snow (#F5F7F8)** with **Cool Charcoal (#101820)** text, and **Dark Blue (#005EB8)** as the main accent.

Type is set in **Open Sans**. Headlines run large; body text is 19px. The surface language is flat. Corners are mostly 4px.

Measured from [chase.com](https://www.chase.com/digital/resources/privacy-security/security/system-requirements) on December 7, 2026 at 1440×900 and 390×844 from 308 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 7 roles.

- **Snow (#F5F7F8):** Page background. Token `background`.
- **Cool Charcoal (#101820):** Primary text and headings, seen 60 times. Token `on-surface`, CSS `--dropdown-item-color`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`, CSS `--light-background-text-color`.
- **Silver (#C6C4C4):** Borders and dividers, seen 1 time. Token `outline`.
- **Dark Blue (#005EB8):** Brand color on large areas, seen 17 times. Token `primary`, CSS `--flip-card-link-color`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Deep Blue (#002F6C):** Accent (CSS variable). Token `secondary`.

## Typography

**Open Sans** carries the whole interface. Fallback stack: `Open Sans, Helvetica Neue, helvetica, arial`.

- **headline-display:** Open Sans 32px at weight 700, line height 0.75. Page title (h1).
- **headline-lg:** Open Sans 24px at weight 700, line height 1. Section headings (h2).
- **body-md:** Open Sans 19px at weight 700, line height 1.28. Body text.
- **body-sm:** Open Sans 12px at weight 400, line height 1.33. Secondary and small text.
- **label-md:** Open Sans 16px at weight 400, line height 1.5. Buttons, navigation and labels.
- **label-sm:** Open Sans 12px at weight 600, line height 1.33. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (84% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 12px, lg 24px.
- **Breakpoints:** 0px, 320px, 321px, 576px, 768px, 992px, 1200px, 1400px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF) and #C6C4C4 borders.

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **md (4px):** 20 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign in”):** #005EB8 fill, #FFFFFF text, 16px/400, 4px radius, padding 6px 16px.
- **button-primary-hover:** background #004692, text #FFFFFF on hover.
- **button-ghost (“Customer service”):** transparent fill, #101820 text, 16px/400, padding 0px.
- **link:** transparent fill, #005EB8 text, padding 0px.

## Do's and Don'ts

- Do use #F5F7F8 for the page and lift surfaces in small steps: #FFFFFF.
- Do use #005EB8 as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (8px, 12px, 24px).
- Do use 4px corners on most elements.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Open Sans.
- Don't use #005EB8 for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s.

- **Easing:** `cubic-bezier(0, 0.4, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/chase.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
