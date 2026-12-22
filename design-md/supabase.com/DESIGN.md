---
version: alpha
name: Supabase
description: "Light interface measured from supabase.com: Manrope type with Inter, dark teal accents, tonal surfaces and 21.33px corners."
colors:
  background: "#FDFDFD"
  surface: "#FDFDFD"
  on-surface: "#030303"
  on-background: "#030303"
  on-surface-variant: "#525252"
  on-surface-muted: "#696969"
  on-surface-subtle: "#A0A0A0"
  surface-container-low: "#FFFFFF"
  overlay: "#00000004"
  outline: "#03030315"
  outline-variant: "#03030325"
  primary: "#0E7E4E"
  on-primary: "#FAFCFB"
  inverse-surface: "#0C0F24"
  secondary: "#3FCF8E"
  tertiary: "#15593B"
typography:
  headline-display:
    fontFamily: Manrope
    fontSize: 46px
    fontWeight: 500
    lineHeight: 1
  headline-lg:
    fontFamily: Manrope
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.11
  headline-md:
    fontFamily: Manrope
    fontSize: 22px
    fontWeight: 450
    lineHeight: 1.38
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 450
    lineHeight: 1.43
  body-lg:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: 450
    lineHeight: 1.5
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 450
    lineHeight: 1.33
  label-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 450
    lineHeight: 1.5
  label-md:
    fontFamily: Manrope
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.5
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  headline-display-mobile:
    fontFamily: Manrope
    fontSize: 34px
    fontWeight: 500
    lineHeight: 1.11
  headline-lg-mobile:
    fontFamily: Manrope
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.33
rounded:
  xs: 8px
  sm: 9.29px
  md: 10.67px
  lg: 16px
  xl: 21.33px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 8px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    padding: 4px 10px
    height: 26px
  button-outline:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    padding: 4px 10px
    height: 26px
  button-ghost:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    padding: 8px 32px
    height: 38px
  card:
    typography: "{typography.label-lg}"
    rounded: "{rounded.xl}"
    padding: 24px
  link:
    textColor: "{colors.on-surface-muted}"
---

# Supabase Design System

## Overview

Supabase describes itself as: “Build production-grade applications with a Postgres database, Authentication, instant APIs, Realtime, Functions, Storage and Vector embeddings. Start for free.” The interface is light, built on **Snow (#FDFDFD)** with **Near Black (#030303)** text, and **Dark Teal (#0E7E4E)** as the main accent.

Type is set in **Manrope** and **Inter**. Headlines run large; body text is 14px. Depth comes from soft drop shadows. Corners are mostly 21.33px.

Measured from [supabase.com](https://supabase.com/) on December 22, 2026 at 1440×900 and 390×844 from 430 rendered elements. Values are computed styles from the live page, not the original source files.

## Colors

The palette has 14 roles, plus gradient stops #FD49A8, #FD2980, #FC1A58, #FA1F41.

- **Snow (#FDFDFD):** Page background, seen 5 times. Token `background`.
- **Near Black (#030303):** Primary text and headings, seen 41 times. Token `on-surface`.
- **Slate (#525252):** Secondary text, seen 13 times. Token `on-surface-variant`.
- **Slate (#696969):** Muted text and metadata, seen 15 times. Token `on-surface-muted`.
- **Gray (#A0A0A0):** Subtle text and placeholders, seen 21 times. Token `on-surface-subtle`.
- **White (#FFFFFF):** Raised areas one step from the page, seen 29 times. Token `surface-container-low`.
- **Near Black 2% (#00000004):** Translucent fill for cards and controls, seen 1 time. Token `overlay`.
- **Near Black 8% (#03030315):** Borders and dividers, seen 33 times. Token `outline`.
- **Near Black 14% (#03030325):** Secondary dividers, seen 1 time. Token `outline-variant`.
- **Dark Teal (#0E7E4E):** Primary buttons and calls to action, seen 8 times. Token `primary`.
- **Snow (#FAFCFB):** Text and icons on primary. Token `on-primary`.
- **Deep Indigo (#0C0F24):** High-contrast fills, seen 1 time. Token `inverse-surface`.
- **Teal (#3FCF8E):** Accent in the logo, seen 1 time. Token `secondary`.
- **Deep Teal (#15593B):** Accent in text, fills and borders, seen 11 times. Token `tertiary`, CSS `--code-token-constant`.

## Typography

**Manrope** and **Inter** share the interface. Fallback stack: `Manrope, Manrope Fallback, system-ui, Helvetica Neue`. Other loaded fonts: Source Code Pro.

- **headline-display:** Manrope 46px at weight 500, line height 1 (34px on mobile). Page title (h1).
- **headline-lg:** Manrope 34px at weight 600, line height 1.11 (22px on mobile). Section headings (h2).
- **headline-md:** Manrope 22px at weight 450, line height 1.38. Sub-section headings.
- **body-md:** Inter 14px at weight 450, line height 1.43. Body text.
- **body-lg:** Inter 15px at weight 450, line height 1.5. Lead paragraphs.
- **body-sm:** Inter 12px at weight 450, line height 1.33. Secondary and small text.
- **label-lg:** Inter 16px at weight 450, line height 1.5. Large buttons and tabs.
- **label-md:** Manrope 15px at weight 600, line height 1.5. Buttons, navigation and labels.
- **label-sm:** Inter 14px at weight 500, line height 1.43. Small labels and badges.

## Layout

Spacing is mostly on a 4px grid (88% of measured values), with some off-grid steps. Match the measured scale rather than rounding everything.

- **Scale:** xs 4px, sm 8px, md 16px, lg 24px, xl 40px.
- **Gaps:** 8px is the most common gap in flex and grid layouts.
- **Breakpoints:** 480px, 520px, 720px, 768px, 769px, 960px, 1080px.

## Elevation & Depth

Raised elements use soft drop shadows. The most used recipes:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 1px 3px 0px, rgba(0, 0, 0, 0.027) 0px 1px 0px 0px inset, rgba(0, 0, 0, 0.04) 0px 0px 0px 1px inset, rgba(0, 0, 0, 0.04) 0px -1px 0px 0px inset, rgba(0, 0, 0, 0.067) 0px 0px 0px 1px inset`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 1px 3px 0px, rgba(0, 0, 0, 0.027) 0px 1px 0px 0px inset, rgba(0, 0, 0, 0.04) 0px 0px 0px 1px inset, rgba(0, 0, 0, 0.067) 0px 0px 0px 1px inset`

Hairline rings and inset highlights also appear: `rgba(255, 255, 255, 0.12) 0px 0px 0px 1px inset`.

## Shapes

Most elements use 21.33px corners. Measured radii, most used first:

- **xl (21.33px):** 60 elements.
- **xs (8px):** 56 elements.
- **lg (16px):** 28 elements.
- **md (10.67px):** 24 elements.
- **sm (9.29px):** 16 elements.

## Components

Measured from the rendered page. Token values reference the tokens above.

- **button-primary (“Start your project”):** #0E7E4E fill, #FAFCFB text, 12px/500, 8px radius, padding 4px 10px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 1px 3px 0px, rgba(0, 0, 0, 0.027) 0px 1px 0px 0px inset, rgba(0, 0, 0, 0.04) 0px 0px 0px 1px inset, rgba(0, 0, 0, 0.067) 0px 0px 0px 1px inset`.
- **button-outline (“Sign in”):** #FFFFFF fill, #030303 text, 12px/500, 8px radius, padding 4px 10px, shadow `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 1px 3px 0px, rgba(0, 0, 0, 0.027) 0px 1px 0px 0px inset, rgba(0, 0, 0, 0.04) 0px 0px 0px 1px inset, rgba(0, 0, 0, 0.04) 0px -1px 0px 0px inset, rgba(0, 0, 0, 0.067) 0px 0px 0px 1px inset`.
- **button-ghost (“Table Editor”):** #FDFDFD fill, #030303 text, 14px/450, 3.35544e+07px radius, padding 8px 32px, border 1px solid #030303.
- **card:** transparent fill, 16px/450, 21.3333px radius, padding 24px.
- **link:** transparent fill, #696969 text, padding 0px.

## Do's and Don'ts

- Do use #FDFDFD for the page and lift surfaces in small steps: #FFFFFF.
- Do keep text in 4 levels: #030303, #525252, #696969, #A0A0A0.
- Do reserve #0E7E4E for primary actions and key highlights.
- Do reuse the measured spacing steps (8px, 16px, 24px).
- Do use 21.33px corners on most elements; larger surfaces also use 8px, 16px and 10.67px.
- Don't use #A0A0A0 for body text; it reaches 2.57:1 on #FDFDFD. Keep it for large text or metadata.
- Don't introduce new font families beyond Manrope and Inter.
- Don't use #0E7E4E for large backgrounds or body text.
- Don't make interface transitions slower than 0.3s.

## Motion

Interface transitions are quick: 0.15s, 0.2s, 0.3s.

- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)`, `cubic-bezier(0.22, 1, 0.36, 1)`, `cubic-bezier(0, 0, 0.2, 1)`.
- **Reduced motion:** the page responds to `prefers-reduced-motion`.

Generated by [Sitepeel](https://sitepeel.dev/design-md/supabase.com/), the free DESIGN.md generator (engine 2026.10.29+9867fba6dd0c).
