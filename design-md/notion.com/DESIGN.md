---
version: alpha
name: Notion
description: "Light interface measured from notion.com: Die Grotesk type with NotionInter, vivid blue accents, tonal surfaces and 8px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#0D0D0D"
  on-background: "#0D0D0D"
  on-surface-variant: "#1A1A1A"
  on-surface-muted: "#2C2C2B"
  on-surface-subtle: "#6F6E69"
  surface-container-low: "#F9F8F7"
  surface-container: "#F6F5F4"
  surface-container-high: "#E6E5E3"
  overlay: "#5C00A324"
  overlay-strong: "#006DD531"
  outline: "#0000001A"
  outline-variant: "#F0EFED"
  primary: "#097FE8"
  on-primary: "#000000"
  secondary: "#264A72"
typography:
  headline-display:
    fontFamily: Die Grotesk
    fontSize: 80px
    fontWeight: 500
    lineHeight: 1
  headline-lg:
    fontFamily: Die Grotesk
    fontSize: 54px
    fontWeight: 500
    lineHeight: 1.04
  headline-md:
    fontFamily: NotionInter
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: NotionInter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Die Grotesk
    fontSize: 14px
    fontWeight: 420
    lineHeight: 1.43
  caption:
    fontFamily: Die Grotesk
    fontSize: 13px
    fontWeight: 420
    lineHeight: 1.54
  label-md:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 450
    lineHeight: 1.5
  label-sm:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 550
    lineHeight: 1.43
  code:
    fontFamily: iA Writer Mono
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.67
    letterSpacing: -0.009em
  headline-display-mobile:
    fontFamily: Die Grotesk
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1
  headline-lg-mobile:
    fontFamily: Die Grotesk
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.23
rounded:
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 19px
  xl: 40px
  gutter: 8px
  section: 80px
components:
  button-outline:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 6px 23px
    height: 44px
  button-outline-hover:
    backgroundColor: "#DFDCD9"
  button-secondary:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.background}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 6px 23px
    height: 44px
  button-secondary-hover:
    backgroundColor: "#000000BF"
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 2px 12px
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: 10px
  link:
    textColor: "{colors.on-surface-variant}"
---

# Notion Design System

## Overview

Notion describes itself as: “Notion is where your company’s knowledge and context lives so your team and agents can get more done, faster.” The interface is light, built on **White (#FFFFFF)** with **Charcoal (#0D0D0D)** text, and **Vivid Blue (#097FE8)** as the main accent.

Type is set in **Die Grotesk** and **NotionInter**, with **iA Writer Mono** for code. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 8px.

Measured from [notion.com](https://www.notion.com/) on December 15, 2026 at 1440×900 and 390×844 from 443 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 15 roles.

- **White (#FFFFFF):** Page background, seen 36 times. Token `background`.
- **Charcoal (#0D0D0D):** Primary text and headings. Token `on-surface`.
- **Charcoal (#1A1A1A):** Secondary text, seen 8 times. Token `on-surface-variant`.
- **Graphite (#2C2C2B):** Muted text and metadata, seen 21 times. Token `on-surface-muted`.
- **Warm Slate (#6F6E69):** Subtle text and placeholders, seen 5 times. Token `on-surface-subtle`.
- **Snow (#F9F8F7):** Raised areas one step from the page, seen 10 times. Token `surface-container-low`.
- **Snow (#F6F5F4):** Cards and panels, seen 10 times. Token `surface-container`, CSS `--tatami-color-button-tertiary-background-hover`.
- **Mist (#E6E5E3):** Hover and pressed fills, seen 3 times. Token `surface-container-high`.
- **Dark Violet 14% (#5C00A324):** Translucent fill for cards and controls, seen 3 times. Token `overlay`.
- **Blue 19% (#006DD531):** Stronger translucent fill, seen 3 times. Token `overlay-strong`.
- **Near Black 10% (#0000001A):** Borders and dividers, seen 25 times. Token `outline`, CSS `--tatami-color-background-base-active`.
- **Mist (#F0EFED):** Secondary dividers, seen 15 times. Token `outline-variant`.
- **Vivid Blue (#097FE8):** Brand accent (CSS variable). Token `primary`.
- **Near Black (#000000):** Text and icons on primary. Token `on-primary`.
- **Dark Blue (#264A72):** Accent in text, fills and borders, seen 3 times. Token `secondary`.

## Typography

**Die Grotesk**, **NotionInter**, **system-ui** and **iA Writer Mono** (monospace) share the interface. Fallback stack: `Die Grotesk, Inter, -apple-system, BlinkMacSystemFont`. Other loaded fonts: Termoli.

- **headline-display:** Die Grotesk 80px at weight 500, line height 1 (40px on mobile). Page title (h1).
- **headline-lg:** Die Grotesk 54px at weight 500, line height 1.04 (26px on mobile). Section headings (h2).
- **headline-md:** NotionInter 20px at weight 400, line height 1.5. Sub-section headings.
- **body-md:** NotionInter 16px at weight 400, line height 1.5. Body text.
- **body-sm:** Die Grotesk 14px at weight 420, line height 1.43. Secondary and small text.
- **caption:** Die Grotesk 13px at weight 420, line height 1.54. Captions and fine print.
- **label-md:** system-ui 16px at weight 450, line height 1.5. Buttons, navigation and labels.
- **label-sm:** system-ui 14px at weight 550, line height 1.43. Small labels and badges.
- **code:** iA Writer Mono 12px at weight 400, line height 1.67, tracking -0.009em. Code and technical values.

## Layout

Spacing does not follow a strict grid: 56% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 12px, lg 19px, xl 40px.
- **Sections:** 80px vertical padding between major sections.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 374px, 600px, 768px, 839px, 840px, 1079px, 1080px, 1280px, 1440px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0.01) 0px 0.175px 1.041px 0px, rgba(0, 0, 0, 0.02) 0px 0.8px 2.925px 0px, rgba(0, 0, 0, 0.027) 0px 2.025px 7.847px 0px, rgba(0, 0, 0, 0.04) 0px 4px 18px 0px`

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **lg (8px):** 304 elements.
- **md (6px):** 140 elements.
- **full (9999px):** 132 elements.
- **xl (12px):** 68 elements.
- **sm (4px):** 32 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-outline (“Request a demo”):** #F6F5F4 fill, #000000 text, 16px/500, 9999.01px radius, padding 6px 23px.
- **button-outline-hover:** background #DFDCD9, text #000000 on hover.
- **button-secondary (“Get Notion free”):** #000000 fill, #FFFFFF text, 16px/500, 9999.01px radius, padding 6px 23px.
- **button-secondary-hover:** background #000000BF, text #FFFFFF on hover.
- **button-ghost (“Resources”):** transparent fill, #000000F2 text, 14px/420, 9999.01px radius, padding 2px 12px.
- **card:** #FFFFFF fill, #000000 text, 22px/400, 12px radius, padding 10px, border 1.65px solid #0000001A.
- **link:** transparent fill, #000000E5 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F9F8F7, #F6F5F4, #E6E5E3.
- Do keep text in 4 levels: #0D0D0D, #1A1A1A, #2C2C2B, #6F6E69.
- Do use #097FE8 as the brand accent: header, logo and key highlights.
- Do reuse the measured spacing steps (8px, 12px, 19px).
- Do use 8px corners on most elements; larger surfaces also use 6px, 12px and 4px.
- Don't introduce new font families beyond Die Grotesk, NotionInter, system-ui and iA Writer Mono.
- Don't use #097FE8 for large backgrounds or body text.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.2s, 0.15s, 0.18s, 0.02s. Longer ambient animations run 0.7s, 2.2s.

- **Easing:** `cubic-bezier(0.42, 0, 1, 1)`, `cubic-bezier(0, 0, 0.58, 1)`, `cubic-bezier(0.45, 0, 0.55, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/notion.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
