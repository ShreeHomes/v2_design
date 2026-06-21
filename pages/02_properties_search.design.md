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

# Properties Search Results — Google Stitch Page Design

- **Route:** `/properties`
- **Source component:** `pages/Properties.jsx`
- **Primary users:** Visitor and buyer
- **Goal:** Let users filter land/plot and secondary properties quickly while preserving privacy-safe contact.

## Stitch prompt

Design a polished, responsive web page for **Properties Search Results** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Header with search summary and editable search bar.
- Desktop two-column layout: left filter sidebar, right results grid/list.
- Mobile sticky filter button opens sheet/drawer.
- Sort dropdown top-right.
- Map placeholder panel optional on desktop/tablet.
- Persistent compare drawer at bottom.
- Empty state with Plot-on-Demand CTA.

## Required data/content blocks

- Land/plot filter group: city, sector, locality, price, area, area unit, facing, road width, corner plot, registry available, mutation available, ownership type, verified documents, verified owner.
- Secondary filters: BHK, furnishing, availability, owner/agent/builder.
- Result cards show image, price, title, address, area, BHK when applicable, bathrooms when applicable, land legal highlights, badges.
- Pagination or infinite-load pattern.

## Required actions and interactions

- Filter changes update results.
- Sort changes results.
- Save favorite requires login.
- Compare add/remove up to 4.
- Contact CTA prompts login or creates lead depending auth state.
- Clear filters resets search.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Make filters dense but clean. Use accordion groups and chips. Results should be scannable with verified status visible in first glance.

## Do not omit

- All land-specific filters
- Verified badges
- Compare action
- Save action
- Contact privacy CTA
- Empty state with Plot-on-Demand
