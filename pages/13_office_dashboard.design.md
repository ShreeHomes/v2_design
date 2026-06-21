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

# Office Dashboard Pages — Google Stitch Page Design

- **Route:** `/dashboard/office/verification, /dashboard/office/crm-leads, /dashboard/office/site-visits`
- **Source component:** `OfficeVerification.jsx, OfficeCrmLeads.jsx, OfficeVisitsQueue.jsx`
- **Primary users:** Office user and admin
- **Goal:** Support first-level verification, document review, booking records, lead assignment proposal, and site visit operations.

## Stitch prompt

Design a polished, responsive web page for **Office Dashboard Pages** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Office verification queue with tabs: pending property, document review, verified awaiting publish, rejected, bookings.
- Document review dialog with preview metadata, remarks, verify/reject actions.
- CRM leads table with propose assignment dialog.
- Site visits queue with accept/reject and assign agent.
- Fast approval candidates section.

## Required data/content blocks

- Property status, owner/agent info, missing requirements, document list, remarks.
- Booking record fields: property, buyer, phone, agent, amount, date, status.
- Lead detail: source, contact history, property, buyer, status, assignment.
- Site visit detail: property, buyer, desired time, location, notes.

## Required actions and interactions

- Verify document.
- Reject document with reason.
- Approve property at office level.
- Reject property with remarks.
- Create/update booking.
- Propose lead assignment.
- Accept/reject site visit.
- Assign agent.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Office UI should feel like a work queue. Use badges, review dialogs, and clear audit copy.

## Do not omit

- Document review
- Office approve/reject
- Remarks
- Booking records
- Lead assignment proposal
- Site visit queue
