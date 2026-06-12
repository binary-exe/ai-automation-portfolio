# Engineering Patterns — What Makes These Production, Not Prototypes

> The difference between a demo and a deployed system is everything that happens when inputs are messy, APIs rate-limit, models return junk, and the person who built it has moved on.
>
> These are the cross-cutting patterns that recur across the four builds. Each is the kind of decision that doesn't show up in a screenshot but determines whether an automation survives contact with reality.

| Pattern | What it is | Why it matters | Where to see it |
|---|---|---|---|
| **Config-driven design** | Every ID, rate, threshold, and toggle lives in one `Set`/Config node at the top, not scattered through the flow | A non-builder can re-point the workflow to a new account by editing one node. No code spelunking. | [Deltamax](../04-deltamax-timesync-etl/) (`Config`), [Hamster Garage](../03-hamster-garage-partner-eval/) (`Set Runtime Config`) |
| **Idempotency & dedup** | Check-before-write against existing records, keyed on a stable field | Re-runs don't create duplicates; safe to retry, safe to schedule | [AetherFlow](../01-aetherflow-multi-agent-pipeline/) (`Dedup — Search Existing` → `Is Duplicate?`), Hamster Garage (read existing IDs first) |
| **Rate-limiting + retries** | Deliberate waits between API calls; retry with max-tries on failure | Third-party APIs throttle and flake. This is the difference between "ran overnight" and "died at 2am" | Deltamax (`Wait`, `retryOnFail` maxTries 5), AetherFlow (`Wait Between`) |
| **Batching & pagination** | Process in chunks; page through large result sets | Scales to thousands of records without timeouts or memory blowups | Deltamax (chunk size 40, batch 25), Hamster Garage (paginated Impact fetch) |
| **Structured LLM output** | JSON schema / output parsers enforce shape at the model boundary | No flaky regex parsing of free text; downstream nodes get reliable fields | Hamster Garage (`response_format: json_schema`), AetherFlow (agent output parsers) |
| **Agent memory, scoped** | Per-entity session keys so context survives retries and multi-turn flows | An agent that forgets mid-conversation is worse than no agent | 3Distica (Postgres chat memory by `sessionId`), AetherFlow (window memory per lead) |
| **Tool-calling (true agents)** | Agents given typed tools (fetch homepage, read playbook, save lead) decide when to use them | The leap from "prompt" to "system that acts" — and the thing to cost-model carefully | 3Distica (`save_lead`, RFQ sub-workflow), AetherFlow (Agents 1–3) |
| **Graceful degradation** | A mock/fallback path when credentials or upstream data are missing | The workflow demos and tests safely without live secrets; fails soft, not hard | Hamster Garage (`MOCK – Partner Feed` fallback) |
| **Observability** | Failures and runs logged to a dedicated Errors sheet/table, not swallowed | You find out about problems from a log, not an angry client. Also: a usage/spend trail | Hamster Garage (Skip/AI/Auth error sheets), AetherFlow (Errors table) |
| **Sub-workflow orchestration** | Reusable workflows called as tools/steps (e.g. document generation) | Separation of concerns; one generator reused by many callers | 3Distica (`RFQ Generator` called by the agent) |

---

## Governance, secrets & handover

The JD this portfolio targets names confidentiality, data-access constraints, and *"documented so they can be handed over without dependency on the original builder."* These patterns address that directly:

- **Externalised secrets.** No keys live in workflow logic — credentials are referenced, not embedded. Preparing this repo, every credential ID, account ID, sheet ID, and webhook was stripped to a labelled placeholder by an automated [sanitisation pass](#) before anything went public. Handling secrets safely is a *practised habit* here, not an afterthought.
- **Config over code.** Because identifiers and thresholds are externalised (above), handing a workflow to a new owner means editing a Config node and swapping credentials — no archaeology.
- **Documentation as a deliverable.** Several workflows carry an in-canvas README sticky note (setup steps, table schemas, cost notes). The agent that built it can leave; the workflow stays maintainable.
- **Least-surprise spend.** Observability (above) doubles as a cost trail — runs and failures are logged where an operations lead can see them.

---

## Platform-agnostic by design

These builds span **OpenAI** (`gpt-4o-mini`), **OpenRouter** (open models on free/cheap tiers), and **no-LLM** automation — and the broader portfolio adds **Google Gemini Nano** (on-device, in PR-Pilot) and **Claude** (this repository and its documentation were built with Claude / Claude Code).

The point isn't loyalty to a vendor — it's **choosing the right tool per use case** and being able to switch as prices and capabilities move. That's a requirement of the kind of role this targets, and it's visible in the model choices: a free tier where quality allows, a mini model for scoring, a flagship only where it earns its cost, and no model at all where none is needed.
