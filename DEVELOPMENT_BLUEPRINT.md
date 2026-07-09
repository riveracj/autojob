# AUTOJOB.AI — Full Development Blueprint

> **Status:** UI prototype exists (Bootstrap 5 static pages). Backend, database, and integrations are not yet built.
>
> **Stack:** Laravel API · Sanctum · Redis · Claude API · Bootstrap 5 · PayMongo (PH) or Midtrans/Xendit (ID)

---

## Developer Docs (start here)

| Doc | Audience |
|-----|----------|
| [docs/SUMMARY.md](./docs/SUMMARY.md) | Both — overview + conflict rules |
| [docs/DEVELOPER-1.md](./docs/DEVELOPER-1.md) | Backend + AI engineer |
| [docs/DEVELOPER-2.md](./docs/DEVELOPER-2.md) | Frontend + UX engineer |
| [docs/API_CONTRACT.md](./docs/API_CONTRACT.md) | Shared API spec (Dev 1 owns updates) |

## Table of Contents

1. [Current State](#current-state)
2. [Phase 1 — MVP (Core Platform)](#phase-1--mvp-core-platform)
3. [Phase 2 — AI Ranking Engine](#phase-2--ai-ranking-engine)
4. [Phase 3 — SaaS & Monetization](#phase-3--saas--monetization)
5. [Phase 4 — AI Analytics Engine](#phase-4--ai-analytics-engine)
6. [Phase 5 — Scale & Ecosystem](#phase-5--scale--ecosystem)
7. [System Architecture](#system-architecture)
8. [Database Schema (Complete)](#database-schema-complete)
9. [API Endpoints](#api-endpoints)
10. [Repo Structure](#repo-structure)
11. [Team Structure](#team-structure)
12. [Build Order & Timeline](#build-order--timeline)

---

## Current State

| Area | Blueprint target | Repo today |
|------|------------------|------------|
| Backend | Laravel API + Sanctum | None |
| Database | Full schema | None |
| Auth | Login + email verification | Client-side forms only |
| Job board | Dynamic CRUD | Static mock cards (`jobs.html`) |
| Employer dashboard | Full workflow | Partial UI (`account.html`) |
| AI ranking | Claude API + Redis | UX prototype (`train.html`) |
| Payments | PayMongo / local gateway | Billing placeholder only |
| Frontend | Bootstrap 5 | Bootstrap 5.3.3 — aligned |

### Existing pages (reuse, do not rebuild)

| File | Maps to |
|------|---------|
| `index.html` | Landing page |
| `jobs.html` | Job board + filters |
| `register.html` | Auth — employer / job seeker roles |
| `signin.html` | Auth |
| `account.html` | Employer profile & settings |
| `train.html` | AI job configuration wizard (Phase 2) |
| `privacy.html`, `terms.html` | Legal |

---

## Phase 1 — MVP (Core Platform)

### Objective

Build a fully working job board with authentication, job posting, and application workflow.

### Core Features

#### Authentication

- Laravel Sanctum (token-based API auth)
- Email verification required before applying or posting jobs
- Password reset flow

#### User Roles

| Role | Slug |
|------|------|
| Employer | `employer` |
| Job seeker | `job_seeker` |

#### Job System (Employer)

- Create, edit, delete, and close job posts
- Attach required skills via `job_skills`

**Job fields:**

| Field | Type | Notes |
|-------|------|-------|
| `title` | string | Required |
| `description` | text | Required |
| `requirements` | text | Optional |
| `salary_min` | decimal | Optional |
| `salary_max` | decimal | Optional |
| `location` | string | Required |
| `job_type` | enum | `remote`, `on_site`, `hybrid` |
| `status` | enum | `draft`, `open`, `closed` |

#### Job Seeker System

- Profile creation (headline, location, bio)
- Skills input (linked to `skills` table)
- Resume upload (PDF / DOCX)
- Profile completeness score (rule-based, no AI)

**Completeness rules (example):**

| Field | Points |
|-------|--------|
| Name + email verified | 20 |
| Headline | 10 |
| Location | 10 |
| At least 3 skills | 20 |
| Resume uploaded | 30 |
| Bio (50+ chars) | 10 |

#### Applications System

- Apply to open jobs (one application per user per job)
- Store cover letter, resume snapshot, timestamp, status

**Application statuses:** `pending`, `reviewed`, `shortlisted`, `rejected`, `hired`

#### Resume Parsing (Basic)

- **Phase 1:** [smalot/pdfparser](https://github.com/smalot/pdfparser) for PDF text extraction
- **Optional later:** AWS Textract for scanned PDFs
- Extract raw text only — no AI processing in Phase 1
- Store parsed text in `profiles.resume_text` and snapshot on application

#### Frontend Pages (Phase 1)

| Page | Status | Action |
|------|--------|--------|
| Landing | Exists (`index.html`) | Wire search to API |
| Login / Register | Exists | Connect to Sanctum |
| Job board | Exists (`jobs.html`) | Fetch from API |
| Job details | **Missing** | Create `job-detail.html` |
| Apply page | **Missing** | Create `apply.html` |
| Employer dashboard | Partial | Create `dashboard.html` |
| Job seeker profile | **Missing** | Create `profile.html` |

---

## Phase 2 — AI Ranking Engine

### Objective

AI-powered candidate ranking using the Claude API (Sonnet).

### AI Processing Flow

**Step 1 — Input**

- Job description, requirements, required skills
- Candidate resume text, skills, experience, education, location

**Step 2 — Prompt structure**

```
JOB:
- title, requirements, skills needed

CANDIDATES:
- resume text, skills, experience, education, location
```

**Step 3 — AI output (JSON per candidate)**

```json
{
  "candidate_id": 1,
  "score": 87,
  "skills_score": 90,
  "experience_score": 80,
  "education_score": 85,
  "location_score": 95,
  "reasoning": "Strong match in backend Laravel and API development..."
}
```

### Weight System (Employer Controlled)

`employer_weights` table stores per-employer preferences.

**Final score calculation:**

```
final_score =
  (skills_score      × skills_weight)     +
  (experience_score  × experience_weight) +
  (education_score   × education_weight)  +
  (location_score    × location_weight)
```

> Weights must sum to `1.0` (enforce in API validation).

Default weights: 40% skills · 30% experience · 20% education · 10% location

### Redis Caching

- Cache key: `{job_id}:{applicants_hash}:{weights_hash}`
- TTL: 24 hours (configurable)
- Invalidate when new application arrives or weights change

### UI

Port `train.html` wizard → persists job + AI config, triggers ranking on demand.

---

## Phase 3 — SaaS & Monetization

### Pricing Plans

| Plan | Price | AI searches | Features |
|------|-------|-------------|----------|
| Free | ₱0 | 3 / month | Basic ranking |
| Starter | ₱499 | 20 / month | Top 10 results |
| Pro | ₱1,299 | Unlimited | Full analytics |
| Pay-per-search | ₱99–₱199 | 1 per purchase | On-demand |

> **Market note:** Current UI targets Indonesia (`autojob.id`). If launching in ID first, swap PayMongo for Midtrans/Xendit and use IDR pricing. Architecture stays the same.

### Payment Integration

**Philippines:** PayMongo (GCash, Maya, card)

**Indonesia:** Midtrans or Xendit

**Flow:**

1. User selects plan
2. Redirect to checkout
3. Webhook confirms payment
4. Subscription / quota activated

### Billing Tables

- `subscriptions` — plan, status, renewal date
- `invoices` — amount, status, PDF link
- `payment_logs` — gateway response audit trail
- `search_quota` — monthly limit, used count, reset date

---

## Phase 4 — AI Analytics Engine

### `ai_analyses` Table

Stores every AI run for cost tracking and dashboard charts.

| Column | Purpose |
|--------|---------|
| `job_id` | Which job was ranked |
| `candidate_id` | Which applicant |
| `score_json` | Full AI breakdown |
| `reasoning` | Human-readable explanation |
| `tokens_used` | Claude token count |
| `cost` | Computed API cost |
| `created_at` | Timestamp |

### Employer Dashboard Analytics

**Charts:**

- Applicants over time
- Shortlisted rate
- Hiring success rate

**Insights:**

- Weak skill patterns across applicants
- Salary vs. talent quality analysis

### AI Monitoring

- Track daily Claude API spend
- Alert when usage exceeds threshold (email / Slack)

---

## Phase 5 — Scale & Ecosystem

### Mobile App

- React Native or Flutter
- Job alerts, one-tap apply

### Marketplace Features

- Featured jobs (₱299–₱499)
- Resume boost (₱99 / month)
- Sponsored listings

### Advanced Monetization

- Success fee per hire (₱1,000–₱5,000)
- Employer verification badges
- Partnerships (TESDA / DICT / universities)

---

## System Architecture

```
┌─────────────┐     HTTPS      ┌──────────────────┐
│  Bootstrap  │ ──────────────▶│   Laravel API    │
│  Frontend   │◀──────────────│   (Sanctum)      │
└─────────────┘     JSON       └────────┬─────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
              ┌──────────┐       ┌──────────┐       ┌──────────┐
              │  MySQL   │       │  Redis   │       │  S3/DO   │
              │          │       │  Cache + │       │  Storage │
              │          │       │  Queues  │       │  Resumes │
              └──────────┘       └────┬─────┘       └──────────┘
                                      │
                               ┌──────▼──────┐
                               │   Horizon   │
                               │   Workers   │
                               └──────┬──────┘
                                      │
                               ┌──────▼──────┐
                               │ Claude API  │
                               │  (Sonnet)   │
                               └─────────────┘
```

| Layer | Technology |
|-------|------------|
| Backend | Laravel 11 |
| Auth | Laravel Sanctum |
| Queue | Laravel Horizon + Redis |
| Cache | Redis |
| Storage | AWS S3 or DigitalOcean Spaces |
| AI | Claude API (Sonnet) |
| Resume parse | smalot/pdfparser → AWS Textract (optional) |
| Payments | PayMongo (PH) / Midtrans (ID) |

---

## Database Schema (Complete)

### Phase 1 tables

```sql
users
├── id
├── name
├── email
├── email_verified_at
├── password
├── role                  -- employer | job_seeker
└── timestamps

profiles                  -- job_seeker extended data
├── id
├── user_id               -- FK users
├── headline
├── location
├── bio
├── resume_path           -- S3 path
├── resume_text           -- parsed text
├── completeness_score    -- 0–100
└── timestamps

jobs
├── id
├── employer_id           -- FK users
├── title
├── description
├── requirements
├── salary_min
├── salary_max
├── location
├── job_type              -- remote | on_site | hybrid
├── status                -- draft | open | closed
└── timestamps

applications
├── id
├── job_id                -- FK jobs
├── user_id               -- FK users (job seeker)
├── cover_letter
├── resume_text           -- snapshot at apply time
├── resume_snapshot_path
├── status                -- pending | reviewed | shortlisted | rejected | hired
├── applied_at
└── timestamps

skills
├── id
└── name                  -- unique

user_skills
├── user_id               -- FK users
└── skill_id              -- FK skills

job_skills
├── job_id                -- FK jobs
├── skill_id              -- FK skills
└── priority              -- must_have | nice_to_have
```

### Phase 2 tables

```sql
employer_weights
├── id
├── employer_id           -- FK users
├── skills_weight         -- decimal, sum to 1.0
├── experience_weight
├── education_weight
├── location_weight
└── timestamps
```

### Phase 3 tables

```sql
search_quota
├── id
├── employer_id
├── monthly_limit
├── used_count
├── reset_date
└── timestamps

subscriptions
├── id
├── employer_id
├── plan                  -- free | starter | pro
├── status                -- active | cancelled | expired
├── renews_at
└── timestamps

invoices
├── id
├── employer_id
├── amount
├── currency
├── status                -- pending | paid | failed
├── gateway_ref
└── timestamps

payment_logs
├── id
├── invoice_id
├── gateway
├── payload_json
├── status
└── created_at
```

### Phase 4 tables

```sql
ai_analyses
├── id
├── job_id
├── candidate_id          -- FK users
├── score_json
├── reasoning
├── tokens_used
├── cost
└── created_at
```

---

## API Endpoints

### Phase 1 — Auth & Core

```
POST   /api/register
POST   /api/login
POST   /api/logout
GET    /api/user
POST   /api/email/verify
POST   /api/password/forgot
POST   /api/password/reset

GET    /api/jobs
GET    /api/jobs/{id}
POST   /api/jobs                    (employer)
PUT    /api/jobs/{id}               (employer)
DELETE /api/jobs/{id}               (employer)

GET    /api/profile
PUT    /api/profile
POST   /api/profile/resume
GET    /api/profile/completeness

POST   /api/jobs/{id}/apply
GET    /api/applications            (job seeker: my apps)
GET    /api/jobs/{id}/applications    (employer)
PATCH  /api/applications/{id}/status (employer)
```

### Phase 2 — AI

```
POST   /api/ai/analyze/{job_id}     → trigger ranking (queued)
GET    /api/ai/results/{job_id}     → ranked candidates
POST   /api/employer/weights        → save scoring preferences
GET    /api/quota/check             → AI usage limits
```

### Phase 3 — Billing

```
GET    /api/plans
POST   /api/checkout
POST   /api/webhooks/paymongo       (or /midtrans)
GET    /api/billing/invoices
GET    /api/billing/subscription
```

---

## Repo Structure

```
autojob/
├── index.html              # Landing (existing)
├── jobs.html               # Job board (existing)
├── register.html           # Auth (existing)
├── signin.html
├── account.html            # Employer account (existing)
├── train.html              # AI wizard (existing)
├── job-detail.html         # TODO Phase 1
├── apply.html              # TODO Phase 1
├── dashboard.html          # TODO Phase 1
├── profile.html            # TODO Phase 1
├── style.css
├── privacy.html
├── terms.html
├── backend/                # TODO — Laravel 11 app
│   ├── app/
│   │   ├── Http/Controllers/Api/
│   │   ├── Models/
│   │   ├── Services/
│   │   │   ├── ResumeParserService.php
│   │   │   └── AiRankingService.php
│   │   └── Jobs/
│   │       └── RankCandidatesJob.php
│   ├── database/migrations/
│   └── routes/api.php
├── docker-compose.yml      # MySQL + Redis (Dev 1)
├── js/                     # API client + mocks (Dev 2)
├── docs/
│   ├── SUMMARY.md
│   ├── DEVELOPER-1.md
│   ├── DEVELOPER-2.md
│   └── API_CONTRACT.md
├── DEVELOPMENT_BLUEPRINT.md
└── README.md
```

---

## Team Structure (2 Developers)

Task lists and conflict rules: **[docs/DEVELOPER-1.md](./docs/DEVELOPER-1.md)** · **[docs/DEVELOPER-2.md](./docs/DEVELOPER-2.md)**

| | Dev 1 — Backend + AI | Dev 2 — Frontend + UX |
|---|----------------------|------------------------|
| **Owns** | `backend/`, `docker-compose.yml` | `*.html`, `style.css`, `js/` |
| **Never edits** | Frontend files | Backend files |
| **Branch** | `dev1/*` | `dev2/*` |
| **Parallel work** | API + DB | UI with mocks until API ships |

### Dev 1 — Backend + AI

- Laravel API, migrations, Sanctum auth
- Resume parsing (smalot/pdfparser)
- AI prompt engineering + Claude integration
- Queue workers (Horizon) + Redis caching
- Payment webhooks (Phase 3)
- Publishes [docs/API_CONTRACT.md](./docs/API_CONTRACT.md)

### Dev 2 — Frontend + UX

- Wire existing Bootstrap pages to API
- Build missing pages (job detail, apply, dashboard)
- Mock-first workflow — no blocking on Dev 1
- AI results visualization (ranked list, score bars)
- Responsive polish, loading states, error handling
- Analytics charts (Phase 4)

---

## Build Order & Timeline

```mermaid
flowchart LR
    A[Phase 1a\nLaravel + Auth + DB] --> B[Phase 1b\nJobs + Applications]
    B --> C[Phase 1c\nWire HTML to API]
    C --> D[Phase 2\nAI Ranking]
    D --> E[Phase 3\nSaaS + Payments]
    E --> F[Phase 4\nAnalytics]
    F --> G[Phase 5\nMobile + Marketplace]
```

| Phase | Scope | Estimate (2 devs) |
|-------|-------|-------------------|
| 1 — MVP | Auth, jobs, apply, resume parse | 6–10 weeks |
| 2 — AI | Claude ranking, weights, cache | 3–5 weeks |
| 3 — SaaS | Plans, quota, payments | 4–6 weeks |
| 4 — Analytics | Dashboard, cost monitoring | 3–4 weeks |
| 5 — Scale | Mobile, marketplace | Post-launch |

### Phase 1 checklist

- [ ] Scaffold Laravel in `backend/`
- [ ] Run migrations (complete schema above)
- [ ] Sanctum auth + email verification
- [ ] Jobs CRUD (employer only)
- [ ] Job seeker profile + resume upload
- [ ] smalot/pdfparser integration
- [ ] Apply flow + application statuses
- [ ] Wire `jobs.html`, `register.html`, `signin.html` to API
- [ ] Create `job-detail.html`, `apply.html`, `dashboard.html`, `profile.html`

### Phase 2 checklist

- [ ] `AiRankingService` + Claude API
- [ ] `RankCandidatesJob` (queued via Horizon)
- [ ] Redis cache for results
- [ ] `employer_weights` CRUD
- [ ] Port `train.html` to persist + trigger ranking
- [ ] Ranked candidates UI on employer dashboard

---

## Summary

AUTOJOB.AI is a SaaS job marketplace combining:

- Job board with employer / job seeker workflows
- AI-powered candidate ranking (Claude)
- Subscription billing and usage quotas
- Analytics and cost monitoring
- Scalable Laravel + Redis architecture

**The blueprint is applicable.** The existing Bootstrap UI is a strong frontend foundation. The next step is scaffolding the Laravel backend and connecting Phase 1 API endpoints to the current pages.
