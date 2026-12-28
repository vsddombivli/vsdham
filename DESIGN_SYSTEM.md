---
name: "Vardhman Sanskar Dham Design System"
description: "A warm, vibrant, culturally rooted community and social-impact design system built on terracotta-vermilion, deep forest teal, marigold accent, and sandstone ivory surfaces."
---

## Overview

Vardhman Sanskar Dham (VSDham) is a Mumbai-based charitable trust established in 2001, serving communities across education, animal welfare (Jivdaya), tribal upliftment, children's Chovihar, and Jain cultural activities. The visual direction pairs **editorial credibility** with **approachable family warmth**: real-photo-led storytelling framed in crisp architectural grids, generous whitespace, and high-contrast typography that welcomes younger visitors, families, and long-time donors alike.

## Colors

The palette anchors on **Warm Terracotta-Vermilion** (`#872108` / `#A8381E`) for cultural warmth, energy, and primary calls to action, paired with **Deep Forest Teal** (`#27695D` / `#AEEFE0`) for calm credibility, dated metrics, and community badges, and **Marigold** (`#D9822B`) for active highlights. Warm sandstone ivory surfaces (`#FCF9F5` and `#FFFFFF`) keep photography and stories at the forefront with WCAG AA contrast throughout.

```yaml
colors:
  accent: "#D9822B"
  light:
    primary: "#872108"
    on-primary: "#FFFFFF"
    primary-container: "#A8381E"
    on-primary-container: "#FFFFFF"
    secondary: "#27695D"
    on-secondary: "#FFFFFF"
    secondary-container: "#AEEFE0"
    on-secondary-container: "#003730"
    tertiary: "#004B70"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#CAE6FF"
    on-tertiary-container: "#001E30"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FCF9F5"
    on-background: "#1C1C1A"
    surface: "#FCF9F5"
    surface-dim: "#DCDAD6"
    surface-bright: "#FCF9F5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F6F3EF"
    surface-container: "#F0EDE9"
    surface-container-high: "#EAE8E4"
    surface-container-highest: "#E5E2DE"
    on-surface: "#1C1C1A"
    surface-variant: "#FCDBD4"
    on-surface-variant: "#58423C"
    outline: "#715953"
    outline-variant: "#DFC0B8"
    inverse-surface: "#31302E"
    inverse-on-surface: "#F3F0EC"
    inverse-primary: "#FFB4A3"
  dark:
    primary: "#FFB4A3"
    on-primary: "#621000"
    primary-container: "#A8381E"
    on-primary-container: "#FFCDC2"
    secondary: "#93D3C5"
    on-secondary: "#003730"
    secondary-container: "#075348"
    on-secondary-container: "#AEEFE0"
    tertiary: "#8DCDFF"
    on-tertiary: "#00344F"
    tertiary-container: "#006493"
    on-tertiary-container: "#CAE6FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131311"
    on-background: "#E5E2DE"
    surface: "#131311"
    surface-dim: "#131311"
    surface-bright: "#393937"
    surface-container-lowest: "#0E0E0C"
    surface-container-low: "#1C1C1A"
    surface-container: "#20201E"
    surface-container-high: "#2A2A28"
    surface-container-highest: "#353532"
    on-surface: "#E5E2DE"
    surface-variant: "#58423C"
    on-surface-variant: "#DFC0B8"
    outline: "#A78A84"
    outline-variant: "#58423C"
    inverse-surface: "#E5E2DE"
    inverse-on-surface: "#31302E"
    inverse-primary: "#A8381E"
```

## Typography

**Yrsa** brings transitional serif warmth and cultural dignity to display and section headlines, while **Lato** provides clean humanist legibility for short copy, navigation, and program cards. **Red Hat Mono** anchors dated impact metrics, registration numbers, and timestamps with tabular precision.

```yaml
typography:
  display-lg:
    fontFamily: "Yrsa"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Yrsa"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Yrsa"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Yrsa"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Yrsa"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Yrsa"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Yrsa"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Lato"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Lato"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Lato"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0.1px
  body-sm:
    fontFamily: "Lato"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.15px
  label-lg:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.25px
  label-md:
    fontFamily: "Lato"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Lato"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.5px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a **12-column Fixed-Max-Width Grid** (`1280px` max width, `24px` outer gutters) on desktop and a **Fluid Single-Column Grid** (`16px` outer margins) on mobile (`390px`). Every spacing step follows an `8px` base scale (`4px` half-step for tight inline icon-text gaps).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 40px
  section-lg: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** and **crisp 1px hairlines** (`outline-variant`) rather than heavy drop shadows. Primary page ground uses `surface` (`#F8F9FA`), cards sit on `surface-container-lowest` (`#FFFFFF`) with a subtle `1px` border, and alternating editorial bands use `surface-container-low` (`#F3F4F5`).

## Shapes

Crisp architectural `8px` corners give cards, image frames, and buttons a grounded, trustworthy feel without feeling overly playful or rigid.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is calm, crisp, and restrained. Hover and focus transitions respond within `120ms` using `transform` and `opacity` only; nothing loops or bounces.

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

- **Tone**: Warm, respectful, transparent, and action-oriented. Speaks clearly to both younger families and elder community supporters.
- **Capitalisation**: Sentence case for headings, buttons, and navigation items; preserve proper nouns for Jain and program terms (*Chaturmasik Chovihar*, *Jivdaya*, *Tapovan Vidhyalay*, *Bal Sanskaran*).
- **Factuality**: Never invent statistics, dates, or testimonials. Pair every real metric with its source date/period (e.g., *2023 Participation*, *Over 20 years*), and clearly mark any missing details as `[Placeholder: ...]`.
- **Action Labels**: Use concrete verb phrases (*Donate Now*, *Register for Chovihar*, *Explore Tribal Upliftment*, *Call Animal Helpline*).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
