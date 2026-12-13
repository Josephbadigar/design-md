---
version: alpha
name: Laravel
description: "Light interface measured from laravel.com: Timeless Sans type, vivid red accents, tonal surfaces and 6px corners."
colors:
  background: "#FDFDFC"
  surface: "#FDFDFC"
  on-surface: "#21201C"
  on-background: "#21201C"
  on-surface-strong: "#171717"
  on-surface-variant: "#63635E"
  on-surface-muted: "#8D8D86"
  surface-container-low: "#FFFFFF"
  surface-container: "#F1F0EF"
  outline: "#E9E8E6"
  outline-variant: "#DAD9D6"
  primary: "#F53003"
  on-primary: "#000000"
  secondary: "#006AFF"
  tertiary: "#1D2462"
typography:
  headline-display:
    fontFamily: Timeless Sans
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Timeless Sans
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.04em
  body-md:
    fontFamily: Timeless Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.025em
  body-lg:
    fontFamily: Timeless Sans
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: -0.025em
  body-sm:
    fontFamily: Timeless Sans
    fontSize: 13px
    fontWeight: 400
  label-md:
    fontFamily: Timeless Sans
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: -0.025em
  label-sm:
    fontFamily: Timeless Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: -0.025em
  code:
    fontFamily: IBM Plex Mono
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: Timeless Sans
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.04em
  headline-lg-mobile:
    fontFamily: Timeless Sans
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.025em
rounded:
  md: 6px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 40px
  gutter: 8px
  section: 80px
  margin: 32px
components:
  button-primary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.background}"
    typography: "{typography.label-sm}"
    rounded: 0px
    padding: 0px 12px
    height: 32px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    rounded: 0px
    padding: 0px 10px
    height: 28px
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "#7C7B74"
    typography: "{typography.label-sm}"
    rounded: 0px
    padding: 0px 12px 0px 6px
    height: 32px
  link:
    textColor: "{colors.on-surface-variant}"
---

# Laravel Design System

## Overview

Laravel describes itself as: “Laravel operates Laravel Cloud, a fully managed app platform, and builds the open-source Laravel Rust, Laravel Go, Laravel PHP, and Inertia frameworks.” The interface is light, built on **Snow (#FDFDFC)** with **Charcoal (#21201C)** text, and **Vivid Red (#F53003)** as the main accent.

Type is set in **Timeless Sans**, with **IBM Plex Mono** for code. Headlines run large with tight negative tracking; body text is 16px. The surface language is flat. Corners are mostly 6px.

Measured from [laravel.com](https://laravel.com/) on December 13, 2026 at 1440×900 and 390×844 from 385 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 13 roles.

- **Snow (#FDFDFC):** Page background, seen 3 times. Token `background`.
- **Charcoal (#21201C):** Primary text and headings, seen 38 times. Token `on-surface`.
- **Charcoal (#171717):** Headings and emphasis, seen 31 times. Token `on-surface-strong`.
- **Slate (#63635E):** Secondary text, seen 11 times. Token `on-surface-variant`.
- **Warm Gray (#8D8D86):** Muted text and metadata, seen 38 times. Token `on-surface-muted`, CSS `--color-shade-light-9`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 3 times. Token `surface-container-low`, CSS `--color-white`.
- **Mist (#F1F0EF):** Cards and panels, seen 3 times. Token `surface-container`.
- **Mist (#E9E8E6):** Borders and dividers, seen 24 times. Token `outline`.
- **Silver (#DAD9D6):** Secondary dividers, seen 2 times. Token `outline-variant`.
- **Vivid Red (#F53003):** Brand color on large areas, seen 1 time. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Vivid Blue (#006AFF):** Accent on large areas. Token `secondary`.
- **Dark Indigo (#1D2462):** Accent on large areas. Token `tertiary`.

## Typography

**Timeless Sans** and **IBM Plex Mono** (monospace) share the interface. Fallback stack: `Timeless Sans, ui-sans-serif, system-ui, sans-serif`.

- **headline-display:** Timeless Sans 36px at weight 500, line height 1.2, tracking -0.04em (28px on mobile). Page title (h1).
- **headline-lg:** Timeless Sans 24px at weight 500, line height 1.3, tracking -0.04em (20px on mobile). Section headings (h2).
- **body-md:** Timeless Sans 16px at weight 400, line height 1.5, tracking -0.025em. Body text.
- **body-lg:** Timeless Sans 18px at weight 500, line height 1.4, tracking -0.025em. Lead paragraphs.
- **body-sm:** Timeless Sans 13px at weight 400. Secondary and small text.
- **label-md:** Timeless Sans 16px at weight 500, line height 1.5, tracking -0.025em. Buttons, navigation and labels.
- **label-sm:** Timeless Sans 14px at weight 500, line height 1.43, tracking -0.025em. Small labels and badges.
- **code:** IBM Plex Mono 13px at weight 500, line height 1.5. Code and technical values.

## Layout

Spacing is mostly on a 4px grid (84% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 32px, xl 40px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Page margin:** 32px on each side of full-width sections.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF → #F1F0EF) and #E9E8E6 borders.

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **md (6px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Deploy on Cloud”):** #21201C fill, #FDFDFC text, 14px/500, padding 0px 12px.
- **button-outline (“Get tickets”):** #FDFDFC fill, #21201C text, 12px/500, padding 0px 10px, border 1px solid #DAD9D6.
- **button-ghost (“Search CtrlK”):** #FDFDFC fill, #7C7B74 text, 14px/500, padding 0px 12px 0px 6px, border 1px solid #DAD9D6.
- **link:** transparent fill, #63635E text, padding 0px.

## Do's and Don'ts

- Do use #FDFDFC for the page and lift surfaces in small steps: #FFFFFF, #F1F0EF.
- Do keep text in 4 levels: #21201C, #171717, #63635E, #8D8D86.
- Do use #F53003 as the brand accent: header, logo and key highlights.
- Do set headlines in Timeless Sans with tight tracking (-0.04em).
- Do reuse the measured spacing steps (8px, 16px, 32px).
- Do use 6px corners on most elements.
- Don't use #8D8D86 for body text; it reaches 3.28:1 on #FDFDFC. Keep it for large text or metadata.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond Timeless Sans and IBM Plex Mono.
- Don't use #F53003 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.2s, 0.1s, 0.15s, 0.075s.

- **Easing:** `cubic-bezier(0, 0, 0.2, 1)`, `ease-out`, `linear`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/laravel.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
