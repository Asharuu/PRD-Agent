# Agent Handoff Pack Templates (`TECH_DESIGN.md`, `ROADMAP_TASKS.md` & `CHANGELOG.md`) — v1.2

> On-demand reference for `prd-agent`. These companion files pair a principal-level, plain-language **Technical Design + Contracts** (`TECH_DESIGN.md`) with a **Human-Prep + Vertical-Slice Execution Plan** (`ROADMAP_TASKS.md`) and optional **Version Changelog** (`CHANGELOG.md`), keeping `PRD.md` effortlessly readable for non-technical humans while giving coding agents zero-ambiguity survival engineering specs.

---

## File 1: `docs/prd/TECH_DESIGN.md`

> Reference PRD requirement & rule codes directly (e.g., `LP-6`, `F1`, `AK-4`, `MD-2`) so traceability between product rules and engineering enforcement stays 100% locked.

```markdown
# Technical Design & Contracts — <Project Name>

| | |
| :--- | :--- |
| **Version** | `v1.0` |
| **Date** | `<YYYY-MM-DD>` |
| **Product Spec** | [PRD.md](./PRD.md) `v1.0` |
| **Scope** | All `P0` requirements + full contracts for Stage 1..N |

> Codes such as `AK-1`, `LP-6`, `F1`, or `MD-2` reference [PRD.md](./PRD.md).

---

## 1. Technology Choices

### Locked Choices (`Sudah Diputuskan`)
| Layer | Choice | Rationale |
| :--- | :--- | :--- |
| **Language** | `<e.g., TypeScript>` | `<Concrete reason>` |
| **Framework** | `<e.g., Next.js>` | `<Concrete reason>` |
| **Data / Auth / Storage** | `<e.g., Neon (AWS Singapore)>` | `<Concrete reason, e.g., single service, no pause on idle>` |

### Replaceable Complements (`Usulan Pelengkap` — Still Swappable)
| Layer | Choice | Rationale |
| :--- | :--- | :--- |
| **Styling** | `<e.g., Tailwind CSS>` | `<Why>` |
| **ORM / Migrations** | `<e.g., Drizzle>` | `<Type-safe queries + ordered migrations>` |
| **Validation** | `<e.g., Zod>` | `<Shared schema between UI & server>` |
| **Media Processing** *(if needed)* | `<e.g., sharp>` | `<Compression + EXIF GPS stripping>` |
| **Hosting** | `<e.g., Vercel>` | `<Fast start; commercial ToS limits in Section 10>` |

---

## 2. System Overview & Architectural Invariants

```mermaid
flowchart LR
    Client["Mobile / Web Client"] --> App["App & Server Layer"]
    Client -->|"Sign In"| OAuth["OAuth / Auth Provider"]
    OAuth --> Auth["Managed Auth"]
    Auth --> DB[("Primary Database")]
    App -->|"Read & Write"| DB
    App -->|"Compressed Media"| Storage[("Object Storage")]
    Cron["Daily Cleanup Job"] --> App
```

### System-Wide Architectural Invariants (Non-Negotiable Across Entire Codebase)
1. **Browser Never Touches the Database Directly:** All reads/writes go through the server, and all AuthZ checks live in one centralized domain action layer (`src/features/*/actions`), never scattered across UI pages.
2. **Quota & Uniqueness Mutations Run in Locked Transactions + DB Constraints:** Critical limits (e.g., 1 active Featured, 5 posts/day, 1 vote/listing) lock the parent row in a single DB transaction AND enforce unique constraints at the DB level so concurrent requests cannot bypass rules.
3. **Compute Expiry on Read From Timestamps:** Expiring states (e.g., 30-day pin, 60-day listing, payment hold) are evaluated from `expires_at` on read—never relying solely on a scheduled cron job that could silently fail.

---

## 3. Auth, Identity & Provider Security Footguns

> Document empirically verified provider defaults, dangerous settings that MUST be turned off, and real-world domain/SSO checks.

- **Verified Domain / Identity Rules:** `<e.g., Compute verified badge strictly server-side from verified email using exact anchored regex ^...@([a-z0-9-]+\.)*domain\.tld$; reject spoofed domains.>`
- **Mandatory Provider Security Setting (Footgun Prevention):** `<e.g., Disable email+password signup in Auth provider because email verification is off by default; enforce OAuth-only and replace default dev OAuth keys with own production client + trusted domain before launch.>`
- **Empirical Verification Gate:** `<e.g., Mandatory live test in Step 2 with a real student/org account to confirm org admin does not block third-party OAuth apps.>`
- **Immediate Revocation / Block Check:** `<e.g., Check blocked_at on every write mutation in the database so account bans take effect immediately without waiting for JWT expiry.>`

---

## 4. Data Model, ER & Account-Deletion Integrity

```mermaid
erDiagram
    PROFILES ||--o{ ITEMS : owns
    ITEMS ||--o{ ITEM_MEDIA : contains
    ITEMS ||--o| ITEM_CONTACTS : has
    PROFILES ||--o{ REPORTS : submits
```

### Core Tables Summary
| Table | Key Columns | Constraints / Invariants |
| :--- | :--- | :--- |
| `profiles` | `id`, `display_name`, `avatar_url`, `is_verified`, `role`, `blocked_at`, `deleted_at` | Never expose email here; user may only edit name & avatar |
| `items` | `id`, `public_code` (`UNIQUE`), `user_id`, `status`, `amount_minor` (`BIGINT`), `expires_at`, `hidden_at`, `deleted_at` | Permanent sequential/shareable code never reused; soft-delete preserves code & history |
| `item_contacts` | `item_id` (`PK/FK`), `contact_value` | Separated so unauthenticated visitors never receive private contact fields (`LP-6`) |
| `settings` | `key`, `value` | Dynamic quotas/durations editable by Admin without code deploy |
| `admin_audit_logs` | `id`, `admin_id`, `action`, `target_type`, `target_id`, `reason`, `created_at` | Immutable log of every approval, hide, ban, and revocation |

- **Composite Indexes & Uniqueness:** `<e.g., UNIQUE (reporter_id, target_type, target_id); partial indexes on active non-deleted items; pg_trgm GIN index for substring search.>`
- **Money / Fractional Unit Precision:** `<Store currency/fractional tokens as exact BIGINT integer minor units (e.g., 1.1 token = 11 tenths) — never FLOAT.>`
- **Account Deletion Policy (`AK-4`):** `<Delete auth identity, wipe display name, avatar, contact info, photos, and proofs; soft-delete listings; retain anonymized shell row so historical reputation/orders granted to other users stay intact.>`

---

## 5. Server-Side Access Matrix & Micro-Security Rules

| Data / Resource | Visitor | Member | Admin |
| :--- | :--- | :--- | :--- |
| Active public records & profiles | Read | Read; edit/delete own | Read all; hide/restore |
| Hidden / expired records | None | Own only | Read all |
| Private contact info (e.g., WhatsApp) | None | Read (authenticated) | Read |
| Sensitive proofs / reports | None | Own submitted proofs only | Read & decide |
| Admin settings & review queues | None | None | Full access (server-verified) |

### Micro-Security Rules
- **Secrets Stay Server-Only:** DB URL, storage keys, session secrets, and cron tokens never enter client bundles or Git.
- **Plain-Text Rendering:** Render user-generated descriptions and comments as plain text (no raw HTML execution / XSS).
- **Server-Built External Links:** Validate raw handles/phone numbers (WhatsApp, Instagram) and construct outbound links strictly on the server—never allow arbitrary user-typed URLs (prevents `javascript:` / phishing injection).
- **DB-Only Admin Privilege:** Admin roles can only be granted directly in the database (zero self-promotion or API endpoint to elevate roles).
- **Blocked Users:** Blocked accounts may read public content, but every write action is rejected server-side.
- **Protected Scheduled Cleanup:** Daily cleanup endpoint (purging expired sensitive proofs & orphan files) requires a secret bearer token.

---

## 6. Bug-Prone Rules & Exact Enforcement (`Aturan yang Rawan Salah`)

| PRD Rule | Exact Server / Database Enforcement |
| :--- | :--- |
| `<e.g., 1 active Featured per account (F1)>` | Lock the user's `profiles` row inside one transaction before counting `in_review` + active `featured` rows. |
| `<e.g., Post-approval critical edit (F6)>` | Moving to `in_review` removes from Featured display, while **preserving original `expires_at`** so edits never extend pin duration. |
| `<e.g., Auto-hide at 3 reports (MD-2)>` | Count only **unresolved** unique reporters so an admin-restored record does not immediately re-hide. |
| `<e.g., Lock comments when sold (NG-3)>` | Verify `status != 'sold'` inside the same DB transaction inserting the comment; old comments remain readable. |
| `<e.g., Daily quota (MD-4 / F2)>` | Evaluate day boundaries explicitly in target local timezone (`Asia/Jakarta` / `WIB`) under locked transaction. |

---

## 7. Media, Upload Pipeline & Bandwidth Strategy *(Include whenever users upload photos/files)*

| Stage | Processing | Output / Purpose |
| :--- | :--- | :--- |
| **Client (Phone, pre-upload)** | Resize max width `1600px`, convert HEIC if supported (else prompt JPEG/PNG) | Fast upload on mobile data; safely below serverless `4.5 MB` body limit |
| **Server (`sharp`)** | Re-encode (even if client step bypassed), auto-orient, strip EXIF GPS, discard original | `1080px JPEG (~200 KB)` for detail/social + `400px WebP (~30 KB)` for feed |

- **Security & Validation:** Reject non-image MIME/magic bytes server-side; upload sequentially with progress & per-file retry.
- **Egress Protection:** Serve public media via app route `/media/[key]` cached on CDN/Vercel edge to avoid burning DB/storage monthly egress (document cache TTL trade-off on deleted files, e.g., `7 days`).
- **Private Files:** Store sensitive proofs in a private bucket; serve strictly via short-lived signed URLs after server AuthZ verification; auto-purge after retention window.

---

## 8. API / Server Action Contracts & `.env.example`

### Core Endpoints / Server Actions
| ID | Method & Route / Action | Auth & Guard | Request Shape | Success / Error Codes |
| :--- | :--- | :--- | :--- | :--- |
| `API-01` | `POST /api/<resource>` *(or `createItem`)* | `Auth + Not Blocked + Daily Cap` | `{ title, price_minor, ... }` | `201 { id, public_code }` / `400, 401, 403, 429` |
| `API-02` | `PATCH /api/<resource>/:id/status` | `Owner or Admin + State Guard` | `{ status }` | `200 { status }` / `403, 409` |

*(Include exact JSON payloads for complex writes, webhooks, and idempotent mutations.)*

### Environment Variable Contract (`.env.example`)
| Variable | Required | Scope (`Server` / `Public`) | Purpose | Dev Default / Source |
| :--- | :--- | :--- | :--- | :--- |
| `DATABASE_URL` | `Yes` | `Server` | Primary Postgres connection string | Neon / Supabase project settings |
| `AUTH_SECRET` | `Yes` | `Server` | Session signing secret (`>= 32` chars) | `openssl rand -base64 32` |
| `GOOGLE_CLIENT_ID` / `SECRET` | `Yes` | `Server` | Own OAuth credentials for production | Google Cloud Console |
| `CRON_SECRET` | `Yes` | `Server` | Protects scheduled cleanup route | Random 32-char token |

---

## 9. Pages, Folder Structure & Caching Policy

```text
src/
  app/            routes & pages
  components/     shared UI primitives
  features/       <domain modules>: queries, actions, validation, components
  lib/            DB client, auth helper, media pipeline, currency/date formatters
  db/             schema definitions & ordered migrations + seed script
tests/            automated AuthZ, quota concurrency & business-rule tests
```

- **Caching Boundary:** Public feed/search may be cached up to `60s`. Private user data (phone numbers, notifications, proofs, admin queues) MUST NEVER enter shared CDN cache (`Cache-Control: private, no-store`).

---

## 10. Costs, Free-Tier Limits, Commercial ToS & Backup Strategy

### Free-Tier Limits & Watchouts
| Provider | Free Tier Allowance | Hard Limit / Commercial ToS Trap |
| :--- | :--- | :--- |
| `<e.g., Neon>` | `<1 GB DB, 5 GB storage, 5 GB egress/mo, 100 CU-hr>` | `<App halts if monthly egress exhausted; 5-min cold wake; only 6h PITR>` |
| `<e.g., Vercel Hobby>` | `<100 GB bandwidth, 1M requests, 1 cron/day>` | `<Non-commercial use only — MUST upgrade before paid monetization>` |

### Capacity & Break-Even Math *(Include whenever monetizing or storing media)*
- **Storage Capacity:** `<e.g., ~1.2 MB per 5-photo listing → 5 GB fits ~4,000 listings.>`
- **Paid Infra Estimate:** `<e.g., $20–36/month (~Rp320k–576k) once commercial.>`
- **Break-Even Point:** `<e.g., 290–525 paid units/month before payment gateway fees, domain, and tax.>`

### Backup & Recovery Plan
- `<If free-tier PITR is short (e.g., 6h), schedule nightly encrypted DB dumps via GitHub Actions to private storage with 14-day retention + separate media sync. Perform 1 live restore drill before launch.>`

---

## 11. High-Impact Automated Tests & Test Environment

### Mandatory Automated Tests (Highest-Consequence Failures)
1. User A cannot edit or delete User B's records, comments, or notifications.
2. Unauthenticated visitors cannot read private contacts, proofs, or reports.
3. Normal members cannot self-promote to Admin or Verified tier via forged requests.
4. Spoofed email domains and disabled auth methods (e.g., email+password) are rejected.
5. Two simultaneous quota-limited requests (e.g., Featured / daily cap) succeed only once.
6. Every policy restriction (banned category boost, pair cooldown, closed comments on sold) rejects cleanly.
7. Blocked accounts cannot perform any write mutation.
8. **1 Mobile Browser E2E (`360px`):** End-to-end First-Win creation through core interaction.

- **Test Environment:** Run against an **isolated DB branch/instance seeded with synthetic fixture data**—never production PII.

---

## 12. Technical Unknowns (`Belum Pasti`) & Official Sources

| Unknown / Risk | How & When to Verify | Fallback Plan |
| :--- | :--- | :--- |
| `<e.g., Can org/campus Google accounts sign into external OAuth apps?>` | `<Live test with 1 real account in Step 2>` | `<Email OTP verification fallback>` |
| `<e.g., Managed auth limitations>` | `<Evaluate during Stage 1>` | `<Switch to self-hosted library with same core API>` |

### Official Sources Verified (`<YYYY-MM-DD>`)
- `<Provider A Docs: Pricing, Quotas, Auth Checklist, Backup/Restore links>`
- `<Provider B Docs: Hobby ToS, Function Body Limits, Cron Limits links>`
```

---

## File 2: `docs/prd/ROADMAP_TASKS.md`

> Combine **Human Prerequisites (`What You Need to Prepare`)**, a sequential **Stage 1 Step Plan** (`Done when`), a **Vertical-Slice Task DAG (`blockedBy`)**, and a ready-to-paste **Main Coding Agent Kickoff Prompt**.

```markdown
# Roadmap & Execution Tasks — <Project Name>

> Companion to [PRD.md](./PRD.md) and [TECH_DESIGN.md](./TECH_DESIGN.md).
> **Execution Rule:** Build strictly one stage/step at a time in vertical slices. Never advance to Step `N+1` until Step `N`'s **`Done when` / `Selesai jika`** gate passes.

---

## 1. Human Prerequisites (`Yang Perlu Kamu Siapkan`)

> Prepare these external accounts/credentials before or at the indicated step so the coding agent never blocks. **Never paste real personal passwords or production secrets into AI chat.**

| Prerequisite | Needed At | Critical Notes |
| :--- | :--- | :--- |
| `<Cloud DB / Auth Project>` | `Step 1` | `<e.g., Select AWS Singapore region — cannot be changed later>` |
| `<GitHub Repo & Hosting Account>` | `Step 1` | `<Code hosting & preview deploys>` |
| `<OAuth Client (e.g., Google Cloud)>` | `Step 2` | `<Own client ID/secret for production>` |
| `<Real Test Account (e.g., Org/Campus Email)>` | `Step 2` | `<Log in yourself; never share password in chat>` |
| `<Custom Domain / Social Business Account>` | `Pre-Launch / Stage 3` | `<Can use staging URL during Stage 1–2>` |

---

## 2. Stage 1 Detailed Step Plan (First-Win Shippable Milestone)

> **Stage 1 Outcome:** `<Concrete end-to-end user capability working on real device (e.g., mobile 360px).>`

| Step | Work Package | Mapped PRD IDs | Blocked By | Done When (`Selesai jika`) |
| :--- | :--- | :--- | :--- | :--- |
| `1` | Project scaffold, env validator, DB connection & live staging deploy | `Core` | `None` | Landing page opens cleanly on mobile (`360px`) |
| `2` | OAuth login, automatic profile creation, verified badge & disable unsafe signup | `AK-1, AK-2` | `Step 1` | Normal email gets no badge; real verified email gets badge; password signup rejected |
| `3` | Core tables, separated private contacts, migrations, seed & AuthZ guards | `Core` | `Step 2` | Automated security tests #1–4 pass on existing tables |
| `4` | Media auto-compression pipeline & core creation form with daily rate cap | `LP-1..2, MD-4` | `Step 3` | Real phone photos save near target size with EXIF stripped |
| `5` | Detail screen, permanent public ID & social/WhatsApp link preview (OG) | `LP-7, LP-8` | `Step 4` | Sharing link shows title, price/summary & first image |
| `6` | Edit, delete, status lifecycle, expiry check & "My Items" dashboard | `LP-4, LP-5` | `Step 5` | Another user is rejected server-side when attempting mutation |
| `7` | Public profile & privacy-safe account deletion (anonymized shell) | `AK-3, AK-4` | `Step 6` | All Stage 1 `P0` requirements verified end-to-end |

---

## 3. Remaining MVP Stages & Post-MVP Graduation Gates

| Stage / Phase | Vertical Slice Goal | Mapped PRD IDs | Exit Gate |
| :--- | :--- | :--- | :--- |
| **Stage 2** | Discovery, search (`pg_trgm`), URL filters, core interactions & notifications | `CR-*, NG-*` | Full two-sided core loop works on `360px` mobile |
| **Stage 3** | Admin review queues, manual-first external pack, moderation & reporting | `MD-*, IG-*` | Abuse reporting, auto-hide & blocking tests pass |
| **Stage 4** | Secondary `P0`, 10–15 user beta test, backup restore drill, cold-start seed & launch | `All P0` | Entire PRD Section 15 Launch Checklist checked |
| **Phase 2 (`P1`)** | Automation & UX upgrades | `All P1` | Start when MVP is stable in real use |
| **Phase 3 (`P2`)** | Monetization & paid infra upgrade (leave non-commercial free tier!) | `All P2` | Start when PRD Section 12 data trigger is met |

---

## 4. Main Coding Agent Kickoff Prompt (Copy-Paste Ready)

```text
Read the entire approved specification pack before writing any code:
1. docs/prd/PRD.md
2. docs/prd/TECH_DESIGN.md
3. docs/prd/ROADMAP_TASKS.md

Execution Rules:
- Enforce every architectural invariant, provider security setting, Bug-Prone Rule, AuthZ guard, media/caching rule, and Out-of-Scope boundary strictly. Never bypass server-side authorization or invent unrequested features.
- Check Open Decisions (PRD Section 13), inline [Proposed]/[Usulan] markers, and Technical Unknowns (TECH_DESIGN Section 12). If a blocker is unresolved or a Human Prerequisite is missing, stop and ask before guessing.
- Implement strictly step-by-step starting from Stage 1 Step 1 in ROADMAP_TASKS.md. Do not proceed to the next step until the current step's Done-when gate and relevant automated security/concurrency tests pass.
```
```

---

## File 3: `docs/prd/CHANGELOG.md` *(Create & Maintain When Revising Existing Specs)*

> Whenever a user iterates on a PRD or Technical Design (`v0.1 → v1.0 → v1.1`), record concise version diffs here (and optionally archive snapshots in `docs/prd/history/`) so scope pivots, stack changes, and cost shifts stay auditable.

```markdown
# PRD & Technical Design Changelog — <Project Name>

Active version: **`v1.1`** ([PRD.md](./PRD.md) · [TECH_DESIGN.md](./TECH_DESIGN.md)).

| Version | Status | Summary of Changes |
| :--- | :--- | :--- |
| `v1.1` | **Active** | `<e.g., Switched to stage-based pace; locked Neon + media compression; reduced paid infra estimate>` |
| `v1.0` | Archived | `<e.g., Locked MVP scope and linked initial Technical Design>` |
| `v0.1` | Archived | `<Initial draft>` |

## v1.1 (`<YYYY-MM-DD>`)
**PRD**
- <Concrete scope, rule, or risk change>

**Technical Design**
- <Concrete stack, security footgun, cost, or step-plan change>
```
