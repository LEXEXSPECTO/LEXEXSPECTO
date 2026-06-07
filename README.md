# The Lex Exspecto — Law Firm Management Platform

Production-ready legal-tech platform for **The Lex Exspecto**, Kolkata. Built on Flutter + Supabase.
See [LexExspecto_SRS_Document.md](LexExspecto_SRS_Document.md) for the full specification and [TASKS.md](TASKS.md) for the task breakdown.

## Stack

| Layer | Technology |
|---|---|
| Frontend | Flutter 3.x (Web, Android, iOS) |
| State | Riverpod 2.x/3.x |
| Backend | Supabase (PostgreSQL 15, Auth, Storage, Realtime) |
| Notifications | In-app via Supabase Realtime |
| E-Signature | DocuSeal |
| Region | ap-south-1 (Mumbai) — India data residency |

## Getting Started

### 1. Prerequisites
- Flutter SDK ≥ 3.11 (`flutter --version`)
- Supabase CLI (`supabase --version`)

### 2. Configure environment
Secrets are provided at runtime via `--dart-define`, never committed (SRS Appendix B).

```bash
cp env.example.json env.json   # then fill in your Supabase keys
```

### 3. Install & run
```bash
flutter pub get
flutter run -d chrome --dart-define-from-file=env.json
```

Without `env.json`, the app runs in **UI-only mode** (no backend) so screens still render.

### 4. Tests & analysis
```bash
flutter analyze
flutter test
```

## Project Structure (SRS §8.1)

```
lib/
├── config/        # env, Supabase, router
├── core/          # constants, theme, utils, errors, extensions
├── data/          # models, repositories, datasources (Supabase + Hive)
├── domain/        # entities, usecases, repository interfaces
└── presentation/  # providers (Riverpod), pages, widgets
supabase/
├── migrations/    # SQL schema, RLS, triggers (Phase 1)
└── functions/     # Edge Functions
```

## Roadmap

5 phases over 24 weeks — see [TASKS.md](TASKS.md). **Phase 0 (setup) is complete.**

---
*Confidential — Internal Development Use Only.*
