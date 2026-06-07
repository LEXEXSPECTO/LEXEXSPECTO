# Software Requirements Specification (SRS)
# Law Firm Management Platform — The Lex Exspecto
**Version:** 1.1.0  
**Date:** June 2026  
**Classification:** Confidential — Internal Development Use Only  
**Prepared for:** The Lex Exspecto, Kolkata, West Bengal  
**Document Type:** Production-Ready SRS  

---

## Revision Note — v1.1.0 (scope reduction)

The following capabilities were **removed from scope** by client direction:

1. **Push notifications (FCM / Firebase Cloud Messaging)** — removed entirely. Notifications are **in-app only**, delivered via Supabase Realtime. Affects FR-COMM-022, FR-MOB-005 (now in-app deep links), §7.3, §12.3, Appendix B.
2. **Outbound email (Resend / SMTP)** — removed entirely. No platform-sent email: no welcome/invoice/receipt/newsletter/consultation/report-delivery emails. Supabase's built-in auth emails (password reset/confirmation) are unaffected. Affects FR-WEB-036/037, FR-WEB-038..040 (Newsletter module removed), FR-BILL-016/022, FR-COMM-016/017/023, FR-ANA-021, FR-DOC-024, §7.3, §9.2.
3. **Online payments (Razorpay gateway)** — removed. **Offline payment recording is retained** (NEFT, cheque, cash, UPI/card reference). Invoicing, GST, balances, AR aging and financial reports are unaffected. Affects FR-BILL-020, FR-CP-006, §6.2.10, §7.3, §9.2, §11.1, Appendix B.

Removed/renamed requirement IDs are annotated inline. The "FINAL REQUIREMENTS" clause in the footer is superseded by this approved revision.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Requirements](#2-business-requirements)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [User Roles & Permissions](#5-user-roles--permissions)
6. [Database Design](#6-database-design)
7. [Supabase Architecture](#7-supabase-architecture)
8. [Flutter Architecture](#8-flutter-architecture)
9. [API Design](#9-api-design)
10. [Dashboard Wireframes](#10-dashboard-wireframes)
11. [Website CMS Structure](#11-website-cms-structure)
12. [Mobile App Structure](#12-mobile-app-structure)
13. [Security Architecture](#13-security-architecture)
14. [MVP Roadmap](#14-mvp-roadmap)
15. [Future Enhancements](#15-future-enhancements)
16. [Development Timeline](#16-development-timeline)

---

## 1. Executive Summary

### 1.1 Project Overview

The Lex Exspecto Law Firm Management Platform is a production-ready, full-stack legal technology ecosystem built on Flutter and Supabase. The platform delivers six integrated portals — a public-facing website, an admin dashboard, a lawyer portal, a staff portal, a client portal, and a cross-platform mobile application — all governed by a single Supabase backend with PostgreSQL, real-time subscriptions, row-level security, and role-based access control.

### 1.2 Platform Components

| Component | Platform | Primary Users |
|---|---|---|
| Public Website | Flutter Web | Prospective clients, visitors |
| Admin Dashboard | Flutter Web | Super Admin, Managing Partner |
| Lawyer Portal | Flutter Web + Mobile | Lawyers, Junior Associates |
| Staff Portal | Flutter Web + Mobile | Paralegals, Legal Assistants, Finance |
| Client Portal | Flutter Web + Mobile | Clients |
| Mobile Application | Flutter Android + iOS | All authenticated users |

### 1.3 Core Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Flutter 3.x (Web, Android, iOS) |
| State Management | Riverpod 2.x |
| Backend | Supabase (PostgreSQL 15) |
| Authentication | Supabase Auth (JWT + OAuth) |
| File Storage | Supabase Storage |
| Real-time | Supabase Realtime (WebSockets) |
| PDF Generation | Edge Functions + pdf-lib |
| E-Signature | Edge Functions + DocuSeal |
| Hosting | Cloudflare Pages |

### 1.4 Guiding Principles

- **Zero developer dependency for content** — Admin controls every word, image, and setting on the public website through the CMS.
- **Real-time by default** — Matter updates, messages, and notifications propagate instantly to all connected users.
- **Security-first** — Row-level security enforced at the database layer. No client can access another client's data under any circumstance.
- **Mobile-native** — All features available on Android and iOS with offline support for critical read operations.
- **Audit-complete** — Every create, update, and delete action is recorded with actor, timestamp, and delta.

---

## 2. Business Requirements

### 2.1 Firm Profile

| Field | Value |
|---|---|
| Firm Name | The Lex Exspecto |
| Location | Indira Nagar Block 3, Cossipore, Kolkata 700002 |
| Founded | 2026 |
| Practice Areas | 9 (Corporate, Litigation, ADR, Compliance, Documentation, Civil & Criminal, Property, Startup & MSME, Retainer) |
| Tagline | Legal Excellence • Legacy • Trust |

### 2.2 Business Goals

- **BR-01** — Establish a professional, SEO-optimised public web presence that converts visitors into consultation requests.
- **BR-02** — Centralise all case, client, billing, and document management into a single platform eliminating spreadsheets and email threads.
- **BR-03** — Provide clients with a secure self-service portal for case tracking, document access, invoices, and communication.
- **BR-04** — Automate time tracking, invoicing, and billing reminders to reduce revenue leakage.
- **BR-05** — Enforce compliance tracking (court deadlines, limitation periods, CLE credits) to eliminate missed dates.
- **BR-06** — Enable the firm to scale from its current size to 50+ attorneys without re-platforming.
- **BR-07** — Deliver a mobile-first experience so attorneys can manage matters from courtrooms and client sites.

### 2.3 Key Performance Indicators

| KPI | Target |
|---|---|
| Website load time | < 2.5 seconds (LCP) |
| Dashboard response | < 500 ms per API call |
| Mobile app launch | < 3 seconds cold start |
| System uptime | 99.9% monthly |
| Concurrent users | 500 simultaneous |
| Document upload | Up to 50 MB per file |
| Data retention | 10 years minimum |

---

## 3. Functional Requirements

### 3.1 Public Website

#### 3.1.1 Home Page
- **FR-WEB-001** — Hero section with headline, sub-headline, CTA button (Free Consultation), and background image/video managed via CMS.
- **FR-WEB-002** — Animated statistics bar (cases handled, attorneys, clients served, years in operation) with odometer effect.
- **FR-WEB-003** — Practice areas grid (9 cards) with icons, titles, and short descriptions linking to individual service pages.
- **FR-WEB-004** — Featured attorneys section (up to 6 cards) with photo, name, designation, and specialisation.
- **FR-WEB-005** — Client testimonial carousel with name, designation, photo, and review text.
- **FR-WEB-006** — Recent blog/articles section (3 latest posts).
- **FR-WEB-007** — Call-to-action banner with consultation booking button.
- **FR-WEB-008** — WhatsApp floating button linked to firm WhatsApp number.
- **FR-WEB-009** — Lead capture form (name, phone, email, brief description, preferred contact time).
- **FR-WEB-010** — Cookie consent banner (DPDP Act 2023 compliant).

#### 3.1.2 About Us Page
- **FR-WEB-011** — Firm story section with rich text content.
- **FR-WEB-012** — Mission, Vision, Core Values section.
- **FR-WEB-013** — Timeline of firm milestones.
- **FR-WEB-014** — Team grid with all attorneys and staff.
- **FR-WEB-015** — Awards and recognition gallery.
- **FR-WEB-016** — Bar Council memberships and affiliations.

#### 3.1.3 Practice Areas
- **FR-WEB-017** — Individual page for each of the 9 practice areas.
- **FR-WEB-018** — Each page contains: title, hero image, detailed description, sub-services list, relevant attorneys, related case results, and CTA.
- **FR-WEB-019** — Practice area schema markup (JSON-LD) for SEO.

#### 3.1.4 Attorneys Page
- **FR-WEB-020** — Attorney listing with filter by practice area and designation.
- **FR-WEB-021** — Individual attorney profile page: photo, bio, qualifications, Bar Council number, specialisations, languages spoken, LinkedIn, notable matters.

#### 3.1.5 Blog & Articles
- **FR-WEB-022** — Blog listing with search, category filter, and tag filter.
- **FR-WEB-023** — Individual article page with rich text, table of contents, author card, related articles, and social sharing.
- **FR-WEB-024** — SEO meta fields per article (title, description, canonical URL, OG image).

#### 3.1.6 Case Results
- **FR-WEB-025** — Anonymised case results listing with practice area, outcome, and summary.
- **FR-WEB-026** — Filterable by practice area and year.

#### 3.1.7 FAQ Page
- **FR-WEB-027** — Accordion FAQ grouped by category.
- **FR-WEB-028** — Search within FAQ.
- **FR-WEB-029** — FAQ schema markup for Google rich results.

#### 3.1.8 Contact Page
- **FR-WEB-030** — Contact form with CAPTCHA.
- **FR-WEB-031** — Office address with embedded Google Maps.
- **FR-WEB-032** — Phone, WhatsApp, email, and office hours display.
- **FR-WEB-033** — Social media icons.

#### 3.1.9 Consultation Booking
- **FR-WEB-034** — Online appointment booking with calendar availability.
- **FR-WEB-035** — Practice area selection, preferred attorney (optional), date/time picker.
- **FR-WEB-036** — On-screen booking confirmation to client and in-app notification to assigned attorney or admin.
- **FR-WEB-037** — Cancellation and rescheduling via a secure self-service link (in-app, no email).

> _Newsletter module (former §3.1.10 / FR-WEB-038..040) removed — out of scope (no email delivery). See Revision Note._

---

### 3.2 Admin Dashboard — CMS Management

> The Admin Dashboard provides **complete control** over every section of the public website. All content is created, read, updated, deleted, published, and unpublished without developer assistance.

#### 3.2.1 Content Management Modules

| Module | CRUD | Publish/Unpublish | Bulk Actions | Preview |
|---|---|---|---|---|
| Home Page Sections | ✅ | ✅ | ✅ | ✅ |
| About Us | ✅ | ✅ | ✅ | ✅ |
| Practice Areas | ✅ | ✅ | ✅ | ✅ |
| Attorneys | ✅ | ✅ | ✅ | ✅ |
| Team Members | ✅ | ✅ | ✅ | ✅ |
| Blog Posts | ✅ | ✅ | ✅ | ✅ |
| News & Articles | ✅ | ✅ | ✅ | ✅ |
| Testimonials | ✅ | ✅ | ✅ | ✅ |
| Case Results | ✅ | ✅ | ✅ | ✅ |
| FAQ | ✅ | ✅ | ✅ | ✅ |
| Contact Information | ✅ | ✅ | — | ✅ |
| Footer Content | ✅ | ✅ | — | ✅ |
| Header Navigation | ✅ | ✅ | — | ✅ |
| SEO Settings | ✅ | — | — | — |
| Meta Tags | ✅ | — | — | — |
| Social Media Links | ✅ | — | — | — |
| Lead Forms | ✅ | ✅ | ✅ | ✅ |
| Media Library | ✅ | — | ✅ | ✅ |
| Website Settings | ✅ | — | — | — |

#### 3.2.2 Media Library
- **FR-CMS-001** — Upload images, PDFs, documents (max 50 MB per file).
- **FR-CMS-002** — Auto-resize and WebP conversion for uploaded images.
- **FR-CMS-003** — Folder organisation with drag-and-drop.
- **FR-CMS-004** — Search by filename, type, and upload date.
- **FR-CMS-005** — Copy CDN URL, alt text management, and usage tracking (which pages use this asset).
- **FR-CMS-006** — Bulk delete with dependency warning.

#### 3.2.3 SEO Management
- **FR-CMS-007** — Per-page meta title, meta description, canonical URL, OG title, OG description, OG image.
- **FR-CMS-008** — Global robots.txt and sitemap.xml auto-generation.
- **FR-CMS-009** — Structured data (JSON-LD) templates for LegalService, Attorney, FAQ, Article.
- **FR-CMS-010** — Redirect manager (301/302) for URL changes.
- **FR-CMS-011** — SEO score preview per page (title length, meta length, image alt warnings).

---

### 3.3 Dashboard Modules

#### 3.3.1 Morning Briefing Module

The Morning Briefing is the default landing view for all authenticated users. It dynamically adapts based on user role.

**Features:**
- **FR-MB-001** — Personalised greeting with current date, day of week, and weather (Kolkata).
- **FR-MB-002** — Today's agenda: all hearings, appointments, deadlines, and meetings for the day.
- **FR-MB-003** — Urgent alerts panel: overdue tasks, approaching deadlines (within 48 hours), pending approvals.
- **FR-MB-004** — New client inquiries received since last login.
- **FR-MB-005** — Unread messages and notifications count with quick-access links.
- **FR-MB-006** — Today's billing summary: hours logged today, target hours, billable vs non-billable ratio.
- **FR-MB-007** — Case status changes since last login (new filings, orders received, hearing rescheduled).
- **FR-MB-008** — Upcoming court dates calendar (next 7 days).
- **FR-MB-009** — Team availability widget showing who is in office, in court, or on leave today.
- **FR-MB-010** — Quick action buttons: New Case, Log Time, New Client, Send Invoice, Add Task.
- **FR-MB-011** — Motivational quote of the day (configurable via admin).
- **FR-MB-012** — Announcements pinned by Managing Partner / Admin.

---

#### 3.3.2 Case & Matter Management Module

**Case Creation & Intake:**
- **FR-CASE-001** — Create new case with: case number (auto-generated), case title, client, practice area, case type, court/forum, filing date, assigned attorney, assigned paralegal, priority, and status.
- **FR-CASE-002** — Case number format configurable: e.g. `LEX/2026/CIV/001`.
- **FR-CASE-003** — Conflict of interest check on client and opposing party before case creation.
- **FR-CASE-004** — Case intake form for new client consultations with auto-conversion to matter.
- **FR-CASE-005** — Matter linking: link multiple matters to a single client or group of related cases.

**Case Dashboard (per matter):**
- **FR-CASE-006** — Case overview card: status, assigned team, next hearing, days active, billing summary.
- **FR-CASE-007** — Timeline view of all case events in chronological order.
- **FR-CASE-008** — Kanban board: Intake → Active → Discovery → Hearing → Judgment → Closed → Archived.
- **FR-CASE-009** — Hearing log: date, court/forum, judge, outcome, next date, notes.
- **FR-CASE-010** — Orders and judgments tracker.
- **FR-CASE-011** — Opposing party details: name, counsel, contact, firm.
- **FR-CASE-012** — Case notes with rich text editor (attorney-only, staff-visible, or client-visible toggle).
- **FR-CASE-013** — Task list within each case with assignee, due date, priority, and completion status.
- **FR-CASE-014** — Document section within each case (linked from Document Module).
- **FR-CASE-015** — Time entries within each case (linked from Billing Module).
- **FR-CASE-016** — Invoice history within each case.
- **FR-CASE-017** — Communication log: emails sent, messages, consultation notes.

**Case Search & Filters:**
- **FR-CASE-018** — Full-text search across case number, title, client name, and notes.
- **FR-CASE-019** — Filter by: status, practice area, assigned attorney, priority, court, date range.
- **FR-CASE-020** — Saved filter presets per user.
- **FR-CASE-021** — Export case list to Excel/CSV/PDF.

**Deadlines & Court Calendar:**
- **FR-CASE-022** — Court calendar with Google Calendar-style view (day, week, month, agenda).
- **FR-CASE-023** — Deadline types: filing deadline, hearing date, limitation date, order date, client deliverable.
- **FR-CASE-024** — Automated reminders: 30 days, 7 days, 3 days, 1 day, same day (in-app notifications).
- **FR-CASE-025** — Limitation period calculator with configurable rules per matter type.
- **FR-CASE-026** — Court holiday integration (national + West Bengal state holidays).
- **FR-CASE-027** — iCal / Google Calendar sync for attorneys.

**Case Closure:**
- **FR-CASE-028** — Case closure checklist: all documents filed, invoices settled, client sign-off.
- **FR-CASE-029** — Outcome recording: won, lost, settled, withdrawn, ongoing.
- **FR-CASE-030** — Post-case survey trigger to client.
- **FR-CASE-031** — Archive with full searchability.

---

#### 3.3.3 Time, Billing & Financials Module

**Time Tracking:**
- **FR-BILL-001** — One-click timer start/stop from any screen (desktop + mobile).
- **FR-BILL-002** — Manual time entry with date, duration (hours:minutes), matter, activity type, description, billable toggle.
- **FR-BILL-003** — Activity type library: court appearance, drafting, research, client meeting, telephonic consultation, review, filing, travel.
- **FR-BILL-004** — Daily timesheet view with drag-to-adjust and inline edit.
- **FR-BILL-005** — Weekly and monthly summary per attorney.
- **FR-BILL-006** — Minimum time increment configurable (6 min / 15 min / 30 min).
- **FR-BILL-007** — Time entry approval workflow (associate submits → partner approves → invoiced).
- **FR-BILL-008** — Billable hours target per attorney with progress ring widget.
- **FR-BILL-009** — Non-billable time categorisation: admin, training, business development, pro bono.

**Invoicing:**
- **FR-BILL-010** — Invoice generation from approved time entries + fixed fees + expenses.
- **FR-BILL-011** — Invoice templates with firm branding, logo, address, GST number.
- **FR-BILL-012** — Line items: time-based (hours × rate), fixed fee, disbursement, court fee, government fee, travel.
- **FR-BILL-013** — GST calculations (18% service tax) with CGST/SGST/IGST split.
- **FR-BILL-014** — Retainer invoice with balance tracking.
- **FR-BILL-015** — Invoice statuses: Draft → Sent → Viewed → Partial → Paid → Overdue → Written Off.
- **FR-BILL-016** — PDF invoice generation with in-app download (no email delivery).
- **FR-BILL-017** — Invoice numbering: configurable format e.g. `LEX/INV/2026/001`.
- **FR-BILL-018** — Credit notes and adjustments.
- **FR-BILL-019** — Recurring invoices for retainer clients.

**Payments:** _(offline recording only — online payment gateway removed from scope; see Revision Note)_
- **FR-BILL-021** — Offline payment recording (NEFT, cheque, cash, UPI ref, card ref) with reference number.
- **FR-BILL-022** — Payment receipt auto-generation with in-app download (no email).
- **FR-BILL-023** — Partial payment support with balance tracking.
- **FR-BILL-024** — Payment due/overdue status surfaced as in-app reminders (7 days before due, on due date, 3 days overdue, 7 days overdue).
- **FR-BILL-025** — Payment history per client and per matter.

> _FR-BILL-020 (online payment via Razorpay) removed — out of scope._

**Financial Reports:**
- **FR-BILL-026** — Revenue dashboard: total billed, collected, outstanding, write-offs (MTD/QTD/YTD).
- **FR-BILL-027** — Attorney productivity report: hours billed, hours collected, realization rate.
- **FR-BILL-028** — Matter profitability: revenue per matter vs time invested.
- **FR-BILL-029** — Accounts receivable aging: 0–30, 31–60, 61–90, 90+ days.
- **FR-BILL-030** — GST report for CA/filing (monthly summary, invoice-wise detail).
- **FR-BILL-031** — Trust / retainer account balance sheet.
- **FR-BILL-032** — Export all reports to Excel/PDF.

**Expense Tracking:**
- **FR-BILL-033** — Record case-related expenses: court fees, travel, courier, filing charges.
- **FR-BILL-034** — Receipt upload (photo via mobile camera or file upload).
- **FR-BILL-035** — Expense approval workflow.
- **FR-BILL-036** — Billable vs non-billable expense flag.

---

#### 3.3.4 Communication & Intake Module

**Client Intake:**
- **FR-COMM-001** — Intake form from website lead → auto-create prospect record in CRM.
- **FR-COMM-002** — Prospect pipeline: New Lead → Contacted → Consultation Scheduled → Retained → Declined.
- **FR-COMM-003** — Lead source tracking: website form, WhatsApp, referral, walk-in, cold call.
- **FR-COMM-004** — Consultation notes form: matter type, brief facts, conflict check, recommended attorney, fees quoted.
- **FR-COMM-005** — Convert prospect to client with one click (auto-creates client record and matter).
- **FR-COMM-006** — Duplicate detection on name + phone number at intake.

**Internal Messaging:**
- **FR-COMM-007** — Firm-wide internal chat with channels: General, Case-specific, Practice Area groups.
- **FR-COMM-008** — Direct messages between any two users.
- **FR-COMM-009** — Message threads within each case/matter.
- **FR-COMM-010** — File sharing in messages (from Media Library or direct upload).
- **FR-COMM-011** — @mention notifications.
- **FR-COMM-012** — Message read receipts.
- **FR-COMM-013** — Real-time delivery via Supabase Realtime.
- **FR-COMM-014** — Message search with full-text.

**Client Communication:**
- **FR-COMM-015** — Secure client portal messaging (not WhatsApp — encrypted within platform).
- **FR-COMM-018** — WhatsApp Business API integration (optional module).
- **FR-COMM-019** — SMS notifications for hearing reminders (optional module).
- **FR-COMM-020** — Communication log: every message and call note recorded against client/matter.

> _FR-COMM-016 (in-platform email composition) and FR-COMM-017 (email open/click tracking) removed — out of scope (no email delivery)._

**Notifications:** _(in-app only — push and email delivery removed; see Revision Note)_
- **FR-COMM-021** — In-app notification bell with categorised notifications (case, billing, message, system).
- **FR-COMM-024** — Notification snooze and mark-all-read.
- **FR-COMM-025** — Critical alerts (deadline < 24 hours) cannot be dismissed without acknowledgment.

> _FR-COMM-022 (FCM push) and FR-COMM-023 (email notifications) removed — out of scope._

---

#### 3.3.5 Quick Links & Resources Module

- **FR-QL-001** — Personalised quick links per user role (editable by user).
- **FR-QL-002** — Firm-wide pinned resources set by Admin (court websites, law databases, forms).
- **FR-QL-003** — Quick links to: Calcutta High Court, Supreme Court of India, MCA21, RERA WB, Income Tax Portal, GST Portal, CBI&C, EPFO, MHA, Bar Council of West Bengal.
- **FR-QL-004** — Recently accessed matters and documents shortcuts.
- **FR-QL-005** — Frequently used document templates one-click access.
- **FR-QL-006** — Legal calendar links (India court dates, holidays, limitation reference).
- **FR-QL-007** — Internal phone directory (all staff with extension/mobile).
- **FR-QL-008** — Emergency contacts: fire, police, ambulance, local bar emergency.

---

#### 3.3.6 Advanced Analytics & Practice Metrics Module

**Firm Overview Dashboard:**
- **FR-ANA-001** — KPI cards: active cases, new cases MTD, cases closed MTD, revenue MTD, collection rate, billable hours MTD.
- **FR-ANA-002** — Revenue trend chart (bar): monthly revenue last 12 months.
- **FR-ANA-003** — Practice area distribution (donut chart): revenue and case count by area.
- **FR-ANA-004** — Attorney utilization heatmap: billable hours per attorney per day.
- **FR-ANA-005** — Case status funnel chart: Intake → Active → Hearing → Closed.
- **FR-ANA-006** — Win/loss ratio by practice area and attorney.
- **FR-ANA-007** — Client acquisition source chart (referral, web, walk-in, etc.).
- **FR-ANA-008** — Outstanding invoices aging chart.
- **FR-ANA-009** — Top 10 clients by revenue (YTD).
- **FR-ANA-010** — New vs returning client ratio.

**Attorney Analytics:**
- **FR-ANA-011** — Per-attorney dashboard: billable hours, target vs actual, cases handled, win rate, client satisfaction score.
- **FR-ANA-012** — Comparative leaderboard (opt-in by firm policy).
- **FR-ANA-013** — Time entry compliance rate (entries submitted same day vs late).

**Financial Analytics:**
- **FR-ANA-014** — Revenue vs collections gap analysis.
- **FR-ANA-015** — Write-off analysis by attorney and matter type.
- **FR-ANA-016** — Realization rate: invoiced / time value.
- **FR-ANA-017** — Collection rate: collected / invoiced.

**Predictive & Reports:**
- **FR-ANA-018** — Revenue forecast (next 3 months based on active retainers + pipeline).
- **FR-ANA-019** — Deadline risk report: matters with no activity in 30+ days.
- **FR-ANA-020** — Report builder: custom date range, dimensions, and metrics with Excel/PDF export.
- **FR-ANA-021** — Scheduled report generation (weekly/monthly PDF available in-app for download; email delivery out of scope).
- **FR-ANA-022** — Date range picker: Today, This Week, This Month, This Quarter, This Year, Custom.

---

#### 3.3.7 Team & Delegation Hub Module

**Team Management:**
- **FR-TEAM-001** — Team directory with role, designation, practice area, contact, status (active/on leave/in court).
- **FR-TEAM-002** — Workload overview: active cases and open tasks per team member.
- **FR-TEAM-003** — Case reassignment with notification to old and new assignee.
- **FR-TEAM-004** — Delegation log: who assigned what to whom with timestamp.

**Task Management:**
- **FR-TEAM-005** — Task creation with: title, description, assigned to, due date, priority (critical/high/medium/low), linked matter, tags.
- **FR-TEAM-006** — Task views: My Tasks, Team Tasks, By Matter, By Assignee, Overdue.
- **FR-TEAM-007** — Kanban task board: To Do → In Progress → Review → Done.
- **FR-TEAM-008** — Task dependencies (Task B cannot start before Task A completes).
- **FR-TEAM-009** — Recurring tasks (weekly, monthly, quarterly).
- **FR-TEAM-010** — Task comments and file attachments.
- **FR-TEAM-011** — Task completion with time logged.
- **FR-TEAM-012** — Overdue task escalation notification to supervisor.

**Leave & Availability:**
- **FR-TEAM-013** — Leave request: type (annual, sick, court duty, half day), dates, reason.
- **FR-TEAM-014** — Leave approval workflow (submit → manager approves/rejects).
- **FR-TEAM-015** — Leave calendar showing team availability.
- **FR-TEAM-016** — Court duty tracking (attorney in court = auto-unavailable for meetings).

**Performance:**
- **FR-TEAM-017** — Monthly performance summary per attorney (hours, tasks, deadlines met).
- **FR-TEAM-018** — Goal setting and tracking (billable hour targets, case closure targets).

---

#### 3.3.8 Document & E-Signature Tracking Module

**Document Management:**
- **FR-DOC-001** — Central document repository organized by client → matter → document type.
- **FR-DOC-002** — Document types: Pleadings, Orders, Agreements, Affidavits, Deeds, Correspondence, Evidence, Internal Notes, Templates.
- **FR-DOC-003** — Version control: every save creates a new version. View diff between versions.
- **FR-DOC-004** — Document upload: drag-and-drop, mobile camera scan.
- **FR-DOC-005** — Supported formats: PDF, DOCX, XLSX, JPG, PNG, MP4.
- **FR-DOC-006** — Max file size: 50 MB per file.
- **FR-DOC-007** — Document preview in-browser (no download required for view).
- **FR-DOC-008** — Document access log: who viewed, downloaded, or edited with timestamp.
- **FR-DOC-009** — Document expiry tracking (e.g. power of attorney, insurance certificates).
- **FR-DOC-010** — Bulk download as ZIP.
- **FR-DOC-011** — Document search: full-text search within PDF content (OCR).
- **FR-DOC-012** — Folder structure with drag-and-drop reorganisation.
- **FR-DOC-013** — Document sharing with clients via secure link (expiry configurable).
- **FR-DOC-014** — Confidentiality classification: Public / Internal / Privileged / Confidential.

**Templates:**
- **FR-DOC-015** — Template library with variables: `{{client_name}}`, `{{case_number}}`, `{{date}}`, `{{attorney_name}}`, etc.
- **FR-DOC-016** — Template categories: Agreements, Notices, Petitions, Affidavits, Letters, Retainer Agreements.
- **FR-DOC-017** — One-click document generation from template with variable auto-fill.
- **FR-DOC-018** — Template CRUD by Admin and Managing Partner only.

**E-Signature:**
- **FR-DOC-019** — Send document for e-signature directly from platform (via DocuSeal or similar).
- **FR-DOC-020** — Multi-party signing with defined order.
- **FR-DOC-021** — Signature status tracking: Pending → Sent → Viewed → Signed → Completed → Declined.
- **FR-DOC-022** — Signed document auto-saved to matter folder.
- **FR-DOC-023** — Signature audit trail (IP, timestamp, device) embedded in PDF.
- **FR-DOC-024** — Secure signing link delivered to each signer via the DocuSeal provider's own channel / shareable link (platform sends no email itself).
- **FR-DOC-025** — In-person signing mode (on mobile/tablet).

---

#### 3.3.9 Compliance & CLE Tracking Module

**Compliance Calendar:**
- **FR-COMP-001** — Compliance calendar with all statutory deadlines: GST filing, income tax, ROC, MCA, FEMA, RERA, SEBI.
- **FR-COMP-002** — Custom compliance entries per client matter.
- **FR-COMP-003** — Compliance checklist per matter type (auto-populated).
- **FR-COMP-004** — Compliance status: Upcoming → In Progress → Completed → Overdue → Waived.
- **FR-COMP-005** — Reminders: 30 days, 14 days, 7 days, 3 days, 1 day before deadline.
- **FR-COMP-006** — Compliance task assigned to specific team member with accountability.
- **FR-COMP-007** — Court fees tracker: upcoming court fees due per matter.

**Limitation Period Tracker:**
- **FR-COMP-008** — Limitation period entry with: matter, limitation date, act/section reference, status.
- **FR-COMP-009** — Automated warning when limitation date < 60 days.
- **FR-COMP-010** — Critical alert when limitation date < 14 days (cannot be dismissed).

**CLE / Professional Development:**
- **FR-COMP-011** — CLE credit tracking per attorney (Bar Council requirement).
- **FR-COMP-012** — CLE event log: event name, organiser, date, credits earned, certificate upload.
- **FR-COMP-013** — Annual CLE target per attorney (configurable by Admin).
- **FR-COMP-014** — CLE progress bar and deficit alert.
- **FR-COMP-015** — Upcoming CLE events noticeboard (admin-managed).

**Internal Compliance:**
- **FR-COMP-016** — Conflict of interest register.
- **FR-COMP-017** — Client KYC document checklist (Aadhar, PAN, address proof, company documents).
- **FR-COMP-018** — Anti-money laundering (AML) flag for high-value matters.
- **FR-COMP-019** — Data retention policy enforcement (auto-archive after defined period).

---

#### 3.3.10 Knowledge Management & Precedent Module

**Precedent Library:**
- **FR-KM-001** — Central knowledge base of case precedents, legal research, and internal memos.
- **FR-KM-002** — Precedent entries: citation, court, date, subject, holding, practice area, tags, full text / upload.
- **FR-KM-003** — Full-text search across all precedents.
- **FR-KM-004** — Bookmarking per user.
- **FR-KM-005** — Precedent linking to active matters.
- **FR-KM-006** — Precedent rating and comments.

**Legal Research:**
- **FR-KM-007** — Research notes linked to matters with rich text editor.
- **FR-KM-008** — Research request assignment (partner assigns to associate/paralegal).
- **FR-KM-009** — Research status: Open → In Progress → Completed → Reviewed.
- **FR-KM-010** — Research memo template.

**Internal Wiki:**
- **FR-KM-011** — Firm policies and procedures wiki (editable by Admin/Managing Partner).
- **FR-KM-012** — Onboarding checklist for new team members.
- **FR-KM-013** — Practice area guides (internal playbooks).
- **FR-KM-014** — Version history for all wiki pages.

---

### 3.4 Client Portal

- **FR-CP-001** — Secure login (email + password or OTP).
- **FR-CP-002** — Dashboard: active matters, next hearing date, outstanding balance, recent documents, unread messages.
- **FR-CP-003** — Matter list with status, assigned attorney, and next steps.
- **FR-CP-004** — Hearing schedule (calendar view).
- **FR-CP-005** — Secure document access (view + download attorney-shared documents).
- **FR-CP-006** — Invoice list with PDF download (online payment removed from scope; client pays offline and firm records it).
- **FR-CP-007** — Secure messaging with assigned attorney.
- **FR-CP-008** — Consultation booking (new matters).
- **FR-CP-009** — Profile management: personal details, KYC documents upload.
- **FR-CP-010** — Case update notifications (in-app only).
- **FR-CP-011** — Feedback / satisfaction survey after matter closure.

---

## 4. Non-Functional Requirements

### 4.1 Performance

| Requirement | Target |
|---|---|
| Page load (LCP) | < 2.5 seconds |
| API response (95th percentile) | < 500 ms |
| Database query | < 100 ms |
| File upload (10 MB) | < 5 seconds |
| Search results | < 300 ms |
| Real-time message delivery | < 100 ms |
| Mobile app cold start | < 3 seconds |

### 4.2 Scalability

- **NFR-SCALE-001** — Stateless Flutter web frontend deployable on CDN edge nodes.
- **NFR-SCALE-002** — Supabase auto-scaling connection pool (PgBouncer).
- **NFR-SCALE-003** — Storage CDN delivery for all media assets.
- **NFR-SCALE-004** — Database read replicas for reporting queries.
- **NFR-SCALE-005** — Support 500 concurrent authenticated sessions.

### 4.3 Availability

- **NFR-AV-001** — 99.9% monthly uptime (< 9 hours downtime/year).
- **NFR-AV-002** — Automated daily database backups with 30-day retention.
- **NFR-AV-003** — Point-in-time recovery (PITR) enabled.
- **NFR-AV-004** — Graceful degradation: read-only mode during partial outages.

### 4.4 Security

- **NFR-SEC-001** — TLS 1.3 for all data in transit.
- **NFR-SEC-002** — AES-256 encryption for data at rest (Supabase managed).
- **NFR-SEC-003** — JWT with 1-hour expiry + refresh token rotation.
- **NFR-SEC-004** — Row-Level Security on every table — users see only authorised rows.
- **NFR-SEC-005** — Password minimum: 8 characters, 1 uppercase, 1 number, 1 special character.
- **NFR-SEC-006** — Multi-factor authentication (TOTP) for Admin and Managing Partner.
- **NFR-SEC-007** — IP allowlisting for Admin dashboard (configurable).
- **NFR-SEC-008** — Rate limiting: 100 requests/minute per user, 1000/minute per IP.
- **NFR-SEC-009** — SQL injection prevention via parameterized queries only.
- **NFR-SEC-010** — XSS prevention via Flutter's DOM abstraction.
- **NFR-SEC-011** — CSRF tokens on all state-changing operations.
- **NFR-SEC-012** — Sensitive data masking in logs (phone, email, PAN, Aadhar).
- **NFR-SEC-013** — Automated vulnerability scanning in CI/CD pipeline.

### 4.5 Compliance

- **NFR-COMP-001** — DPDP Act 2023 (Digital Personal Data Protection) compliant.
- **NFR-COMP-002** — Bar Council of India advertising regulations compliant.
- **NFR-COMP-003** — GST compliant invoicing (GSTIN display, tax breakdowns).
- **NFR-COMP-004** — WCAG 2.1 AA accessibility for public website.
- **NFR-COMP-005** — Data residency: all data stored in India (Supabase ap-south-1 region).

### 4.6 Usability

- **NFR-USE-001** — Mobile-first responsive design.
- **NFR-USE-002** — Dark mode and light mode with system preference detection.
- **NFR-USE-003** — Keyboard navigation support throughout dashboard.
- **NFR-USE-004** — Loading skeletons (not spinners) for all async data.
- **NFR-USE-005** — Offline read access for mobile (last-fetched data cached).
- **NFR-USE-006** — Onboarding tour for first-time users per role.

---

## 5. User Roles & Permissions

### 5.1 Role Hierarchy

```
Super Admin
    └── Managing Partner
            ├── Lawyer
            │     └── Junior Associate
            ├── Paralegal
            ├── Legal Assistant
            └── Finance Manager
Client (independent — portal only)
```

### 5.2 Permission Matrix

| Permission | Super Admin | Managing Partner | Lawyer | Jr. Associate | Paralegal | Legal Asst. | Finance Mgr | Client |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **CMS — Full Control** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **User Management** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **All Cases — View** | ✅ | ✅ | Own+Assigned | Assigned | Assigned | Limited | ❌ | Own only |
| **All Cases — Edit** | ✅ | ✅ | Own+Assigned | Assigned | Assigned | ❌ | ❌ | ❌ |
| **Create Case** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ (intake) | ❌ | ❌ |
| **Close Case** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **All Invoices — View** | ✅ | ✅ | Own matters | ❌ | ❌ | ❌ | ✅ | Own only |
| **Create Invoice** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Approve Time** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| **All Documents — View** | ✅ | ✅ | Assigned matters | Assigned | Assigned | Limited | ❌ | Shared only |
| **Delete Documents** | ✅ | ✅ | Own uploads | ❌ | ❌ | ❌ | ❌ | ❌ |
| **E-Signature — Send** | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| **Analytics — Full** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ (financial) | ❌ |
| **Analytics — Personal** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| **Team Management** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **System Settings** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Audit Logs** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Knowledge Base — Edit** | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| **Compliance — Edit** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |

---

## 6. Database Design

### 6.1 Schema Overview

The database is organized into the following schema groups:

```
auth          → Supabase managed (users, sessions, tokens)
public        → Core application tables
cms           → Website content management
audit         → Audit and change log tables
```

### 6.2 Core Tables

#### 6.2.1 User Profiles

```sql
-- extends auth.users (Supabase managed)
CREATE TABLE public.profiles (
  id              UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  role            TEXT NOT NULL CHECK (role IN (
                    'super_admin','managing_partner','lawyer',
                    'junior_associate','paralegal','legal_assistant',
                    'finance_manager','client')),
  first_name      TEXT NOT NULL,
  last_name       TEXT NOT NULL,
  email           TEXT NOT NULL UNIQUE,
  phone           TEXT,
  whatsapp        TEXT,
  avatar_url      TEXT,
  designation     TEXT,
  bar_number      TEXT,
  practice_areas  TEXT[],
  bio             TEXT,
  linkedin_url    TEXT,
  is_active       BOOLEAN DEFAULT TRUE,
  date_joined     DATE,
  last_login_at   TIMESTAMPTZ,
  mfa_enabled     BOOLEAN DEFAULT FALSE,
  notification_prefs JSONB DEFAULT '{}', -- in-app notification preferences (push/email removed from scope)
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_profiles_role ON public.profiles(role);
CREATE INDEX idx_profiles_email ON public.profiles(email);
```

#### 6.2.2 Clients

```sql
CREATE TABLE public.clients (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  profile_id      UUID REFERENCES public.profiles(id),
  client_code     TEXT UNIQUE NOT NULL, -- e.g. LEX/CLI/2026/001
  client_type     TEXT CHECK (client_type IN ('individual','company','huf','trust')),
  display_name    TEXT NOT NULL,
  -- Individual fields
  first_name      TEXT,
  last_name       TEXT,
  date_of_birth   DATE,
  gender          TEXT,
  occupation      TEXT,
  -- Company fields
  company_name    TEXT,
  gstin           TEXT,
  pan             TEXT,
  cin             TEXT,
  registered_address TEXT,
  -- Common
  email           TEXT,
  phone           TEXT,
  whatsapp        TEXT,
  address         TEXT,
  city            TEXT,
  state           TEXT,
  pincode         TEXT,
  kyc_status      TEXT DEFAULT 'pending' CHECK (kyc_status IN ('pending','in_review','verified','rejected')),
  aml_flagged     BOOLEAN DEFAULT FALSE,
  referral_source TEXT,
  referred_by     UUID REFERENCES public.profiles(id),
  notes           TEXT,
  is_active       BOOLEAN DEFAULT TRUE,
  created_by      UUID REFERENCES public.profiles(id),
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_clients_code ON public.clients(client_code);
CREATE INDEX idx_clients_phone ON public.clients(phone);
CREATE INDEX idx_clients_type ON public.clients(client_type);
```

#### 6.2.3 Matters (Cases)

```sql
CREATE TABLE public.matters (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  matter_number     TEXT UNIQUE NOT NULL, -- e.g. LEX/2026/CIV/001
  title             TEXT NOT NULL,
  client_id         UUID NOT NULL REFERENCES public.clients(id),
  practice_area     TEXT NOT NULL,
  matter_type       TEXT,
  court_forum       TEXT,
  court_location    TEXT,
  case_number       TEXT, -- as filed in court
  judge_name        TEXT,
  opposing_party    TEXT,
  opposing_counsel  TEXT,
  opposing_firm     TEXT,
  status            TEXT DEFAULT 'intake' CHECK (status IN (
                      'intake','active','discovery','hearing',
                      'judgment','settled','closed','archived')),
  priority          TEXT DEFAULT 'medium' CHECK (priority IN ('critical','high','medium','low')),
  outcome           TEXT CHECK (outcome IN ('won','lost','settled','withdrawn','ongoing',NULL)),
  filing_date       DATE,
  next_hearing_date DATE,
  limitation_date   DATE,
  estimated_close   DATE,
  closed_at         DATE,
  assigned_partner  UUID REFERENCES public.profiles(id),
  assigned_attorney UUID REFERENCES public.profiles(id),
  assigned_paralegal UUID REFERENCES public.profiles(id),
  retainer_amount   NUMERIC(12,2),
  billing_type      TEXT CHECK (billing_type IN ('hourly','fixed','retainer','contingency')),
  hourly_rate       NUMERIC(10,2),
  fixed_fee         NUMERIC(12,2),
  conflict_checked  BOOLEAN DEFAULT FALSE,
  conflict_cleared  BOOLEAN DEFAULT FALSE,
  is_active         BOOLEAN DEFAULT TRUE,
  description       TEXT,
  internal_notes    TEXT,
  tags              TEXT[],
  created_by        UUID REFERENCES public.profiles(id),
  created_at        TIMESTAMPTZ DEFAULT NOW(),
  updated_at        TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_matters_client ON public.matters(client_id);
CREATE INDEX idx_matters_status ON public.matters(status);
CREATE INDEX idx_matters_attorney ON public.matters(assigned_attorney);
CREATE INDEX idx_matters_hearing ON public.matters(next_hearing_date);
CREATE INDEX idx_matters_number ON public.matters(matter_number);
```

#### 6.2.4 Matter Team Members

```sql
CREATE TABLE public.matter_team (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  matter_id   UUID NOT NULL REFERENCES public.matters(id) ON DELETE CASCADE,
  profile_id  UUID NOT NULL REFERENCES public.profiles(id),
  role        TEXT NOT NULL,
  added_at    TIMESTAMPTZ DEFAULT NOW(),
  added_by    UUID REFERENCES public.profiles(id),
  UNIQUE(matter_id, profile_id)
);
```

#### 6.2.5 Hearings

```sql
CREATE TABLE public.hearings (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  matter_id       UUID NOT NULL REFERENCES public.matters(id) ON DELETE CASCADE,
  hearing_date    DATE NOT NULL,
  hearing_time    TIME,
  court_forum     TEXT,
  court_room      TEXT,
  judge_name      TEXT,
  purpose         TEXT,
  appearing_for   TEXT,
  attorney_id     UUID REFERENCES public.profiles(id),
  outcome         TEXT,
  notes           TEXT,
  next_date       DATE,
  order_passed    TEXT,
  order_document  TEXT, -- storage path
  status          TEXT DEFAULT 'scheduled' CHECK (status IN ('scheduled','completed','adjourned','cancelled')),
  created_by      UUID REFERENCES public.profiles(id),
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_hearings_matter ON public.hearings(matter_id);
CREATE INDEX idx_hearings_date ON public.hearings(hearing_date);
CREATE INDEX idx_hearings_attorney ON public.hearings(attorney_id);
```

#### 6.2.6 Tasks

```sql
CREATE TABLE public.tasks (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title           TEXT NOT NULL,
  description     TEXT,
  matter_id       UUID REFERENCES public.matters(id) ON DELETE SET NULL,
  assigned_to     UUID REFERENCES public.profiles(id),
  assigned_by     UUID REFERENCES public.profiles(id),
  due_date        DATE,
  due_time        TIME,
  priority        TEXT DEFAULT 'medium' CHECK (priority IN ('critical','high','medium','low')),
  status          TEXT DEFAULT 'todo' CHECK (status IN ('todo','in_progress','review','done','cancelled')),
  tags            TEXT[],
  estimated_hours NUMERIC(6,2),
  actual_hours    NUMERIC(6,2),
  parent_task_id  UUID REFERENCES public.tasks(id),
  depends_on      UUID REFERENCES public.tasks(id),
  is_recurring    BOOLEAN DEFAULT FALSE,
  recurrence_rule TEXT, -- iCal RRULE format
  completed_at    TIMESTAMPTZ,
  created_by      UUID REFERENCES public.profiles(id),
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_tasks_matter ON public.tasks(matter_id);
CREATE INDEX idx_tasks_assigned ON public.tasks(assigned_to);
CREATE INDEX idx_tasks_status ON public.tasks(status);
CREATE INDEX idx_tasks_due ON public.tasks(due_date);
```

#### 6.2.7 Time Entries

```sql
CREATE TABLE public.time_entries (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  matter_id       UUID REFERENCES public.matters(id) ON DELETE SET NULL,
  attorney_id     UUID NOT NULL REFERENCES public.profiles(id),
  entry_date      DATE NOT NULL,
  start_time      TIME,
  end_time        TIME,
  duration_mins   INTEGER NOT NULL CHECK (duration_mins > 0),
  activity_type   TEXT NOT NULL,
  description     TEXT NOT NULL,
  is_billable     BOOLEAN DEFAULT TRUE,
  hourly_rate     NUMERIC(10,2),
  amount          NUMERIC(12,2) GENERATED ALWAYS AS (
                    CASE WHEN is_billable THEN (duration_mins / 60.0 * hourly_rate) ELSE 0 END
                  ) STORED,
  status          TEXT DEFAULT 'draft' CHECK (status IN ('draft','submitted','approved','rejected','invoiced')),
  invoice_id      UUID,
  approved_by     UUID REFERENCES public.profiles(id),
  approved_at     TIMESTAMPTZ,
  notes           TEXT,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_time_matter ON public.time_entries(matter_id);
CREATE INDEX idx_time_attorney ON public.time_entries(attorney_id);
CREATE INDEX idx_time_date ON public.time_entries(entry_date);
CREATE INDEX idx_time_status ON public.time_entries(status);
```

#### 6.2.8 Invoices

```sql
CREATE TABLE public.invoices (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_number  TEXT UNIQUE NOT NULL, -- LEX/INV/2026/001
  client_id       UUID NOT NULL REFERENCES public.clients(id),
  matter_id       UUID REFERENCES public.matters(id),
  invoice_date    DATE NOT NULL DEFAULT CURRENT_DATE,
  due_date        DATE,
  subtotal        NUMERIC(12,2) NOT NULL DEFAULT 0,
  discount_pct    NUMERIC(5,2) DEFAULT 0,
  discount_amount NUMERIC(12,2) DEFAULT 0,
  taxable_amount  NUMERIC(12,2),
  cgst_rate       NUMERIC(5,2) DEFAULT 9,
  sgst_rate       NUMERIC(5,2) DEFAULT 9,
  igst_rate       NUMERIC(5,2) DEFAULT 0,
  cgst_amount     NUMERIC(12,2) DEFAULT 0,
  sgst_amount     NUMERIC(12,2) DEFAULT 0,
  igst_amount     NUMERIC(12,2) DEFAULT 0,
  total_amount    NUMERIC(12,2) NOT NULL,
  amount_paid     NUMERIC(12,2) DEFAULT 0,
  balance_due     NUMERIC(12,2) GENERATED ALWAYS AS (total_amount - amount_paid) STORED,
  currency        TEXT DEFAULT 'INR',
  status          TEXT DEFAULT 'draft' CHECK (status IN (
                    'draft','sent','viewed','partial','paid','overdue','written_off','cancelled')),
  billing_type    TEXT,
  notes           TEXT,
  terms           TEXT,
  pdf_url         TEXT,
  sent_at         TIMESTAMPTZ,
  viewed_at       TIMESTAMPTZ,
  paid_at         TIMESTAMPTZ,
  created_by      UUID REFERENCES public.profiles(id),
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_invoices_client ON public.invoices(client_id);
CREATE INDEX idx_invoices_matter ON public.invoices(matter_id);
CREATE INDEX idx_invoices_status ON public.invoices(status);
CREATE INDEX idx_invoices_due ON public.invoices(due_date);
```

#### 6.2.9 Invoice Line Items

```sql
CREATE TABLE public.invoice_line_items (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_id    UUID NOT NULL REFERENCES public.invoices(id) ON DELETE CASCADE,
  type          TEXT NOT NULL CHECK (type IN ('time','fixed','disbursement','expense','court_fee','other')),
  description   TEXT NOT NULL,
  quantity      NUMERIC(10,2) DEFAULT 1,
  unit          TEXT DEFAULT 'hrs',
  rate          NUMERIC(10,2),
  amount        NUMERIC(12,2) NOT NULL,
  is_taxable    BOOLEAN DEFAULT TRUE,
  time_entry_id UUID REFERENCES public.time_entries(id),
  expense_id    UUID,
  sort_order    INTEGER DEFAULT 0
);
```

#### 6.2.10 Payments

```sql
-- Offline payment records only — online gateway removed from scope.
CREATE TABLE public.payments (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_id          UUID NOT NULL REFERENCES public.invoices(id),
  client_id           UUID NOT NULL REFERENCES public.clients(id),
  amount              NUMERIC(12,2) NOT NULL,
  payment_date        DATE NOT NULL,
  payment_method      TEXT CHECK (payment_method IN ('upi','neft','rtgs','cheque','cash','card','other')),
  reference_number    TEXT,
  notes               TEXT,
  receipt_url         TEXT,
  recorded_by         UUID REFERENCES public.profiles(id),
  created_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_payments_invoice ON public.payments(invoice_id);
CREATE INDEX idx_payments_client ON public.payments(client_id);
```

#### 6.2.11 Documents

```sql
CREATE TABLE public.documents (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  matter_id         UUID REFERENCES public.matters(id) ON DELETE SET NULL,
  client_id         UUID REFERENCES public.clients(id),
  folder_path       TEXT NOT NULL,
  file_name         TEXT NOT NULL,
  original_name     TEXT NOT NULL,
  file_type         TEXT NOT NULL,
  file_size         BIGINT,
  storage_path      TEXT NOT NULL UNIQUE, -- Supabase Storage path
  storage_bucket    TEXT NOT NULL DEFAULT 'documents',
  doc_type          TEXT, -- pleading, order, agreement, etc.
  confidentiality   TEXT DEFAULT 'internal' CHECK (confidentiality IN ('public','internal','privileged','confidential')),
  version           INTEGER DEFAULT 1,
  parent_doc_id     UUID REFERENCES public.documents(id),
  is_latest_version BOOLEAN DEFAULT TRUE,
  is_shared_client  BOOLEAN DEFAULT FALSE,
  share_expires_at  TIMESTAMPTZ,
  share_token       TEXT UNIQUE,
  expiry_date       DATE,
  ocr_text          TEXT, -- for full-text search
  description       TEXT,
  tags              TEXT[],
  uploaded_by       UUID REFERENCES public.profiles(id),
  created_at        TIMESTAMPTZ DEFAULT NOW(),
  updated_at        TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_docs_matter ON public.documents(matter_id);
CREATE INDEX idx_docs_client ON public.documents(client_id);
CREATE INDEX idx_docs_type ON public.documents(doc_type);
CREATE INDEX idx_docs_shared ON public.documents(is_shared_client);
CREATE INDEX idx_docs_search ON public.documents USING gin(to_tsvector('english', COALESCE(ocr_text,'') || ' ' || COALESCE(file_name,'')));
```

#### 6.2.12 Messages (Internal Chat)

```sql
CREATE TABLE public.messages (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  channel_id  UUID NOT NULL REFERENCES public.channels(id) ON DELETE CASCADE,
  sender_id   UUID NOT NULL REFERENCES public.profiles(id),
  content     TEXT,
  attachments JSONB DEFAULT '[]',
  mentions    UUID[],
  is_edited   BOOLEAN DEFAULT FALSE,
  is_deleted  BOOLEAN DEFAULT FALSE,
  parent_id   UUID REFERENCES public.messages(id), -- for threads
  read_by     UUID[] DEFAULT '{}',
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE public.channels (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        TEXT NOT NULL,
  type        TEXT CHECK (type IN ('general','matter','direct','group')),
  matter_id   UUID REFERENCES public.matters(id) ON DELETE CASCADE,
  members     UUID[] NOT NULL,
  is_private  BOOLEAN DEFAULT FALSE,
  created_by  UUID REFERENCES public.profiles(id),
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_messages_channel ON public.messages(channel_id);
CREATE INDEX idx_messages_sender ON public.messages(sender_id);
CREATE INDEX idx_messages_created ON public.messages(created_at DESC);
```

#### 6.2.13 Notifications

```sql
CREATE TABLE public.notifications (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  type        TEXT NOT NULL, -- 'deadline','message','billing','case_update','system'
  title       TEXT NOT NULL,
  body        TEXT,
  data        JSONB DEFAULT '{}',
  is_read     BOOLEAN DEFAULT FALSE,
  is_critical BOOLEAN DEFAULT FALSE,
  action_url  TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_notif_user ON public.notifications(user_id);
CREATE INDEX idx_notif_read ON public.notifications(user_id, is_read);
CREATE INDEX idx_notif_created ON public.notifications(created_at DESC);
```

#### 6.2.14 Leads (Intake)

```sql
CREATE TABLE public.leads (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  full_name       TEXT NOT NULL,
  email           TEXT,
  phone           TEXT NOT NULL,
  whatsapp        TEXT,
  matter_type     TEXT,
  description     TEXT NOT NULL,
  preferred_time  TEXT,
  source          TEXT DEFAULT 'website',
  status          TEXT DEFAULT 'new' CHECK (status IN ('new','contacted','consultation_scheduled','retained','declined')),
  assigned_to     UUID REFERENCES public.profiles(id),
  consultation_at TIMESTAMPTZ,
  consultation_notes TEXT,
  fees_quoted     NUMERIC(12,2),
  converted_at    TIMESTAMPTZ,
  client_id       UUID REFERENCES public.clients(id),
  duplicate_flag  BOOLEAN DEFAULT FALSE,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_leads_status ON public.leads(status);
CREATE INDEX idx_leads_phone ON public.leads(phone);
```

#### 6.2.15 Expenses

```sql
CREATE TABLE public.expenses (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  matter_id     UUID REFERENCES public.matters(id),
  attorney_id   UUID REFERENCES public.profiles(id),
  category      TEXT NOT NULL,
  description   TEXT NOT NULL,
  amount        NUMERIC(12,2) NOT NULL,
  expense_date  DATE NOT NULL,
  is_billable   BOOLEAN DEFAULT TRUE,
  receipt_url   TEXT,
  status        TEXT DEFAULT 'pending' CHECK (status IN ('pending','approved','rejected','invoiced')),
  approved_by   UUID REFERENCES public.profiles(id),
  approved_at   TIMESTAMPTZ,
  invoice_id    UUID REFERENCES public.invoices(id),
  created_at    TIMESTAMPTZ DEFAULT NOW()
);
```

#### 6.2.16 Compliance Items

```sql
CREATE TABLE public.compliance_items (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  matter_id       UUID REFERENCES public.matters(id),
  client_id       UUID REFERENCES public.clients(id),
  title           TEXT NOT NULL,
  description     TEXT,
  type            TEXT NOT NULL, -- 'statutory','limitation','internal','court_fee','cle'
  due_date        DATE NOT NULL,
  status          TEXT DEFAULT 'upcoming' CHECK (status IN ('upcoming','in_progress','completed','overdue','waived')),
  assigned_to     UUID REFERENCES public.profiles(id),
  completed_at    TIMESTAMPTZ,
  notes           TEXT,
  reference       TEXT, -- act/section reference
  reminder_days   INTEGER[] DEFAULT '{30,14,7,3,1}',
  created_by      UUID REFERENCES public.profiles(id),
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_compliance_due ON public.compliance_items(due_date);
CREATE INDEX idx_compliance_status ON public.compliance_items(status);
```

#### 6.2.17 Precedents (Knowledge Base)

```sql
CREATE TABLE public.precedents (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  citation      TEXT NOT NULL,
  court         TEXT NOT NULL,
  judgment_date DATE,
  subject       TEXT NOT NULL,
  holding       TEXT,
  practice_area TEXT,
  tags          TEXT[],
  full_text     TEXT,
  document_url  TEXT,
  rating        NUMERIC(3,1),
  rating_count  INTEGER DEFAULT 0,
  bookmarked_by UUID[] DEFAULT '{}',
  created_by    UUID REFERENCES public.profiles(id),
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  updated_at    TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_precedents_search ON public.precedents USING gin(
  to_tsvector('english', COALESCE(citation,'') || ' ' || COALESCE(subject,'') || ' ' || COALESCE(holding,''))
);
```

### 6.3 Audit Log Table

```sql
CREATE TABLE public.audit_logs (
  id          BIGSERIAL PRIMARY KEY,
  table_name  TEXT NOT NULL,
  record_id   TEXT NOT NULL,
  action      TEXT NOT NULL CHECK (action IN ('INSERT','UPDATE','DELETE')),
  old_data    JSONB,
  new_data    JSONB,
  changed_by  UUID REFERENCES public.profiles(id),
  ip_address  INET,
  user_agent  TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_audit_table ON public.audit_logs(table_name, record_id);
CREATE INDEX idx_audit_user ON public.audit_logs(changed_by);
CREATE INDEX idx_audit_time ON public.audit_logs(created_at DESC);
```

### 6.4 CMS Tables

```sql
-- CMS: Website pages and sections
CREATE TABLE cms.pages (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug        TEXT UNIQUE NOT NULL,
  title       TEXT NOT NULL,
  meta_title  TEXT,
  meta_desc   TEXT,
  og_image    TEXT,
  is_published BOOLEAN DEFAULT FALSE,
  published_at TIMESTAMPTZ,
  updated_by  UUID REFERENCES public.profiles(id),
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE cms.page_sections (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  page_id     UUID REFERENCES cms.pages(id) ON DELETE CASCADE,
  section_key TEXT NOT NULL,
  content     JSONB NOT NULL DEFAULT '{}',
  sort_order  INTEGER DEFAULT 0,
  is_visible  BOOLEAN DEFAULT TRUE,
  updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE cms.practice_areas (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug        TEXT UNIQUE NOT NULL,
  title       TEXT NOT NULL,
  icon        TEXT,
  hero_image  TEXT,
  description TEXT NOT NULL,
  sub_services JSONB DEFAULT '[]',
  is_published BOOLEAN DEFAULT FALSE,
  sort_order  INTEGER DEFAULT 0,
  meta_title  TEXT,
  meta_desc   TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE cms.blog_posts (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug          TEXT UNIQUE NOT NULL,
  title         TEXT NOT NULL,
  excerpt       TEXT,
  body          TEXT,
  cover_image   TEXT,
  author_id     UUID REFERENCES public.profiles(id),
  category      TEXT,
  tags          TEXT[],
  is_published  BOOLEAN DEFAULT FALSE,
  published_at  TIMESTAMPTZ,
  view_count    INTEGER DEFAULT 0,
  meta_title    TEXT,
  meta_desc     TEXT,
  og_image      TEXT,
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  updated_at    TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE cms.testimonials (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  client_name TEXT NOT NULL,
  designation TEXT,
  company     TEXT,
  photo_url   TEXT,
  review_text TEXT NOT NULL,
  rating      INTEGER CHECK (rating BETWEEN 1 AND 5),
  is_featured BOOLEAN DEFAULT FALSE,
  is_published BOOLEAN DEFAULT FALSE,
  sort_order  INTEGER DEFAULT 0,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE cms.faqs (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  question    TEXT NOT NULL,
  answer      TEXT NOT NULL,
  category    TEXT,
  is_published BOOLEAN DEFAULT FALSE,
  sort_order  INTEGER DEFAULT 0,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE cms.case_results (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title         TEXT NOT NULL,
  practice_area TEXT,
  outcome       TEXT,
  year          INTEGER,
  summary       TEXT,
  is_published  BOOLEAN DEFAULT FALSE,
  sort_order    INTEGER DEFAULT 0,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE cms.site_settings (
  key         TEXT PRIMARY KEY,
  value       JSONB NOT NULL,
  updated_by  UUID REFERENCES public.profiles(id),
  updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE cms.media (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  file_name   TEXT NOT NULL,
  original_name TEXT NOT NULL,
  storage_path TEXT NOT NULL UNIQUE,
  file_type   TEXT NOT NULL,
  file_size   BIGINT,
  alt_text    TEXT,
  folder      TEXT DEFAULT '/',
  used_in     TEXT[],
  uploaded_by UUID REFERENCES public.profiles(id),
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### 6.5 Database Triggers

```sql
-- Auto-update updated_at timestamp
CREATE OR REPLACE FUNCTION public.set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all major tables
CREATE TRIGGER trg_profiles_updated BEFORE UPDATE ON public.profiles FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();
CREATE TRIGGER trg_matters_updated BEFORE UPDATE ON public.matters FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();
CREATE TRIGGER trg_clients_updated BEFORE UPDATE ON public.clients FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();
-- (apply similarly to all tables with updated_at)

-- Audit log trigger
CREATE OR REPLACE FUNCTION public.log_audit()
RETURNS TRIGGER AS $$
DECLARE
  user_id UUID;
BEGIN
  user_id := auth.uid();
  INSERT INTO public.audit_logs(table_name, record_id, action, old_data, new_data, changed_by)
  VALUES (
    TG_TABLE_NAME,
    COALESCE(NEW.id::TEXT, OLD.id::TEXT),
    TG_OP,
    CASE WHEN TG_OP = 'DELETE' THEN row_to_json(OLD) ELSE NULL END,
    CASE WHEN TG_OP IN ('INSERT','UPDATE') THEN row_to_json(NEW) ELSE NULL END,
    user_id
  );
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER audit_matters AFTER INSERT OR UPDATE OR DELETE ON public.matters FOR EACH ROW EXECUTE FUNCTION public.log_audit();
CREATE TRIGGER audit_clients AFTER INSERT OR UPDATE OR DELETE ON public.clients FOR EACH ROW EXECUTE FUNCTION public.log_audit();
CREATE TRIGGER audit_invoices AFTER INSERT OR UPDATE OR DELETE ON public.invoices FOR EACH ROW EXECUTE FUNCTION public.log_audit();
CREATE TRIGGER audit_documents AFTER INSERT OR UPDATE OR DELETE ON public.documents FOR EACH ROW EXECUTE FUNCTION public.log_audit();
-- (apply to all sensitive tables)

-- Auto-generate matter number
CREATE OR REPLACE FUNCTION public.generate_matter_number()
RETURNS TRIGGER AS $$
DECLARE
  seq_val INTEGER;
  prefix TEXT;
BEGIN
  SELECT COUNT(*) + 1 INTO seq_val FROM public.matters WHERE EXTRACT(YEAR FROM created_at) = EXTRACT(YEAR FROM NOW());
  prefix := 'LEX/' || EXTRACT(YEAR FROM NOW())::TEXT || '/' || UPPER(LEFT(NEW.practice_area, 3)) || '/';
  NEW.matter_number := prefix || LPAD(seq_val::TEXT, 3, '0');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_matter_number BEFORE INSERT ON public.matters FOR EACH ROW EXECUTE FUNCTION public.generate_matter_number();

-- Invoice overdue auto-update
CREATE OR REPLACE FUNCTION public.update_overdue_invoices()
RETURNS void AS $$
  UPDATE public.invoices
  SET status = 'overdue'
  WHERE status = 'sent' AND due_date < CURRENT_DATE AND balance_due > 0;
$$ LANGUAGE sql;
-- Schedule via pg_cron: SELECT cron.schedule('0 1 * * *', 'SELECT public.update_overdue_invoices()');
```

### 6.6 Key Views

```sql
-- Active matter summary with financial data
CREATE OR REPLACE VIEW public.v_matter_summary AS
SELECT
  m.id,
  m.matter_number,
  m.title,
  m.status,
  m.priority,
  m.next_hearing_date,
  m.practice_area,
  c.display_name AS client_name,
  p.first_name || ' ' || p.last_name AS attorney_name,
  COALESCE(SUM(te.duration_mins) FILTER (WHERE te.is_billable), 0) AS billable_mins,
  COALESCE(SUM(te.amount), 0) AS billed_value,
  COALESCE(SUM(i.total_amount), 0) AS invoiced_total,
  COALESCE(SUM(pay.amount), 0) AS collected_total
FROM public.matters m
LEFT JOIN public.clients c ON c.id = m.client_id
LEFT JOIN public.profiles p ON p.id = m.assigned_attorney
LEFT JOIN public.time_entries te ON te.matter_id = m.id
LEFT JOIN public.invoices i ON i.matter_id = m.id
LEFT JOIN public.payments pay ON pay.invoice_id = i.id
GROUP BY m.id, c.display_name, p.first_name, p.last_name;

-- Attorney daily timesheet view
CREATE OR REPLACE VIEW public.v_attorney_timesheet AS
SELECT
  te.attorney_id,
  p.first_name || ' ' || p.last_name AS attorney_name,
  te.entry_date,
  SUM(te.duration_mins) AS total_mins,
  SUM(te.duration_mins) FILTER (WHERE te.is_billable) AS billable_mins,
  SUM(te.amount) AS billable_value,
  COUNT(DISTINCT te.matter_id) AS matters_worked
FROM public.time_entries te
JOIN public.profiles p ON p.id = te.attorney_id
GROUP BY te.attorney_id, p.first_name, p.last_name, te.entry_date;

-- Overdue compliance items
CREATE OR REPLACE VIEW public.v_overdue_compliance AS
SELECT * FROM public.compliance_items
WHERE status != 'completed' AND status != 'waived' AND due_date < CURRENT_DATE
ORDER BY due_date ASC;
```

### 6.7 Row-Level Security Policies

```sql
-- Enable RLS on all tables
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.matters ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.clients ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.time_entries ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.messages ENABLE ROW LEVEL SECURITY;
-- (apply to all tables)

-- Profiles: users see own profile; admins see all
CREATE POLICY "profiles_select" ON public.profiles FOR SELECT USING (
  id = auth.uid()
  OR EXISTS (SELECT 1 FROM public.profiles WHERE id = auth.uid() AND role IN ('super_admin','managing_partner'))
);

-- Matters: admins see all; attorneys see assigned; clients see own
CREATE POLICY "matters_select" ON public.matters FOR SELECT USING (
  EXISTS (SELECT 1 FROM public.profiles WHERE id = auth.uid() AND role IN ('super_admin','managing_partner'))
  OR assigned_attorney = auth.uid()
  OR assigned_partner = auth.uid()
  OR assigned_paralegal = auth.uid()
  OR EXISTS (SELECT 1 FROM public.matter_team WHERE matter_id = matters.id AND profile_id = auth.uid())
  OR EXISTS (
    SELECT 1 FROM public.clients c
    JOIN public.profiles p ON p.id = auth.uid()
    WHERE c.id = matters.client_id AND c.profile_id = auth.uid() AND p.role = 'client'
  )
);

-- Documents: role-based with confidentiality filter
CREATE POLICY "documents_select" ON public.documents FOR SELECT USING (
  EXISTS (SELECT 1 FROM public.profiles WHERE id = auth.uid() AND role IN ('super_admin','managing_partner'))
  OR (
    uploaded_by = auth.uid()
  )
  OR (
    EXISTS (SELECT 1 FROM public.matters m
      WHERE m.id = documents.matter_id
      AND (m.assigned_attorney = auth.uid() OR m.assigned_paralegal = auth.uid()
        OR EXISTS (SELECT 1 FROM public.matter_team mt WHERE mt.matter_id = m.id AND mt.profile_id = auth.uid()))
    )
    AND confidentiality != 'privileged'
  )
  OR (
    is_shared_client = TRUE
    AND (share_expires_at IS NULL OR share_expires_at > NOW())
    AND EXISTS (
      SELECT 1 FROM public.clients c WHERE c.profile_id = auth.uid()
      AND c.id = documents.client_id
    )
  )
);

-- Invoices: finance + admin see all; attorney sees own matters; client sees own
CREATE POLICY "invoices_select" ON public.invoices FOR SELECT USING (
  EXISTS (SELECT 1 FROM public.profiles WHERE id = auth.uid() AND role IN ('super_admin','managing_partner','finance_manager'))
  OR EXISTS (SELECT 1 FROM public.matters m WHERE m.id = invoices.matter_id AND m.assigned_attorney = auth.uid())
  OR EXISTS (SELECT 1 FROM public.clients c WHERE c.id = invoices.client_id AND c.profile_id = auth.uid())
);

-- Messages: only channel members
CREATE POLICY "messages_select" ON public.messages FOR SELECT USING (
  EXISTS (SELECT 1 FROM public.channels ch WHERE ch.id = messages.channel_id AND auth.uid() = ANY(ch.members))
);
```

---

## 7. Supabase Architecture

### 7.1 Project Configuration

```
Supabase Region:    ap-south-1 (Mumbai) — India data residency
Database:           PostgreSQL 15
Connection Pool:    PgBouncer (transaction mode, max 100 connections)
Auth Providers:     Email/Password, Google OAuth (optional)
Storage Buckets:    documents, avatars, media, cms-assets, receipts
Realtime:           Enabled on: messages, notifications, matters, hearings
Edge Functions:     Node.js (Deno) runtime
```

### 7.2 Supabase Storage Buckets

| Bucket | Access | Purpose | Max Size |
|---|---|---|---|
| `documents` | Private (RLS) | Case documents | 50 MB |
| `avatars` | Public | Profile photos | 5 MB |
| `cms-assets` | Public | Website images | 20 MB |
| `media` | Private (RLS) | Media library | 50 MB |
| `receipts` | Private (RLS) | Expense receipts | 10 MB |
| `signatures` | Private (RLS) | Signed documents | 20 MB |

### 7.3 Edge Functions

| Function | Trigger | Purpose |
|---|---|---|
| `create-notification` | HTTP POST | Write in-app notification rows (delivered via Realtime) |
| `generate-invoice-pdf` | HTTP POST | Render and store invoice PDF |
| `generate-document` | HTTP POST | Merge template + variables |
| `scan-deadlines` | pg_cron (daily 8 AM) | Scan compliance and hearings → create in-app notifications |
| `ocr-document` | Storage trigger | Extract text from uploaded PDFs |
| `conflict-check` | HTTP POST | Cross-reference new client against all parties |
| `generate-matter-number` | DB trigger | Auto-number new matters |

> _Removed from scope: `process-payment-webhook` (Razorpay), `send-welcome-email`, `send-invoice-email` (email delivery), and push dispatch within notifications._

### 7.4 Realtime Subscriptions

```dart
// Example: real-time notifications
supabase.from('notifications')
  .stream(primaryKey: ['id'])
  .eq('user_id', currentUserId)
  .order('created_at', ascending: false)
  .listen((data) { /* update UI */ });

// Real-time messages
supabase.channel('matter-chat-$matterId')
  .onPostgresChanges(
    event: PostgresChangeEvent.insert,
    schema: 'public',
    table: 'messages',
    filter: PostgresChangeFilter(type: FilterType.eq, column: 'channel_id', value: channelId),
    callback: (payload) { /* append message */ }
  ).subscribe();
```

---

## 8. Flutter Architecture

### 8.1 Folder Structure

```
lib/
├── main.dart
├── app.dart                        # MaterialApp + router config
├── core/
│   ├── constants/
│   │   ├── app_colors.dart
│   │   ├── app_typography.dart
│   │   ├── app_spacing.dart
│   │   ├── app_strings.dart
│   │   └── app_routes.dart
│   ├── theme/
│   │   ├── app_theme.dart          # Light + Dark theme
│   │   └── theme_provider.dart
│   ├── utils/
│   │   ├── date_utils.dart
│   │   ├── currency_utils.dart
│   │   ├── validators.dart
│   │   └── file_utils.dart
│   ├── errors/
│   │   ├── app_exception.dart
│   │   └── failure.dart
│   └── extensions/
│       ├── string_extensions.dart
│       └── context_extensions.dart
│
├── data/
│   ├── models/
│   │   ├── profile_model.dart
│   │   ├── client_model.dart
│   │   ├── matter_model.dart
│   │   ├── invoice_model.dart
│   │   ├── document_model.dart
│   │   ├── message_model.dart
│   │   ├── notification_model.dart
│   │   └── ...
│   ├── repositories/
│   │   ├── auth_repository.dart
│   │   ├── client_repository.dart
│   │   ├── matter_repository.dart
│   │   ├── billing_repository.dart
│   │   ├── document_repository.dart
│   │   ├── message_repository.dart
│   │   └── cms_repository.dart
│   └── datasources/
│       ├── supabase_client.dart    # Singleton Supabase client
│       └── local_cache.dart       # Hive local cache
│
├── domain/
│   ├── entities/                  # Pure Dart business objects
│   ├── usecases/                  # Single-responsibility use cases
│   │   ├── auth/
│   │   ├── matters/
│   │   ├── billing/
│   │   └── ...
│   └── repositories/              # Abstract interfaces
│
├── presentation/
│   ├── providers/                 # Riverpod providers
│   │   ├── auth_provider.dart
│   │   ├── matter_provider.dart
│   │   ├── billing_provider.dart
│   │   └── ...
│   ├── pages/
│   │   ├── public/                # Public website pages
│   │   │   ├── home/
│   │   │   ├── about/
│   │   │   ├── practice_areas/
│   │   │   ├── attorneys/
│   │   │   ├── blog/
│   │   │   ├── contact/
│   │   │   └── booking/
│   │   ├── auth/
│   │   │   ├── login_page.dart
│   │   │   ├── forgot_password_page.dart
│   │   │   └── mfa_page.dart
│   │   ├── admin/                 # Admin Dashboard
│   │   │   ├── dashboard/
│   │   │   ├── cms/
│   │   │   ├── users/
│   │   │   ├── settings/
│   │   │   └── analytics/
│   │   ├── lawyer/                # Lawyer Portal
│   │   │   ├── morning_briefing/
│   │   │   ├── matters/
│   │   │   ├── time_billing/
│   │   │   ├── documents/
│   │   │   ├── calendar/
│   │   │   └── knowledge_base/
│   │   ├── client/                # Client Portal
│   │   │   ├── dashboard/
│   │   │   ├── matters/
│   │   │   ├── documents/
│   │   │   ├── invoices/
│   │   │   └── messages/
│   │   └── shared/                # Shared pages (all roles)
│   │       ├── notifications/
│   │       ├── profile/
│   │       ├── messages/
│   │       └── settings/
│   └── widgets/
│       ├── common/
│       │   ├── app_button.dart
│       │   ├── app_text_field.dart
│       │   ├── app_card.dart
│       │   ├── loading_skeleton.dart
│       │   ├── empty_state.dart
│       │   └── error_widget.dart
│       ├── dashboard/
│       │   ├── stat_card.dart
│       │   ├── chart_widget.dart
│       │   ├── kanban_board.dart
│       │   └── calendar_widget.dart
│       └── navigation/
│           ├── sidebar.dart
│           ├── top_nav.dart
│           └── bottom_nav.dart    # Mobile only
│
└── config/
    ├── supabase_config.dart
    ├── firebase_config.dart
    └── env.dart                   # Environment variables
```

### 8.2 Riverpod Provider Architecture

```dart
// State management pattern: AsyncNotifierProvider

// Example: Matters Provider
@riverpod
class MattersNotifier extends _$MattersNotifier {
  @override
  Future<List<MatterModel>> build() async {
    return ref.watch(matterRepositoryProvider).getMatters();
  }

  Future<void> createMatter(CreateMatterDto dto) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      await ref.read(matterRepositoryProvider).createMatter(dto);
      return ref.read(matterRepositoryProvider).getMatters();
    });
  }
}

// Repository pattern
abstract class MatterRepository {
  Future<List<MatterModel>> getMatters({MatterFilter? filter});
  Future<MatterModel> getMatterById(String id);
  Future<MatterModel> createMatter(CreateMatterDto dto);
  Future<MatterModel> updateMatter(String id, UpdateMatterDto dto);
  Future<void> deleteMatter(String id);
  Stream<List<MatterModel>> watchMatters();
}

class SupabaseMatterRepository implements MatterRepository {
  final SupabaseClient _client;
  // Implementation using Supabase
}
```

### 8.3 Navigation Architecture

```dart
// GoRouter with role-based guards
final router = GoRouter(
  initialLocation: '/',
  redirect: (context, state) {
    final auth = ref.read(authProvider);
    if (!auth.isAuthenticated) return '/login';
    if (state.uri.path == '/') return _roleHomePath(auth.role);
    return null;
  },
  routes: [
    // Public routes
    GoRoute(path: '/', builder: (_, __) => HomePage()),
    GoRoute(path: '/about', builder: (_, __) => AboutPage()),
    GoRoute(path: '/services/:slug', builder: (_, state) => PracticeAreaPage(slug: state.pathParameters['slug']!)),
    GoRoute(path: '/attorneys', builder: (_, __) => AttorneysPage()),
    GoRoute(path: '/blog', builder: (_, __) => BlogPage()),
    GoRoute(path: '/contact', builder: (_, __) => ContactPage()),
    GoRoute(path: '/book', builder: (_, __) => BookingPage()),
    // Auth routes
    GoRoute(path: '/login', builder: (_, __) => LoginPage()),
    // Role-specific shell routes
    ShellRoute(
      builder: (_, __, child) => AdminShell(child: child),
      routes: [ /* admin routes */ ],
    ),
    ShellRoute(
      builder: (_, __, child) => LawyerShell(child: child),
      routes: [ /* lawyer routes */ ],
    ),
    ShellRoute(
      builder: (_, __, child) => ClientShell(child: child),
      routes: [ /* client routes */ ],
    ),
  ],
);
```

### 8.4 Responsive Layout Strategy

```dart
// Breakpoints
class AppBreakpoints {
  static const double mobile  = 600;
  static const double tablet  = 900;
  static const double desktop = 1200;
  static const double wide    = 1600;
}

// Responsive builder
class ResponsiveLayout extends StatelessWidget {
  final Widget mobile;
  final Widget? tablet;
  final Widget desktop;
  
  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        if (constraints.maxWidth < AppBreakpoints.mobile) return mobile;
        if (constraints.maxWidth < AppBreakpoints.tablet) return tablet ?? desktop;
        return desktop;
      },
    );
  }
}

// Dashboard shell: collapsible sidebar on web, bottom nav on mobile
class DashboardShell extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ResponsiveLayout(
      mobile: Scaffold(
        body: child,
        bottomNavigationBar: AppBottomNav(),
      ),
      desktop: Row(
        children: [
          CollapsibleSidebar(),
          Expanded(child: Column(
            children: [TopNavBar(), Expanded(child: child)],
          )),
        ],
      ),
    );
  }
}
```

### 8.5 Key Dependencies

```yaml
# pubspec.yaml (key packages)
dependencies:
  flutter: sdk: flutter
  
  # Backend
  supabase_flutter: ^2.x.x
  
  # State management
  flutter_riverpod: ^2.x.x
  riverpod_annotation: ^2.x.x
  
  # Navigation
  go_router: ^13.x.x
  
  # UI
  flutter_animate: ^4.x.x
  fl_chart: ^0.68.x
  table_calendar: ^3.x.x
  data_table_2: ^2.x.x
  
  # Storage & Files
  file_picker: ^8.x.x
  image_picker: ^1.x.x
  path_provider: ^2.x.x
  open_file: ^3.x.x
  
  # (Push notifications removed from scope — no firebase_messaging.
  #  Notifications are in-app, delivered via Supabase Realtime.)

  # Rich text editor
  flutter_quill: ^9.x.x
  
  # PDF
  pdf: ^3.x.x
  printing: ^5.x.x
  
  # Local cache
  hive_flutter: ^1.x.x
  
  # (Payments / razorpay_flutter removed from scope — offline payment
  #  recording only.)

  # Utilities
  intl: ^0.19.x
  uuid: ^4.x.x
  crypto: ^3.x.x
  
dev_dependencies:
  riverpod_generator: ^2.x.x
  build_runner: ^2.x.x
  json_serializable: ^6.x.x
  flutter_lints: ^4.x.x
```

---

## 9. API Design

### 9.1 API Architecture

All API calls are made via the Supabase client SDK using PostgREST. Custom logic is handled by Edge Functions exposed via HTTP.

### 9.2 Edge Function Endpoints

```
Base URL: https://<project-ref>.supabase.co/functions/v1/

POST  /create-notification      body: { user_id, type, title, body, data }
POST  /generate-invoice-pdf     body: { invoice_id }
POST  /generate-document        body: { template_id, variables, matter_id }
POST  /conflict-check           body: { client_name, opposing_party }
POST  /send-esign-request       body: { document_id, signers: [{email, name, order}] }
POST  /schedule-reminder        body: { type, reference_id, due_date }
GET   /generate-matter-report   query: { matter_id, format: 'pdf'|'excel' }
GET   /generate-gst-report      query: { from_date, to_date, format }

# Removed from scope: /send-invoice-email, /razorpay-webhook, and push dispatch.
```

### 9.3 Supabase PostgREST Patterns

```dart
// Paginated matter list
final response = await supabase
  .from('matters')
  .select('*, clients(display_name), profiles!assigned_attorney(first_name, last_name)')
  .eq('status', 'active')
  .order('next_hearing_date', ascending: true)
  .range(offset, offset + pageSize - 1);

// Full-text search
final results = await supabase
  .from('matters')
  .select()
  .textSearch('title', query, type: TextSearchType.websearch);

// Real-time subscription
supabase.from('notifications')
  .stream(primaryKey: ['id'])
  .eq('user_id', userId)
  .listen(onData);
```

---

## 10. Dashboard Wireframes

### 10.1 Admin Dashboard Layout

```
┌─────────────────────────────────────────────────────────────────┐
│ [≡] THE LEX EXSPECTO          [🔍 Search]    [🔔 3] [👤 Admin] │  ← Top Nav
├──────────────┬──────────────────────────────────────────────────┤
│              │                                                    │
│  ● Dashboard │  MORNING BRIEFING                                 │
│  ● CMS       │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────┐│
│    ├ Home    │  │ Active   │ │ Due Today│ │ Revenue  │ │Hours ││
│    ├ About   │  │ Cases    │ │ 3        │ │ MTD      │ │ MTD  ││
│    ├ Services│  │ 47       │ │          │ │ ₹3.2L    │ │ 124  ││
│    ├ Team    │  └──────────┘ └──────────┘ └──────────┘ └──────┘│
│    └ Blog    │                                                    │
│  ● Cases     │  TODAY'S AGENDA          URGENT ALERTS            │
│  ● Clients   │  ┌────────────────────┐  ┌─────────────────────┐ │
│  ● Billing   │  │ 10:30 HC Hearing   │  │ ⚠ Limitation in 3d │ │
│  ● Documents │  │ 2:00  Client Meet  │  │ ⚠ Invoice overdue  │ │
│  ● Analytics │  │ 4:00  Team Review  │  └─────────────────────┘ │
│  ● Team      │  └────────────────────┘                           │
│  ● Compliance│                                                    │
│  ● Knowledge │  PRACTICE AREA DISTRIBUTION    REVENUE TREND      │
│  ● Settings  │  ┌──────────────┐              ┌───────────────┐  │
│              │  │  [Donut      │              │  [Bar Chart]  │  │
│  [Dark Mode] │  │   Chart]     │              │               │  │
│  [v1.0.0]   │  └──────────────┘              └───────────────┘  │
└──────────────┴──────────────────────────────────────────────────┘
```

### 10.2 Matter Detail Page Layout

```
┌────────────────────────────────────────────────────────────────────┐
│ ← Back to Cases    LEX/2026/CIV/001 — Sharma vs Gupta Ltd         │
│ [Active] [High Priority]          Assigned: Adv. R. Mehta          │
├───────────────┬────────────────────────────────────────────────────┤
│ OVERVIEW      │ TIMELINE   HEARINGS   TASKS   DOCS   BILLING   COMM│
│               │                                                     │
│ Client        │  KANBAN PIPELINE                                   │
│ Rahul Sharma  │  [Intake]→[Active]→[Hearing]→[Judgment]→[Closed]  │
│               │                                                     │
│ Next Hearing  │  HEARING LOG                                       │
│ 15 Jun 2026   │  ┌────────────────────────────────────────────┐   │
│               │  │ Date      │ Court │ Judge │ Outcome         │   │
│ Limitation    │  │ 22 May 26 │ CHC   │ Das J │ Adjourned→15Jun│   │
│ 30 Oct 2026   │  └────────────────────────────────────────────┘   │
│               │                                                     │
│ Billed        │  OPEN TASKS (3)                                    │
│ ₹45,000       │  ◻ File written statement by 10 Jun — R. Mehta    │
│               │  ◻ Serve notice to opp party — Paralegal          │
│ Collected     │  ◻ Upload evidence documents — Paralegal           │
│ ₹30,000       │                                                     │
│               │  + Add Task                                        │
└───────────────┴────────────────────────────────────────────────────┘
```

### 10.3 Mobile App Home Screen

```
┌─────────────────────┐
│ Good Morning,       │
│ Adv. Mehta ☀       │
│ Thursday, 6 Jun     │
├─────────────────────┤
│ TODAY              │
│ ┌─────────────────┐ │
│ │ 10:30 CHC Rm 5  │ │
│ │ Sharma vs Gupta │ │
│ └─────────────────┘ │
│ ┌─────────────────┐ │
│ │ 2:00 PM Client  │ │
│ │ Meeting — Bose  │ │
│ └─────────────────┘ │
├─────────────────────┤
│ ⚠ 2 Urgent Alerts  │
├─────────────────────┤
│ QUICK ACTIONS      │
│ [+Case] [⏱ Time]  │
│ [📄 Doc] [💬 Msg] │
├─────────────────────┤
│ 🏠  ⚖  ⏱  📄  👤 │
└─────────────────────┘
```

---

## 11. Website CMS Structure

### 11.1 Content Hierarchy

```
CMS
├── Pages
│   ├── Home
│   │   ├── Hero Section (headline, subheading, CTA, background)
│   │   ├── Stats Bar (numbers + labels)
│   │   ├── Practice Areas Teaser (auto from Practice Areas module)
│   │   ├── Featured Attorneys (select from Attorneys module)
│   │   ├── Testimonials Carousel (auto from Testimonials module)
│   │   ├── Blog Teaser (auto: 3 latest posts)
│   │   └── CTA Banner
│   ├── About Us
│   │   ├── Firm Story
│   │   ├── Mission / Vision / Values
│   │   ├── Milestones Timeline
│   │   └── Team Grid (auto from Attorneys module)
│   ├── Contact
│   │   ├── Contact Details
│   │   ├── Office Hours
│   │   └── Map Embed
│   └── [Custom Pages]
├── Practice Areas (9 service pages)
├── Attorneys (profile directory)
├── Blog Posts
├── Testimonials
├── Case Results
├── FAQ
├── Navigation
│   ├── Header Menu (items + dropdowns)
│   └── Footer (columns + links + legal text)
├── Site Settings
│   ├── Firm Name, Logo, Favicon
│   ├── Primary/WhatsApp Phone
│   ├── Email Address
│   ├── Address
│   ├── Social Links
│   ├── Analytics (GA4 ID, GTM ID)
│   └── Cookie Banner Text
├── SEO
│   ├── Global Default Meta
│   ├── Robots.txt
│   ├── Sitemap Config
│   └── Redirect Rules
└── Media Library
```

### 11.2 CMS Admin Interface Components

- **Rich Text Editor**: Flutter Quill with heading, bold, italic, links, lists, blockquote, image embed.
- **Image Picker**: Opens Media Library with search, upload, and select.
- **Slug Generator**: Auto-generates from title with manual override.
- **Live Preview**: Opens website in iframe/WebView with draft content.
- **Publish Toggle**: Draft → Scheduled → Published → Unpublished.
- **SEO Panel**: Expandable side panel for meta fields with character count indicators.
- **Revision History**: View and restore previous versions of any content item.

---

## 12. Mobile App Structure

### 12.1 Navigation Structure

```
Bottom Navigation (Mobile):
├── 🏠 Home (Morning Briefing)
├── ⚖ Cases (Matter List + Detail)
├── ⏱ Time (Timer + Timesheet)
├── 📄 Docs (Document List + Viewer)
└── 👤 Profile + Settings

Drawer (Mobile):
├── Messages
├── Calendar
├── Tasks
├── Billing
├── Compliance
├── Knowledge Base
├── Quick Links
├── Notifications
└── Help / Support
```

### 12.2 Mobile-Specific Features

- **FR-MOB-001** — Biometric login (fingerprint / face ID) after first password login.
- **FR-MOB-002** — Offline mode: last-fetched cases, calendar, and documents readable offline.
- **FR-MOB-003** — Background sync when connectivity restored.
- **FR-MOB-004** — Mobile camera scan for document upload (scan-to-PDF with auto-crop).
- **FR-MOB-005** — In-app notification deep links (tap an in-app notification → open specific matter/invoice/document). _(Push delivery removed from scope.)_
- **FR-MOB-006** — One-tap call/WhatsApp from client or attorney profile.
- **FR-MOB-007** — In-app timer with lock screen widget (Android).
- **FR-MOB-008** — Pull-to-refresh on all list screens.
- **FR-MOB-009** — Swipe actions on list items (swipe left to mark task done, swipe right to log time).
- **FR-MOB-010** — Haptic feedback on key actions.

### 12.3 Platform-Specific Requirements

| Feature | Android | iOS |
|---|---|---|
| Min SDK | Android 7.0 (API 24) | iOS 14.0 |
| Biometrics | Fingerprint + Face | Touch ID + Face ID |
| Camera scan | ML Kit | VisionKit |
| File access | Storage permission | Files app |
| App Store | Google Play | Apple App Store |

---

## 13. Security Architecture

### 13.1 Authentication Flow

```
User → Login Page
       ↓
  Email + Password → Supabase Auth
       ↓
  JWT Issued (1hr expiry) + Refresh Token (30 days)
       ↓
  [If MFA enabled] → TOTP Prompt
       ↓
  Profile loaded → Role determined → Redirect to role home
       ↓
  All API calls: Authorization: Bearer <JWT>
       ↓
  Supabase RLS evaluates auth.uid() + auth.role() on every query
```

### 13.2 Data Encryption

| Data Type | Encryption |
|---|---|
| Data in transit | TLS 1.3 |
| Data at rest | AES-256 (Supabase managed) |
| Stored files | AES-256 (Supabase Storage) |
| JWT secrets | RS256 asymmetric keys |
| Sensitive columns | Masked in application logs |

### 13.3 DPDP Act 2023 Compliance Measures

- **Privacy Policy** page on website (admin-editable via CMS).
- **Cookie Consent Banner** with granular categories (necessary, analytics, marketing).
- **Data Subject Rights**: Client can request data export or deletion from Client Portal.
- **Purpose Limitation**: Data collected on intake forms used only for stated legal purpose.
- **Data Localisation**: All databases and storage in ap-south-1 (Mumbai).
- **Breach Notification**: Alert system for unauthorized access attempts (Supabase webhook).
- **Data Retention**: Auto-archive policy configurable per data category.

### 13.4 Security Monitoring

- Supabase Auth logs for failed login attempts.
- Rate limiting per user (100 req/min) and per IP (1000 req/min) via Supabase Edge Functions.
- Automated alert when 5+ consecutive login failures from same IP.
- Weekly audit log review report to Super Admin.
- Dependency vulnerability scanning in CI/CD.

---

## 14. MVP Roadmap

### Phase 1 — Foundation (Weeks 1–4)

**Goal**: Working authentication, basic matter management, and public website skeleton.

| # | Deliverable |
|---|---|
| 1.1 | Supabase project setup: database schema, RLS, auth configuration |
| 1.2 | Flutter project scaffold: folder structure, theme, navigation |
| 1.3 | Authentication: login, logout, password reset, JWT + refresh |
| 1.4 | User profile management (all roles) |
| 1.5 | Public website: Home, About, Practice Areas, Contact (static content) |
| 1.6 | Lead capture form → Supabase |
| 1.7 | Admin CMS: basic CRUD for homepage and practice areas |

### Phase 2 — Core Operations (Weeks 5–10)

**Goal**: Full case and client management with time tracking.

| # | Deliverable |
|---|---|
| 2.1 | Client CRUD with KYC checklist |
| 2.2 | Matter CRUD with auto-numbering and conflict check |
| 2.3 | Matter detail page: overview, team, hearing log, tasks, timeline |
| 2.4 | Court calendar with Google Calendar-style views |
| 2.5 | Deadline reminders (Edge Function → in-app notifications) |
| 2.6 | Time tracking: timer, manual entry, timesheet |
| 2.7 | Task management (kanban + list views) |
| 2.8 | Internal messaging (Supabase Realtime) |
| 2.9 | Notification system (in-app, Realtime) |
| 2.10 | Morning Briefing dashboard |

### Phase 3 — Billing & Documents (Weeks 11–15)

**Goal**: Complete billing cycle and document management.

| # | Deliverable |
|---|---|
| 3.1 | Invoice generation with PDF export |
| 3.2 | GST calculations (CGST/SGST/IGST) |
| 3.3 | Offline payment recording + receipts (PDF, in-app download) |
| 3.4 | Payment due/overdue in-app reminders |
| 3.5 | Document upload, versioning, access control |
| 3.6 | Document template library + generation |
| 3.7 | Document sharing with clients (secure link) |
| 3.8 | Expense tracking with receipt upload |
| 3.9 | Financial reports (revenue, AR aging, GST) |

### Phase 4 — Client Portal & Mobile (Weeks 16–20)

**Goal**: Client-facing portal and mobile app.

| # | Deliverable |
|---|---|
| 4.1 | Client Portal: dashboard, matters, documents, invoices, messages |
| 4.2 | Android app: all Phase 1–3 features |
| 4.3 | iOS app: all Phase 1–3 features |
| 4.4 | Biometric login (Android + iOS) |
| 4.5 | Mobile camera scan to PDF |
| 4.6 | Offline read mode |

### Phase 5 — Analytics, Compliance & Knowledge (Weeks 21–24)

**Goal**: Advanced modules.

| # | Deliverable |
|---|---|
| 5.1 | Full analytics dashboard (charts, KPIs, reports) |
| 5.2 | Compliance calendar + limitation tracker |
| 5.3 | CLE tracking module |
| 5.4 | E-signature (DocuSeal integration) |
| 5.5 | OCR for uploaded documents |
| 5.6 | Precedent / knowledge base |
| 5.7 | Full CMS (all website sections) |
| 5.8 | SEO management module |
| 5.9 | QA, performance testing, security audit |

---

## 15. Future Enhancements

| Enhancement | Priority | Notes |
|---|---|---|
| AI-powered legal research assistant | High | GPT-4 API integration for case research |
| Automatic contract review (AI) | High | Flag unusual clauses in uploaded agreements |
| WhatsApp Business API integration | High | Two-way client communication via WhatsApp |
| Court filing status tracker | Medium | Scrape eCourts API for case status updates |
| Client mobile app (separate app) | Medium | Lighter app specifically for client portal |
| Multi-firm / multi-branch | Medium | Umbrella admin for firms with multiple offices |
| Video consultation (WebRTC) | Medium | Built-in video calling — no Zoom dependency |
| Legal aid / pro bono tracker | Low | Separate matter type with reporting |
| Blockchain document verification | Low | Immutable document timestamp on chain |
| Predictive case outcome (ML) | Low | Based on similar case history and judge |
| Virtual legal assistant (chatbot) | Low | Public website chatbot for intake |
| RERA portal sync | Low | Auto-sync project data for property matters |

---

## 16. Development Timeline

```
MONTH 1          MONTH 2          MONTH 3          MONTH 4          MONTH 5          MONTH 6
│◄──── Phase 1 ────►│◄──────────── Phase 2 ───────────►│◄──── Phase 3 ────►│◄─ Phase 4 ─►│◄── Phase 5 ──►│

Week 1–4:           Week 5–10:           Week 11–15:         Week 16–20:         Week 21–24:
■ DB Schema          ■ Client CRUD        ■ Invoicing          ■ Client Portal      ■ Analytics
■ Auth               ■ Matter CRUD        ■ Offline payments   ■ Mobile App         ■ Compliance
■ Flutter scaffold   ■ Calendar           ■ Documents          ■ Offline mode       ■ E-Signature
■ Website skeleton   ■ Time tracking      ■ Templates          ■ Biometrics         ■ OCR
■ Basic CMS          ■ Tasks              ■ Expenses           ■ Camera scan        ■ Knowledge base
■ Lead form          ■ Messaging          ■ Reports                                 ■ Full CMS
                     ■ Notifications      ■ PDF gen                                  ■ SEO mgmt
                     ■ Morning Briefing                                             ■ QA + Security
```

### Team Composition (Recommended)

| Role | Count | Focus |
|---|---|---|
| Flutter Developer (Senior) | 1 | Architecture, complex UI, performance |
| Flutter Developer (Mid) | 1 | Feature screens, mobile app |
| Backend Developer | 1 | Supabase schema, Edge Functions, RLS |
| UI/UX Designer | 1 | Figma designs, design system |
| QA Engineer | 1 | Testing, bug triage |
| Project Manager | 1 | Coordination, client communication |

### Estimated Timeline Summary

| Phase | Duration | Key Milestone |
|---|---|---|
| Phase 1 | 4 weeks | Authenticated app with working website |
| Phase 2 | 6 weeks | Full matter + time management operational |
| Phase 3 | 5 weeks | Complete billing cycle live |
| Phase 4 | 5 weeks | Client portal + mobile apps on stores |
| Phase 5 | 4 weeks | All advanced modules + QA complete |
| **Total** | **24 weeks** | **Production launch** |

---

## Appendix A — Glossary

| Term | Definition |
|---|---|
| Matter | A legal case or transaction handled by the firm |
| RLS | Row-Level Security — Supabase/PostgreSQL feature enforcing data access at the database layer |
| JWT | JSON Web Token — used for authenticated API requests |
| DPDP | Digital Personal Data Protection Act 2023 (India) |
| CLE | Continuing Legal Education — professional development requirement for advocates |
| AML | Anti-Money Laundering — regulatory compliance requirement |
| KYC | Know Your Customer — client identification and verification process |
| OCR | Optical Character Recognition — extracts searchable text from scanned documents |
| PITR | Point-in-Time Recovery — ability to restore database to any moment in history |
| GST | Goods and Services Tax (India) — 18% on legal services |
| CHC | Calcutta High Court |
| RRULE | Recurrence Rule — iCal standard format for recurring events |

## Appendix B — Environment Variables

```env
# Supabase
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_ANON_KEY=<anon-key>
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>  # Edge Functions only

# (Firebase / FCM removed — no push notifications.)
# (Razorpay removed — no online payments.)
# (Resend / email removed — no outbound email.)

# App
APP_ENV=production
APP_BASE_URL=https://thelexexspecto.in
SUPPORT_WHATSAPP=+916290758953
```

---

*Document prepared by: Development Team*  
*Client: The Lex Exspecto, Kolkata*  
*Version 1.0.0 — June 2026*  
*All specifications in this document are FINAL REQUIREMENTS. No feature is to be removed, simplified, or substituted without explicit written approval from the Managing Partner.*
