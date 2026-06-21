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

# Property Detail Page — Google Stitch Page Design

- **Route:** `/properties/:id`
- **Source component:** `pages/PropertyDetail.jsx`
- **Primary users:** Visitor, buyer, owner/agent/admin context
- **Goal:** Present a premium verified property detail page with legal confidence, contact privacy, gallery, and lead actions.

## Stitch prompt

Design a polished, responsive web page for **Property Detail Page** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Top bento gallery: large primary image and secondary thumbnails.
- Sticky summary/contact panel on desktop; bottom CTA bar on mobile.
- Property title, price, location, badges, status.
- Land/plot attributes section.
- Legal/document verification panel.
- Description/highlights/amenities.
- Location section with address, landmarks, map pin placeholder.
- Owner/agent card with masked contact.
- Similar properties carousel/grid.
- Audit/status timeline visible to authorized roles only.

## Required data/content blocks

- Property ID, property type, listing type, price, area, area unit, BHK/bathrooms where applicable, balconies/furnishing/floor/facing.
- Land fields: road width, corner plot, registry, mutation, khatiyan, jamabandi, khasra, survey number, ownership type.
- Document badges with statuses.
- Contact analytics hooks: views/contact/call/WhatsApp/site visit.
- Gallery modal with fullscreen mode.

## Required actions and interactions

- Open fullscreen gallery.
- Save/unsave property.
- Add/remove compare.
- Reveal phone after login/lead creation.
- WhatsApp click creates event.
- Book site visit opens modal/form.
- Back to search.
- Authorized users can view status/audit info.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Make this page feel like a verified listing dossier. Legal confidence should be visually strong without feeling bureaucratic.

## Do not omit

- Bento gallery
- Contact masking/reveal flow
- Document verification panel
- Site visit action
- Similar properties
- Responsive sticky CTA
