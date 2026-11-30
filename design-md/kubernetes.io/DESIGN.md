---
version: alpha
name: Kubernetes
description: "Light interface measured from kubernetes.io: Open Sans type, blue accents, tonal surfaces and 6px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#212529"
  on-background: "#212529"
  on-surface-variant: "#495057"
  surface-container-low: "#F9F9F9"
  overlay: "#4C4C4C1A"
  outline: "#DEE2E6"
  primary: "#326CE5"
  on-primary: "#FFFFFF"
  inverse-surface: "#303030"
  secondary: "#ADC4F5"
  tertiary: "#142B5C"
typography:
  headline-display:
    fontFamily: Open Sans
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.2
  headline-lg:
    fontFamily: Open Sans
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.2
  headline-md:
    fontFamily: Open Sans
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.2
  headline-sm:
    fontFamily: Open Sans
    fontSize: 21.5px
    fontWeight: 500
    lineHeight: 1.2
  body-md:
    fontFamily: Open Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Open Sans
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: Open Sans
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.2
  headline-lg-mobile:
    fontFamily: Open Sans
    fontSize: 25px
    fontWeight: 700
    lineHeight: 1.2
rounded:
  sm: 6px
  md: 8px
spacing:
  xs: 3.2px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  section: 60px
  margin: 20px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: 12.8px
    height: 46px
  button-primary-hover:
    backgroundColor: "#1A53CA"
  button-ghost:
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 8px
  input-field:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.sm}"
    padding: 6px 12px
  link:
    textColor: "{colors.on-primary}"
---

# Kubernetes Design System

## Overview

Kubernetes describes itself as: “Kubernetes, also known as K8s, is an open source system for automating deployment, scaling, and management of containerized applications. It groups containers that make up an application into logical units for easy manag” The interface is light, built on **White (#FFFFFF)** with **Cool Graphite (#212529)** text, and **Blue (#326CE5)** as the main accent.

Type is set in **Open Sans**. Headlines run large; body text is 14px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 6px.

Measured from [kubernetes.io](https://kubernetes.io/) on November 29, 2026 at 1440×900 and 390×844 from 130 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **White (#FFFFFF):** Page background, seen 5 times. Token `background`, CSS `--bs-white`.
- **Cool Graphite (#212529):** Primary text and headings, seen 12 times. Token `on-surface`, CSS `--td-gcs-text`.
- **Cool Slate (#495057):** Secondary text, seen 2 times. Token `on-surface-variant`, CSS `--bs-dark-text-emphasis`.
- **Snow (#F9F9F9):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Graphite 10% (#4C4C4C1A):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Cool Mist (#DEE2E6):** Borders and dividers, seen 1 time. Token `outline`, CSS `--td-gcs-border`.
- **Blue (#326CE5):** Primary buttons and calls to action, seen 18 times. Token `primary`, CSS `--bs-primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Graphite (#303030):** High-contrast fills, seen 1 time. Token `inverse-surface`.
- **Light Blue (#ADC4F5):** Accent (CSS variable). Token `secondary`.
- **Deep Blue (#142B5C):** Accent (CSS variable). Token `tertiary`.

## Typography

**Open Sans** carries the whole interface. Fallback stack: `Open Sans, -apple-system, BlinkMacSystemFont, Segoe UI`. Other loaded fonts: font awesome 6 free, font awesome 6 brands.

- **headline-display:** Open Sans 40px at weight 500, line height 1.2 (28px on mobile). Page title (h1).
- **headline-lg:** Open Sans 32px at weight 700, line height 1.2 (25px on mobile). Section headings (h2).
- **headline-md:** Open Sans 24px at weight 500, line height 1.2. Sub-section headings.
- **headline-sm:** Open Sans 21.5px at weight 500, line height 1.2. Card and feature titles.
- **body-md:** Open Sans 14px at weight 400, line height 1.5. Body text.
- **body-lg:** Open Sans 16px at weight 400, line height 1.5. Lead paragraphs.
- **label-md:** Open Sans 14px at weight 700, line height 1.5. Buttons, navigation and labels.

## Layout

Spacing is mostly on a 4px grid (89% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 3.2px, sm 8px, md 16px, lg 24px, xl 48px.
- **Sections:** 60px vertical padding between major sections.
- **Page margin:** 20px on each side of full-width sections.
- **Breakpoints:** 575.98px, 576px, 767.98px, 768px, 991.98px, 992px, 1199.98px, 1200px, 1399.98px, 1400px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps (#F9F9F9) and hairline rings:

- `rgb(0, 0, 0) 0px 0px 0px 0px`
- `rgba(0, 0, 0, 0.075) 0px 1px 2px 0px inset`

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **sm (6px):** 12 elements.
- **md (8px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Learn Kubernetes Basics”):** #326CE5 fill, #FFFFFF text, 22.4px/400, 6px radius, padding 12.8px.
- **button-primary-hover:** background #1A53CA, text #FFFFFF on hover.
- **button-ghost (“Versions”):** transparent fill, #FFFFFF text, 14px/700, padding 8px.
- **input-field (“Search this site”):** transparent fill, #212529 text, 16px/400, 6px radius, padding 6px 12px, border 1px solid #DEE2E6, shadow `rgba(0, 0, 0, 0.075) 0px 1px 2px 0px inset`.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F9F9F9.
- Do keep text in 2 levels: #212529, #495057.
- Do reserve #326CE5 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 24px).
- Do use 6px corners on most elements; larger surfaces also use 8px.
- Don't add drop shadows for depth; use hairline rings and tonal surfaces.
- Don't introduce new font families beyond Open Sans.
- Don't use #326CE5 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.15s, 0.3s.

- **Easing:** `ease-in-out`, `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/kubernetes.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
