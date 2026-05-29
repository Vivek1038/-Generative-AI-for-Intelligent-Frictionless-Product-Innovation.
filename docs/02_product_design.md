# Part 2 — Product Design (Phases 4–9)

---

## PHASE 4 — Product Naming & Vision

### 4.1 Name: **Kairos**

> *Kairos* (καιρός) — ancient Greek for **"the right moment to act."**  
> Distinct from *chronos* (clock time). Our product is about acting at exactly the right moment, on behalf of the user.

**Why this name wins:**

| Criterion | How Kairos delivers |
|---|---|
| Memorable | Two syllables, short vowel + hard consonant, easy in any language |
| Premium-sounding | Greek philosophical lineage — like Stripe (striped), Atlas, Notion |
| AI-centric without being on-the-nose | No "GPT", "AI", "Bot" suffix — ages well past the AI hype cycle |
| Startup-friendly | `.com` recoverable via `kairos.app` / `kairos.ai`; trademarkable in tech category |
| Story-rich | Lets us own a clear narrative: "We don't sell time. We give it back." |

**Agent persona name:** **Kai** — the user-facing voice/avatar of Kairos. Personifying the agent (vs. a brand) builds emotional bond and lowers AI rejection ("Ask Kai" feels like asking a person).

### 4.2 Tagline

> ### *"Your intent, executed."*

Backup taglines for different surfaces:

- Investor deck: *"The intent layer for mobile."*
- Consumer ad: *"Stop tapping. Start telling."*
- Emerging markets: *"Phone Bolo. Kaam Ho Gaya."* (Hindi: "Tell your phone. It's done.")
- Accessibility / Senior: *"For when the phone should listen, not the other way around."*

### 4.3 Vision Statement

> **To make every smartphone in the world feel like a personal chief of staff — so the next billion users get superpowers, not screen time.**

### 4.4 Mission Statement

> **We replace the app grid with an intent layer. Kai listens, plans, and executes across your apps with on-device privacy, so you spend less time operating your phone and more time living your life.**

### 4.5 Core principles (the brand constitution)

1. **Outcome > interface.** The best UI is the one you don't have to use.
2. **Local first, always.** Your data is yours. Cloud is opt-in, per-task.
3. **Show your work.** Every Kai action is auditable, explainable, reversible.
4. **Inclusion is a P0.** Vernacular + accessibility ship in v1, not v3.
5. **No dark patterns.** We win when you put the phone down.

---

## PHASE 5 — Product Definition

### 5.1 Elevator Pitch (60 sec)

> Kairos is the intent layer for mobile. Today, your phone makes you do all the work — open Uber, switch to Calendar, jump to WhatsApp, back to Gmail — 101 times a day. We replace that with **Kai**, an on-device AI agent that takes a single instruction like *"reschedule my dentist to next week and tell Mom I'll be late for dinner,"* and executes it across every app on your phone, in seconds, without sending your data to the cloud. We launch as an Android launcher, expand to iOS via App Intents, and license to OEMs. We monetize through Pro subscriptions, family plans, and a developer API. Our compounding moat is the personal knowledge graph — every day of use makes Kai smarter and harder to leave. We're going after a $1.2 trillion market with the first product that finally makes the phone disappear.

### 5.2 Product Description

Kairos is a **multi-agent operating layer** that sits above your apps. It is delivered as:

- An **Android launcher** (replaces the home screen)
- An **iOS app** (uses App Intents + Shortcuts + Live Activities to span apps)
- A **Developer SDK** so any third-party app exposes actions Kai can call
- An **OEM bundle** for partners (Nothing, OnePlus, Realme, Motorola, Lava)

It uses an **on-device 3B foundation model** for routine intents and a **larger cloud model** (consented bursts) for complex reasoning. It maintains a **personal knowledge graph** — your contacts, calendar, files, screenshots, voice memos, app actions — encrypted and local. Kai is the conversational interface; Kairos is the system.

### 5.3 Value Proposition Canvas

| Customer Job | Pain | Gain | Kairos delivers |
|---|---|---|---|
| Get things done quickly on phone | Too many apps, too many taps | Save 1–2 hrs/day | Single-sentence intent → multi-app execution |
| Stay on top of life admin | Forgotten tasks, missed messages | Peace of mind | Kai remembers, drafts, schedules, follows up |
| Use phone safely & privately | Cloud AI sees everything | Privacy assurance | On-device by default, zero-knowledge cloud |
| Help non-tech-savvy family members | Can't navigate apps | Inclusion | Voice-first vernacular Saral mode |
| Coordinate work + life across apps | Context switching cost | Focus | Persistent context graph across all apps |

### 5.4 Key Differentiators

| # | Differentiator | Why competitors can't copy |
|---|---|---|
| 1 | **Intent-OS layer**, not chatbot | Apple/Google can't fully cannibalize their app stores |
| 2 | **On-device personal graph** | Cloud incumbents won't kill cloud margins |
| 3 | **Cross-app agentic execution via SDK** | Requires neutrality; conflicted with platform owners |
| 4 | **Privacy-by-construction (zero-knowledge cloud)** | Architecture choice, not a setting |
| 5 | **Vernacular + Saral (senior) mode in v1** | Big tech treats EM/elderly as last priority |
| 6 | **Reversible, auditable agent actions** | Trust UI is a 6+ month engineering investment |
| 7 | **Compounding moat: knowledge graph** | Switching cost grows daily; export-but-not-leak design |

### 5.5 USP

> **The only AI on your phone that does the work, remembers everything that matters, and never sends your secrets to the cloud.**

### 5.6 User Personas

#### Persona 1 — **Aarav, 21, College Student (Bengaluru)**
- **Demographics:** 3rd-year CS, hostel resident, mid-range Android (Realme), ₹15K/mo allowance
- **Goals:** Track classes & assignments, summarize lectures, find part-time gigs, manage social life
- **Pain Points:** 200+ WhatsApp groups, can't find one PDF in chaos, Insta/YouTube black hole, deadlines forgotten
- **Expected Outcomes:** *"Kai finds my DBMS notes from last semester, summarizes today's recorded lecture, blocks Insta after 11 pm, and reminds me to apply for the internship Mom mentioned."*

#### Persona 2 — **Priya, 32, Working Professional / Product Marketer (Mumbai)**
- **Demographics:** Senior IC at a SaaS company, iPhone 15, married, no kids, hybrid work
- **Goals:** Inbox zero by 9 am, hit deadlines, prep for meetings without overtime
- **Pain Points:** 200+ Slack pings, 40-email backlog, calendar bingo, loses context between meetings
- **Expected Outcomes:** *"Kai briefs me on every meeting in 30 sec, drafts replies in my voice, finds the deck I shared with the design team last quarter, and tells me which 5 of today's 23 Slack threads actually need my reply."*

#### Persona 3 — **Rohan, 28, Founder / Bootstrapped SaaS (Delhi NCR)**
- **Demographics:** 8-person team, juggling sales + product + ops, OnePlus + iPad, 70-hr work weeks
- **Goals:** Hit MRR target, never drop a customer ball, recruit 2 more engineers
- **Pain Points:** Context-switching kills him; investor follow-ups slip; demo prep eats Sundays
- **Expected Outcomes:** *"Kai turns my voice notes into investor updates, follows up on stalled deals, drafts outreach to candidates from LinkedIn screenshots, and protects my deep-work blocks from anyone except my co-founder."*

#### Persona 4 — **Nani Lakshmi, 67, Elderly User (Hyderabad)**
- **Demographics:** Retired teacher, lives alone, basic Android (smartphone for 3 yrs), Telugu primary, English limited
- **Goals:** Talk to grandkids, pay bills, book doctor appts, read news
- **Pain Points:** Tiny text, scary popups, fraud calls, can't find apps after updates, OTPs confusing
- **Expected Outcomes:** *"Kai (in Telugu) reads my messages aloud, blocks scam calls, books my Apollo appointment, and reminds me to take BP meds — all by voice. I never have to find an app icon."*

#### Persona 5 — **Tanya, 25, Content Creator (Lifestyle, 200K IG followers)**
- **Demographics:** Solo creator + 1 editor, iPhone 15 Pro Max, MacBook, Bangalore
- **Goals:** Ship 5 reels/week, respond to brand DMs in <24 hrs, repurpose content cross-platform
- **Pain Points:** Sponsor inboxes scattered across IG, email, WhatsApp; finding old B-roll; caption fatigue
- **Expected Outcomes:** *"Kai pulls every brand DM into one inbox, drafts pitches in my tone, finds the B-roll from Goa April 2024, and generates 5 caption variants per post for IG, X, and YouTube Shorts."*

---

## PHASE 6 — AI Architecture

### 6.1 Architecture overview (textual diagram)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         USER INPUT (multimodal)                           │
│   Voice • Text • Camera • Screenshot • Wearable • Notification context    │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                       INTENT GATEWAY (on-device)                          │
│  Speech-to-text  •  Wake word  •  PII redaction  •  Intent classifier     │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                       ORCHESTRATOR ("Kai Core")                           │
│   Decides: on-device handle?  →  cloud burst?  →  agent plan needed?      │
└──────────────────────────────────────────────────────────────────────────┘
        │                          │                         │
        ▼                          ▼                         ▼
┌────────────────────┐   ┌────────────────────┐   ┌──────────────────────┐
│ ON-DEVICE LLM      │   │ CLOUD LLM (opt-in) │   │ AGENT PLANNER        │
│ Kairos-Edge 3B     │   │ Kairos-Pro / GPT-5 │   │ ReAct + tool-calling │
│ ~25 tok/s on flag- │   │ /Claude/Gemini Pro │   │ Multi-step DAG       │
│ ship; 12 tok/s on  │   │ Used only when     │   │ Dispatches to App    │
│ mid-range          │   │ user consents      │   │ Action Layer         │
└────────────────────┘   └────────────────────┘   └──────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                     PERSONAL KNOWLEDGE GRAPH (PKG)                        │
│   Local SQLite + vector DB (sqlite-vec)                                   │
│   Nodes: people, places, events, files, threads, app actions             │
│   Edges: temporal, social, semantic                                      │
│   Encrypted at rest with hardware-backed key (TEE / Secure Enclave)       │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                    APP ACTION LAYER (the "hands")                         │
│   Android: App Actions, Accessibility Services (consented), Intents       │
│   iOS: App Intents, Shortcuts, EventKit, MessageKit                       │
│   Web: Headless browser sandbox (cloud) for non-integrated services       │
│   Third-party: Kairos SDK (function-callable manifests)                   │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                  TRUST & EXPLAINABILITY UI                                │
│   Action preview  •  One-tap revert  •  "Why did Kai do this?"            │
│   Memory timeline  •  Per-memory delete  •  Consent ledger                │
└──────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Layer-by-layer specification

#### A) LLM Layer

| Tier | Model | Where | When used | Why |
|---|---|---|---|---|
| **Edge** | **Kairos-Edge 3B** (distilled from Gemma-3 + Phi-4 + custom RLHF) | On-device, NPU/GPU | 80% of intents (replies, summaries, simple actions) | Privacy + latency + battery |
| **Pro** | **Kairos-Pro 70B** (fine-tuned Llama-3.3 + tool-use RLAIF) | Our cloud (EU, IN, US regions) | Long reasoning, multi-step research | Cost-controlled bursts |
| **Frontier** | GPT-5 / Claude / Gemini Ultra (API) | Hyperscaler | Optional "Best Brain" for Pro+ users | Hedge against own-model lag |

**Inputs:** text, audio, screenshot, image, contextual metadata (calendar, location, recent apps)
**Outputs:** structured JSON action plans + natural language responses
**Routing logic:** A small (300M) **router model** runs first; classifies intent → picks tier → enforces redaction policy.

#### B) Agent Layer

- **Pattern:** ReAct + plan-and-execute hybrid + reflection
- **Tool registry:** Each callable function (sendMessage, bookCab, addEvent, payBill, summarizeThread) is described in a JSON manifest. Apps register via the Kairos SDK or are inferred via Accessibility/App Actions.
- **Planning:** The agent emits a **DAG** (directed acyclic graph) of steps with explicit dependencies; user can approve all-at-once or step-by-step.
- **Reflection:** After each action, agent verifies success against expected post-conditions; rolls back if drift detected.
- **Sandboxed execution:** Each step runs with least privilege; permissions per-domain.

#### C) Memory Layer (Personal Knowledge Graph)

- **Storage:** Local SQLite + `sqlite-vec` for embeddings + encrypted file blobs
- **Schema:**
  - **Entities:** `Person`, `Place`, `Event`, `File`, `Thread`, `Transaction`, `App`, `Goal`
  - **Relations:** `mentions`, `attended_with`, `paid_for`, `replied_to`, `derived_from`
  - **Episodic memory:** time-stamped event log of every Kai action
- **Retrieval:** Hybrid (BM25 + vector + graph hops) — RAG queries the PKG before any cloud burst
- **Privacy:** Hardware-backed encryption keys; nothing leaves device unless explicitly approved per-task; cloud queries get **redacted** payloads (PII tokens replaced with placeholders, mapped back on-device after response)

#### D) Recommendation Engine

- **Inputs:** PKG + temporal patterns + location + calendar
- **Outputs:** Proactive suggestion cards ("Order coffee?" 8:55 am Mon–Fri based on history)
- **Algorithm:** Lightweight on-device contextual bandit + LLM rationale generator
- **Anti-pattern guard:** Suggestions are **ranked by user time saved**, not engagement — North Star directly feeds the ranker

#### E) Personalization Engine

- **Federated learning:** Aggregated gradients (DP-SGD with ε=2.0) shipped only when user opts in
- **Local fine-tuning:** LoRA adapters trained nightly on anonymized device data for tone/voice
- **Preference learning:** Implicit signals (which suggestions user accepts, edits, rejects) train a local reward model

#### F) Context Engine

- **Real-time signals:** location, motion, calendar, recent apps, screen content (with permission), connected devices
- **Semantic state:** "in meeting", "commuting", "winding down", "with family" — inferred 24/7 with on-device classifier
- **Used by:** notification triage, suggestion ranking, voice activation sensitivity, battery scheduler

#### G) Device Intelligence Layer

- **Battery scheduler:** Heavy LLM jobs deferred to charging + Wi-Fi when latency permits
- **Thermal manager:** Throttles inference to keep device <40°C
- **Network optimizer:** Batches cloud calls; uses cached embeddings opportunistically

### 6.3 Data flow (end-to-end example)

> User says: *"Reschedule my dentist appointment to next Tuesday morning and tell Aarav I'll pick him up at 6."*

1. **Intent Gateway** — wake word "Hey Kai" → STT (on-device Whisper-tiny tuned) → text
2. **Router** — classifies as "multi-action, relational" → routes to Edge LLM with PKG context
3. **Kairos-Edge** — generates plan JSON:
   ```json
   {
     "steps": [
       {"app": "Calendar", "action": "find_event", "query": "dentist"},
       {"app": "Calendar", "action": "reschedule", "to": "2026-06-02 09:00"},
       {"app": "Practo", "action": "update_appointment", "ref": "<event_id>"},
       {"app": "WhatsApp", "action": "send_message", "to": "Aarav (son)", "text": "Picking you up at 6"}
     ]
   }
   ```
4. **Agent Layer** — validates each step against tool registry; surfaces preview to user; user taps "Do all"
5. **App Action Layer** — executes via App Intents (iOS) / Accessibility + Intents (Android) / Practo SDK
6. **PKG** — logs episodic event; updates `Aarav` node's last-contact timestamp
7. **Trust UI** — shows summary card: 3 actions completed, 1 awaiting Practo confirmation; user can tap "undo last" within 60 sec

### 6.4 Model selection & fine-tuning strategy

| Goal | Approach |
|---|---|
| Edge model competence | Distill Gemma-3-2B with multi-teacher (Claude 3.5 + GPT-4o + Llama-3) on agentic + tool-calling traces |
| Tool-use reliability | RLAIF on synthetic plan-execute-verify episodes; reward = % of plans whose post-conditions verify |
| Personalization | Per-user LoRA adapters trained locally on device's last 30 days of interactions |
| Vernacular | Fine-tune on Sangraha (~250B tokens of 22 Indian languages, AI4Bharat) + paraphrased agentic data |
| Safety | Constitutional AI filter at the orchestrator boundary; refuses destructive actions without 2nd-factor confirm |

### 6.5 RAG implementation

- **Index:** Every PKG node + every chunk of file content (256-token chunks, overlap 32) embedded with `gte-small` (on device)
- **Retriever:** Hybrid (BM25 + cosine + graph-walk for relationships) → top-20 reranked by tiny on-device cross-encoder → top-5 to LLM
- **Citations:** Every Kai answer surfaces source chips ("From: WhatsApp · Mom · 14 May") — clicks open the original in the source app

### 6.6 Privacy Layer

| Mechanism | What it does | Tier |
|---|---|---|
| On-device by default | 80% of queries never leave device | All users |
| Zero-knowledge cloud | Cloud sees opaque embeddings + redacted text; can't reconstruct PII | All users |
| Hardware-backed encryption | PKG keys in TEE / Secure Enclave; rooted/jailbroken devices flagged | All users |
| Differential privacy | Federated learning with ε≤2.0 | Opt-in |
| Per-memory revoke | User can delete any single memory; agent loses access immediately | All users |
| Consent ledger | Every cloud burst, action, and data share logged & user-viewable | All users |
| **Family Vault** | Shared graph between consenting family members, granular ACLs | Family plan |
| Auditor mode | Export a verifiable log of all AI actions in last 90 days (for enterprise / regulators) | Enterprise |

---

## PHASE 7 — Core Features (18 innovative features)

> Format below: each feature is fast-skimmable for judges. Bolded names are presentation-ready.

### 1. **Intent Bar** (the new home screen)
- **Problem solved:** App grids force humans to manage hierarchy
- **How it works:** A single text/voice bar replaces home; type/say outcome; Kai plans + executes
- **AI used:** Edge LLM + intent classifier + agent planner
- **User benefit:** -60% taps to complete daily intents
- **Business benefit:** Defining UX primitive — owns the entry point

### 2. **Predictive Task Agent**
- **Problem:** People forget recurring intents
- **How:** Learns patterns ("every Sunday 7 pm grocery order") + suggests proactively
- **AI:** Contextual bandit + temporal pattern miner + LLM rationale
- **User benefit:** Outsourced executive function
- **Business benefit:** Drives Pro conversion (free has 3 active patterns; Pro unlimited)

### 3. **Universal Intent Engine**
- **Problem:** Each app has a different surface
- **How:** Natural-language → SDK function call across registered apps; fallback to Accessibility-driven UI automation
- **AI:** Tool-calling LLM + UI-grounding model
- **User benefit:** Phone feels unified
- **Business benefit:** Developer SDK creates network effects

### 4. **Smart Context Memory** (Personal Knowledge Graph)
- **Problem:** No app remembers across other apps
- **How:** Local graph DB ingests messages, screenshots, files, voice; auto-links entities
- **AI:** NER + multimodal embedding + graph reasoning
- **User benefit:** "Find that thing Priya sent me last month" finally works
- **Business benefit:** The compounding moat

### 5. **Adaptive Notification Triage** ("Quiet Genius")
- **Problem:** 128 notifs/day, 90% noise
- **How:** Per-notif LLM scoring on (urgency, sender importance, current context) → bundles, summarizes, drafts replies
- **AI:** Edge LLM + sender-importance graph
- **User benefit:** ~85% reduction in interruption count
- **Business benefit:** "Killer feature" for trial conversion

### 6. **Voice-First Saral Mode** (accessibility + elderly)
- **Problem:** Phones are hostile to non-tech users
- **How:** Vernacular voice replaces UI entirely; Kai narrates screens; high-contrast + huge text fallback
- **AI:** ASR fine-tuned on 22 Indian + 8 EU languages; LLM in user's tongue
- **User benefit:** 700M+ elderly + 1.3B people with disabilities included
- **Business benefit:** Family plans (kids gift it to parents)

### 7. **Cross-App Agent**
- **Problem:** Multi-step intents span apps
- **How:** DAG planner orchestrates 2–10 apps in one go; preview + approve all
- **AI:** ReAct + reflection loop + verifier
- **User benefit:** "Plan trip" or "settle expenses" in seconds
- **Business benefit:** Functionality competitors can't copy without ecosystem neutrality

### 8. **Autonomous Scheduling**
- **Problem:** Calendar tetris is exhausting
- **How:** Kai negotiates meeting times via email/WhatsApp on user's behalf; respects deep-work blocks
- **AI:** LLM negotiator + calendar optimizer
- **User benefit:** ~3 hrs/week reclaimed for knowledge workers
- **Business benefit:** Strong B2B / Pro hook

### 9. **AI Decision Assistant**
- **Problem:** Decision fatigue (which restaurant, which flight, which gift)
- **How:** Aggregates choices across apps, weighs against user preferences in PKG, recommends with reasoning
- **AI:** Multi-criteria utility ranking + LLM explainer
- **User benefit:** Less paralysis, better choices
- **Business benefit:** Affiliate revenue (ethically declared in answer chip)

### 10. **Universal Inbox**
- **Problem:** Important messages across IG, email, Slack, WhatsApp, SMS
- **How:** Single triaged feed by intent (action-required / FYI / brand / personal)
- **AI:** Classifier + summarizer + reply drafter in user's tone
- **User benefit:** Inbox-zero across all surfaces
- **Business benefit:** Pro feature; enterprise upsell with team-shared rules

### 11. **Screenshot-to-Action**
- **Problem:** People screenshot to remember; never act on them
- **How:** Each screenshot auto-parsed → actionable card ("Add to calendar?" / "Save as recipe?" / "Pay this bill?")
- **AI:** Multimodal model (Edge) → action proposer
- **User benefit:** Screenshots become tasks, not graveyards
- **Business benefit:** Demo-friendly, viral moment

### 12. **Personal Knowledge Search ("Recall")**
- **Problem:** "Where did I save that?" across apps
- **How:** Natural-language query over PKG ("the doc Rohan shared after the offsite") with citations
- **AI:** Hybrid retrieval + cross-encoder reranker + LLM answer
- **User benefit:** Replaces Spotlight/Google Search for personal memory
- **Business benefit:** Habit-forming; ranks above Search for personal queries

### 13. **AI Action Layer for Developers** (Kairos SDK)
- **Problem:** App devs lose attention to AI assistants
- **How:** Apps register intents (`bookFlight`, `addToList`); when Kai handles a relevant query, the app gets the call + attribution
- **AI:** Tool-calling registry + safety sandbox
- **User benefit:** Best app gets the job, not just first installed
- **Business benefit:** **Two-sided marketplace** + revenue share + lock-in via dev ecosystem

### 14. **Family Vault** (shared, ACL'd PKG)
- **Problem:** Families share calendars, lists, finances — manually
- **How:** Opt-in shared graph; per-node ACLs; agent acts on family-wide intents ("dinner plan tonight")
- **AI:** Multi-actor planner + permission resolver
- **User benefit:** True household OS
- **Business benefit:** Family plan ARPU 2× individual

### 15. **AI Companion Mode** ("Drive / Cook / Walk")
- **Problem:** Hands-busy contexts make phones dangerous or useless
- **How:** Continuous voice session with low-latency TTS; reads, summarizes, dictates, responds — no taps
- **AI:** Streaming ASR + Edge LLM + emotion-aware TTS
- **User benefit:** Phone is genuinely useful while driving / cooking / walking
- **Business benefit:** Wedge for in-car OEM deals (Android Automotive)

### 16. **Reversible Agent Actions** ("Undo Anything")
- **Problem:** Agent mistakes are scary
- **How:** Every action is logged with an inverse plan; one-tap revert within 60 sec, or via voice "Kai, undo that"
- **AI:** Inverse-plan generator + state snapshot
- **User benefit:** Trust to delegate
- **Business benefit:** Differentiator vs. competitors that "just do it"

### 17. **Privacy Mirror Dashboard**
- **Problem:** Users don't know what AI sees
- **How:** Live timeline: "Today Kai accessed your calendar, sent 2 cloud queries (redacted), and added 4 memories." Per-row revoke.
- **AI:** Consent ledger + LLM-generated plain-English summaries
- **User benefit:** Trust through transparency
- **Business benefit:** Marketing moat ("the only honest AI on your phone")

### 18. **Earn-Back Mode** (anti-addiction loop)
- **Problem:** Phone hours steal life
- **How:** Kai tracks intents completed; visualizes "time saved this week"; suggests when to put phone down
- **AI:** Time-saved estimator + nudge generator
- **User benefit:** Reframes phone from time-drain to time-source
- **Business benefit:** PR + brand love + retention metric inversion

---

## PHASE 8 — User Journeys

> Format: **Goal → User Actions → AI Actions → Outcome.** Times approximate.

### Journey 1 — Morning Routine (Priya, 32, PM)

| Step | User Action | Kai Action | Time |
|---|---|---|---|
| 1 | Wakes; says *"Hey Kai, how's my day?"* | Reads aggregated brief: weather, top 3 calendar items, 4 messages flagged urgent, 1 deadline today | 0:00–0:30 |
| 2 | "Move the 11 am to 3, and let Rahul know." | Plans → updates Calendar → drafts WhatsApp to Rahul → previews | 0:30–0:45 |
| 3 | Approves preview | Sends; logs to PKG | 0:45–0:50 |
| 4 | "Order my usual coffee for 9:15 pickup." | Detects "usual" from PKG (almond cappuccino, Third Wave, MG Road); orders via Swiggy; confirms | 0:50–1:10 |
| 5 | Showering, asks Kai to summarize the design review deck | Multimodal summary streamed via TTS; key questions surfaced | While showering |
| **Outcome** | | 5 multi-app intents completed in under 2 min, hands-free, before opening any app | **+27 min reclaimed** |

### Journey 2 — Student Day (Aarav, 21)

| Step | User | Kai | Outcome |
|---|---|---|---|
| 1 | "Find my OS notes from last semester." | Searches PKG → finds 3 PDFs + 1 voice memo | Files surfaced w/ citations |
| 2 | "Summarize the lecture I recorded today." | Whisper-on-device → outline + flashcards | Study-ready notes |
| 3 | "Mom said apply for that internship — find it." | PKG retrieves WhatsApp msg → identifies link → drafts application from resume | Sent w/ approval |
| 4 | At 11 pm | Auto-blocks Insta/YouTube per rule "weeknights ≥11" | Sleep protected |

### Journey 3 — Professional Day (Rohan, 28, Founder)

| Step | User | Kai | Outcome |
|---|---|---|---|
| 1 | Voice memo on commute: investor update thoughts | Transcribed; structured into 4-paragraph email; queued for review | Update drafted |
| 2 | "Who hasn't replied to last week's outreach?" | PKG joins LinkedIn DMs + Gmail + Apollo → list of 9 stalled | List + suggested follow-up drafts |
| 3 | Kai detects 4 hours of context-switching → suggests 90-min focus block | Auto-DND, mutes Slack, drafts Slack status | Deep work protected |
| 4 | Co-founder Slacks "demo broken" — escalated through DND | Bypasses by VIP rule | Critical signal preserved |

### Journey 4 — Travel Planning (Tanya, 25, Creator)

| Step | User | Kai |
|---|---|---|
| 1 | "Plan a 4-day Goa shoot trip with Riya, ₹40K budget." | Pulls past Goa preferences from PKG, queries flights/hotels via cloud, drafts itinerary |
| 2 | Reviews 3 itinerary options | Books flights once approved; adds to Calendar; shares with Riya |
| 3 | On-trip | Uses Companion Mode while driving; drafts brand pitch from a hotel screenshot |
| **Outcome** | | Trip planned + booked in 6 minutes vs. typical 2 hours |

### Journey 5 — Shopping (Priya buying a gift for husband)

| Step | User | Kai |
|---|---|---|
| 1 | "Get something for Arjun's birthday next week, ~₹3K." | Pulls Arjun's interests from PKG (cricket, single-malt, Kindle highlights) |
| 2 | Surfaces 4 options across Amazon, BlueDart, Bira91, Headphone Zone with reasoning | Each option shows source, ETA, price |
| 3 | User picks Kindle case + whisky tasting voucher | Orders both; schedules wrap reminder; logs to gift history |

### Journey 6 — Healthcare (Nani Lakshmi, 67)

| Step | User (Telugu voice) | Kai (Telugu voice) |
|---|---|---|
| 1 | "నాకి ఈ రోజు ఆరోగ్యం బాగాలేదు" ("I don't feel well today") | Asks 3 symptom questions; suggests Apollo telehealth |
| 2 | Kai books appointment | "Appointment at 4 pm with Dr. Reddy, video call. Should I add reminder?" |
| 3 | At 4 pm | Auto-launches video call; reads doctor's notes back after call |
| 4 | Pharmacy prescribed | Auto-orders via 1mg with cash-on-delivery |

### Journey 7 — Productivity Management (Rohan continued)

| Step | User | Kai |
|---|---|---|
| 1 | Friday 5 pm | Auto-generates "Week in review": shipped, blocked, who needs follow-up |
| 2 | User asks "What should I tackle Monday?" | Ranks open threads by deal value × urgency |
| 3 | User says "Block Mon morning for the demo prep." | Calendar blocked, Slack DND scheduled, prep doc opened |

---

## PHASE 9 — UI / UX Design

### 9.1 Design philosophy

1. **The best interaction is no interaction.** Voice + ambient suggestions > taps.
2. **Show the work.** Every Kai action previews before executing. Trust > speed.
3. **One surface, infinite depth.** A single Intent Bar is the front door; every screen is reachable from it.
4. **Calm tech.** Monochrome palette, generous whitespace, subtle motion. No notification badges by default.
5. **Inclusive by default.** Vernacular, voice, large-text mode are first-class — not buried in settings.

### 9.2 Visual language (wireframe-level descriptions)

- **Palette:** Off-black `#0E0E10` background, pearl-white `#F5F5F1` text, single accent `#A9F0D1` (mint = "Kai is thinking/done"); error coral `#FF6F61`.
- **Type:** Inter for UI, Source Serif for Kai's "thoughts" / explanations to humanize.
- **Motion:** Kai's avatar is a soft blurred orb — gentle pulse while listening, slow drift while thinking, settles when done. No anthropomorphic face.
- **Layout:** 16-pt grid, 4-pt spacing scale. One primary action per screen.

### 9.3 Screen Flow

#### Screen 1 — **Onboarding (4 steps, <90 sec)**
- **Purpose:** Explain Kai, set up permissions, run first intent
- **Components:**
  - Splash: "Tell your phone what to do. Kai handles the rest."
  - Permission grant: 5 buttons (notifications, accessibility, contacts, calendar, location) with plain-English "what & why"
  - Voice & language picker (auto-detects from system)
  - Sample intent: "Try saying — *'remind me to drink water every 2 hours.'*"
  - Privacy promise card: "Your data stays on your phone unless you say otherwise."
- **Interaction:** All voice-skippable; user can finish onboarding without typing

#### Screen 2 — **Home Dashboard (Intent Bar)**
- **Purpose:** Single front door. Everything starts here.
- **Components (top → bottom):**
  - Status strip: time, weather, "Kai's been quiet" / "3 things await your review"
  - **Intent Bar** (60% screen height, soft-glowing): voice button, text field, recent intents pill row
  - **Today** card: 3 most-relevant items (next meeting, draft awaiting review, suggestion)
  - **Predictive suggestions** carousel: "Order coffee?", "Reply to Mom?", "Block focus 10–12?"
  - Bottom dock: 4 user-pinned apps + "All Apps" (collapses the grid)
- **Interaction:** Long-press Intent Bar → continuous voice; swipe up → Memory Timeline

#### Screen 3 — **Kai Conversation (Assistant Screen)**
- **Purpose:** Multi-turn dialog with full reasoning visible
- **Components:**
  - User messages right-aligned; Kai responses left with Source Serif
  - **Plan card** when an action is proposed: bulleted steps, per-step "edit" pencil, big "Do it" / "Discard"
  - **Source chips** under any factual answer
  - Mic + image + screenshot input row
- **Interaction:** Tap source chip → opens origin app; tap "Why?" → Kai explains its reasoning

#### Screen 4 — **Context Timeline (Memory)**
- **Purpose:** Browse the personal knowledge graph
- **Components:**
  - Vertical reverse-chrono feed: messages, files, events, Kai actions — all unified
  - Filter chips: People · Places · Files · Actions · Apps
  - **Per-item revoke** ("Forget this") + edit + share
- **Interaction:** Pinch to zoom out → cluster view by entity (person/place); tap an entity → its sub-graph

#### Screen 5 — **Smart Actions Panel**
- **Purpose:** Approve/queue/edit pending agent actions
- **Components:**
  - "Awaiting your nod" stack (preview + Approve / Edit / Discard)
  - "Recently done" list with one-tap **Undo**
  - "Recurring rules" library (add/edit predictive patterns)
- **Interaction:** Swipe right approve, left discard; long-press for full plan diff

#### Screen 6 — **Privacy Dashboard**
- **Purpose:** Live transparency into what Kai sees
- **Components:**
  - **Today's data flow map**: simple Sankey (PKG ↔ Edge LLM ↔ Cloud bursts) with counts
  - "What Kai accessed" per-app list
  - "Cloud queries" log (each redacted-payload viewable)
  - "Forget" button per memory cluster + "Wipe everything" nuclear option (with 24-hr grace)
  - Consent toggles: federated learning, cloud reasoning, family vault, location memory
- **Interaction:** Always reachable from any screen via long-press on Kai's orb

#### Screen 7 — **Settings**
- **Purpose:** Power-user config
- **Components:**
  - **Modes:** Standard · Saral (senior) · Driving · Focus
  - **Voice & language:** primary + secondary language; voice persona (calm / energetic / formal)
  - **Trust limits:** "Kai may auto-execute up to ₹500 / send up to 3 messages without preview"
  - **App permissions:** per-app fine-grained read/write
  - **Subscription:** plan, family seats, billing

### 9.4 Accessibility considerations

- **WCAG 2.2 AA minimum**, pursuing AAA on color contrast and motion
- **Saral Mode**: 200% type, voice-only navigation, simplified vocabulary, no hidden gestures
- **Screen reader native**: every action has a narratable label; Kai is also a screen reader (says what it sees)
- **Vernacular**: 22 Indian + 8 EU languages at v1; 40+ by v2
- **Motor accessibility**: voice + dwell-tap (look at button + 1 sec); switch control compatible
- **Cognitive accessibility**: "Slow mode" with extra confirmation, plain-language explanations, no time-pressured prompts
- **Hearing accessibility**: every TTS reply has caption track; haptic patterns for status

### 9.5 UX principles (the constitution, repeated for designers)

1. **One action per screen.** No "and what else?" walls.
2. **Preview before execute.** Kai never surprises.
3. **Reversibility within 60 seconds.** Every action.
4. **Voice is equal to touch.** Not a downgrade.
5. **Calm beats cool.** No animations for animation's sake.
6. **Transparency is the brand.** Privacy is shown, not promised.

---

➡️ **Continue to** [`03_prd_roadmap_business.md`](./03_prd_roadmap_business.md) for the PRD with 32 user stories, 4-stage roadmap, monetization, GTM, and risks.
