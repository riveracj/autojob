# API Contract (Shared — Do Not Break Mid-Sprint)

> **Owner:** Developer 1 updates this file.  
> **Consumer:** Developer 2 builds UI against this spec.  
> **Rule:** Response shapes are frozen for the current sprint. Changes require both devs' OK.

**Base URL:** `http://localhost:8000/api`  
**Auth header:** `Authorization: Bearer {token}`

Status: 🟡 Stubs — Dev 1 fills in as endpoints ship.

---

## Health

```
GET /health
→ { "status": "ok" }
```

---

## Auth — Phase 1 (D1-P1-B)

### POST /register

```json
// Request
{ "name": "John", "email": "j@co.com", "password": "secret123", "role": "employer" }

// Response 201
{ "user": { "id": 1, "name": "John", "email": "j@co.com", "role": "employer" }, "token": "1|abc..sdsds." }
```

### POST /login

```json
// Request
{ "email": "j@co.com", "password": "secret123" }

// Response 200
{ "user": { "id": 1, "name": "John", "email": "j@co.com", "role": "employer" }, "token": "1|abc..." }
```

### GET /user

```json
// Response 200
{
  "id": 1,
  "name": "John",
  "email": "j@co.com",
  "role": "employer",
  "email_verified_at": "2026-06-01T00:00:00Z"
}
```

---

## Jobs — Phase 1 (D1-P1-C)

### GET /jobs

Query: `?search=&location=&job_type=remote|on_site|hybrid`

```json
// Response 200
{
  "data": [
    {
      "id": 1,
      "title": "Community Health Coordinator",
      "location": "Jakarta",
      "job_type": "hybrid",
      "salary_min": 8000000,
      "salary_max": 12000000,
      "status": "open",
      "employer": { "name": "HealthBridge" },
      "skills": [{ "name": "Public health", "priority": "must_have" }],
      "created_at": "2026-06-02T00:00:00Z"
    }
  ],
  "meta": { "current_page": 1, "last_page": 1, "total": 1 }
}
```

### GET /jobs/{id}

```json
// Response 200 — full job object + description, requirements, skills
```

### POST /jobs (employer)

```json
// Request
{
  "title": "...",
  "description": "...",
  "requirements": "...",
  "salary_min": 8000000,
  "salary_max": 12000000,
  "location": "Jakarta",
  "job_type": "hybrid",
  "status": "open",
  "skills": [{ "name": "Laravel", "priority": "must_have" }]
}
```

---

## Profile — Phase 1 (D1-P1-D)

### GET /profile

```json
{
  "headline": "Backend Developer",
  "location": "Jakarta",
  "bio": "...",
  "resume_url": "/storage/resumes/1.pdf",
  "skills": [{ "id": 1, "name": "Laravel" }],
  "completeness_score": 70
}
```

### POST /profile/resume

`multipart/form-data` — field: `resume` (PDF/DOCX)

```json
// Response 200
{ "resume_url": "...", "resume_text": "parsed plain text...", "completeness_score": 85 }
```

---

## Applications — Phase 1 (D1-P1-E)

### POST /jobs/{id}/apply

```json
// Request
{ "cover_letter": "I am interested because..." }

// Response 201
{ "id": 1, "status": "pending", "applied_at": "2026-06-16T10:00:00Z" }
```

### GET /jobs/{id}/applications (employer)

```json
{
  "data": [
    {
      "id": 1,
      "user": { "id": 2, "name": "Jane Seeker" },
      "cover_letter": "...",
      "status": "pending",
      "applied_at": "2026-06-16T10:00:00Z"
    }
  ]
}
```

### PATCH /applications/{id}/status

```json
// Request
{ "status": "shortlisted" }
```

---

## AI — Phase 2 (D1-P2-B)

### POST /ai/analyze/{job_id}

```json
// Response 202
{ "status": "processing", "job_id": 1 }
```

### GET /ai/results/{job_id}

```json
{
  "status": "complete",
  "data": [
    {
      "candidate_id": 2,
      "name": "Jane Seeker",
      "final_score": 87,
      "skills_score": 90,
      "experience_score": 80,
      "education_score": 85,
      "location_score": 95,
      "reasoning": "Strong match in..."
    }
  ]
}
```

### POST /employer/weights

```json
// Request — must sum to 1.0
{
  "skills_weight": 0.4,
  "experience_weight": 0.3,
  "education_weight": 0.2,
  "location_weight": 0.1
}
```

---

## Billing — Phase 3 (D1-P3-B)

### GET /quota/check

```json
{ "limit": 3, "used": 1, "remaining": 2, "reset_date": "2026-07-01" }
```

### GET /plans

```json
{
  "data": [
    { "slug": "free", "name": "Free", "price": 0, "searches": 3 },
    { "slug": "starter", "name": "Starter", "price": 499, "searches": 20 }
  ]
}
```

---

## Analytics — Phase 4 (D1-P4-A)

### GET /analytics/overview

```json
{
  "applicants_30d": 42,
  "shortlisted_rate": 0.18,
  "hires": 3,
  "ai_searches_used": 5,
  "ai_searches_limit": 20
}
```

---

## Error Format (all endpoints)

```json
{
  "message": "Validation failed.",
  "errors": {
    "email": ["The email has already been taken."]
  }
}
```

| Code | Meaning                  |
| ---- | ------------------------ |
| 401  | Not authenticated        |
| 403  | Wrong role or not owner  |
| 402  | Quota exceeded (Phase 3) |
| 422  | Validation error         |
| 404  | Not found                |
