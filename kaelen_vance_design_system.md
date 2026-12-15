---
name: "Kaelen Vance — AI Systems Portfolio"
description: "Crisp off-white and deep emerald design system with editorial geometric display typography and 1px hairline structure."
---

## Overview

This design system powers the portfolio of **Kaelen Vance**, an AI Systems Engineer and Applied ML Architect. Designed for technical recruiters, engineering leads, and founders, the interface communicates precision, clarity, and real-world systems rigor.

The aesthetic blends **Minimalism** with **Editorial Technical** clarity: generous off-white breathing room (`#F6FBF5`), crisp white cards (`#FFFFFF`), 1px hairline borders (`#BDC9C1`), soft 12px rounded corners, and high-contrast deep emerald accents (`#005D42`) paired with sky-blue secondary highlights (`#006398`).

## Colors

The palette anchors on a deep forest emerald primary for primary actions and active states, paired with a crisp off-white canvas and sky-blue secondary accents for technical tags and metric highlights.

```yaml
colors:
  primary: "#005D42"
  on-primary: "#FFFFFF"
  primary-container: "#047857"
  on-primary-container: "#9FFDD3"
  secondary: "#006398"
  on-secondary: "#FFFFFF"
  secondary-container: "#E7F2FF"
  on-secondary-container: "#00476E"
  tertiary: "#863933"
  on-tertiary: "#FFFFFF"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  background: "#F6FBF5"
  on-background: "#181D1A"
  surface: "#F6FBF5"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F0F5F0"
  surface-container: "#EBEFEA"
  surface-container-high: "#E5E9E4"
  surface-container-highest: "#DFE4DF"
  on-surface: "#181D1A"
  surface-variant: "#D9E5DD"
  on-surface-variant: "#3E4943"
  outline: "#6E7A73"
  outline-variant: "#BDC9C1"
  inverse-surface: "#2C322E"
  inverse-on-surface: "#EDF2ED"
```

## Typography

**Syne** delivers bold, geometric editorial presence for display and section headings. **Commissioner** handles all body copy, navigation, and UI labels with crisp legibility, while **Fira Code** renders latency metrics, model parameters, and architecture tags.

```yaml
typography:
  display-lg:
    fontFamily: "Syne"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Syne"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.6px
  headline-lg:
    fontFamily: "Syne"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.6px
  headline-lg-mobile:
    fontFamily: "Syne"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Syne"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.3px
  title-lg:
    fontFamily: "Commissioner"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Fira Code"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a **Fixed-Max-Width Grid** (`max-w-6xl`, 1152px) centered on desktop with generous horizontal page margins and a fluid single-column stack on mobile. A strict 8px spacing scale governs all padding, card gaps, and section rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **Flat 1px Hairlines** and **Tonal Surface Steps** rather than heavy drop shadows. Primary cards sit on `surface-container-lowest` (`#FFFFFF`) against the `surface` (`#F6FBF5`) canvas, framed by crisp `1px solid outline-variant` borders. Interactive hover states subtly shift border contrast to `outline` or `primary`.

## Shapes

Cards, interactive panels, and preview containers use a consistent `12px` (`rounded-md`) corner radius. Buttons and pills use `8px` (`rounded-DEFAULT`) or `9999px` (`rounded-full`) for compact status tags and filter toggles.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and restrained: button hover states, tab switches, and table row highlights respond within `120ms` using `ease-out`, with zero decorative looping animations.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone**: Direct, technical, and evidence-led. Use concrete metrics (e.g., `18ms p95`, `94.2% recall`, `1.4B tokens/day`) instead of vague marketing claims.
- **Capitalisation**: Sentence case for body copy and descriptions; concise title case for navigation links, card titles, and primary CTAs.
- **Action Labels**: Verb-driven phrases (`Explore Systems`, `Schedule Technical Chat`, `Compare Benchmarks`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
