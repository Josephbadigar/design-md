---
version: alpha
name: Sentry
description: "Light monochrome interface measured from sentry.io: WonkyChonk type with Rubik, tonal surfaces and pill-shaped controls."
colors:
  background: "#EFEFEF"
  surface: "#EFEFEF"
  on-surface: "#191919"
  on-background: "#191919"
  on-surface-strong: "#000000"
  surface-container-low: "#FFFFFF"
  overlay: "#19191973"
  primary: "#191919"
  on-primary: "#191919"
  secondary: "#FF9838"
  tertiary: "#FF4BC1"
typography:
  headline-display:
    fontFamily: WonkyChonk
    fontSize: 187px
    fontWeight: 400
    lineHeight: 0.8
  headline-lg:
    fontFamily: WonkyChonk
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0.01em
  headline-md:
    fontFamily: Rubik
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: Rubik
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.3
  body-lg:
    fontFamily: Rubik
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.63
  body-sm:
    fontFamily: Rubik
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
  label-lg:
    fontFamily: Rubik
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Rubik
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  label-sm:
    fontFamily: Rubik
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0.06em
  headline-display-mobile:
    fontFamily: WonkyChonk
    fontSize: 48px
    fontWeight: 400
    lineHeight: 0.85
  headline-md-mobile:
    fontFamily: Rubik
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
rounded:
  sm: 6px
  md: 8px
  lg: 18px
  full: 9999px
spacing:
  xs: 4px
  sm: 6px
  md: 14px
  lg: 20px
  xl: 64px
  gutter: 8px
  section: 64px
  container: 1024px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: 0px
    padding: 0px
    height: 80px
  button-secondary:
    backgroundColor: "{colors.on-surface-strong}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 0px
    height: 40px
  button-tertiary:
    backgroundColor: "{colors.on-surface-strong}"
    textColor: "{colors.surface-container-low}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 7px 14px
    height: 40px
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 10px 6px
  link:
    textColor: "#C9C9C9"
---

# Sentry Design System

## Overview

Sentry describes itself as: “Sentry is application monitoring for developers and their agents. Errors, traces, logs, session replays, profiles, and metrics share one trace ID, and Seer, Sentry's AI debugger, uses that context to find root causes and” The interface is light, built on **Mist (#EFEFEF)** with **Charcoal (#191919)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **WonkyChonk** and **Rubik**. Headlines run large; body text is 14px. The surface language is flat. Controls are pill-shaped.

Measured from [sentry.io](https://sentry.io/welcome/) on December 22, 2026 at 1440×900 and 390×844 from 402 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 9 roles.

- **Mist (#EFEFEF):** Page background, seen 6 times. Token `background`, CSS `--c-paper`.
- **Charcoal (#191919):** Primary text and headings, seen 111 times. Token `on-surface`, CSS `--card-foreground`.
- **Near Black (#000000):** Headings and emphasis, seen 8 times. Token `on-surface-strong`, CSS `--tw-mask-radial-from-color`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 2 times. Token `surface-container-low`, CSS `--card`.
- **Charcoal 45% (#19191973):** Translucent fill for cards and controls, seen 2 times. Token `overlay`.
- **Charcoal (#191919):** Primary buttons and calls to action, seen 129 times. Token `primary`, CSS `--card-foreground`.
- **Charcoal (#191919):** Text and icons on primary. Token `on-primary`.
- **Vivid Orange (#FF9838):** Accent on large areas. Token `secondary`.
- **Pink (#FF4BC1):** Accent in the header, seen 1 time. Token `tertiary`, CSS `--c-error`.

## Typography

**WonkyChonk** and **Rubik** share the interface. Fallback stack: `WonkyChonk-2b72b8f316f47852, Impact, Haettenschweiler, Arial Narrow Bold`. Other loaded fonts: WonkyChonk-2b72b8f316f47852, Rubik-09e0e609eb252f60.

- **headline-display:** WonkyChonk 187px at weight 400, line height 0.8 (48px on mobile). Page title (h1).
- **headline-lg:** WonkyChonk 32px at weight 400, line height 1, tracking 0.01em. Section headings (h2).
- **headline-md:** Rubik 30px at weight 700, line height 1.2 (24px on mobile). Sub-section headings.
- **body-md:** Rubik 14px at weight 400, line height 1.3. Body text.
- **body-lg:** Rubik 18px at weight 400, line height 1.63. Lead paragraphs.
- **body-sm:** Rubik 12px at weight 400, line height 1.4. Secondary and small text.
- **label-lg:** Rubik 16px at weight 400, line height 1.5. Large buttons and tabs.
- **label-md:** Rubik 14px at weight 500, line height 1.43. Buttons, navigation and labels.
- **label-sm:** Rubik 12px at weight 700, line height 1.5, tracking 0.06em. Small labels and badges.

## Layout

Spacing does not follow a strict grid: 46% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 6px, md 14px, lg 20px, xl 64px.
- **Sections:** 64px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1024px.

## Elevation & Depth

The design is flat: no shadows were measured. Hierarchy comes from tonal surface steps (#FFFFFF).

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 68 elements.
- **md (8px):** 12 elements.
- **sm (6px):** 4 elements.
- **lg (18px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“MARKETING MODE OFF ON”):** #191919 fill, #191919 text, 16px/400, 0px 18px 18px 0px radius, padding 0px.
- **button-secondary (“GET STARTED”):** #000000 fill, #000000 text, 14px/700, 999px radius, padding 0px.
- **button-tertiary (“VIEW MORE”):** #000000 fill, #FFFFFF text, 14px/500, 999px radius, padding 7px 14px.
- **button-ghost (“PLATFORM”):** transparent fill, #191919 text, 14px/500, padding 10px 6px.
- **link:** transparent fill, #C9C9C9 text, padding 0px.

## Do's and Don'ts

- Do use #EFEFEF for the page and lift surfaces in small steps: #FFFFFF.
- Do keep text in 2 levels: #191919, #000000.
- Do let contrast carry emphasis; primary actions use #191919 on #EFEFEF.
- Do reuse the measured spacing steps (6px, 14px, 20px).
- Do make buttons and chips fully rounded (9999px); most other elements use 8px corners.
- Don't add drop shadows for depth; use tonal surfaces.
- Don't introduce new font families beyond WonkyChonk and Rubik.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.15s, 0.3s, 0.2s. Longer ambient animations run 0.8s.

- **Easing:** `ease`, `cubic-bezier(0, 0, 0.2, 1)`, `cubic-bezier(0.34, 1.7, 0.5, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/sentry.io/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
