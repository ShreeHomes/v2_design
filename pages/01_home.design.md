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

# Homepage — Google Stitch Page Design

- **Route:** `/`
- **Source component:** `pages/Home.jsx`
- **Primary users:** Visitor, buyer, owner, agent, office, admin
- **Goal:** Create instant trust, drive search, highlight verified land/plot inventory and Plot-on-Demand.

## Stitch prompt

Design a polished, responsive web page for **Homepage** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Sticky navbar and hero with premium land/plot background image/video overlay.
- Large multi-tab MegaSearchBar in hero: Buy, Rent, Commercial, PG/Hostel, Plot/Land.
- TrustBadgeStrip directly under hero: Verified Owners, Verified Documents, Office Checked, Admin Approved.
- Prominent Plot-on-Demand section above fold with example request.
- Featured verified land/plot listings grid.
- Popular locations/city cards: Gurgaon, Noida, Delhi, Bangalore, Mumbai and local priority cities.
- How verification works timeline: owner verification → document upload → office check → admin publish.
- Featured agents and featured offices sections.
- Why Choose Us cards and footer.

## Required data/content blocks

- Search tab state and recent/suggested searches.
- Property cards with verification badges and compare/save/view CTAs.
- Plot-on-Demand CTA card with budget/area/location microcopy.
- Public stats: verified listings, trusted agents/offices, successful leads, sold/booking count.
- Hero trust copy focused on land legality and operational verification.

## Required actions and interactions

- Click search should go to `/properties` with filters.
- Click Plot-on-Demand goes to `/plot-on-demand`.
- Click property card opens `/properties/:id`.
- Compare button adds to persistent compare drawer.
- Agent/office cards open profile pages.
- Navbar mega menus open on hover/click and close on blur/escape.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Use cinematic but readable hero. Cards should feel premium, not cluttered. Use soft earth tones and strong green CTA buttons.

## Do not omit

- Plot-on-Demand CTA
- Verification-process explanation
- Featured agents/offices
- Compare buttons
- Verified owner/document badges
