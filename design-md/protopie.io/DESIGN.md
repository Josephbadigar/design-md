---
version: alpha
name: ProtoPie
description: "Light interface measured from protopie.io: Figtree type with Palmer Lake Print Regular, light indigo accents, flat surfaces and 4px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#181818"
  on-surface-muted: "#474747"
  on-surface-subtle: "#636363"
  overlay: "#FFFFFF33"
  primary: "#8169FF"
  on-primary: "#FFFFFF"
  secondary: "#F36C9D"
typography:
  headline-display:
    fontFamily: Figtree
    fontSize: 62px
    fontWeight: 700
    lineHeight: 1.29
  headline-lg:
    fontFamily: Palmer Lake Print Regular
    fontSize: 48px
    fontWeight: 400
    lineHeight: 0.79
    letterSpacing: 0.01em
  headline-md:
    fontFamily: Figtree
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.4
  headline-sm:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.4
  title-lg:
    fontFamily: Figtree
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.4
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
  label-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
  label-sm:
    fontFamily: sans-serif
    fontSize: 12px
    fontWeight: 400
  headline-display-mobile:
    fontFamily: Figtree
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.25
rounded:
  sm: 4px
  md: 12px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  gutter: 10px
  section: 104px
  margin: 116px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: 12px 16px
    height: 40px
  button-primary-hover:
    backgroundColor: "#5B3EE0"
  link:
    textColor: "{colors.on-surface-subtle}"
---

# ProtoPie Design System

## Overview

ProtoPie describes itself as: “Use AI to generate interactions, perfect them credit-free, and hand off clean specs.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text, and **Light Indigo (#8169FF)** as the main accent.

Type is set in **Figtree** and **Palmer Lake Print Regular**. Headlines run large; body text is 14px. Depth comes from soft drop shadows. Corners are mostly 4px.

Measured from [protopie.io](https://www.protopie.io/) on November 29, 2026 at 1440×900 and 390×844 from 252 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles.

- **White (#FFFFFF):** Page background, seen 3 times. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 13 times. Token `on-surface`.
- **Charcoal (#181818):** Secondary text, seen 42 times. Token `on-surface-variant`.
- **Graphite (#474747):** Muted text and metadata, seen 8 times. Token `on-surface-muted`.
- **Slate (#636363):** Subtle text and placeholders, seen 23 times. Token `on-surface-subtle`.
- **White 20% (#FFFFFF33):** Translucent fill for cards and controls, seen 3 times. Token `overlay`.
- **Light Indigo (#8169FF):** Primary buttons and calls to action, seen 14 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Pink (#F36C9D):** Accent on large areas. Token `secondary`.

## Typography

**Figtree**, **Palmer Lake Print Regular**, **Inter** and **sans-serif** share the interface. Fallback stack: `Figtree, Figtree Placeholder, sans-serif`.

- **headline-display:** Figtree 62px at weight 700, line height 1.29 (32px on mobile). Page title (h1).
- **headline-lg:** Palmer Lake Print Regular 48px at weight 400, line height 0.79, tracking 0.01em. Section headings (h2).
- **headline-md:** Figtree 28px at weight 700, line height 1.4. Sub-section headings.
- **headline-sm:** Inter 24px at weight 400, line height 1.4. Card and feature titles.
- **title-lg:** Figtree 22px at weight 700, line height 1.4. Small titles.
- **body-md:** Inter 14px at weight 400, line height 1.4. Body text.
- **body-lg:** Inter 16px at weight 400, line height 1.5. Lead paragraphs.
- **body-sm:** Inter 12px at weight 400, line height 1.4. Secondary and small text.
- **label-lg:** Inter 16px at weight 600, line height 1.4. Large buttons and tabs.
- **label-md:** Inter 14px at weight 600, line height 1.4. Buttons, navigation and labels.
- **label-sm:** sans-serif 12px at weight 400. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (75% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 20px.
- **Sections:** 104px vertical padding between major sections.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Page margin:** 116px on each side of full-width sections.
- **Breakpoints:** 809px, 809.98px, 810px, 1023.98px, 1024px, 1199px, 1199.98px, 1200px, 1439px, 1599.98px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.08) 0px 3px 12px 0px, rgba(0, 0, 0, 0.2) 0px 0px 2px 0px`
- `rgba(0, 0, 0, 0.04) 0px 4px 4px 0px`

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **sm (4px):** 36 elements.
- **md (12px):** 24 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Book a Demo”):** #8169FF fill, #FFFFFF text, 12px/400, 4px radius, padding 12px 16px.
- **button-primary-hover:** background #5B3EE0, text #FFFFFF on hover.
- **link:** transparent fill, #636363 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page.
- Do keep text in 4 levels: #000000, #181818, #474747, #636363.
- Do reserve #8169FF for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 20px).
- Do use 4px corners on most elements; larger surfaces also use 12px.
- Don't introduce new font families beyond Figtree, Palmer Lake Print Regular, Inter and sans-serif.
- Don't use #8169FF for large backgrounds or body text.
- Don't make interface transitions slower than 0.1s.

## Motion

Interface transitions are quick: 0.1s.

- **Easing:** `cubic-bezier(0.4, 0, 1, 1)`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/protopie.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
