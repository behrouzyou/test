---
name: "Behrouz Natural Living"
description: "Deep forest-green, glassmorphic Persian organic e-commerce design system for Behrouz Natural Living (بهروز)."
---

## Overview

Behrouz Natural Living (بهروز | زندگی طبیعی) is a luxury Iranian organic products e-commerce brand offering raw natural honey, Iranian highland tea, botanical herbal infusions, natural herbs and spices, and curated gift boxes. The visual language pairs deep forest-green backgrounds with translucent glassmorphic cards, organic curves, warm cream typography, and vibrant lime-green calls to action.

Every interface is strictly right-to-left (`dir="rtl"`) in natural, refined Persian (`lang="fa"`), using Persian numerals (`۰۱۲۳۴۵۶۷۸۹`) for prices, weights, and quantities. The mood is serene, tactile, cinematic, and trustworthy—evoking misty northern Iranian tea gardens and sunlit mountain apiaries.

## Colors

The color system preserves the exact brand palette: deep forest green (`#10251A`) as the primary canvas, elevated forest green (`#1B3928`) for cards and containers, botanical green (`#456B3C`) for natural accents and glass borders, warm cream (`#F4F0E4`) for primary typography, muted sage (`#B6C99C`) for secondary copy, and lime green (`#C6DB65`) for primary calls to action and highlights.

- **Primary & Surface:** Deep forest green (`#10251A`) establishes calm depth without harsh pure black.
- **Secondary & Surface Container:** Elevated forest green (`#1B3928`) and translucent variants (`bg-secondary/75`) form glassmorphic cards and floating panels.
- **Accent:** Lime green (`#C6DB65`) drives primary CTAs, active states, and discount badges, paired with deep forest green (`#10251A`) text for crisp contrast.
- **Botanical:** Natural leaf green (`#456B3C`) frames organic borders, badges, and subtle dividers.
- **Cream & Muted Text:** Warm cream (`#F4F0E4`) for headlines and primary text; muted sage (`#B6C99C`) for supporting descriptions and metadata.

```yaml
colors:
  primary: "#10251A"
  on-primary: "#F4F0E4"
  secondary: "#1B3928"
  on-secondary: "#F4F0E4"
  accent: "#C6DB65"
  on-accent: "#10251A"
  botanical: "#456B3C"
  on-botanical: "#F4F0E4"
  cream: "#F4F0E4"
  muted-text: "#B6C99C"
  surface: "#10251A"
  on-surface: "#F4F0E4"
  surface-container-low: "#152F21"
  surface-container: "#1B3928"
  surface-container-high: "#244733"
  surface-variant: "#2C523B"
  on-surface-variant: "#B6C99C"
  outline: "#456B3C"
  outline-variant: "#2F4D3B"
  error: "#FFB4AB"
  on-error: "#410002"
  success: "#C6DB65"
  on-success: "#10251A"
  warning: "#E8D575"
  on-warning: "#10251A"
```

## Typography

The typography system uses **Vazirmatn** across all Persian display, headline, body, and label roles, ensuring balanced proportions, clean diacritics, and crisp legibility at every scale. Display and headline levels larger than `32px` include `-mobile` counterparts for responsive viewports.

```yaml
typography:
  display-lg:
    fontFamily: "Vazirmatn"
    fontSize: 52px
    fontWeight: 800
    lineHeight: 68px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "Vazirmatn"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 44px
    letterSpacing: 0px
  display-md:
    fontFamily: "Vazirmatn"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: 0px
  display-md-mobile:
    fontFamily: "Vazirmatn"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Vazirmatn"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Vazirmatn"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Vazirmatn"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Vazirmatn"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  title-md:
    fontFamily: "Vazirmatn"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Vazirmatn"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Vazirmatn"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Vazirmatn"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Vazirmatn"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a centered max-width container (`max-w-7xl`, `1280px`) with generous horizontal padding and an 8px-based spacing rhythm (`4px` half-step for tight icon/label alignment). Desktop sections breathe with `64px`–`96px` vertical separation; mobile collapses multi-column grids cleanly to single or two-column stacks.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Depth is conveyed through **glassmorphism** and **tonal layering** rather than heavy drop shadows:
- Base canvas sits at `surface` (`#10251A`).
- Floating glass cards use translucent `bg-secondary/75` with `backdrop-blur-md` and delicate `border border-botanical/40` hairlines.
- Elevated interactive overlays (sticky header, drawers, summary cards) step up to `bg-surface-container-high/85` with subtle ambient glow.

## Shapes

Organic, generous corner radii soften every container: pills (`9999px`) for primary CTAs and category chips, `24px` (`lg`) for product and editorial cards, and `32px` (`xl`) for hero showcases and story banners.

```yaml
rounded:
  sm: 8px
  DEFAULT: 16px
  md: 20px
  lg: 24px
  xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Motion is organic and unhurried. Interactive controls respond crisply within `150ms`, while cards lift gently (`-translate-y-1`) on hover and surfaces ease into view smoothly. Always respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Warm, grounded, poetic yet clear—celebrating Iranian nature without exaggerated medical claims or clichés. Never claim products cure diseases, and never invent certifications.
- **Language:** 100% natural Persian (`dir="rtl"`), avoiding literal translationese. Use `بهروز` for the brand name alongside `BEHROUZ | NATURAL LIVING` in the logo lockup.
- **Actions:** Verb-led Persian CTAs (`مشاهده محصولات`, `افزودن به سبد خرید`, `تکمیل سفارش`, `داستان برند بهروز`).
- **Numbers & Currency:** Always use Persian digits (`۰`–`۹`) with `تومان` for prices (e.g., `۴۸۰,۰۰۰ تومان`) and `گرم` / `کیلوگرم` for weights.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
