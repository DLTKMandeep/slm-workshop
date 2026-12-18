# Agenda


Ten evenings, one service grown a layer at a time; each day ends with a number in the team's results sheet.

| Day | Theme | Deck slides | What teams build | Number to record |
| --- | --- | --- | --- | --- |
| 0 | Pre-work (async) | 1–16 | Accounts, repo fork, kubeconfig | — |
| 1 | First token: the serving stack | 5–7, 13–24 | Qwen3.5-4B on vLLM on a free T4, streaming client | TTFT and ITL, p50/p95 |
| 2 | Batching and memory | 25–34 | Concurrency sweep; prefix caching and chunked prefill toggles | Goodput per GPU at the SLO |
| 3 | Smaller and faster | 35–64 | INT4 and FP8 builds, TP=2, speculative decoding, multi-LoRA | Goodput by precision; ITL change |
| 4 | Buying and sizing a fleet | 65–78 | Price sheet, 10x sizing, cluster with GPU Operator | Cost per 1M tokens; GPUs for 10x |
| 5 | Deploy the LLM to the fleet | 79–86, 111–116, 131 | Argo CD, paved-road chart, cold-start fixes, node-failure drill, Kueue | Cold start before/after; requests lost |
| 6 | Scaling, routing, protection | 49–50, 89, 102–105, 123–124, 129–130 | KEDA, LiteLLM gateway, cascade, prefix-aware router, spike test | Scale-up time; p95 TTFT in the spike |
| 7 | Observability and SLOs | 51–56, 96–101, 107, 110, 132 | Grafana, OpenTelemetry, Langfuse, SLOs as code, chaos hour | Error budget left; time to detect |
| 8 | Cost and FinOps | 66–69, 88, 90–95, 106, 108–109, 130 | OpenCost, team budgets, showback, build vs buy, debate | Cost per question; break-even volume |
| 9 | Guardrails and regulated work | 129, 133, 135–154 | OPA policy, Presidio, LLM Guard, guard model, tenant-scoped cache, audit, red team | Guardrail ms; block rate |
| 10 | Safe releases and capstone (4 h) | 117–128, 145–146, 155–169 | Registry with eval gate, shadow, canary, auto-rollback; executive review | Lead time; time to restore |


# Overview

In 10 live sessions the cohort builds, scales, secures and runs one real small-language-model (SLM) service on a shared GPU fleet, and learns every concept in the *Director, Production Inference* deck by measuring it on that service. The whole fleet costs roughly ₹9,500 (about $110) in paid GPU time for four teams, plus free tiers.

**What participants leave with**

- A working, multi-tenant SLM endpoint on Kubernetes: gateway, guardrails, router, autoscaled vLLM, observability, FinOps and GitOps.
- Their own measured numbers: TTFT, ITL, goodput per GPU, cost per 1M tokens, cold-start time, error-budget burn.
- A capacity and cost plan for 10x traffic, defended in a final executive review.
- Every deck term explained in their own words, tied to something they ran.

**Core design choices**

- **One service, grown daily.** Day 1 is one model on one free GPU; by Day 10 it is a governed platform. Each day adds a layer and the deck terms that explain it.
- **Teams are tenants.** Split the cohort into teams of 4–5. Each team owns a Kubernetes namespace and an API key, so quotas, noisy neighbours, chargeback and tenant isolation are real, not hypothetical.
- **Scaled-down reference workload.** The deck's ERP assistant (5,000 tokens in, 200 out, shared 3,000-token prefix) shrinks to a "workshop assistant": about 2,000 tokens in, 150 out, a 1,200-token shared system prompt plus tool schemas. Same shape, prefill-heavy, so the deck's maths transfers.
- **Model family: Qwen3.5 small models** (Apache 2.0; 0.8B, 2B, 4B and 9B sizes). The 4B is the main model, the 0.8B is the draft model and the cheap tier in the cascade. A small guard model runs beside them for guardrails.
- **Concepts you cannot rent cheaply** (NVLink/InfiniBand, H100 FP8 at scale, MoE expert parallelism, disaggregated prefill/decode) are taught with the deck's worked examples and a whiteboard exercise, then mapped to what the cluster does at small scale.

**Daily format (3 hours live + about 1 hour homework)**

Assumed slot: 19:00–22:00 IST (14:30–17:30 Copenhagen), after Indian working hours.

| Block | Minutes | What happens |
| --- | --- | --- |
| Recap and "Say it" drill | 15 | Each person says yesterday's deck one-liners from memory |
| Concepts | 50 | Deck slides for the day, with the "in practice" maths redone on our workload |
| Lab | 90 | Build and measure; every lab ends with a number written to the team's results sheet |
| Debrief | 20 | Teams compare numbers; one trade-off argued out loud |
| Buffer | 5 | Questions, homework |


# The lab fleet you build

By Day 10 the cohort's shared cluster looks like this; each day adds one layer, starting from a single vLLM process on a free T4.

```mermaid
flowchart TB
  C["Team clients<br/>one namespace, API key and budget per team"] --> E
  subgraph E["Edge (CPU pool)"]
    OPA["OPA edge policy<br/>token, rate, budget, size, residency"] --> GW["LiteLLM AI gateway<br/>keys, budgets, cascade"]
  end
  E --> G
  subgraph G["Guardrails"]
    PII["PII redaction<br/>Presidio"]
    INJ["Injection scan<br/>LLM Guard"]
    SAF["Safety classifier<br/>Llama Guard 3 1B"]
  end
  G --> R["Prefix-aware router<br/>Gateway API Inference Extension"]
  R --> P
  subgraph P["GPU node pools (tainted): where the cost sits"]
    T4["T4 serving pool<br/>Qwen3.5-4B on vLLM, KEDA 1-2"]
    L4["L4 pool<br/>FP8 build, safety classifier"]
    SP["Spot batch pool<br/>Kueue evals"]
  end
  subgraph PS["Platform services"]
    GO["GitOps: Argo CD, Rollouts, MLflow"]
    OB["Observability: Prometheus, Grafana, DCGM, OTel, Langfuse"]
    FO["FinOps: OpenCost, token metering"]
  end
  PS -. deploys, scrapes, meters .-> P
```

Read it top to bottom as one request's path. The platform services along the bottom are installed on Days 5, 7, 8 and 10.


# Deck coverage map

All 169 slides and all eight parts land on at least one day; most terms are both taught and measured.

| Deck part | Slides | Taught on | Measured or built in lab |
| --- | --- | --- | --- |
| 1. The role and positioning | 4–12 | Day 1 (slides 5–7), Day 0 reading | Context only; recruiter and narrative slides 8–12 are optional self-study |
| 2. Inference serving architecture | 13–64 | Days 1–3; routing on Day 6 | TTFT, ITL, goodput, prefix cache, chunked prefill, INT4/FP8, TP=2, speculative decoding, multi-LoRA, cache-aware routing |
| 3. GPU fleet and capacity | 65–89 | Days 4–5; peaks on Day 6 | Price sheet, sizing for 10x, GPU Operator, MIG (optional), cold start, node-failure drill, Kueue |
| 4. Cost, latency and reliability | 90–110 | Days 7–8; admission and cascades on Day 6 | SLOs and burn alerts, error budget, tail latency, cost per 1M tokens, build vs buy |
| 5. Kubernetes inference platform | 111–135 | Days 5, 6, 9, 10 | Paved-road chart, Argo CD, KEDA autoscaling, shadow, canary, rollback, eval gates, DORA, OPA edge policy |
| 6. Regulated professional workflows | 136–154 | Day 9; change control Day 10 | Tenant-scoped cache, PII redaction, guard model, audit log, groundedness check, red team |
| 7. Leadership and executive ownership | 155–160 | Day 10 | Executive scorecard filled with team's own numbers |
| 8. Interview playbook | 161–169 | Day 10; "Say it" drill daily | Capstone system design and panel Q&A |

