# PRD Document Blueprint (`docs/prd/PRD.md`)

> Authoring template for `prd-agent`. Produce a complete, concrete, zero-ambiguity PRD in the user's preferred language (Indonesian or English; keep technical terms in English). Replace every `<placeholder>` with real, project-specific specifications. Never leave silent `"TBD"` entries—route unresolved items to Section 11.

```markdown
# PRD — <Project Name>

| Field | Value |
| :--- | :--- |
| **Version** | `v1.0` |
| **Date** | `<YYYY-MM-DD>` |
| **Project Mode** | `<Greenfield | Brownfield (extends existing codebase)>` |
| **Target Platform** | `<Web | Mobile | Desktop | Cross-Platform>` |
| **Discovery Intensity** | `<Quick | Standard | Deep Audit>` |
| **Status** | `<Draft — Awaiting Sign-Off | Approved for Build>` |

---

## 1. Executive Overview & North Star

### 1.1 Problem Statement & Current Workaround
- **Core Problem:** <Concrete pain point being solved.>
- **Current Workaround:** <How users solve it today and why it breaks down.>

### 1.2 Product Goal & Value Proposition
- <1–2 crisp sentences on the primary outcome and why users prefer this over the workaround.>

### 1.3 First-Win Activation Moment
- <The single concrete action a new user must complete successfully on their first open.>

### 1.4 Measurable Success KPIs (v1)
| Metric | Baseline / Current | v1 Target | How It Is Measured |
| :--- | :--- | :--- | :--- |
| `<e.g., Order recording time>` | `<e.g., ~3 min manual>` | `<e.g., < 30 sec>` | `<Event / DB timestamp>` |
| `<e.g., Weekly active usage>` | `<N/A>` | `<e.g., >= 5 days/week>` | `<Auth/activity log>` |

---

## 2. Users, Roles & AuthZ Matrix

### 2.1 User Personas & Scale
- **Scale & Tenancy Model:** `<Solo | Single-Org / Single-Outlet | Multi-Tenant SaaS (Workspace-isolated) | Public + Admin>`
- **Personas:**
  - **<Role A>:** <Primary goal, frequency of use, device context.>
  - **<Role B>:** <Primary goal, frequency of use, device context.>

### 2.2 Role-Permission Matrix (AuthZ)
| Resource / Action | `<Role A>` | `<Role B>` | `<Public / Unauth>` | Scope / Isolation Rule |
| :--- | :--- | :--- | :--- | :--- |
| `<e.g., Products (Read)>` | `All` | `All` | `Published only` | `<tenant_id = user.tenant_id>` |
| `<e.g., Products (Write)>` | `CRUD` | `None` | `None` | `<Admin only>` |
| `<e.g., Orders (Create/Read)>` | `All` | `Own only` | `None` | `<owner_id = user.id>` |

---

## 3. Scope Boundary (MVP v1 vs Out-of-Scope)

### 3.1 Existing Foundation *(Brownfield only — omit for Greenfield)*
- <Already implemented modules, auth, DB, and components that MUST be preserved.>

### 3.2 In-Scope (MVP v1)
- `<Feature Group 1>` — <1-line scope summary>
- `<Feature Group 2>` — <1-line scope summary>

### 3.3 Explicit Non-Goals / Out-of-Scope (Deferred to v2+)
- `<Deferred Feature 1>` — *Reason: <why excluded from v1>*
- `<Deferred Feature 2>` — *Reason: <why excluded from v1>*

---

## 4. Core Features & Acceptance Criteria

> Group features by delivery phase. Every feature must have a concrete Goal and testable Acceptance Criteria (`Selesai bila`).

### Phase 1: <Phase Name — First-Win Vertical Slice>
#### F-01: <Feature Name> `[P0]`
- **Goal / Tujuan:** <Single concrete user/business outcome.>
- **Acceptance Criteria / Selesai bila:**
  - [ ] <Testable behavior 1 with exact input/output or UI result.>
  - [ ] <Testable behavior 2 including validation or error feedback.>
  - [ ] <Testable behavior 3 including persistence/permission check.>

#### F-02: <Feature Name> `[P0]`
- **Goal / Tujuan:** ...
- **Acceptance Criteria / Selesai bila:**
  - [ ] ...

### Phase 2: <Phase Name>
#### F-03: <Feature Name> `[P1]`
...

---

## 5. User Flows, State Machines & Edge-Case Matrix

### 5.1 Core User Journeys
1. **<Primary Journey Name (e.g., First-Win Flow)>:**
   1. <Step 1>
   2. <Step 2>
   3. <Step 3 → Expected end state>
2. **<Secondary Journey Name>:**
   ...

### 5.2 Entity State Machines *(Include for every stateful entity)*
**Entity:** `<e.g., Order / Ticket / Submission>`

| Current State | Trigger / Action | Allowed Role | Next State | Side Effects / Guard Rules |
| :--- | :--- | :--- | :--- | :--- |
| `draft` | `submit` | `Member` | `pending` | `<Validate required fields; lock edits>` |
| `pending` | `approve` | `Admin` | `active` | `<Log audit event; send notification>` |
| `pending` | `expire (TTL 24h)` | `System` | `expired` | `<Release reserved stock/slot>` |

### 5.3 Edge-Case, Concurrency & Error Handling Matrix
| Scenario / Failure Mode | System Behavior & Invariant | User-Facing Feedback |
| :--- | :--- | :--- |
| `<Double submit / duplicate webhook>` | `<Idempotency key / unique constraint prevents duplicate record>` | `<Return existing result or disable button while pending>` |
| `<Concurrent update / stock race>` | `<Atomic DB transaction / optimistic version check>` | `<Clear conflict message + prompt to refresh>` |
| `<Delete parent referenced by history>` | `<Soft-delete (archived_at) or block delete with 409>` | `<Explain item is archived/in-use>` |
| `<External service down / timeout>` | `<Graceful fallback + retry/manual resend queue>` | `<Actionable retry message; never lose user input>` |

---

## 6. UI/UX Direction & Screen Inventory

### 6.1 Visual & Interaction Direction
- **Primary Screen Archetype:** `<Dense Dashboard | Wizard/Form | Operational Workspace | E-Commerce/Catalog | Mobile Field App>`
- **Target Viewports:** `<Desktop 1280px+ / Tablet 768px / Mobile 360px+>`
- **Key UX Rules:** <e.g., tabular numbers for currency/KPIs, max 1 primary CTA per view, keyboard-accessible forms, WCAG AA contrast.>

### 6.2 Screen-to-Feature Traceability
| Screen / Route | Allowed Roles | Mapped Features | Primary Action (CTA) | Empty / Onboarding State |
| :--- | :--- | :--- | :--- | :--- |
| `/login` | `Public` | `F-01` | `Sign In` | `N/A` |
| `/dashboard` | `Admin, Staff` | `F-02, F-03` | `<Primary CTA>` | `<Guided setup / empty prompt + CTA>` |

### 6.3 Required UI States (Mandatory Across All Data Views)
- **Loading:** Skeletons or inline spinner (no layout shift).
- **Empty:** Contextual explanation + single primary CTA (or seed/demo toggle).
- **Error:** Non-destructive error banner with retry action.
- **Validation:** Inline field-level error messages without wiping valid inputs.

---

## 7. System Architecture & Integrations

### 7.1 High-Level Architecture
```mermaid
flowchart LR
    Client["Web / Mobile Client"] --> App["Application / API Layer"]
    App --> Auth["Auth & Session Guard"]
    App --> DB["Primary Database"]
    App --> Ext["External Services (Optional)"]
```

### 7.2 Critical Flow Sequence
```mermaid
sequenceDiagram
    actor User
    participant UI as "Client UI"
    participant API as "Backend / Server Action"
    participant DB as "Database"
    User->>UI: "Trigger primary action"
    UI->>API: "Validated payload + session"
    API->>DB: "Atomic transaction"
    DB-->>API: "Committed record"
    API-->>UI: "200 OK + updated state"
```

### 7.3 External Integrations & Fallback Strategy
| Service / Provider | Purpose | Failure / Rate-Limit Fallback | Env Keys Required |
| :--- | :--- | :--- | :--- |
| `<e.g., Resend / WA Gateway>` | `<Transactional notifications>` | `<Persist failed job; allow manual resend in UI>` | `NOTIFY_API_KEY` |

---

## 8. Data Model & Invariants

### 8.1 Entity-Relationship Diagram
```mermaid
erDiagram
    USERS ||--o{ RECORDS : owns
    USERS {
        uuid id PK
        string email UK
        string role
        timestamp created_at
    }
    RECORDS {
        uuid id PK
        uuid user_id FK
        string status
        timestamp created_at
    }
```

### 8.2 Core Tables / Collections & Invariants
*(Detailed column types, constraints, and indexes live in `CONTRACTS.md` when generated; summarize core entities and invariants here.)*
- **Money / Numeric Precision:** `<e.g., Store IDR/cents as BIGINT integer; never FLOAT.>`
- **Timezone Policy:** `<e.g., Store all timestamps in UTC; render in Asia/Jakarta (WIB).>`
- **Historical Snapshots:** `<e.g., Snapshot unit_price & product_name on line items at creation.>`
- **Deletion Policy:** `<e.g., Soft-delete via deleted_at on master entities; hard-delete forbidden on financial records.>`

---

## 9. Security, Privacy & Operational Readiness

- **Authentication & Session Policy:** `<JWT/cookie settings, password hashing, session revocation rules.>`
- **Authorization Enforcement:** `<Server-side role + ownership/tenant checks on every endpoint/action; RLS if applicable.>`
- **Input & File Upload Validation:** `<Schema validation (Zod/Pydantic), allowed MIME types, max file size, signed URLs.>`
- **PII & Audit Logging:** `<What counts as PII, masking rules, which mutations write to audit_logs.>`
- **Non-Functional Targets (NFR):** `<e.g., p95 API < 300ms, initial scale < 5k users / 100k rows, responsive 360px–1440px.>`
- **Seed Data & Onboarding Readiness:** `<Initial admin user, default roles/categories/settings created by seed script.>`
- **Deployment & Backup Topology:** `<Hosting platform, migration command, daily DB backup/snapshot plan.>`

---

## 10. Tech Stack & Rationale

| Layer | Technology | Rationale |
| :--- | :--- | :--- |
| **Frontend** | `<Framework + Styling>` | `<Why it fits constraints & team>` |
| **Backend / API** | `<Runtime / Framework>` | `<Why it fits>` |
| **Database & ORM** | `<DB + ORM/Migration tool>` | `<Why it fits>` |
| **Auth** | `<Auth solution>` | `<Why it fits>` |
| **Deployment** | `<Hosting / CI>` | `<Why it fits budget & scale>` |

---

## 11. Assumptions, Risks & Open Decisions Register

| ID | Category | Assumption / Risk | Impact if Wrong | Status / Owner |
| :--- | :--- | :--- | :--- | :--- |
| `A-01` | `<Scope / Data / Infra>` | `<Explicitly list every inferred or skipped decision>` | `<Low / Medium / High — concrete effect>` | `<Confirmed / Needs Review>` |
```
