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

# Category and City Landing Pages — Google Stitch Page Design

- **Route:** `/buy, /rent, /commercial, /pg-hostel, /plot-land, /land-for-sale-in-:city, /plots-for-sale-in-:city, /plots`
- **Source component:** `pages/CategoryLanding.jsx, pages/CityListings.jsx, pages/Plots.jsx`
- **Primary users:** Visitor and buyer
- **Goal:** SEO-friendly browse pages for category and city-based discovery.

## Stitch prompt

Design a polished, responsive web page for **Category and City Landing Pages** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- SEO hero with category/city heading and trust badges.
- Search/refine bar.
- Featured/filter chips.
- Listings grid.
- Locality cards.
- Plot-on-Demand CTA when no match.
- FAQ/SEO content section below listings.

## Required data/content blocks

- Category-specific copy.
- Live result count.
- City/locality metadata.
- Popular filters.
- Verified listing cards.
- No-result state.

## Required actions and interactions

- Search, filter, sort.
- Open property details.
- Compare/save/contact.
- Switch category tabs.
- Use city/locality chips.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Keep SEO pages clean and content-rich without bloating the UI. Land/plot pages should show legal filters prominently.

## Do not omit

- SEO heading
- Category-specific filter chips
- Listings grid
- Plot-on-Demand fallback
