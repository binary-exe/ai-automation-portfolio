# Deltamax — Time-Sync ETL (Hubstaff → Airtable → Sheets)

![Status](https://img.shields.io/badge/status-delivered%20·%20paid%20work-brightgreen) ![Type](https://img.shields.io/badge/type-production%20ETL%20·%20no--AI-blue) ![Reliability](https://img.shields.io/badge/retries%20·%20rate--limit%20·%20chunking-success) ![Stack](https://img.shields.io/badge/n8n-Hubstaff%20%2B%20Airtable%20%2B%20Sheets-ff6584)

**A scheduled pipeline that keeps tracked time in sync across three systems — Hubstaff (tracking), Airtable (project management), and Google Sheets (reporting) — unattended, every six hours, with the reliability engineering that keeps it running at 2am.**

> **Why it's here:** two reasons. It's the **deployment-and-scalability / reliability** showcase (rate-limiting, retries, chunking, defensive parsing). And it's a deliberate case study in **not using AI** — adding an LLM here would add cost and failure modes for zero benefit. Knowing when *not* to build with AI is half the job.

---

## The Challenge

Deltamax tracked time in Hubstaff but ran projects in Airtable and reported to clients from Google Sheets. Keeping tracked hours consistent across all three meant someone exporting, matching projects by hand, updating records, and appending a daily log — every day, across many projects. It's the definition of toil: high-frequency, error-prone, zero-judgement, and exactly the kind of reconciliation that quietly eats an operations person's week.

## The Applied Solution

A config-driven ETL on a 6-hour schedule: find the projects that *should* sync, pull their activity from Hubstaff with proper rate-limiting and retries, aggregate it defensively, then write back to Airtable and append a reporting log to Sheets.

```mermaid
flowchart TD
    S[Schedule · every 6h] --> CFG["Config<br/>IDs · rate · chunk size · 7-day window"]
    CFG --> A1[Airtable: list projects with a Hubstaff ID]
    A1 --> CH[Chunk project IDs · 40 per request]
    CH --> DR[Compute rolling 7-day date range]
    DR --> WT[Wait · rate-limit] --> HS["Hubstaff: daily activities<br/>retry × 5 on failure"]
    HS --> AGG["Aggregate tracked time<br/>defensive multi-shape parser"]
    AGG --> B[Split into batches of 25]
    B --> UP[Airtable: update tracked hours]
    UP --> GS[Google Sheets: append daily log]
```

**Walkthrough:** a single `Config` node holds every ID, interval, chunk size, and the look-back window. The flow lists only Airtable projects that carry a Hubstaff Project ID, **chunks** them (40 IDs per API call), computes a rolling 7-day range, and calls Hubstaff **rate-limited and with up-to-5 retries**. The aggregator is written to survive Hubstaff returning data in any of several shapes — it checks `activities`, `daily_activities`, `project_activities`, nested `projects`, and multiple field names for "tracked seconds" — then writes back to Airtable in **batches of 25** and appends a per-project daily log row to Sheets for reporting.

## Key Engineering Decisions

- **No AI — on purpose.** This is deterministic data movement. An LLM would add latency, cost, and a new failure mode to solve a problem that arithmetic already solves. The right call was the boring, reliable one.
- **Defensive parsing.** Third-party APIs are inconsistent; the aggregator tolerates multiple response shapes and field names rather than assuming one and breaking on the first surprise.
- **Rate-limiting + retries** (configurable wait, `maxTries: 5`, backoff) so a transient API hiccup retries instead of failing the whole overnight run.
- **Chunking + batching** (40 IDs per fetch, 25 records per update) to scale across many projects without hitting payload or timeout limits.
- **Config-driven & idempotent.** All identifiers live in one node; updates target records by ID, so re-runs correct values rather than duplicating them. Handing it over is "edit the Config node, swap credentials."
- **Rolling window** (7 days) so it self-heals any briefly-missed runs instead of relying on a perfect schedule.

## The Impact (modelled estimate)

> Assumptions: ~3–4 hours/week of manual cross-system reconciliation. Illustrative.

- **~12–16 hours/month** of pure data toil removed.
- Tracked hours stay **consistent across all three systems** without anyone touching them.
- A reporting-ready daily log accrues automatically in Sheets.

## What It Costs to Run

| Item | Cost |
|---|---|
| LLM | **$0 — no AI by design** |
| Hubstaff / Airtable / Sheets APIs | within existing plans |
| n8n hosting | a few dollars/month, or self-hosted |
| **Total** | **≈ $0 marginal** |

The cheapest, most reliable automation is frequently the one with no model in it. Recognising that is a cost decision too. See [`../docs/ai-economics-and-roi.md`](../docs/ai-economics-and-roi.md).

## Deployment & Scalability

- **Trigger:** schedule (every 6h) — unattended.
- **Scales by:** chunking project IDs and batching writes, so it handles a growing project list without code changes — just data.
- **Reliability:** retries + rolling window mean a transient failure or a skipped run is self-correcting, not a data-integrity incident.
- **Portability:** shipped as a config-driven template (identifiers parameterised) so it drops onto any Hubstaff + Airtable + Sheets setup.

## How This Applies to an Advisory / Comms Firm

This is the **stakeholder- and operations-reporting** pattern. Replace the three systems with whatever a firm reconciles — project hours, campaign metrics, spend across tools — and you have an automated reporting feed. It's also the template for the **spend/usage visibility** an operations lead needs: a scheduled job that aggregates "what did our AI tools cost and do this week" into one sheet is this exact pattern, no AI required.

📄 **[Sanitised workflow JSON](./workflow.json)** — config-driven; all identifiers are labelled placeholders.
