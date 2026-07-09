# AUTOJOB.AI — Project Summary

> 2 developers, zero file conflicts. Read your own doc only.

---

## Developer Docs

| Developer | Role | Your doc |
|-----------|------|----------|
| **Dev 1** | Backend + AI | [DEVELOPER-1.md](./DEVELOPER-1.md) |
| **Dev 2** | Frontend + UX | [DEVELOPER-2.md](./DEVELOPER-2.md) |

**Shared (read-only for Dev 2):** [API_CONTRACT.md](./API_CONTRACT.md)  
**Full reference:** [DEVELOPMENT_BLUEPRINT.md](../DEVELOPMENT_BLUEPRINT.md)

---

## Conflict-Free Rules

```
┌─────────────────────────────────────────────────────────┐
│  Dev 1 ONLY          │  Dev 2 ONLY                      │
│  backend/            │  *.html, style.css, js/           │
│  docker-compose.yml  │                                  │
│  API_CONTRACT.md     │  (reads contract, never edits)   │
└─────────────────────────────────────────────────────────┘
```

| Rule | Why |
|------|-----|
| Separate folders | Never edit the same files |
| Branch prefixes `dev1/` and `dev2/` | Clear PR ownership |
| Merge to `develop` only | Stable integration branch |
| API contract frozen per sprint | Dev 2 doesn't rebuild when API shifts |
| Dev 2 uses mocks until Dev 1 signals ✅ | Parallel work from day 1 |
| Task IDs (`D1-P1-A`, `D2-P1-B`) | Clear dependencies, no guesswork |

---

## Parallel Work Timeline

Both devs work **at the same time** without stepping on each other:

| Week | Dev 1 (backend/) | Dev 2 (frontend/) | Conflict? |
|------|------------------|-------------------|-----------|
| 1–2 | D1-P1-A scaffold + DB | D2-P1-A mocks + static pages | **No** — different folders |
| 2–3 | D1-P1-B auth API | D2-P1-B auth UI (after B done) | **No** — sequential handoff via contract |
| 3–5 | D1-P1-C jobs API | D2-P1-C/D job board + detail | **No** |
| 5–7 | D1-P1-D profile API | D2-P1-E profile UI | **No** |
| 7–8 | D1-P1-E applications | D2-P1-F dashboard + apply | **No** |

**Key:** Dev 2 never waits idle — builds with mocks while Dev 1 codes API.

---

## Phase Overview

| Phase | Goal | Weeks | Launch? |
|-------|------|-------|---------|
| **1** | MVP — auth, jobs, apply | 6–10 | Internal beta |
| **2** | AI candidate ranking | 3–5 | **Public launch** |
| **3** | Subscriptions & payments | 4–6 | Monetize |
| **4** | Analytics dashboard | 3–4 | Pro feature |
| **5** | Mobile + marketplace | Ongoing | Scale |

---

## What We're Building

SaaS job marketplace: employers post jobs → seekers apply → AI ranks candidates → subscription billing.

| Layer | Tech |
|-------|------|
| Frontend | Bootstrap 5 |
| Backend | Laravel 11 + Sanctum |
| Queue / Cache | Redis + Horizon |
| AI | Claude API |
| Payments | PayMongo (PH) / Midtrans (ID) |

---

## Current Status

**~15% done** — static UI prototype exists. No backend yet.

| Exists | Missing |
|--------|---------|
| Landing, jobs, auth UI | Laravel API |
| `train.html` AI wizard | Database |
| `account.html` | Real auth, payments |

---

## Repo Layout

```
autojob/
├── docs/
│   ├── SUMMARY.md           ← overview (this file)
│   ├── DEVELOPER-1.md       ← Dev 1 tasks only
│   ├── DEVELOPER-2.md       ← Dev 2 tasks only
│   └── API_CONTRACT.md      ← shared API spec
├── backend/                 ← Dev 1 only
├── js/                      ← Dev 2 only (create in Phase 1)
├── *.html, style.css        ← Dev 2 only
└── DEVELOPMENT_BLUEPRINT.md ← full architecture
```

---

## Start Here

1. **Both** → read this summary + your developer doc  
2. **Both** → `git checkout -b develop` (create if missing)  
3. **Dev 1** → start D1-P1-A (Laravel scaffold)  
4. **Dev 2** → start D2-P1-A (mocks + static pages) — same day, no waiting  
5. **Friday** → merge both PRs to `develop`, demo together
