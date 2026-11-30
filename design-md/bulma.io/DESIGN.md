---
version: alpha
name: Bulma
description: "Light interface measured from bulma.io: Inter type, teal accents, tonal surfaces and 12px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#404654"
  on-background: "#404654"
  on-surface-strong: "#2E333D"
  on-surface-variant: "#69748C"
  surface-container-low: "#F9FAFB"
  surface-container: "#F3F4F6"
  surface-container-high: "#EFF0EB"
  surface-container-highest: "#EBEDFF"
  outline: "#D6D9E0"
  primary: "#00D1B2"
  on-primary: "#001F1A"
  inverse-surface: "#14161A"
  secondary: "#4258FF"
  tertiary: "#79B8FF"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 800
    lineHeight: 1.13
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: 800
    lineHeight: 1.13
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  headline-display-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: 800
    lineHeight: 1.13
rounded:
  xs: 6px
  sm: 8px
  md: 10px
  lg: 12px
  xl: 14px
spacing:
  xs: 2px
  sm: 8px
  md: 16px
  lg: 22.5px
  xl: 48px
  gutter: 8px
  margin: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    padding: 8px 16px
    height: 40px
  button-secondary:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 2px
    height: 90px
  button-tertiary:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 2px
    height: 90px
  input-field:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "#EBECF0"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    padding: 7px 11px
  card:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 22.5px
  link:
    textColor: "{colors.secondary}"
---

# Bulma Design System

## Overview

Bulma describes itself as: “Bulma is a free, open source CSS framework based on Flexbox and built with Sass. It's 100% responsive, fully modular, and available for free.” The interface is light, built on **White (#FFFFFF)** with **Dark Blue (#404654)** text, and **Teal (#00D1B2)** as the main accent.

Type is set in **Inter**. Headlines run large; body text is 18px. Depth comes from soft drop shadows. Corners are mostly 12px.

Measured from [bulma.io](https://bulma.io/) on November 29, 2026 at 1440×900 and 390×844 from 412 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles, plus gradient stops #DE4B4B, #E6733D, #E5B530, #5FAE45.

- **White (#FFFFFF):** Page background, seen 12 times. Token `background`, CSS `--bulma-info-100`.
- **Dark Blue (#404654):** Primary text and headings, seen 27 times. Token `on-surface`.
- **Cool Graphite (#2E333D):** Headings and emphasis, seen 21 times. Token `on-surface-strong`.
- **Blue (#69748C):** Secondary text, seen 29 times. Token `on-surface-variant`.
- **Snow (#F9FAFB):** Raised areas one step from the page, seen 27 times. Token `surface-container-low`.
- **Snow (#F3F4F6):** Cards and panels, seen 1 time. Token `surface-container`.
- **Mist (#EFF0EB):** Hover and pressed fills, seen 2 times. Token `surface-container-high`.
- **Pale Indigo (#EBEDFF):** Highest raised elements, seen 1 time. Token `surface-container-highest`.
- **Cool Silver (#D6D9E0):** Borders and dividers, seen 3 times. Token `outline`.
- **Teal (#00D1B2):** Primary buttons and calls to action, seen 3 times. Token `primary`.
- **Deep Teal (#001F1A):** Text and icons on primary. Token `on-primary`.
- **Cool Charcoal (#14161A):** High-contrast fills, seen 3 times. Token `inverse-surface`.
- **Indigo (#4258FF):** Links and interactive text, seen 27 times. Token `secondary`.
- **Light Blue (#79B8FF):** Accent in text, fills and borders, seen 12 times. Token `tertiary`.

## Typography

**Inter** carries the whole interface. Fallback stack: `Inter, SF Pro, Segoe UI, Roboto`. Other loaded fonts: Font Awesome 6 Brands, Font Awesome 6 Free.

- **headline-display:** Inter 48px at weight 800, line height 1.13 (40px on mobile). Page title (h1).
- **headline-lg:** Inter 32px at weight 800, line height 1.13. Section headings (h2).
- **headline-md:** Inter 24px at weight 400, line height 1.5. Sub-section headings.
- **body-md:** Inter 18px at weight 400, line height 1.5. Body text.
- **body-lg:** Inter 20px at weight 400, line height 1.5. Lead paragraphs.
- **body-sm:** Inter 16px at weight 400, line height 1.4. Secondary and small text.
- **label-md:** Inter 16px at weight 400, line height 1.5. Buttons, navigation and labels.

## Layout

Spacing does not follow a strict grid: 38% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 8px, md 16px, lg 22.5px, xl 48px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Page margin:** 32px on each side of full-width sections.
- **Breakpoints:** 768px, 769px, 999px, 1000px, 1023px, 1024px, 1150px, 1215px, 1216px, 1300px, 1407px, 1408px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(51, 51, 51, 0.05) 0px 1.25px 2.5px 0px, rgba(51, 51, 51, 0.05) 0px 2.5px 5px 0px`
- `rgba(241, 70, 104, 0.1) 0px 8px 16px 0px, rgba(241, 70, 104, 0.1) 0px 16px 32px 0px`
- `rgba(70, 127, 241, 0.1) 0px 8px 16px 0px, rgba(70, 127, 241, 0.1) 0px 16px 32px 0px`

Hairline rings and inset highlights also appear: `rgba(9, 10, 12, 0.05) 0px 1px 2px 0px inset`.

## Shapes

Most elements use 12px corners. Measured radii, most used first:

- **lg (12px):** 124 elements.
- **sm (8px):** 48 elements.
- **xs (6px):** 36 elements.
- **xl (14px):** 16 elements.
- **md (10px):** 8 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Download”):** #00D1B2 fill, #001F1A text, 16px/500, 6px radius, padding 8px 16px, shadow `rgba(51, 51, 51, 0) 0px 1px 2px 0px, rgba(51, 51, 51, 0) 0px 2px 4px 0px`.
- **button-secondary (“Easy Download. Customize. Done.”):** #FFFFFF fill, #2E333D text, 16px/400, 12px radius, padding 2px, shadow `rgba(70, 241, 184, 0.1) 0px 8px 16px 0px, rgba(70, 241, 184, 0.1) 0px 16px 32px 0px`.
- **button-tertiary (“Free Open Source on GitHub”):** #FFFFFF fill, #2E333D text, 16px/400, 12px radius, padding 2px, shadow `rgba(162, 150, 152, 0.1) 0px 8px 16px 0px, rgba(162, 150, 152, 0.1) 0px 16px 32px 0px`.
- **input-field (“Your Name”):** #14161A fill, #EBECF0 text, 16px/400, 6px radius, padding 7px 11px, border 1px solid #353A46, shadow `rgba(9, 10, 12, 0.05) 0px 1px 2px 0px inset`.
- **card:** #F9FAFB fill, #404654 text, 18px/400, 12px radius, padding 22.5px.
- **link:** transparent fill, #4258FF text, padding 0px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #F9FAFB, #F3F4F6, #EFF0EB, #EBEDFF.
- Do keep text in 3 levels: #404654, #2E333D, #69748C.
- Do reserve #00D1B2 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 22.5px).
- Do use 12px corners on most elements; larger surfaces also use 8px, 6px and 14px.
- Don't introduce new font families beyond Inter.
- Don't use #00D1B2 for large backgrounds or body text.
- Don't make interface transitions slower than 0.5s.

## Motion

Interface transitions are quick: 0.294s, 0.5s, 0.05s, 0.3s. Longer ambient animations run 1s.

- **Easing:** `ease`, `cubic-bezier(0, 0, 0, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/bulma.io/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
