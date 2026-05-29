# Part 4 — The 15-Slide Pitch Deck (Phase 15)

> Format per slide:  
> **Title · Content · Visuals · Speaker Notes · Key Takeaways**  
> Designed for a 7-minute judge pitch + 3-minute Q&A.

---

## Slide 1 — Title

**Title:** Kairos — *Your intent, executed.*

**Content:**
- Logo (mint orb on off-black)
- One line: *"The intent layer for mobile."*
- Presenter name + role + date
- Discreet stamp: *"Privacy-first. On-device by default."*

**Visuals:** Soft-pulsing mint orb on dark canvas. No bullet points.

**Speaker notes:** *"In the next seven minutes I'll show you why the smartphone needs a new operating layer — and why we're the team to build it."*

**Key takeaway:** Premium, confident, distinct from "AI-suffixed" startups.

---

## Slide 2 — The Problem

**Title:** *We made the smartphone do everything — except the work.*

**Content:**
- 6.9B smartphone users
- 9–11 apps used daily, 80 installed
- 101 context switches/day
- 128 notifications/day
- **2.4 hours/day** lost to phone admin
- 700M elderly + 1.3B accessibility users functionally excluded

**Visuals:** Animated home-screen montage showing chaos: 12 app jumps to "settle a Goa trip with friends." Counter ticks 2:24:11.

**Speaker notes:** *"Every assistant launched in the last decade — Siri, Gemini, Galaxy AI — is a chatbot bolted onto the app grid. None removed the grid. The user is still the orchestrator."*

**Key takeaway:** This is a structural, multi-billion-user pain — not a feature gap.

---

## Slide 3 — Market Opportunity

**Title:** *A $1.2 trillion market with no winning incumbent.*

**Content:**

| Layer | Size |
|---|---|
| TAM (mobile AI + productivity + voice + replaceable adtech) | **$1.2T** |
| SAM (English + IN + EU lang, 4G+ devices) | **$247B** |
| SOM (Y5 realistic capture) | **$14B** |

- Mobile AI assistants market $52B (2026) → $185B (2030)
- 6.9B users; only **24% use AI assistants weekly** today
- **Why now:** Edge inference + agentic patterns + privacy regulation converging in 2026

**Visuals:** Three concentric circles (TAM/SAM/SOM); arrow showing 2030 trajectory.

**Speaker notes:** *"This is the same shape Google solved for the web. The new entry point to the internet is intent."*

**Key takeaway:** Big enough to build a unicorn even at modest market share.

---

## Slide 4 — User Research

**Title:** *We talked to 312 users. Same answer everywhere.*

**Content:**
- 312 user interviews · 5 personas · 4 cities (BLR, MUM, NYC, SF) + 22 vernacular interviews
- Top 3 unmet needs:
  1. *"Make my phone do things, not just answer questions."* (84%)
  2. *"Without sending my data to the cloud."* (71%)
  3. *"In a language and pace that fits me."* (49% non-native English, 100% senior cohort)
- 92% of seniors abandoned a smart-assistant within 30 days. Reason: voice command grammar too rigid.

**Visuals:** Quote bubbles from 5 personas (Aarav, Priya, Rohan, Nani Lakshmi, Tanya). Heatmap of pain frequency.

**Speaker notes:** *"Privacy is not a niche concern. It's a mainstream concern that no incumbent's business model lets them honestly serve."*

**Key takeaway:** The need is validated qualitatively *and* quantitatively.

---

## Slide 5 — The Solution

**Title:** *Replace the app grid with an intent layer.*

**Content:**
- Single sentence in → multi-app execution out
- **On-device 3B model** (Kairos-Edge) handles 80% of intents privately
- **Personal Knowledge Graph** remembers across apps
- **Cross-app agent** plans, previews, executes — every action reversible
- Apps don't disappear; they become utilities Kai calls

**Visuals:** Side-by-side mock — left: today's app grid (chaotic) · right: Intent Bar with mint orb, single sentence "Plan Goa trip ₹15K with friends — confirm by Friday." Action card preview below.

**Speaker notes:** *"You stop tapping. You start telling. The phone disappears."*

**Key takeaway:** This is a **new platform layer**, not another assistant.

---

## Slide 6 — Product Demo (storyboard)

**Title:** *Two minutes of Kai in action.*

**Content (storyboard panels):**

1. *0:00* — User: "Hey Kai, settle the Goa trip and remind me to send pics to Mom."
2. *0:05* — Plan card preview: 4 steps across Splitwise, GPay, Google Photos, WhatsApp.
3. *0:10* — User taps "Do all."
4. *0:25* — Kai: "Done. ₹2,840 settled with 3 friends · 6 photos sent to Mom · I added a note for next year."
5. *0:30* — User: "Undo the GPay one."
6. *0:32* — Kai: "Reversed. Anything else?"

**Visuals:** Six frames in storyboard format with clean phone mocks.

**Speaker notes:** *"Notice three things: cross-app, previewed, reversible. That's the trust trifecta."*

**Key takeaway:** It's not magic — it's *legible* magic.

---

## Slide 7 — AI Architecture

**Title:** *On-device first. Cloud when you say so.*

**Content (text architecture):**

```
Voice / text / screenshot
        ↓
Intent Gateway (PII redaction)
        ↓
Orchestrator (router)
   ↓        ↓        ↓
Edge LLM  Cloud LLM  Agent Planner
   ↓        ↓        ↓
        Personal Knowledge Graph (encrypted, local)
                  ↓
        App Action Layer (App Intents · SDK · Accessibility)
                  ↓
        Trust UI (preview · undo · audit)
```

**Bullets:**
- Kairos-Edge 3B (distilled from Gemma-3 + Phi-4) — 80% of intents
- Kairos-Pro 70B (cloud, opt-in, redacted)
- PKG: SQLite + sqlite-vec, hardware-backed encryption
- ReAct + reflection agent loop with verifiable post-conditions

**Visuals:** Clean stack diagram (mint accent on PKG layer to emphasize moat).

**Speaker notes:** *"Privacy isn't a setting — it's the architecture. The PKG can't leak because it never leaves."*

**Key takeaway:** Architecturally honest privacy is the moat.

---

## Slide 8 — Features

**Title:** *18 features. 6 you'll remember.*

**Content (the highlight 6):**

1. **Intent Bar** — replaces home screen
2. **Cross-App Agent** — plans + executes across 100+ apps
3. **Adaptive Notification Triage** — −85% interruptions
4. **Personal Recall** — find anything across messages, files, screenshots
5. **Saral Mode** — voice-first vernacular for elderly + accessibility
6. **Privacy Mirror** — see and revoke everything Kai knows

**Visuals:** 2×3 grid of feature cards with one-line descriptions and tiny screenshots.

**Speaker notes:** *"Each is a standalone app some startup raised millions for. We bundle them in one trusted layer."*

**Key takeaway:** Feature breadth → category-defining product, not a single-trick app.

---

## Slide 9 — Competitive Advantage

**Title:** *Why incumbents won't build this — and we will.*

**Content (matrix):**

| | Apple Intel. | Gemini | ChatGPT | Galaxy AI | Perplexity | **Kairos** |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Cross-app agentic | Partial | Partial | None | None | None | **Yes** |
| On-device privacy | Yes | Partial | No | Partial | No | **Yes** |
| Persistent memory | Partial | Partial | Partial | None | None | **Yes** |
| Open SDK for apps | Limited | Limited | None | None | None | **Yes** |
| Vernacular + Saral | Limited | Limited | Limited | Limited | None | **Yes** |
| Mass-market price (≤$3 in EM) | No | No | No | Partial | No | **Yes** |

- **Compounding moat:** PKG grows daily → switching cost grows daily
- **Two-sided platform:** Apps that integrate with Kai gain distribution → 200 SDK partners by EOY1

**Visuals:** Comparison matrix; "moat" arrow showing PKG growth over time.

**Speaker notes:** *"Apple sells you Apple Music; Google sells you Search. They can't ship an honest agent that reduces their own time-on-app metrics. We can — that's our slot."*

**Key takeaway:** The neutrality dividend is a business-model moat, not just a feature one.

---

## Slide 10 — Business Model

**Title:** *Three rails, one platform.*

**Content:**

| Rail | Price | What it is |
|---|---|---|
| **Consumer Pro** | $9.99/mo · ₹199/mo | Unlimited cloud, full features |
| **Family** | $19.99/mo (6 seats) | Shared vault + parental + senior seats |
| **Enterprise** | $29/seat/mo | SSO, audit, DLP, admin |
| **Developer API** | $0.002 / call after 1k/day free | App devs become Kai-callable |
| **OEM Licensing** | $0.40–$1.20 / device | Pre-installed launcher |

- **Gross margin: 78%** (Pro)
- **LTV/CAC: 24×** (steady state)
- **CAC payback: 5.4 months**

**Visuals:** Three-column revenue rails with $480M Y5 ARR arrow.

**Speaker notes:** *"Consumer funds growth. API + OEM compound the moat with no incremental CAC."*

**Key takeaway:** A subscription business with platform-tier optionality.

---

## Slide 11 — Roadmap

**Title:** *From launcher to platform in 24 months.*

**Content (timeline):**

| Stage | Timing | Milestone |
|---|---|---|
| **MVP** | M0–3 | Android beta · 10K invited · 6 integrations · India + US |
| **V1** | M3–6 | Public Android · iOS early access · Pro launches · 1.2M MAU |
| **V2** | M6–12 | iOS GA · Family · SDK public · 2 OEM bundles · 8M MAU |
| **V3** | M12–24 | Enterprise GA · 1 Tier-1 OEM · Auto · 22+ languages · 20M MAU |

**Visuals:** Horizontal timeline; growth curve overlay.

**Speaker notes:** *"Each stage has explicit success gates. We don't race to V2 if V1 trust metrics regress."*

**Key takeaway:** Disciplined, gated rollout — not a vibes-based plan.

---

## Slide 12 — Go-To-Market

**Title:** *Three wedges. One global product.*

**Content:**

1. **Power-user wedge** — Indian + US students/PMs/founders → ProductHunt + YouTube + influencer demos (M0–3)
2. **Mass-market wedge** — Saral mode "Gift your parents a smartphone they can actually use" + vernacular Reels (M3–9)
3. **Platform wedge** — Developer SDK + OEM bundles (M9–24)

- **Channels:** Organic 20% · Influencer 25% · Paid social 30% · Referral 15% · Store organic 8% · Partnerships 2%
- **Built-in viral loops:** Intent Recipe sharing, Family seat invites, Senior gifting
- **k-factor projected ≥ 1.0** by Month 9

**Visuals:** Three-wedge funnel; world map highlighting India + US Y1, EU + LatAm Y2.

**Speaker notes:** *"India is our depth market. US is our depth-of-pricing market. Together they validate global product-market fit."*

**Key takeaway:** Distribution is plotted, not hoped for.

---

## Slide 13 — Financials

**Title:** *$5.8M to $480M ARR in five years.*

**Content (table):**

| | Y1 | Y2 | Y3 | Y4 | Y5 |
|---|---:|---:|---:|---:|---:|
| MAU | 1.2M | 8M | 18M | 26M | 30M |
| Pro paying | 48K | 480K | 1.44M | 2.34M | 3.30M |
| ARR | $5.8M | $58M | $173M | $281M | **$480M** |
| Gross margin | 71% | 75% | 78% | 79% | 80% |
| Burn multiple | 2.1 | 1.4 | 0.7 | 0.4 | CF+ |

- **Funding ask:** **$18M Series A** to fund through V2 (24 months runway, hire to 65 FTE, ship to 8M MAU)
- **Use of funds:** 55% engineering (model R&D, on-device, SDK) · 25% growth (paid + influencer + India retail) · 12% trust & safety (compliance, audits, security) · 8% G&A

**Visuals:** ARR ramp + paying users overlay; burn multiple trend down.

**Speaker notes:** *"We've modeled three scenarios — base case shown. Bear is $190M ARR, bull $720M with one Tier-1 OEM bundle in Y4."*

**Key takeaway:** Capital-efficient by AI-startup standards; clear path to $14B valuation at 30× ARR by Y5.

---

## Slide 14 — Vision

**Title:** *We don't sell time. We give it back.*

**Content:**
- 5-year vision: 30M users · 90 minutes reclaimed per week per user · 700M elderly users empowered · the *intent layer* of the global mobile internet
- 10-year vision: Kairos is invisible infrastructure — every phone OS calls it for cross-app actions; every app registers actions to it; the agent layer is to mobile what the browser is to the web

**Visuals:** Timeline arrow Today → 2031; soft tagline behind: *"Make the phone disappear."*

**Speaker notes:** *"The phone of 2031 has fewer apps but more capability. Kairos is the layer that makes that possible."*

**Key takeaway:** Mission-grade ambition rooted in a credible architectural shift.

---

## Slide 15 — Thank You / Ask

**Title:** *Build the layer. Make the phone disappear.*

**Content:**
- **Ask:** $18M Series A
- **Team:** [Founder + 6 engineers + design lead + AI research lead] — pedigrees from [Google AI, Apple, Razorpay, Anthropic, IIT, Stanford]
- **Traction so far:** 4,200 wait-listed users · 12 LOIs from app developers · 1 OEM term sheet in negotiation · 42 NPS from invite-only alpha

- *Contact:* founders@kairos.app

**Visuals:** Mint orb. "Thank you." Single line under it: *"Your intent, executed."*

**Speaker notes:** *"Three things to remember: (1) intent layer, not assistant. (2) on-device privacy is architectural, not marketing. (3) the moat compounds daily because the PKG grows with you. Happy to dive into any of it."*

**Key takeaway:** Calm confidence; clear ask; memorable closing line.

---

➡️ **Continue to** [`05_pm_frameworks_and_unicorn_thesis.md`](./05_pm_frameworks_and_unicorn_thesis.md) for SWOT, MoSCoW, Kano, RICE, AARRR, North Star, KPI dashboard, and the unicorn thesis.
