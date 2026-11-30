---
version: alpha
name: Remix Icon
description: "Light interface measured from remixicon.com: OpenSans type, deep blue accents, tonal surfaces and 8px corners."
colors:
  background: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#1A2947"
  on-background: "#1A2947"
  on-surface-variant: "#5D667A"
  on-surface-muted: "#AFB7C7"
  surface-container-low: "#EBEFF7"
  surface-container: "#E1E6F0"
  surface-container-high: "#BCC1CC"
  outline: "#E1E6F0"
  primary: "#1A2947"
  on-primary: "#FFFFFF"
typography:
  headline-display:
    fontFamily: OpenSans
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: OpenSans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: OpenSans
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.15
  label-md:
    fontFamily: OpenSans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.15
  headline-display-mobile:
    fontFamily: OpenSans
    fontSize: 20px
    fontWeight: 400
    lineHeight: 2.7
rounded:
  sm: 6px
  md: 8px
  lg: 30px
spacing:
  xs: 2px
  sm: 8px
  md: 12px
  lg: 20px
components:
  button-ghost:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 0px 16px
  input-field:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: 0px
    padding: 1px 2px 1px 16px
---

# Remix Icon Design System

## Overview

Remix Icon describes itself as: “Remix Icon is a set of open source neutral style system symbols elaborately crafted for designers and developers. All of the icons are free to use for both personal and commercial.” The interface is light, built on **White (#FFFFFF)** with **Deep Blue (#1A2947)** text, and **Deep Blue (#1A2947)** as the main accent.

Type is set in **OpenSans**. Headlines run large; body text is 16px. Depth comes from hairline borders and inset highlights rather than drop shadows. Corners are mostly 8px.

Measured from [remixicon.com](https://remixicon.com/) on November 29, 2026 at 1440×900 and 390×844 from 149 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 10 roles.

- **White (#FFFFFF):** Page background, seen 4 times. Token `background`.
- **Deep Blue (#1A2947):** Primary text and headings, seen 46 times. Token `on-surface`.
- **Blue (#5D667A):** Secondary text, seen 3 times. Token `on-surface-variant`.
- **Light Blue (#AFB7C7):** Muted text and metadata, seen 88 times. Token `on-surface-muted`.
- **Cool Mist (#EBEFF7):** Raised areas one step from the page, seen 1 time. Token `surface-container-low`.
- **Cool Mist (#E1E6F0):** Cards and panels, seen 1 time. Token `surface-container`.
- **Cool Silver (#BCC1CC):** Hover and pressed fills, seen 2 times. Token `surface-container-high`.
- **Cool Mist (#E1E6F0):** Borders and dividers, seen 2 times. Token `outline`.
- **Deep Blue (#1A2947):** Primary actions (the main text color; the palette is monochrome), seen 46 times. Token `primary`.
- **White (#FFFFFF):** Text and icons on primary. Token `on-primary`.

## Typography

**OpenSans** carries the whole interface. Fallback stack: `OpenSans, PingFang SC, Arial, Helvetica Neue`. Other loaded fonts: remixicon, rd-icon.

- **headline-display:** OpenSans 36px at weight 400, line height 1.5 (20px on mobile). Page title (h1).
- **body-md:** OpenSans 16px at weight 400, line height 1.5. Body text.
- **body-lg:** OpenSans 18px at weight 600, line height 1.15. Lead paragraphs.
- **label-md:** OpenSans 14px at weight 400, line height 1.15. Buttons, navigation and labels.

## Layout

Spacing is mostly on a 4px grid (90% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 2px, sm 8px, md 12px, lg 20px.
- **Breakpoints:** 425px, 768px, 1000px, 1160px, 1200px.

## Elevation & Depth

The design avoids drop shadows. Layers are separated by tonal surface steps (#EBEFF7 → #E1E6F0 → #BCC1CC) and hairline rings:

- `rgba(255, 255, 255, 0.5) 1px 1px 0.5px 0px inset, rgba(255, 255, 255, 0.5) -0.5px -1px 0.5px 0.5px inset`

## Shapes

Most elements use 8px corners. Measured radii, most used first:

- **md (8px):** 48 elements.
- **lg (30px):** 12 elements.
- **sm (6px):** 4 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-ghost (“Request”):** transparent fill, #1A2947 text, 16px/400, 8px radius, padding 0px 16px.
- **input-field (“Search 3229 Icons”):** #FFFFFF fill, #1A2947 text, 16px/400, padding 1px 2px 1px 16px.

## Do's and Don'ts

- Do use #FFFFFF for the page and lift surfaces in small steps: #EBEFF7, #E1E6F0, #BCC1CC.
- Do keep text in 3 levels: #1A2947, #5D667A, #AFB7C7.
- Do reserve #1A2947 for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 12px, 20px).
- Do use 8px corners on most elements; larger surfaces also use 30px and 6px.
- Don't use #AFB7C7 for body text; it reaches 2.02:1 on #FFFFFF. Keep it for large text or metadata.
- Don't add drop shadows for depth; use hairline rings and tonal surfaces.
- Don't introduce new font families beyond OpenSans.
- Don't use #1A2947 for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.2s, 0.3s.

- **Easing:** `ease-in-out`, `ease-out`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/remixicon.com/), the free DESIGN.md generator (engine 2026.10.29+f0c146f7cdfd).
