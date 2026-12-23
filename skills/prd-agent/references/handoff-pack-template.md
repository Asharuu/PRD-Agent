# Agent Handoff Pack Templates (`ROADMAP_TASKS.md` & `CONTRACTS.md`)

> On-demand reference for `prd-agent`. Use these templates alongside `prd-template.md` so the main coding agent receives vertical-slice execution tasks, concrete API/data contracts, and a copy-pasteable kickoff prompt with zero guesswork.

---

## File 1: `docs/prd/ROADMAP_TASKS.md`

> **Vertical-Slice Rule:** Never dump 50 isolated mock-frontend tasks followed by 50 backend tasks. Organize work into runnable, testable **vertical slices** (`Phase 1` = First-Win end-to-end slice, `Phase 2..N` = incremental slices), with explicit `blockedBy` dependencies and verification tasks at the end of every phase.

```markdown
# Roadmap & Execution Tasks — <Project Name>

> Companion to [PRD.md](./PRD.md) and [CONTRACTS.md](./CONTRACTS.md).
> **Execution Rule:** Build strictly one phase at a time in vertical slices. Do not start Phase `N+1` until Phase `N`'s Verification Gate passes.

---

## Phase Overview

| Phase | Vertical Slice Goal | Mapped Features | Exit Criteria (Runnable Milestone) |
| :--- | :--- | :--- | :--- |
| **Phase 0** | Foundation, Schema, Seed & Auth | `F-01` | App boots cleanly, DB migrated + seeded, login & role guard verified. |
| **Phase 1** | First-Win End-to-End Slice | `F-02, F-03` | Core First-Win user journey works end-to-end with real persistence. |
| **Phase 2** | Core Operations & Management | `F-04, F-05` | Secondary CRUD, filtering, state transitions, and edge-case guards verified. |
| **Phase 3** | Polish, Hardening & Operational Readiness | `All` | Responsive checks, empty/error states, AuthZ tests, build/lint clean. |

---

## Detailed Task DAG

### Phase 0 — Foundation, Schema & Auth
| Task ID | Title | Layer | Feature | Blocked By | Concrete Deliverable | Verification Step |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `T-001` | Project setup & env validation | `Infra` | `Core` | `None` | Project scaffold (or brownfield check), `.env.example`, startup env schema check | App boots cleanly with valid env; fails fast with clear message if required key missing |
| `T-002` | Database schema, constraints & seed | `DB` | `Core` | `T-001` | Initial migration matching `CONTRACTS.md` + idempotent `seed` script | Migration runs cleanly from scratch; seed creates default admin/master data |
| `T-003` | Authentication & role guard middleware | `Fullstack` | `F-01` | `T-002` | Login/logout flow, session handling, server-side role/tenant guard | Valid user logs in; unauthorized role receives `403`; unauth receives `401`/redirect |

**Phase 0 Verification Gate:**
- [ ] Clean build / typecheck passes.
- [ ] Seeded credentials log in and protected routes reject unauthorized access.

---

### Phase 1 — First-Win End-to-End Slice
| Task ID | Title | Layer | Feature | Blocked By | Concrete Deliverable | Verification Step |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `T-101` | <Core API/Action + Validation> | `Backend` | `F-02` | `T-003` | Endpoint/action per `CONTRACTS.md` with AuthZ & invariant checks | Valid payload persists; invalid/unauth returns documented error code |
| `T-102` | <Primary Screen + States> | `Frontend` | `F-02` | `T-101` | UI wired to real API with loading, empty, error, and inline validation states | Full First-Win journey works on desktop & mobile (`360px+`) |
| `T-103` | <Edge-case & State Transition Guard> | `Fullstack` | `F-03` | `T-101` | Atomic transaction / idempotency / snapshot enforcement | Double-submit and invalid state transition are safely rejected |

**Phase 1 Verification Gate:**
- [ ] Every acceptance criterion in `F-02` and `F-03` passes end-to-end against real DB.
- [ ] Zero console/server errors; build & lint pass.

---

### Phase 2..N — <Repeat Pattern per Remaining Phase>
...

---

## Main Coding Agent Kickoff Prompt (Copy-Paste Ready)

> Hand this prompt directly to your main coding agent to start building with zero ambiguity:

```text
Read the approved specification pack before writing any code:
1. docs/prd/PRD.md
2. docs/prd/CONTRACTS.md
3. docs/prd/ROADMAP_TASKS.md

Execution Rules:
- Follow the tech stack, AuthZ matrix, state machine rules, data invariants, and Out-of-Scope boundaries strictly—do not invent unrequested features or bypass server-side authorization.
- Implement strictly phase-by-phase following the Task DAG in ROADMAP_TASKS.md, starting with Phase 0 and Phase 1.
- After completing each phase, run its Verification Gate (typecheck/build, migrations/seed, and functional verification of acceptance criteria) and report results before proceeding to the next phase.
- If any requirement conflicts with the codebase or an assumption in Section 11 needs clarification, stop and ask before guessing.
```
```

---

## File 2: `docs/prd/CONTRACTS.md`

> Generate whenever the application includes backend APIs, Server Actions, webhooks, background jobs, or a database. Omit ONLY for pure static/client-only tools with no persistence or API layer.

```markdown
# Technical Contracts — <Project Name>

> Concrete API/Action, Database, and Environment contracts derived from [PRD.md](./PRD.md). Coding agents must implement these exact contracts (or update this document first if a change is approved).

---

## 1. API / Server Action Contracts

| ID | Method & Route / Action Name | Auth & Allowed Roles | Purpose | Idempotency / Rate Limit |
| :--- | :--- | :--- | :--- | :--- |
| `API-01` | `POST /api/<resource>` | `Auth: Admin, Staff` | Create `<resource>` | `<Idempotency-Key or unique constraint>` |
| `API-02` | `GET /api/<resource>` | `Auth: All (scoped)` | Paginated list with filters | `Standard` |
| `API-03` | `PATCH /api/<resource>/:id/status` | `Auth: Admin` | Execute state transition | `<Optimistic lock / state guard>` |

### Contract Details

#### `API-01`: `POST /api/<resource>`
- **Guard:** Require authenticated session + `role in ['admin', 'staff']` + scope check (`tenant_id`).
- **Request Body:**
```json
{
  "field_a": "string (required, 1..120 chars)",
  "amount_minor": 150000
}
```
- **Success Response (`201 Created`):**
```json
{
  "id": "uuid",
  "status": "pending",
  "created_at": "2026-01-01T00:00:00Z"
}
```
- **Error Responses:**
  - `400 VALIDATION_ERROR` — field-level details map `{ field: message }`
  - `401 UNAUTHORIZED` / `403 FORBIDDEN`
  - `409 CONFLICT` — duplicate unique key or insufficient stock/invalid state

*(Repeat concise contract blocks for all critical write/query endpoints or Server Actions.)*

---

## 2. Database Schema & Constraints Spec

### Table: `<table_name>`
| Column | Type | Constraints | Purpose / Invariant |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | Primary identifier |
| `tenant_id` | `UUID` | `FK -> tenants.id, NOT NULL, INDEX` | Multi-tenant isolation key |
| `status` | `TEXT / ENUM` | `NOT NULL, CHECK (...)` | Controlled by Section 5.2 state machine |
| `amount_minor` | `BIGINT` | `NOT NULL, CHECK (amount_minor >= 0)` | Integer smallest currency unit |
| `deleted_at` | `TIMESTAMPTZ` | `NULL` | Soft-delete marker |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | UTC creation timestamp |

- **Composite Indexes & Uniqueness:** `<e.g., UNIQUE (tenant_id, lower(sku)) WHERE deleted_at IS NULL>`
- **Seed Data Requirements:** `<Exact records created by seed script: admin account, default statuses/categories, optional demo rows.>`

---

## 3. Environment Variable Contract (`.env.example`)

| Variable | Required | Scope (`Server` / `Public`) | Purpose | Dev Default / How to Obtain |
| :--- | :--- | :--- | :--- | :--- |
| `DATABASE_URL` | `Yes` | `Server` | Primary database connection string | Local Docker Postgres / Supabase pooler |
| `AUTH_SECRET` | `Yes` | `Server` | Session signing secret (min 32 chars) | `openssl rand -base64 32` |
| `<EXTERNAL_API_KEY>` | `<Yes / Optional>` | `Server` | `<Integration purpose>` | `<Provider dashboard; fallback if omitted in dev>` |
```
