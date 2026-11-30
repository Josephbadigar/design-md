---
version: alpha
name: Uiverse
description: "Dark interface measured from uiverse.io: Montserrat type with Inter, indigo accents, tonal surfaces and 6px corners."
colors:
  background: "#080808"
  surface: "#080808"
  on-surface: "#9CA3AF"
  on-background: "#9CA3AF"
  on-surface-strong: "#F3F4F6"
  on-surface-variant: "#F2F2F2"
  on-surface-muted: "#D1D5DB"
  surface-container-low: "#000000"
  surface-container: "#111111"
  surface-container-high: "#212121"
  surface-container-highest: "#22272A"
  overlay: "#6366F133"
  outline: "#212121CC"
  primary: "#4F46E5"
  on-primary: "#F2F2F2"
  secondary: "#818CF8"
typography:
  headline-display:
    fontFamily: Montserrat
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.1
  headline-lg:
    fontFamily: Montserrat
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.11
  headline-md:
    fontFamily: Montserrat
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.2
  headline-sm:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.4
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.56
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.71
  label-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.5
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0.025em
  code:
    fontFamily: ui-monospace
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  headline-display-mobile:
    fontFamily: Montserrat
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.11
  headline-md-mobile:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.4
rounded:
  sm: 4px
  md: 6px
  lg: 8px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 20px
  xl: 40px
  gutter: 8px
  margin: 20px
  container: 2200px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: 12px
    padding: 6px 32px
    height: 56px
  button-primary-hover:
    backgroundColor: "#4338CA"
  button-secondary:
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 40px
  button-tertiary:
    textColor: "{colors.secondary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 40px
  input-field:
    backgroundColor: "{colors.on-surface-muted}"
    textColor: "{colors.background}"
    typography: "{typography.body-md}"
    rounded: 12px
    padding: 16px 8px 16px 48px
  card:
    backgroundColor: "{colors.surface-container-high}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 0px
  link:
    textColor: "{colors.on-surface-variant}"
---

# Uiverse Design System

## Overview

Uiverse describes itself as: “Community-made library of free and customizable UI elements made with CSS or Tailwind. It's all free to copy and use in your projects. Uiverse can save you many hours spent on building & customizing UI components for you” The interface is dark, built on **Near Black (#080808)** with **Blue (#9CA3AF)** text, and **Indigo (#4F46E5)** as the main accent.

Type is set in **Montserrat** and **Inter**, with **ui-monospace** for code. Headlines run large; body text is 16px. Depth comes from soft drop shadows. Corners are mostly 6px.

Measured from [uiverse.io](https://uiverse.io/) on November 29, 2026 at 1440×900 and 390×844 from 435 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles, plus gradient stops #6366F1, #E879F9, #D946EF.

- **Near Black (#080808):** Page background, seen 2 times. Token `background`, CSS `--tw-ring-offset-color`.
- **Blue (#9CA3AF):** Primary text and headings, seen 60 times. Token `on-surface`.
- **Snow (#F3F4F6):** Headings and emphasis, seen 8 times. Token `on-surface-strong`.
- **Mist (#F2F2F2):** Secondary text, seen 47 times. Token `on-surface-variant`.
- **Cool Silver (#D1D5DB):** Muted text and metadata, seen 53 times. Token `on-surface-muted`.
- **Near Black (#000000):** Raised areas one step from the page, seen 22 times. Token `surface-container-low`.
- **Charcoal (#111111):** Cards and panels, seen 33 times. Token `surface-container`, CSS `--darker`.
- **Charcoal (#212121):** Hover and pressed fills, seen 31 times. Token `surface-container-high`.
- **Cool Graphite (#22272A):** Highest raised elements, seen 3 times. Token `surface-container-highest`.
- **Indigo 20% (#6366F133):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Charcoal 80% (#212121CC):** Borders and dividers, seen 3 times. Token `outline`.
- **Indigo (#4F46E5):** Primary buttons and calls to action, seen 2 times. Token `primary`.
- **Mist (#F2F2F2):** Text and icons on primary. Token `on-primary`.
- **Light Indigo (#818CF8):** Accent in text, fills and borders, seen 35 times. Token `secondary`.

## Typography

**Montserrat**, **Inter** and **ui-monospace** (monospace) share the interface. Fallback stack: `Montserrat, ui-sans-serif, system-ui, sans-serif`.

- **headline-display:** Montserrat 72px at weight 700, line height 1.1 (36px on mobile). Page title (h1).
- **headline-lg:** Montserrat 36px at weight 700, line height 1.11. Section headings (h2).
- **headline-md:** Montserrat 30px at weight 700, line height 1.2 (20px on mobile). Sub-section headings.
- **headline-sm:** Montserrat 20px at weight 700, line height 1.4. Card and feature titles.
- **body-md:** Inter 16px at weight 400, line height 1.5. Body text.
- **body-lg:** Inter 18px at weight 400, line height 1.56. Lead paragraphs.
- **body-sm:** Inter 14px at weight 400, line height 1.71. Secondary and small text.
- **label-lg:** Inter 16px at weight 600, line height 1.5. Large buttons and tabs.
- **label-md:** Inter 15px at weight 600, line height 1.5. Buttons, navigation and labels.
- **label-sm:** Inter 14px at weight 500, line height 1.43, tracking 0.025em. Small labels and badges.
- **code:** ui-monospace 14px at weight 400, line height 1.43. Code and technical values.

## Layout

Spacing follows a 4px grid: 96% of measured gaps and paddings are multiples of 4px.

- **Scale:** xs 4px, sm 8px, md 12px, lg 20px, xl 40px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Container:** content is capped at 2200px.
- **Page margin:** 20px on each side of full-width sections.
- **Breakpoints:** 320px, 450px, 480px, 500px, 640px, 700px, 720px, 768px, 900px, 1024px, 1280px, 1500px, 1536px, 1650px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`

## Shapes

Most elements use 6px corners. Measured radii, most used first:

- **md (6px):** 268 elements.
- **lg (8px):** 256 elements.
- **sm (4px):** 100 elements.
- **full (9999px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Search”):** #4F46E5 fill, #F2F2F2 text, 16px/600, 12px radius, padding 6px 32px.
- **button-primary-hover:** background #4338CA, text #F2F2F2 on hover.
- **button-secondary (“button”):** transparent fill, #D1D5DB text, 16px/400, 6px radius, padding 8px 12px.
- **button-tertiary (“card”):** transparent fill, #818CF8 text, 16px/400, 6px radius, padding 8px 12px.
- **input-field (“Search for components, styles, c”):** #D1D5DB fill, #080808 text, 16px/400, 12px radius, padding 16px 8px 16px 48px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`.
- **card:** #212121 fill, #F2F2F2 text, 16px/400, 8px radius, padding 0px.
- **link:** transparent fill, #F2F2F2 text, padding 0px.

## Do's and Don'ts

- Do use #080808 for the page and lift surfaces in small steps: #000000, #111111, #212121, #22272A.
- Do keep text in 4 levels: #9CA3AF, #F3F4F6, #F2F2F2, #D1D5DB.
- Do reserve #4F46E5 for primary actions and key highlights.
- Do keep spacing on the 4px grid.
- Do use 6px corners on most elements; larger surfaces also use 8px and 4px.
- Don't introduce new font families beyond Montserrat, Inter and ui-monospace.
- Don't use #4F46E5 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.3s, 0.15s, 0.2s. Longer ambient animations run 1s.

- **Easing:** `ease`, `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/uiverse.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
