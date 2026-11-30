---
version: alpha
name: Partiful
description: "Dark monochrome interface measured from partiful.com: Partiful Janky Inter Display Regular type with TWK Lausanne Pan 400, tonal surfaces and 8px corners."
colors:
  background: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-background: "#FFFFFF"
  on-surface-variant: "#ECECEC"
  on-surface-muted: "#777772"
  on-surface-subtle: "#5F5F5B"
  surface-container-low: "#111111"
  surface-container: "#1C1C1A"
  primary: "#FDFDFB"
  on-primary: "#000000"
  inverse-surface: "#8E8E93"
typography:
  headline-display:
    fontFamily: Partiful Janky Inter Display Regular
    fontSize: 109px
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: Partiful Janky Inter Display Regular
    fontSize: 100px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.01em
  headline-md:
    fontFamily: TWK Lausanne Pan 400
    fontSize: 69.5px
    fontWeight: 400
    lineHeight: 1
  headline-sm:
    fontFamily: Partiful Janky Inter Display Regular
    fontSize: 50px
    fontWeight: 400
    lineHeight: 1
  title-lg:
    fontFamily: Partiful Janky Inter Display Regular
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1
  body-md:
    fontFamily: TWK Lausanne Pan 300
    fontSize: 19px
    fontWeight: 300
    lineHeight: 1.2
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Partiful Janky Inter Display Regular
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.01em
  body-sm:
    fontFamily: TWK Lausanne Pan 300
    fontSize: 12px
    fontWeight: 300
    lineHeight: 1.2
    letterSpacing: -0.02em
  label-lg:
    fontFamily: TWK Lausanne Pan 600
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.2
  label-md:
    fontFamily: TWK Lausanne Pan 750
    fontSize: 13px
    fontWeight: 750
    lineHeight: 1.2
    letterSpacing: -0.02em
  label-sm:
    fontFamily: sans-serif
    fontSize: 12px
    fontWeight: 400
  headline-sm-mobile:
    fontFamily: Partiful Janky Inter Display Regular
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1
  headline-md-mobile:
    fontFamily: TWK Lausanne Pan 400
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1
rounded:
  sm: 4px
  md: 8px
  full: 9999px
spacing:
  sm: 6px
  md: 16px
  lg: 28px
  gutter: 10px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: 200px
    padding: 0px
    height: 51px
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.primary}"
    typography: "{typography.label-sm}"
    rounded: 200px
    padding: 0px
    height: 51px
  button-ghost:
    textColor: "#30302F"
    typography: "{typography.label-sm}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.surface-container-low}"
---

# Partiful Design System

## Overview

Partiful describes itself as: “Plan events in seconds with fun, free event pages. Invite guests with a link, track RSVPs, send Text Blasts, and sell tickets.” The interface is dark, built on **Near Black (#000000)** with **White (#FFFFFF)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Partiful Janky Inter Display Regular** and **TWK Lausanne Pan 400**. Headlines run large; body text is 19px. The surface language is flat. Corners are mostly 8px.

Measured from [partiful.com](https://partiful.com/) on November 29, 2026 at 1440×900 and 390×844 from 256 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles.

- **Near Black (#000000):** Page background. Token `background`.
- **White (#FFFFFF):** Primary text and headings, seen 15 times. Token `on-surface`.
- **Mist (#ECECEC):** Secondary text, seen 4 times. Token `on-surface-variant`.
- **Slate (#777772):** Muted text and metadata, seen 3 times. Token `on-surface-muted`.
- **Slate (#5F5F5B):** Subtle text and placeholders, seen 12 times. Token `on-surface-subtle`.
- **Charcoal (#111111):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`.
- **Charcoal (#1C1C1A):** Cards and panels, seen 1 time. Token `surface-container`.
- **Snow (#FDFDFB):** Primary buttons and calls to action, seen 22 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Gray (#8E8E93):** High-contrast fills, seen 3 times. Token `inverse-surface`.

## Typography

**Partiful Janky Inter Display Regular**, **TWK Lausanne Pan 400**, **TWK Lausanne Pan 300**, **TWK Lausanne Pan 600**, **TWK Lausanne Pan 750** and **sans-serif** share the interface. Fallback stack: `Partiful Janky Inter Display Regular, Partiful Janky Inter Display Regular Placeholder, sans-serif`. Other loaded fonts: Inter, TWK Lausanne Pan 500, TWK Lausanne Pan 700, Source Sans 3.

- **headline-display:** Partiful Janky Inter Display Regular 109px at weight 400, line height 1, uppercase. Page title (h1).
- **headline-lg:** Partiful Janky Inter Display Regular 100px at weight 400, line height 1, tracking -0.01em. Section headings (h2).
- **headline-md:** TWK Lausanne Pan 400 69.5px at weight 400, line height 1 (32px on mobile). Sub-section headings.
- **headline-sm:** Partiful Janky Inter Display Regular 50px at weight 400, line height 1, uppercase (28px on mobile). Card and feature titles.
- **title-lg:** Partiful Janky Inter Display Regular 28px at weight 400, line height 1. Small titles.
- **body-md:** TWK Lausanne Pan 300 19px at weight 300, line height 1.2, tracking -0.02em. Body text.
- **body-lg:** Partiful Janky Inter Display Regular 20px at weight 400, line height 1, tracking -0.01em. Lead paragraphs.
- **body-sm:** TWK Lausanne Pan 300 12px at weight 300, line height 1.2, tracking -0.02em. Secondary and small text.
- **label-lg:** TWK Lausanne Pan 600 16px at weight 600, line height 1.2. Large buttons and tabs.
- **label-md:** TWK Lausanne Pan 750 13px at weight 750, line height 1.2, tracking -0.02em. Buttons, navigation and labels.
- **label-sm:** sans-serif 12px at weight 400. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (81% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** sm 6px, md 16px, lg 28px.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Breakpoints:** 809px, 809.98px, 810px, 959px, 959.98px, 960px, 1199px, 1200px, 1439px, 1439.98px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#111111 → #1C1C1A).

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **md (8px):** 104 elements.
- **full (9999px):** 20 elements.
- **sm (4px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Log in”):** #FDFDFB fill, #000000 text, 12px/400, 200px radius, padding 0px.
- **button-outline (“Create an invite”):** #111111 fill, #FDFDFB text, 12px/400, 200px radius, padding 0px.
- **button-ghost (““The de facto invite tool for yo”):** transparent fill, #30302F text, 12px/400, padding 0px.
- **link:** transparent fill, #111111 text, padding 0px.

## Do's and Don'ts

- Do use #000000 for the page and lift surfaces in small steps: #111111, #1C1C1A.
- Do keep text in 4 levels: #FFFFFF, #ECECEC, #777772, #5F5F5B.
- Do let contrast carry emphasis; primary actions use #FDFDFB on #000000.
- Do reuse the measured spacing steps (6px, 16px, 28px).
- Do use 8px corners on most elements; larger surfaces also use 4px.
- Don't use #5F5F5B for body text; it reaches 3.27:1 on #000000. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Partiful Janky Inter Display Regular, TWK Lausanne Pan 400, TWK Lausanne Pan 300, TWK Lausanne Pan 600, TWK Lausanne Pan 750 and sans-serif.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.001s.

## Motion

Interface transitions are quick: 0.001s.

- **Easing:** `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/partiful.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
