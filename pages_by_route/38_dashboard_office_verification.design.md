---
name: ShreeHomes Land/Plot Portal
version: 1.0
platform: web
format: google-stitch-design-md
product:
  type: real_estate_marketplace
  primary_domain: land_plot_buy_sell
  secondary_domains: [apartment, flat, house, villa, commercial, pg_hostel]
brand:
  voice: premium, trustworthy, verified, local, practical
  personality: calm authority, helpful advisor, operationally transparent
colors:
  background: '#FAF7F0'
  surface: '#FFFFFF'
  surfaceAlt: '#F3EDE3'
  primary: '#173C2A'
  primarySoft: '#E8F2EC'
  secondary: '#A86F2C'
  secondarySoft: '#F7E7D2'
  accent: '#0F766E'
  accentSoft: '#DFF7F3'
  success: '#15803D'
  warning: '#B45309'
  danger: '#B91C1C'
  info: '#2563EB'
  text: '#172016'
  mutedText: '#667267'
  border: '#E1D7C8'
  focus: '#0F766E'
typography:
  headingFont: Inter Tight, Plus Jakarta Sans, Inter, system-ui, sans-serif
  bodyFont: Inter, system-ui, sans-serif
  monoFont: JetBrains Mono, ui-monospace, monospace
  scale:
    xs: 12
    sm: 14
    base: 16
    lg: 18
    xl: 20
    h3: 24
    h2: 32
    h1: 48
    hero: 72
spacing:
  unit: 4
  pagePaddingMobile: 16
  pagePaddingTablet: 24
  pagePaddingDesktop: 40
  sectionGap: 64
  cardPadding: 24
radius:
  sm: 8
  md: 14
  lg: 20
  xl: 28
  pill: 999
shadow:
  card: '0 10px 30px rgba(23, 60, 42, 0.08)'
  elevated: '0 18px 60px rgba(23, 60, 42, 0.14)'
layout:
  maxWidth: 1200
  dashboardSidebarWidth: 280
  cardGridMin: 280
  breakpoints:
    mobile: 375
    tablet: 768
    desktop: 1024
    wide: 1440
---

# Office Verification — Route-level Google Stitch Design

- **Route:** `/dashboard/office/verification`
- **React source:** `pages/dashboard/OfficeVerification.jsx`
- **Audience:** office user / admin
- **Notes:** Office document/property verification

## Stitch generation prompt

Design the ``/dashboard/office/verification`` page for the ShreeHomes land/plot-first real estate portal. Follow the global `DESIGN.md` visual system: premium trust-first layout, deep green and clay/gold palette, verified owner/document badges, responsive mobile-first behavior, accessible controls, and polished dashboard/public page patterns.

## Required screen content

- Use the exact route purpose: **Office document/property verification**.
- Include all actions implied by the React source ``pages/dashboard/OfficeVerification.jsx`` and route group documentation in the master `DESIGN.md`.
- Keep land/plot verification, document trust, privacy-safe contact, and role-based permissions visible where relevant.
- Provide loading, empty, error, disabled, hover, focus, and success states.

## Required layout behavior

- Mobile: single-column, sticky bottom actions for important CTAs, drawers for filters/menus.
- Tablet: compact two-column where useful.
- Desktop: max-width content, cards/tables/sidebar where useful.
- Dashboard routes must include sidebar/topbar shell.
- Public routes must include navbar/footer unless auth route.

## Required interactions

- All buttons clickable with hover/focus states.
- All dropdowns keyboard accessible and close on escape/outside click.
- All dialogs/drawers have focus trap and clear cancel/confirm actions.
- All forms show inline validation and disabled submit while loading.
- All destructive/admin actions require confirmation and remarks when applicable.

## Do not miss

- Route-specific CTA and navigation target.
- Status badges and verification trust indicators.
- Role-specific visibility rules.
- Empty state with next action.
- Error state with retry.
