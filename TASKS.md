# Lex Exspecto — Project Task Breakdown

**Source:** [LexExspecto_SRS_Document.md](LexExspecto_SRS_Document.md) v1.1.0
**Stack:** Flutter 3.x (Web/Android/iOS) · Riverpod 2.x · Supabase (PostgreSQL 15, Auth, Storage, Realtime) · DocuSeal
**Timeline:** 24 weeks · 5 phases

> Legend: `[ ]` todo · `[~]` in progress · `[x]` done · `[!]` blocked
> Each task links back to its SRS requirement ID(s) where applicable.
>
> **Out of scope (SRS v1.1.0 revision):** push notifications (FCM), outbound email (Resend), and online payments (Razorpay). Notifications are in-app only; offline payment recording is retained.

---

## Phase 0 — Project Setup & Foundations (pre-work)

### 0.1 Tooling & Repo
- [x] Initialize git repository (`git init`) and set up `.gitignore` for Flutter
- [ ] Create branch strategy (main / develop / feature branches) — _needs remote; develop branch to be created at first push_
- [x] Set up CI/CD pipeline with dependency vulnerability scanning — NFR-SEC-013 _(`.github/workflows/ci.yml`: analyze/test + Trivy scan)_
- [x] Configure environment variable management — see Appendix B (`env.dart` + `env.example.json`, `--dart-define-from-file`)

### 0.2 Supabase Project — §7.1
- [~] Create Supabase project in `ap-south-1` (Mumbai) — NFR-COMP-005, NFR-SEC-002 _(local `supabase init` done; cloud project needs account/login)_
- [ ] Configure PgBouncer connection pool (transaction mode, max 100) — NFR-SCALE-002 _(cloud dashboard)_
- [ ] Configure Auth providers: Email/Password + Google OAuth (optional) _(cloud dashboard)_
- [ ] Create storage buckets: `documents`, `avatars`, `media`, `cms-assets`, `receipts`, `signatures` — §7.2 _(SQL migration in Phase 1)_
- [ ] Enable Realtime on: `messages`, `notifications`, `matters`, `hearings` _(after tables exist, Phase 1)_
- [ ] Enable daily backups (30-day retention) + PITR — NFR-AV-002, NFR-AV-003 _(cloud dashboard)_

### 0.3 Flutter Scaffold — §8.1
- [x] Create Flutter project + folder structure (core/data/domain/presentation/config)
- [x] Add key dependencies (pubspec.yaml) — §8.5 _(riverpod_lint/custom_lint skipped: incompatible w/ SDK-pinned `meta`)_
- [x] Set up theme: light + dark mode with system detection — §8 core/theme, NFR-USE-002
- [x] Set up constants (colors, typography, spacing, strings, routes)
- [~] Configure GoRouter with role-based redirect guards — §8.3 _(route table + placeholders done; auth guards wired in Phase 1.2)_
- [x] Build ResponsiveLayout + breakpoints (mobile 600 / tablet 900 / desktop 1200 / wide 1600) — §8.4
- [x] Singleton Supabase client + Hive local cache datasources

> **Phase 0 verified:** `flutter analyze` clean (1 deprecation info), `flutter test` 6/6 pass, `flutter build web` exit 0.

---

## Phase 1 — Foundation (Weeks 1–4)
**Goal:** Working auth, basic matter management, public website skeleton.

### 1.1 Database Schema & RLS — §6
- [x] Create schema groups: `public`, `cms`, `audit` — §6.1 _(0001–0008 migrations)_
- [x] All 28 application tables with indexes, triggers, views, RLS — §6.2–6.7 _(0002–0011)_
- [x] Storage buckets (6) + policies — §7.2 _(0012)_
- [x] Seed: 9 practice areas + site settings — _(0013, idempotent)_
- [ ] Apply migrations to Supabase project _(manual — `supabase db push` when ready)_

### 1.2 Authentication — §13.1
- [x] Login page (email + password) — FR-CP-001 _(`login_page.dart`)_
- [x] Logout flow _(AppShell trailing actions → `authProvider.signOut()`)_
- [x] Password reset / forgot-password page — _(`forgot_password_page.dart`)_
- [x] JWT 1hr + refresh token rotation — NFR-SEC-003 _(Supabase `autoRefreshToken: true`)_
- [x] MFA / TOTP page scaffold — NFR-SEC-006 _(`mfa_page.dart`; factorId wired Phase 2)_
- [x] Password policy enforcement (8+chars, upper/number/special) — NFR-SEC-005 _(`Validators.password`)_
- [x] Auth provider (Riverpod) + role-based home redirect — §8.3 _(`auth_provider.dart`, `app_router.dart`)_

### 1.3 User Profile Management
- [x] Profile model + repository — §8.1 _(`profile_model.dart`, `auth_repository.dart`)_
- [x] View/edit profile (all roles) — Deliverable 1.4 _(`profile_page.dart`)_
- [ ] Avatar upload (avatars bucket) _(Phase 1 remaining)_
- [x] Role & permission matrix enforcement — §5.2 _(RLS in 0011, Riverpod guards in router)_

### 1.4 Public Website Skeleton — §3.1
- [x] Home page: hero, stats bar, practice grid, CTA, footer — FR-WEB-001..007 _(`home_page.dart`)_
- [x] WhatsApp floating button — FR-WEB-008 _(`whatsapp_fab.dart`)_
- [ ] Lead capture form → `leads` table — FR-WEB-009 _(Phase 1 remaining)_
- [ ] Cookie consent banner (DPDP) — FR-WEB-010 _(Phase 1 remaining)_
- [x] About Us page — FR-WEB-011..016 _(`about_page.dart`)_
- [x] Practice Area pages (9) — FR-WEB-017..019 _(`practice_area_page.dart`)_
- [x] Contact page (form) — FR-WEB-030..033 _(`contact_page.dart`)_

### 1.5 Admin CMS — Basic — §3.2
- [x] Admin dashboard shell + navigation — _(`admin_dashboard_page.dart`, `app_shell.dart`)_
- [ ] Home page sections CRUD + publish/preview — §3.2.1 _(Phase 1 remaining)_
- [ ] Practice areas CRUD + publish — §3.2.1 _(Phase 1 remaining)_
- [ ] Rich text editor (Flutter Quill) — §11.2 _(Phase 1 remaining)_
- [ ] Slug generator + live preview — §11.2 _(Phase 1 remaining)_

---

## Phase 2 — Core Operations (Weeks 5–10)
**Goal:** Full case & client management with time tracking.

### 2.1 Client Management — Deliverable 2.1
- [ ] Client CRUD (individual / company / huf / trust) — §6.2.2
- [ ] Client code auto-generation (`LEX/CLI/2026/001`)
- [ ] KYC document checklist (Aadhar, PAN, address, company docs) — FR-COMP-017
- [ ] Duplicate detection on name + phone — FR-COMM-006
- [ ] AML flag for high-value matters — FR-COMP-018

### 2.2 Matter / Case Management — §3.3.2
- [ ] Matter CRUD + auto-numbering (`LEX/2026/CIV/001`) — FR-CASE-001, 002
- [ ] Conflict-of-interest check (`conflict-check` Edge Function) — FR-CASE-003, §7.3
- [ ] Case intake form → auto-convert to matter — FR-CASE-004
- [ ] Matter linking (related cases) — FR-CASE-005
- [ ] Matter detail: overview card, timeline view — FR-CASE-006, 007
- [ ] Kanban board (Intake→Active→…→Archived) — FR-CASE-008
- [ ] Hearing log CRUD — FR-CASE-009, §6.2.5
- [ ] Orders & judgments tracker — FR-CASE-010
- [ ] Opposing party details — FR-CASE-011
- [ ] Case notes (visibility toggle: attorney/staff/client) — FR-CASE-012
- [ ] Task list within case — FR-CASE-013
- [ ] Communication log — FR-CASE-017
- [ ] Full-text search + filters + saved presets — FR-CASE-018..020
- [ ] Export case list (Excel/CSV/PDF) — FR-CASE-021
- [ ] Case closure checklist + outcome recording + archive — FR-CASE-028..031

### 2.3 Court Calendar & Deadlines — §3.3.2
- [ ] Calendar views (day/week/month/agenda) — FR-CASE-022
- [ ] Deadline types + entry — FR-CASE-023
- [ ] Automated in-app reminders (30/7/3/1/same-day) via `scan-deadlines` — FR-CASE-024, §7.3
- [ ] Limitation period calculator — FR-CASE-025
- [ ] Court holiday integration (national + WB) — FR-CASE-026
- [ ] iCal / Google Calendar sync — FR-CASE-027

### 2.4 Time Tracking — §3.3.3
- [ ] One-click timer (desktop + mobile) — FR-BILL-001
- [ ] Manual time entry — FR-BILL-002
- [ ] Activity type library — FR-BILL-003
- [ ] Daily timesheet (drag-adjust, inline edit) — FR-BILL-004
- [ ] Weekly/monthly summary — FR-BILL-005
- [ ] Configurable time increment — FR-BILL-006
- [ ] Approval workflow (submit→approve→invoiced) — FR-BILL-007
- [ ] Billable hours target ring — FR-BILL-008
- [ ] Non-billable categorisation — FR-BILL-009

### 2.5 Task Management — §3.3.7
- [ ] Task CRUD (title, assignee, due, priority, matter, tags) — FR-TEAM-005
- [ ] Task views (My/Team/By Matter/By Assignee/Overdue) — FR-TEAM-006
- [ ] Kanban task board — FR-TEAM-007
- [ ] Task dependencies — FR-TEAM-008
- [ ] Recurring tasks (RRULE) — FR-TEAM-009
- [ ] Task comments + attachments — FR-TEAM-010
- [ ] Overdue escalation to supervisor — FR-TEAM-012

### 2.6 Internal Messaging — §3.3.4
- [ ] Channels (general / matter / direct / group) — FR-COMM-007, 008
- [ ] Matter-scoped message threads — FR-COMM-009
- [ ] File sharing in messages — FR-COMM-010
- [ ] @mention notifications — FR-COMM-011
- [ ] Read receipts — FR-COMM-012
- [ ] Realtime delivery (Supabase Realtime) — FR-COMM-013, §7.4
- [ ] Message full-text search — FR-COMM-014

### 2.7 Notifications (in-app only) — §3.3.4
- [ ] In-app notification bell (categorised) — FR-COMM-021
- [ ] Realtime delivery of notification rows (Supabase Realtime) — §7.4
- [ ] In-app notification preferences (per-user) — FR-COMM-021
- [ ] Snooze + mark-all-read — FR-COMM-024
- [ ] Non-dismissable critical alerts (<24h) — FR-COMM-025
- [ ] `create-notification` Edge Function — §7.3

_Removed from scope: FCM push (FR-COMM-022), email notifications (FR-COMM-023)._

### 2.8 Morning Briefing — §3.3.1
- [ ] Personalised greeting + date + Kolkata weather — FR-MB-001
- [ ] Today's agenda (hearings/appointments/deadlines) — FR-MB-002
- [ ] Urgent alerts panel — FR-MB-003
- [ ] New inquiries since last login — FR-MB-004
- [ ] Unread messages/notifications count — FR-MB-005
- [ ] Today's billing summary — FR-MB-006
- [ ] Case status changes feed — FR-MB-007
- [ ] Upcoming court dates (next 7 days) — FR-MB-008
- [ ] Team availability widget — FR-MB-009
- [ ] Quick action buttons — FR-MB-010
- [ ] Quote of the day + pinned announcements — FR-MB-011, 012
- [ ] Role-adaptive layout

---

## Phase 3 — Billing & Documents (Weeks 11–15)
**Goal:** Complete billing cycle and document management.

### 3.1 Invoicing — §3.3.3
- [ ] Invoice generation from time + fixed fees + expenses — FR-BILL-010
- [ ] Branded templates (logo, GST number) — FR-BILL-011
- [ ] Line items (time/fixed/disbursement/court fee/etc.) — FR-BILL-012
- [ ] GST calc 18% (CGST/SGST/IGST split) — FR-BILL-013, NFR-COMP-003
- [ ] Retainer invoice + balance tracking — FR-BILL-014
- [ ] Invoice statuses workflow — FR-BILL-015
- [ ] PDF generation (`generate-invoice-pdf`) + in-app download — FR-BILL-016, §7.3
- [ ] Configurable numbering (`LEX/INV/2026/001`) — FR-BILL-017
- [ ] Credit notes & adjustments — FR-BILL-018
- [ ] Recurring invoices for retainers — FR-BILL-019

### 3.2 Payments (offline recording only) — §3.3.3
- [ ] Offline payment recording (NEFT/cheque/cash/UPI ref/card ref) — FR-BILL-021
- [ ] Receipt auto-generation + in-app PDF download — FR-BILL-022
- [ ] Partial payment + balance tracking — FR-BILL-023
- [ ] Payment due/overdue in-app reminders — FR-BILL-024
- [ ] Payment history per client/matter — FR-BILL-025

_Removed from scope: Razorpay online payment (FR-BILL-020), `process-payment-webhook` Edge Function._

### 3.3 Financial Reports — §3.3.3
- [ ] Revenue dashboard (billed/collected/outstanding/write-offs) — FR-BILL-026
- [ ] Attorney productivity report — FR-BILL-027
- [ ] Matter profitability — FR-BILL-028
- [ ] AR aging (0-30/31-60/61-90/90+) — FR-BILL-029
- [ ] GST report (`generate-gst-report`) — FR-BILL-030, §9.2
- [ ] Trust/retainer balance sheet — FR-BILL-031
- [ ] Export to Excel/PDF — FR-BILL-032

### 3.4 Expense Tracking — §3.3.3
- [ ] Record case expenses (court fees/travel/courier) — FR-BILL-033
- [ ] Receipt upload (camera or file) — FR-BILL-034
- [ ] Expense approval workflow — FR-BILL-035
- [ ] Billable/non-billable flag — FR-BILL-036

### 3.5 Document Management — §3.3.8
- [ ] Central repository (client→matter→type) — FR-DOC-001, 002
- [ ] Version control + diff — FR-DOC-003
- [ ] Upload: drag-drop + camera scan — FR-DOC-004
- [ ] Format/size validation (PDF/DOCX/XLSX/JPG/PNG/MP4, 50MB) — FR-DOC-005, 006
- [ ] In-browser preview — FR-DOC-007
- [ ] Access log — FR-DOC-008
- [ ] Document expiry tracking — FR-DOC-009
- [ ] Bulk download as ZIP — FR-DOC-010
- [ ] Full-text search (OCR via `ocr-document`) — FR-DOC-011, §7.3
- [ ] Folder drag-drop reorg — FR-DOC-012
- [ ] Secure client share link (expiry) — FR-DOC-013
- [ ] Confidentiality classification — FR-DOC-014

### 3.6 Document Templates — §3.3.8
- [ ] Template library w/ variables (`{{client_name}}` etc.) — FR-DOC-015
- [ ] Template categories — FR-DOC-016
- [ ] One-click generation (`generate-document`) — FR-DOC-017, §7.3
- [ ] Template CRUD (Admin/MP only) — FR-DOC-018

---

## Phase 4 — Client Portal & Mobile (Weeks 16–20)
**Goal:** Client-facing portal and mobile apps.

### 4.1 Client Portal — §3.4
- [ ] Secure login (password / OTP) — FR-CP-001
- [ ] Dashboard (matters/hearing/balance/docs/messages) — FR-CP-002
- [ ] Matter list with status + next steps — FR-CP-003
- [ ] Hearing schedule (calendar) — FR-CP-004
- [ ] Secure document access (view/download shared) — FR-CP-005
- [ ] Invoice list + PDF download (offline payment, no online gateway) — FR-CP-006
- [ ] Secure messaging with attorney — FR-CP-007
- [ ] Consultation booking — FR-CP-008
- [ ] Profile + KYC upload — FR-CP-009
- [ ] Case update notifications — FR-CP-010
- [ ] Post-closure satisfaction survey — FR-CP-011

### 4.2 Mobile App (Android + iOS) — §12
- [ ] Bottom nav (Home/Cases/Time/Docs/Profile) + drawer — §12.1
- [ ] Port Phase 1–3 features to mobile — 4.3, 4.4
- [ ] Biometric login (fingerprint/face) — FR-MOB-001, 4.5
- [ ] Offline read mode (cached cases/calendar/docs) — FR-MOB-002, NFR-USE-005
- [ ] Background sync on reconnect — FR-MOB-003
- [ ] Camera scan-to-PDF (auto-crop) — FR-MOB-004, 4.6
- [ ] In-app notification deep links — FR-MOB-005
- [ ] One-tap call/WhatsApp — FR-MOB-006
- [ ] In-app timer + lock screen widget (Android) — FR-MOB-007
- [ ] Pull-to-refresh — FR-MOB-008
- [ ] Swipe actions — FR-MOB-009
- [ ] Haptic feedback — FR-MOB-010
- [ ] Platform config: min SDK, store builds — §12.3

---

## Phase 5 — Analytics, Compliance & Knowledge (Weeks 21–24)
**Goal:** Advanced modules + QA.

### 5.1 Analytics — §3.3.6
- [ ] Firm overview KPI cards — FR-ANA-001
- [ ] Revenue trend bar chart (12 mo) — FR-ANA-002
- [ ] Practice area donut — FR-ANA-003
- [ ] Attorney utilization heatmap — FR-ANA-004
- [ ] Case status funnel — FR-ANA-005
- [ ] Win/loss ratio — FR-ANA-006
- [ ] Client acquisition source — FR-ANA-007
- [ ] Outstanding invoices aging chart — FR-ANA-008
- [ ] Top 10 clients (YTD) — FR-ANA-009
- [ ] New vs returning ratio — FR-ANA-010
- [ ] Per-attorney dashboard + leaderboard — FR-ANA-011..013
- [ ] Financial analytics (realization/collection/write-off) — FR-ANA-014..017
- [ ] Revenue forecast + deadline-risk report — FR-ANA-018, 019
- [ ] Report builder + scheduled in-app generation + date picker — FR-ANA-020..022

### 5.2 Compliance & CLE — §3.3.9
- [ ] Compliance calendar (GST/IT/ROC/MCA/FEMA/RERA/SEBI) — FR-COMP-001
- [ ] Custom compliance entries + checklists — FR-COMP-002, 003
- [ ] Status workflow + reminders — FR-COMP-004, 005
- [ ] Assigned accountability + court fees tracker — FR-COMP-006, 007
- [ ] Limitation tracker + warnings (<60d / <14d critical) — FR-COMP-008..010
- [ ] CLE credit tracking + event log + target + progress — FR-COMP-011..015
- [ ] Conflict register + KYC checklist + AML + retention — FR-COMP-016..019

### 5.3 Knowledge Management — §3.3.10
- [ ] Precedent library + entries + search — FR-KM-001..003
- [ ] Bookmarking + matter linking + rating/comments — FR-KM-004..006
- [ ] Research notes + request workflow + memo template — FR-KM-007..010
- [ ] Internal wiki + onboarding + guides + version history — FR-KM-011..014

### 5.4 E-Signature — §3.3.8
- [ ] Send for e-sign (`send-esign-request`, DocuSeal) — FR-DOC-019, §7.3
- [ ] Multi-party ordered signing — FR-DOC-020
- [ ] Status tracking — FR-DOC-021
- [ ] Auto-save signed doc to matter — FR-DOC-022
- [ ] Audit trail embedded in PDF — FR-DOC-023
- [ ] Signer links (via DocuSeal provider) + in-person mode — FR-DOC-024, 025

### 5.5 Full CMS & SEO — §3.2, §11
- [ ] Remaining CMS modules: attorneys, team, blog, news, testimonials, case results, FAQ, footer, header, contact info — §3.2.1
- [ ] Media library (upload/resize/WebP/folders/search/usage) — FR-CMS-001..006
- [ ] SEO management (meta/robots/sitemap/JSON-LD/redirects/score) — FR-CMS-007..011
- [ ] Blog & articles front-end (listing/article/SEO) — FR-WEB-022..024
- [ ] Case results + FAQ front-end — FR-WEB-025..029
- [ ] Consultation booking front-end — FR-WEB-034..037

### 5.6 Quick Links & Resources — §3.3.5
- [ ] Personalised quick links + firm-wide pinned — FR-QL-001, 002
- [ ] Govt/court portal links — FR-QL-003
- [ ] Recent matters/docs + templates shortcuts — FR-QL-004, 005
- [ ] Legal calendar + phone directory + emergency contacts — FR-QL-006..008

### 5.7 Team & Delegation Hub — §3.3.7
- [ ] Team directory + workload overview — FR-TEAM-001, 002
- [ ] Case reassignment + delegation log — FR-TEAM-003, 004
- [ ] Leave request + approval + calendar + court duty — FR-TEAM-013..016
- [ ] Performance summary + goal tracking — FR-TEAM-017, 018

### 5.8 QA, Performance & Security Audit — Deliverable 5.10
- [ ] Performance targets validation — §4.1
- [ ] Load test 500 concurrent sessions — NFR-SCALE-005
- [ ] Security audit (rate limiting, CSRF, masking, vuln scan) — NFR-SEC-008..013
- [ ] WCAG 2.1 AA accessibility audit (website) — NFR-COMP-004
- [ ] DPDP compliance verification (export/delete, consent, retention) — §13.3
- [ ] Bug triage + regression suite

---

## Cross-Cutting / Non-Functional (ongoing)
- [ ] Performance budgets enforced (LCP<2.5s, API<500ms, query<100ms) — §4.1
- [ ] Loading skeletons (not spinners) everywhere — NFR-USE-004
- [ ] Keyboard navigation throughout dashboard — NFR-USE-003
- [ ] Onboarding tour per role — NFR-USE-006
- [ ] Graceful degradation / read-only mode — NFR-AV-004
- [ ] IP allowlisting for Admin dashboard — NFR-SEC-007
- [ ] Audit-complete logging on all mutations — §1.4, §6.5
- [ ] Sensitive data masking in logs (phone/email/PAN/Aadhar) — NFR-SEC-012

---

*Derived from SRS v1.0.0. All features are FINAL requirements per the Managing Partner directive — no removal/simplification without written approval.*
