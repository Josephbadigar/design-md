---
version: alpha
name: A24
description: "Light monochrome interface measured from a24films.com: neueMontreal type, tonal surfaces and 1px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#0E0E0D"
  on-background: "#0E0E0D"
  on-surface-variant: "#9C9791"
  on-surface-muted: "#B2ADA6"
  surface-container-low: "#FCFBFA"
  surface-container: "#F1F1F1"
  primary: "#0E0E0D"
  on-primary: "#FFFFFF"
typography:
  headline-display:
    fontFamily: neueMontreal
    fontSize: 400px
    fontWeight: 485
    lineHeight: 0.8
    letterSpacing: -0.05em
  headline-lg:
    fontFamily: neueMontreal
    fontSize: 56px
    fontWeight: 485
    lineHeight: 0.96
    letterSpacing: -0.018em
  headline-md:
    fontFamily: neueMontreal
    fontSize: 48px
    fontWeight: 485
    lineHeight: 0.95
    letterSpacing: -0.014em
  headline-sm:
    fontFamily: neueMontreal
    fontSize: 27px
    fontWeight: 420
    lineHeight: 1.1
    letterSpacing: -0.002em
  title-lg:
    fontFamily: neueMontreal
    fontSize: 24px
    fontWeight: 485
    lineHeight: 1
  body-md:
    fontFamily: neueMontreal
    fontSize: 14px
    fontWeight: 485
    lineHeight: 1
    letterSpacing: 0.001em
  body-lg:
    fontFamily: neueMontreal
    fontSize: 16px
    fontWeight: 485
    lineHeight: 1
    letterSpacing: -0.001em
  body-sm:
    fontFamily: neueMontreal
    fontSize: 12px
    fontWeight: 485
    lineHeight: 1
    letterSpacing: 0.005em
  caption:
    fontFamily: neueMontreal
    fontSize: 10px
    fontWeight: 485
    lineHeight: 1.1
    letterSpacing: 0.006em
  label-md:
    fontFamily: neueMontreal
    fontSize: 21px
    fontWeight: 420
    lineHeight: 1.4
    letterSpacing: 0.004em
  code:
    fontFamily: neueMontrealMono
    fontSize: 10px
    fontWeight: 485
    lineHeight: 1.1
    letterSpacing: 0.01em
  headline-display-mobile:
    fontFamily: neueMontreal
    fontSize: 111px
    fontWeight: 485
    lineHeight: 0.86
    letterSpacing: -0.038em
  headline-lg-mobile:
    fontFamily: neueMontreal
    fontSize: 49px
    fontWeight: 485
    lineHeight: 0.98
    letterSpacing: -0.015em
rounded:
  md: 1px
spacing:
  xs: 3px
  sm: 6px
  md: 12px
  lg: 24px
  xl: 48px
  gutter: 12px
  section: 84px
components:
  button-outline:
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: 0px
    padding: 10.66px 11.6px
    height: 39px
  button-ghost:
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: 0px
    padding: 12px
  input-field:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 12px 10px
  link:
    textColor: "{colors.on-primary}"
---

# A24 Design System

## Overview

A24 describes itself as: “The official home of A24 — watch trailers, get tickets, and rent or buy films and television from the independent studio.” The interface is light, built on **White (#FFFFFF)** with **Charcoal (#0E0E0D)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **neueMontreal**, with **neueMontrealMono** for code. Headlines run large with tight negative tracking; body text is 14px. The surface language is flat. Corners are mostly 1px.

Measured from [a24films.com](https://a24films.com/) on November 29, 2026 at 1440×900 and 390×844 from 309 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 8 roles.

- **White (#FFFFFF):** Page background, seen 7 times. Token `background`.
- **Charcoal (#0E0E0D):** Primary text and headings, seen 29 times. Token `on-surface`, CSS `--color-warm-neutral-1000`.
- **Warm Gray (#9C9791):** Secondary text, seen 3 times. Token `on-surface-variant`.
- **Warm Gray (#B2ADA6):** Muted text and metadata, seen 5 times. Token `on-surface-muted`.
- **Snow (#FCFBFA):** Raised areas one step from the page, seen 9 times. Token `surface-container-low`.
- **Mist (#F1F1F1):** Cards and panels, seen 1 time. Token `surface-container`, CSS `--color-gray-50`.
- **Charcoal (#0E0E0D):** Primary actions (the main text color; the palette is monochrome), seen 48 times. Token `primary`, CSS `--color-warm-neutral-1000`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.

## Typography

**neueMontreal** and **neueMontrealMono** (monospace) share the interface. Fallback stack: `neueMontreal, PP Neue Montreal Web Fallback Arial, PP Neue Montreal Web Fallback Roboto, PP Neue Montreal Web Fallback DejaVu Sans`.

- **headline-display:** neueMontreal 400px at weight 485, line height 0.8, tracking -0.05em (111px on mobile). Page title (h1).
- **headline-lg:** neueMontreal 56px at weight 485, line height 0.96, tracking -0.018em (49px on mobile). Section headings (h2).
- **headline-md:** neueMontreal 48px at weight 485, line height 0.95, tracking -0.014em. Sub-section headings.
- **headline-sm:** neueMontreal 27px at weight 420, line height 1.1, tracking -0.002em. Card and feature titles.
- **title-lg:** neueMontreal 24px at weight 485, line height 1. Small titles.
- **body-md:** neueMontreal 14px at weight 485, line height 1, tracking 0.001em. Body text.
- **body-lg:** neueMontreal 16px at weight 485, line height 1, tracking -0.001em. Lead paragraphs.
- **body-sm:** neueMontreal 12px at weight 485, line height 1, tracking 0.005em. Secondary and small text.
- **caption:** neueMontreal 10px at weight 485, line height 1.1, tracking 0.006em. Captions and fine print.
- **label-md:** neueMontreal 21px at weight 420, line height 1.4, tracking 0.004em. Buttons, navigation and labels.
- **code:** neueMontrealMono 10px at weight 485, line height 1.1, tracking 0.01em, uppercase. Code and technical values.

## Layout

Spacing does not follow a strict grid: 51% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 3px, sm 6px, md 12px, lg 24px, xl 48px.
- **Sections:** 84px vertical padding between major sections.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Breakpoints:** 665px, 666px, 899px, 900px, 1023px, 1024px, 1199px, 1600px, 1999px, 2000px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FCFBFA → #F1F1F1).

## Shapes

Most elements use 1px corners. Measured radii, most used first:

- **md (1px):** 36 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“BUY TICKETS”):** transparent fill, #FFFFFF text, 16px/485, padding 10.66px 11.6px, border 1px solid #FFFFFF.
- **button-ghost (“JOIN A24 →”):** transparent fill, #FFFFFF text, 12px/485, padding 12px.
- **input-field (“Email”):** #0E0E0D fill, #FFFFFF text, 14px/420, padding 12px 10px, border 1px solid #FFFFFF.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #FCFBFA, #F1F1F1.
- Do keep text in 3 levels: #0E0E0D, #9C9791, #B2ADA6.
- Do let contrast carry emphasis; primary actions use #0E0E0D on #FFFFFF.
- Do set headlines in neueMontreal with tight tracking (-0.05em).
- Do reuse the measured spacing steps (6px, 12px, 24px).
- Do use 1px corners on most elements.
- Don't use #9C9791 for body text; it reaches 2.90:1 on #FFFFFF. Keep it for large text or metadata.
- Don't use #B2ADA6 for body text; it reaches 2.23:1 on #FFFFFF. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond neueMontreal and neueMontrealMono.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.25s.

## Motion

Interface transitions are quick: 0.15s, 0.25s.

- **Easing:** `cubic-bezier(0.25, 0.46, 0.45, 0.94)`, `cubic-bezier(0.215, 0.61, 0.355, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/a24films.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
