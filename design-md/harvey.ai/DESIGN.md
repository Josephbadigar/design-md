---
version: alpha
name: Harvey
description: "Light monochrome interface measured from harvey.ai: HarveySerifFont type with HarveySansFont, tonal surfaces and 4px corners."
colors:
  background: "#FAFAF9"
  surface: "#FAFAF9"
  on-surface: "#0F0E0D"
  on-background: "#0F0E0D"
  on-surface-variant: "#33312C"
  on-surface-muted: "#706D66"
  on-surface-subtle: "#8F8B85"
  surface-container-low: "#F2F1F0"
  overlay: "#FAFAF926"
  overlay-strong: "#FAFAF933"
  outline: "#FAFAF94D"
  primary: "#0F0E0D"
  on-primary: "#FAFAF9"
typography:
  headline-display:
    fontFamily: HarveySerifFont
    fontSize: 72px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.013em
  headline-lg:
    fontFamily: HarveySerifFont
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.01em
  body-md:
    fontFamily: HarveySansFont
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.3
  body-lg:
    fontFamily: HarveySansFont
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.3
  label-lg:
    fontFamily: HarveySansFont
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: HarveySansFont
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.01em
  label-sm:
    fontFamily: HarveySansFont
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1
  headline-display-mobile:
    fontFamily: HarveySerifFont
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.012em
rounded:
  sm: 4px
  md: 8px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 64px
  gutter: 16px
  section: 128px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 0px 12px
    height: 32px
  button-outline:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 7px 7px 7px 12px
    height: 32px
  button-outline-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.on-primary}"
---

# Harvey Design System

## Overview

Harvey describes itself as: “Legal AI tailored for leading law firms and corporate legal teams worldwide. Harvey streamlines contract analysis, due diligence, compliance, and litigation.” The interface is light, built on **Snow (#FAFAF9)** with **Charcoal (#0F0E0D)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **HarveySerifFont** and **HarveySansFont**. Headlines run large with tight negative tracking; body text is 14px. The surface language is flat. Corners are mostly 4px.

Measured from [harvey.ai](https://www.harvey.ai/) on November 29, 2026 at 1440×900 and 390×844 from 349 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **Snow (#FAFAF9):** Page background, seen 6 times. Token `background`, CSS `--background-primary-inverse`.
- **Charcoal (#0F0E0D):** Primary text and headings, seen 31 times. Token `on-surface`, CSS `--form-title-color`.
- **Warm Graphite (#33312C):** Secondary text, seen 4 times. Token `on-surface-variant`, CSS `--background-secondary-hover`.
- **Warm Slate (#706D66):** Muted text and metadata, seen 5 times. Token `on-surface-muted`.
- **Warm Gray (#8F8B85):** Subtle text and placeholders, seen 14 times. Token `on-surface-subtle`, CSS `--color-gray-500`.
- **Mist (#F2F1F0):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Snow 15% (#FAFAF926):** Translucent fill for cards and controls, seen 7 times. Token `overlay`.
- **Snow 20% (#FAFAF933):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Snow 30% (#FAFAF94D):** Borders and dividers, seen 8 times. Token `outline`.
- **Charcoal (#0F0E0D):** Primary buttons and calls to action, seen 46 times. Token `primary`, CSS `--form-title-color`.
- **Snow (#FAFAF9):** Text and icons on primary. Token `on-primary`.

## Typography

**HarveySerifFont** and **HarveySansFont** share the interface. Fallback stack: `HarveySerifFont, HarveySerifFont Fallback, -apple-system, BlinkMacSystemFont`.

- **headline-display:** HarveySerifFont 72px at weight 400, line height 1.05, tracking -0.013em (48px on mobile). Page title (h1).
- **headline-lg:** HarveySerifFont 48px at weight 400, line height 1.05, tracking -0.01em. Section headings (h2).
- **body-md:** HarveySansFont 14px at weight 400, line height 1.3. Body text.
- **body-lg:** HarveySansFont 20px at weight 400, line height 1.3. Lead paragraphs.
- **label-lg:** HarveySansFont 16px at weight 400, line height 1.5. Large buttons and tabs.
- **label-md:** HarveySansFont 14px at weight 500, line height 1.3, tracking -0.01em. Buttons, navigation and labels.
- **label-sm:** HarveySansFont 12px at weight 500, line height 1, uppercase. Small labels and badges.

## Layout

Spacing follows a 4px grid: 96% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 20px, xl 64px.
- **Sections:** 128px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Breakpoints:** 431px, 640px, 768px, 1025px, 1100px, 1106px, 1445px, 1730px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#F2F1F0) and #FAFAF94D borders.

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **sm (4px):** 40 elements.
- **md (8px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Request a Demo”):** #0F0E0D fill, #FAFAF9 text, 14px/500, 4px radius, padding 0px 12px.
- **button-outline (“Login”):** transparent fill, #0F0E0D text, 14px/500, 4px radius, padding 7px 7px 7px 12px, border 1px solid #0F0E0D.
- **button-outline-hover:** background #0F0E0D, text #FAFAF9 on hover.
- **button-ghost (“Products”):** transparent fill, #0F0E0D text, 14px/500, padding 0px.
- **link:** transparent fill, #FAFAF9 text, padding 0px.

## Do's and Don'ts

- Do use #FAFAF9 for the page and lift surfaces in small steps: #F2F1F0.
- Do keep text in 4 levels: #0F0E0D, #33312C, #706D66, #8F8B85.
- Do let contrast carry emphasis; primary actions use #0F0E0D on #FAFAF9.
- Do set headlines in HarveySerifFont with tight tracking (-0.013em).
- Do keep spacing on the 4px grid.
- Do use 4px corners on most elements; larger surfaces also use 8px.
- Don't use #8F8B85 for body text; it reaches 3.24:1 on #FAFAF9. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond HarveySerifFont and HarveySansFont.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.3s, 0.4s, 0.15s.

- **Easing:** `cubic-bezier(0.7, 0, 0.3, 1)`, `cubic-bezier(0.4, 0, 0.2, 1)`, `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/harvey.ai/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
