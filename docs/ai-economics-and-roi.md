# AI Economics & ROI — How I Decide What's Worth Building

> The hardest part of AI automation isn't building the agent. It's knowing **whether the agent should exist at all** — and what it will cost to run once it does.
>
> This document is the model I use to answer both questions before a single node is wired. Every build in this portfolio is annotated with the output of this model.

A note on honesty up front: the numbers below are **modeled estimates with stated assumptions**, not measured client results. Where I show "hours saved" or "value," read it as *"designed to save, under these assumptions"* — because real figures depend on a client's actual volumes, which I'd measure during a diagnostic, not guess. Showing the *method* matters more than quoting a number I can't defend.

---

## 1. The two questions every build must answer

```
            ┌──────────────────────────────┐
            │  1. Is the VALUE real?        │   → time saved, error cost, speed, throughput
            │  2. Is the RUN-COST viable?   │   → tokens, API calls, agent hops, at scale
            └──────────────────────────────┘
                 BUILD only if value ≫ (build cost + run cost over its life)
```

Most automation portfolios only answer #1, and usually by asserting a number. This role (and good engineering) demands #2: the *recurring* cost of running an AI system, which scales with usage and is where projects quietly bleed money.

---

## 2. The value side

```
Monthly value =  (time_saved_hours × loaded_labour_rate)
              +  (errors_avoided × cost_per_error)
              +  (speed_value)            ← faster response → conversion / SLA
              +  (throughput_value)       ← work that simply couldn't be done by hand
```

| Term | How I estimate it | Trap to avoid |
|---|---|---|
| `time_saved_hours` | (manual minutes per task × tasks/month) ÷ 60 | Counting time saved on tasks nobody actually did |
| `loaded_labour_rate` | salary × ~1.3 (overhead) ÷ working hours | Using a junior rate for senior judgement work |
| `cost_per_error` | rework cost, or downside of a missed/late item | Pretending errors are free |
| `speed_value` | conversion lift from instant response, or SLA penalty avoided | Claiming conversion lift as *fact* |
| `throughput_value` | volume × value, for work infeasible manually | Double-counting with time saved |

I keep value **conservative**: if a term is speculative (e.g. conversion lift), I list it as *upside*, not in the headline.

---

## 3. The cost side (the part most people skip)

```
Monthly run-cost =  LLM_cost  +  platform_cost  +  third_party_API_cost  +  amortised_build

LLM_cost   = Σ over each model call:  (input_tokens × $in  +  output_tokens × $out) × calls/month
```

The multiplier that surprises people is **agent hops**. A single-shot prompt is one call. A *true agent* with tools makes **several calls per task** — one to reason, one per tool call, one to answer:

```
calls_per_task (chain / single prompt) ≈ 1
calls_per_task (agent with N tool uses) ≈ 2 + N        ← this is the cost multiplier
```

So a multi-agent pipeline's cost isn't "tokens × tasks" — it's **tokens × tasks × calls-per-task × number-of-agents**. Getting this wrong is how a demo that costs cents becomes a production system that costs thousands.

**Cost-at-scale** is then just a sensitivity table on volume:

| Daily volume | Calls/day | Est. LLM $/mo | Notes |
|---|---|---|---|
| 10 | low | ~$ | pilot |
| 50 | medium | ~$$ | the build's design point |
| 500 | high | ~$$$ | when to switch model tier / cache / batch |

The right model is frequently **not** the flagship. Three of the four builds here deliberately use a free tier, a mini model, or **no LLM at all** — because the cheapest call is the one you don't make.

---

## 4. The decision rule

```
ROI ratio   = monthly_value ÷ monthly_run_cost
Payback     = build_cost ÷ (monthly_value − monthly_run_cost)

BUILD   if ROI ratio is comfortably > 1 AND payback < ~3 months
DEFER   if value is real but volume is too low today (revisit at a volume trigger)
DROP    if run-cost-at-scale erodes the value, or the task is too rare to matter
```

The discipline that matters for a team running many tools: **"drop" and "defer" are wins, not failures.** Saying no to a low-value build protects the budget for the three that move the needle — exactly the check-on-scope-creep this kind of role exists to provide. See [`use-case-prioritization.md`](./use-case-prioritization.md) for the scoring framework that operationalises this.

---

## 5. The four builds, modelled

All figures are **illustrative estimates** at the stated assumptions, for review against real volumes.

### 01 · AetherFlow — multi-agent outbound pipeline
*Design point: 50 leads/day. 3 agents (Qualifier, Composer, Responder) + an extraction chain.*

| | Value side | Cost side |
|---|---|---|
| Driver | Automates the research + qualification + first-draft layer of outbound (the SDR grind) | 3 agents, 2–3 LLM calls each on the priced agent |
| Estimate | Removes the manual source→research→personalise loop for ~50 leads/day | **~$30–40/mo LLM** (free tier for Agent 1; mini/cheap model for Agent 2) + scraping + email infra ≈ **~$60–100/mo all-in** |
| Verdict | **BUILD** — high throughput value; the multi-agent cost is contained by routing the cheap work to free/low tiers | ROI ratio strongly positive; cost scales linearly and is monitored via an Errors table |

This is the build that best demonstrates **multi-agent orchestration cost** modelling — the cost note is embedded in the workflow itself.

### 02 · 3Distica — AI sales agent + auto-RFQ
*Assumptions: ~150 website inquiries/mo; ~35 min/inquiry manual (qualify + draft RFQ); ~$15/hr loaded.*

| | Value side | Cost side |
|---|---|---|
| Estimate | ~150 × 35 min ≈ **~85 hrs/mo** of qualification + document drafting; **instant** response 24/7 (speed → conversion, listed as upside) | LLM on a **free-tier** model by design; PDF + DB + email on free tiers → **< ~$20/mo** |
| Verdict | **BUILD** — value/run-cost ratio is very high precisely *because* the model tier was chosen to fit the task, not the hype | Payback effectively immediate |

### 03 · Hamster Garage — AI partner evaluation
*Assumptions: triage ~1,000 partners against a client brief; ~6 min/partner manual review; `gpt-4o-mini`, structured output.*

| | Value side | Cost side |
|---|---|---|
| Estimate | ~1,000 × 6 min ≈ **~100 hrs** of manual relevance review compressed to minutes of compute + a few hours of human oversight | ~1.5k in + ~200 out tokens/partner on `gpt-4o-mini` ≈ **~$0.0003/partner → ~$0.30 for 1,000** |
| Verdict | **BUILD** — this is the textbook case: large, repetitive judgement task; near-zero marginal AI cost; clear shortlist output | The economics *only* work on a mini model — a flagship model here would be ~15× the cost for no quality gain on a scoring task |

### 04 · Deltamax — time-sync ETL
*Assumptions: ops person reconciling Hubstaff → Airtable → Sheets ~3–4 hrs/week.*

| | Value side | Cost side |
|---|---|---|
| Estimate | **~12–16 hrs/mo** of manual data reconciliation removed; runs unattended every 6h | **$0 LLM — deliberately no AI.** Just scheduled API calls + hosting |
| Verdict | **BUILD** — and a case study in *not* using AI. Adding an LLM here would add cost and failure modes for zero benefit | The cheapest, most reliable automation is often no-AI |

---

## 6. Why this matters for running AI at a firm

A team standing up many AI tools needs someone who treats **spend as a first-class output**, not an afterthought:

- **Before build:** value vs. complexity vs. run-cost-at-scale → a build/defer/drop call leadership can stand behind.
- **During build:** choose the cheapest model/tier that clears the quality bar; cache, batch, and route to free tiers where possible.
- **After deploy:** monitor calls, tokens, and cost trajectory (every build here logs failures/usage to a sheet or table) so the monthly number never surprises anyone.

That loop — *interrogate → build only what pays → watch the meter* — is the whole job, and it's the lens every README in this repo is written through.
