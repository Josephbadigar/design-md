---
version: alpha
name: Suno
description: "Dark interface measured from suno.com: Neue Montreal type with Editorial New, vivid green accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#101012"
  surface: "#101012"
  on-surface: "#F7F4EF"
  on-background: "#F7F4EF"
  on-surface-strong: "#FFFFFF"
  on-surface-variant: "#FCFBF9"
  on-surface-muted: "#C2C2C1"
  surface-container-low: "#000000"
  surface-container: "#1C1C1F"
  overlay: "#00000066"
  overlay-strong: "#FFFFFF0D"
  outline: "#FFFFFF1A"
  outline-variant: "#FFFFFF26"
  primary: "#02D95C"
  on-primary: "#000000"
  secondary: "#46290C"
  tertiary: "#1F8BFF"
typography:
  headline-display:
    fontFamily: Neue Montreal
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.013em
  headline-lg:
    fontFamily: Editorial New
    fontSize: 66px
    fontWeight: 300
    lineHeight: 1.07
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Neue Montreal Book
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.33
  body-md:
    fontFamily: Neue Montreal Book
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  body-lg:
    fontFamily: Neue Montreal
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.56
  body-sm:
    fontFamily: Neue Montreal
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: Neue Montreal Book
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Neue Montreal
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.6
  label-sm:
    fontFamily: Neue Montreal
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.71
  headline-display-mobile:
    fontFamily: Neue Montreal
    fontSize: 48px
    fontWeight: 500
    lineHeight: 0.92
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Editorial New
    fontSize: 40px
    fontWeight: 300
    lineHeight: 1.07
    letterSpacing: -0.02em
rounded:
  sm: 4px
  md: 12px
  lg: 20px
  xl: 24px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 14px
  lg: 20px
  xl: 48px
  gutter: 8px
  section: 120px
  margin: 20px
  container: 1240px
components:
  button-primary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 8px 16px
    height: 40px
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 8px 16px
    height: 40px
  button-secondary:
    backgroundColor: "{colors.on-surface}"
    textColor: "#FFFFFFCC"
    typography: "{typography.label-md}"
    padding: 0px 12px
    height: 36px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    padding: 6px 12px
  input-field:
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.md}"
    padding: 0px 4px
  card:
    backgroundColor: "#FFFFFF0A"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.xl}"
    padding: 20px
  link:
    textColor: "{colors.on-surface-muted}"
---

# Suno Design System

## Overview

Suno describes itself as: “Create stunning original music for free in seconds using our AI generator. Make your own masterpieces, share with friends, and discover music from artists worldwide.” The interface is dark, built on **Charcoal (#101012)** with **Warm Mist (#F7F4EF)** text, and **Vivid Green (#02D95C)** as the main accent.

Type is set in **Neue Montreal** and **Editorial New**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from hairline borders and inset highlights rather than drop shadows. Controls are pill-shaped.

Measured from [suno.com](https://suno.com/) on December 24, 2026 at 1440×900 and 390×844 from 440 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 15 roles, plus gradient stops #9AD8E3, #B7A4FF, #91DDC9, #90A6A8.

- **Charcoal (#101012):** Page background, seen 1 time. Token `background`.
- **Warm Mist (#F7F4EF):** Primary text and headings, seen 35 times. Token `on-surface`.
- **White (#FFFFFF):** Headings and emphasis, seen 20 times. Token `on-surface-strong`, CSS `--color-white`.
- **Snow (#FCFBF9):** Secondary text, seen 6 times. Token `on-surface-variant`, CSS `--color-foreground-button-secondary`.
- **Silver (#C2C2C1):** Muted text and metadata, seen 25 times. Token `on-surface-muted`.
- **Near Black (#000000):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`, CSS `--tw-mask-bottom-from-color`.
- **Charcoal (#1C1C1F):** Cards and panels, seen 4 times. Token `surface-container`.
- **Near Black 40% (#00000066):** Translucent fill for cards and controls, seen 17 times. Token `overlay`.
- **White 5% (#FFFFFF0D):** Stronger translucent fill, seen 3 times. Token `overlay-strong`.
- **White 10% (#FFFFFF1A):** Borders and dividers, seen 6 times. Token `outline`, CSS `--color-opacity-white-10`.
- **White 15% (#FFFFFF26):** Secondary dividers, seen 5 times. Token `outline-variant`, CSS `--color-opacity-white-15`.
- **Vivid Green (#02D95C):** Brand accent (CSS variable), seen 5 times. Token `primary`, CSS `--color-accent-green`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Deep Orange (#46290C):** Accent in logos and imagery. Token `secondary`.
- **Vivid Blue (#1F8BFF):** Accent (CSS variable). Token `tertiary`.

## Typography

**Neue Montreal**, **Editorial New** and **Neue Montreal Book** share the interface. Fallback stack: `Neue Montreal, ui-sans-serif, system-ui, sans-serif`.

- **headline-display:** Neue Montreal 72px at weight 500, line height 1, tracking -0.013em (48px on mobile). Page title (h1).
- **headline-lg:** Editorial New 66px at weight 300, line height 1.07, tracking -0.02em (40px on mobile). Section headings (h2).
- **headline-md:** Neue Montreal Book 24px at weight 600, line height 1.33. Sub-section headings.
- **body-md:** Neue Montreal Book 14px at weight 400, line height 1.43. Body text.
- **body-lg:** Neue Montreal 18px at weight 500, line height 1.56. Lead paragraphs.
- **body-sm:** Neue Montreal 12px at weight 400, line height 1.5. Secondary and small text.
- **label-lg:** Neue Montreal Book 16px at weight 400, line height 1.5. Large buttons and tabs.
- **label-md:** Neue Montreal 15px at weight 500, line height 1.6. Buttons, navigation and labels.
- **label-sm:** Neue Montreal 14px at weight 500, line height 1.71. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (74% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 14px, lg 20px, xl 48px.
- **Sections:** 120px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1240px.
- **Page margin:** 20px on each side of full-width sections.
- **Breakpoints:** 1024px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#000000 → #1C1C1F):

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklab(0.999994 0.0000455678 0.0000200868 / 0.3) 0px 0px 0px 1px, rgba(0, 0, 0, 0) 0px 0px 0px 0px`

A few raised panels add a soft drop shadow: `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklab(0.861609 -0.0423503 -0.0181476 / 0.25) 0px 0px 56px -8px`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **lg (20px):** 64 elements.
- **full (9999px):** 60 elements.
- **sm (4px):** 24 elements.
- **xl (24px):** 16 elements.
- **md (12px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Join Suno for free”):** #F7F4EF fill, #101012 text, 15px/500, 9999.01px radius, padding 8px 16px.
- **button-outline (“Create”):** #000000 fill, #FFFFFF text, 15px/500, 9999.01px radius, padding 8px 16px.
- **button-secondary (“Advanced”):** #F7F4EF fill, #FFFFFFCC text, 15px/500, 3.35544e+07px radius, padding 0px 12px.
- **button-ghost (“Products”):** transparent fill, #F7F4EF text, 15px/500, 3.35544e+07px radius, padding 6px 12px.
- **input-field (“Chat to make music”):** transparent fill, #FFFFFF text, 18px/400, 12px radius, padding 0px 4px.
- **card:** #FFFFFF0A fill, #F7F4EF text, 16px/400, 24px radius, padding 20px, border 1px solid #FFFFFF1A, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px`.
- **link:** transparent fill, #C2C2C1 text, padding 0px.

## Do's and Don'ts

- Do use #101012 for the page and lift surfaces in small steps: #000000, #1C1C1F.
- Do keep text in 4 levels: #F7F4EF, #FFFFFF, #FCFBF9, #C2C2C1.
- Do use #02D95C as the brand accent: header, logo and key highlights.
- Do set headlines in Neue Montreal with tight tracking (-0.013em).
- Do reuse the measured spacing steps (8px, 14px, 20px).
- Do make buttons and chips fully rounded (9999px); most other elements use 20px corners.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond Neue Montreal, Editorial New and Neue Montreal Book.
- Don't use #02D95C for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.15s, 0.075s, 0.3s, 0.5s. Longer ambient animations run 3s, 0.7s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0.16, 1, 0.3, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/suno.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
