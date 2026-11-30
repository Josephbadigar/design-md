---
version: alpha
name: Coolify
description: "Dark interface measured from coolify.io: Geist Sans type, vivid violet accents, flat surfaces and 8px corners."
colors:
  background: "#0A0A0A"
  surface: "#0A0A0A"
  on-surface: "#B4B4B4"
  on-background: "#B4B4B4"
  on-surface-strong: "#FFFFFF"
  on-surface-variant: "#F2F2F2"
  on-surface-muted: "#7E7E7E"
  overlay: "#FFFFFF0F"
  overlay-strong: "#0A0A0ACC"
  outline: "#FFFFFF33"
  primary: "#6B16ED"
  on-primary: "#FFFFFF"
  secondary: "#FCD452"
  tertiary: "#22C55E"
typography:
  headline-display:
    fontFamily: Geist Sans
    fontSize: 60px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: Geist Sans
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.025em
  body-md:
    fontFamily: Geist Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  body-sm:
    fontFamily: Geist Sans
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.63
  caption:
    fontFamily: Geist Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
  label-lg:
    fontFamily: Geist Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.63
  label-md:
    fontFamily: Geist Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  label-sm:
    fontFamily: Geist Sans
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.33
    letterSpacing: 0.025em
  headline-display-mobile:
    fontFamily: Geist Sans
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.11
    letterSpacing: -0.025em
  headline-lg-mobile:
    fontFamily: Geist Sans
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: -0.025em
rounded:
  sm: 6px
  md: 8px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 20px
  xl: 40px
  gutter: 8px
  container: 1152px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 0px 16px
    height: 36px
  button-ghost:
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 0px 16px
  card:
    typography: "{typography.label-lg}"
    rounded: "{rounded.md}"
    padding: 16px
  link:
    textColor: "{colors.on-surface}"
---

# Coolify Design System

## Overview

The interface is dark, built on **Near Black (#0A0A0A)** with **Gray (#B4B4B4)** text, and **Vivid Violet (#6B16ED)** as the main accent.

Type is set in **Geist Sans**. Headlines run large with tight negative tracking; body text is 14px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 8px.

Measured from [coolify.io](https://coolify.io/) on November 29, 2026 at 1440×900 and 390×844 from 401 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 12 roles.

- **Near Black (#0A0A0A):** Page background, seen 9 times. Token `background`.
- **Gray (#B4B4B4):** Primary text and headings, seen 54 times. Token `on-surface`.
- **White (#FFFFFF):** Headings and emphasis, seen 2 times. Token `on-surface-strong`, CSS `--tw-ring-offset-color`.
- **Mist (#F2F2F2):** Secondary text, seen 39 times. Token `on-surface-variant`.
- **Slate (#7E7E7E):** Muted text and metadata, seen 49 times. Token `on-surface-muted`.
- **White 6% (#FFFFFF0F):** Translucent fill for cards and controls, seen 49 times. Token `overlay`.
- **Near Black 80% (#0A0A0ACC):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **White 20% (#FFFFFF33):** Borders and dividers, seen 1 time. Token `outline`.
- **Vivid Violet (#6B16ED):** Primary buttons and calls to action, seen 2 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Amber (#FCD452):** Accent, seen 8 times. Token `secondary`.
- **Green (#22C55E):** Accent, seen 3 times. Token `tertiary`.

## Typography

**Geist Sans** carries the whole interface. Fallback stack: `Geist Sans, ui-sans-serif, system-ui, sans-serif`. Other loaded fonts: Geist Mono.

- **headline-display:** Geist Sans 60px at weight 600, line height 1, tracking -0.025em (36px on mobile). Page title (h1).
- **headline-lg:** Geist Sans 30px at weight 600, line height 1.2, tracking -0.025em (24px on mobile). Section headings (h2).
- **body-md:** Geist Sans 14px at weight 400, line height 1.43. Body text.
- **body-sm:** Geist Sans 13px at weight 400, line height 1.63. Secondary and small text.
- **caption:** Geist Sans 12px at weight 400, line height 1.33. Captions and fine print.
- **label-lg:** Geist Sans 16px at weight 400, line height 1.63. Large buttons and tabs.
- **label-md:** Geist Sans 14px at weight 500, line height 1.43. Buttons, navigation and labels.
- **label-sm:** Geist Sans 12px at weight 500, line height 1.33, tracking 0.025em. Small labels and badges.

## Layout

Spacing follows a 4px grid: 90% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 16px, lg 20px, xl 40px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1152px.
- **Breakpoints:** 1279px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklch(1 0 0 / 0.08) 0px 0px 0px 1px, rgba(0, 0, 0, 0) 0px 0px 0px 0px`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklab(0.8813 -0.00447071 0.150634 / 0.7) 0px 0px 0px 2px, rgba(0, 0, 0, 0) 0px 0px 0px 0px`

A few raised panels add a soft drop shadow: `rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklch(0.3804 0.2031 290.47) 0px 2px 0px 0px`.

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **md (8px):** 236 elements.
- **sm (6px):** 52 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“To Cloud”):** #6B16ED fill, #FFFFFF text, 14px/500, 6px radius, padding 0px 16px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklch(0.3804 0.2031 290.47) 0px 2px 0px 0px`.
- **button-ghost (“To Cloud”):** transparent fill, #FFFFFF text, 14px/500, 6px radius, padding 0px 16px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklch(0.3804 0.2031 290.47) 0px 2px 0px 0px`.
- **card:** transparent fill, 16px/400, 8px radius, padding 16px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, oklch(1 0 0 / 0.08) 0px 0px 0px 1px, rgba(0, 0, 0, 0) 0px 0px 0px 0px`.
- **link:** transparent fill, #B4B4B4 text, padding 0px.

## Do's and Don'ts

- Do use #0A0A0A for the page.
- Do keep text in 4 levels: #B4B4B4, #FFFFFF, #F2F2F2, #7E7E7E.
- Do reserve #6B16ED for primary actions and key highlights.
- Do set headlines in Geist Sans with tight tracking (-0.025em).
- Do keep spacing on the 4px grid.
- Do use 8px corners on most elements; larger surfaces also use 6px.
- Don't use heavy drop shadows; keep depth to hairline rings.
- Don't introduce new font families beyond Geist Sans.
- Don't use #6B16ED for large backgrounds or body text.
- Don't make interface transitions slower than 0.15s.

## Motion

Interface transitions are quick: 0.15s, 0.08s. Longer ambient animations run 1.7s, 3.6s, 2.3s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `ease-in-out`, `cubic-bezier(0.23, 1, 0.32, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/coolify.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
