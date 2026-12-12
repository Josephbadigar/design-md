---
version: alpha
name: Ramp
description: "Light interface measured from ramp.com: Lausanne type with system-ui, vivid yellow accents, tonal surfaces and 6px corners."
colors:
  background: "#F4F2F0"
  surface: "#F4F2F0"
  on-surface: "#0C0A08"
  on-background: "#0C0A08"
  on-surface-variant: "#1A1919"
  on-surface-muted: "#1C1B17"
  on-surface-subtle: "#696765"
  surface-container-low: "#F9F8F5"
  surface-container: "#FFFFFF"
  surface-container-high: "#D7D4CE"
  surface-container-highest: "#D2CECB"
  overlay: "#FFFFFF0D"
  overlay-strong: "#54524D59"
  outline: "#1A19191A"
  outline-variant: "#D2CECB"
  primary: "#E4F222"
  on-primary: "#000000"
  secondary: "#395F97"
  tertiary: "#5683D2"
typography:
  headline-display:
    fontFamily: Lausanne
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: Lausanne
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.04
  headline-md:
    fontFamily: Lausanne
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.05
  headline-sm:
    fontFamily: Lausanne
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.14
  title-lg:
    fontFamily: Lausanne
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.17
  body-md:
    fontFamily: Lausanne
    fontSize: 15.5px
    fontWeight: 400
    lineHeight: 0.68
  body-lg:
    fontFamily: Lausanne
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.01em
  body-sm:
    fontFamily: Lausanne
    fontSize: 12.5px
    fontWeight: 350
    lineHeight: 1.2
  caption:
    fontFamily: system-ui
    fontSize: 8px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: -0.013em
  label-md:
    fontFamily: Lausanne
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.38
  label-sm:
    fontFamily: Lausanne
    fontSize: 13.5px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  code:
    fontFamily: IBM Plex Mono
    fontSize: 16px
    fontWeight: 500
    letterSpacing: -0.016em
  headline-display-mobile:
    fontFamily: Lausanne
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.05
  headline-sm-mobile:
    fontFamily: Lausanne
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.18
  title-lg-mobile:
    fontFamily: Lausanne
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.2
rounded:
  sm: 4px
  md: 6px
  lg: 8px
  xl: 10px
spacing:
  base: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 24px
  section: 80px
  margin: 24px
  container: 1440px
components:
  button-outline:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: 12px 16px
    height: 34px
  button-secondary:
    backgroundColor: "{colors.on-surface-variant}"
    textColor: "{colors.surface-container}"
    rounded: "{rounded.md}"
    padding: 12px 16px
    height: 34px
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 16px
    height: 43px
  card:
    backgroundColor: "{colors.surface-container-high}"
    typography: "{typography.label-md}"
    rounded: 0px
    padding: 0px
  link:
    textColor: "{colors.on-surface-subtle}"
---

# Ramp Design System

## Overview

Ramp describes itself as: “Make expense management easy with Ramp's spend management platform. Combine global corporate cards, travel, expenses and accounts payable to automate finance operations and improve efficiency.” The interface is light, built on **Mist (#F4F2F0)** with **Near Black (#0C0A08)** text, and **Vivid Yellow (#E4F222)** as the main accent.

Type is set in **Lausanne** and **system-ui**, with **IBM Plex Mono** for code. Headlines run large; body text is 15.5px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 6px.

Measured from [ramp.com](https://ramp.com/) on December 12, 2026 at 1440×900 and 390×844 from 452 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 17 roles.

- **Mist (#F4F2F0):** Page background, seen 2 times. Token `background`.
- **Near Black (#0C0A08):** Primary text and headings, seen 38 times. Token `on-surface`.
- **Charcoal (#1A1919):** Secondary text, seen 11 times. Token `on-surface-variant`.
- **Charcoal (#1C1B17):** Muted text and metadata, seen 35 times. Token `on-surface-muted`.
- **Slate (#696765):** Subtle text and placeholders, seen 20 times. Token `on-surface-subtle`.
- **Snow (#F9F8F5):** Raised areas one step from the page, seen 17 times. Token `surface-container-low`.
- **White (#FFFFFF):** Cards and panels, seen 7 times. Token `surface-container`.
- **Warm Silver (#D7D4CE):** Hover and pressed fills, seen 7 times. Token `surface-container-high`.
- **Warm Silver (#D2CECB):** Highest raised elements, seen 1 time. Token `surface-container-highest`.
- **White 5% (#FFFFFF0D):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Warm Slate 35% (#54524D59):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **Charcoal 10% (#1A19191A):** Borders and dividers, seen 2 times. Token `outline`.
- **Warm Silver (#D2CECB):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Vivid Yellow (#E4F222):** Primary buttons and calls to action, seen 5 times. Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Blue (#395F97):** Accent in text, fills and borders, seen 43 times. Token `secondary`.
- **Blue (#5683D2):** Accent, seen 7 times. Token `tertiary`.

## Typography

**Lausanne**, **system-ui** and **IBM Plex Mono** (monospace) share the interface. Fallback stack: `Lausanne, Arial, sans-serif`. Other loaded fonts: Material Icons, Material Icons Outlined.

- **headline-display:** Lausanne 64px at weight 400, line height 1 (40px on mobile). Page title (h1).
- **headline-lg:** Lausanne 48px at weight 400, line height 1.04. Section headings (h2).
- **headline-md:** Lausanne 40px at weight 400, line height 1.05. Sub-section headings.
- **headline-sm:** Lausanne 28px at weight 400, line height 1.14 (22px on mobile). Card and feature titles.
- **title-lg:** Lausanne 24px at weight 400, line height 1.17 (20px on mobile). Small titles.
- **body-md:** Lausanne 15.5px at weight 400, line height 0.68. Body text.
- **body-lg:** Lausanne 17px at weight 400, line height 1.05, tracking -0.01em. Lead paragraphs.
- **body-sm:** Lausanne 12.5px at weight 350, line height 1.2. Secondary and small text.
- **caption:** system-ui 8px at weight 400, line height 1.25, tracking -0.013em. Captions and fine print.
- **label-md:** Lausanne 16px at weight 400, line height 1.38. Buttons, navigation and labels.
- **label-sm:** Lausanne 13.5px at weight 700, line height 1.05, tracking -0.02em. Small labels and badges.
- **code:** IBM Plex Mono 16px at weight 500, tracking -0.016em, uppercase. Code and technical values.

## Layout

Spacing follows a 4px grid: 98% of measured gaps and paddings are multiples of 4px.

- **Scale:** sm 8px, md 16px, lg 24px, xl 40px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 24px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 1440px.
- **Page margin:** 24px on each side of full-width sections.
- **Breakpoints:** 374px, 380px, 480px, 600px, 601px, 701px, 768px, 992px, 1100px, 1280px, 1360px, 1440px.

## Elevation & Depth

Depth comes mostly from hairline rings and inset highlights on tonal surfaces (#F9F8F5 → #FFFFFF → #D7D4CE → #D2CECB):

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(255, 255, 255, 0.6) 0px 0px 2px 0px inset`

A few raised panels add a soft drop shadow: `rgba(0, 0, 0, 0.02) 0px 34.691px 7.303px 0px, rgba(0, 0, 0, 0.08) 0px 20.084px 5.478px 0px, rgba(0, 0, 0, 0.13) 0px 9.129px 4.565px 0px, rgba(0, 0, 0, 0.15) 0px 1.826px 2.739px 0px`.

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **md (6px):** 60 elements.
- **xl (10px):** 16 elements.
- **lg (8px):** 8 elements.
- **sm (4px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“See a demo”):** #E4F222 fill, #0C0A08 text, 14px/400, 6px radius, padding 12px 16px.
- **button-secondary (“Get started”):** #1A1919 fill, #FFFFFF text, 14px/400, 6px radius, padding 12px 16px.
- **button-ghost (“View the demo”):** #F4F2F0 fill, #0C0A08 text, 16px/400, 6px radius, padding 16px.
- **card:** #D7D4CE fill, 16px/400, padding 0px.
- **link:** transparent fill, #0C0A0899 text, padding 0px.

## Do's and Don'ts

- Do use #F4F2F0 for the page and lift surfaces in small steps: #F9F8F5, #FFFFFF, #D7D4CE, #D2CECB.
- Do keep text in 4 levels: #0C0A08, #1A1919, #1C1B17, #696765.
- Do reserve #E4F222 for primary actions and key highlights.
- Do keep spacing on the 4px grid.
- Do use 6px corners on most elements; larger surfaces also use 10px, 8px and 4px.
- Don't use heavy drop shadows; keep depth to hairline rings and tonal surfaces.
- Don't introduce new font families beyond Lausanne, system-ui and IBM Plex Mono.
- Don't use #E4F222 for large backgrounds or body text.
- Don't make interface transitions slower than 0.35s.

## Motion

Interface transitions are quick: 0.3s, 0.35s, 0.24s, 0.25s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `ease`, `cubic-bezier(0.45, 0.05, 0.55, 0.95)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/ramp.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
