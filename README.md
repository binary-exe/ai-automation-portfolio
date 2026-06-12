<h1 align="center">Abdullah Javaid — AI Automation Engineer & AI Developer</h1>

<p align="center">
  <em>I take an AI use case from "is this even worth building?" to a deployed, documented, cost-modelled system — solo, end to end.</em>
</p>

<p align="center">
  <a href="https://jobiqueue.com">🌐 Live product: jobiqueue.com</a> ·
  <a href="https://github.com/binary-exe">GitHub</a> ·
  <a href="mailto:abdullahjavaid.me@gmail.com">Email</a> ·
  <a href="https://calendly.com/abdullah-javaid-ai-automation">Book a call</a>
  <br/><sub>Dubai / UAE · remote · Top Rated &amp; 100% Job Success on Upwork · GCP ACE certified</sub>
</p>

---

## What I do that's rare

Most AI portfolios show you *that something was built*. This one shows you the **judgement around the build** — because when one person is responsible for a company's AI, the scarce skill isn't wiring an agent. It's knowing **which agents should exist, what they cost to run at scale, and when the right answer is "don't build this."**

So every project here is documented through three lenses the work actually depends on:

> **Interrogate** (is the value real and the run-cost viable?) → **Build** (solo, production-grade) → **Watch the meter** (model the spend, monitor it, choose the cheapest tier that clears the bar).

Two short reads make that concrete:
- 📊 **[AI Economics & ROI](./docs/ai-economics-and-roi.md)** — the model I use to decide what's worth building, with token/API/multi-agent cost maths for every build.
- 🧭 **[Use-Case Prioritisation](./docs/use-case-prioritization.md)** — how I rank a backlog into **build / defer / drop** with reasoning leadership can stand behind.
- 🔧 **[Engineering Patterns](./docs/engineering-patterns.md)** — what makes these production systems, not prototypes.

---

## What this repository proves

| Competency you're evaluating | Where to see it |
|---|---|
| **Architecting intelligent systems** | [AetherFlow](./01-aetherflow-multi-agent-pipeline/) — 3 cooperating agents with memory, tools, structured output; [3Distica](./02-3distica-ai-sales-agent/) — agent + tool-calling + sub-workflow orchestration |
| **AI automation implementation** | All four builds — delivered, solo, end-to-end, in production patterns |
| **Accurate ROI calculation & estimation** | [AI Economics doc](./docs/ai-economics-and-roi.md) + a run-cost table in every README — including the multi-agent cost multiplier most people miss |
| **Deployment & scalability** | [Deltamax](./04-deltamax-timesync-etl/) — rate-limiting, retries, chunking, defensive parsing; [Hamster Garage](./03-hamster-garage-partner-eval/) — pagination, dedup, error capture, cost-at-scale |

---

## The builds

Ordered most-sophisticated-AI → most-production-ops. Each is sanitised and importable into n8n.

| # | Build | What it is | Proves | Run cost (modelled) |
|---|---|---|---|---|
| 01 | **[AetherFlow](./01-aetherflow-multi-agent-pipeline/)** | 3-agent outbound pipeline: scrape → qualify → compose → reply, each a true agent | Multi-agent orchestration & its economics | ~$60–100/mo |
| 02 | **[3Distica](./02-3distica-ai-sales-agent/)** | Bilingual (EN/AR) AI sales agent + auto-generated RFQ PDFs | Agentic intake → structured data → generated document | < ~$20/mo |
| 03 | **[Hamster Garage](./03-hamster-garage-partner-eval/)** | Scores 100s of partners against a brief with structured AI, shortlists | AI scoring at scale = RFP/tender evaluation | ~$0.30 per 1,000 |
| 04 | **[Deltamax](./04-deltamax-timesync-etl/)** | Scheduled time-sync ETL across Hubstaff/Airtable/Sheets | Reliability engineering — and knowing when *not* to use AI | ~$0 |

Each pattern maps directly onto professional-services / advisory workflows — **briefing automation, media monitoring, RFP support, stakeholder reporting** — noted at the bottom of every README.

> **Platform-agnostic by design:** these span OpenAI (`gpt-4o-mini`), OpenRouter (open models on free/cheap tiers), and **no-LLM** automation. The wider work below adds Google **Gemini Nano** (on-device) and **Claude** (this repo was built with Claude Code). The skill is choosing the right tool per use case — and switching as prices and capabilities move.

---

## Beyond n8n — shipped products

When a use case justifies going past workflow automation to a full custom system, I build and deploy those too. Status stated honestly.

- **[JobiQueue](https://jobiqueue.com)** — ✅ **live** AI job-aggregation platform built solo end-to-end: Next.js + FastAPI + Supabase + GPT-4, aggregating 25+ sources and tens of thousands of jobs, with AI ranking and a published Chrome extension. *A deployed AI product with users.* → [`jobscoutai`](https://github.com/binary-exe/jobscoutai)
- **RevOps Autopilot** — multi-tenant HubSpot SaaS on GCP (NestJS + Next.js + worker; Cloud Run / Tasks / SQL / Scheduler; **Terraform IaC**; OAuth, webhook validation, routing engine, audit logs). *Built; not currently deployed (runs on paid GCP).* → [`revops-autopilot-mvp`](https://github.com/binary-exe/revops-autopilot-mvp)
- **PR-Pilot** — Chrome MV3 extension on **Chrome built-in AI / Gemini Nano** (Summarizer, Prompt, Translator, Proofreader, Rewriter) with schema-validated output and a Firebase AI Logic fallback. *In development.* → [`pr-pilot`](https://github.com/binary-exe/pr-pilot)
- **LangMeet.AI** — real-time **multilingual video calling** built solo: live speech-to-text (Whisper) + on-the-fly translation (Google Translate) over WebRTC / LiveKit, on GCP. *MVP; the hosted demo is currently offline — the full build is on GitHub.* → [`LangMeet`](https://github.com/binary-exe/LangMeet)

Plus 3 years keeping a live European SaaS (hoteliga.com) reliable — Azure, networking, monitoring, incident response. Reliability is a habit, not a buzzword.

---

## Stack

`n8n` · `LangChain agents` · `OpenAI` · `OpenRouter` · `Gemini Nano` · `Claude` · `Next.js` · `FastAPI` · `NestJS` · `Supabase / Postgres` · `GCP / Vercel / Fly` · `Docker` · `Terraform` · `Airtable` · `Google Workspace`

---

<p align="center">
  <strong>Abdullah Javaid</strong><br/>
  <a href="mailto:abdullahjavaid.me@gmail.com">abdullahjavaid.me@gmail.com</a> ·
  <a href="https://jobiqueue.com">jobiqueue.com</a> ·
  <a href="https://github.com/binary-exe">github.com/binary-exe</a>
  <br/><sub>Every credential, account ID, and secret in this repo has been stripped to a labelled placeholder. The logic and prompts are intact — that's the part worth reading.</sub>
</p>
