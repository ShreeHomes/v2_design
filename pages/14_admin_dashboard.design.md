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

# Admin Dashboard Pages — Google Stitch Page Design

- **Route:** `/dashboard/admin/*`
- **Source component:** `AdminApprovals.jsx, AdminUsers.jsx, AdminAnalytics.jsx, AdminLeadAssignments.jsx, AdminSystem.jsx, AuditLogs.jsx, BlogManagement.jsx, TrendingLeaderboard.jsx, AdminMfa.jsx`
- **Primary users:** Admin and super admin
- **Goal:** Give admin final control over approvals, users, offices, agents, CRM, analytics, audit, settings, content, and system jobs.

## Stitch prompt

Design a polished, responsive web page for **Admin Dashboard Pages** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Admin control-plane layout with dense tabs/cards.
- Final approval queue: pending final approval, fast approval candidates, random audit/reverification.
- Users/agents/offices management with CRUD dialogs.
- CRM lead assignment approval.
- Analytics dashboard with charts/cards.
- Audit logs filterable table.
- Blog/content management.
- Trending/featured management.
- System jobs panel.
- MFA security panel.

## Required data/content blocks

- Approval cards show property, documents, owner, office remarks, risk flags, actions.
- User table with role/status/verification.
- Office and agent management forms.
- Analytics: views, contacts, phone reveals, WhatsApp clicks, site visits, lead conversion.
- Audit fields: actor, role, action, entity, timestamp, request id, remarks.
- System jobs: rebuild search, recompute trending, clear cache, snapshot DB stats.

## Required actions and interactions

- Approve/reject/publish property.
- Mark in-process.
- Feature/trending/boost property.
- Approve/reject agents/users.
- Create/edit/delete office.
- Edit user role/status.
- Approve/reject lead assignment.
- Run maintenance job.
- Enable/disable MFA.
- Filter/export audit logs with safeguards.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Admin UI can be denser but must still be elegant. Use status-first design, strong tables, and safe destructive confirmations.

## Do not omit

- Final approval queue
- Fast approval/random audit
- Users/agents/offices CRUD
- CRM assignment approval
- Analytics
- Audit logs
- System jobs
- MFA
