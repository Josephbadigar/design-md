---
version: alpha
name: Semplice
description: "Light interface measured from semplice.com: AvenirNextLTW01-Regular type with Maison Neue Book, red accents, tonal surfaces and 6px corners."
colors:
  background: "#FFD300"
  surface: "#FFD300"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#8A8A8A"
  surface-container-low: "#FFFFFF"
  outline: "#FFFFFF"
  primary: "#E54927"
  on-primary: "#FFFFFF"
  secondary: "#1573DD"
typography:
  headline-display:
    fontFamily: AvenirNextLTW01-Regular
    fontSize: 90px
    fontWeight: 400
    lineHeight: 0.96
    letterSpacing: -0.028em
  headline-lg:
    fontFamily: AvenirNextLTW01-Regular
    fontSize: 54px
    fontWeight: 400
    lineHeight: 0.96
  headline-md:
    fontFamily: AvenirNextLTW01-Regular
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.39
  headline-sm:
    fontFamily: AvenirNextLTW01-Regular
    fontSize: 42px
    fontWeight: 400
    lineHeight: 1.3
  title-lg:
    fontFamily: AvenirNextLTW01-Regular
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Maison Neue Book
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.67
  body-lg:
    fontFamily: AvenirNextLTW01-Regular
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.39
  body-sm:
    fontFamily: AvenirNextLTW01-Regular
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1
  label-md:
    fontFamily: Maison Neue Demi
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0.083em
rounded:
  xs: 6px
  sm: 8px
  md: 40px
  lg: 43px
  xl: 120px
spacing:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 20px
  xl: 40px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 12px 24px 8px 32px
    height: 40px
  link:
    textColor: "{colors.secondary}"
---

# Semplice Design System

## Overview

Semplice describes itself as: “A customizable portfolio builder for designers and creatives.” The interface is light, built on **Vivid Amber (#FFD300)** with **Near Black (#000000)** text, and **Red (#E54927)** as the main accent.

Type is set in **AvenirNextLTW01-Regular** and **Maison Neue Book**. Headlines run large with tight negative tracking; body text is 18px. The surface language is flat. Corners are mostly 6px.

Measured from [semplice.com](https://www.semplice.com/) on November 29, 2026 at 1440×900 and 390×844 from 270 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 8 roles.

- **Vivid Amber (#FFD300):** Page background. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 45 times. Token `on-surface`, CSS `--smp-hover-color`.
- **Gray (#8A8A8A):** Secondary text, seen 3 times. Token `on-surface-variant`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 7 times. Token `surface-container-low`.
- **White (#FFFFFF):** Borders and dividers, seen 1 time. Token `outline`.
- **Red (#E54927):** Primary buttons and calls to action, seen 1 time. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Blue (#1573DD):** Links and interactive text, seen 1 time. Token `secondary`.

## Typography

**AvenirNextLTW01-Regular**, **Maison Neue Book** and **Maison Neue Demi** share the interface. Fallback stack: `AvenirNextLTW01-Regular, sans-serif`. Other loaded fonts: Maison Neue Bold, Maison Neue Light, MaisonNeue-Medium.

- **headline-display:** AvenirNextLTW01-Regular 90px at weight 400, line height 0.96, tracking -0.028em. Page title (h1).
- **headline-lg:** AvenirNextLTW01-Regular 54px at weight 400, line height 0.96. Section headings (h2).
- **headline-md:** AvenirNextLTW01-Regular 48px at weight 400, line height 1.39. Sub-section headings.
- **headline-sm:** AvenirNextLTW01-Regular 42px at weight 400, line height 1.3. Card and feature titles.
- **title-lg:** AvenirNextLTW01-Regular 32px at weight 400, line height 1.6. Small titles.
- **body-md:** Maison Neue Book 18px at weight 400, line height 1.67. Body text.
- **body-lg:** AvenirNextLTW01-Regular 24px at weight 400, line height 1.39. Lead paragraphs.
- **body-sm:** AvenirNextLTW01-Regular 14px at weight 400, line height 1. Secondary and small text.
- **label-md:** Maison Neue Demi 12px at weight 400, line height 1, tracking 0.083em, uppercase. Buttons, navigation and labels.

## Layout

Spacing is mostly on a 4px grid (75% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 10px, lg 20px, xl 40px.
- **Breakpoints:** 543px, 543.98px, 544px, 553px, 576px, 600px, 767px, 767.98px, 768px, 991px, 991.98px, 992px, 1029px, 1030px, 1169.98px, 1170px, 1219px, 1220px, 1319.98px, 1320px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF) and #FFFFFF borders.

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **xs (6px):** 16 elements.
- **lg (43px):** 12 elements.
- **sm (8px):** 4 elements.
- **md (40px):** 4 elements.
- **xl (120px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“GET SEMPLICE”):** #E54927 fill, #FFFFFF text, 12px/400, 8px radius, padding 12px 24px 8px 32px.
- **link:** transparent fill, #1573DD text, padding 0px.

## Do's and Don'ts

- Do use #FFD300 for the page and lift surfaces in small steps: #FFFFFF.
- Do keep text in 2 levels: #000000, #8A8A8A.
- Do reserve #E54927 for primary actions and key highlights.
- Do set headlines in AvenirNextLTW01-Regular with tight tracking (-0.028em).
- Do reuse the measured spacing steps (8px, 10px, 20px).
- Do use 6px corners on most elements; larger surfaces also use 43px, 8px and 40px.
- Don't use #8A8A8A for body text; it reaches 2.40:1 on #FFD300. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond AvenirNextLTW01-Regular, Maison Neue Book and Maison Neue Demi.
- Don't use #E54927 for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.5s, 0.3s, 0.25s, 0.2s. Longer ambient animations run 0.7s.

- **Easing:** `cubic-bezier(0.19, 1, 0.22, 1)`, `ease-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/semplice.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
