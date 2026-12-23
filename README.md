<div align="center">

# PRD-Agent

### Interactive, gap-eliminating PRD discovery skill that interviews passive and active builders in adaptive rounds and outputs a human-readable, execution-ready Agent Handoff Pack.

**1 core skill · 3 modular references · 12-dimension coverage · 6 domain packs · 15 blind-spot stress tests · zero runtime dependencies**

[![Antigravity Skill](https://img.shields.io/badge/Antigravity-Skill-2563EB?style=flat-square&logo=google)](skills/prd-agent/SKILL.md)
[![Agent Skills Standard](https://img.shields.io/badge/Agent_Skills-Cross--Agent-0F172A?style=flat-square)](skills/prd-agent/SKILL.md)
[![Version](https://img.shields.io/badge/Version-1.1.0-6366F1?style=flat-square)](plugin.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](LICENSE)

**[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)**

<code>git clone https://github.com/Asharuu/PRD-Agent.git ~/.gemini/config/plugins/prd-agent</code>

</div>

---

<a id="english"></a>
## English

**[Components](#en-components) · [How It Works](#en-workflow) · [Layout](#en-layout) · [Installation](#en-install) · [Usage](#en-usage) · [Updating](#en-update) · [FAQ](#en-faq)**

<a id="en-components"></a>
### Components

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **`prd-agent`** *(core skill)* | [SKILL.md](skills/prd-agent/SKILL.md) | Adaptive interview engine, Greenfield/Brownfield detection, manual-first scope pushback, plain-language + contract audience split, alignment gate, and self-audit checklist |
| **Question Bank** | [question-bank.md](skills/prd-agent/references/question-bank.md) | 12-dimension round taxonomy, 6 domain expansion packs (SaaS, E-Commerce/POS, Marketplace/Community, Internal Ops, AI, Mobile/Offline), and 15 blind-spot probes |
| **PRD Blueprint** | [prd-template.md](skills/prd-agent/references/prd-template.md) | 15-section plain-language `PRD.md` template: competitor benchmarks, product principles, numbered business rules, AuthZ matrix, state machines, moderation/anti-abuse, verified platform limits, inline `[Proposed]`/`[Usulan]` markers, open decisions with deadlines, and launch checklist |
| **Handoff Pack Blueprint** | [handoff-pack-template.md](skills/prd-agent/references/handoff-pack-template.md) | Milestone & cut plan + data-driven graduation gates + vertical-slice `ROADMAP_TASKS.md` (`blockedBy` DAG + kickoff prompt) and technical `CONTRACTS.md` (API/action, DB/ER, and `.env` contracts) |

<a id="en-workflow"></a>
### How It Works

1. **Intake & Codebase Scan:** Checks whether the workspace is **Greenfield** (new project) or **Brownfield** (existing repo) so it never asks questions already answered by existing code.
2. **Archetype & Mode Selection:**
   - **Passive / brief idea** (1–3 sentences) → starts at Round 1 with concrete multiple-choice options and pragmatic `(Recommended)` defaults.
   - **Active / detailed brief or BRD** → skips answered basics and focuses on **blind-spot stress tests** (state transitions, concurrency, AuthZ isolation, fallbacks, invariants).
   - **3 Intensity Modes:** `Quick` (1–2 rounds), `Standard` *(default, 3–4 rounds)*, and `Deep Audit` (4–5 rounds).
3. **Interactive Rounds (`3–4` questions/round):** Uses interactive multiple-choice cards (`ask_question` when available, clean numbered fallback otherwise) with progress tracking and active scope pushback when v1 gets overloaded.
4. **Pre-PRD Alignment Gate:** Presents locked scope, key decisions, and an explicit **Assumptions Register** for any skipped items before writing files.
5. **Execution-Ready Handoff Pack (`docs/prd/`):**
   - `docs/prd/PRD.md` — Plain-language 15-section specification readable by non-technical stakeholders (with inline `[Proposed]`/`[Usulan]` tags, open decisions with deadlines, and a human launch readiness checklist).
   - `docs/prd/ROADMAP_TASKS.md` — Milestone/cut plan, data-driven phase graduation gates, vertical-slice Task DAG (`blockedBy`), verification gates, and a copy-pasteable kickoff prompt for the main coding agent.
   - `docs/prd/CONTRACTS.md` — Concrete API/action shapes, AuthZ guards, DB/ER constraints/indexes, upload safety rules, and `.env.example` contract (keeping heavy schemas out of `PRD.md`).

<a id="en-layout"></a>
### Repository Layout

```text
PRD-Agent/
├── .gitignore
├── LICENSE
├── plugin.json
├── README.md
└── skills/
    └── prd-agent/
        ├── SKILL.md
        └── references/
            ├── handoff-pack-template.md
            ├── prd-template.md
            └── question-bank.md
```

<a id="en-install"></a>
### Download & Installation

#### Option A — Antigravity Plugin (Recommended, easy `git pull` updates)
```powershell
# Windows PowerShell
git clone https://github.com/Asharuu/PRD-Agent.git "$env:USERPROFILE\.gemini\config\plugins\prd-agent"
```
```bash
# macOS / Linux
git clone https://github.com/Asharuu/PRD-Agent.git ~/.gemini/config/plugins/prd-agent
```

#### Option B — Global Skill Only (Antigravity)
```powershell
# Windows PowerShell
git clone https://github.com/Asharuu/PRD-Agent.git "$env:TEMP\prd-agent"
Copy-Item -Recurse -Force "$env:TEMP\prd-agent\skills\prd-agent" "$env:USERPROFILE\.gemini\config\skills\prd-agent"
```
```bash
# macOS / Linux
git clone https://github.com/Asharuu/PRD-Agent.git /tmp/prd-agent
cp -r /tmp/prd-agent/skills/prd-agent ~/.gemini/config/skills/
```

#### Option C — Codex CLI, Claude Code & Other Agent Skills Clients
`skills/prd-agent/` follows the portable `SKILL.md` + `references/` layout and works across Codex CLI (`~/.agents/skills/` or `~/.codex/skills/`), Claude Code (`~/.claude/skills/`), and project-scoped `.agents/skills/`:
```powershell
# Windows PowerShell (Codex CLI & Universal ~/.agents/skills)
git clone https://github.com/Asharuu/PRD-Agent.git "$env:TEMP\prd-agent"
Copy-Item -Recurse -Force "$env:TEMP\prd-agent\skills\prd-agent" "$env:USERPROFILE\.agents\skills\prd-agent"
Copy-Item -Recurse -Force "$env:TEMP\prd-agent\skills\prd-agent" "$env:USERPROFILE\.codex\skills\prd-agent"
```
```bash
# macOS / Linux (Codex CLI / Universal ~/.agents/skills / Claude Code)
git clone https://github.com/Asharuu/PRD-Agent.git /tmp/prd-agent
mkdir -p ~/.agents/skills ~/.codex/skills
cp -r /tmp/prd-agent/skills/prd-agent ~/.agents/skills/
cp -r /tmp/prd-agent/skills/prd-agent ~/.codex/skills/
# Optional: Claude Code
# mkdir -p ~/.claude/skills && cp -r /tmp/prd-agent/skills/prd-agent ~/.claude/skills/
```

> Open a new session after installing so the agent reloads its skill registry.

<a id="en-usage"></a>
### How to Use

#### 1. Passive / Brief Idea (Guided Discovery)
```text
Use prd-agent. I want to build a web app with a sales and inventory dashboard for my small retail shop.
```
Expected behavior: Scans workspace, launches Round 1 with 3–4 concrete multiple-choice questions + `(Recommended)` defaults, walks through up to 4 rounds, confirms assumptions, and writes `docs/prd/PRD.md`, `docs/prd/ROADMAP_TASKS.md`, and `docs/prd/CONTRACTS.md`.

#### 2. Active / Detailed Spec (Blind-Spot Stress Test)
```text
Spawn prd-agent in Deep Audit mode. Here is my draft spec for a multi-tenant B2B tender portal: [paste spec]. Find every gap before we write code.
```
Expected behavior: Summarizes locked requirements, skips already-answered basics, fires targeted blind-spot probes (state machines, bid lock/addendum rules, tenant RLS, audit logs, upload validation), and outputs the full Handoff Pack.

#### 3. Brownfield Feature Addition
```text
Use prd-agent to plan a subscription billing and webhook module on top of this existing repository.
```
Expected behavior: Reads existing manifests/schema first, locks the existing stack and auth foundation, interviews only on new billing flows/webhooks/idempotency/edge cases, and scopes tasks cleanly around existing code.

<a id="en-update"></a>
### Updating & Uninstalling

```powershell
# Update (Plugin install — Windows PowerShell)
git -C "$env:USERPROFILE\.gemini\config\plugins\prd-agent" pull

# Uninstall (Global skill or plugin)
Remove-Item -Recurse -Force "$env:USERPROFILE\.gemini\config\skills\prd-agent"
```
```bash
# Update (Plugin install — macOS / Linux)
git -C ~/.gemini/config/plugins/prd-agent pull

# Uninstall
rm -rf ~/.gemini/config/skills/prd-agent
```

<a id="en-faq"></a>
### FAQ

**Does `prd-agent` write application code?**
No. It enforces a strict spec-first boundary and stops after producing and auditing the Handoff Pack (`docs/prd/*`). You then pass the kickoff prompt in `ROADMAP_TASKS.md` to your main coding agent.

**What if I am in a hurry and do not want 4 rounds of questions?**
Pick `Quick` mode (1–2 rounds) or reply *"auto-recommend the rest"* at any round. Inferred decisions are logged transparently in Section 11 (`Assumptions, Risks & Open Decisions Register`) so nothing stays hidden.

**Can I use `prd-agent` with Codex CLI, Claude Code, Cursor, or other AI coding agents?**
Yes. The skill uses standard YAML frontmatter (`SKILL.md`) plus plain Markdown files in `references/` with zero runtime scripts or vendor-locked dependencies. Copy `skills/prd-agent/` into your agent's skill directory (`~/.agents/skills/`, `~/.codex/skills/`, `~/.claude/skills/`, or `<repo>/.agents/skills/`).

**Does it work if my agent client does not support interactive `ask_question` cards?**
Yes. `SKILL.md` includes a structured numbered-card text fallback with `[Recommended]` markers and free-text override instructions.

---

<a id="bahasa-indonesia"></a>
## Bahasa Indonesia

**[Komponen](#id-components) · [Cara Kerja](#id-workflow) · [Struktur](#id-layout) · [Instalasi](#id-install) · [Cara Pemakaian](#id-usage) · [Update](#id-update) · [FAQ](#id-faq)**

<a id="id-components"></a>
### Komponen

| Komponen | Lokasi | Fungsi |
| :--- | :--- | :--- |
| **`prd-agent`** *(skill utama)* | [SKILL.md](skills/prd-agent/SKILL.md) | Mesin wawancara adaptif, deteksi Greenfield/Brownfield, *scope pushback* & opsi *manual-first*, pemisahan bahasa awam vs kontrak teknis, gerbang konfirmasi pra-PRD, dan audit mandiri |
| **Question Bank** | [question-bank.md](skills/prd-agent/references/question-bank.md) | Taksonomi wawancara 12 dimensi, 6 paket ekspansi domain (SaaS, E-Commerce/POS, Marketplace/Komunitas, Ops Internal, AI, Mobile/Offline), dan 15 probe uji celah |
| **Blueprint PRD** | [prd-template.md](skills/prd-agent/references/prd-template.md) | Template `PRD.md` 15 bagian ramah orang awam: rujukan kompetitor, prinsip produk, aturan bisnis bernomor, Matriks AuthZ, State Machine, moderasi/anti-spam, batasan platform terverifikasi, tanda `[Usulan]` inline, keputusan terbuka ber-tenggat, dan checklist siap rilis |
| **Blueprint Handoff Pack** | [handoff-pack-template.md](skills/prd-agent/references/handoff-pack-template.md) | Template `ROADMAP_TASKS.md` (jadwal mingguan + *cut plan* + syarat fase berbasis data + DAG `blockedBy` + *Kickoff Prompt*) dan `CONTRACTS.md` (kontrak API/action, DB/ER, dan `.env`) |

<a id="id-workflow"></a>
### Cara Kerja

1. **Intake & Scan Repo:** Mengecek apakah proyek bersifat **Greenfield** (mulai baru) atau **Brownfield** (repo sudah ada) agar tidak menanyakan hal yang sudah jelas di kode.
2. **Deteksi Tipe User & Mode Intensitas:**
   - **User pasif / ide singkat** (1–3 kalimat) → dipandu dari Ronde 1 lewat opsi pilihan ganda konkret dengan tag `(Recommended)`.
   - **User aktif / brief atau BRD panjang** → melewati pertanyaan dasar yang sudah terjawab dan langsung menembak **uji celah (*blind-spot stress test*)** pada state machine, konflik data, AuthZ, fallback layanan eksternal, dan data invariants.
   - **3 Mode Intensitas:** `Quick` (1–2 ronde), `Standard` *(default, 3–4 ronde)*, dan `Deep Audit` (4–5 ronde).
3. **Wawancara Bertahap (`3–4` pertanyaan/ronde):** Menggunakan kartu pilihan ganda interaktif (`ask_question` bila tersedia, atau kartu teks bernomor sebagai fallback) dengan penanda progres ronde dan peringatan aktif jika scope v1 terlalu bengkak.
4. **Gerbang Keselarasan Pra-PRD:** Menampilkan ringkasan scope terkunci, keputusan teknis, serta **Assumptions Register** untuk setiap poin yang dilewati sebelum menulis file akhir.
5. **Output Agent Handoff Pack (`docs/prd/`):**
   - `docs/prd/PRD.md` — Dokumen spesifikasi 15 bagian berbahasa lugas yang mudah dipahami orang awam (dilengkapi penanda `[Usulan]` inline, tabel keputusan terbuka ber-tenggat, dan checklist *Siap diluncurkan jika*).
   - `docs/prd/ROADMAP_TASKS.md` — Rencana mingguan + *cut plan*, syarat lanjut fase berbasis data (`Mulai jika`), fase *vertical slice* dengan dependensi `blockedBy`, gerbang verifikasi, dan *Kickoff Prompt* siap tempel untuk coding agent utama.
   - `docs/prd/CONTRACTS.md` — Kontrak endpoint/server action, guard AuthZ, skema DB/ER/index, keamanan upload, dan kontrak `.env.example` (dipisah agar `PRD.md` tetap bersih dibaca non-teknis).

<a id="id-layout"></a>
### Struktur Repositori

```text
PRD-Agent/
├── .gitignore
├── LICENSE
├── plugin.json
├── README.md
└── skills/
    └── prd-agent/
        ├── SKILL.md
        └── references/
            ├── handoff-pack-template.md
            ├── prd-template.md
            └── question-bank.md
```

<a id="id-install"></a>
### Download & Instalasi

#### Opsi A — Plugin Antigravity (Rekomendasi, mudah di-update via `git pull`)
```powershell
# Windows PowerShell
git clone https://github.com/Asharuu/PRD-Agent.git "$env:USERPROFILE\.gemini\config\plugins\prd-agent"
```
```bash
# macOS / Linux
git clone https://github.com/Asharuu/PRD-Agent.git ~/.gemini/config/plugins/prd-agent
```

#### Opsi B — Global Skill Saja (Antigravity)
```powershell
# Windows PowerShell
git clone https://github.com/Asharuu/PRD-Agent.git "$env:TEMP\prd-agent"
Copy-Item -Recurse -Force "$env:TEMP\prd-agent\skills\prd-agent" "$env:USERPROFILE\.gemini\config\skills\prd-agent"
```
```bash
# macOS / Linux
git clone https://github.com/Asharuu/PRD-Agent.git /tmp/prd-agent
cp -r /tmp/prd-agent/skills/prd-agent ~/.gemini/config/skills/
```

#### Opsi C — Codex CLI, Claude Code & Agent Lain (Cross-Agent)
Folder `skills/prd-agent/` mengikuti format standar `SKILL.md` + `references/` tanpa dependensi khusus, sehingga langsung bisa dipakai di Codex CLI (`~/.agents/skills/` atau `~/.codex/skills/`), Claude Code (`~/.claude/skills/`), maupun level proyek (`.agents/skills/`):
```powershell
# Windows PowerShell (Codex CLI & Universal ~/.agents/skills)
git clone https://github.com/Asharuu/PRD-Agent.git "$env:TEMP\prd-agent"
Copy-Item -Recurse -Force "$env:TEMP\prd-agent\skills\prd-agent" "$env:USERPROFILE\.agents\skills\prd-agent"
Copy-Item -Recurse -Force "$env:TEMP\prd-agent\skills\prd-agent" "$env:USERPROFILE\.codex\skills\prd-agent"
```
```bash
# macOS / Linux (Codex CLI / Universal ~/.agents/skills / Claude Code)
git clone https://github.com/Asharuu/PRD-Agent.git /tmp/prd-agent
mkdir -p ~/.agents/skills ~/.codex/skills
cp -r /tmp/prd-agent/skills/prd-agent ~/.agents/skills/
cp -r /tmp/prd-agent/skills/prd-agent ~/.codex/skills/
# Opsional: Claude Code
# mkdir -p ~/.claude/skills && cp -r /tmp/prd-agent/skills/prd-agent ~/.claude/skills/
```

> Buka sesi baru setelah instalasi agar daftar skill terbaca ulang oleh agent.

<a id="id-usage"></a>
### Cara Pemakaian

#### 1. Ide Singkat / User Pasif
```text
Pakai skill prd-agent. Aku mau bikin website yang ada dashboard penjualan dan stok untuk toko kecilku.
```
Hasil: Agent melakukan scan workspace, memulai Ronde 1 berisi 3–4 pertanyaan pilihan ganda konkret dengan `(Recommended)`, memandu hingga 4 ronde, meminta konfirmasi asumsi, lalu membuat `docs/prd/PRD.md`, `docs/prd/ROADMAP_TASKS.md`, dan `docs/prd/CONTRACTS.md`.

#### 2. Brief Lengkap / Uji Celah (User Aktif)
```text
Jalankan prd-agent mode Deep Audit. Ini draf spek portal tender B2B multi-tenant punyaku: [tempel spek]. Cari semua celah yang luput sebelum mulai coding.
```
Hasil: Agent meringkas poin yang sudah terkunci, melewati pertanyaan dasar, lalu langsung menembak probe blind-spot (state machine, aturan kunci bid/addendum, RLS tenant, audit log, validasi file) dan menghasilkan Handoff Pack lengkap.

#### 3. Tambah Fitur pada Repo Eksisting (Brownfield)
```text
Pakai prd-agent untuk merancang modul langganan (billing) dan webhook di atas repo proyek ini.
```
Hasil: Agent membaca manifest/skema kode yang sudah ada terlebih dahulu, mengunci fondasi stack/auth eksisting, lalu mewawancarai khusus alur billing, idempotency webhook, dan edge case-nya.

<a id="id-update"></a>
### Update & Uninstall

```powershell
# Update (Instalasi plugin — Windows PowerShell)
git -C "$env:USERPROFILE\.gemini\config\plugins\prd-agent" pull

# Uninstall (Global skill)
Remove-Item -Recurse -Force "$env:USERPROFILE\.gemini\config\skills\prd-agent"
```
```bash
# Update (Instalasi plugin — macOS / Linux)
git -C ~/.gemini/config/plugins/prd-agent pull

# Uninstall
rm -rf ~/.gemini/config/skills/prd-agent
```

<a id="id-faq"></a>
### FAQ

**Apakah `prd-agent` langsung menulis kode aplikasi?**
Tidak. Skill ini menjaga batas ketat *spec-first* dan berhenti setelah Handoff Pack (`docs/prd/*`) selesai serta lolos audit mandiri. Setelah disetujui, cukup tempel *Kickoff Prompt* dari `ROADMAP_TASKS.md` ke coding agent utama.

**Bagaimana kalau sedang buru-buru dan tidak mau 4 ronde penuh?**
Pilih mode `Quick` (1–2 ronde) atau balas *"pakai rekomendasi terbaik untuk sisanya"* di ronde mana pun. Semua keputusan yang diisi otomatis akan dicatat transparan di Bagian 11 (`Assumptions, Risks & Open Decisions Register`).

**Apakah `prd-agent` bisa dipakai di Codex CLI, Claude Code, Cursor, atau coding agent lain?**
Bisa. Skill ini memakai format standar YAML frontmatter (`SKILL.md`) dan file Markdown biasa di `references/` tanpa script atau dependensi khusus platform. Cukup salin `skills/prd-agent/` ke direktori skill agent pilihan (`~/.agents/skills/`, `~/.codex/skills/`, `~/.claude/skills/`, atau `.agents/skills/` di dalam repo proyek).

**Apakah tetap jalan kalau agent tidak punya UI kartu `ask_question`?**
Ya. `SKILL.md` menyediakan fallback kartu pilihan bernomor dengan label `[Rekomendasi]` dan opsi jawaban bebas.

---

## License

MIT — see [LICENSE](LICENSE).
