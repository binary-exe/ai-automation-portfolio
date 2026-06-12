# Use-Case Prioritisation — Build / Defer / Drop

> A framework for the question that comes *before* "how do I build this?": **should I?**
>
> When a business has twenty AI ideas and one builder, the scarce resource isn't engineering — it's judgement about where to point it. This is how I triage.

It pairs with [`ai-economics-and-roi.md`](./ai-economics-and-roi.md): that doc models a *single* build's economics; this one ranks builds *against each other* so the highest-leverage work ships first and the scope-creep work gets a documented "no."

---

## 1. Score each use case on three axes

Each axis scored 1–5. I keep the rubric deliberately blunt — the goal is a defensible ranking and a conversation, not false precision.

| Axis | 1 (low) | 5 (high) | Why it's on the list |
|---|---|---|---|
| **Value** | nice-to-have, rare task | recurring, high-volume, tied to revenue or a real cost | the upside |
| **Complexity** (inverse) | one trigger, deterministic | many integrations, brittle inputs, human-in-loop, compliance | the build *and maintenance* cost |
| **Run-cost risk** (inverse) | $0 / free tier / no LLM | flagship model × many agent hops × high volume | the bill that arrives every month |

> Note the two axes are scored **inverse**: 5 means *low* complexity / *low* run-cost risk. So a high total = high value, easy to build, cheap to run.

```
Priority score = Value  +  (6 − Complexity)  +  (6 − RunCostRisk)      [max 15]
```

---

## 2. The decision rule

| Score | Call | Meaning |
|---|---|---|
| **11–15** | **BUILD now** | high value, tractable, cheap to run — ship it |
| **7–10** | **BUILD small / DEFER** | real value but cost or complexity needs a trim, a pilot, or a volume trigger |
| **≤ 6** | **DROP (or buy)** | value doesn't justify build + run cost; do it manually, or buy a tool |

Two rules that keep a programme honest:

- **A "DROP" is a deliverable.** Writing down *why* a use case isn't worth building — in commercial terms leadership can stand behind — is as valuable as a build. It's the check on building-for-the-sake-of-building.
- **"DEFER" needs a trigger.** Not "later" — a *condition*: "revisit when volume passes N/month" or "when the model price drops." Otherwise defer means forget.

---

## 3. Worked example — a professional-services / advisory firm

Illustrative scoring of the kind of internal use cases such a firm actually raises (briefing, media monitoring, RFP/tender support, reporting). Numbers are judgement calls, shown to demonstrate the *reasoning*, not as fixed truths.

| Use case | Value | Cmplx | Run-cost | Score | Call & reasoning |
|---|:--:|:--:|:--:|:--:|---|
| **Auto-draft RFP/tender first response** from a brief | 5 | 3 | 4 | **12 → BUILD** | high-frequency, high-value document work; pattern proven in [3Distica](../02-3distica-ai-sales-agent/) (intake → generated doc) |
| **Score inbound tenders/partners** against fit criteria | 5 | 4 | 5 | **12 → BUILD** | large repetitive judgement task, near-zero LLM cost on a mini model; proven in [Hamster Garage](../03-hamster-garage-partner-eval/) |
| **Media monitoring** → structured daily digest | 4 | 3 | 4 | **11 → BUILD** | recurring, scales; extraction-chain pattern from [AetherFlow](../01-aetherflow-multi-agent-pipeline/) |
| **Stakeholder/spend reporting** auto-compiled | 4 | 4 | 5 | **11 → BUILD** | no LLM needed — scheduled ETL; pattern from [Deltamax](../04-deltamax-timesync-etl/) |
| **Briefing pack auto-assembly** from sources | 4 | 2 | 3 | **9 → BUILD small** | start with one practice area; multi-agent cost needs watching at volume |
| **Fully autonomous client-facing chatbot** on confidential data | 3 | 1 | 2 | **6 → DROP/DEFER** | governance + confidentiality risk and run-cost outweigh value *today*; defer until data-access controls are defined |
| **Bespoke LLM to write a one-off annual report** | 2 | 2 | 3 | **5 → DROP** | rare task; a human + off-the-shelf tools is cheaper than building & maintaining an agent |

The ranking falls out of the scores, and each call comes with a sentence of commercial reasoning — which is the actual deliverable a leadership team needs.

---

## 4. The output this produces

Run across a real backlog, this framework yields the artefact the work actually needs:

1. **A ranked roadmap** — what ships first, and why.
2. **A documented "not now" list** — defers with triggers, drops with reasons.
3. **A cost envelope** — the expected monthly run-cost of the *built* set, so spend is a decision, not a surprise.

That's a six-month plan leadership can sign off on — built from evidence, not enthusiasm.
