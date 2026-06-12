# Hamster Garage — AI Partner Evaluation Engine

![Status](https://img.shields.io/badge/status-delivered%20·%20client%20work-brightgreen) ![Type](https://img.shields.io/badge/type-AI%20scoring%20at%20scale-blue) ![LLM](https://img.shields.io/badge/LLM-gpt--4o--mini%20·%20structured%20output-412991) ![Stack](https://img.shields.io/badge/n8n-Impact.com%20%2B%20Sheets-ff6584)

**Pulls hundreds of potential media partners from the Impact.com network and scores every one against a client's brief with structured AI judgement, then shortlists the best fits — turning a week of manual relevance review into minutes of compute for cents.**

> **Why it's here:** scoring many items against explicit criteria and shortlisting the winners is the *exact shape* of **RFP / tender evaluation** — one of the workflows the target role names. It's also the build that best shows AI cost discipline: the economics only work because of a deliberate model choice.

---

## The Challenge

An affiliate/growth team evaluating partners faces hundreds to thousands of candidates per client. Each must be judged against a specific brief — for the demo scenario, a healthy meal-prep brand whose **must-haves** are fitness/nutrition sites and macro-tracking communities, and whose **disqualifiers** are unrelated categories and non-US audiences. Done by hand, an analyst opens each partner, reads it, and makes a judgement call: slow, inconsistent between reviewers, and impossible to repeat or audit. The output needed is a **ranked shortlist with a reason for every score.**

## The Applied Solution

A config-driven pipeline pulls partners (paginated), dedupes against anything already processed, scores each with an LLM constrained to a **strict JSON schema** (0–100 + reasoning), and routes results to Google Sheets — with a mock data path so it runs safely without live credentials and a full error-capture layer.

```mermaid
flowchart TD
    T1[Manual trigger] --> CFG
    T2[Schedule trigger] --> CFG
    CFG["Set Runtime Config<br/>brief · rubric · model · threshold · page size"] --> SRC{Impact creds?}
    SRC -->|yes| IMP[Impact.com: list partners · paginated]
    SRC -->|no| MOCK[Mock partner feed]
    IMP --> NORM[Flatten + normalise + dedupe]
    MOCK --> NORM
    NORM --> DD[Read already-scored IDs from Sheets] --> LOOP
    subgraph LOOP["For each partner · rate-limited"]
        L1[Build prompt payload] --> L2["OpenAI score<br/>gpt-4o-mini · JSON schema"]
        L2 --> Q{Score ≥ threshold?}
        Q -->|yes| SH[Append to Shortlist]
        Q -->|no| RE[Append to Results]
    end
    L2 -.error.-> ER[Append to AI Errors sheet]
    IMP -.auth error.-> AE[Append to Auth Errors sheet]
```

**Walkthrough:** everything tunable — the client brief, the 0–100 rubric, the model, the score threshold, page size, request interval — lives in two `Set` nodes at the top, so re-targeting the engine to a new client is editing config, not logic. Partners are fetched from Impact.com (or a **mock feed** if credentials are absent), flattened, normalised, and deduped against IDs already written to Sheets. Each survivor is scored by `gpt-4o-mini` constrained to a **JSON schema** (`response_format: json_schema`) so the model *must* return a clean score and reason. Above the threshold → Shortlist; below → Results. Anything that fails — bad auth, a malformed AI response, a skipped record — is normalised and logged to its **own** error sheet rather than silently lost.

## Key Engineering Decisions

- **Structured output via JSON schema**, not prompt-and-pray. The model is forced to return `{score, reasoning, ...}` — downstream nodes never parse free text.
- **Config-driven to the point of re-usability.** New client = new brief + rubric in one node. The engine is generic; the brief is the input.
- **Dedup against prior runs** (read existing IDs from Sheets first) so scheduled re-runs only score *new* partners — controlling both noise and cost.
- **Graceful degradation:** a mock partner feed means the whole pipeline demos, tests, and is handed over **without** live Impact credentials.
- **Three-way error capture** (auth / AI / skip) to separate sheets, each via a normaliser — operational visibility instead of mystery failures.
- **Both manual and scheduled triggers** — run it on demand for a new client, or let it sweep for new partners on a cadence.

## The Impact (modelled estimate)

> Assumptions: ~1,000 partners triaged; ~6 min each for manual relevance review. Illustrative.

- **~100 hours** of manual review compressed to **minutes** of compute plus a few hours of human oversight on the shortlist.
- **Consistent, auditable** scoring — every partner gets the same rubric and a written reason, unlike reviewer-to-reviewer judgement.
- A ranked shortlist as the output, not a pile of raw data.

## What It Costs to Run

| Item | Detail | Cost |
|---|---|---|
| Per partner | ~1.5k input + ~200 output tokens on `gpt-4o-mini` | **~$0.0003** |
| **1,000 partners** | one full run | **~$0.30** |
| Google Sheets / Impact API | — | ~$0 |

This is the build's sharpest economic point: **the same workflow on a flagship model would cost ~15–25× more for no measurable quality gain on a scoring task.** Choosing `gpt-4o-mini` is what turns "~100 hours of labour" into "~30 cents." That decision *is* the value. See [`../docs/ai-economics-and-roi.md`](../docs/ai-economics-and-roi.md).

## Deployment & Scalability

- **Scales by:** pagination (sweeps large networks page by page), a rate-limited per-item loop (respects API limits via a configurable interval), and dedup (never re-scores).
- **Where it runs:** n8n + an Impact.com account + an OpenAI key + a Google Sheet. The mock path means it runs *anywhere* for evaluation.
- **Cost control at scale:** the `score_threshold` and `max_pages` config caps both output volume and spend per run.

## How This Applies to an Advisory / Comms Firm

Swap "media partners" for "tender submissions," "RFP responses," or "potential stakeholders," and the brief for the firm's evaluation criteria — the engine is unchanged. **Score many candidates against explicit criteria → shortlist with reasons** is RFP support, e-tendering triage, and stakeholder prioritisation. The structured-output + audit-trail design is exactly what institutional/government work demands: every decision is scored the same way and recorded.

📄 **[Sanitised workflow JSON](./workflow.json)** — ships with a mock partner feed; importable with no live credentials.
