---
version: alpha
name: Ideogram
description: "Dark interface measured from ideogram.ai: Exposure type with Geist Variable, light violet accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#18426A"
  surface: "#18426A"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#87878E"
  surface-container-low: "#272038"
  surface-container: "#15101F"
  overlay: "#0F0F0F59"
  overlay-strong: "#27203833"
  outline: "#272038"
  outline-variant: "#FFFFFF33"
  primary: "#BD9FFF"
  on-primary: "#272038"
  secondary: "#C8BDF5"
typography:
  headline-display:
    fontFamily: Exposure
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.07em
  headline-lg:
    fontFamily: Geist Variable
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.13
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Geist Variable
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.17
  headline-sm:
    fontFamily: Geist Variable
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.2
  body-md:
    fontFamily: Geist Variable
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Geist Variable
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.44
  body-sm:
    fontFamily: Geist Variable
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  label-lg:
    fontFamily: Geist Variable
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.25
  label-md:
    fontFamily: Geist Variable
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.3
  label-sm:
    fontFamily: Geist Variable
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1
  headline-display-mobile:
    fontFamily: Exposure
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.04
    letterSpacing: -0.06em
rounded:
  sm: 8px
  md: 20px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  gutter: 12px
  section: 80px
  margin: 80px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: 0px 10px
    height: 34px
  button-secondary:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: 0px 16px
    height: 40px
  button-outline:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: 0px 10px
    height: 34px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  card:
    backgroundColor: "{colors.overlay}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 0px
  link:
    textColor: "{colors.surface-container}"
---

# Ideogram Design System

## Overview

Ideogram describes itself as: “Ideogram is a generative media platform for AI image generation and editing. Use its AI image generator, editing apps and video models in the app or through one API.” The interface is dark, built on **Dark Blue (#18426A)** with **White (#FFFFFF)** text, and **Light Violet (#BD9FFF)** as the main accent.

Type is set in **Exposure** and **Geist Variable**. Headlines run large with tight negative tracking; body text is 16px. The surface language is flat. Controls are pill-shaped.

Measured from [ideogram.ai](https://ideogram.ai/) on November 29, 2026 at 1440×900 and 390×844 from 294 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles, plus gradient stops #F6D8FF, #BD9EFF.

- **Dark Blue (#18426A):** Page background, seen 1 time. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 20 times. Token `on-surface`, CSS `--brand-shell-cream`.
- **Cool Gray (#87878E):** Secondary text, seen 10 times. Token `on-surface-variant`.
- **Deep Violet (#272038):** Raised areas one step from the page, seen 7 times. Token `surface-container-low`, CSS `--color-ink`.
- **Cool Charcoal (#15101F):** Cards and panels, seen 1 time. Token `surface-container`.
- **Charcoal 35% (#0F0F0F59):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Deep Violet 20% (#27203833):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Deep Violet (#272038):** Borders and dividers, seen 4 times. Token `outline`, CSS `--color-ink`.
- **White 20% (#FFFFFF33):** Secondary dividers, seen 3 times. Token `outline-variant`.
- **Light Violet (#BD9FFF):** Primary buttons and calls to action, seen 5 times. Token `primary`, CSS `--brand-shell-blue`.
- **Deep Violet (#272038):** Text and icons on primary. Token `on-primary`.
- **Light Indigo (#C8BDF5):** Accent (CSS variable). Token `secondary`.

## Typography

**Exposure** and **Geist Variable** share the interface. Fallback stack: `Exposure, Georgia, serif`.

- **headline-display:** Exposure 64px at weight 400, line height 1, tracking -0.07em (48px on mobile). Page title (h1).
- **headline-lg:** Geist Variable 32px at weight 500, line height 1.13, tracking -0.01em. Section headings (h2).
- **headline-md:** Geist Variable 24px at weight 500, line height 1.17. Sub-section headings.
- **headline-sm:** Geist Variable 20px at weight 500, line height 1.2. Card and feature titles.
- **body-md:** Geist Variable 16px at weight 400, line height 1.5. Body text.
- **body-lg:** Geist Variable 18px at weight 400, line height 1.44. Lead paragraphs.
- **body-sm:** Geist Variable 14px at weight 400, line height 1.43. Secondary and small text.
- **label-lg:** Geist Variable 16px at weight 500, line height 1.25. Large buttons and tabs.
- **label-md:** Geist Variable 14px at weight 500, line height 1.3. Buttons, navigation and labels.
- **label-sm:** Geist Variable 13px at weight 500, line height 1. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (79% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 24px, xl 48px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Page margin:** 80px on each side of full-width sections.
- **Breakpoints:** 360px, 600px, 640px, 700px, 701px, 721px, 800px, 810px, 920px, 1120px, 1121px, 1279px, 1280px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#272038 → #15101F) and #272038 borders.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 84 elements.
- **md (20px):** 40 elements.
- **sm (8px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up Sign up”):** #BD9FFF fill, #272038 text, 13px/500, 999px radius, padding 0px 10px.
- **button-secondary (“Start creating Start creating”):** #272038 fill, #FFFFFF text, 13px/500, 999px radius, padding 0px 16px.
- **button-outline (“Contact sales Contact sales”):** transparent fill, #FFFFFF text, 13px/500, 999px radius, padding 0px 10px, border 1px solid #FFFFFF33.
- **button-ghost (“Use cases”):** transparent fill, #FFFFFF text, 14px/500, padding 0px.
- **card:** #0F0F0F59 fill, #FFFFFF text, 16px/400, 8px radius, padding 0px.
- **link:** transparent fill, #15101F text, padding 0px.

## Do's and Don'ts

- Do use #18426A for the page and lift surfaces in small steps: #272038, #15101F.
- Do keep text in 2 levels: #FFFFFF, #87878E.
- Do reserve #BD9FFF for primary actions and key highlights.
- Do set headlines in Exposure with tight tracking (-0.07em).
- Do reuse the measured spacing steps (8px, 16px, 24px).
- Do make buttons and chips fully rounded (9999px); most other elements use 20px corners.
- Don't use #87878E for body text; it reaches 2.91:1 on #18426A. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Exposure and Geist Variable.
- Don't use #BD9FFF for large backgrounds or body text.
- Don't make interface transitions slower than 0.32s.

## Motion

Interface transitions are quick: 0.18s, 0.32s, 0.24s, 0.15s.

- **Easing:** `ease`, `cubic-bezier(0.22, 1, 0.36, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/ideogram.ai/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
