# PRD Document Blueprint (`docs/prd/PRD.md`) — v1.1

> Authoring template for `prd-agent`.
> **Golden Rule of Readability:** Write `PRD.md` in crisp, plain language that a non-technical stakeholder can read effortlessly—short sentences, real user scenarios, plain tables (`Selesai jika` / `Done when`), and zero raw JSON/SQL walls (put heavy API/DDL/env schemas in `CONTRACTS.md`).
> **Transparency Rule:** Mark every unconfirmed number, quota, price, or default rule inline with **`[Usulan]`** (Indonesian) or **`[Proposed]`** (English), and track every unresolved question in Section 13 with a **`Decide before`** milestone.

```markdown
# PRD — <Project Name>

| | |
| :--- | :--- |
| **Version** | `v1.0` |
| **Date** | `<YYYY-MM-DD>` |
| **Team & Mode** | `<e.g., 1 person (solo) | 3-person team>` · `<Greenfield | Brownfield>` |
| **Target MVP** | `<e.g., 4 weeks>` |
| **Target Platform** | `<Web (Mobile-First 360px+) | Desktop Web | Mobile | Cross-Platform>` |
| **Status** | `<Draft — Awaiting Review | Approved for Build>` |

> **[Proposed] / [Usulan]** marks numbers or rules not yet locked by you—adjust freely. Open questions are tracked in [Section 13: Open Decisions](#13-open-decisions--assumptions). Technical API/DB/Env contracts live in [CONTRACTS.md](./CONTRACTS.md) and execution tasks live in [ROADMAP_TASKS.md](./ROADMAP_TASKS.md).

---

## 1. Executive Summary

<2 short, plain-language paragraphs explaining what the product is, who it serves, how the core loop works, and how it sustains/monetizes (if applicable). Zero buzzwords.>

---

## 2. Problem & Reference Benchmarks

> *(Optional validation note)* Validate these core assumptions with `<5–10>` target users before `<Week 2 / public launch>`.

- **<Actor A>:** <Concrete pain point with current workaround.>
- **<Actor B>:** <Concrete pain point with current workaround.>
- **<Existing alternative gap>:** <Why current workarounds fail.>

### Reference Benchmarks *(Omit only if internal utility with zero external reference)*
| Reference | What We Borrow | How We Differentiate |
| :--- | :--- | :--- |
| `<Competitor / App A>` | `<Proven flow or mechanic>` | `<Clear product differentiation>` |
| `<Competitor / App B>` | `<Pricing or UX pattern>` | `<Clear product differentiation>` |

---

## 3. Goals & Scope Boundary

### Primary Goals (v1)
1. <Concrete, user-observable goal 1 (e.g., "Sellers can publish a listing from mobile in under 2 minutes").>
2. <Concrete, user-observable goal 2.>
3. <Validation/business goal 3 (e.g., "Prove real demand for X before monetizing").>

### Existing Foundation *(Brownfield only — omit for Greenfield)*
- <Existing modules, auth, DB, and components that MUST remain intact.>

### Out of Scope for MVP (Not Built in v1)
- `<Excluded feature 1>` — *Reason / target phase (e.g., Phase 2 / Phase 3).*
- `<Excluded feature 2>` — *Reason.*

---

## 4. Users, Scenarios & Access Matrix (AuthZ)

### Roles & Needs
| Role | Primary Need | Key Permissions |
| :--- | :--- | :--- |
| `<Visitor / Public>` | `<Browse without friction>` | `<View, search, filter>` |
| `<Member / Staff>` | `<Core action>` | `<All visitor rights + create/manage own records>` |
| `<Verified / Premium Tier>` *(if any)* | `<Trust or extended privilege>` | `<Badge / special actions>` |
| `<Admin>` | `<Keep platform safe with limited time>` | `<Review queues, moderation, dynamic config>` |

### Concrete User Scenarios
- <1-sentence realistic story of Persona A using the app.>
- <1-sentence realistic story of Persona B using the app.>
- <1-sentence realistic story of Persona C using the app.>

### Role-Permission Matrix (AuthZ)
| Resource / Action | `<Role A>` | `<Role B>` | `<Admin>` | `<Public>` | Server-Side Scope / Isolation Rule |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<e.g., Listings (Read)>` | `All active` | `All active` | `All` | `All active` | `<Hide hidden/deleted; mask contact if unauth>` |
| `<e.g., Listings (Edit/Delete)>` | `Own only` | `Own only` | `All` | `None` | `<owner_id = session.user.id or admin>` |
| `<e.g., Admin Config / Review>` | `None` | `None` | `All` | `None` | `<role = 'admin' verified on server>` |

---

## 5. Product Principles & Business Rules

### Product Principles (Decision Tie-Breakers)
- **<Principle 1>:** <Clear 1–2 sentence rule explaining the trade-off and why.>
- **<Principle 2>:** <Clear 1–2 sentence rule.>
- **<Principle 3>:** <Clear 1–2 sentence rule.>

### Numbered Business Rules & Monetization *(Tailor or omit monetization if pure free/internal)*
- **R1.** <Exact, unambiguous rule (quota, duration, eligibility, or config without code deploy).>
- **R2.** <Exact rule on edits after approval, expiry, or category restrictions.>
- **R3.** <Pricing / token / billing rule + transparency rule (mark unconfirmed numbers with `[Proposed]`/`[Usulan]`).>

*(Optional Unit Economics Sanity Check — include whenever pricing/tokens/subscriptions exist:)*
| Monthly Volume Scenario | Estimated Gross Revenue | Key Scaling Caveat |
| :--- | :--- | :--- |
| `<e.g., 100 paid items>` | `<Rp... / $...>` | `<e.g., Before payment gateway fee>` |
| `<e.g., 500 paid items>` | `<Rp... / $...>` | `<e.g., Review slot capacity or pricing>` |

---

## 6. Core User Flows, State Machines & Edge Cases

### 6.1 Core User Flows (Plain Language)
- **<Flow 1 — First-Win Flow>:** <Step A> → <Step B> → <Step C> → <Outcome>.
- **<Flow 2 — Secondary / Review / External Entry Flow>:** <Step A> → <Step B> → <Outcome>.

### 6.2 Entity State Machines *(Include for every stateful entity)*
**Entity:** `<e.g., Listing / Order / Boost Request / Reputation Claim>`

| Current State | Trigger / Action | Allowed Role | Next State | Guard Rules & Side Effects |
| :--- | :--- | :--- | :--- | :--- |
| `draft` / `submitted` | `approve` | `Admin` | `active` | `<Set expiry timer; notify owner>` |
| `active` | `edit_critical_field` | `Owner` | `in_review` | `<Re-enter review; preserve external post>` |
| `active` | `expire (TTL)` | `System` | `expired` | `<Hide from search; keep permanent ID intact>` |

### 6.3 Edge-Case, Concurrency & Failure Matrix
| Scenario / Failure Mode | System Behavior & Invariant | User-Facing Feedback |
| :--- | :--- | :--- |
| `<Double-submit / duplicate webhook>` | `<Idempotency key / unique constraint prevents duplicate>` | `<Disable button while submitting; return existing result>` |
| `<Concurrent update / quota race>` | `<Atomic DB transaction / optimistic lock>` | `<Clear conflict message + prompt to refresh>` |
| `<Account or parent delete>` | `<Hide contact/listings; preserve historical integrity/IDs>` | `<Explain what is hidden vs retained>` |
| `<External API down / rate-limited>` | `<Queue for retry + manual fallback available>` | `<Clear status message; never lose user input>` |

---

## 7. Functional Requirements

> **P0** = Must ship at MVP launch. **P1** = Phase 2 (after P0 stabilizes). **P2** = Phase 3 (monetization/scale).
> Every requirement uses a unique ID and a concrete, testable **`Done when` / `Selesai jika`** condition.

### 7.1 <Module A — e.g., Accounts & Auth>
| ID | Priority | Requirement | Done When (`Selesai jika`) |
| :--- | :--- | :--- | :--- |
| `AK-1` | `P0` | <Concrete capability> | <Testable verification condition> |
| `AK-2` | `P0` | <Concrete capability> | <Edge case covered, e.g., spoofed domain rejected> |

### 7.2 <Module B — Core Domain>
| ID | Priority | Requirement | Done When (`Selesai jika`) |
| :--- | :--- | :--- | :--- |
| `CR-1` | `P0` | <Concrete capability> | <Testable verification condition> |

### 7.3 Trust, Safety & Moderation *(Mandatory whenever users can register, post, comment, or transact)*
| ID | Priority | Requirement | Done When (`Selesai jika`) |
| :--- | :--- | :--- | :--- |
| `MD-1` | `P0` | <Report / flag abuse with reason> | <One account can report the same target only once> |
| `MD-2` | `P0` | <Auto-hide threshold / daily rate limit> | <Threshold enforced server-side; clear message shown> |
| `MD-3` | `P0` | <Forum rules, ToS & Privacy Policy pages> | <Consent link visible at registration> |

- **Prohibited / Gray-Area Policy:** <Explicitly define forbidden items/behaviors and clarify any gray areas so moderation is unambiguous.>

---

## 8. Pages, UI Direction & Required States

- **Visual & Responsive Direction:** `<e.g., Mobile-first 360px+, max 1 primary CTA per view, WCAG AA contrast, keyboard-accessible forms, tabular numbers for prices/metrics.>`

| Page / Route | Allowed Roles | Mapped IDs | Primary Action (CTA) | Empty / First-Run State |
| :--- | :--- | :--- | :--- | :--- |
| `/` | `All` | `CR-1` | `<Primary CTA>` | `<Invite first action / seed content>` |
| `/admin` | `Admin` | `MD-1..3` | `<Review Queue>` | `<Clean "All caught up" state>` |

- **Mandatory UI States Across All Data Views:** `Loading` (skeleton/no layout shift), `Empty` (clear prompt + 1 CTA), `Error` (non-destructive banner + retry), and `Validation` (inline errors without clearing valid fields).

---

## 9. Non-Functional Requirements & Operational Readiness

- **Mobile & Accessibility:** `<Full functionality at 360px width; WCAG AA text contrast; full keyboard navigation.>`
- **Performance:** `<e.g., Main screen renders <= 2.5s on 4G; uploaded images compressed client/server-side.>`
- **Security & Privacy:** `<Server-side AuthZ on every mutation; upload MIME/size validation; EXIF GPS metadata stripped; sensitive proofs private & auto-deleted after retention window.>`
- **Data Integrity:** `<Exact integer minor units for money/fractional tokens; UTC storage; permanent non-reused IDs.>`
- **Backup & Recovery:** `<Daily automated DB backup, restore tested at least once before public launch.>`

---

## 10. System Architecture, Tech Stack & Verified Platform Limits

### 10.1 High-Level Architecture & Data Summary
```mermaid
flowchart LR
    Client["Web / Mobile Client"] --> App["App & API Layer"]
    App --> Auth["Auth & Role Guard"]
    App --> DB["Primary Database"]
    App --> Storage["Object Storage (Optional)"]
    App --> Ext["External APIs (Optional)"]
```

*(Full ER details, column constraints, API payloads, and `.env.example` live in [CONTRACTS.md](./CONTRACTS.md). Summarize key stack choices below:)*

| Layer | Choice | Rationale |
| :--- | :--- | :--- |
| **Frontend** | `<Choice>` | `<Why it fits team/timeline>` |
| **Backend / API** | `<Choice>` | `<Why it fits>` |
| **Database & Storage** | `<Choice>` | `<Why it fits>` |
| **Auth** | `<Choice>` | `<Why it fits>` |
| **Hosting** | `<Choice>` | `<Why it fits budget & backup needs>` |

### 10.2 Verified External Platform Constraints *(Include whenever integrating third-party platforms/APIs)*
> Verified as of `<YYYY-MM-DD>` against official docs (cite links when available):
- **<Platform Name>:** <Hard limit 1 (rate limit, media format, uneditable fields, token expiry) + our concrete workaround / manual-first fallback.>

---

## 11. Success Metrics & Cold-Start Launch Plan

### North Star Metric
- **<Single primary metric>:** <Why this proves both sides/core value are genuinely alive.>

### 30-Day Launch Targets
| Metric | Target | Notes |
| :--- | :--- | :--- |
| `<North Star metric>` | `<e.g., 30%>` `[Proposed]` | `<How tracked>` |
| `<Active adoption metric>` | `<e.g., 100 active items>` | `<How tracked>` |
| `<Operational SLA metric>` | `<e.g., 90% reports reviewed < 24h>` | `<Admin log>` |

### Cold-Start / Pre-Launch Supply Strategy
- <Concrete plan to avoid launching to an empty app (e.g., seed 30 real items from early users, or provide guided sample data).>

---

## 12. Phased Roadmap, Graduation Triggers & Cut Plan

| Phase | Core Scope | Start When (`Mulai jika`) |
| :--- | :--- | :--- |
| **MVP (v1)** | All `P0` requirements + manual-first ops | Now (`<target timeline>`) |
| **Phase 2** | `P1` trust, automation & UX enhancements | MVP is stable in real use |
| **Phase 3** | `P2` monetization / scale features | `<Data-driven trigger, e.g., >= 10 requests/week for 4 weeks>` `[Proposed]` |

- **Schedule Cut / Fallback Rule:** <Explicitly name which `P0` nice-to-haves can slip by 1 week if time runs out—and which items (e.g., AuthZ, Moderation) MUST NEVER be cut.>

*(Granular vertical-slice tasks, `blockedBy` dependencies, and the Coding-Agent Kickoff Prompt live in [ROADMAP_TASKS.md](./ROADMAP_TASKS.md).)*

---

## 13. Open Decisions & Assumptions

| # | Open Question / `[Proposed]` Item | Recommendation | Decide Before |
| :--- | :--- | :--- | :--- |
| `1` | `<Unresolved policy, domain, pricing, or ops question>` | `<Pragmatic default>` | `<Week 1 / Pre-Launch / Phase 3>` |

---

## 14. Risks & Legal / Policy Checks

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| `<Cold start / empty app>` | `High` | `<Pre-seed real data; launch incentives>` |
| `<Fraud / spam / abuse / gaming>` | `High` | `<Verification, rate limits, moderation queue, anti-collusion>` |
| `<Solo dev / admin bottleneck (bus factor)>` | `Medium` | `<Strict P0 scope, manual fallback, backup reviewer>` |
| `<Brand / affiliation confusion or policy risk>` | `Medium` | `<Independent disclaimer, no official logos, clear content boundaries>` |

- **Legal & Compliance Checks Before Launch:** <List applicable checks such as personal data protection (e.g., UU PDP / GDPR), platform registration, e-commerce/electronic balance rules if monetized. *Note: This document is not legal advice.*>

---

## 15. Launch Readiness Checklist (`Siap diluncurkan jika`)

- [ ] Every `P0` requirement passes its **`Done when` / `Selesai jika`** condition.
- [ ] A first-time user can complete the First-Win flow on `<mobile 360px / primary device>` without assistance.
- [ ] Unauthorized users are proven unable to mutate others' records or access admin routes (server-side verified).
- [ ] Critical end-to-end flows (including moderation/reporting, external integration or manual pack, and backup restore test) have been executed end-to-end.
- [ ] Rules, Terms of Service, and Privacy Policy pages are live (where applicable).
- [ ] Cold-start seed / initial content is populated and ready for real visitors.
```
