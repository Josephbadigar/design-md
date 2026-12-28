---
version: alpha
name: Glide
description: "Light monochrome interface measured from glideapps.com: bootonFont type, tonal surfaces and 5.71px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#0E0E0E"
  on-surface-muted: "#181717"
  on-surface-subtle: "#525252"
  surface-container-low: "#F5F5F4"
  overlay: "#F6F6F699"
  outline: "#FFFFFF1A"
  outline-variant: "#0E0E0E1A"
  primary: "#0E0E0E"
  on-primary: "#FFFFFF"
  secondary: "#1D6F42"
typography:
  headline-display:
    fontFamily: bootonFont
    fontSize: 60px
    fontWeight: 575
    lineHeight: 1.07
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: bootonFont
    fontSize: 48px
    fontWeight: 575
    lineHeight: 1
    letterSpacing: -0.02em
  body-md:
    fontFamily: bootonFont
    fontSize: 14px
    fontWeight: 450
    lineHeight: 1.3
    letterSpacing: -0.01em
  body-sm:
    fontFamily: bootonFont
    fontSize: 12px
    fontWeight: 450
    lineHeight: 1.33
  label-lg:
    fontFamily: bootonFont
    fontSize: 16px
    fontWeight: 450
    lineHeight: 1.5
  label-md:
    fontFamily: bootonFont
    fontSize: 14px
    fontWeight: 525
    lineHeight: 1.14
  label-sm:
    fontFamily: bootonFont
    fontSize: 12px
    fontWeight: 575
    lineHeight: 1.3
    letterSpacing: -0.01em
  headline-display-mobile:
    fontFamily: bootonFont
    fontSize: 48px
    fontWeight: 575
    lineHeight: 1
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: bootonFont
    fontSize: 30px
    fontWeight: 575
    lineHeight: 1.07
    letterSpacing: -0.02em
rounded:
  sm: 5.71px
  md: 8px
  lg: 16px
spacing:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 20px
  xl: 48px
  gutter: 8px
  section: 80px
  margin: 48px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    padding: 8px 20px
    height: 40px
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface-subtle}"
    typography: "{typography.label-md}"
    padding: 10px 20px
    height: 36px
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-md}"
    padding: 8px 20px
    height: 40px
  link:
    textColor: "#303030"
---

# Glide Design System

## Overview

Glide describes itself as: “Build custom business apps & agents with AI from a spreadsheet or a prompt. Ready in minutes, not months. Start free.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **bootonFont**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from soft drop shadows. Corners are mostly 5.71px.

Measured from [glideapps.com](https://www.glideapps.com/) on December 27, 2026 at 1440×900 and 390×844 from 383 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles.

- **White (#FFFFFF):** Page background, seen 92 times. Token `background`, CSS `--background-primary`.
- **Near Black (#000000):** Primary text and headings, seen 41 times. Token `on-surface`, CSS `--tw-mask-bottom-from-color`.
- **Charcoal (#0E0E0E):** Secondary text, seen 16 times. Token `on-surface-variant`, CSS `--sentiment-text-on-positive`.
- **Charcoal (#181717):** Muted text and metadata, seen 5 times. Token `on-surface-muted`.
- **Slate (#525252):** Subtle text and placeholders, seen 15 times. Token `on-surface-subtle`, CSS `--color-neutral-600`.
- **Snow (#F5F5F4):** Raised areas one step from the page, seen 6 times. Token `surface-container-low`.
- **Snow 60% (#F6F6F699):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **White 10% (#FFFFFF1A):** Borders and dividers, seen 5 times. Token `outline`.
- **Charcoal 10% (#0E0E0E1A):** Secondary dividers, seen 4 times. Token `outline-variant`, CSS `--border-standard`.
- **Charcoal (#0E0E0E):** Primary buttons and calls to action, seen 29 times. Token `primary`, CSS `--sentiment-text-on-positive`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Dark Green (#1D6F42):** Accent, seen 1 time. Token `secondary`.

## Typography

**bootonFont** carries the whole interface. Fallback stack: `bootonFont, bootonFont Fallback`. Other loaded fonts: affairsFont, Inter.

- **headline-display:** bootonFont 60px at weight 575, line height 1.07, tracking -0.02em (48px on mobile). Page title (h1).
- **headline-lg:** bootonFont 48px at weight 575, line height 1, tracking -0.02em (30px on mobile). Section headings (h2).
- **body-md:** bootonFont 14px at weight 450, line height 1.3, tracking -0.01em. Body text.
- **body-sm:** bootonFont 12px at weight 450, line height 1.33. Secondary and small text.
- **label-lg:** bootonFont 16px at weight 450, line height 1.5. Large buttons and tabs.
- **label-md:** bootonFont 14px at weight 525, line height 1.14. Buttons, navigation and labels.
- **label-sm:** bootonFont 12px at weight 575, line height 1.3, tracking -0.01em. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (86% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 10px, lg 20px, xl 48px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Page margin:** 48px on each side of full-width sections.
- **Breakpoints:** 375px, 400px, 500px, 511px, 512px, 900px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px, rgba(255, 255, 255, 0.6) 0px 0.5px 0px 0px inset`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.16) 0px 0px 1px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 0px 1px 0px, rgba(0, 0, 0, 0.1) 0px 0px 2px 0px, rgba(0, 0, 0, 0.05) 0px 1.5px 3px 0px`

## Shapes

Most elements use 5.71px corners. Measured radii, most used first:

- **sm (5.71px):** 4 elements.
- **md (8px):** 4 elements.
- **lg (16px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Start for free”):** #0E0E0E fill, #FFFFFF text, 14px/575, 3.35544e+07px radius, padding 8px 20px.
- **button-outline (“SheetSense”):** #F5F5F4 fill, #525252 text, 14px/525, 3.35544e+07px radius, padding 10px 20px.
- **button-ghost (“Contact sales”):** #FFFFFF fill, #0E0E0E text, 14px/575, 3.35544e+07px radius, padding 8px 20px, border 1px solid #0E0E0E1A.
- **link:** transparent fill, #303030 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F5F5F4.
- Do keep text in 4 levels: #000000, #0E0E0E, #181717, #525252.
- Do let contrast carry emphasis; primary actions use #0E0E0E on #FFFFFF.
- Do set headlines in bootonFont with tight tracking (-0.02em).
- Do reuse the measured spacing steps (8px, 10px, 20px).
- Do use 5.71px corners on most elements; larger surfaces also use 8px and 16px.
- Don't introduce new font families beyond bootonFont.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.45s.

## Motion

Interface transitions are quick: 0.15s, 0.2s, 0.3s, 0.45s. Longer ambient animations run 1s.

- **Easing:** `cubic-bezier(0, 0, 0.2, 1)`, `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0.23, 1, 0.32, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/glideapps.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
