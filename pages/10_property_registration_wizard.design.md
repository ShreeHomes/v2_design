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

# Property Registration Wizard — Google Stitch Page Design

- **Route:** `/dashboard/properties/new and /dashboard/property/new`
- **Source component:** `pages/dashboard/PropertyRegistrationWizard.jsx`
- **Primary users:** Owner, agent, office, admin
- **Goal:** Let authorized users add a verified property through a strict 7-step process.

## Stitch prompt

Design a polished, responsive web page for **Property Registration Wizard** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Desktop: stepper left/top, form center, live checklist summary right.
- Mobile: compact progress bar, one step at a time, sticky footer actions.
- Steps: Basic, Location, Property Details, Amenities, Images, Documents, Review & Submit.
- Review page shows missing requirements clearly.
- Success page after submit.

## Required data/content blocks

- Basic: title, category, listing type, description, highlights.
- Location: country, state, district, city, sector, locality, pincode, address, lat/lng, editable map pin confirmation.
- Land/plot fields: price, area, area unit, facing, road width, corner plot, ownership type, registry, mutation, khatiyan, jamabandi, khasra, survey number.
- Building fields for flat/house/villa: bedrooms, bathrooms, balconies, furnishing, property age, floor.
- Amenities/features.
- Images: upload, preview, delete, reorder, primary, minimum 5.
- Documents: Registry, Jamabandi, Khatiyan, Mutation, Khasra, Survey Number, Ownership Proof, Tax Receipt.
- Submit for verification.

## Required actions and interactions

- Save draft.
- Next/back step.
- Upload images/documents.
- Reorder images.
- Confirm map pin.
- Submit only when requirements pass.
- Show toasts and backend errors.
- Agent cannot publish directly.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Make this feel like a guided legal onboarding flow. Strong checklists, progress, reassuring copy.

## Do not omit

- Minimum 5 image rule
- Required document checklist
- Dynamic land vs flat fields
- Map pin confirmation
- Review checklist
- Submit for verification
