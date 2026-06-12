# 3Distica — Bilingual AI Sales Agent + Automated RFQ

![Status](https://img.shields.io/badge/status-delivered%20·%20client%20work-brightgreen) ![Type](https://img.shields.io/badge/type-agentic%20AI%20%2B%20doc%20generation-blue) ![Lang](https://img.shields.io/badge/bilingual-EN%20%2F%20AR-success) ![Stack](https://img.shields.io/badge/n8n-LangChain%20Agent-ff6584)

**A conversational AI agent for a Dubai 3D-printing & fabrication studio that qualifies website inquiries in English or Arabic, captures the lead silently, and auto-generates and emails a branded RFQ PDF — end to end, no human in the loop.**

> **Why it's here:** it's the cleanest example of the **intake → structured data → generated document** pattern, with real tool-calling and memory. That pattern is exactly what *briefing automation* and *RFP-response drafting* need.

---

## The Challenge

3Distica (Jebel Ali, Dubai) gets website inquiries for 3D printing, CNC, laser cutting, and fabrication. Each one needs **qualifying** — what service, what dimensions, what material, what quantity, what timeline — and then a **Request for Quotation** drafted before the production team can price it. Done manually that's slow, only happens in office hours, and every minute of delay on an inbound quote costs conversions. Worse, a bot that *feels* like a bot loses a premium client on the first message.

## The Applied Solution

A LangChain agent on a webhook holds a warm, **one-question-at-a-time** conversation in the visitor's language, silently persists the lead, and — once it has enough — calls a **separate RFQ-generator workflow** as a tool to render and email a branded PDF.

```mermaid
flowchart TD
    subgraph CHAT["Conversational agent · live on the website"]
        W[Webhook: visitor message] --> AG["AI Agent — Distica"]
        LLM[OpenRouter chat model] --- AG
        MEM[(Postgres chat memory<br/>keyed per session)] --- AG
        AG -->|silent, background| T1["save_lead → Supabase"]
        AG -->|when fields complete| T2["call RFQ Generator"]
        AG --> R[Respond to visitor]
    end
    subgraph RFQ["RFQ Generator · reusable sub-workflow"]
        E1[Receive fields] --> E2[Make RFQ number + timestamp]
        E2 --> E3[PDFMonkey: render PDF] --> E4[Wait for render]
        E4 --> E5[Fetch finished PDF] --> E6[Gmail: send branded download]
    end
    T2 -.invokes.-> E1
```

**Walkthrough:** the agent's system prompt makes it behave like a helpful colleague — acknowledge, then ask **one** thing; never invent prices or lead times; reply in English or Arabic to match the visitor. Two tools are wired in. `save_lead` writes to Supabase **silently** (the visitor never sees "I'm saving your info" — saving is an internal action, not a milestone). When it has name, email, service, and enough spec, it calls the **RFQ Generator** sub-workflow, which mints an RFQ number, renders a branded PDF via PDFMonkey, waits for the async render, fetches it, and emails the visitor a styled download link.

## Key Engineering Decisions

- **Tool-calling with structured extraction.** The agent populates each RFQ/lead field via `$fromAI(...)` with a natural-language description per field — the model fills the schema, n8n gets clean typed data.
- **Memory keyed per session** (Postgres) so the conversation is coherent across turns and survives retries.
- **Silent background actions.** A deliberate UX rule in the prompt: never narrate saving or "databases." The visitor only hears the outcome they care about ("your RFQ has been emailed"). Small detail, big trust difference.
- **Sub-workflow orchestration.** Document generation is its own reusable workflow, callable by the agent (or anything else) — separation of concerns, and the async **create → wait → fetch → deliver** pattern handles PDFMonkey's render lag correctly.
- **Call-exactly-once guards** in the tool descriptions stop the agent re-sending an RFQ on a chatty conversation.

## The Impact (modelled estimate)

> Assumptions: ~150 inquiries/month; ~35 min each to qualify + draft an RFQ manually; ~$15/hr loaded. Illustrative, for review against real volumes.

- **~85 hours/month** of qualification + document drafting handled without a human.
- **Instant, 24/7, bilingual** first response — the speed-to-lead that drives quote conversion (counted as upside, not in the headline).
- Every lead lands in the database structured and ready for the sales team, whether or not anyone was online.

## What It Costs to Run

| Component | Choice | Est. monthly cost |
|---|---|---|
| LLM (qualification dialogue) | **Free-tier** open model via OpenRouter, by design | **~$0** |
| PDF rendering (PDFMonkey) | free / low tier | ~$0–10 |
| Database (Supabase) + email (Gmail) | free tiers | ~$0 |
| **Total** | | **< ~$20 / mo** |

The headline economic decision: a sales-qualification chat **does not need a flagship model**, so it doesn't use one. Picking the tier to fit the task is why the value-to-cost ratio here is enormous. See [`../docs/ai-economics-and-roi.md`](../docs/ai-economics-and-roi.md).

## Deployment & Scalability

- **Trigger:** webhook — drops into any website chat widget; CORS-open response node returns `{reply, sessionId}`.
- **Scales by:** session-keyed memory means unlimited concurrent visitors with isolated context; the RFQ generator is stateless and parallel-safe.
- **Where it runs:** n8n + Supabase + an LLM provider + PDFMonkey + a Gmail/Workspace sender.

## How This Applies to an Advisory / Comms Firm

This *is* briefing/RFP automation in a different costume. **Conversational (or form) intake → structured fields → an auto-generated, branded document, emailed on completion** is precisely the shape of: drafting a first-pass RFP response from a brief, assembling a stakeholder briefing pack, or turning an intake form into a formatted proposal. The bilingual EN/AR capability maps directly onto a Gulf firm working across Arabic and English.

📄 **Sanitised workflows:** [chat-agent.json](./chat-agent.json) · [rfq-generator.json](./rfq-generator.json) — importable; all credentials and IDs are labelled placeholders.
