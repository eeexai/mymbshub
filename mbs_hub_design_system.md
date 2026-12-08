---
name: "MBS Hub — Private Creator Vault"
description: "Dark navy personal content library and creator vault with neon violet accents, crisp white typography, and soft-bordered rounded cards."
---

## Overview

MBS Hub is a private, single-user creator vault and content library designed for speed, clarity, and calm focus. It pairs a clean matte deep-navy canvas and matte dark cards with electric violet neon accents, crisp white typography, and frosted glassmorphism (`backdrop-blur-xl`) reserved strictly for floating elements (navigation sidebars, sticky headers, mobile floating pill bar, dialogs, and toasts). Every surface is built to keep prompts, AI skills, plugins, and account credentials organized without public-shop clutter, pricing, or social noise.

## Colors

The palette is strictly dark-mode, anchored by deep navy surfaces (`background`, `surface-container`) that prevent halation while giving high-contrast separation for white text and violet highlights.

- **Primary (`primary`, `primary-bright`):** Electric violet (`#7C3AED`) for primary actions and active states, paired with neon violet (`#A78BFA`) for badges, active icons, and subtle highlights on dark navy.
- **Danger (`danger`):** High-visibility crimson (`#DC2626`) reserved exclusively for the prominent "Download ZIP" plugin action buttons.
- **Surfaces & Borders (`surface-container`, `outline-variant`):** Layered navy tiers with soft `#26334D` borders so cards read cleanly without heavy drop shadows.

```yaml
colors:
  primary: "#7C3AED"
  on-primary: "#FFFFFF"
  primary-bright: "#A78BFA"
  on-primary-bright: "#1E0A45"
  primary-container: "#2A1B52"
  on-primary-container: "#E9D5FF"
  secondary: "#38BDF8"
  on-secondary: "#082F49"
  danger: "#DC2626"
  on-danger: "#FFFFFF"
  success: "#10B981"
  on-success: "#022C22"
  background: "#0B101E"
  on-background: "#F8FAFC"
  surface: "#0B101E"
  surface-container-lowest: "#080C17"
  surface-container-low: "#11182B"
  surface-container: "#161F36"
  surface-container-high: "#1D2844"
  surface-container-highest: "#253254"
  on-surface: "#F8FAFC"
  on-surface-variant: "#94A3B8"
  outline: "#475569"
  outline-variant: "#26334D"
```

## Typography

A three-role technical pairing balances bold editorial headings with ultra-legible UI copy and crisp monospace metadata: **Afacad Flux** for display and section headings, **Instrument Sans** for body copy, labels, and navigation, and **Spline Sans Mono** for version numbers, file sizes, item counts, and credential details.

```yaml
typography:
  display-lg:
    fontFamily: "Afacad Flux"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Afacad Flux"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Afacad Flux"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Afacad Flux"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Desktop (`1280px`) uses a persistent `240px` left sidebar navigation with a fluid main workspace (`max-w-7xl`) and 3–4 column card grids. Mobile (`390px`) uses a compact top header, 1–2 column responsive grids, and a fixed bottom navigation bar with 4 destinations (Home, Library, Plugins, Accounts). Spacing follows a strict 4px/8px grid.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
```

## Elevation & Depth

Hierarchy relies on tonal navy stepping (`surface` → `surface-container-low` → `surface-container` → `surface-container-high`) combined with 1px soft borders (`outline-variant`). Interactive cards subtly brighten their border toward `primary-bright` on hover without heavy drop shadows.

## Shapes

Cards, modals, and thumbnails use generous rounded corners (`rounded-xl` for cards, `rounded-lg` for thumbnails and buttons, `rounded-full` for filter chips and status badges) to maintain a cohesive, modern dark-UI feel across desktop and mobile.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and understated: 150ms `ease-out` for hover border/background shifts and button presses, and 220ms `cubic-bezier(0.2, 0, 0, 1)` for detail drawers and modals. Nothing loops or pulses decoratively.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is direct, personal, and utilitarian—written for a single owner managing their private vault. Headings use title case; buttons use clear verb-noun labels ("Unlock Vault", "Open Link", "Download ZIP", "Copy Prompt"). No marketing fluff, no pricing tiers, no community CTAs.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
