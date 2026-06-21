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

# Public Info, Directories, Blog, Calculator — Google Stitch Page Design

- **Route:** `/about, /contact, /faq, /blog, /blog/:slug, /agents, /agents/:id, /offices, /offices/:id, /emi-calculator, /privacy, /terms, /recommendations`
- **Source component:** `multiple pages`
- **Primary users:** Visitor and logged-in users
- **Goal:** Provide support, credibility, SEO content, agent/office discovery, and utility pages.

## Stitch prompt

Design a polished, responsive web page for **Public Info, Directories, Blog, Calculator** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Consistent public page header.
- Content cards with icons.
- Directory pages with filters/search and profile cards.
- Profile pages with hero, stats, listings, contact CTA.
- Blog listing with category cards and article detail.
- Calculator page with form and results card.
- Legal pages readable with table of contents.

## Required data/content blocks

- Agent cards: photo, name, city, experience, listing count, verified badge.
- Office cards: office name, city/state, agent count, listing count, verification role.
- Contact details and support form.
- FAQ accordions.
- EMI calculator fields and result breakdown.

## Required actions and interactions

- Directory filters.
- Open profile.
- Contact support submit.
- FAQ accordion toggle.
- Blog post open.
- Calculator compute.
- Recommendation page property actions.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Public support pages should be warm, trustworthy, and easy to read. Avoid dashboard density.

## Do not omit

- Agent/office profiles
- FAQ accordion
- Legal readability
- Calculator result card
