---
version: alpha
name: Rivian
description: "Light interface measured from rivian.com: adventureFont type, vivid amber accents, tonal surfaces and pill-shaped controls."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#B8B8B8"
  surface-container-low: "#F7F6F3"
  surface-container: "#F2F2F2"
  overlay: "#0000001A"
  outline: "#D1D1D180"
  primary: "#FFAC03"
  on-primary: "#000000"
  secondary: "#E84826"
typography:
  headline-display:
    fontFamily: adventureFont
    fontSize: 72px
    fontWeight: 600
    lineHeight: 0.96
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: adventureFont
    fontSize: 44px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.02em
  headline-md:
    fontFamily: adventureFont
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: adventureFont
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.02em
  title-lg:
    fontFamily: adventureFont
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.01em
  body-md:
    fontFamily: adventureFont
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: -0.01em
  body-sm:
    fontFamily: adventureFont
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: -0.01em
  label-md:
    fontFamily: adventureFont
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-sm:
    fontFamily: adventureFont
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.14
    letterSpacing: -0.01em
  headline-display-mobile:
    fontFamily: adventureFont
    fontSize: 44px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: adventureFont
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.02em
rounded:
  sm: 12px
  md: 36px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 40px
  gutter: 8px
  section: 128px
  container: 1920px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    padding: 8px 16px
    height: 32px
  button-secondary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    padding: 15.22px 23.22px
    height: 55px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    padding: 16px 24px
    height: 56px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.md}"
    padding: 0px
  input-field:
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 16px 12px 0px 16px
  link:
    textColor: "{colors.background}"
---

# Rivian Design System

## Overview

Rivian describes itself as: “Discover Rivian's long-range electric vehicles, innovative EV trucks, SUVs and vans built for adventure. Join the movement towards a sustainable future.” The interface is light, built on **White (#FFFFFF)** with **Near Black (#000000)** text, and **Vivid Amber (#FFAC03)** as the main accent.

Type is set in **adventureFont**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [rivian.com](https://rivian.com/) on December 27, 2026 at 1440×900 and 390×844 from 341 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles, plus gradient stops #9FA1B8, #8BA8BD, #5D767D.

- **White (#FFFFFF):** Page background, seen 9 times. Token `background`, CSS `--k-modal-gpcBanner-outline-color`.
- **Near Black (#000000):** Primary text and headings, seen 61 times. Token `on-surface`, CSS `--k-preference-tabs-purposes-header-link-color`.
- **Silver (#B8B8B8):** Secondary text, seen 6 times. Token `on-surface-variant`.
- **Snow (#F7F6F3):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Mist (#F2F2F2):** Cards and panels, seen 7 times. Token `surface-container`.
- **Near Black 10% (#0000001A):** Translucent fill for cards and controls, seen 5 times. Token `overlay`.
- **Silver 50% (#D1D1D180):** Borders and dividers, seen 1 time. Token `outline`.
- **Vivid Amber (#FFAC03):** Primary buttons and calls to action, seen 9 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Vivid Red (#E84826):** Accent in text, fills and borders, seen 2 times. Token `secondary`.

## Typography

**adventureFont** carries the whole interface. Fallback stack: `adventureFont, adventureFont Fallback, ui-sans-serif, system-ui`.

- **headline-display:** adventureFont 72px at weight 600, line height 0.96, tracking -0.025em (44px on mobile). Page title (h1).
- **headline-lg:** adventureFont 44px at weight 600, line height 1, tracking -0.02em (36px on mobile). Section headings (h2).
- **headline-md:** adventureFont 36px at weight 600, line height 1, tracking -0.02em. Sub-section headings.
- **headline-sm:** adventureFont 32px at weight 600, line height 1, tracking -0.02em. Card and feature titles.
- **title-lg:** adventureFont 20px at weight 600, line height 1.1, tracking -0.01em. Small titles.
- **body-md:** adventureFont 14px at weight 400, line height 1.43, tracking -0.01em. Body text.
- **body-sm:** adventureFont 12px at weight 400, line height 1.33, tracking -0.01em. Secondary and small text.
- **label-md:** adventureFont 16px at weight 400, line height 1.5. Buttons, navigation and labels.
- **label-sm:** adventureFont 14px at weight 600, line height 1.14, tracking -0.01em. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (81% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 20px, xl 40px.
- **Sections:** 128px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1920px.
- **Breakpoints:** 1921px, 2080px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.15) 0px 2px 8px 0px`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px`

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **sm (12px):** 48 elements.
- **full (9999px):** 24 elements.
- **md (36px):** 16 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Demo drive”):** #FFAC03 fill, #000000 text, 14px/600, 3.35544e+07px radius, padding 8px 16px.
- **button-secondary (“Explore”):** #000000 fill, #FFFFFF text, 15.8336px/600, 3.35544e+07px radius, padding 15.22px 23.22px.
- **button-outline (“Design yours”):** #FFFFFF fill, #000000 text, 16px/600, 3.35544e+07px radius, padding 16px 24px.
- **button-ghost (“Manage Preferences”):** transparent fill, #000000 text, 14px/600, 36px radius, padding 0px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px`.
- **input-field:** transparent fill, #FFFFFF text, 16px/400, 12px radius, padding 16px 12px 0px 16px.
- **link:** transparent fill, #FFFFFF text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F7F6F3, #F2F2F2.
- Do keep text in 2 levels: #000000, #B8B8B8.
- Do reserve #FFAC03 for primary actions and key highlights.
- Do set headlines in adventureFont with tight tracking (-0.025em).
- Do reuse the measured spacing steps (8px, 16px, 20px).
- Do make buttons and chips fully rounded (9999px); most other elements use 12px corners.
- Don't use #B8B8B8 for body text; it reaches 1.98:1 on #FFFFFF. Keep it for large text or metadata.
- Don't introduce new font families beyond adventureFont.
- Don't use #FFAC03 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.15s, 0.1s, 0.3s, 0.075s.

- **Easing:** `cubic-bezier(0.83, 0, 0.17, 1)`, `cubic-bezier(0.5, 0, 0.5, 1)`, `cubic-bezier(0.4, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/rivian.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
