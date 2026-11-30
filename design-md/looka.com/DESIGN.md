---
version: alpha
name: Looka
description: "Light interface measured from looka.com: Circular type, indigo accents, tonal surfaces and 8px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#676E8B"
  on-background: "#676E8B"
  on-surface-strong: "#090B17"
  surface-container-low: "#F4F6F8"
  primary: "#5340FF"
  on-primary: "#FFFFFF"
  secondary: "#E9C499"
typography:
  headline-display:
    fontFamily: Circular
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.25
  headline-lg:
    fontFamily: Circular
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.25
  headline-md:
    fontFamily: Circular
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.19
  headline-sm:
    fontFamily: Circular
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.25
  body-md:
    fontFamily: Circular
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.63
  body-lg:
    fontFamily: Circular
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.28
  body-sm:
    fontFamily: Circular
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.86
  caption:
    fontFamily: Circular
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.18
    letterSpacing: 0.109em
  label-md:
    fontFamily: Circular
    fontSize: 16px
    fontWeight: 300
    lineHeight: 1.25
rounded:
  sm: 4px
  md: 8px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 48px
  section: 120px
  margin: 24px
  container: 1248px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: 15px 24px
    height: 48px
  button-primary-hover:
    backgroundColor: "#1800F3"
  input-field:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px 24px
  link:
    textColor: "{colors.on-surface}"
---

# Looka Design System

## Overview

Looka describes itself as: “Logojoy is now Looka! Design a Logo, make a website, and create a Brand Identity you’ll love with the power of Artificial Intelligence. 100% free to use.” The interface is light, built on **White (#FFFFFF)** with **Indigo (#676E8B)** text, and **Indigo (#5340FF)** as the main accent.

Type is set in **Circular**. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 8px.

Measured from [looka.com](https://looka.com/) on November 29, 2026 at 1440×900 and 390×844 from 268 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 7 roles.

- **White (#FFFFFF):** Page background, seen 8 times. Token `background`.
- **Indigo (#676E8B):** Primary text and headings, seen 72 times. Token `on-surface`.
- **Cool Charcoal (#090B17):** Headings and emphasis, seen 41 times. Token `on-surface-strong`.
- **Snow (#F4F6F8):** Raised areas one step from the page, seen 4 times. Token `surface-container-low`.
- **Indigo (#5340FF):** Primary buttons and calls to action, seen 24 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Light Orange (#E9C499):** Accent in logos and imagery. Token `secondary`.

## Typography

**Circular** carries the whole interface. Fallback stack: `Circular, Arial, sans-serif`.

- **headline-display:** Circular 48px at weight 700, line height 1.25. Page title (h1).
- **headline-lg:** Circular 40px at weight 700, line height 1.25. Section headings (h2).
- **headline-md:** Circular 32px at weight 700, line height 1.19. Sub-section headings.
- **headline-sm:** Circular 24px at weight 700, line height 1.25. Card and feature titles.
- **body-md:** Circular 16px at weight 400, line height 1.63. Body text.
- **body-lg:** Circular 18px at weight 700, line height 1.28. Lead paragraphs.
- **body-sm:** Circular 14px at weight 400, line height 1.86. Secondary and small text.
- **caption:** Circular 11px at weight 400, line height 1.18, tracking 0.109em. Captions and fine print.
- **label-md:** Circular 16px at weight 300, line height 1.25. Buttons, navigation and labels.

## Layout

Spacing follows a 4px grid: 91% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 24px, xl 40px.
- **Sections:** 120px vertical padding between major sections.
- **Gaps:** 48px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1248px.
- **Page margin:** 24px on each side of full-width sections.
- **Breakpoints:** 375px, 599px, 600px, 670px, 700px, 920px, 999px, 1000px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(11, 7, 110, 0.04) 0px 5px 20px 0px`

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **md (8px):** 80 elements.
- **sm (4px):** 20 elements.
- **full (9999px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #5340FF fill, #FFFFFF text, 14px/300, 4px radius, padding 15px 24px.
- **button-primary-hover:** background #1800F3, text #FFFFFF on hover.
- **input-field (“Enter your company name”):** #F4F6F8 fill, #676E8B text, 16px/400, 8px radius, padding 16px 24px.
- **link:** transparent fill, #676E8B text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F4F6F8.
- Do keep text in 2 levels: #676E8B, #090B17.
- Do reserve #5340FF for primary actions and key highlights.
- Do keep spacing on the 4px grid.
- Do use 8px corners on most elements; larger surfaces also use 4px.
- Don't introduce new font families beyond Circular.
- Don't use #5340FF for large backgrounds or body text.
- Don't make interface transitions slower than 0.45s.

## Motion

Interface transitions are quick: 0.4s, 0.2s, 0.45s.

- **Easing:** `ease-in-out`, `ease-in`, `ease`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/looka.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
