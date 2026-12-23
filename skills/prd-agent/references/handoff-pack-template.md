# Agent Handoff Pack Templates (`ROADMAP_TASKS.md` & `CONTRACTS.md`) — v1.1

> On-demand reference for `prd-agent`. These companion files carry the strict engineering execution plan and API/DB/Env contracts so `PRD.md` stays crisp and easy for non-technical readers while the main coding agent still gets zero-ambiguity specs.

---

## File 1: `docs/prd/ROADMAP_TASKS.md`

> **Vertical-Slice Rule:** Never dump 50 isolated mock-frontend tasks followed by 50 backend tasks. Combine a human-readable **Milestone & Cut Plan** with runnable, testable **vertical slices** (`Phase 0` = Foundation/Auth, `Phase 1` = First-Win end-to-end slice, `Phase 2..N` = incremental slices), explicit `blockedBy` dependencies, and verification gates.

```markdown
# Roadmap & Execution Tasks — <Project Name>

> Companion to [PRD.md](./PRD.md) and [CONTRACTS.md](./CONTRACTS.md).
> **Execution Rule:** Build strictly one phase at a time in vertical slices. Do not start Phase `N+1` until Phase `N`'s Verification Gate passes.

---

## 1. Milestone Schedule & Cut Plan *(Aligned with Team Size & Timeline)*

| Window | Focus | Shippable Outcome | Non-Code Parallel Work (If Any) |
| :--- | :--- | :--- | :--- |
| **Week 1 / Phase 0–1** | Foundation, Auth, Core Creation & Detail | First-Win record can be created & viewed end-to-end | `<e.g., Setup external account; interview 5–10 users>` |
| **Week 2 / Phase 2** | Discovery, Search/Filter & Core Interaction | End-to-end core loop works for both sides | `<e.g., Draft rules/ToS/privacy copy>` |
| **Week 3 / Phase 3** | Admin Review, Moderation & Special Flows | Moderation & review queues work end-to-end | `<e.g., Recruit backup moderator>` |
| **Week 4 / Phase 4** | Secondary P0, Beta Test (10–15 users), Seed & Launch | All `P0` verified, backup restore tested, cold-start seeded | `<e.g., Populate 30 initial real entries>` |

- **Schedule Cut / Fallback Rule:** <Explicitly state what may move to +1 week if behind schedule vs what MUST NOT be cut (e.g., AuthZ & Moderation).>
- **Post-MVP Graduation Gates:**
  - **Phase 2 (`P1`):** Start when MVP is stable in production.
  - **Phase 3 (`P2`):** Start when `<measurable adoption trigger from PRD Section 12>` is met.

---

## 2. Detailed Vertical-Slice Task DAG

### Phase 0 — Foundation, Schema, Seed & Auth
| Task ID | Title | Layer | Req IDs | Blocked By | Concrete Deliverable | Verification Step |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `T-001` | Project setup & env validation | `Infra` | `Core` | `None` | Scaffold (or brownfield check), `.env.example`, startup env validator | App boots cleanly with valid env; fails fast with clear error if required key missing |
| `T-002` | Database schema, constraints & seed | `DB` | `Core` | `T-001` | Initial migration matching `CONTRACTS.md` + idempotent `seed` script | Migration runs cleanly from scratch; seed creates default admin/config/categories |
| `T-003` | Authentication & server-side AuthZ guard | `Fullstack` | `AK-1..2` | `T-002` | Login/logout, session handling, server-side role/owner/domain guard | Valid login works; spoofed domain rejected; unauthorized request gets `401`/`403` |

**Phase 0 Verification Gate:**
- [ ] Clean build & typecheck pass.
- [ ] Seeded admin & normal user log in; server rejects unauthorized mutations and admin routes.

---

### Phase 1 — First-Win End-to-End Slice
| Task ID | Title | Layer | Req IDs | Blocked By | Concrete Deliverable | Verification Step |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `T-101` | <Core API/Action + Validation + Permanent ID> | `Backend` | `CR-1` | `T-003` | Endpoint/action per `CONTRACTS.md` with AuthZ, upload safety & invariants | Valid payload persists; invalid/unauth returns documented error code |
| `T-102` | <Primary Screen (Mobile 360px+) + All States> | `Frontend` | `CR-1` | `T-101` | UI wired to real API with loading, empty, error, and inline validation states | First-Win flow completes cleanly on `360px` mobile & desktop |
| `T-103` | <State Transition & Edge-Case Guards> | `Fullstack` | `CR-2` | `T-101` | Atomic transaction / idempotency / snapshot / re-review guards | Double-submit and invalid transitions are safely rejected |

**Phase 1 Verification Gate:**
- [ ] Every mapped `Done when` / `Selesai jika` condition in `PRD.md` passes against real DB.
- [ ] Zero console/server errors; build & lint pass.

---

### Phase 2..N — <Repeat Vertical-Slice Pattern for Remaining P0 Modules, Moderation & Launch Prep>
- Include a dedicated **Moderation / Abuse Guard** task and a **Backup Restore & Launch Readiness Audit** task before marking MVP complete.

---

## 3. Main Coding Agent Kickoff Prompt (Copy-Paste Ready)

> Hand this prompt directly to your main coding agent (Antigravity, Codex CLI, Claude Code, etc.) to start building with zero ambiguity:

```text
Read the approved specification pack completely before writing any code:
1. docs/prd/PRD.md
2. docs/prd/CONTRACTS.md
3. docs/prd/ROADMAP_TASKS.md

Execution Rules:
- Follow the product principles, numbered business rules, AuthZ matrix, state machines, moderation/safety rules, data invariants, and Out-of-Scope boundaries strictly. Never invent unrequested features or bypass server-side authorization.
- Check Section 13 (Open Decisions) and any inline [Proposed]/[Usulan] tags in PRD.md; if a decision is still unresolved and blocks implementation, ask before guessing.
- Implement strictly phase-by-phase following the vertical-slice Task DAG in ROADMAP_TASKS.md, starting with Phase 0 and Phase 1.
- After completing each phase, run its Verification Gate (typecheck/build, migrations/seed, and functional verification of every mapped Done-when condition) and report results before moving to the next phase.
```
```

---

## File 2: `docs/prd/CONTRACTS.md`

> Generate whenever the application includes backend APIs, Server Actions, webhooks, background jobs, or a database. Omit ONLY for pure static/client-only tools with no persistence or API layer.

```markdown
# Technical Contracts — <Project Name>

> Concrete API/Action, Database, Upload, and Environment contracts derived from [PRD.md](./PRD.md). Keeps heavy technical schemas cleanly separated from human-readable product specs. Coding agents must implement these exact contracts (or update this document first when a change is approved).

---

## 1. API / Server Action Contracts

| ID | Method & Route / Action Name | Auth & Allowed Roles | Purpose | Idempotency / Rate Limit |
| :--- | :--- | :--- | :--- | :--- |
| `API-01` | `POST /api/<resource>` | `Auth: Member, Admin` | Create `<resource>` | `<Rate limit e.g., 5/day; Idempotency-Key>` |
| `API-02` | `GET /api/<resource>` | `Public / Scoped` | Paginated list with URL filters | `Standard` |
| `API-03` | `PATCH /api/<resource>/:id/status` | `Owner or Admin` | Execute state transition | `<State guard / optimistic lock>` |

### Contract Details

#### `API-01`: `POST /api/<resource>`
- **Server Guard:** Authenticated session + role/status check (not blocked) + daily rate limit check.
- **Request Body:**
```json
{
  "title": "string (required, 3..120 chars)",
  "price_minor": 85000,
  "is_negotiable": true
}
```
- **Success Response (`201 Created`):**
```json
{
  "id": "uuid",
  "public_code": "LU-1024",
  "status": "active",
  "created_at": "2026-12-23T00:00:00Z"
}
```
- **Error Responses:**
  - `400 VALIDATION_ERROR` — field-level details map `{ field: message }`
  - `401 UNAUTHORIZED` / `403 FORBIDDEN` (or `ACCOUNT_BLOCKED`)
  - `409 CONFLICT` — duplicate key, invalid state transition, or quota exceeded
  - `429 RATE_LIMITED` — daily/burst cap exceeded with clear retry hint

*(Repeat concise contract blocks for all critical write, query, moderation, and webhook endpoints.)*

---

## 2. Database Schema, ER & Invariants

```mermaid
erDiagram
    USERS ||--o{ RECORDS : owns
    USERS {
        uuid id PK
        string email UK
        string role
        boolean is_blocked
        timestamp created_at
    }
    RECORDS {
        uuid id PK
        string public_code UK
        uuid user_id FK
        string status
        bigint amount_minor
        timestamp expires_at
        timestamp deleted_at
        timestamp created_at
    }
```

### Table: `<table_name>`
| Column | Type | Constraints | Purpose / Invariant |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | Internal immutable identifier |
| `public_code` | `TEXT` | `UNIQUE, NOT NULL` | Permanent shareable ID (never reused) |
| `user_id` | `UUID` | `FK -> users.id, NOT NULL, INDEX` | Ownership / AuthZ isolation |
| `status` | `TEXT / ENUM` | `NOT NULL, CHECK (...)` | Controlled by PRD Section 6.2 state machine |
| `amount_minor` | `BIGINT` | `NOT NULL, CHECK (amount_minor >= 0)` | Exact integer smallest unit (zero float drift) |
| `deleted_at` | `TIMESTAMPTZ` | `NULL` | Soft-delete marker |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | UTC timestamp |

- **Composite Indexes & Uniqueness:** `<e.g., UNIQUE (reporter_id, target_type, target_id) for 1-report-per-account>`
- **Upload & Retention Rules:** `<Allowed MIME types (JPEG/PNG/WebP), max file size, EXIF GPS strip, private signed URL + auto-purge job for sensitive proofs>`
- **Seed Data Requirements:** `<Admin account, default categories/locations, initial dynamic settings row (quotas/durations)>`

---

## 3. Environment Variable Contract (`.env.example`)

| Variable | Required | Scope (`Server` / `Public`) | Purpose | Dev Default / How to Obtain |
| :--- | :--- | :--- | :--- | :--- |
| `DATABASE_URL` | `Yes` | `Server` | Primary database connection string | Local Docker Postgres / Supabase pooler |
| `AUTH_SECRET` | `Yes` | `Server` | Session signing secret (min 32 chars) | `openssl rand -base64 32` |
| `<EXTERNAL_API_KEY>` | `<Yes / Optional>` | `Server` | `<Integration purpose>` | `<Provider dashboard; manual fallback if omitted>` |
```
