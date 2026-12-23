# PRD Document Blueprint (`docs/prd/PRD.md`) — v1.2

> Authoring template for `prd-agent`.
> **Golden Rule of Readability:** Keep `PRD.md` 100% pure Product, Policy, and User Value—written in crisp, plain language that any non-technical stakeholder can read effortlessly. Keep tech stack, architecture, provider footguns, API/DB/`.env` contracts, and test suites cleanly in [TECH_DESIGN.md](./TECH_DESIGN.md).
> **Transparency Rule:** Mark every unconfirmed number, quota, price, or rule inline with **`[Usulan]`** (Indonesian) or **`[Proposed]`** (English), and track every unresolved question in Section 13 with a **`Decide before`** milestone.

```markdown
# PRD — <Project Name>

| | |
| :--- | :--- |
| **Version** | `v1.0` *(or `v0.1 draft` during iteration)* |
| **Technical Design** | [TECH_DESIGN.md](./TECH_DESIGN.md) |
| **Roadmap & Tasks** | [ROADMAP_TASKS.md](./ROADMAP_TASKS.md) |
| **Date** | `<YYYY-MM-DD>` |
| **Team & Mode** | `<e.g., 1 person (solo) | 3-person team>` · `<Greenfield | Brownfield>` |
| **Target MVP** | `<e.g., 4 weeks | No fixed deadline; complete stage by stage>` |
| **Target Platform** | `<Web (Mobile-First 360px+) | Desktop Web | Mobile | Cross-Platform>` |

> **[Proposed] / [Usulan]** marks numbers or rules not yet locked by you—adjust freely. Open questions live in [Section 13: Open Decisions](#13-open-decisions).

---

## 1. Summary

<2 short, plain-language paragraphs explaining what the product is, who it serves, how the core loop works, and how it sustains/monetizes (if applicable). Zero buzzwords.>

---

## 2. Problem & Reference Benchmarks

> *(Early validation note)* Validate these core assumptions with `<5–10>` real target users before `<Stage 2 / public launch>`.

- **<Actor A>:** <Concrete pain point with current workaround.>
- **<Actor B>:** <Concrete pain point with current workaround.>
- **<Existing alternative gap>:** <Why current workarounds break down.>

### Reference Benchmarks *(Omit only for closed internal tools with zero external reference)*
| Reference | What We Borrow | How We Differentiate |
| :--- | :--- | :--- |
| `<Competitor / App A>` | `<Proven flow or mechanic>` | `<Clear product differentiation>` |
| `<Competitor / App B>` | `<Pricing or UX pattern>` | `<Clear product differentiation>` |

---

## 3. Goals & Scope Boundary

### Primary Goals (v1)
1. <Concrete, user-observable goal 1 (e.g., "Sellers can publish a listing from mobile in under 2 minutes").>
2. <Concrete, user-observable goal 2.>
3. <Validation/business goal 3 (e.g., "Prove real demand for X before charging for it").>

### Existing Foundation *(Brownfield only — omit for Greenfield)*
- <Existing modules, auth, DB, and components that MUST remain intact.>

### Not Built in MVP (Out of Scope)
- `<Excluded feature 1>` — *Reason / target phase (e.g., Phase 2 / Phase 3).*
- `<Excluded feature 2>` — *Reason.*

---

## 4. Users & Scenarios

| Role | Primary Need | Key Capabilities |
| :--- | :--- | :--- |
| `<Visitor / Public>` | `<Browse without friction>` | `<View, search, filter>` |
| `<Member / Staff>` | `<Core action>` | `<All visitor rights + create/manage own items>` |
| `<Verified / Tier>` *(if any)* | `<Trust or special privilege>` | `<Badge / verified-only actions>` |
| `<Admin>` | `<Keep platform safe with limited time>` | `<Review queues, moderation, dynamic quotas>` |

### Concrete User Scenarios
- <1-sentence realistic story of Persona A using the app.>
- <1-sentence realistic story of Persona B using the app.>
- <1-sentence realistic story of Persona C using the app.>

---

## 5. Product Principles & Business Rules

### Product Principles (Decision Tie-Breakers)
- **<Principle 1>:** <Clear 1–2 sentence rule explaining the trade-off and why.>
- **<Principle 2>:** <Clear 1–2 sentence rule.>
- **<Principle 3>:** <Clear 1–2 sentence rule.>

### Numbered Business Rules & Monetization *(Omit monetization if pure free/internal)*
- **R1.** <Exact, unambiguous rule (quota, duration, eligibility, dynamic admin config without code change).>
- **R2.** <Exact rule on edits after approval, expiry behavior, or category restrictions.>
- **R3.** <Pricing / token / refund rule + transparency rule (mark unconfirmed numbers with `[Proposed]`/`[Usulan]`).>

*(Optional Revenue Sanity Check — include whenever pricing/tokens/subscriptions exist:)*
| Monthly Paid Volume | Estimated Gross Revenue | Key Scaling Caveat |
| :--- | :--- | :--- |
| `<e.g., 100 paid items>` | `<Rp... / $...>` | `<Before payment fees & infra>` |
| `<e.g., 500 paid items>` | `<Rp... / $...>` | `<Review capacity / pricing review trigger>` |

---

## 6. Core User Flows & Entity Lifecycles

### 6.1 Core User Flows (Plain Language)
- **<Flow 1 — First-Win Flow>:** <Step A> → <Step B> → <Step C> → <Outcome>.
- **<Flow 2 — Secondary / Review / External Entry Flow>:** <Step A> → <Step B> → <Outcome>.

### 6.2 Entity State Machines *(Include for every stateful entity)*
**Entity:** `<e.g., Listing / Order / Boost Request / Claim>`

| Current State | Action / Trigger | Allowed Role | Next State | Guard Rules & Side Effects |
| :--- | :--- | :--- | :--- | :--- |
| `submitted` | `approve` | `Admin` | `active` | `<Start pin timer from approval; notify owner>` |
| `active` | `edit_critical_field` | `Owner` | `in_review` | `<Re-enter review; keep original expiry unchanged>` |
| `active` | `expire (TTL)` | `System` | `expired` | `<Hide from search; keep permanent ID intact>` |

---

## 7. Functional Requirements

> **P0** = Must ship at MVP launch. **P1** = Phase 2 (after MVP stabilizes). **P2** = Phase 3 (monetization/scale).
> Every requirement uses a unique ID and a concrete, testable **`Done when` / `Selesai jika`** condition.

### 7.1 <Module A — e.g., Accounts>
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
| `MD-2` | `P0` | <Auto-hide threshold / daily rate limit> | <Threshold counts unresolved reports only; clear limit message shown> |
| `MD-3` | `P0` | <Rules, ToS & Privacy Policy pages> | <Consent link visible at registration> |

- **Prohibited & Gray-Area Policy:** <Explicitly define forbidden items/behaviors and clarify gray areas so moderation decisions are unambiguous.>

---

## 8. Pages & UX Expectations

| Page | Purpose & Key Contents | Empty / First-Run State |
| :--- | :--- | :--- |
| `<Home>` | `<Search, Featured, latest feed>` | `<Call to action / pre-seeded items>` |
| `<Create / Edit>` | `<Single form designed for mobile>` | `<N/A>` |
| `<Admin>` | `<Review queues, reports, dynamic settings>` | `<Clean "All caught up" state>` |

- **Mandatory UI States:** Every data screen handles `Loading` (no layout jump), `Empty` (clear prompt + 1 CTA), `Error` (non-destructive retry banner), and `Validation` (inline errors without wiping valid inputs).

---

## 9. Non-Functional Expectations

- **Mobile-First & Accessibility:** `<Full functionality at 360px width; WCAG AA contrast; keyboard-usable forms.>`
- **Speed:** `<e.g., Main screen renders <= 2.5s on 4G; photos auto-compressed.>`
- **Security & Privacy:** `<Server-checked permissions; validated uploads with location metadata stripped; private proofs purged after retention window.>`
- **Recoverability:** `<Daily automated backup, restore tested once before public launch.>`

---

## 10. Verified External Platform Constraints *(Include whenever relying on external platforms/APIs)*

> Verified on `<YYYY-MM-DD>` against official docs (cite links):
- **<Platform Name>:** <Hard limit 1 (rate limit, media format, uneditable fields, token expiry) + our concrete workaround / manual-first fallback.>

---

## 11. Success Metrics & Cold-Start Launch Plan

- **North Star Metric:** `<Single primary metric proving real two-sided/core engagement.>`

| 30-Day Launch Metric | Target | Notes |
| :--- | :--- | :--- |
| `<North Star metric>` | `<e.g., 30%>` `[Proposed]` | `<How measured>` |
| `<Adoption metric>` | `<e.g., 100 active items>` | `<How measured>` |
| `<Moderation / Ops SLA>` | `<e.g., 90% reviewed < 24h>` | `<Admin log>` |

- **Cold-Start / Pre-Launch Supply Plan:** `<Concrete plan to populate real initial content before opening publicly so first visitors never see an empty app.>`

---

## 12. Phased Plan, Graduation Triggers & Cut Rule

| Phase | Core Scope | Start When (`Mulai jika`) |
| :--- | :--- | :--- |
| **MVP (Stages 1–4)** | All `P0` requirements + manual-first ops | Now (`<timeline or stage-by-stage>`) |
| **Phase 2** | `P1` trust, automation & UX enhancements | MVP is stable in real use |
| **Phase 3** | `P2` monetization / scale features | `<Data-driven trigger, e.g., >= 10 requests/week for 4 weeks>` `[Proposed]` |

- **Schedule Cut / Fallback Rule:** <Explicitly name which items may slip vs what MUST NEVER be cut before launch (e.g., AuthZ & Moderation).>

---

## 13. Open Decisions

| # | Open Question / `[Proposed]` Item | Recommendation | Decide Before |
| :--- | :--- | :--- | :--- |
| `1` | `<Unresolved policy, domain, pricing, or ops question>` | `<Pragmatic default>` | `<Stage 1 / Pre-Launch / Phase 3>` |

---

## 14. Risks & Legal / Policy Checks

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| `<Cold start / empty app>` | `High` | `<Pre-seed real data; launch incentives>` |
| `<Fraud / spam / abuse / gaming>` | `High` | `<Verification, rate limits, moderation queue, anti-collusion>` |
| `<Solo dev / admin bottleneck (bus factor)>` | `Medium` | `<Strict P0 scope, manual fallback, backup reviewer>` |
| `<No fixed deadline — risk of never launching>` *(include if stage-based)* | `Medium` | `<Ship Stage-by-Stage to real test users; strict P0 boundary>` |
| `<Brand / affiliation confusion or policy risk>` | `Medium` | `<Independent disclaimer, no official logos, clear content rules>` |

- **Legal & Compliance Checks Before Launch:** <List applicable checks (e.g., personal data protection UU No. 27/2022 / GDPR, PSE / platform registration, e-commerce or electronic balance rules before selling tokens). *This document is not legal advice.*>

---

## 15. Launch Readiness Checklist (`Siap diluncurkan jika`)

- [ ] Every `P0` requirement satisfies its **`Done when` / `Selesai jika`** condition.
- [ ] A first-time user can complete the First-Win flow on `<mobile 360px / primary device>` without assistance.
- [ ] Another account is proven unable to edit/delete others' data or open admin routes.
- [ ] Critical end-to-end flows (moderation/blocking, external platform or manual pack, backup restore test) have been verified end-to-end.
- [ ] Rules, Terms of Service, and Privacy Policy pages are live.
- [ ] Cold-start seed / initial real content is populated before public announcement.
```
