---
name: "Dr. Pooja's Clinic — Design System"
description: "Luxurious, minimal healthcare design system pairing warm off-white and beige grounds with soft lavender, champagne gold, and dark charcoal editorial typography."
---

## Overview

This design system powers the digital presence of **Dr. Pooja's Homeopathy & Aesthetic Clinic** (*"Healing Inside, Beauty Outside."*), located in Adajan, Surat, Gujarat. It is crafted for discerning patients seeking trustworthy homeopathic care, clinical dermatology, aesthetic treatments, and holistic skin and hair wellness.

The visual direction blends **editorial minimalism** with **quiet clinical luxury**. Generous off-white and warm beige breathing room, delicate hairline dividers, natural-light architectural and portrait photography, and high-contrast Didone serif display typography communicate **Trust, Beauty, Expertise, and Care** without traditional hospital clutter, loud colors, or decorative excess.

## Colors

The palette is drawn directly from **Dr. Pooja's Clinic** visiting card and clinic file: crisp ivory-orchid surfaces (`#FFF9FD`) and soft herbal-tinted bands (`#F4F7EF`) paired with deep plum-charcoal typography (`#201923`). Signature **royal magenta-purple** (`#7A0B78`) and **soft orchid-pink** (`#F7E4F6`) anchor brand actions and highlights, while **botanical leaf green** (`#396A11` / `#84BA59`) reflects homeopathy and natural healing.

- **Primary (Magenta-Plum):** Used for primary appointment CTAs, active navigation states, and key interactive controls.
- **Secondary (Botanical Leaf Green):** Used for secondary highlights, credential badges, and natural healing accents.
- **Soft Orchid & Herbal Cream Containers:** Used to alternate editorial bands and frame featured treatment cards without heavy borders.
- **Functional Status:** Success (`#1E7E48`) is reserved for WhatsApp/confirmation cues; warning (`#B45309`) and error (`#BA1A1A`) are strictly for form validation and alerts.

```yaml
colors:
  champagne-gold: "#84BA59"
  on-champagne-gold: "#183800"
  lavender-soft: "#F7E4F6"
  on-lavender-soft: "#380037"
  warm-beige: "#F4F7EF"
  on-warm-beige: "#1E261A"
  success: "#1E7E48"
  on-success: "#FFFFFF"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  light:
    primary: "#7A0B78"
    on-primary: "#FFFFFF"
    primary-container: "#F7E4F6"
    on-primary-container: "#4A0448"
    secondary: "#396A11"
    on-secondary: "#FFFFFF"
    secondary-container: "#E5F4D7"
    on-secondary-container: "#183800"
    background: "#FFF9FD"
    on-background: "#201923"
    surface: "#FFF9FD"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FDF0FE"
    surface-container: "#F7EAF8"
    surface-container-high: "#F1E4F2"
    surface-variant: "#F3DCEB"
    on-surface: "#201923"
    on-surface-variant: "#52424E"
    outline: "#84727F"
    outline-variant: "#E3D2DF"
    inverse-surface: "#2D142C"
    inverse-on-surface: "#FFF9FD"
```

## Typography

A dual-font editorial pairing balances warmth and authority: **Cormorant Garamond** brings refined Didone grace to display and section headlines, while **Plus Jakarta Sans** provides crisp, modern legibility for body copy, treatment details, navigation, and form controls.

```yaml
typography:
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 52px
    fontWeight: 600
    lineHeight: 58px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 46px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.2px
  headline-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.6px
```

## Layout & Spacing

The layout uses a **12-column Fluid-to-Fixed Grid** (`max-w-7xl`, 1280px max width) on desktop and tablet, collapsing cleanly to a single-column mobile-first stack (`390px`) with generous side margins. Sections alternate between off-white (`#FAF8F5`), warm beige (`#F2ECE4`), and soft lavender (`#EDE6F5`) bands to create clear visual cadence without heavy card borders.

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

Hierarchy relies on **tonal surface layering** and **delicate 1px hairline borders** (`outline-variant` `#E0D9D0`) rather than heavy drop shadows. Elevated cards sit on `surface-container-lowest` (`#FFFFFF`) over `surface` (`#FAF8F5`) or `warm-beige` (`#F2ECE4`) with subtle ambient shadows (`0 8px 30px rgba(42, 39, 43, 0.04)`). Sticky navigation uses an opaque or softly tinted surface without distracting glassmorphism blurs.

## Shapes

The shape language is soft, organic, and tailored. Primary buttons and status pills use full pill radii (`9999px`) for an approachable luxury feel, while treatment cards and editorial photography frames use refined medium-to-large radii (`12px`–`16px`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is calm, unhurried, and strictly purposeful—honouring the clinic's serene atmosphere. No decorative loops, bouncing badges, or parallax overload. Transitions animate `opacity`, `transform`, and `color` only, and respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, reassuring, clinically credible, and refined. Speak directly to the patient's wellbeing and confidence without hyperbole or unverified medical promises.
- **Capitalisation:** Title Case for primary navigation, section headlines, and CTA buttons; sentence case for body copy, treatment descriptions, and testimonials.
- **Terminology:** Refer to Dr. Pooja Makhania with her credentials (`BHMS, PGDCC, MMBB, NSDC`). Use *consultation*, *personalised care*, *skin & hair wellness*, and *aesthetic treatments*. Never invent medical claims or guaranteed results; use clear, honest language and editable placeholders where clinic timings, phone numbers, or specific treatment protocols require confirmation.
- **Action labels:** Verb-led and outcome-focused (`Book Appointment`, `Chat on WhatsApp`, `Explore Treatments`, `Meet Dr. Pooja`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
