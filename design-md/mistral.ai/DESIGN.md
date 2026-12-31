---
version: alpha
name: Mistral
description: "Light interface measured from mistral.ai: ALTMistral type with Inter, vivid amber accents, tonal surfaces and 6px corners."
colors:
  background: "#FBFBF8"
  surface: "#FBFBF8"
  on-surface: "#18181B"
  on-background: "#18181B"
  on-surface-variant: "#27272A"
  on-surface-muted: "#3F3F47"
  on-surface-subtle: "#71717B"
  surface-container-low: "#F4F4F5"
  surface-container: "#F5F4EF"
  overlay: "#07070B0D"
  outline: "#E4E3DE"
  outline-variant: "#FFFFFF26"
  primary: "#FFAF01"
  on-primary: "#000000"
  inverse-surface: "#09090B"
  secondary: "#FF8204"
  tertiary: "#FA500F"
  error: "#FF5229"
typography:
  headline-display:
    fontFamily: ALTMistral
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.07
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: ALTMistral
    fontSize: 44px
    fontWeight: 500
    lineHeight: 1.18
    letterSpacing: -0.01em
  headline-md:
    fontFamily: ALTMistral
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.25
  headline-sm:
    fontFamily: ALTMistral
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.33
  title-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: -0.02em
  label-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-sm:
    fontFamily: ALTMistral
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0.02em
  code:
    fontFamily: Space Mono
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0.02em
  headline-lg-mobile:
    fontFamily: ALTMistral
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.17
    letterSpacing: -0.01em
rounded:
  sm: 2px
  md: 4px
  lg: 6px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 16px
  section: 160px
components:
  button-primary:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "#FFFFFF"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px 16px
    height: 48px
  button-ghost:
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 16px
  card:
    backgroundColor: "{colors.surface-container}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 8px 16px
  link:
    textColor: "{colors.on-surface}"
---

# Mistral Design System

## Overview

Mistral describes itself as: “Mistral AI builds frontier open-weight models you own. Customize with Forge, deploy agents with Studio, run on-prem, your VPC, or our European sovereign cloud.” The interface is light, built on **Snow (#FBFBF8)** with **Charcoal (#18181B)** text, and **Vivid Amber (#FFAF01)** as the main accent.

Type is set in **ALTMistral** and **Inter**, with **Space Mono** for code. Headlines run large with tight negative tracking; body text is compact. The surface language is flat. Corners are mostly 6px.

Measured from [mistral.ai](https://mistral.ai/) on December 30, 2026 at 1440×900 and 390×844 from 336 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 16 roles.

- **Snow (#FBFBF8):** Page background, seen 6 times. Token `background`.
- **Charcoal (#18181B):** Primary text and headings, seen 56 times. Token `on-surface`.
- **Graphite (#27272A):** Secondary text, seen 4 times. Token `on-surface-variant`.
- **Cool Graphite (#3F3F47):** Muted text and metadata, seen 4 times. Token `on-surface-muted`.
- **Cool Slate (#71717B):** Subtle text and placeholders, seen 6 times. Token `on-surface-subtle`.
- **Snow (#F4F4F5):** Raised areas one step from the page, seen 6 times. Token `surface-container-low`.
- **Warm Mist (#F5F4EF):** Cards and panels, seen 3 times. Token `surface-container`.
- **Near Black 5% (#07070B0D):** Translucent fill for cards and controls, seen 2 times. Token `overlay`.
- **Warm Mist (#E4E3DE):** Borders and dividers, seen 40 times. Token `outline`.
- **White 15% (#FFFFFF26):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Vivid Amber (#FFAF01):** Brand color in the logo, seen 2 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Near Black (#09090B):** High-contrast fills, seen 5 times. Token `inverse-surface`.
- **Vivid Orange (#FF8204):** Accent in the logo, seen 2 times. Token `secondary`, CSS `--color-tangerine-500`.
- **Vivid Orange (#FA500F):** Accent in the logo, seen 1 time. Token `tertiary`, CSS `--color-orange-600`.
- **Vivid Red (#FF5229):** Errors and destructive states, seen 1 time. Token `error`.

## Typography

**ALTMistral**, **Inter** and **Space Mono** (monospace) share the interface. Fallback stack: `ALTMistral, sans-serif`. Other loaded fonts: Axeptio Inter, Axeptio Source Sans 3.

- **headline-display:** ALTMistral 56px at weight 500, line height 1.07, tracking -0.01em. Page title (h1).
- **headline-lg:** ALTMistral 44px at weight 500, line height 1.18, tracking -0.01em (24px on mobile). Section headings (h2).
- **headline-md:** ALTMistral 32px at weight 500, line height 1.25. Sub-section headings.
- **headline-sm:** ALTMistral 24px at weight 500, line height 1.33. Card and feature titles.
- **title-lg:** Inter 20px at weight 400, line height 1.4, tracking -0.02em. Small titles.
- **label-md:** Inter 16px at weight 400, line height 1.5. Buttons, navigation and labels.
- **label-sm:** ALTMistral 14px at weight 500, line height 1.43, tracking 0.02em. Small labels and badges.
- **code:** Space Mono 14px at weight 500, line height 1.43, tracking 0.02em. Code and technical values.

## Layout

Spacing follows a 4px grid: 99% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 24px, xl 40px.
- **Sections:** 160px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#F4F4F5 → #F5F4EF) and #E4E3DE borders.

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **lg (6px):** 44 elements.
- **sm (2px):** 12 elements.
- **md (4px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Start building”):** #09090B fill, #FFFFFF text, 16px/400, padding 0px 16px.
- **button-ghost (“Sovereign AI”):** transparent fill, 16px/400, padding 16px.
- **card:** #F5F4EF fill, 16px/400, padding 8px 16px, border 1px solid #E4E3DE.
- **link:** transparent fill, #18181B text, padding 0px.

## Do's and Don'ts

- Do use #FBFBF8 for the page and lift surfaces in small steps: #F4F4F5, #F5F4EF.
- Do keep text in 4 levels: #18181B, #27272A, #3F3F47, #71717B.
- Do use #FFAF01 as the brand accent: header, logo and key highlights.
- Do set headlines in ALTMistral with tight tracking (-0.01em).
- Do keep spacing on the 4px grid.
- Do use 6px corners on most elements; larger surfaces also use 2px and 4px.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond ALTMistral, Inter and Space Mono.
- Don't use #FFAF01 for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.3s, 0.15s, 0.5s. Longer ambient animations run 2s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `ease`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/mistral.ai/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
