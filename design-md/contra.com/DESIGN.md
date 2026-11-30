---
version: alpha
name: Contra
description: "Light monochrome interface measured from contra.com: GT Standard M type, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#14171F"
  on-background: "#14171F"
  on-surface-variant: "#373F51"
  on-surface-muted: "#677084"
  on-surface-subtle: "#81899A"
  surface-container-low: "#F5F6F9"
  outline: "#E5E7EB"
  outline-variant: "#F2F4F7"
  primary: "#222834"
  on-primary: "#FFFFFF"
  secondary: "#F04438"
typography:
  headline-display:
    fontFamily: GT Standard M
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.15
  body-md:
    fontFamily: GT Standard M
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: -0.01em
  body-lg:
    fontFamily: GT Standard M
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: -0.01em
  body-sm:
    fontFamily: GT Standard M
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: -0.01em
  label-lg:
    fontFamily: GT Standard M
    fontSize: 16px
    fontWeight: 400
  label-md:
    fontFamily: GT Standard M
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
  label-sm:
    fontFamily: GT Standard M
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.33
    letterSpacing: 0.1em
rounded:
  xs: 4px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 100px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 24px
  xl: 36px
  gutter: 8px
  margin: 36px
  container: 1368px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.md}"
    padding: 0px 24px
    height: 48px
  button-primary-hover:
    backgroundColor: "{colors.on-surface-variant}"
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    rounded: 8px
    padding: 0px 16px
    height: 42px
  button-ghost:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.lg}"
    padding: 8px 16px
    height: 40px
  input-field:
    textColor: "{colors.primary}"
    typography: "{typography.label-lg}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.on-surface}"
---

# Contra Design System

## Overview

Contra describes itself as: “Connect with next-gen talent and tools to get work underway. Hire more independents. Start more projects. Get more creative.” The interface is light, built on **White (#FFFFFF)** with **Cool Charcoal (#14171F)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **GT Standard M**. Headlines run large; body text is 14px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [contra.com](https://contra.com/?view=projects) on November 29, 2026 at 1440×900 and 390×844 from 330 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 11 roles.

- **White (#FFFFFF):** Page background, seen 20 times. Token `background`, CSS `--goqDwx`.
- **Cool Charcoal (#14171F):** Primary text and headings, seen 16 times. Token `on-surface`.
- **Dark Blue (#373F51):** Secondary text, seen 9 times. Token `on-surface-variant`.
- **Blue (#677084):** Muted text and metadata, seen 14 times. Token `on-surface-muted`.
- **Blue (#81899A):** Subtle text and placeholders, seen 9 times. Token `on-surface-subtle`.
- **Snow (#F5F6F9):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **Cool Mist (#E5E7EB):** Borders and dividers, seen 11 times. Token `outline`.
- **Snow (#F2F4F7):** Secondary dividers, seen 4 times. Token `outline-variant`.
- **Deep Blue (#222834):** Primary buttons and calls to action, seen 26 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Red (#F04438):** Accent, seen 4 times. Token `secondary`.

## Typography

**GT Standard M** carries the whole interface. Fallback stack: `GT Standard M, Arial, sans-serif`. Other loaded fonts: GT Standard L.

- **headline-display:** GT Standard M 24px at weight 400, line height 1.15. Page title (h1).
- **body-md:** GT Standard M 14px at weight 400, line height 1.43, tracking -0.01em. Body text.
- **body-lg:** GT Standard M 15px at weight 400, line height 1.6, tracking -0.01em. Lead paragraphs.
- **body-sm:** GT Standard M 12px at weight 400, line height 1.33, tracking -0.01em. Secondary and small text.
- **label-lg:** GT Standard M 16px at weight 400. Large buttons and tabs.
- **label-md:** GT Standard M 14px at weight 500, line height 1.4. Buttons, navigation and labels.
- **label-sm:** GT Standard M 12px at weight 500, line height 1.33, tracking 0.1em, uppercase. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (86% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 12px, lg 24px, xl 36px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1368px.
- **Page margin:** 36px on each side of full-width sections.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(34, 40, 52, 0.05) 0px 4px 10px 0px, rgba(34, 40, 52, 0.04) -2px 18px 18px 0px`

Hairline rings and inset highlights also appear: `rgb(19, 24, 25) 0px 1px 3px 0px inset`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 52 elements.
- **md (24px):** 48 elements.
- **lg (32px):** 40 elements.
- **sm (16px):** 36 elements.
- **xs (4px):** 12 elements.
- **xl (100px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #222834 fill, #FFFFFF text, 16px/600, 24px radius, padding 0px 24px, border 1px solid #222834.
- **button-primary-hover:** background #373F51, text #FFFFFF on hover.
- **button-outline (“Projects”):** #FFFFFF fill, #14171F text, 19px/500, 8px radius, padding 0px 16px.
- **button-ghost (“Featured”):** #F5F6F9 fill, #373F51 text, 16px/500, 32px radius, padding 8px 16px.
- **input-field (“How can I help you?”):** transparent fill, #222834 text, 16px/400, padding 0px.
- **link:** transparent fill, #14171F text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F5F6F9.
- Do keep text in 4 levels: #14171F, #373F51, #677084, #81899A.
- Do let contrast carry emphasis; primary actions use #222834 on #FFFFFF.
- Do reuse the measured spacing steps (8px, 12px, 24px).
- Do make buttons and chips fully rounded (9999px); most other elements use 24px corners.
- Don't use #81899A for body text; it reaches 3.51:1 on #FFFFFF. Keep it for large text or metadata.
- Don't introduce new font families beyond GT Standard M.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.32s.

## Motion

Interface transitions are quick: 0.17s, 0.2s, 0.32s, 0.3s.

- **Easing:** `ease-out`, `ease-in-out`, `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/contra.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
