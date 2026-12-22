---
version: alpha
name: Linear
description: "Dark monochrome interface measured from linear.app: Inter Variable type, tonal surfaces and pill-shaped controls."
colors:
  background: "#08090A"
  surface: "#08090A"
  on-surface: "#F7F8F8"
  on-background: "#F7F8F8"
  on-surface-variant: "#D0D6E0"
  on-surface-muted: "#959597"
  on-surface-subtle: "#8A8F98"
  surface-container-low: "#1B1C1D"
  surface-container: "#29292B"
  surface-container-high: "#2D2D2F"
  overlay: "#FFFFFF0D"
  overlay-strong: "#00B8CC33"
  outline: "#FFFFFF05"
  outline-variant: "#FFFFFF0F"
  primary: "#E5E5E6"
  on-primary: "#08090A"
  inverse-surface: "#FFFFFF"
  secondary: "#00B8CC"
typography:
  headline-display:
    fontFamily: Inter Variable
    fontSize: 44px
    fontWeight: 590
    lineHeight: 1
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Inter Variable
    fontSize: 32px
    fontWeight: 590
    lineHeight: 1.25
    letterSpacing: -0.005em
  body-md:
    fontFamily: Inter Variable
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: Inter Variable
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.56
  body-sm:
    fontFamily: Inter Variable
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.54
    letterSpacing: -0.01em
  label-lg:
    fontFamily: Inter Variable
    fontSize: 15px
    fontWeight: 510
    lineHeight: 1.6
    letterSpacing: -0.011em
  label-md:
    fontFamily: Inter Variable
    fontSize: 13px
    fontWeight: 510
    lineHeight: 1.69
    letterSpacing: -0.01em
  label-sm:
    fontFamily: Inter Variable
    fontSize: 12px
    fontWeight: 510
  code:
    fontFamily: Berkeley Mono
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
  headline-display-mobile:
    fontFamily: Inter Variable
    fontSize: 24px
    fontWeight: 590
    lineHeight: 1.33
    letterSpacing: -0.012em
  headline-lg-mobile:
    fontFamily: Inter Variable
    fontSize: 20px
    fontWeight: 590
    lineHeight: 1.4
    letterSpacing: -0.005em
rounded:
  sm: 4px
  md: 6px
  lg: 8px
  xl: 20px
  full: 9999px
spacing:
  xs: 2px
  sm: 6px
  md: 12px
  lg: 30px
  xl: 40px
  gutter: 12px
  section: 128px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 0px 12px
    height: 32px
  button-ghost:
    textColor: "{colors.on-surface-subtle}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 0px 12px
  link:
    textColor: "{colors.on-surface-subtle}"
---

# Linear Design System

## Overview

Linear describes itself as: “Linear is the product development system for teams and agents. Bring customers, plans, code, and reviews together in one purpose-built system.” The interface is dark, built on **Near Black (#08090A)** with **Snow (#F7F8F8)** text and almost no color: actions are carried by contrast, not hue.

Type is set in **Inter Variable**, with **Berkeley Mono** for code. Headlines run large with tight negative tracking; body text is 16px. Depth comes from soft drop shadows. Controls are pill-shaped.

Measured from [linear.app](https://linear.app/) on December 22, 2026 at 1440×900 and 390×844 from 392 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 16 roles.

- **Near Black (#08090A):** Page background, seen 11 times. Token `background`.
- **Snow (#F7F8F8):** Primary text and headings, seen 34 times. Token `on-surface`.
- **Cool Silver (#D0D6E0):** Secondary text, seen 15 times. Token `on-surface-variant`, CSS `--color-text-secondary`.
- **Gray (#959597):** Muted text and metadata, seen 7 times. Token `on-surface-muted`.
- **Cool Gray (#8A8F98):** Subtle text and placeholders, seen 58 times. Token `on-surface-subtle`, CSS `--color-text-tertiary`.
- **Charcoal (#1B1C1D):** Raised areas one step from the page, seen 9 times. Token `surface-container-low`.
- **Graphite (#29292B):** Cards and panels, seen 1 time. Token `surface-container`.
- **Graphite (#2D2D2F):** Hover and pressed fills, seen 1 time. Token `surface-container-high`.
- **White 5% (#FFFFFF0D):** Translucent fill for cards and controls, seen 5 times. Token `overlay`, CSS `--sx-1urpf9d`.
- **Cyan 20% (#00B8CC33):** Stronger translucent fill, seen 1 time. Token `overlay-strong`.
- **White 2% (#FFFFFF05):** Borders and dividers, seen 1 time. Token `outline`.
- **White 6% (#FFFFFF0F):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Mist (#E5E5E6):** Primary buttons and calls to action, seen 21 times. Token `primary`.
- **Near Black (#08090A):** Text and icons on primary. Token `on-primary`.
- **White (#FFFFFF):** High-contrast fills, seen 3 times. Token `inverse-surface`.
- **Cyan (#00B8CC):** Accent, seen 3 times. Token `secondary`.

## Typography

**Inter Variable** and **Berkeley Mono** (monospace) share the interface. Fallback stack: `Inter Variable, SF Pro Display, -apple-system, BlinkMacSystemFont`.

- **headline-display:** Inter Variable 44px at weight 590, line height 1, tracking -0.01em (24px on mobile). Page title (h1).
- **headline-lg:** Inter Variable 32px at weight 590, line height 1.25, tracking -0.005em (20px on mobile). Section headings (h2).
- **body-md:** Inter Variable 16px at weight 400, line height 1.5. Body text.
- **body-lg:** Inter Variable 18px at weight 400, line height 1.56. Lead paragraphs.
- **body-sm:** Inter Variable 13px at weight 400, line height 1.54, tracking -0.01em. Secondary and small text.
- **label-lg:** Inter Variable 15px at weight 510, line height 1.6, tracking -0.011em. Large buttons and tabs.
- **label-md:** Inter Variable 13px at weight 510, line height 1.69, tracking -0.01em. Buttons, navigation and labels.
- **label-sm:** Inter Variable 12px at weight 510. Small labels and badges.
- **code:** Berkeley Mono 12px at weight 400, line height 1.4, uppercase. Code and technical values.

## Layout

Spacing does not follow a strict grid: 47% of measured values are multiples of 4px, so match the measured steps rather than rounding to a grid.

- **Scale:** xs 2px, sm 6px, md 12px, lg 30px, xl 40px.
- **Sections:** 128px vertical padding between major sections.
- **Gaps:** 12px is the most common gap in flex and grid layouts.
- **Breakpoints:** 560px, 640px, 641px, 768px, 928px, 1024px, 1140px, 1280px, 1281px, 1439px, 1440px, 1536px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `lch(100 0 0 / 0.137) 0px 0px 0px 1px, lch(0 0 0 / 0.3) 0px 0.5px 1px 1px`
- `rgba(0, 0, 0, 0) 0px 8px 2px 0px, rgba(0, 0, 0, 0.01) 0px 5px 2px 0px, rgba(0, 0, 0, 0.04) 0px 3px 2px 0px, rgba(0, 0, 0, 0.07) 0px 1px 1px 0px, rgba(0, 0, 0, 0.08) 0px 0px 1px 0px`
- `rgba(255, 255, 255, 0.03) 0px 0px 0px 1px inset, rgba(255, 255, 255, 0.04) 0px 1px 0px 0px inset, rgba(0, 0, 0, 0.6) 0px 0px 0px 1px, rgba(0, 0, 0, 0.1) 0px 4px 4px 0px`

Hairline rings and inset highlights also appear: `rgba(255, 255, 255, 0.08) 0px 0px 0px 1px inset`.

## Shapes

Interactive controls are pill-shaped. Measured radii, most used first:

- **full (9999px):** 168 elements.
- **md (6px):** 92 elements.
- **lg (8px):** 60 elements.
- **sm (4px):** 16 elements.
- **xl (20px):** 12 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Sign up”):** #E5E5E6 fill, #08090A text, 13px/510, 9999px radius, padding 0px 12px, border 1px solid #E5E5E6, shadow `rgba(0, 0, 0, 0) 0px 8px 2px 0px, rgba(0, 0, 0, 0.01) 0px 5px 2px 0px, rgba(0, 0, 0, 0.04) 0px 3px 2px 0px, rgba(0, 0, 0, 0.07) 0px 1px 1px 0px, rgba(0, 0, 0, 0.08) 0px 0px 1px 0px`.
- **button-ghost (“Product”):** transparent fill, #8A8F98 text, 13px/400, 9999px radius, padding 0px 12px.
- **link:** transparent fill, #8A8F98 text, padding 0px.

## Do's and Don'ts

- Do use #08090A for the page and lift surfaces in small steps: #1B1C1D, #29292B, #2D2D2F.
- Do keep text in 4 levels: #F7F8F8, #D0D6E0, #959597, #8A8F98.
- Do let contrast carry emphasis; primary actions use #E5E5E6 on #08090A.
- Do set headlines in Inter Variable with tight tracking (-0.01em).
- Do reuse the measured spacing steps (6px, 12px, 30px).
- Do make buttons and chips fully rounded (9999px); most other elements use 6px corners.
- Don't introduce new font families beyond Inter Variable and Berkeley Mono.
- Don't add saturated accent colors; the measured palette is almost entirely neutral.
- Don't make interface transitions slower than 0.25s.

## Motion

Interface transitions are quick: 0.15s, 0.1s, 0.16s, 0.2s. Longer ambient animations run 1s.

- **Easing:** `ease`, `cubic-bezier(0.25, 0.46, 0.45, 0.94)`, `cubic-bezier(0.165, 0.84, 0.44, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/linear.app/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
