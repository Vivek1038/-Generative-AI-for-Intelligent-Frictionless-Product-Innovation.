# Part 3 — PRD, Roadmap, Business Model, GTM, Risks (Phases 10–14)

---

## PHASE 10 — Product Requirement Document (PRD)

### 10.1 Problem Statement

Modern smartphones force users to act as the orchestration layer across 9–11 fragmented apps to fulfill simple intents, costing each user ~2.4 hours per day, generating 128 daily notifications, and excluding non-tech-savvy and elderly users entirely. Existing AI assistants are chatbots bolted onto the app grid; they answer questions but cannot **execute** across apps with persistent memory and on-device privacy. Kairos solves this by replacing the app grid with an Intent Layer powered by an on-device agent, **Kai**.

### 10.2 Objectives

| # | Objective | Measurable target (Y1) |
|---|---|---|
| O1 | Reduce daily intent-completion time | -45% taps/day for active users |
| O2 | Build trust in agentic execution | ≥92% of preview-then-execute actions approved without edit |
| O3 | Deliver privacy-first AI | ≥80% of intents handled fully on-device |
| O4 | Reach inclusion segments | ≥15% of MAU on Saral or vernacular mode |
| O5 | Establish two-sided platform | 200+ apps integrated via SDK by end of Y1 |
| O6 | Sustainable unit economics | Pro gross margin ≥75%; CAC payback ≤9 months |

### 10.3 Success Metrics (KPI tree)

| Layer | Metric | Definition | Target Y1 → Y3 |
|---|---|---|---|
| **North Star** | **User Time Reclaimed (UTR)** per WAU | Σ(estimated saved seconds per intent executed by Kai) per weekly active user | 35 min/wk → 95 min/wk |
| Engagement | Intents executed / DAU / day | DAU running ≥1 successful Kai intent | 4 → 11 |
| Engagement | DAU/MAU | Stickiness | 35% → 55% |
| Trust | Action approval rate | (approved-as-is) / (total previewed) | 88% → 95% |
| Trust | Undo rate within 60s | Undos / total executed | <6% → <2% |
| Privacy | On-device intent share | Fully local intents / all intents | 75% → 85% |
| Conversion | Free → Pro | Trial-to-paid in 30 days | 4% → 11% |
| Quality | Hallucination rate (sampled audit) | False/misleading agent claims per 1k actions | <1% → <0.2% |
| Reliability | Plan success rate | Multi-step plans completed end-to-end | 91% → 98% |
| Inclusion | Vernacular MAU share | Non-English primary users | 18% → 35% |

### 10.4 User Stories (32 stories, prioritized)

> Format: `As a [user], I want [goal], so that [benefit].`  
> **Pri:** P0 = launch-blocking, P1 = launch-must-have, P2 = post-launch.

| # | Pri | User Story |
|---|---|---|
| US-01 | P0 | As a new user, I want a 90-second onboarding, so that I can use Kai without reading docs. |
| US-02 | P0 | As a user, I want to type or speak my intent in one bar, so that I don't pick apps. |
| US-03 | P0 | As a user, I want to preview Kai's plan before execution, so that I trust delegating. |
| US-04 | P0 | As a user, I want to undo any Kai action within 60 seconds, so that mistakes aren't permanent. |
| US-05 | P0 | As a privacy-conscious user, I want to see when Kai sent data to the cloud, so that I'm in control. |
| US-06 | P0 | As a user, I want Kai to draft replies to messages in my voice, so that I save typing time. |
| US-07 | P0 | As a user, I want Kai to triage my notifications, so that I'm interrupted only when it matters. |
| US-08 | P0 | As a Hindi-primary user, I want Kai to speak and understand Hindi, so that the phone works in my language. |
| US-09 | P0 | As an elderly user, I want a Saral mode that's voice-only with big text, so that I can use my phone independently. |
| US-10 | P0 | As a user, I want Kai to remember important things I tell it, so that I don't repeat myself. |
| US-11 | P0 | As a user, I want to delete any single memory, so that I keep ownership. |
| US-12 | P0 | As a user, I want Kai to summarize long threads, so that I catch up in seconds. |
| US-13 | P1 | As a user, I want Kai to schedule meetings on my behalf via email/WhatsApp, so that I avoid back-and-forth. |
| US-14 | P1 | As a user, I want Kai to act on my screenshots (calendar, payment, recipe), so that they don't pile up. |
| US-15 | P1 | As a user, I want Kai to find any file/message/photo across apps, so that I never lose anything. |
| US-16 | P1 | As a creator, I want Kai to consolidate brand DMs across IG/email/WhatsApp, so that I respond on time. |
| US-17 | P1 | As a founder, I want Kai to follow up on stalled deals, so that revenue doesn't leak. |
| US-18 | P1 | As a parent, I want a Family Vault Kai can act on, so that the household runs smoothly. |
| US-19 | P1 | As a user, I want Kai to suggest tasks based on my routines, so that I forget less. |
| US-20 | P1 | As a user, I want a Companion mode while driving, so that I'm safe and productive. |
| US-21 | P1 | As a user, I want Kai to handle UPI bill payments with my approval, so that nothing's overdue. |
| US-22 | P1 | As a developer, I want a Kairos SDK to register my app's actions, so that Kai can call my app. |
| US-23 | P1 | As a Pro user, I want unlimited cloud reasoning, so that complex tasks work. |
| US-24 | P1 | As a Family plan owner, I want shared lists/calendars/budgets, so that everyone's aligned. |
| US-25 | P1 | As a user, I want Kai to block apps after a time-limit, so that I sleep on time. |
| US-26 | P1 | As a user, I want Kai to summarize a recorded lecture or meeting, so that I don't take notes. |
| US-27 | P2 | As an enterprise admin, I want SSO + audit logs + DLP for Kairos, so that I can deploy company-wide. |
| US-28 | P2 | As a user, I want Kai to negotiate refunds via customer-support chat, so that I save money. |
| US-29 | P2 | As a user, I want Kai to plan multi-day trips and book them, so that I stop spreadsheet planning. |
| US-30 | P2 | As a user, I want to share an "Intent Recipe" with friends, so that good agent flows go viral. |
| US-31 | P2 | As a user, I want Kai to auto-archive low-importance chats, so that my inbox is clean. |
| US-32 | P2 | As a user, I want a weekly Time Reclaimed report, so that I see Kai's value. |

### 10.5 Functional requirements (high level)

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-1 | Wake word + voice activation | <800ms to first listening state; false-wake <1/day |
| FR-2 | On-device LLM inference | ≥12 tok/s on mid-tier (Snapdragon 7-gen, Dimensity 7000) |
| FR-3 | Plan preview UI | All multi-step plans render readable preview before execute |
| FR-4 | Undo | All write actions logged with inverse plan; undoable within 60s |
| FR-5 | Personal knowledge graph | Encrypted at rest; queryable in <100ms for hybrid retrieval |
| FR-6 | Cloud burst gate | No payload leaves device without explicit per-task or rule-based consent |
| FR-7 | SDK | Public TypeScript + Kotlin + Swift SDKs; sandboxed function-call manifests |
| FR-8 | Notification triage | Per-notif scoring with explainability ("Important because…") |
| FR-9 | Saral mode | Voice-first nav; ≥200% type; tested with 30+ senior users |
| FR-10 | Family Vault | Per-node ACL; consent flow; revoke kills agent access in <5s |

### 10.6 Non-functional requirements

| Category | Target |
|---|---|
| Latency (Edge LLM) | First token <800ms; full short reply <2.5s |
| Battery | ≤4% additional drain/day vs. baseline launcher (continuous user) |
| Reliability | 99.9% Edge availability; graceful degradation when cloud offline |
| Storage | <1.5 GB app footprint excl. PKG; PKG capped at user-set ceiling |
| Security | SOC 2 Type II by Y2; ISO 27001; HIPAA-ready by Y3 |
| Compliance | GDPR, DPDP (India), CCPA, EU AI Act tier-2 ready at launch |

---

## PHASE 11 — Roadmap

> Format: each stage lists **Goal · Features · Priorities · Dependencies · Success Gate.**

### Stage 0 — **MVP (Months 0–3)** — *"Kai works on my phone"*

| Element | Detail |
|---|---|
| **Goal** | Ship Android launcher beta in India + US to 10K invited users |
| **Features (P0)** | Intent Bar · Edge LLM (Kairos-Edge 3B) · 6 app integrations (WhatsApp, Gmail, Calendar, Maps, Spotify, Swiggy) · Notification triage · Plan preview + undo · Privacy dashboard · Hindi + English voice · Memory timeline (basic) |
| **Priorities** | Trust UI, on-device inference quality, latency |
| **Dependencies** | Edge model training, partner APIs (Gmail, Google Calendar, Spotify Web API, Swiggy informal), Android Accessibility approval |
| **Success Gate** | DAU/MAU ≥30%, plan success ≥85%, undo rate <8%, NPS ≥40 |

### Stage 1 — **V1 (Months 3–6)** — *"Kai is delightful"*

| Element | Detail |
|---|---|
| **Goal** | Public launch on Android + early access on iOS; 1.2M MAU; first paid users |
| **Features (P1)** | Universal Inbox · Screenshot-to-Action · Companion (driving) mode · Saral mode · Predictive Tasks · 25 app integrations · Kairos Pro tier launches · Vernacular: +5 Indian languages |
| **Priorities** | Pro conversion funnel, retention loops, App Store / Play Store featured |
| **Dependencies** | iOS App Intents partner program approval, payment infra (Stripe + Razorpay), legal review for cloud burst opt-in flow |
| **Success Gate** | Free→Pro conversion ≥4%, D30 retention ≥35%, MAU 1M+ |

### Stage 2 — **V2 (Months 6–12)** — *"Kai becomes a platform"*

| Element | Detail |
|---|---|
| **Goal** | 8M MAU; iOS GA; Family Plan; Kairos SDK public; first 2 OEM bundles |
| **Features (P1+P2)** | Family Vault · Autonomous scheduling · AI Decision Assistant · 100+ integrated apps · Public SDK · Web extension companion · iOS GA · 12 vernacular languages |
| **Priorities** | Two-sided platform liquidity, OEM bundle pipeline (Nothing, OnePlus), B2B pilots |
| **Dependencies** | Stable SDK semantics + dev portal, content/safety review pipeline at scale |
| **Success Gate** | 200 SDK partners live, MAU 8M, Pro conv ≥6%, ARR $58M run-rate |

### Stage 3 — **V3 (Months 12–24)** — *"Kai becomes infrastructure"*

| Element | Detail |
|---|---|
| **Goal** | 20M+ MAU; Tier-1 OEM bundle (e.g., a Motorola or Samsung mid-range); Enterprise GA; 22+ Indian + 12 EU languages |
| **Features** | Enterprise tier (SSO, DLP, audit, admin console) · Kairos for Auto (Android Automotive) · "Intent Recipes" sharing · Multi-device handoff (phone ↔ laptop) · Federated learning v2 |
| **Priorities** | Enterprise wedge (high ARPU), multi-device moat, compliance certs |
| **Dependencies** | SOC 2 Type II, ISO 27001, HIPAA, EU AI Act compliance, OEM SDK port |
| **Success Gate** | $173M ARR run-rate, 1 Tier-1 OEM bundle, 5 Fortune-500 enterprise pilots → 2 paid GA |

### Roadmap dependencies graph (text)

```
Edge model R&D ──► MVP launcher ──► V1 Pro tier ──► V2 SDK ──► V3 Enterprise
       │                │                │              │
       ▼                ▼                ▼              ▼
 Tool-call data    Trust/UI maturity  iOS partnership  SOC2 + ISO
       │                                  │
       ▼                                  ▼
 Synthetic agent traces              OEM negotiations
```

---

## PHASE 12 — Business Model

### 12.1 Plans & pricing

| Plan | Audience | Price (US / IN) | Key Limits | Differentiating Features |
|---|---|---|---|---|
| **Free** | Mass-market | $0 / ₹0 | 25 cloud bursts/mo · 3 active predictive patterns · 6 integrations · ads-free | Intent Bar, Edge LLM, basic memory, notification triage, Saral mode |
| **Pro** | Power users | **$9.99/mo · $99/yr** / **₹199/mo · ₹1,799/yr** | Unlimited cloud reasoning · all SDK integrations · companion mode · advanced memory | Full feature set incl. Universal Inbox, Decision Assistant, autonomous scheduling |
| **Family** | Households (up to 6) | **$19.99/mo · $199/yr** / **₹399/mo · ₹3,599/yr** | All Pro + Family Vault + parental modes + senior Saral seats | Shared graph, multi-actor planning |
| **Enterprise** | 100+ seat orgs | **$29/seat/mo** (annual) | SSO, audit, DLP, admin console, dedicated Kairos-Pro tenancy | Compliance pack (SOC 2, ISO, HIPAA, EU AI Act) |
| **Kairos for Devs (API)** | App developers | Free up to 1k calls/day · then **$0.002/call** | Function-call SDK, intent routing, distribution to Kairos users | Two-sided marketplace + analytics |
| **OEM Licensing** | Phone makers | $0.40–$1.20 per device shipped (volume tiers) | Pre-installed launcher, co-branded "Kai" | Bundles with mid-range Android segment |

### 12.2 Pricing strategy rationale

- **$9.99 anchor** lines up with ChatGPT Plus / Gemini Advanced; we win on capability per dollar by including agentic execution and on-device privacy.
- **₹199 India pricing (~$2.40)** is deliberately ~5× cheaper to capture mass-market; subsidized by lower cloud-burst usage (Edge handles more) + ad-free positioning.
- **Family Plan** drives ARPU ×2 vs. individual and adds soft lock-in (multiple seats = higher switching cost).
- **API + OEM** are non-cannibalizing margin layers that scale faster than CAC.

### 12.3 Revenue projections (5 years)

| Metric | Y1 | Y2 | Y3 | Y4 | Y5 |
|---|---:|---:|---:|---:|---:|
| MAU | 1.2M | 8M | 18M | 26M | **30M** |
| Pro paying | 48K | 480K | 1.44M | 2.34M | 3.30M |
| Pro ARR ($) | 4.3M | 42.7M | 128M | 208M | 294M |
| Family ARR ($) | 0.4M | 8M | 25M | 42M | 60M |
| Enterprise ARR ($) | 0 | 3M | 12M | 22M | 38M |
| Developer API revenue ($) | 0.1M | 1.5M | 4M | 6M | 9M |
| OEM licensing ($) | 1M | 3M | 4M | 3M | 79M |
| **Total ARR ($)** | **5.8M** | **58.2M** | **173M** | **281M** | **480M** |

> Y5 OEM revenue jump = first Tier-1 OEM bundle at 70M devices × ~$1.10/device.

### 12.4 Unit economics (steady state, blended)

| Metric | Value | Note |
|---|---|---|
| ARPU (paying) — blended | $145 / yr | Pro $99 + Family allocations + Enterprise weighting |
| Gross margin (Pro) | 78% | Mostly inference cost; Edge handles ~80% of intents |
| CAC (organic-heavy) | $11 | 35% organic, 25% referrals, 40% paid |
| LTV (3-yr horizon) | $263 | Churn 4%/mo Y1 → 2%/mo Y3 |
| LTV / CAC | **24×** | (Pro tier; blended including free still healthy at 8×) |
| Payback period | 5.4 months | Improves as ad cost compresses with brand |
| Contribution margin | 64% | After payment fees + cloud + support |
| Burn multiple (Y1) | 2.1 | Heavy R&D; tracks down to 0.7 by Y3 |

---

## PHASE 13 — Growth Strategy

### 13.1 Go-To-Market plan

#### Phase A — **Wedge (Months 0–3)**
- **Geography:** India (Bengaluru, Mumbai, Delhi NCR) + US (SF, NYC)
- **Segment:** Power-user students + early-adopter knowledge workers (the "tech early-adopter" Kano segment)
- **Channel:** Invite-only beta; ProductHunt launch; YouTube influencer (MKBHD-tier) deep-dive demo
- **Hook feature:** Notification Triage + Cross-app Agent in 3 demo flows ("settle expenses with friends," "morning brief," "find anything across apps")

#### Phase B — **Expansion (Months 3–6)**
- **Geography:** Add Tier-2 India + UK + Singapore
- **Segment:** Knowledge workers + creators
- **Channel:** Play Store + App Store featuring (work with Google Play Editorial), TikTok / Reels demo loops, podcast tour
- **Hook feature:** Pro launches; Universal Inbox + Companion Mode

#### Phase C — **Mass-market (Months 6–12)**
- **Geography:** EU + LatAm + SEA
- **Segment:** Family plan, elderly via Saral mode
- **Channel:** OEM partnerships (Nothing, OnePlus pre-install), TV ads in India targeting "gift to parents," vernacular YouTube creators
- **Hook feature:** Saral mode → "Bring your parents into the smartphone era"

#### Phase D — **Platform (Months 12–24)**
- **Geography:** Global
- **Segment:** Enterprise + developers
- **Channel:** Outbound sales for enterprise, developer evangelism, hackathons, Kairos SDK launch event
- **Hook:** "The platform every app needs to be Kai-callable"

### 13.2 User Acquisition

| Channel | Y1 share | CAC | Notes |
|---|---:|---:|---|
| Organic / SEO / PR | 20% | $0 | Privacy + agentic angle gets press for free |
| Influencer (YouTube tech, IG creators, vernacular) | 25% | $8 | Demo-heavy product wins on YouTube |
| Referral (built-in viral loop) | 15% | $2 | "Invite 3 friends, get 1 month Pro" |
| Paid social (Meta, TikTok, X) | 30% | $14 | A/B'd demo reels |
| Play Store / App Store organic | 8% | $0 | ASO + featuring |
| Partnerships (universities, NGOs for senior outreach) | 2% | $5 | Saral mode rollout |
| **Blended CAC** | — | **~$11** | |

### 13.3 Referral strategy

- **"Give a month, get a month"** — referrer + invitee both get Pro free
- **Senior Gift** — $0 first 6 months for parents/grandparents added by a Pro family member (huge LTV lift, marketing-positive)
- **Creator referral** — content creators get 30% rev-share for first 12 months on each conversion via tracked code (uncapped)

### 13.4 Viral loops

| Loop | Mechanism | Expected k-factor |
|---|---|---|
| **Intent Recipes** | Users share "agent flows" (e.g., "Settle Goa trip expenses") via deep link → installs to share | 0.35 |
| **Family Vault invite** | Adding family seat triggers install for each member | 0.45 |
| **Reply attribution** | Optional "Drafted by Kai" footer on outgoing emails | 0.18 |
| **Senior gifting** | Adult children gift parent → high social proof, high retention | 0.22 |
| **Combined** | | **~1.05** (above 1.0 = self-sustaining) |

### 13.5 Retention strategy

- **Daily morning brief** — habit-forming first interaction (open rate ≥65%)
- **Weekly "Time Reclaimed" report** — shows the *value* delivered (open rate ≥45%)
- **Predictive Tasks** — Kai messages first when patterns detected
- **Memory anniversary nudges** — "A year ago, Kai helped you plan Diwali — want a head start this year?"
- **Saral retention** — voice-only check-ins; family member sees usage health; reduces churn for elderly cohort

### 13.6 Community building

- **Kairos Labs Discord/Slack** — power users + early access to features
- **Intent Recipe marketplace** — community-shared agent flows (rated, remixable)
- **Open-source PKG schema** — make the personal knowledge graph spec open; build trust + standards leadership
- **Kairos Privacy Charter** — public, signed by external auditors; community can flag violations
- **Annual KairosCon** — 500-person conf for devs + power users by Y2

### 13.7 Influencer marketing

- **Tier-1 tech reviewers** (MKBHD, Linus, Tech Burner, Mrwhosetheboss, Geekyranjit): paid demo videos + free Pro access for honest reviews
- **Vernacular tech YouTubers** (Telugu, Tamil, Marathi, Bengali): sponsored Saral mode showcases targeting parents-of-followers
- **Productivity creators** (Ali Abdaal, Thomas Frank, Matt D'Avella, Ankur Warikoo): long-form workflow videos
- **Senior-focused creators** (Iris Apfel-style, retired-life IG): Saral-mode native content

---

## PHASE 14 — Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|---|:-:|:-:|---|
| **Privacy breach / PKG leak** | Low | Catastrophic | Hardware-backed keys; zero-knowledge cloud; quarterly external pen-tests; bug bounty; insurance; **kill-switch** that wipes PKG on suspected compromise |
| **AI hallucination causes harm** (wrong booking, wrong message) | Medium | High | Mandatory plan preview before write actions · 60-sec undo · constitutional filter blocks irreversible actions (financial >₹X, deletes, sends to >5 recipients) without 2FA · sampled human audits |
| **Adoption: users don't trust an agent** | High | High | "Show your work" UI · cite sources · undo · privacy mirror · gradual auto-trust (Kai earns higher trust limits over time) |
| **Adoption: power-user only, doesn't cross chasm** | Medium | High | Saral mode + family plan + vernacular → wedge into mass market · onboarding does first intent in 90s |
| **Platform risk (Apple/Google restrict access)** | High | High | Two-platform strategy; Android-first via launcher (less restricted); work with App Intents officially on iOS; OEM bundles are independent distribution; lobbying via EU DMA gatekeeper rules |
| **Big-tech competitive copy (Gemini, Apple)** | High | Medium | Speed; neutrality; on-device privacy as architectural moat; PKG compounding; SDK network effects (200+ apps Kai-callable they can't have) |
| **Regulatory: EU AI Act, India DPDP, US AI bills** | Medium | Medium | Privacy-by-construction maps cleanly to all three · compliance team from Day 90 · publish Privacy Charter & model cards · "Auditor mode" exports verifiable logs |
| **Model quality lag** | Medium | High | Hybrid: own Edge model + frontier-cloud option for Pro · benchmarks reviewed monthly · partnership with Anthropic / OpenAI / Mistral as fallback |
| **Cloud cost blowout** | Medium | Medium | Edge-first architecture targets ≥80% local handling · cloud burst budget per user · efficient caching · regional inference clusters |
| **Battery/thermal complaints** | Medium | High | Device intelligence layer schedules heavy work during charging/Wi-Fi · battery transparency in Privacy Mirror · per-device performance profiles |
| **Misuse: agent sends spam / harasses** | Medium | High | Send-volume rate limits · cross-recipient anomaly detector · refuse to draft hate/harassment content · revoke abusing accounts |
| **Talent risk (too many AI startups competing for engineers)** | High | Medium | Tie compensation to product North Star (UTR), not just equity · remote-first · publish research / open-source non-core components to attract top talent |
| **Dev SDK abuse (malicious app)** | Medium | High | Sandboxed SDK with capability scopes · review process for new actions · per-action permission consent · revocable signed manifests |
| **Currency/India macro** | Medium | Low | Dual pricing; UPI + cards; regional inference cuts cost ×3 in INR |
| **AI bill liability (e.g., booked wrong flight)** | Low | High | Insurance · clear ToS on agent fault model · undo + refund policy · partnership with banks for chargeback support |

### 14.1 Trust framework (the meta-mitigation)

Kairos's defensibility *and* primary risk both stem from being trusted with a user's life context. We therefore treat trust as an **engineering KPI**:

- **Approval-without-edit rate** is a release blocker (>92% required to ship)
- **Undo rate trending down** is a launch criterion
- **Quarterly external privacy audit** is published verbatim
- **"Privacy regressions"** are P0 incidents on par with security regressions

---

➡️ **Continue to** [`04_pitch_deck.md`](./04_pitch_deck.md) for the 15-slide investor / judge deck.
