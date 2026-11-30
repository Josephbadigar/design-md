---
version: alpha
name: Lottielab
description: "Light interface measured from lottielab.com: Plus Jakarta Sans type, light indigo accents, tonal surfaces and 12px corners."
colors:
  background: "#F3F4F6"
  surface: "#F3F4F6"
  on-surface: "#111827"
  on-background: "#111827"
  on-surface-variant: "#2F2B4A"
  on-surface-muted: "#6B7280"
  on-surface-subtle: "#9CA3AF"
  surface-container-low: "#F6F6F6"
  surface-container: "#FFF6EF"
  surface-container-high: "#FFFFFF"
  surface-container-highest: "#D9DBDA"
  outline: "#E5E7EB"
  primary: "#7270FF"
  on-primary: "#FFFFFF"
  secondary: "#3585FF"
  tertiary: "#1560FB"
typography:
  headline-display:
    fontFamily: Plus Jakarta Sans
    fontSize: 60px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.11
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.56
    letterSpacing: -0.025em
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.71
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.56
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: -0.025em
rounded:
  sm: 6px
  md: 12px
spacing:
  xs: 2px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 48px
  gutter: 16px
  section: 96px
  margin: 96px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px
    height: 38px
  button-primary-hover:
    backgroundColor: "#8887FD"
---

# Lottielab Design System

## Overview

Lottielab describes itself as: “Create and ship animations to your products faster. Bring your websites and apps to life with the simplest editor for Lottie animations.” The interface is light, built on **Snow (#F3F4F6)** with **Deep Blue (#111827)** text, and **Light Indigo (#7270FF)** as the main accent.

Type is set in **Plus Jakarta Sans**. Headlines run large with tight negative tracking; body text is 16px. The surface language is flat. Corners are mostly 12px.

Measured from [lottielab.com](https://www.lottielab.com/) on November 29, 2026 at 1440×900 and 390×844 from 261 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles, plus gradient stops #FACC15, #F97316, #EC4899, #F87171.

- **Snow (#F3F4F6):** Page background, seen 3 times. Token `background`.
- **Deep Blue (#111827):** Primary text and headings, seen 21 times. Token `on-surface`.
- **Dark Indigo (#2F2B4A):** Secondary text, seen 14 times. Token `on-surface-variant`.
- **Cool Slate (#6B7280):** Muted text and metadata, seen 18 times. Token `on-surface-muted`.
- **Blue (#9CA3AF):** Subtle text and placeholders, seen 33 times. Token `on-surface-subtle`.
- **Snow (#F6F6F6):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **Warm Snow (#FFF6EF):** Cards and panels, seen 2 times. Token `surface-container`.
- **White (#FFFFFF):** Hover and pressed fills, seen 4 times. Token `surface-container-high`, CSS `--tw-ring-offset-color`.
- **Silver (#D9DBDA):** Highest raised elements, seen 1 time. Token `surface-container-highest`.
- **Cool Mist (#E5E7EB):** Borders and dividers, seen 2 times. Token `outline`.
- **Light Indigo (#7270FF):** Primary buttons and calls to action, seen 25 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Blue (#3585FF):** Accent, seen 8 times. Token `secondary`.
- **Vivid Blue (#1560FB):** Accent, seen 6 times. Token `tertiary`.

## Typography

**Plus Jakarta Sans** carries the whole interface. Fallback stack: `Plus Jakarta Sans, Inter, ui-sans-serif, system-ui`. Other loaded fonts: Google Sans Code.

- **headline-display:** Plus Jakarta Sans 60px at weight 600, line height 1, tracking -0.025em (48px on mobile). Page title (h1).
- **headline-lg:** Plus Jakarta Sans 48px at weight 600, line height 1. Section headings (h2).
- **headline-md:** Plus Jakarta Sans 36px at weight 600, line height 1.11. Sub-section headings.
- **body-md:** Plus Jakarta Sans 16px at weight 400, line height 1.5. Body text.
- **body-lg:** Plus Jakarta Sans 18px at weight 500, line height 1.56, tracking -0.025em. Lead paragraphs.
- **body-sm:** Plus Jakarta Sans 14px at weight 400, line height 1.71. Secondary and small text.
- **label-md:** Plus Jakarta Sans 18px at weight 400, line height 1.56. Buttons, navigation and labels.
- **label-sm:** Plus Jakarta Sans 16px at weight 500, line height 1.5. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 54% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 8px, md 16px, lg 32px, xl 48px.
- **Sections:** 96px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Page margin:** 96px on each side of full-width sections.
- **Breakpoints:** 640px, 768px, 1024px, 1280px, 1536px, 1920px, 2400px, 2800px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#F6F6F6 → #FFF6EF → #FFFFFF → #D9DBDA) and #E5E7EB borders.

## Shapes

Most elements use 12px corners. Measured radii, most used first:

- **md (12px):** 16 elements.
- **sm (6px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #7270FF fill, #FFFFFF text, 16px/400, 12px radius, padding 0px.
- **button-primary-hover:** background #8887FD, text #FFFFFF on hover.

## Do's and Don'ts

- Do use #F3F4F6 for the page and lift surfaces in small steps: #F6F6F6, #FFF6EF, #FFFFFF, #D9DBDA.
- Do keep text in 4 levels: #111827, #2F2B4A, #6B7280, #9CA3AF.
- Do reserve #7270FF for primary actions and key highlights.
- Do set headlines in Plus Jakarta Sans with tight tracking (-0.025em).
- Do reuse the measured spacing steps (8px, 16px, 32px).
- Do use 12px corners on most elements; larger surfaces also use 6px.
- Don't use #6B7280 for body text; it reaches 4.39:1 on #F3F4F6. Keep it for large text or metadata.
- Don't use #9CA3AF for body text; it reaches 2.31:1 on #F3F4F6. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Plus Jakarta Sans.
- Don't use #7270FF for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.5s.

- **Easing:** `cubic-bezier(0, 0, 0.2, 1)`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/lottielab.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
