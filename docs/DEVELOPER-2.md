# Developer 2 — Frontend + UX Engineer

> **You own:** all HTML pages, `style.css`, and everything in `js/`  
> **You never edit:** `backend/`, `docker-compose.yml`, `.env`

Full architecture reference: [DEVELOPMENT_BLUEPRINT.md](../DEVELOPMENT_BLUEPRINT.md)

---

## Your Zone (exclusive — Dev 1 does not touch)

```
index.html, jobs.html, register.html, signin.html
account.html, train.html, privacy.html, terms.html
job-detail.html, apply.html, dashboard.html, profile.html  ← you create
style.css
js/
├── api.js          ← API client (you create)
├── auth.js         ← token helpers (you create)
└── mocks/          ← mock JSON until API ready (you create)
```

---

## How to Work Without Conflicting Dev 1

| Rule | Detail |
|------|--------|
| **Branch prefix** | Always `dev2/...` (e.g. `dev2/phase-1-auth-ui`) |
| **Merge target** | `develop` branch — never push directly to `main` |
| **Use mocks first** | Build UI against `js/mocks/*.json` until Dev 1 marks task ✅ |
| **Switch to live API** | Only after Dev 1 posts: *"D1-P1-X done"* + contract updated |
| **Never guess API shape** | Read [API_CONTRACT.md](./API_CONTRACT.md) — if missing, ask Dev 1 |
| **Shared files** | Only edit `docs/` if fixing typos; do not change `API_CONTRACT.md` |

### Dependency codes

Your tasks list `waits: D1-P1-X`. Do **not** wire live API until that backend task is merged.

---

## Phase 1 — MVP (6–10 weeks)

### D2-P1-A · Setup `Week 1–2` — parallel with D1-P1-A ✅ no conflict

**Works with mocks while Dev 1 scaffolds Laravel.**

- [ ] Create `js/api.js` — base URL config, fetch wrapper, auth header
- [ ] Create `js/auth.js` — save/load token in `localStorage`
- [ ] Create `js/mocks/` — sample JSON matching `API_CONTRACT.md`
- [ ] Add `<script src="js/api.js">` pattern to all pages
- [ ] Build static **`job-detail.html`** layout (hardcoded mock job)
- [ ] Build static **`apply.html`** layout
- [ ] Build static **`dashboard.html`** layout (employer)
- [ ] Build static **`profile.html`** layout (seeker)

**No backend needed.** Dev 1 is in `backend/` — you are in HTML/JS.

---

### D2-P1-B · Auth UI `Week 2–3` — waits: **D1-P1-B**

- [ ] Wire `register.html` → `POST /api/register`
- [ ] Wire `signin.html` → `POST /api/login`, store token
- [ ] Logout clears token, redirect to `index.html`
- [ ] Nav component: logged-in vs guest state (all pages)
- [ ] Role redirect: employer → `dashboard.html`, seeker → `profile.html`
- [ ] Email verification notice banner
- [ ] Remove mock auth from `js/mocks/` once live

---

### D2-P1-C · Job board `Week 3–4` — waits: **D1-P1-C**

- [ ] Wire `jobs.html` → `GET /api/jobs`
- [ ] Filters → query params (`?location=Jakarta&search=...`)
- [ ] Loading skeleton + empty state
- [ ] Job cards link to `job-detail.html?id={id}`

---

### D2-P1-D · Job detail `Week 4–5` — waits: **D1-P1-C**

- [ ] Wire `job-detail.html` → `GET /api/jobs/{id}`
- [ ] Show skills, salary, job_type, apply button
- [ ] Apply button → `apply.html?id={id}` (seeker only)

---

### D2-P1-E · Profile `Week 5–7` — waits: **D1-P1-D**

- [ ] Wire `profile.html` → `GET/PUT /api/profile`
- [ ] Resume upload → `POST /api/profile/resume`
- [ ] Skills chip UI → sync on save
- [ ] Completeness progress bar → `GET /api/profile/completeness`

---

### D2-P1-F · Apply + Dashboard `Week 7–8` — waits: **D1-P1-E**

- [ ] Wire `apply.html` → `POST /api/jobs/{id}/apply`
- [ ] `dashboard.html` — employer job list (create/edit/close)
- [ ] Applicant table per job → `GET /api/jobs/{id}/applications`
- [ ] Status dropdown → `PATCH /api/applications/{id}/status`
- [ ] Wire `account.html` — employer company profile
- [ ] Wire `index.html` search → `jobs.html?search=...`

---

## Phase 2 — AI Ranking (3–5 weeks)

### D2-P2-A · Train wizard polish `Week 1` — parallel with D1-P2-A ✅

- [ ] Refine `train.html` UX (validation, mobile steps)
- [ ] Use `js/mocks/ai-results.json` for fake ranked list on dashboard
- [ ] Score bar components (reuse from train.html styles)

**No backend needed yet.**

---

### D2-P2-B · AI UI live `Week 2–4` — waits: **D1-P2-B**

- [ ] Wire `train.html` steps → create job + save weights + trigger analyze
- [ ] Dashboard: ranked applicants section
- [ ] Poll `GET /api/ai/results/{job_id}` while processing
- [ ] Candidate cards: score, breakdown bars, reasoning expand
- [ ] Weight sliders (sum = 100%) → `POST /api/employer/weights`
- [ ] Re-run ranking button

---

## Phase 3 — SaaS (4–6 weeks)

### D2-P3-A · Billing UI shell `Week 1` — parallel with D1-P3-A ✅

- [ ] Billing tab in `account.html` (static pricing table)
- [ ] Usage bar component (mock data)
- [ ] Upgrade modal design

---

### D2-P3-B · Quota UX `Week 2–3` — waits: **D1-P3-A**

- [ ] Live quota display on dashboard + train wizard
- [ ] Quota exceeded modal → billing tab
- [ ] Show remaining searches from `GET /api/quota/check`

---

### D2-P3-C · Checkout live `Week 3–5` — waits: **D1-P3-B**

- [ ] Plan cards → `POST /api/checkout` → redirect
- [ ] Success / failure return pages
- [ ] Invoice list → `GET /api/billing/invoices`
- [ ] Starter: lock ranks 11+ with upgrade CTA

---

## Phase 4 — Analytics (3–4 weeks)

### D2-P4-A · Charts `Week 1–4` — waits: **D1-P4-A**

- [ ] Analytics tab on `dashboard.html` (Chart.js)
- [ ] Applicants over time, shortlisted rate, hire rate
- [ ] Skill gaps bar chart, salary vs quality
- [ ] Pro-only gate + locked state for Free/Starter
- [ ] CSV export button

---

## Phase 5 — Scale (post-launch)

### D2-P5-A · Mobile + marketplace UI

- [ ] React Native or Flutter app
- [ ] Featured job badge on `jobs.html`
- [ ] Resume boost page for seekers
- [ ] "Feature this job" on dashboard

---

## Mock-First Workflow (avoid blocking Dev 1)

```
1. Read API_CONTRACT.md for expected JSON shape
2. Create js/mocks/{endpoint}.json
3. In api.js: if (USE_MOCKS) return mockData
4. Build full UI with mocks
5. When Dev 1 signals done → set USE_MOCKS = false for that endpoint
6. Test against develop branch API
```

Example `js/api.js` flag:

```javascript
const API_BASE = 'http://localhost:8000/api';
const MOCKS = {
  '/jobs': true,      // flip to false when D1-P1-C done
  '/login': true,     // flip to false when D1-P1-B done
};
```

---

## Weekly Sync Checklist (you lead UI demo)

| Day | Action |
|-----|--------|
| **Monday** | List which D2-Px-X tasks you'll ship; note which D1 tasks you need |
| **Wednesday** | Confirm mock → live flips planned for Friday |
| **Friday** | Demo UI on `develop`; report any contract mismatches to Dev 1 |

---

## Git Commands (your workflow)

```bash
git checkout develop
git pull
git checkout -b dev2/phase-1-auth-ui
# ... work in *.html, style.css, js/ only ...
git add index.html register.html js/
git commit -m "feat(ui): wire register page to auth API"
git push -u origin dev2/phase-1-auth-ui
# Open PR → develop
```

---

## Phase 1 Exit (your responsibility)

- [ ] All pages work against live API on `develop`
- [ ] No hardcoded mock data left in production paths
- [ ] Mobile responsive on all new pages
- [ ] Error toasts match backend validation messages
- [ ] Dev 1 confirms API contract matched your integration
