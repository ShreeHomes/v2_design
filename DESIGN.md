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

# DESIGN.md — Google Stitch Design Specification for ShreeHomes

This file is written for Google Stitch / AI UI generation. It documents the visual system, page-by-page UX requirements, states, interactions, and role-specific flows for the current React frontend.

The product is a land/plot-first real-estate portal. Phase 1 must highlight verified land/plot listings, verified owners, verified documents, office/admin approval, CRM, plot-on-demand, privacy-safe contact, and role dashboards. The uploaded architecture says the homepage, search filters, listing forms, and admin workflows should highlight land/plot use cases first, while apartment/flat/house/villa/commercial/PG remain secondary modules. It also defines public pages, dashboards, property wizard, office/admin workflows, CRM, plot-on-demand, and security/privacy requirements.

## How to use this in Google Stitch

1. Start a Stitch project for a responsive web app.
2. Import or paste this `DESIGN.md` as the project design source.
3. Generate the global components first: navbar, footer, search bar, cards, badges, dashboard shell, tables, dialogs, drawers, forms.
4. Generate pages one route group at a time using the page specs below.
5. Keep all CTAs and form fields listed here; do not simplify away workflows.
6. Create desktop, tablet, and mobile variants for every public page and every dashboard page.

## Product-level UX principles

- **Land/plot-first:** The most important visual story is legal confidence for land/plot transactions.
- **Trust before conversion:** Every property card/detail page should show owner/document/office/admin verification state clearly.
- **Privacy-safe contact:** Contact reveal should look intentional and gated, not like a public phone dump.
- **Operational transparency:** Office/admin verification flows should show status, remarks, audit trail, and next action.
- **Fast search:** Filters should feel structured, not crowded. Land filters must be prominent.
- **Role clarity:** Buyer, owner, agent, office, and admin dashboards must look different enough that users understand their job immediately.
- **Mobile-first, premium desktop:** Mobile should prioritize search, filters, contact, and wizard steps. Desktop can show richer panels.

## Global visual direction

Create a premium Indian land/plot marketplace look: warm limestone background, deep forest green text, clay/gold accents, crisp white cards, confident typography, generous spacing, soft elevation, trust badges, and subtle map/land imagery. Avoid generic blue SaaS dashboards. The feel should be closer to a verified property advisory platform than a classified listing site.

## Global components

### Navbar

- Desktop: sticky top, logo left, mega navigation center, auth/dashboard actions right.
- Menus: Buy, Rent, Commercial, PG/Hostel, Plot/Land, Agents, Offices, Blog, More.
- Hover: dropdown mega panel with location links, quick filters, and CTA cards.
- Mobile: hamburger drawer with role-aware actions, search shortcut, login/dashboard button.
- Always include Plot-on-Demand CTA as a highlighted pill.

### Footer

- Columns: Company, Properties, Resources, Legal, Contact.
- Include links to About, Contact, Privacy, Terms, FAQ, Blog, Agents, Offices, Plot-on-Demand.
- Add trust summary: Verified Owners, Verified Documents, Office Checked, Admin Approved.

### Search module

- Tabs: Buy, Rent, Commercial, PG/Hostel, Plot/Land.
- Inputs: location, property type, budget, BHK, keyword, land filters shortcut.
- Suggestions: recent searches, popular locations, land-focused chips.
- Search button: large, high-contrast, with icon.

### Cards and badges

- Property cards must show image, title, price, location, area, category, listing type, owner type, image count, verified owner badge, verified documents badge, office checked badge, compare/save/contact actions.
- Badges: verified owner, verified documents, office checked, admin approved, fast approval, pending verification, rejected, booked, sold.
- Never show full phone/email on public cards.

### Dashboard shell

- Sidebar with role-aware modules.
- Top bar: page title, notifications, profile, role badge, quick create/search.
- Mobile: collapsible drawer navigation.
- Cards: KPI row, status kanban, pending actions, recent activity.

### Forms

- Use clear section headers, helper text, inline validation, summary panel, and sticky footer actions.
- Required fields should be obvious.
- For land/plot fields, legal/document language must be plain and confidence-building.

### Tables

- Desktop tables with search, filters, status badges, row actions.
- Mobile transforms into cards.
- Empty states include CTA and next step.

### Dialogs/drawers

- Use dialogs for approvals/rejections, document review, lead assignment, image gallery.
- Use bottom drawers on mobile for filters, compare, and quick contact.

## Shared interaction states

For every clickable element: hover, active, focus-visible, disabled, loading, success, error.
For every async page: skeleton loading, empty state, error state, retry action.
For every form: pristine, invalid, submitting, saved draft, submitted.
For every role page: unauthorized state, no-data state, and success state.


# Route Inventory

| Route | Page | Source | Notes |
|---|---|---|---|
| `/` | Home | `pages/Home.jsx` | Public visitor/buyer/owner/agent/admin entry |
| `/properties` | Properties Search Results | `pages/Properties.jsx` | Public search/browse |
| `/properties/:id` | Property Detail | `pages/PropertyDetail.jsx` | Public + logged-in buyer contact flow |
| `/compare` | Compare | `pages/Compare.jsx` | Visitor/buyer compare up to 4 |
| `/recommendations` | Recommendations | `pages/Recommendations.jsx` | Buyer discovery |
| `/plot-on-demand` | Plot On Demand | `pages/PlotOnDemand.jsx` | Buyer demand capture |
| `/plots` | Plots | `pages/Plots.jsx` | Land/plot-first search page |
| `/land-for-sale-in-:city` | City Land Listings | `pages/CityListings.jsx` | SEO city landing |
| `/plots-for-sale-in-:city` | City Plot Listings | `pages/CityListings.jsx` | SEO city landing |
| `/buy` | Buy Category Landing | `pages/CategoryLanding.jsx` | Category landing |
| `/rent` | Rent Category Landing | `pages/CategoryLanding.jsx` | Category landing |
| `/commercial` | Commercial Category Landing | `pages/CategoryLanding.jsx` | Category landing |
| `/pg-hostel` | PG/Hostel Category Landing | `pages/CategoryLanding.jsx` | Category landing |
| `/plot-land` | Plot/Land Category Landing | `pages/CategoryLanding.jsx` | Category landing |
| `/agents` | Agents Directory | `pages/Agents.jsx` | Public agent directory |
| `/agents/:id` | Agent Profile | `pages/AgentProfile.jsx` | Agent detail + listings |
| `/offices` | Offices Directory | `pages/Offices.jsx` | Public office directory |
| `/offices/:id` | Office Profile | `pages/OfficeProfile.jsx` | Office detail + agents/listings |
| `/login` | Login | `pages/Login.jsx` | Email/password, phone OTP, Google auth |
| `/forgot-password` | Forgot Password | `pages/ForgotPassword.jsx` | Password reset |
| `/register` | Register | `pages/Register.jsx` | Buyer/owner/agent registration |
| `/about` | About | `pages/About.jsx` | Static trust page |
| `/contact` | Contact | `pages/Contact.jsx` | Support/contact form |
| `/privacy` | Privacy Policy | `pages/PrivacyPolicy.jsx` | Legal |
| `/terms` | Terms | `pages/Terms.jsx` | Legal |
| `/faq` | FAQ | `pages/FAQ.jsx` | Support |
| `/blog` | Blog | `pages/Blog.jsx` | Insights listing |
| `/blog/:slug` | Blog Post | `pages/BlogPost.jsx` | Article detail |
| `/emi-calculator` | EMI Calculator | `pages/EMICalculator.jsx` | Financial utility |
| `/dashboard` | Dashboard Overview | `pages/dashboard/Overview.jsx` | Role-specific dashboard |
| `/dashboard/properties` | My Properties | `pages/dashboard/MyProperties.jsx` | Owner/agent/admin listing management |
| `/dashboard/properties/new` | Property Registration Wizard | `pages/dashboard/PropertyRegistrationWizard.jsx` | Add property 7-step flow |
| `/dashboard/property/new` | Property Registration Wizard Alias | `pages/dashboard/PropertyRegistrationWizard.jsx` | Add property alias |
| `/dashboard/appointments` | Appointments | `pages/dashboard/Appointments.jsx` | Buyer/agent/office visit schedule |
| `/dashboard/saved` | Saved Properties | `pages/dashboard/SavedProperties.jsx` | Buyer saved listings |
| `/dashboard/plot-demands` | Buyer Plot Demands | `pages/dashboard/PlotDemandsDashboard.jsx` | Buyer demand tracking |
| `/dashboard/admin/approvals` | Admin Final Approvals | `pages/dashboard/AdminApprovals.jsx` | Final approval / fast approval / audit |
| `/dashboard/office/verification` | Office Verification | `pages/dashboard/OfficeVerification.jsx` | Office document/property verification |
| `/dashboard/office/site-visits` | Office Site Visits Queue | `pages/dashboard/OfficeVisitsQueue.jsx` | Office visit acceptance/assignment |
| `/dashboard/agent/visits` | Agent My Visits | `pages/dashboard/AgentMyVisits.jsx` | Agent assigned visits |
| `/dashboard/office/crm-leads` | Office CRM Leads | `pages/dashboard/OfficeCrmLeads.jsx` | Office lead assignment proposal |
| `/dashboard/admin/lead-assignments` | Admin Lead Assignments | `pages/dashboard/AdminLeadAssignments.jsx` | Admin assignment approval |
| `/dashboard/security/mfa` | MFA Security | `pages/dashboard/AdminMfa.jsx` | MFA enrollment/disable |
| `/dashboard/admin/analytics` | Admin Analytics | `pages/dashboard/AdminAnalytics.jsx` | Analytics and performance |
| `/dashboard/admin/users` | Admin Users/Offices/Agents | `pages/dashboard/AdminUsers.jsx` | Control plane |
| `/dashboard/admin/system` | Admin System Jobs | `pages/dashboard/AdminSystem.jsx` | Maintenance jobs |
| `/dashboard/trending` | Trending Leaderboard | `pages/dashboard/TrendingLeaderboard.jsx` | Trending/featured management |
| `/dashboard/leads` | Leads | `pages/dashboard/Leads.jsx` | CRM pipeline |
| `/dashboard/notifications` | Notifications | `pages/dashboard/Notifications.jsx` | Notification inbox |
| `/dashboard/admin/audit-logs` | Audit Logs | `pages/dashboard/AuditLogs.jsx` | Security/audit trail |
| `/dashboard/admin/blog` | Blog Management | `pages/dashboard/BlogManagement.jsx` | CMS management |

# Page-by-page Stitch Designs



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


---

# Compare Page — Google Stitch Page Design

- **Route:** `/compare`
- **Source component:** `pages/Compare.jsx`
- **Primary users:** Visitor and buyer
- **Goal:** Compare up to four properties side-by-side with land/plot-specific fields.

## Stitch prompt

Design a polished, responsive web page for **Compare Page** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Hero/header with selected count.
- Horizontal comparison table on desktop; swipe cards on mobile.
- Column per property with image/title/price/actions.
- Feature rows grouped by price/location/land/legal/amenities.
- Empty state explaining how to add properties.

## Required data/content blocks

- Compare fields: price, area, area unit, location, bedrooms, bathrooms, amenities, facing, road width, corner plot, registry, mutation, ownership type, verified owner, verified documents.
- Remove property action.
- View detail action.
- Contact action with privacy rules.

## Required actions and interactions

- Remove one property updates table.
- Clear all.
- View details.
- Contact/reveal gated by login.
- Mobile swipe/scroll is smooth.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Use clean comparison table with sticky first column on desktop and card-based rows on mobile.

## Do not omit

- Up to 4 properties
- Land legal rows
- Verified statuses
- Empty state


---

# Plot-on-Demand Page — Google Stitch Page Design

- **Route:** `/plot-on-demand`
- **Source component:** `pages/PlotOnDemand.jsx`
- **Primary users:** Buyer and visitor
- **Goal:** Capture buyer demand when inventory does not match their need.

## Stitch prompt

Design a polished, responsive web page for **Plot-on-Demand Page** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Hero with example sentence: “I need 1000 sq yard plot near XYZ highway under ₹30 lakh.”
- Two-column layout: form left, explanation/matching cards right.
- Mobile single-column.
- Success state after submission with next steps.
- Trust section explaining admin/agent matching.

## Required data/content blocks

- Fields: budget, area, area unit, location, purpose, timeframe, preferred road width, facing preference, contact phone, buyer note.
- Consent/privacy note.
- Examples of matched demands.
- Process: submit demand → admin review → agent/office assignment → matching listings.

## Required actions and interactions

- Submit demand.
- Login/register prompt if required.
- Form validation.
- Show confirmation and dashboard link.
- Handle duplicate/retry state.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Make this a high-conversion concierge flow, not just a form. Emphasize “we source verified plots.”

## Do not omit

- Budget/area/location/purpose/timeframe fields
- Homepage-style CTA feel
- Success state
- Privacy/consent note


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


---

# Auth Pages: Login, Register, Forgot Password — Google Stitch Page Design

- **Route:** `/login, /register, /forgot-password`
- **Source component:** `pages/Login.jsx, pages/Register.jsx, pages/ForgotPassword.jsx`
- **Primary users:** Visitor, buyer, owner, agent, office/admin users
- **Goal:** Authenticate users through email/password, phone OTP, and Google login using app-owned auth.

## Stitch prompt

Design a polished, responsive web page for **Auth Pages: Login, Register, Forgot Password** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Split layout on desktop: left trust panel, right auth form.
- Mobile centered form with compact trust strip.
- Login tabs/options: email/password, phone OTP, Google login if configured.
- Register form with role selection: buyer, owner, agent.
- Forgot password reset steps.
- Error/success toasts.

## Required data/content blocks

- Email, password, remember me, forgot password.
- Phone number and OTP fields.
- Google login button only once.
- Name, email, phone, password, user role for register.
- Terms/privacy checkbox.
- Role explanation cards.

## Required actions and interactions

- Login redirects by role to dashboard.
- Phone OTP send/verify.
- Google auth posts credential to backend.
- Register creates user and redirects/asks verification.
- Forgot password request and reset.
- Field validation and disabled submit while loading.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Trustworthy and clean. No Emergent buttons/scripts. One Google button only, labelled clearly.

## Do not omit

- No duplicate Google buttons
- No Emergent branding
- Role selection
- OTP state
- Forgot password state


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


---

# Dashboard Overview — Google Stitch Page Design

- **Route:** `/dashboard`
- **Source component:** `pages/dashboard/Overview.jsx`
- **Primary users:** Buyer, owner, agent, office, admin
- **Goal:** Give every role a clear operational home with next-best actions.

## Stitch prompt

Design a polished, responsive web page for **Dashboard Overview** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Role-aware welcome hero.
- KPI cards.
- Process timeline: Draft → Verification → Published → Sold.
- Pending actions panel.
- Recent activity panel.
- Quick action cards based on role.
- Mobile cards stack.

## Required data/content blocks

- Buyer: saved, inquiries, site visits, plot demands.
- Owner/Agent: my listings, verification status, leads, visits.
- Office: pending verification, bookings, CRM.
- Admin: approvals, users, analytics, audit.

## Required actions and interactions

- Quick action navigation.
- Open pending items.
- Refresh stats.
- Role badge dropdown.
- Notification bell.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Dashboards should feel efficient, not decorative. Use clear status colors and actionable cards.

## Do not omit

- Role-specific content
- Next actions
- Process timeline
- KPI cards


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


---

# Buyer Dashboard Pages — Google Stitch Page Design

- **Route:** `/dashboard/saved, /dashboard/appointments, /dashboard/plot-demands`
- **Source component:** `SavedProperties.jsx, Appointments.jsx, PlotDemandsDashboard.jsx`
- **Primary users:** Buyer
- **Goal:** Let buyers manage saved properties, inquiries, site visits, and plot demands.

## Stitch prompt

Design a polished, responsive web page for **Buyer Dashboard Pages** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Saved properties grid with cards.
- Appointments/site visits list with status timeline.
- Plot demands cards with matching/status info.
- Empty states with CTAs back to search or Plot-on-Demand.
- Mobile-first card layout.

## Required data/content blocks

- Saved property cards with verification badges.
- Visit status: requested, scheduled, confirmed, completed, no-show, cancelled.
- Plot demand status, budget, area, location, assigned agent/office if available.
- Contact/reveal history if available.

## Required actions and interactions

- Remove saved property.
- Open property detail.
- Book/reschedule/cancel appointment where allowed.
- Create new plot demand.
- View matching properties.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Buyer pages should be simple and reassuring; avoid admin-style complexity.

## Do not omit

- Saved properties
- Appointments
- Plot demand status
- Empty CTAs


---

# Agent/Owner Dashboard Pages — Google Stitch Page Design

- **Route:** `/dashboard/properties, /dashboard/leads, /dashboard/agent/visits`
- **Source component:** `MyProperties.jsx, Leads.jsx, AgentMyVisits.jsx`
- **Primary users:** Owner and agent
- **Goal:** Let owners/agents manage listings, leads, and site visits without approval powers.

## Stitch prompt

Design a polished, responsive web page for **Agent/Owner Dashboard Pages** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- My properties table/cards with status badges.
- Lead management kanban/list.
- Assigned visits list with OTP verification actions.
- CTA to add property.
- Status filters and search.

## Required data/content blocks

- Property lifecycle: draft, pending verification, verified, published, under negotiation, booked, sold, archived, rejected.
- Lead statuses: New, Contacted, Interested, Site Visit Scheduled, Negotiation, Booked, Sold, Lost.
- Verification notes and next step.
- Visit actions: start/complete/verify OTP.

## Required actions and interactions

- Edit/request delete property.
- View verification status.
- Add new property.
- Transition lead status.
- Add note/follow-up.
- Update assigned visit.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Operational but not overwhelming. Use clear “what to do next” cards.

## Do not omit

- Agent cannot publish directly
- Verification status
- Lead pipeline
- Assigned visits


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


---

# Notifications, Blog/CMS, Trending, Audit Utility Pages — Google Stitch Page Design

- **Route:** `/dashboard/notifications, /dashboard/admin/blog, /dashboard/trending, /dashboard/admin/audit-logs`
- **Source component:** `Notifications.jsx, BlogManagement.jsx, TrendingLeaderboard.jsx, AuditLogs.jsx`
- **Primary users:** Logged-in users; admin/office where applicable
- **Goal:** Support operational messaging, content management, trending/featured operations, and audit visibility.

## Stitch prompt

Design a polished, responsive web page for **Notifications, Blog/CMS, Trending, Audit Utility Pages** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Notifications inbox with read/unread filter.
- Blog CMS list/editor form.
- Trending leaderboard table/cards.
- Audit logs filter/table.
- Mobile cards and desktop tables.

## Required data/content blocks

- Notification title/body/type/status/time.
- Blog title/slug/excerpt/body/status.
- Trending property metrics and feature toggles.
- Audit log actor/action/entity/timestamp/remarks.

## Required actions and interactions

- Mark notification read.
- Mark all read.
- Create/update/delete blog post.
- Toggle featured/trending.
- Filter audit logs.
- Open entity detail from audit row.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

Use compact utility-page designs consistent with dashboard shell.

## Do not omit

- Read/unread states
- CMS editor
- Trending toggles
- Audit filters


---

# Global Responsive, Accessibility, Empty/Error States — Google Stitch Page Design

- **Route:** `All pages`
- **Source component:** `shared components`
- **Primary users:** All users
- **Goal:** Define non-negotiable responsive and accessibility behavior across generated screens.

## Stitch prompt

Design a polished, responsive web page for **Global Responsive, Accessibility, Empty/Error States** in the ShreeHomes land/plot-first real-estate portal. Use the global design system from `DESIGN.md`: warm limestone background, deep green typography, clay/gold accents, premium card layouts, trust badges, responsive behavior, accessible focus states, and role-aware UI. Preserve every feature and action listed below.

## Required layout

- Mobile: single-column, sticky bottom actions, drawers for filters/navigation.
- Tablet: two-column where useful.
- Desktop: max-width layout, sidebars, data tables.
- Dashboard: collapsible sidebar.
- Public pages: sticky navbar and footer.

## Required data/content blocks

- Skeletons for page load.
- Empty states with icon, reason, and CTA.
- Error states with retry.
- Toast notifications.
- Focus-visible outlines.
- ARIA labels for inputs, buttons, dropdowns, dialogs.

## Required actions and interactions

- Escape closes modals/drawers/dropdowns.
- Enter submits focused form when valid.
- Tab order logical.
- Dropdowns keyboard navigable.
- Dialogs trap focus.
- Buttons have loading/disabled states.

## States to design

- Loading skeleton.
- Empty/no-data state.
- API error state with retry.
- Validation error state where forms exist.
- Mobile, tablet, desktop variants.
- Keyboard focus and screen-reader friendly labels.

## Visual notes

No page should look broken with no data. Empty states must guide users to next action.

## Do not omit

- Responsive variants
- Accessible modals/dropdowns
- Keyboard navigation
- Loading/empty/error states


---

# Stitch component checklist

Create these reusable components before individual pages:

- `AppNavbar` with mega menu, mobile drawer, role-aware login/dashboard button, Plot-on-Demand CTA.
- `AppFooter` with legal/resource links and trust summary.
- `MegaSearchBar` with tabs, suggestions, filters, recent searches.
- `PropertyCard` with all property/land badges and actions.
- `TrustBadgeStrip` and `VerificationBadge`.
- `CompareDrawer` and `CompareTable`.
- `DashboardShell` with sidebar, topbar, notification bell, profile menu.
- `StatusBadge` for lifecycle/lead/document statuses.
- `DataTable` with mobile card fallback.
- `ReviewDialog` for approve/reject/remarks.
- `UploadDropzone` for images and documents.
- `MapPinPicker` with autocomplete placeholder and manual pin confirmation.
- `LeadPipeline` status component.
- `AnalyticsKpiCard` and chart card.
- `EmptyState`, `ErrorState`, `SkeletonCard`.

# Must-have UX details

- Every button must have hover, active, disabled, loading, and focus-visible states.
- Every dropdown must support click, hover where appropriate, keyboard navigation, escape close, outside click close.
- Every modal must trap focus and have clear primary/secondary actions.
- Every page must have mobile, tablet, desktop layouts.
- Every role dashboard must hide unauthorized actions.
- Do not expose full phone/email until lead/contact reveal rules are satisfied.
- Do not show AI chatbot/Emergent/PostHog hardcoded UI.
- Google login appears exactly once and only if configured.

# Design QA before handoff

- Verify all routes listed in the route inventory have a Stitch screen.
- Verify land/plot workflows dominate homepage, search, wizard, admin/office pages.
- Verify admin/office pages have explicit approval/rejection/remarks dialogs.
- Verify buyer pages include saved properties, appointments, and plot demands.
- Verify owner/agent pages include my properties, add property, leads, visits.
- Verify empty states are actionable.
- Verify forms include inline validation and required markers.
- Verify visual hierarchy is clear on mobile.
