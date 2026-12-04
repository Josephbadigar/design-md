---
version: alpha
name: OpenRouter
description: "Light interface measured from openrouter.ai: gordita type with Plus Jakarta Sans, vivid violet accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#FCFCFE"
  surface: "#FCFCFE"
  on-surface: "#03080A"
  on-background: "#03080A"
  on-surface-variant: "#505456"
  surface-container-low: "#FFFFFF"
  overlay: "#03080A14"
  overlay-strong: "#03080A4D"
  outline: "#03080A14"
  outline-variant: "#03080A0A"
  primary: "#7624F4"
  on-primary: "#FCFCFE"
  success: "#00BF6F"
typography:
  headline-display:
    fontFamily: gordita
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: gordita
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.025em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.2
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: 450
    lineHeight: 1.63
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: 450
    lineHeight: 1.7
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.63
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.63
  headline-display-mobile:
    fontFamily: gordita
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
rounded:
  sm: 4px
  md: 6px
  lg: 8px
  full: 9999px
spacing:
  xs: 2px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 64px
  gutter: 8px
  section: 80px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 0px 12px
    height: 32px
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "#505456B3"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px 12px
    height: 32px
  button-ghost:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 8px
  input-field:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
  card:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 0px
  link:
    textColor: "{colors.on-surface-variant}"
---

# OpenRouter Design System

## Overview

OpenRouter describes itself as: “The unified interface for every model. Find the best models & prices for your prompts” The interface is light, built on **Snow (#FCFCFE)** with **Near Black (#03080A)** text, and **Vivid Violet (#7624F4)** as the main accent.

Type is set in **gordita** and **Plus Jakarta Sans**. Headlines run large with tight negative tracking; body text is 14px. The surface language is flat. Controls are pill-shaped.

Measured from [openrouter.ai](https://openrouter.ai/) on December 3, 2026 at 1440×900 and 390×844 from 419 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **Snow (#FCFCFE):** Page background, seen 8 times. Token `background`.
- **Near Black (#03080A):** Primary text and headings, seen 37 times. Token `on-surface`.
- **Cool Slate (#505456):** Secondary text, seen 84 times. Token `on-surface-variant`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 18 times. Token `surface-container-low`.
- **Near Black 8% (#03080A14):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Near Black 30% (#03080A4D):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Near Black 8% (#03080A14):** Borders and dividers, seen 23 times. Token `outline`.
- **Near Black 4% (#03080A0A):** Secondary dividers, seen 17 times. Token `outline-variant`.
- **Vivid Violet (#7624F4):** Primary buttons and calls to action, seen 22 times. Token `primary`, CSS `--violet-9`.
- **Snow (#FCFCFE):** Text and icons on primary. Token `on-primary`.
- **Dark Teal (#00BF6F):** Success and positive states, seen 1 time. Token `success`.

## Typography

**gordita** and **Plus Jakarta Sans** share the interface. Fallback stack: `gordita, gordita Fallback, Plus Jakarta Sans, jakarta`. Other loaded fonts: geistMono.

- **headline-display:** gordita 72px at weight 700, line height 1.1, tracking -0.04em (36px on mobile). Page title (h1).
- **headline-lg:** gordita 36px at weight 700, line height 1.2, tracking -0.025em. Section headings (h2).
- **headline-md:** Plus Jakarta Sans 20px at weight 600, line height 1.2. Sub-section headings.
- **body-md:** Plus Jakarta Sans 14px at weight 450, line height 1.63. Body text.
- **body-lg:** Plus Jakarta Sans 16px at weight 450, line height 1.7. Lead paragraphs.
- **label-md:** Plus Jakarta Sans 14px at weight 500, line height 1.63. Buttons, navigation and labels.
- **label-sm:** Plus Jakarta Sans 12px at weight 500, line height 1.63. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (75% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 2px, sm 8px, md 16px, lg 32px, xl 64px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 375px, 480px, 668px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF) and #03080A14 borders.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 88 elements.
- **md (6px):** 76 elements.
- **lg (8px):** 52 elements.
- **sm (4px):** 48 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #7624F4 fill, #FCFCFE text, 14px/500, 6px radius, padding 0px 12px.
- **button-outline (“Search ⌘ K”):** #FFFFFF fill, #505456B3 text, 14px/450, 6px radius, padding 0px 12px, border 1px solid #03080A14.
- **button-ghost (“Models”):** transparent fill, #505456 text, 14px/500, 6px radius, padding 8px.
- **input-field (“you@company.com”):** #FFFFFF fill, #03080A text, 14px/450, 6px radius, padding 8px 12px, border 1px solid #03080A14.
- **card:** #FFFFFF fill, #03080A text, 14px/450, 8px radius, padding 0px, border 1px solid #03080A14.
- **link:** transparent fill, #505456 text, padding 0px.

## Do's and Don'ts

- Do use #FCFCFE for the page and lift surfaces in small steps: #FFFFFF.
- Do keep text in 2 levels: #03080A, #505456.
- Do reserve #7624F4 for primary actions and key highlights.
- Do set headlines in gordita with tight tracking (-0.04em).
- Do reuse the measured spacing steps (8px, 16px, 32px).
- Do make buttons and chips fully rounded (9999px); most other elements use 6px corners.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond gordita and Plus Jakarta Sans.
- Don't use #7624F4 for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.15s, 0.08s, 0.25s, 0.5s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0.22, 1, 0.36, 1)`, `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/openrouter.ai/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
