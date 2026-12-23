# PRD-Agent Question Bank & Blind-Spot Engine (v1.1)

> On-demand reference for `prd-agent`. Use this bank to compose sharp, domain-specific multiple-choice rounds (`3–4` questions per round) and close product, policy, operational, and engineering blind spots across all 12 dimensions.

---

## How to Use This Bank
1. **Adapt to plain, domain-specific language.** Never ask robotic abstract questions. Say *"lapak / pesanan / siswa"* instead of *"primary business entity"*.
2. **Always lead with `(Recommended)`** on the pragmatic best default for passive users, and make every option a genuine trade-off.
3. **Skip what is already answered** by the prompt or existing repo; replace skipped slots with **Part B (Domain Packs)** or **Part C (15 Blind-Spot Stress Tests)**.
4. **Respect solo/small-team reality:** Whenever timeline is tight (`<= 4–6 weeks` or solo dev), actively offer **manual-first / concierge MVP** options over heavy Day-1 automation.

---

## Part A: Core 12-Dimension Question Bank (By Round)

### Round 1 — Problem, Benchmarks, Team/Timeline & MVP Scope (Dimensions 1 & 3)
*Goal: Anchor real user pain, competitor differentiation, team/timeline reality, and a hard v1 boundary.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D1** | Current Workaround & Pain | *"How do users solve this today, and what hurts most?"* / *"Saat ini masalah ini diselesaikan pakai apa, dan bagian mana yang paling bikin repot?"* | Problem statement, value prop, early validation plan | Manual spreadsheet/Excel · Chat group / WhatsApp / Story · Menfess / social accounts · Existing paid tool (too costly/complex) · Brand-new workflow |
| **D1** | Competitor / Reference Benchmark | *"Are there existing apps/services you want to borrow from—and what will you do differently?"* / *"Ada aplikasi/layanan rujukan yang ingin ditiru sebagian—dan apa pembeda utamanya?"* | Reference table (`Copy vs Differentiate`), pricing anchor | Mention 1–2 direct references + core differentiator · Inspired by general category (e.g., Notion/Tokopedia/MyFess) · Internal tool replacing manual SOP (no public competitor) |
| **D3** | Team Size, Timeline & First-Win | *"What is your team size, target MVP timeline, and the single First-Win action that MUST work on Day 1?"* / *"Tim berapa orang, target MVP berapa minggu, dan 1 aksi pertama apa yang wajib langsung berhasil?"* | Reality-checked timeline, Phase 1 vertical slice, cut plan | Solo dev (2–4 weeks, strict MVP) · Small team 2–3 devs (4–8 weeks) · No strict deadline (quality first) + specific First-Win action |
| **D3** | Strict MVP v1 vs Out-of-Scope | *"Which core modules MUST ship in v1, and what should we deliberately defer to Phase 2/3?"* / *"Modul apa yang wajib masuk MVP v1, dan mana yang sengaja ditunda ke Fase 2/3?"* | Hard MVP boundary, Out-of-Scope list, prevents scope bloat | Multi-select 4–6 domain-specific modules (tag top 3 as essential P0 core) |

*(Include an intensity selector in Round 1 only if unclear: `Standard 3–4 rounds (Recommended)` / `Quick 1–2 rounds` / `Deep Audit 4–5 rounds`.)*

---

### Round 2 — Users, Principles, Business Rules & Flows (Dimensions 2, 4, 5 & 6)
*Goal: Lock roles, product principles, monetization/business rules, data ingestion, and core status lifecycles.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D4** | Actors, Scale & Trust Tier | *"Who can sign up and what roles/trust tiers exist?"* / *"Siapa saja yang boleh daftar/pakai, dan apakah ada pembagian peran atau verifikasi khusus?"* | Personas + scenarios, tenancy model, AuthZ matrix, verification badges | Solo / personal · Internal team (Admin + Staff) · Open registration + Verified badge (e.g., campus/org email) · Multi-tenant SaaS workspaces · Public browse + member actions + Admin |
| **D2** | Product Principles & Monetization | *"Is this free, freemium, paid, or free-at-launch then paid later? Any core product principles we must never break?"* / *"Modelnya gratis penuh, berbayar langsung, atau gratis saat peluncuran lalu berbayar setelah ramai? Ada prinsip produk yang tidak boleh dilanggar?"* | Product Principles section, business rules (`F1..`, `T1..`), Phase 3 graduation trigger, unit economics | Free forever / internal tool · Free core + paid boost/featured (free at launch → paid via token/subscription once proven) · Paid SaaS tiers from Day 1 · Transaction fee / commission |
| **D6** | Data Ingestion & Permanent IDs | *"How does data enter the system, and do records need human-friendly shareable IDs (e.g., `LU-1024`, `INV-001`)?"* / *"Bagaimana data masuk ke sistem, dan apakah butuh kode/ID unik yang mudah dibagikan (mis. `LU-1024`)?"* | Input UX, shareable link/OG preview, permanent ID invariant | Manual mobile-first form · Manual + CSV/Excel import · External API / webhook · File upload + AI extraction |
| **D7** | Core Entity Lifecycle | *"Does your main record go through a multi-step status flow (e.g., Draft → Review → Active → Sold/Expired)?"* / *"Apakah entitas utamanya punya alur status bertahap (mis. Ditinjau → Aktif → Dipesan → Terjual/Berakhir)?"* | State machine table, valid transitions, role gates, auto-expiry | Simple CRUD · Linear workflow (3–5 states) · Review/approval queue + auto-expiry · Booking/order lifecycle with cancellations |

---

### Round 3 — Blind-Spot, Policy & Platform Stress Test (Dimensions 7, 8, 9 & 11)
*Goal: Catch abuse, legal/brand landmines, external API quirks, concurrency bugs, and cold-start failure BEFORE coding starts.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D8** | Moderation, Anti-Abuse & Policy Lines | *"If users can post, comment, or submit claims, how do we stop spam, scams, fake reviews, or forbidden content?"* / *"Jika user bebas daftar/posting/beri reputasi, apa aturan moderasi, anti-spam, dan konten terlarang (termasuk area abu-abu)?"* | P0 Moderation requirements (`MD-*`), rate limits, banned list, auto-hide threshold | Not applicable (closed internal tool) · Pre-publish admin review for high-visibility items + report/auto-hide (e.g., 3 reports) · Daily posting limits + proof required for claims · Automated moderation + human appeal |
| **D9** | External Platforms & Manual-First Fallback | *"Which third-party platforms/APIs are involved, and can any heavy automation be semi-manual in MVP?"* / *"Integrasi pihak ketiga apa yang dipakai (IG, WA, QRIS/Payment, Email, AI), dan apakah ada yang lebih aman semi-manual dulu di MVP?"* | Verified Platform Limits section, manual-first MVP trade-off, failure fallback table | Self-contained in v1 · Semi-manual MVP (ready-to-post pack / manual proof check) → API automation in Phase 2 · Full API integration in v1 with retry queue & idempotency · Auth-only external provider (Google OAuth) |
| **D7** | Edge Cases, Conflicts & Data Invariants | *"What happens on tricky cases: edits after approval, double clicks/webhooks, deleting referenced items, or expired listings/payments?"* / *"Bagaimana aturan untuk kasus rawan: edit setelah disetujui, klik ganda, hapus akun/data yang sudah dipakai transaksi, atau data kedaluwarsa?"* | Edge-case matrix, snapshot/re-review rules, soft-delete, integer/decimal precision | Re-review on critical edits + immutable historical IDs/snapshots · Optimistic locking / TTL reservation + auto-expiry · Soft-delete + cascade hide contact info · Strict idempotency keys on payments/posts |
| **D8 / D11** | Legal/Brand Risks & Cold-Start Supply | *"Any legal/brand/affiliation sensitivities (privacy/UU PDP, campus/brand name, digital balance rules)—and how will you avoid launching to an empty screen?"* / *"Adakah risiko hukum/afiliasi merek (privasi/UU PDP, penggunaan nama kampus/brand, aturan saldo)—dan bagaimana rencana isi awal agar tidak sepi saat rilis?"* | Risks & Legal disclaimer section, cold-start launch plan, empty-state UX | Pre-seed 20–50 real listings/items before public launch · Guided onboarding + sample/demo data · Clear independent/non-affiliated disclaimer + privacy/ToS pages · Standard internal privacy only |

---

### Round 4 — Architecture, UI Direction & Launch Readiness (Dimensions 10, 11 & 12)
*Goal: Lock tech stack, mobile/desktop UX, hosting/backup budget, measurable KPIs, and human launch criteria.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D11** | Starting Point & Tech Stack | *"Starting from scratch, template, or existing repo? Any preferred stack or let the agent recommend?"* / *"Mulai dari nol, template, atau repo eksisting? Ada preferensi tech stack atau serahkan ke rekomendasi?"* | Tech stack table, `CONTRACTS.md` target, repo boundary | Agent recommends best fit · Next.js + TypeScript + Postgres/Supabase + Tailwind · Vite/React SPA + lightweight API (Hono/FastAPI/Bun) · Mobile (React Native/Flutter) or Desktop (Tauri) |
| **D10** | Primary Device, UI Archetype & Speed | *"Mobile-first (`360px`) or desktop-first? What layout archetype fits best?"* / *"Utamakan HP dulu (`360px`) atau desktop dulu? Arketipe tampilannya seperti apa?"* | Screen inventory, mobile/desktop NFRs, image compression, OG share previews | Mobile-first thumb-friendly (< 2 min input, 360px full support) · Desktop-first dense dashboard (responsive mobile) · Hybrid public catalog/feed + admin panel · Minimalist utility tool |
| **D11** | Hosting, Budget & Backup Readiness | *"What is your hosting budget tier, backup expectation, and solo-dev fallback if schedule slips?"* / *"Target hosting/budget, aturan backup data, dan bagian mana yang boleh digeser jika jadwal mepet?"* | Deployment topology, daily backup + restore test NFR, schedule cut plan | Free/Hobby tier (Vercel + Supabase/Neon/Firebase) + daily backup · Self-hosted VPS / Docker · Managed cloud production |
| **D12** | Launch KPIs & Verification Bar | *"What 1–2 numbers prove v1 actually works in the first 30 days, and how strict should build verification be?"* / *"1–2 angka apa yang membuktikan v1 benar-benar hidup di 30 hari pertama, dan seberapa ketat standar verifikasi sebelum rilis?"* | Measurable Success KPIs (North Star + 30-day targets), Launch Checklist (`Siap diluncurkan jika`), Phase Verification Gates | North Star activity metric (e.g., % listings getting responses in 48h) + build/typecheck + manual launch checklist · Unit/integration tests on business/AuthZ rules + seed script · Full E2E critical flow tests |

---

## Part B: Domain-Specific Expansion Packs

Pick 1–2 matching packs and weave their sharpest probes into Rounds 2–3.

### 1. SaaS / Analytics Dashboard
- **KPI Formulas:** Exact calculation rules (gross vs net, timezone cutoff, excluded statuses like `cancelled`/`refunded`).
- **Filtering & Export:** URL-persisted filters, date presets, CSV/PDF export limits.
- **Data Freshness & Tiers:** Real-time vs scheduled aggregation; plan/seat limits and renewal grace period.

### 2. E-Commerce / POS / Booking
- **Stock/Slot Concurrency:** Reserve on checkout (with TTL) vs deduct on payment confirmation.
- **Historical Snapshots:** Freeze `product_name`, `sku`, and `unit_price` on line items at order time.
- **Payment & Receipt Flow:** Gateway webhook (QRIS/Midtrans/Stripe) vs manual transfer proof + expiry; thermal print vs WhatsApp/PDF receipt.

### 3. Marketplace / Forum / Community (e.g., Campus Classifieds, Menfess, Multi-Sided)
- **Trust & Verification:** Open signup vs verified domain badge (e.g., `*.ac.id` exact subdomain check preventing `domain.ac.id.evil.com`), display name vs traceable profile history.
- **Listing Lifecycle & Anti-Stale:** Auto-expiry (e.g., 60 days) + renewal, mark-as-sold behavior (close comments, remove from search, remove from Featured), permanent shareable Listing IDs (`LU-1024`) + WhatsApp/OG link previews.
- **Moderation & Anti-Gaming:** Report threshold auto-hide (e.g., 3 unique reporters), daily post cap, banned-item & gray-area policy, anti-collusion rules on reputation/reviews (e.g., proof required + max 1 point per buyer-seller pair per 30 days + proof auto-deletion).
- **Cold-Start Supply:** Pre-launch seeding plan (e.g., 30 real listings before public opening) and empty-search fallback (e.g., prompt to post a *"Wanted / Dicari"* listing).

### 4. Internal Ops / Workflow / B2B Approval
- **Approval Hierarchy & Delegation:** Single vs multi-step sequential approval; backup approver when someone is away.
- **Immutable Audit Trail:** Log `actor_id`, `timestamp`, `before_json`, `after_json`, and `reason` on critical mutations.
- **SLAs & Attachments:** SLA targets, allowed MIME types, max file size, versioning/addendum rules.

### 5. AI-Powered App / Agent / RAG
- **I/O & Latency:** Streaming text vs structured JSON vs async background job; human-in-the-loop edit/approval before DB commit.
- **Cost, Quotas & Guardrails:** Daily token/request cap per user, model fallback chain, PII redaction & prompt-injection boundaries.
- **Evaluation:** Grounding/citation checks and explicit fallback when confidence is low or API fails.

### 6. Mobile / Offline-First / Field App
- **Offline Sync & Conflicts:** Read-only cache vs offline write queue with conflict rule (server-wins / client-wins / merge).
- **Device & Store Constraints:** Camera/GPS/Bluetooth/push permissions, EXIF GPS stripping on uploads, PWA vs App Store/Play Store review rules.

---

## Part C: 15 Blind-Spot Stress-Test Probes (Active Users & Deep Audit)

Scan any detailed user spec against these 15 traps and probe ONLY the missing or ambiguous ones:

1. **The Snapshot & Permanent ID Trap:** If a price, user name, or listing changes/expires tomorrow, do past orders, invoices, or reputation links stay intact and traceable?
2. **The Double-Submit / Idempotency Trap:** What stops duplicate orders, double token top-ups, or double external posts if a user clicks twice or a webhook retries?
3. **The Post-Approval Edit Trap:** If a user edits a listing/submission *after* admin approval (e.g., swapping a clean item for a banned one on a Featured slot), does it re-enter review?
4. **The Orphan / Account-Delete Trap:** When a user deletes their account or a parent item referenced in history, is contact info hidden while historical integrity/reputation remains safe?
5. **The Abandoned State & Expiry Trap:** What cleans up stuck states (`pending_payment`, `featured_pin_30d`, `listing_60d`, `proof_retention_30d`) automatically?
6. **The Cross-Tenant & Domain-Spoof Trap:** Is AuthZ enforced server-side at the row level (not just UI hiding), and are email-domain checks safe against spoofed subdomains (e.g., `unair.ac.id.evil.com`)?
7. **The Decimal Money / Token & Timezone Trap:** Are currency/fractional tokens (e.g., `1.1 token`) stored in exact integer minor units (`11` tenths / `BIGINT` IDR) without float drift, and timestamps in UTC?
8. **The Anti-Abuse & Collusion Trap:** What stops spam floods (daily post limits), fake reputation farming (pair cooldowns + proof), or mass-report brigading (unique reporter count)?
9. **The Platform Hard-Limit Trap:** Have external API constraints (e.g., Instagram 50/day cap, JPEG-only, uneditable captions, 60-day token refresh; WhatsApp template limits) been checked and designed around?
10. **The Partial Failure Trap:** If DB write succeeds but notification/external post fails, does it queue cleanly for retry without losing data or creating duplicates?
11. **The Cold-Start / Empty-Screen Trap:** What real seed content, default admin/config, or onboarding flow ensures Day-1 visitors don't bounce from an empty app?
12. **The Upload Privacy & Safety Trap:** Are uploads validated by MIME/size AND stripped of EXIF GPS metadata, with sensitive proofs kept private and auto-purged after retention?
13. **The Bus-Factor & Moderation Queue Trap:** If a solo dev/admin is busy (e.g., exams/vacation) or reports spike, is there a backup moderator, manual fallback, and scope cut plan?
14. **The Legal, Brand & Monetization Trust Trap:** Are privacy laws (e.g., UU PDP / GDPR), non-affiliation disclaimers, banned-content gray areas, and honest pricing/token UX addressed before launch?
15. **The Human Launch-Readiness Trap:** Beyond *"code builds"*, what concrete 6–10 real-world checks must pass before opening the app to real users?
