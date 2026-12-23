# PRD-Agent Question Bank & Blind-Spot Engine

> On-demand reference for `prd-agent`. Use this bank to compose sharp, domain-specific multiple-choice rounds (`3–4` questions per round) and eliminate blind spots across all 10 dimensions.

---

## How to Use This Bank
1. **Never ask questions verbatim like a robot.** Adapt wording, examples, and options directly to the user's domain (e.g., for a laundry POS say *"order cucian & berat kg"*, not *"primary business entity"*).
2. **Always lead with `(Recommended)`** on the pragmatic best default for passive users, and ensure every option represents a real architectural trade-off—not filler.
3. **Skip what is already answered** by the user's prompt or existing repo; promote skipped slots to **Part B (Domain Pack)** or **Part C (Blind-Spot Stress Tests)**.

---

## Part A: Core 10-Dimension Question Bank (By Round)

### Round 1 — Core Value, Problem & MVP Scope (Dimensions 1 & 4)
*Goal: Turn a fuzzy idea into a concrete product thesis with a hard v1 boundary.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D1** | Current Workaround & Pain | *"How do users solve this today, and what hurts most?"* / *"Saat ini masalah ini diselesaikan pakai apa, dan bagian mana yang paling bikin repot?"* | Problem statement, value prop, migration/import needs | Manual spreadsheet/Excel · Chat WhatsApp/notes · Existing paid tool (too expensive/complex) · Nothing yet (brand new workflow) |
| **D3** | First-Win Activation Moment | *"When a user opens the app for the very first time, what single action MUST succeed immediately?"* / *"Saat pertama kali dibuka, 1 aksi apa yang paling penting langsung berhasil?"* | Phase 1 vertical slice, landing screen priority | Login & see key KPI summary · Create/record first item/order · Browse & submit/checkout · Import existing data & get instant output |
| **D4** | Strict MVP v1 vs Out-of-Scope | *"Which core modules MUST be in v1, and what should we deliberately leave for v2?"* / *"Modul apa saja yang wajib ada di MVP v1? (Sisanya kita kunci sebagai Out-of-Scope v2 agar fokus)"* | Hard MVP boundary, prevents v1 scope creep | Multi-select domain-specific 4–6 modules (mark top 3 as essential core) |
| **D1** | Retention & Success Metric | *"What brings users back regularly, and how will you measure success?"* / *"Apa pemicu user balik buka aplikasi lagi, dan apa ukuran sukses v1?"* | North Star KPI, notification/habit loop | Daily operational necessity · Weekly/monthly reports & alerts · Faster completion time · Customer conversion/revenue |

*(If the user's intensity mode is unclear, include a lightweight mode selector in Round 1: `Standard (3–4 rounds, Recommended)` / `Quick (1–2 rounds)` / `Deep Audit (4–5 rounds)`.)*

---

### Round 2 — Actors, AuthZ, Data & Core Flows (Dimensions 2, 3 & 5)
*Goal: Define who uses the system, data ownership boundaries, how data enters, and how records move through states.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D2** | Actors, Scale & Tenancy | *"Who will use this app and at what organizational scale?"* / *"Siapa saja penggunanya dan bagaimana skala/struktur datanya?"* | Personas, tenancy model (single-user / single-org / multi-tenant), RLS design | Solo / personal · 1 internal team or 1 outlet (Admin + Staff) · Multi-branch / Multi-tenant SaaS (isolated workspaces) · Public users/customers + Admin portal |
| **D7** | Access Control (AuthZ) | *"How should login and permissions work across roles?"* / *"Bagaimana aturan login & pembagian hak akses antar peran?"* | Auth method, Role-Permission Matrix, public vs protected routes | Email/Password + RBAC · Google/OAuth + Magic Link · No login for public view, Admin login only · Invite-only workspace with strict owner/member scopes |
| **D5** | Data Ingestion & Source of Truth | *"How does data enter the system?"* / *"Dari mana data utama masuk ke dalam aplikasi?"* | Input UX, parser/webhook/sync architecture | Manual UI forms · Manual + CSV/Excel bulk import/export · External API / webhook sync · User file uploads (PDF/image) + AI extraction |
| **D6** | Core Entity Lifecycle | *"Does your main record follow a multi-step status flow (e.g., Draft → Pending → Approved → Completed)?"* / *"Apakah data utamanya punya alur status bertahap (mis. Draft → Proses → Selesai/Batal)?"* | State machine table, valid transitions, role gates per transition | Simple CRUD (no complex status) · Linear workflow (3–5 statuses) · Branching workflow with approvals/rejections/expiry · Real-time queue/booking slots |

---

### Round 3 — Blind-Spot Stress Test (Dimensions 5, 6, 7, 8 & 9)
*Goal: Surface edge cases, concurrency bugs, failure modes, and security/data invariants BEFORE coding starts.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D6** | Edge Cases, Conflicts & Cancellations | *"What should happen on tricky edge cases (concurrent edits, expired/cancelled transactions, deleting a parent item still referenced in history)?"* / *"Bagaimana aturan sistem saat terjadi kasus rawan (2 orang edit bersamaan, transaksi batal/expired, atau hapus data yang sudah dipakai di riwayat)?"* | Edge-case matrix, locking/idempotency, soft-delete vs restrict | Soft-delete + immutable history snapshots · Optimistic locking / stock reservation + auto-expiry · Strict block delete if referenced · Last-write-wins (acceptable for solo/low-contention) |
| **D8** | External Integrations & Fallbacks | *"Which external services are needed, and what should happen if one is slow or down?"* / *"Layanan eksternal apa yang terhubung, dan apa fallback-nya jika sedang gangguan/limit?"* | Integration contracts, retry/queue strategy, graceful degradation | None in v1 (self-contained) · Payment gateway / manual transfer proof · Email / WhatsApp notifications (retry + manual resend) · AI/LLM API (timeout + fallback message/model) · Object storage (S3/R2/Supabase Storage) |
| **D7** | Sensitive Data, Privacy & Audit | *"Does the app store sensitive data (PII, money, private docs) requiring audit logs or retention rules?"* / *"Apakah ada data sensitif (keuangan, identitas/PII, dokumen rahasia) yang butuh audit trail atau aturan keamanan khusus?"* | Security section, audit_logs table, masking/encryption, upload limits | Standard auth + encrypted transit · Audit trail for all admin/financial mutations · File type/size validation + private signed URLs · Strict tenant isolation (RLS) + PII masking |
| **D9** | First-Run Empty State & Onboarding | *"When a brand-new user logs in with zero data, what should they see?"* / *"Saat user baru pertama kali masuk dan datanya masih kosong, apa yang harus tampil?"* | Onboarding flow, empty-state UI spec, seed script requirements | Guided setup checklist / quick-start modal · Pre-loaded sample/demo data (one-click clear) · Clean empty state with 1 clear primary CTA · Admin pre-seeds master data before inviting users |

---

### Round 4 — Architecture, UI Direction & Build Readiness (Dimensions 9 & 10)
*Goal: Lock technical foundations, UI archetype, deployment constraints, and verification bar so the coding agent can execute without guessing.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D10** | Starting Point & Tech Stack | *"Starting from scratch, a starter template, or an existing repo? Any preferred tech stack?"* / *"Mulai dari nol, template starter, atau lanjutkan repo yang ada? Ada preferensi tech stack?"* | Tech stack table, template/repo boundary | Let agent recommend best fit · Next.js + TypeScript + Postgres/Supabase + Tailwind · React/Vite SPA + lightweight backend (FastAPI/Hono/Bun) · Mobile (React Native / Flutter) or Desktop (Tauri) |
| **D9** | Platform, UI Archetype & Responsiveness | *"Where will users access it primarily, and what visual/layout style fits best?"* / *"Mayoritas diakses dari perangkat mana, dan arketipe tampilannya seperti apa?"* | Screen inventory, responsive breakpoints, UI direction | Desktop-first dense dashboard (tablet/mobile responsive) · Mobile-first / PWA (thumb-friendly, fast input) · Clean SaaS workspace + landing page · Minimalist internal utility (speed over decoration) |
| **D10** | Hosting, Budget & Scale Constraints | *"What is your hosting target, budget tier, and expected initial load?"* / *"Target hosting, batas biaya (free tier vs berbayar), dan perkiraan skala awal?"* | Deployment topology, infra limits, caching/queue decisions | Free/Hobby tier (Vercel + Supabase/Neon/Firebase) · Self-hosted Docker / VPS · Local-first / SQLite single binary · Cloud production with managed queues/storage |
| **D10** | Verification & Definition of Done | *"How strict should the coding agent's verification be per phase?"* / *"Seberapa ketat standar verifikasi coding agent di setiap fase?"* | Verification tasks in `ROADMAP_TASKS.md` | Build/typecheck + manual smoke checklist · Unit/integration tests for core business logic + seed script · Full E2E critical flow tests + security/authZ checks |

---

## Part B: Domain-Specific Expansion Packs

Pick 1–2 relevant packs and inject their sharpest questions into Rounds 2–3.

### 1. SaaS / Analytics Dashboard
- **Metrics & Definitions:** What exact formulas define each KPI (e.g., gross vs net revenue, timezone cutoff, excluded statuses like `cancelled`/`refunded`)?
- **Filtering & Export:** Required date presets, multi-filter combinations, and export format (CSV/PDF/Excel) with row limits?
- **Data Freshness:** Real-time updates, on-demand refresh, or scheduled daily aggregation?
- **Billing / Plan Limits (if SaaS):** Free vs Paid tiers, seat/usage limits, and grace-period behavior on failed renewal?

### 2. E-Commerce / POS / Booking
- **Inventory & Slot Concurrency:** When is stock/slot deducted—at checkout click (with TTL lock, e.g., 15 min) or only upon payment confirmation?
- **Historical Snapshots:** Confirm that `order_items` snapshots product `name`, `sku`, and `unit_price` at checkout so future catalog edits never corrupt past invoices.
- **Payment & Proof Flow:** Automated gateway webhook (Midtrans/Xendit/Stripe) vs manual bank transfer (proof upload + admin verification + expiry timer)?
- **Refunds, Voids & Receipts:** Partial refund vs full void rules, thermal/Bluetooth print vs WhatsApp/PDF receipt?

### 3. Internal Ops / Workflow / B2B Approval
- **Approval Hierarchy & Delegation:** Single approver, multi-level sequential approval, or quorum? What if an approver is unavailable?
- **Immutable Audit Trail:** Which actions must log `actor_id`, `timestamp`, `before_json`, `after_json`, and `reason`?
- **SLAs & Reminders:** Are there deadlines, escalation alerts, or bulk batch actions (approve/export multiple rows)?
- **Document Attachments:** Allowed MIME types, max file size, versioning/addendum rules?

### 4. AI-Powered App / Agent / RAG
- **Input/Output Contract:** Freeform chat, structured JSON extraction, document generation, or tool-calling automation?
- **Latency & Streaming:** Stream tokens live, or run async background job with progress indicator & polling/webhooks?
- **Cost, Quotas & Guardrails:** Token/request budget per user/day, model fallback chain, prompt-injection or PII redaction rules?
- **Accuracy & Human-in-the-Loop:** Can AI output be edited/approved by humans before committing to DB, and how are citations/confidence shown?

### 5. Mobile / Offline-First / Field App
- **Offline Capability:** Read-only cache, or full offline create/edit with sync queue and conflict resolution rule (server-wins / client-wins / manual merge)?
- **Device Capabilities:** Camera/QR scan, GPS location, push notifications, biometric lock, Bluetooth printer?
- **Distribution:** PWA (instant web install) vs Native App Store / Play Store build?

### 6. Marketplace / Community / Multi-Sided Platform
- **Supply vs Demand Flows:** Separate onboarding/dashboards for Providers/Sellers vs Buyers/Members?
- **Trust, Verification & Moderation:** Manual admin approval for listings/accounts, report/block/flag system, spam/rate-limit protection?
- **Search & Discovery:** Full-text search, faceted filters, geo/category sorting, pagination strategy (cursor vs offset)?

---

## Part C: 12 Blind-Spot Stress-Test Probes (Active Users & Deep Audit)

When a user arrives with an already-detailed spec, scan it against these 12 traps and ask ONLY about the gaps that are missing or ambiguous:

1. **The Snapshot Trap:** If a price, tax rate, user name, or category changes tomorrow, do historical records stay frozen?
2. **The Double-Submit / Idempotency Trap:** What happens if a user double-clicks "Pay / Submit" or a webhook fires twice?
3. **The Orphan / Delete Trap:** When a parent entity (product, user, category, workspace) is deleted, is it soft-deleted, blocked, or cascaded?
4. **The Abandoned State Trap:** What cleans up stuck states (`pending_payment`, `uploading`, `draft`, `locked_slot`) after X minutes/hours?
5. **The Cross-Tenant Leak Trap:** Is authorization checked at the resource/row level (not just "is logged in") on every read/write/download?
6. **The Timezone & Currency Trap:** Are dates stored in UTC and displayed in local timezone (`Asia/Jakarta` etc.), and is money stored as integer smallest-unit (no floating-point drift)?
7. **The Scale / Pagination Trap:** What happens when a table hits 10,000+ rows or a user uploads a 50MB file?
8. **The Cold-Start / Seed Trap:** What initial data (admin account, default categories, roles, settings) must exist on Day 1 for the app to be usable?
9. **The Partial Failure Trap:** If step 2 of a 3-step operation fails (e.g., DB saved, email/WA failed), does it rollback, retry via queue, or allow manual retry?
10. **The Role Escalation / Account Lifecycle Trap:** How are staff invited, password-reset, suspended, or revoked immediately (session invalidation)?
11. **The Search / Uniqueness Trap:** Are emails, SKUs, slugs, or invoice numbers case-insensitive unique, and what format/sequence do invoice numbers follow?
12. **The Verification Trap:** Which 3–5 end-to-end journeys MUST pass automated/manual verification before calling v1 "done"?
