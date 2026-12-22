---
version: alpha
name: Intercom
description: "Light monochrome interface measured from intercom.com: Saans type with Serrif, tonal surfaces and 4px corners."
colors:
  background: "#FAF9F6"
  surface: "#FAF9F6"
  on-surface: "#000000"
  on-background: "#000000"
  on-surface-variant: "#111111"
  on-surface-muted: "#403F3F"
  on-surface-subtle: "#646462"
  surface-container-low: "#FFFFFF"
  surface-container: "#F1EEE9"
  surface-container-high: "#D3CEC6"
  overlay: "#11111133"
  overlay-strong: "#00000008"
  outline: "#D3CEC6"
  outline-variant: "#1111111A"
  primary: "#111111"
  on-primary: "#FFFFFF"
  secondary: "#0007CB"
  tertiary: "#FF5600"
typography:
  headline-display:
    fontFamily: Saans
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.037em
  headline-lg:
    fontFamily: Saans
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.033em
  headline-md:
    fontFamily: Saans
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.034em
  headline-sm:
    fontFamily: Saans
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.02em
  title-lg:
    fontFamily: Saans
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.01em
  body-md:
    fontFamily: Saans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.25
  body-lg:
    fontFamily: Serrif
    fontSize: 16px
    fontWeight: 300
    lineHeight: 1.4
    letterSpacing: -0.01em
  label-md:
    fontFamily: Saans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-sm:
    fontFamily: LLMedium
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.5
  code:
    fontFamily: SaansMono
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0.05em
  headline-display-mobile:
    fontFamily: Saans
    fontSize: 40px
    fontWeight: 400
    lineHeight: 0.95
    letterSpacing: -0.03em
  headline-lg-mobile:
    fontFamily: Saans
    fontSize: 30px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.032em
  title-lg-mobile:
    fontFamily: Saans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
rounded:
  sm: 2px
  md: 4px
  lg: 6px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 56px
  gutter: 16px
  section: 80px
  margin: 16px
  container: 1920px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px 12px
    height: 40px
  button-outline:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px 12px
    height: 40px
  button-ghost:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 4px 14px
    height: 40px
  input-field:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.on-surface}"
---

# Intercom Design System

## Overview

Intercom describes itself as: “Intercom is the only helpdesk with a natively integrated AI Agent, Fin, so every customer conversation improves the next one.” The interface is light, built on **Snow (#FAF9F6)** with **Near Black (#000000)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Saans** and **Serrif**, with **SaansMono** for code. Headlines run large with tight negative tracking; body text is 14px. Depth comes from soft drop shadows. Corners are mostly 4px.

Measured from [intercom.com](https://www.intercom.com/) on December 22, 2026 at 1440×900 and 390×844 from 420 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 16 roles.

- **Snow (#FAF9F6):** Page background, seen 7 times. Token `background`.
- **Near Black (#000000):** Primary text and headings, seen 48 times. Token `on-surface`, CSS `--tw-mask-bottom-from-color`.
- **Charcoal (#111111):** Secondary text, seen 45 times. Token `on-surface-variant`, CSS `--button-secondary-foreground`.
- **Graphite (#403F3F):** Muted text and metadata, seen 21 times. Token `on-surface-muted`.
- **Slate (#646462):** Subtle text and placeholders, seen 4 times. Token `on-surface-subtle`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 8 times. Token `surface-container-low`, CSS `--color-nav-control`.
- **Warm Mist (#F1EEE9):** Cards and panels, seen 2 times. Token `surface-container`.
- **Warm Silver (#D3CEC6):** Hover and pressed fills, seen 8 times. Token `surface-container-high`.
- **Charcoal 20% (#11111133):** Translucent fill for cards and controls, seen 12 times. Token `overlay`.
- **Near Black 3% (#00000008):** Stronger translucent fill, seen 2 times. Token `overlay-strong`.
- **Warm Silver (#D3CEC6):** Borders and dividers, seen 3 times. Token `outline`.
- **Charcoal 10% (#1111111A):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Charcoal (#111111):** Primary buttons and calls to action, seen 74 times. Token `primary`, CSS `--button-secondary-foreground`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Indigo (#0007CB):** Accent in text, fills and borders, seen 12 times. Token `secondary`.
- **Vivid Orange (#FF5600):** Accent in text, fills and borders, seen 7 times. Token `tertiary`, CSS `--color-fin`.

## Typography

**Saans**, **Serrif**, **LLMedium** and **SaansMono** (monospace) share the interface. Fallback stack: `Saans, Saans Fallback, Hiragino Kaku Gothic ProN, Hiragino Sans`.

- **headline-display:** Saans 64px at weight 400, line height 1, tracking -0.037em (40px on mobile). Page title (h1).
- **headline-lg:** Saans 48px at weight 400, line height 1, tracking -0.033em (30px on mobile). Section headings (h2).
- **headline-md:** Saans 28px at weight 400, line height 1.1, tracking -0.034em. Sub-section headings.
- **headline-sm:** Saans 24px at weight 400, line height 1, tracking -0.02em. Card and feature titles.
- **title-lg:** Saans 20px at weight 400, line height 1.2, tracking -0.01em (16px on mobile). Small titles.
- **body-md:** Saans 14px at weight 400, line height 1.25. Body text.
- **body-lg:** Serrif 16px at weight 300, line height 1.4, tracking -0.01em. Lead paragraphs.
- **label-md:** Saans 16px at weight 400, line height 1.5. Buttons, navigation and labels.
- **label-sm:** LLMedium 13px at weight 700, line height 1.5. Small labels and badges.
- **code:** SaansMono 12px at weight 400, line height 1, tracking 0.05em, uppercase. Code and technical values.

## Layout

Spacing is mostly on a 4px grid (89% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 24px, xl 56px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 16px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1920px.
- **Page margin:** 16px on each side of full-width sections.
- **Breakpoints:** 451px, 700px, 740px, 1140px, 1230px, 1370px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.75) 0px 9.841px 82.665px 0px`

## Shapes

Most elements use 4px corners. Measured radii, most used first:

- **md (4px):** 68 elements.
- **lg (6px):** 28 elements.
- **sm (2px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Start free trial”):** #111111 fill, #FFFFFF text, 14px/400, 4px radius, padding 0px 12px.
- **button-outline (“Fin AI Agent →”):** transparent fill, #000000 text, 14px/400, 4px radius, padding 0px 12px, border 1px solid #000000.
- **button-ghost (“View demo”):** transparent fill, #111111 text, 16px/400, 4px radius, padding 4px 14px, border 1px solid #111111.
- **input-field:** transparent fill, #000000 text, 16px/400, padding 0px.
- **link:** transparent fill, #000000 text, padding 0px.

## Do's and Don'ts

- Do use #FAF9F6 for the page and lift surfaces in small steps: #FFFFFF, #F1EEE9, #D3CEC6.
- Do keep text in 4 levels: #000000, #111111, #403F3F, #646462.
- Do let contrast carry emphasis; primary actions use #111111 on #FAF9F6.
- Do set headlines in Saans with tight tracking (-0.037em).
- Do reuse the measured spacing steps (8px, 16px, 24px).
- Do use 4px corners on most elements; larger surfaces also use 6px and 2px.
- Don't introduce new font families beyond Saans, Serrif, LLMedium and SaansMono.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.4s.

## Motion

Interface transitions are quick: 0.2s, 0.15s, 0.4s, 0.1s.

- **Easing:** `ease-out`, `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/intercom.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
