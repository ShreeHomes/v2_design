# Frontend Route Inventory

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
