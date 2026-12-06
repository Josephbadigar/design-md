---
version: alpha
name: Higgsfield
description: "Dark interface measured from higgsfield.ai: Inter Display type with Space Grotesk, vivid lime accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#828282"
  surface-container-low: "#0F1113"
  surface-container: "#1C1E21"
  overlay: "#FFFFFF0D"
  overlay-strong: "#FFFFFF1A"
  outline: "#FFFFFF1A"
  outline-variant: "#FFFFFF0D"
  primary: "#D1FE17"
  on-primary: "#1A1A1A"
  secondary: "#B4CDFF"
typography:
  headline-display:
    fontFamily: Inter Display
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.17
    letterSpacing: -0.017em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.3
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: Inter Display
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.38
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0.007em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.33
rounded:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 12px
  xl: 16px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 64px
  gutter: 16px
  section: 64px
  margin: 64px
  container: 1972px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 8px 20px
    height: 40px
  button-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 0px 14px
    height: 32px
  button-tertiary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 40px
  button-ghost:
    textColor: "#FFFFFF80"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 0px 8px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.xl}"
    padding: 0px
  link:
    textColor: "#FFFFFF80"
---

# Higgsfield Design System

## Overview

Higgsfield describes itself as: “Create images, videos, and voice content with Higgsfield AI from text prompts or references. Edit and upscale media, automate creative workflows with its AI agent, and generate content on web and mobile.” The interface is dark, built on **Near Black (#000000)** with **White (#FFFFFF)** text, and **Vivid Lime (#D1FE17)** as the main accent.

Type is set in **Inter Display** and **Space Grotesk**. Headlines run large with tight negative tracking; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Controls are pill-shaped.

Measured from [higgsfield.ai](https://higgsfield.ai/) on December 6, 2026 at 1440×900 and 390×844 from 497 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles, plus gradient stops #D1FE17, #FFFF14, #B4CDFF9C, #FF005B.

- **Near Black (#000000):** Page background, seen 8 times. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 122 times. Token `on-surface`, CSS `--hf-color-transparent-light-100`.
- **Gray (#828282):** Secondary text, seen 3 times. Token `on-surface-variant`.
- **Charcoal (#0F1113):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Charcoal (#1C1E21):** Cards and panels, seen 2 times. Token `surface-container`.
- **White 5% (#FFFFFF0D):** Translucent fill for cards and controls, seen 11 times. Token `overlay`.
- **White 10% (#FFFFFF1A):** Stronger translucent fill, seen 9 times. Token `overlay-strong`.
- **White 10% (#FFFFFF1A):** Borders and dividers, seen 5 times. Token `outline`.
- **White 5% (#FFFFFF0D):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Vivid Lime (#D1FE17):** Primary buttons and calls to action, seen 16 times. Token `primary`.
- **Charcoal (#1A1A1A):** Text and icons on primary. Token `on-primary`.
- **Light Blue (#B4CDFF):** Accent in text, fills and borders, seen 12 times. Token `secondary`.

## Typography

**Inter Display**, **Space Grotesk** and **Inter** share the interface. Fallback stack: `Inter Display, system-ui, sans-serif`. Other loaded fonts: Seedance Cashback Grotesk, Orbitron.

- **headline-display:** Inter Display 24px at weight 600, line height 1.17, tracking -0.017em. Page title (h1).
- **headline-lg:** Space Grotesk 20px at weight 700, line height 1.3, uppercase. Section headings (h2).
- **body-md:** Inter 16px at weight 400, line height 1.5. Body text.
- **label-lg:** Inter Display 16px at weight 600, line height 1.38. Large buttons and tabs.
- **label-md:** Inter 14px at weight 500, line height 1.43, tracking 0.007em. Buttons, navigation and labels.
- **label-sm:** Inter 12px at weight 500, line height 1.33. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (80% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 20px, xl 64px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1972px.
- **Page margin:** 64px on each side of full-width sections.
- **Breakpoints:** 480px, 600px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#0F1113 → #1C1E21):

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, color(srgb 0.509804 0.509804 0.509804 / 0.7) 0px -0.3px 6px 0px inset`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(255, 255, 255, 0.08) 0px 0px 0px 0.5px inset`
- `rgba(255, 255, 255, 0.1) 0px 0px 0px 1px inset`

A few raised panels add a soft drop shadow: `rgba(0, 0, 0, 0.1) 0px 2px 4px 0px`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 116 elements.
- **xs (4px):** 106 elements.
- **sm (8px):** 96 elements.
- **lg (12px):** 88 elements.
- **md (10px):** 84 elements.
- **xl (16px):** 40 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Start video test”):** #D1FE17 fill, #1A1A1A text, 14px/600, 10px radius, padding 8px 20px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px`.
- **button-secondary (“Get started”):** #D1FE17 fill, #1A1A1A text, 14px/600, 10px radius, padding 0px 14px.
- **button-tertiary (“Recreate”):** #FFFFFF fill, #1A1A1A text, 14px/500, 10px radius, padding 8px 16px, shadow `rgba(0, 0, 0, 0.1) 0px 2px 4px 0px`.
- **button-ghost (“More”):** transparent fill, #FFFFFF80 text, 14px/500, 8px radius, padding 0px 8px.
- **card:** #000000 fill, #FFFFFF text, 14px/400, 16px radius, padding 0px, border 1px solid #FFFFFF1A.
- **link:** transparent fill, #FFFFFF80 text, padding 0px.

## Do's and Don'ts

- Do use #000000 for the page and lift surfaces in small steps: #0F1113, #1C1E21.
- Do keep text in 2 levels: #FFFFFF, #828282.
- Do reserve #D1FE17 for primary actions and key highlights.
- Do set headlines in Inter Display with tight tracking (-0.017em).
- Do reuse the measured spacing steps (8px, 16px, 20px).
- Do make buttons and chips fully rounded (9999px); most other elements use 4px corners.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond Inter Display, Space Grotesk and Inter.
- Don't use #D1FE17 for large backgrounds or body text.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.15s, 0.3s, 0.4s, 0.22s. Longer ambient animations run 1s, 1.6s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `ease-in-out`, `cubic-bezier(0.2, 0.8, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/higgsfield.ai/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
