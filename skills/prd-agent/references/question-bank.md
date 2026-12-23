# PRD-Agent Question Bank & Blind-Spot Engine (v1.2)

> On-demand reference for `prd-agent`. Use this bank to compose sharp, domain-specific multiple-choice rounds (`3–4` questions per round) and eliminate product, policy, cost/ToS, provider-footgun, and engineering blind spots across all 12 dimensions.

---

## How to Use This Bank
1. **Use plain, domain-specific language.** Say *"lapak / pesanan / siswa"* instead of *"primary business entity"*.
2. **Always lead with `(Recommended)`** on the pragmatic best default for passive users, and make every option a genuine trade-off.
3. **Skip what is already answered** by the prompt or existing repo; replace skipped slots with **Part B (Domain Packs)** or **Part C (18 Blind-Spot Stress Tests)**.
4. **Respect solo/small-team reality:** Support both fixed-deadline and stage-based (*no deadline*) modes; actively offer **manual-first / concierge MVP** options over heavy Day-1 automation.

---

## Part A: Core 12-Dimension Question Bank (By Round)

### Round 1 — Problem, Benchmarks, Team/Pace & MVP Scope (Dimensions 1 & 3)
*Goal: Anchor real user pain, competitor differentiation, team/pace reality, and a hard v1 boundary.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D1** | Current Workaround & Pain | *"How do users solve this today, and what hurts most?"* / *"Saat ini masalah ini diselesaikan pakai apa, dan bagian mana yang paling bikin repot?"* | Problem statement, value prop, early user validation plan | Manual spreadsheet/Excel · Chat group / WhatsApp / Story · Menfess / social accounts · Existing paid tool (costly/complex) · Brand-new workflow |
| **D1** | Competitor / Reference Benchmark | *"Are there existing apps/services you want to borrow from—and what will you do differently?"* / *"Ada aplikasi/layanan rujukan yang ingin ditiru sebagian—dan apa pembeda utamanya?"* | Reference table (`Borrow vs Differentiate`), pricing anchor | Mention 1–2 direct references + core differentiator · Inspired by category leader · Internal tool replacing manual SOP (no public competitor) |
| **D3** | Team Size, Pace & First-Win | *"What is your team size, build pace (fixed deadline vs stage-by-stage), and the single First-Win action that MUST work first?"* / *"Tim berapa orang, ritme pengerjaan (tenggat tetap atau tanpa tenggat per tahap), dan 1 aksi pertama yang wajib langsung berhasil?"* | Stage/milestone plan, *never-shipping risk* (if no deadline), Phase 1 slice | Solo dev — stage-by-stage (no strict deadline) · Solo dev — strict 2–4 week MVP · Small team (2–3 devs, 4–8 weeks) + specific First-Win action |
| **D3** | Strict MVP v1 vs Out-of-Scope | *"Which core modules MUST ship in v1, and what should we deliberately defer to Phase 2/3?"* / *"Modul apa yang wajib masuk MVP v1, dan mana yang sengaja ditunda ke Fase 2/3?"* | Hard MVP boundary, Out-of-Scope list, prevents scope bloat | Multi-select 4–6 domain-specific modules (tag top 3 as essential P0 core) |

*(Include an intensity selector in Round 1 only if unclear: `Standard 3–4 rounds (Recommended)` / `Quick 1–2 rounds` / `Deep Audit 4–5 rounds`.)*

---

### Round 2 — Users, Principles, Business Rules & Flows (Dimensions 2, 4, 5 & 6)
*Goal: Lock roles, product principles, monetization/business rules, data ingestion, and core status lifecycles.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD | Concrete Option Patterns |
|---|---|---|---|---|
| **D4** | Actors, Scale & Trust Tier | *"Who can sign up and what roles/trust tiers exist?"* / *"Siapa saja yang boleh daftar/pakai, dan apakah ada pembagian peran atau verifikasi khusus?"* | Personas + scenarios, tenancy model, AuthZ matrix, verification badges | Solo / personal · Internal team (Admin + Staff) · Open registration + Verified badge (e.g., campus/org email) · Multi-tenant SaaS workspaces · Public browse + member actions + Admin |
| **D2** | Product Principles & Monetization | *"Is this free, paid from Day 1, or free-at-launch then paid once proven? Any non-negotiable product principles?"* / *"Modelnya gratis penuh, berbayar langsung, atau gratis saat peluncuran lalu berbayar setelah ramai? Ada prinsip produk yang tidak boleh dilanggar?"* | Product Principles section, numbered rules (`F1..`, `T1..`), Phase 3 graduation trigger, unit economics | Free forever / internal tool · Free core + paid boost/featured (free at launch → paid via token/subscription once proven) · Paid SaaS tiers from Day 1 · Transaction fee / commission |
| **D6** | Data Ingestion, Media & Permanent IDs | *"How does data enter (forms, photos/files, CSV, API), and do records need human-friendly permanent IDs (e.g., `LU-1001`)?"* / *"Bagaimana data masuk (formulir, foto/file dari HP, CSV, API), dan apakah butuh kode/ID permanen yang mudah dibagikan?"* | Input UX, media upload pipeline need, shareable OG preview, permanent ID invariant | Mobile-first form + photo upload · Form only (no heavy media) · Manual + CSV/Excel import · External API / webhook / AI extraction |
| **D7** | Core Entity Lifecycle | *"Does your main record go through a multi-step status flow (e.g., In Review → Active → Reserved → Sold/Expired)?"* / *"Apakah entitas utamanya punya alur status bertahap (mis. Ditinjau → Aktif → Dipesan → Terjual/Berakhir)?"* | State machine table, timestamp-computed expiry rule, role gates | Simple CRUD · Linear workflow (3–5 states) · Review/approval queue + auto-expiry · Booking/order lifecycle with cancellations |

---

### Round 3 — Policy, Platform & Engineering Blind-Spot Stress Test (Dimensions 7, 8, 9 & 11)
*Goal: Catch abuse, legal/brand landmines, external API quirks, bug-prone rules, and cold-start failure BEFORE coding starts.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in PRD & Tech Design | Concrete Option Patterns |
|---|---|---|---|---|
| **D8** | Moderation, Anti-Abuse & Policy Lines | *"If users can register, post, comment, or submit claims, how do we stop spam, scams, fake reviews, or forbidden content?"* / *"Jika user bebas daftar/posting/beri reputasi, apa aturan moderasi, anti-spam, dan konten terlarang (termasuk area abu-abu)?"* | P0 Moderation requirements (`MD-*`), daily caps, banned/gray-area policy, auto-hide threshold | Not applicable (closed internal tool) · Pre-publish admin review for high-visibility items + report/auto-hide (e.g., 3 unresolved reports) · Daily posting limits + proof required for claims · Automated moderation + appeal |
| **D9** | External Platforms & Manual-First Fallback | *"Which third-party platforms/APIs are involved, and can any heavy automation be semi-manual in MVP?"* / *"Integrasi pihak ketiga apa yang dipakai (IG, WA, QRIS/Payment, Email, AI), dan apakah ada yang lebih aman semi-manual dulu di MVP?"* | Verified Platform Limits section, manual-first MVP trade-off, failure fallback table | Self-contained in v1 · Semi-manual MVP (ready-to-post pack / manual proof check) → API automation in Phase 2 · Full API integration in v1 with retry queue & idempotency · Auth-only external provider (Google OAuth) |
| **D7** | Bug-Prone Edge Cases & Account Deletion | *"What happens on tricky cases: editing after approval, concurrent quota requests, deleting an account that gave reviews/orders, or expired records?"* / *"Bagaimana aturan kasus rawan: edit setelah disetujui, 2 permintaan bersamaan menembus kuota, hapus akun yang pernah memberi reputasi/transaksi, atau data kedaluwarsa?"* | `Bug-Prone Rules` enforcement table, locked transaction rules, account anonymization vs hard delete | Re-review on edit (keep original expiry) + anonymize deleted accounts to preserve history · Optimistic lock / TTL reservation + auto-expiry · Soft-delete + block delete if referenced · Strict idempotency keys |
| **D8 / D11** | Legal/Brand Risks & Cold-Start Supply | *"Any legal/brand/affiliation sensitivities (UU PDP/GDPR, campus/brand name, digital balance rules)—and how will you avoid launching empty?"* / *"Adakah risiko hukum/afiliasi merek (privasi/UU PDP, nama kampus/brand, aturan saldo)—dan bagaimana rencana isi awal agar tidak sepi saat rilis?"* | Risks & Legal disclaimer section, cold-start launch plan, empty-state UX | Pre-seed 20–50 real listings/items before public launch · Guided onboarding + sample/demo data · Clear independent/non-affiliated disclaimer + privacy/ToS pages · Internal privacy only |

---

### Round 4 — Tech Stack, Hosting/ToS/Cost & Verification Bar (Dimensions 10, 11 & 12)
*Goal: Lock technical choices (Locked vs Replaceable), uncover free-tier/ToS/media traps, list human prerequisites, and define high-impact tests.*

| Dim | Focus | Sample Question (EN / ID) | What It Unlocks in Tech Design & Roadmap | Concrete Option Patterns |
|---|---|---|---|---|
| **D11** | Starting Point & Tech Stack (Locked vs Flexible) | *"Starting from scratch, template, or existing repo? Which stack pieces are already locked, and which can I propose?"* / *"Mulai dari nol, template, atau repo eksisting? Bagian tech stack mana yang sudah pasti kamu pilih, dan mana yang boleh aku usulkan?"* | `Locked` vs `Replaceable Complements` tables, provider footgun audit | Agent recommends full stack · Next.js + TypeScript + Neon/Supabase Postgres + Tailwind · Vite/React SPA + Hono/FastAPI/Bun · Mobile (React Native/Flutter) or Desktop (Tauri) |
| **D10** | Primary Device, UI Archetype & Media Heavy? | *"Mobile-first (`360px`) or desktop-first? Will users upload photos/files directly from phones?"* / *"Utamakan HP dulu (`360px`) atau desktop dulu? Apakah user akan mengunggah foto/file langsung dari kamera HP?"* | Viewport/speed NFRs, client+server compression & EXIF pipeline, egress caching | Mobile-first `360px` + auto-compressed phone photos · Mobile-first `360px` (text/light data) · Desktop-first dense dashboard (responsive mobile) · Hybrid public catalog + admin panel |
| **D11** | Hosting Tier, Commercial ToS & Backup | *"Will you launch on free tiers first? If monetizing later, should we calculate paid infra break-even & backup gaps now?"* / *"Mau mulai dari paket gratis dulu? Jika nanti berbayar, perlu sekalian hitung jebakan ToS komersial, batas kuota/egress, break-even biaya, dan strategi backup?"* | Free-tier limits, ToS commercial upgrade trigger, break-even table, nightly encrypted backup plan | Free tier for MVP + audit ToS/egress/backup + paid break-even math · Self-hosted VPS / Docker · Managed paid cloud from Day 1 |
| **D12** | Launch KPIs & High-Impact Tests | *"What 1–2 numbers prove v1 is alive in 30 days, and which security/concurrency failures MUST have automated tests?"* / *"1–2 angka apa yang membuktikan v1 hidup dalam 30 hari, dan skenario keamanan/konkurensi apa yang WAJIB punya tes otomatis?"* | North Star KPI, Launch Checklist, 5–8 High-Impact Automated Tests + isolated test branch/seed | North Star metric + automated AuthZ/quota/abuse tests + 1 mobile `360px` E2E flow · Full unit/integration + E2E suite · Build/typecheck + manual launch checklist (Quick mode) |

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
- **Trust & Verification:** Open signup vs verified domain badge (`@([a-z0-9-]+\.)*domain$` exact regex preventing spoofed suffixes; disable unverified password signup!), display name vs traceable profile history.
- **Listing Lifecycle & Anti-Stale:** Timestamp-computed expiry (e.g., 60 days) + renewal, mark-as-sold behavior (close comments in same DB transaction, remove from search & Featured), permanent non-reused IDs (`LU-1001`) + WhatsApp/OG link previews.
- **Moderation & Anti-Gaming:** Auto-hide counting **only unresolved reports** (so admin-restored posts don't re-hide), daily post cap, banned & gray-area policy, anti-collusion reputation rules (proof required + max 1 point per pair/30 days + proof auto-purge).
- **Cold-Start Supply:** Pre-launch seeding plan (e.g., 30 real listings before public opening) and empty-search fallback (prompt to post *"Wanted / Dicari"*).

### 4. Internal Ops / Workflow / B2B Approval
- **Approval Hierarchy & Delegation:** Single vs multi-step sequential approval; backup approver when unavailable.
- **Immutable Audit Trail:** Log `actor_id`, `action`, `target`, `timestamp`, and `reason` on critical mutations (`catatan_admin`).
- **SLAs & Attachments:** SLA targets, allowed MIME types, max file size, versioning/addendum rules.

### 5. AI-Powered App / Agent / RAG
- **I/O & Latency:** Streaming text vs structured JSON vs async background job; human-in-the-loop edit/approval before DB commit.
- **Cost, Quotas & Guardrails:** Daily token/request cap per user, model fallback chain, PII redaction & prompt-injection boundaries.
- **Evaluation:** Grounding/citation checks and explicit fallback when confidence is low or API fails.

### 6. Mobile / Offline-First / Field App
- **Offline Sync & Conflicts:** Read-only cache vs offline write queue with conflict rule (server-wins / client-wins / merge).
- **Device & Store Constraints:** Camera/GPS/Bluetooth/push permissions, EXIF GPS stripping, PWA vs App Store/Play Store review rules.

---

## Part C: 18 Blind-Spot Stress-Test Probes (Active Users & Deep Audit)

Scan any detailed user spec against these 18 traps and probe ONLY the missing or ambiguous ones:

1. **The Snapshot & Permanent ID Trap:** If a price, user name, or listing changes/expires tomorrow, do past orders, invoices, or reputation links stay intact and traceable?
2. **The Double-Submit / Concurrent Quota Trap:** What stops 2 simultaneous requests from exceeding a "1 active Featured" or "5 posts/day" limit or crediting a webhook twice (locked row transaction + DB unique constraint)?
3. **The Post-Approval Edit Trap:** If a user edits a listing/submission *after* approval, does it re-enter review **without** extending the original pin/expiry date?
4. **The Account-Deletion Integrity Trap:** When a user deletes their account, how do we wipe PII/contact/photos while keeping anonymized rows so past reviews/orders/reputation they gave others don't break?
5. **The Fragile-Cron Expiry Trap:** Are expiries (30-day pin, 60-day listing, TTL hold) computed **on read from timestamps** rather than relying solely on a cron job that might silently fail?
6. **The Auto-Hide Restore Loop Trap:** If 3 reports auto-hide content and an admin restores it, do we count only **unresolved** reports so it doesn't immediately re-hide?
7. **The Cross-Tenant & Domain-Spoof Trap:** Is AuthZ enforced server-side in one centralized layer, and are verified email domain regexes anchored to reject `evil-unair.ac.id` or `unair.ac.id.evil.com`?
8. **The Decimal Money / Token & Timezone Trap:** Are currency/fractional tokens (e.g., `1.1 token`) stored as exact integers (`11` tenths / `BIGINT` IDR) with zero float drift, and daily quotas evaluated in the right local timezone (e.g., `WIB`)?
9. **The Anti-Abuse & Collusion Trap:** What stops spam floods (daily limits), fake reputation farming (pair cooldown + proof + admin review), or mass-report brigading (unique reporters)?
10. **The Platform Hard-Limit Trap:** Have external API constraints (e.g., Instagram 50/day cap, JPEG-only, uneditable captions, 60-day token refresh; WhatsApp template limits) been checked against official docs?
11. **The Partial Failure Trap:** If DB write succeeds but notification/external post fails, does it queue cleanly for retry without losing data or creating duplicates?
12. **The Cold-Start / Empty-Screen Trap:** What real seed content, default config, or onboarding ensures Day-1 visitors don't bounce from an empty app?
13. **The Bus-Factor & No-Deadline Trap:** If a solo dev/admin is busy (or has no fixed deadline), is there a backup moderator, manual fallback, cut plan, and milestone discipline to prevent never shipping?
14. **The Legal, Brand & Monetization Trust Trap:** Are privacy laws (UU PDP / GDPR), non-affiliation disclaimers, banned/gray-area lines, and transparent pricing/token UX addressed before launch?
15. **The Human Launch-Readiness & Prereqs Trap:** Beyond *"code builds"*, what real-world accounts/keys/regions must the human prepare (`Yang Perlu Kamu Siapkan`) and what 6–10 live checks define launch readiness?
16. **The Provider Default Footgun & Commercial ToS Trap:** Does the chosen Auth/DB/Hosting provider have dangerous defaults (e.g., unverified email+password signup enabled, irreversible region, 6-hour-only free PITR backup, low monthly egress hard-cutoff, or **free-tier ToS banning commercial monetization** like Vercel Hobby)?
17. **The Media, Payload & Egress Trap:** Will 4–8 MB phone photos hit serverless body limits (e.g., `4.5 MB`), fail on iPhone HEIC, leak EXIF GPS metadata, or blow through DB/storage egress without client+server compression and CDN caching?
18. **The Server-Built Link, Cache Leak & Admin-Grant Trap:** Are external contact links (WA/IG) validated and built server-side (preventing arbitrary URL/phishing injection), private fields excluded from shared CDN caches, and admin privileges restricted strictly to direct DB assignment?
