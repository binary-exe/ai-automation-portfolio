# AetherFlow — Multi-Agent Outbound Pipeline

![Status](https://img.shields.io/badge/status-built%20%26%20run-brightgreen) ![Type](https://img.shields.io/badge/type-multi--agent%20system-blue) ![Stack](https://img.shields.io/badge/n8n-LangChain%20Agents-ff6584) ![LLM](https://img.shields.io/badge/LLM-OpenRouter%20(free%2Fcheap%20tiers)-412991)

**Three cooperating AI agents that take a cold company from "never heard of them" to a personalised, sent email — and then handle the reply.** This is the headline build for *architecting intelligent systems*: true agents with memory, tools, and structured output, not a linear prompt chain.

> **Why it's here:** it's the clearest demonstration of **multi-agent orchestration and its cost** — the exact thing the target role asks to be modelled. The run-cost analysis is baked into the workflow itself.

---

## The Challenge

Outbound prospecting is three jobs stacked on one person: **find** plausible companies, **research and qualify** each one, then **write something personal enough to earn a reply** — and keep track of who replied. Done by hand it's a full-time grind that doesn't scale; done with a single mega-prompt it produces generic spam that gets ignored and burns the sending domain.

The goal: an unattended system that runs the whole loop with enough per-lead intelligence that each email reads as if a human researched it — while keeping the LLM bill in the tens of dollars, not thousands.

## The Applied Solution

Four stages, each on its own trigger, sharing one Airtable as the system of record. The three agents are **true n8n LangChain agents** — each has a chat model, scoped memory, typed tools it chooses to call, and an output parser that enforces JSON.

```mermaid
flowchart TD
    subgraph S0["① Scraper · daily 02:00 UTC"]
        A1[Schedule] --> A2[Rotate segment by day]
        A2 --> A3[Apify scraper] --> A4[Split pages]
        A4 --> A5["Extract Lead — LLM chain"]
        A5 --> A6[Normalize lead] --> A7{Valid?}
        A7 -->|yes| A8[Dedup search Airtable] --> A9{Duplicate?}
        A9 -->|no| A10[Create lead] 
    end
    subgraph S1["② Agent 1 · Qualifier · every 15 min"]
        B1[Fetch new leads] --> B2{Any new?}
        B2 -->|yes| B3["Agent: qualify<br/>+ fetch-homepage tool<br/>+ window memory<br/>+ output parser"]
        B3 --> B4[Update lead: scored + segmented]
    end
    subgraph S2["③ Agent 2 · Composer · every 30 min"]
        C1[Fetch ready leads] --> C2[Derive stage]
        C2 --> C3["Agent: write email<br/>+ read-segment-playbook tool<br/>+ read-lead-history tool<br/>+ output parser"]
        C3 --> C4{Compose OK?}
        C4 -->|yes| C5[Send via Gmail] --> C6[Update lead]
    end
    subgraph S3["④ Agent 3 · Responder · on inbound email"]
        D1[Gmail trigger] --> D2{Valid sender?}
        D2 -->|yes| D3[Find lead] --> D4["Agent: classify reply<br/>+ read-lead-history tool<br/>+ thread memory"]
    end
    A10 -.writes.-> B1
    B4 -.writes.-> C1
    C6 -.writes.-> D1
```

**Walkthrough:** the scraper rotates through 6 audience segments (one per day), pulls pages via Apify, and uses an LLM *chain* (pure extraction — no tools needed, so no agent overhead) to pull a clean lead, which is validated and deduped before it ever hits the database. **Agent 1** picks up new leads, can *fetch the company homepage as a tool* when the title and name alone aren't enough to classify, and writes back a score and segment. **Agent 2** composes the email — it's required to read a **segment playbook** tool for voice and to read **prior emails** so a follow-up never repeats itself, with hard rules against fabricated metrics and banned buzzwords. **Agent 3** watches the inbox and classifies replies with the lead's history in context.

## Key Engineering Decisions

- **Agents vs. chain, chosen deliberately.** Extraction is a *chain* (one call, no tools) because it doesn't need to reason or act. Qualifying, composing, and replying are *agents* because they do. Using an agent where a chain suffices is a common way to 3× a bill for nothing — so I didn't.
- **Memory scoped per-lead** (session key = record ID) so a retry or a follow-up has the right context and never bleeds across leads.
- **Output parsers enforce JSON at the agent boundary** — no regex scraping of free-text model output, which is the #1 source of flaky automations.
- **Dedup before write**, keyed on email/domain, so the scheduled scraper is safe to run forever without polluting the database.
- **Anti-spam guardrails in the prompt**: every email must personalise beyond the first name, must include an unsubscribe line, and is forbidden from inventing facts — protecting deliverability and trust.

## The Impact (modelled estimate)

> Estimate at the design point of **50 leads/day**, stated assumptions — not a measured result.

- Removes the manual **source → research → qualify → personalise** loop that otherwise consumes an SDR's day, across ~50 leads daily.
- Each email is individually researched (homepage-aware, segment-aware, history-aware), so throughput rises **without** collapsing to generic spam.
- Reply handling keeps the system responsive without a human watching the inbox.

## What It Costs to Run

The cost note is embedded in the workflow's own README sticky note — here it is, modelled:

| Component | Calls/volume | Est. monthly cost |
|---|---|---|
| Agent 1 (Qualifier) | ~50/day, free-tier model | **~$0** |
| Agent 2 (Composer) | ~2–3 calls × 50/day = 100–150/day, cheap model | **~$15–25** |
| Agent 3 (Responder) | replies only (~5/day) | **~$5** |
| Apify scraping + email infra (domains/workspace) | — | **~$30–60** |
| **Total** | | **~$60–100 / mo** |

The multi-agent multiplier (2–3 calls per agent task) is the number most people miss. It's contained here by **routing the high-volume reasoning to free/cheap tiers** and reserving spend for the one agent (Composer) where quality directly drives replies. See [`../docs/ai-economics-and-roi.md`](../docs/ai-economics-and-roi.md).

## Deployment & Scalability

- **Triggers:** one schedule per stage (daily / 15 min / 30 min) + an event trigger (inbound email) — so each stage scales independently.
- **Scales by:** segment rotation spreads scraping load across the week; batching processes leads in groups; per-stage waits respect API limits.
- **Where it runs:** any n8n instance (self-hosted or cloud) + Airtable + an Apify account + a Google Workspace for sending.
- **Guardrails for go-live:** the build ships with a pre-flight checklist (warm domains, SPF/DKIM/DMARC, keep auto-send off for the first 50 sends) — because a deliverability mistake is more expensive than any LLM bill.

## How This Applies to an Advisory / Comms Firm

The same architecture is a **media-monitoring and research engine**: swap "scrape companies → extract leads" for "scrape coverage → extract structured insights," and the qualify/compose agents become *summarise and draft a briefing*. The patterns — autonomous research, structured extraction at scale, multi-agent cost control — transfer directly to briefing automation and media monitoring.

📄 **[Sanitised workflow JSON](./workflow.json)** — importable into n8n; all credentials and IDs replaced with labelled placeholders.
