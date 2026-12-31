---
version: alpha
name: React Bits
description: "Dark monochrome interface measured from reactbits.dev: Geist type, tonal surfaces and 18.72px corners."
colors:
  background: "#0B0B0C"
  surface: "#0B0B0C"
  on-surface: "#FAFAFA"
  on-background: "#FAFAFA"
  on-surface-variant: "#A4A4AB"
  on-surface-muted: "#A1A1AA"
  on-surface-subtle: "#99999A"
  surface-container-low: "#101012"
  surface-container: "#151517"
  surface-container-high: "#1B1B1C"
  surface-container-highest: "#1E1E20"
  overlay: "#FFFFFF11"
  outline: "#FFFFFF26"
  primary: "#FAFAFA"
  on-primary: "#0B0B0C"
  secondary: "#4ADE80"
typography:
  headline-display:
    fontFamily: Geist
    fontSize: 54px
    fontWeight: 500
    lineHeight: 1.06
    letterSpacing: -0.042em
  headline-lg:
    fontFamily: Geist
    fontSize: 44px
    fontWeight: 500
    lineHeight: 1.07
    letterSpacing: -0.042em
  body-md:
    fontFamily: Geist
    fontSize: 17px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: -0.025em
  body-sm:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: -0.01em
  caption:
    fontFamily: Geist
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.55
  label-lg:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: Geist
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.7
  label-sm:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
  code:
    fontFamily: ui-monospace
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.72
  headline-display-mobile:
    fontFamily: Geist
    fontSize: 29px
    fontWeight: 500
    lineHeight: 1.06
    letterSpacing: -0.042em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.07
    letterSpacing: -0.042em
rounded:
  xs: 8px
  sm: 10px
  md: 12px
  lg: 14px
  xl: 18.72px
  full: 9999px
spacing:
  xs: 3px
  sm: 8px
  md: 12px
  lg: 24px
  xl: 52px
  gutter: 8px
  section: 72px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: 11px
    padding: 0px 18px
    height: 36px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.caption}"
    rounded: "{rounded.lg}"
    padding: 6px 6px 6px 16px
    height: 37px
  button-ghost:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 0px 20px
    height: 44px
  card:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: 22px
    padding: 0px
  link:
    textColor: "{colors.primary}"
---

# React Bits Design System

## Overview

React Bits describes itself as: “Free, open source React components for animated text, backgrounds, interactive cards and micro interactions. Explore live demos and copy the source.” The interface is dark, built on **Charcoal (#0B0B0C)** with **Snow (#FAFAFA)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Geist**, with **ui-monospace** for code. Headlines run large with tight negative tracking; body text is 17px. Depth comes from soft drop shadows. Corners are mostly 18.72px.

Measured from [reactbits.dev](https://reactbits.dev/) on December 30, 2026 at 1440×900 and 390×844 from 350 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles.

- **Charcoal (#0B0B0C):** Page background, seen 19 times. Token `background`, CSS `--field-bg`.
- **Snow (#FAFAFA):** Primary text and headings, seen 53 times. Token `on-surface`, CSS `--color-accent`.
- **Cool Gray (#A4A4AB):** Secondary text, seen 23 times. Token `on-surface-variant`.
- **Cool Gray (#A1A1AA):** Muted text and metadata, seen 2 times. Token `on-surface-muted`, CSS `--text-dimmed`.
- **Gray (#99999A):** Subtle text and placeholders, seen 10 times. Token `on-surface-subtle`.
- **Charcoal (#101012):** Raised areas one step from the page, seen 5 times. Token `surface-container-low`.
- **Charcoal (#151517):** Cards and panels, seen 64 times. Token `surface-container`, CSS `--bg-card`.
- **Charcoal (#1B1B1C):** Hover and pressed fills, seen 2 times. Token `surface-container-high`.
- **Charcoal (#1E1E20):** Highest raised elements, seen 6 times. Token `surface-container-highest`.
- **White 7% (#FFFFFF11):** Translucent fill for cards and controls, seen 5 times. Token `overlay`, CSS `--action-control-selected`.
- **White 15% (#FFFFFF26):** Borders and dividers, seen 5 times. Token `outline`.
- **Snow (#FAFAFA):** Primary buttons and calls to action, seen 90 times. Token `primary`, CSS `--color-accent`.
- **Charcoal (#0B0B0C):** Text and icons on primary. Token `on-primary`.
- **Green (#4ADE80):** Accent in text, fills and borders, seen 2 times. Token `secondary`.

## Typography

**Geist** and **ui-monospace** (monospace) share the interface. Fallback stack: `Geist, sans-serif`. Other loaded fonts: Geist Mono.

- **headline-display:** Geist 54px at weight 500, line height 1.06, tracking -0.042em (29px on mobile). Page title (h1).
- **headline-lg:** Geist 44px at weight 500, line height 1.07, tracking -0.042em (32px on mobile). Section headings (h2).
- **body-md:** Geist 17px at weight 500, line height 1.35, tracking -0.025em. Body text.
- **body-sm:** Geist 14px at weight 400, line height 1.55, tracking -0.01em. Secondary and small text.
- **caption:** Geist 13px at weight 400, line height 1.55. Captions and fine print.
- **label-lg:** Geist 16px at weight 500, line height 1.5. Large buttons and tabs.
- **label-md:** Geist 15px at weight 500, line height 1.7. Buttons, navigation and labels.
- **label-sm:** Geist 14px at weight 500, line height 1.5. Small labels and badges.
- **code:** ui-monospace 14px at weight 400, line height 1.72. Code and technical values.

## Layout

Spacing does not follow a strict grid: 55% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 3px, sm 8px, md 12px, lg 24px, xl 52px.
- **Sections:** 72px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 359px, 479px, 640px, 768px, 769px, 960px, 967px, 1023px, 1024px, 1100px, 1280px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.24) 0px 12px 26px 0px`

Hairline rings and inset highlights also appear: `rgba(255, 255, 255, 0.055) 0px 0px 0px 1px inset`.

## Shapes

Most elements use 18.72px corners. Measured radii, most used first:

- **xl (18.72px):** 112 elements.
- **lg (14px):** 108 elements.
- **sm (10px):** 72 elements.
- **xs (8px):** 28 elements.
- **md (12px):** 24 elements.
- **full (9999px):** 20 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Get React Bits Pro”):** #FAFAFA fill, #0B0B0C text, 13px/600, 11px radius, padding 0px 18px.
- **button-outline (“Text Animations”):** #0B0B0C fill, #A4A4AB text, 13px/500, 14px radius, padding 6px 6px 6px 16px.
- **button-ghost (“Star on GitHub”):** #1B1B1C fill, #FAFAFA text, 15px/500, 10px radius, padding 0px 20px.
- **card:** #151517 fill, #FAFAFA text, 16px/400, 22px radius, padding 0px.
- **link:** transparent fill, #FAFAFA text, padding 0px.

## Do's and Don'ts

- Do use #0B0B0C for the page and lift surfaces in small steps: #101012, #151517, #1B1B1C, #1E1E20.
- Do keep text in 4 levels: #FAFAFA, #A4A4AB, #A1A1AA, #99999A.
- Do let contrast carry emphasis; primary actions use #FAFAFA on #0B0B0C.
- Do set headlines in Geist with tight tracking (-0.042em).
- Do reuse the measured spacing steps (8px, 12px, 24px).
- Do use 18.72px corners on most elements; larger surfaces also use 14px, 10px and 8px.
- Don't introduce new font families beyond Geist and ui-monospace.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.28s.

## Motion

Interface transitions are quick: 0.15s, 0.28s, 0.2s, 0.12s. Longer ambient animations run 179.487s, 145.833s.

- **Easing:** `cubic-bezier(0.23, 1, 0.32, 1)`, `ease`, `linear`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/reactbits.dev/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
