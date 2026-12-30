---
version: alpha
name: GitBook
description: "Light monochrome interface measured from gitbook.com: General Sans Variable Variable Bold type with Aeonik Regular, tonal surfaces and 10px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#1C1917"
  on-background: "#1C1917"
  on-surface-variant: "#57534D"
  on-surface-muted: "#79716B"
  surface-container-low: "#FAFAF9"
  surface-container: "#F5F4F2"
  surface-container-high: "#EFEEED"
  overlay: "#FFFFFF29"
  outline: "#EFEEED"
  outline-variant: "#B8B2AA"
  primary: "#1C1917"
  on-primary: "#FFFFFF"
  secondary: "#FE551B"
  tertiary: "#5FBA93"
  success: "#1D7253"
typography:
  headline-display:
    fontFamily: General Sans Variable Variable Bold
    fontSize: 60px
    fontWeight: 700
    lineHeight: 0.96
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: General Sans Variable Variable Bold
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: -0.02em
  headline-md:
    fontFamily: General Sans Variable Variable Bold
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: General Sans Variable Variable Bold
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
  title-lg:
    fontFamily: General Sans Variable Variable Bold
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.02em
  body-md:
    fontFamily: Aeonik Regular
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.2
  label-lg:
    fontFamily: General Sans
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: General Sans Variable Variable Bold
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.6
  label-sm:
    fontFamily: General Sans
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.23
    letterSpacing: -0.005em
  code:
    fontFamily: Geist Mono
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.02em
  headline-display-mobile:
    fontFamily: General Sans Variable Variable Bold
    fontSize: 40px
    fontWeight: 700
    lineHeight: 0.96
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: General Sans Variable Variable Bold
    fontSize: 25px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline-md-mobile:
    fontFamily: General Sans Variable Variable Bold
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
rounded:
  sm: 4px
  md: 10px
  lg: 99px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 24px
  xl: 40px
  gutter: 10px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: 10px 14px 12px 14px
    height: 38px
  button-primary-hover:
    backgroundColor: "#1C1917CC"
  button-outline:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: 10px 14px 12px 14px
    height: 38px
  button-outline-hover:
    backgroundColor: "#E0E0E0"
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "#656973"
    typography: "{typography.body-lg}"
    rounded: 100px
    padding: 12px 16px
    height: 46px
  link:
    textColor: "{colors.primary}"
---

# GitBook Design System

## Overview

GitBook describes itself as: “GitBook is the documentation platform built for humans and AI. Built-in MCP connects your docs to AI agents, while GitBook Agent keeps them accurate.” The interface is light, built on **White (#FFFFFF)** with **Charcoal (#1C1917)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **General Sans Variable Variable Bold** and **Aeonik Regular**, with **Geist Mono** for code. Headlines run large with tight negative tracking; body text is 15px. Depth comes from soft drop shadows. Corners are mostly 10px.

Measured from [gitbook.com](https://www.gitbook.com/) on December 30, 2026 at 1440×900 and 390×844 from 336 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 15 roles.

- **White (#FFFFFF):** Page background, seen 5 times. Token `background`, CSS `--gitbook-widget-background-solid`.
- **Charcoal (#1C1917):** Primary text and headings, seen 43 times. Token `on-surface`.
- **Warm Slate (#57534D):** Secondary text, seen 11 times. Token `on-surface-variant`.
- **Warm Slate (#79716B):** Muted text and metadata, seen 9 times. Token `on-surface-muted`.
- **Snow (#FAFAF9):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Mist (#F5F4F2):** Cards and panels, seen 2 times. Token `surface-container`.
- **Mist (#EFEEED):** Hover and pressed fills, seen 3 times. Token `surface-container-high`.
- **White 16% (#FFFFFF29):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Mist (#EFEEED):** Borders and dividers, seen 4 times. Token `outline`.
- **Warm Gray (#B8B2AA):** Secondary dividers, seen 3 times. Token `outline-variant`.
- **Charcoal (#1C1917):** Primary buttons and calls to action, seen 77 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.
- **Vivid Orange (#FE551B):** Accent in text, fills and borders, seen 11 times. Token `secondary`.
- **Teal (#5FBA93):** Accent in text, fills and borders, seen 3 times. Token `tertiary`.
- **Dark Teal (#1D7253):** Success and positive states, seen 1 time. Token `success`.

## Typography

**General Sans Variable Variable Bold**, **Aeonik Regular**, **Inter**, **General Sans** and **Geist Mono** (monospace) share the interface. Fallback stack: `General Sans Variable Variable Bold, General Sans Variable Variable Bold Placeholder, sans-serif`.

- **headline-display:** General Sans Variable Variable Bold 60px at weight 700, line height 0.96, tracking -0.02em (40px on mobile). Page title (h1).
- **headline-lg:** General Sans Variable Variable Bold 38px at weight 700, line height 1, tracking -0.02em (25px on mobile). Section headings (h2).
- **headline-md:** General Sans Variable Variable Bold 32px at weight 700, line height 1.2, tracking -0.02em (20px on mobile). Sub-section headings.
- **headline-sm:** General Sans Variable Variable Bold 24px at weight 700, line height 1.2, tracking -0.02em. Card and feature titles.
- **title-lg:** General Sans Variable Variable Bold 20px at weight 700, line height 1.3, tracking -0.02em. Small titles.
- **body-md:** Aeonik Regular 15px at weight 400, line height 1. Body text.
- **body-lg:** Inter 16px at weight 400, line height 1.2. Lead paragraphs.
- **label-lg:** General Sans 16px at weight 500, line height 1.5. Large buttons and tabs.
- **label-md:** General Sans Variable Variable Bold 14px at weight 700, line height 1.6. Buttons, navigation and labels.
- **label-sm:** General Sans 13px at weight 500, line height 1.23, tracking -0.005em. Small labels and badges.
- **code:** Geist Mono 14px at weight 600, line height 1.3, tracking -0.02em. Code and technical values.

## Layout

Spacing does not follow a strict grid: 65% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 4px, sm 8px, md 10px, lg 24px, xl 40px.
- **Gaps:** 10px is the most common gap in flex and grid layouts.
- **Breakpoints:** 809px, 809.98px, 810px, 1199px, 1199.98px, 1200px, 1599px, 1599.98px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgb(209, 205, 203) 0px 2px 0px 0px`

## Shapes

Most elements use 10px corners. Measured radii, most used first:

- **md (10px):** 180 elements.
- **lg (99px):** 68 elements.
- **full (9999px):** 68 elements.
- **sm (4px):** 40 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Start for free”):** #1C1917 fill, #FFFFFF text, 12px/400, 99px radius, padding 10px 14px 12px 14px.
- **button-primary-hover:** background #1C1917CC, text #FFFFFF on hover.
- **button-outline (“Get a demo”):** #EFEEED fill, #1C1917 text, 12px/400, 99px radius, padding 10px 14px 12px 14px.
- **button-outline-hover:** background #E0E0E0, text #1C1917 on hover.
- **button-ghost (“Ask”):** #FFFFFFE6 fill, #656973 text, 16px/400, 100px radius, padding 12px 16px, border 1px solid #E5E5E5, shadow `rgba(0, 0, 0, 0.05) 0px 1px 3px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px -1px`.
- **link:** transparent fill, #1C1917 text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #FAFAF9, #F5F4F2, #EFEEED.
- Do keep text in 3 levels: #1C1917, #57534D, #79716B.
- Do let contrast carry emphasis; primary actions use #1C1917 on #FFFFFF.
- Do set headlines in General Sans Variable Variable Bold with tight tracking (-0.02em).
- Do reuse the measured spacing steps (8px, 10px, 24px).
- Do use 10px corners on most elements; larger surfaces also use 99px and 4px.
- Don't introduce new font families beyond General Sans Variable Variable Bold, Aeonik Regular, Inter, General Sans and Geist Mono.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.2s.

## Motion

Interface transitions are quick: 0.18s, 0.2s, 0.16s. Longer ambient animations run 26.4s, 17.6s.

- **Easing:** `ease`, `ease-in-out`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/gitbook.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
