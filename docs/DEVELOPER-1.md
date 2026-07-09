# Developer 1 — Backend + AI Engineer

> **You own:** everything inside `backend/` + `docker-compose.yml` + `docs/API_CONTRACT.md` (updates)  
> **You never edit:** `*.html`, `style.css`, `js/` (frontend)

Full architecture reference: [DEVELOPMENT_BLUEPRINT.md](../DEVELOPMENT_BLUEPRINT.md)

---

## Your Zone (exclusive — Dev 2 does not touch)

```
backend/                  ← Laravel app (100% yours)
docker-compose.yml        ← MySQL + Redis
backend/.env.example      ← env template
docs/API_CONTRACT.md      ← you publish, Dev 2 consumes
```

---

## How to Work Without Conflicting Dev 2

| Rule | Detail |
|------|--------|
| **Branch prefix** | Always `dev1/...` (e.g. `dev1/phase-1-auth`) |
| **Merge target** | `develop` branch — never push directly to `main` |
| **API first** | Ship endpoint + update `API_CONTRACT.md` **before** telling Dev 2 to wire UI |
| **Notify Dev 2** | Post in chat: *"D1-P1-A done — auth endpoints live on develop"* |
| **Breaking changes** | 24h notice + update contract; never change response shape mid-sprint |
| **Shared files** | Only edit `docs/API_CONTRACT.md` and `README.md` (backend section) |

### Dependency codes

Each task has an ID. Dev 2 tasks reference these (`waits: D1-P1-A`).

---

## Phase 1 — MVP (6–10 weeks)

### D1-P1-A · Foundation `Week 1–2` — Dev 2 can start D2-P1-A in parallel

- [ ] `composer create-project laravel/laravel backend`
- [ ] `docker-compose.yml` — MySQL 8, Redis
- [ ] CORS — allow frontend origin (`http://localhost:5500` or your static server)
- [ ] Migrations:
  - `users` (id, name, email, email_verified_at, password, role)
  - `profiles`, `jobs`, `applications`, `skills`, `user_skills`, `job_skills`
- [ ] Publish **stub responses** in `API_CONTRACT.md` for all Phase 1 routes

**Done signal:** Dev 2 can run `docker compose up` and hit `GET /api/health`

---

### D1-P1-B · Auth `Week 2–3` — blocks D2-P1-B

- [ ] Laravel Sanctum install + config
- [ ] `POST /api/register` — role: `employer` | `job_seeker`
- [ ] `POST /api/login` → `{ token, user }`
- [ ] `POST /api/logout`
- [ ] `GET /api/user`
- [ ] Email verification middleware — block apply/post if unverified
- [ ] `POST /api/password/forgot` / `POST /api/password/reset`
- [ ] Seed: test employer + test seeker accounts
- [ ] Update `API_CONTRACT.md` — auth section

**Done signal:** Dev 2 can register/login with real tokens

---

### D1-P1-C · Jobs `Week 3–5` — blocks D2-P1-C, D2-P1-D

- [ ] `GET /api/jobs` — filters: `search`, `location`, `job_type`
- [ ] `GET /api/jobs/{id}`
- [ ] `POST /api/jobs` (employer, verified)
- [ ] `PUT /api/jobs/{id}` (owner)
- [ ] `DELETE /api/jobs/{id}` (owner)
- [ ] PATCH close job (`status: closed`)
- [ ] `job_skills` attach with `must_have` | `nice_to_have`
- [ ] Seed: 10 sample jobs
- [ ] Update `API_CONTRACT.md` — jobs section

**Done signal:** Dev 2 can list and show job detail pages

---

### D1-P1-D · Profile & Resume `Week 5–7` — blocks D2-P1-E

- [ ] `GET /api/profile` / `PUT /api/profile`
- [ ] `POST /api/profile/resume` — PDF/DOCX upload → storage
- [ ] `ResumeParserService` — smalot/pdfparser → `resume_text`
- [ ] Skills sync on profile
- [ ] `GET /api/profile/completeness` — rule-based 0–100 score
- [ ] Update `API_CONTRACT.md` — profile section

**Done signal:** Dev 2 can build profile page with upload

---

### D1-P1-E · Applications `Week 7–8` — blocks D2-P1-F

- [ ] `POST /api/jobs/{id}/apply` — cover letter + resume snapshot
- [ ] Unique constraint: one apply per user per job
- [ ] `GET /api/applications` (seeker)
- [ ] `GET /api/jobs/{id}/applications` (employer owner)
- [ ] `PATCH /api/applications/{id}/status`
- [ ] Update `API_CONTRACT.md` — applications section

**Done signal:** Full apply flow testable end-to-end

---

## Phase 2 — AI Ranking (3–5 weeks)

### D1-P2-A · Queue setup `Week 1` — Dev 2 continues UI polish in parallel

- [ ] Laravel Horizon + Redis queue
- [ ] Migrations: `employer_weights`, `ai_analyses`
- [ ] `CLAUDE_API_KEY` in `.env.example`

---

### D1-P2-B · AI service `Week 1–3` — blocks D2-P2-B

- [ ] `AiRankingService.php` — prompt build, Claude call, JSON parse
- [ ] `POST /api/employer/weights` — sum to 1.0 validation
- [ ] `GET /api/employer/weights`
- [ ] `RankCandidatesJob` — async processing
- [ ] `POST /api/ai/analyze/{job_id}` → `{ status: "processing" }`
- [ ] `GET /api/ai/results/{job_id}` — sorted by final_score
- [ ] Weighted score calculation
- [ ] Redis cache: `{job_id}:{applicants_hash}:{weights_hash}`, TTL 24h
- [ ] `GET /api/quota/check` — stub `{ limit: 999, used: 0 }`
- [ ] Update `API_CONTRACT.md` — AI section

**Done signal:** Dev 2 can wire `train.html` and see ranked results

---

## Phase 3 — SaaS (4–6 weeks)

### D1-P3-A · Quota `Week 1–2` — blocks D2-P3-B

- [ ] Migrations: `search_quota`, `subscriptions`, `invoices`, `payment_logs`
- [ ] Free plan on register (3 searches/month)
- [ ] Decrement on analyze; block at 0 → HTTP 402
- [ ] Monthly reset scheduler
- [ ] Real `GET /api/quota/check`

---

### D1-P3-B · Payments `Week 2–5` — blocks D2-P3-C

- [ ] PayMongo or Midtrans integration
- [ ] `GET /api/plans`
- [ ] `POST /api/checkout`
- [ ] `POST /api/webhooks/paymongo` — idempotent
- [ ] `GET /api/billing/subscription`
- [ ] `GET /api/billing/invoices`
- [ ] Starter plan: limit results to top 10
- [ ] Update `API_CONTRACT.md` — billing section

---

## Phase 4 — Analytics (3–4 weeks)

### D1-P4-A · Analytics API `Week 1–3` — blocks D2-P4-A

- [ ] `GET /api/analytics/overview`
- [ ] `GET /api/analytics/applicants-over-time`
- [ ] `GET /api/analytics/ai-usage`
- [ ] `GET /api/analytics/skill-gaps`
- [ ] `GET /api/analytics/salary-quality` (Pro gate)
- [ ] `GET /api/admin/ai-costs` (admin role)
- [ ] Daily cost alert job
- [ ] Update `API_CONTRACT.md` — analytics section

---

## Phase 5 — Scale (post-launch)

### D1-P5-A · Mobile & marketplace API

- [ ] API versioning `/api/v1/`
- [ ] Push tokens, job alerts, one-tap apply
- [ ] `featured_jobs`, `resume_boosts` tables + checkout reuse
- [ ] Success fee on `hired` status
- [ ] Rate limiting, read replicas as needed

---

## Weekly Sync Checklist (you lead backend demo)

| Day | Action |
|-----|--------|
| **Monday** | Share which D1-Px-X tasks ship this week |
| **Wednesday** | Confirm no breaking API changes mid-week |
| **Friday** | Demo endpoints on `develop`; mark contract sections ✅ |

---

## Git Commands (your workflow)

```bash
git checkout develop
git pull
git checkout -b dev1/phase-1-auth
# ... work in backend/ only ...
git add backend/ docs/API_CONTRACT.md
git commit -m "feat(api): add Sanctum auth endpoints"
git push -u origin dev1/phase-1-auth
# Open PR → develop → notify Dev 2
```

---

## Phase 1 Exit (your responsibility)

- [ ] All Phase 1 endpoints pass Postman collection
- [ ] `API_CONTRACT.md` matches live responses
- [ ] Seed data loaded
- [ ] `.env.example` documented
- [ ] Dev 2 confirms UI works on `develop`
