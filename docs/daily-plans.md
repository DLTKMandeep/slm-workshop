# Daily plans

What each session covers, in order. Step-by-step lab commands are in the [Mac participant guide](guide.md) and the [Windows guide](windows.md).

# Days 1–3: serving architecture (how tokens get served)

By the end of Day 3 every team has a measured goodput number for its model and knows which knob moved it.

## Day 1 — First token: the serving stack and its latency

**Deck:** Part 1 slides 5–7 (why the role exists, 10 min only); Part 2 slides 13–24: serving stack, reference workload, prefill vs decode, TTFT, ITL, throughput vs goodput.

**Concepts (50 min)**

- Walk the serving stack diagram (slide 14): gateway, router, prefill pool, decode pool, control plane. This is the map for all 10 days.
- Prefill is compute-bound and sets TTFT; decode is memory-bound and sets ITL.
- Goodput: only requests inside the SLO count as capacity.

**Lab (90 min): one model, one free GPU**

1. On a Kaggle or Colab T4, install vLLM and serve Qwen3.5-4B with the OpenAI-compatible server. T4 has no bfloat16, so run it in float16.
2. Call it with streaming from a Python client; log time to first token and the gap between tokens.
3. Run two prompt mixes: short (100 tokens in) and workshop-shaped (2,000 in, 150 out). Record p50/p95 TTFT and ITL for each.
4. Expose the endpoint through a tunnel so teammates can hit it, and watch TTFT climb as they do.

**Number to record:** TTFT and ITL, p50/p95, for both prompt mixes.

**Homework:** redo slide 18's prefill/decode maths for our workload at 10 calls/s.

## Day 2 — Batching and memory: where capacity comes from

**Deck:** slides 25–34: continuous batching, KV cache, PagedAttention, prefix caching, chunked prefill.

**Concepts (50 min)**

- Continuous batching: requests join and leave the batch every step.
- KV cache size per token, and why it caps concurrent users. Work the KV cache maths for a 4B model on a 16 GB T4.
- Prefix caching: a byte-identical shared prompt is read once, not per call.
- Chunked prefill: long prompts are split so they stop stalling everyone else's stream.

**Lab (90 min): find the goodput point**

1. Run the vLLM benchmark (`vllm bench serve`) or GuideLLM against your endpoint, sweeping concurrency 1 → 64.
2. Set an SLO: TTFT p95 under 1 s, ITL p95 under 60 ms. Plot throughput and the share of requests in SLO; mark where goodput peaks.
3. Toggle prefix caching with the 1,200-token shared system prompt. Then change one character in the prompt per request and watch the cache hit rate collapse.
4. Toggle chunked prefill and send a few 8,000-token "contract" prompts into the mix. Compare p99 ITL.
5. Read `vllm:gpu_cache_usage_perc` and the waiting-queue metric from `/metrics` during the sweep.

**Number to record:** goodput in calls/s per GPU at the SLO, with and without prefix caching.

## Day 3 — Smaller and faster: quantization, parallelism, speculation, LoRA

**Deck:** slides 35–53: quantization, tensor, pipeline and expert parallelism, speculative decoding, disaggregated prefill/decode, multi-LoRA, cache-aware routing (intro), GPU utilization and MFU, serving runtimes; slides 54–64 as reading.

**Concepts (50 min)**

- Quantization trade-offs: memory, speed, quality. Which formats each GPU generation supports.
- Tensor vs pipeline parallelism and when a model must be split.
- MoE and disaggregated prefill/decode: whiteboard only, using the deck's numbers.
- Runtimes compared: vLLM, SGLang, TensorRT-LLM, llm-d, KServe, NVIDIA Dynamo.

**Lab (90 min): four stations, teams rotate**

1. **Quantization:** serve an INT4 (AWQ or GPTQ) build of the 4B on a T4 and compare goodput with Day 2's float16 run. On the shared L4 node, run an FP8 build (L4 supports FP8; T4 does not).
2. **Tensor parallelism:** on Kaggle's 2 x T4, serve the 9B with tensor parallelism of 2. Note what PCIe (no NVLink) does to ITL.
3. **Speculative decoding:** use Qwen3.5-0.8B as the draft model for the 4B. Record the acceptance rate and ITL on chat prompts vs code prompts.
4. **Multi-LoRA:** serve two LoRA adapters ("tax" and "legal" tenants) on one base model; route by model name; compare memory use with two full copies.
5. Optional: rerun Day 2's benchmark on SGLang and compare prefix reuse.

**Number to record:** goodput per GPU for float16, INT4 and FP8, plus speculative-decoding ITL change.

**Homework:** pick the operating configuration (model size, precision, batch cap) your team will deploy to the fleet tomorrow, and justify it in three lines.


# Days 4–6: GPU fleet, Kubernetes platform, scaling and routing

The service moves off free notebooks onto a shared GPU cluster, deployed by GitOps, that scales on queue depth and survives a node failure.

## Day 4 — Buying and sizing a GPU fleet

**Deck:** Part 3 slides 65–78: reserved, on-demand and spot; neoclouds, colocation, on-prem; GPU memory and bandwidth; NVLink, InfiniBand, RDMA; MIG; capacity planning and headroom; the fleet-sizing worked example.

**Concepts (50 min)**

- Why decode speed follows memory bandwidth: compare T4, L4, A100 and H100 specs.
- Commitment ladder: reserved vs on-demand vs spot, and when each is right.
- Sizing method from slide 78: demand in tokens/s ÷ goodput per replica × headroom.

**Lab (90 min): price it, size it, build it**

1. **Price sheet:** each team fills a shared sheet with current hourly prices for T4, L4, A100 and H100 across Modal, an Indian GPU cloud (INR billing) and one global neocloud, on-demand and spot.
2. **Cost per 1M tokens:** use Day 2–3 goodput to compute cost per 1M output tokens per GPU type. Include idle time and headroom.
3. **Sizing exercise:** our workshop assistant at 10x traffic (100 calls/s at peak). How many replicas and GPUs? Reserved or spot mix?
4. **Fleet bring-up (facilitator-led, teams watch and follow):** create the cluster (k3s on rented GPU VMs, or a managed Kubernetes service), install the NVIDIA GPU Operator and DCGM exporter, label node pools (`t4-serving`, `l4-serving`, `spot-batch`), and taint GPU nodes.
5. Optional 1-hour A100 rental: carve it into MIG slices and run the guard model on one slice.

**Number to record:** cost per 1M output tokens for your configuration; GPU count for 10x.

## Day 5 — Deploy the LLM to the fleet (Kubernetes inference platform)

**Deck:** slides 79–86 (stranded capacity, GPU failure management, cold start and model loading, GPU scheduling on Kubernetes); Part 5 slides 111–116 (platform components, paved road, GitOps); slide 131 (deployment view).

**Concepts (50 min)**

- The paved road: one Helm chart or KServe template every team uses.
- Taints, tolerations, node affinity and GPU requests; why a half-used GPU is stranded capacity.
- Cold start: image pull + weight download + load + warm-up. Each has its own fix.

**Lab (90 min): deploy through GitOps**

1. Install Argo CD. From now on nothing is applied by hand: every change is a pull request to the team's folder in the repo.
2. Each team deploys its Day 3 configuration with the shared vLLM chart (or a KServe InferenceService) into its own namespace, with ResourceQuota on GPUs.
3. Measure cold start, then cut it: weights pre-staged on a node-local volume, image pre-pulled, readiness probe that waits for the model.
4. **Failure drill:** the facilitator cordons and drains one GPU node mid-load-test. Teams record failed requests and time to recover.
5. Set up Kueue with a `batch` queue on the spot pool; submit an offline eval job that waits for free GPUs.

**Number to record:** cold-start seconds before and after; requests lost in the node-failure drill.

## Day 6 — Scaling, routing and protecting the fleet

**Deck:** slides 49–50 (cache-aware routing), 102–105 (admission control and degradation, model routing and cascades), 123–124 (autoscaling for LLM serving), 89 (capacity for peaks), 129–130 (edge policy and tier limits, intro).

**Concepts (50 min)**

- Why CPU-based autoscaling fails for LLMs; scale on queue depth and KV-cache use instead.
- Cache-aware routing: send a request to the replica that already holds its prefix.
- Cascades: try the cheap model first, escalate when needed.
- Admission control: reject or degrade early rather than time out late.

**Lab (90 min): survive the Friday-afternoon peak**

1. Install KEDA; scale each team's vLLM Deployment on `vllm:num_requests_waiting` from Prometheus, between 1 and 3 replicas.
2. Put an AI gateway (LiteLLM proxy) in front: one virtual key per team, requests-per-minute and tokens-per-minute limits.
3. Configure a cascade: Qwen3.5-0.8B for classification and short answers, 4B for the rest, a hosted frontier API as overflow (optional; mock it if there is no budget).
4. Compare round-robin with prefix-aware routing (Gateway API Inference Extension or llm-d's router) on cache hit rate and TTFT.
5. Run a Locust spike test (5x normal load for 5 minutes). Watch scale-up lag, 429s from the gateway and SLO misses.

**Number to record:** scale-up time; share of requests served by the small model; p95 TTFT during the spike.


# Days 7–8: observability, SLOs, cost and FinOps

The service becomes something you can report on weekly: SLOs with error budgets, and a cost per question per tenant.

## Day 7 — Observability, SLOs and reliability

**Deck:** slides 51–52 (GPU utilization and MFU), 54–56 (metrics to quote, volume, reliability and quality KPIs), Part 4 slides 96–101 (SLI, SLO and SLA; error budget; tail latency), 107 (tiered SLOs), 110 (reliability playbook), 132 (observability, FinOps and SecOps).

**Concepts (50 min)**

- SLI vs SLO vs SLA, and why p95/p99 beat averages.
- Error budget and burn-rate alerts: page on fast burn, ticket on slow burn.
- Tiered SLOs: interactive chat, agentic workflows and batch need different targets.
- GPU "utilization" from `nvidia-smi` is not MFU; what each tells you.

**Lab (90 min): the dashboard you'd show an executive**

1. Install kube-prometheus-stack; scrape vLLM `/metrics` and the DCGM exporter.
2. Build a Grafana dashboard per team: TTFT p50/p95/p99, ITL, queue depth, KV-cache use, goodput, GPU utilization, power and memory.
3. Add OpenTelemetry tracing from gateway to model; send LLM traces to Langfuse (self-hosted) to see prompt, tokens and latency per call. Log metadata only, never prompt text, in the shared logs.
4. Write SLOs as code (Sloth or Pyrra): TTFT p95 under 1 s and availability 99.5% over 7 days. Generate burn-rate alerts.
5. **Chaos hour:** the facilitator injects a slow replica, a long-prompt flood and a crashed pod. Teams find each one from the dashboard alone and write a 5-line incident note.

**Number to record:** error budget remaining after the chaos hour; time to detect each fault.

## Day 8 — Cost, unit economics and FinOps

**Deck:** slides 90–95 (unit economics, three-model cost breakdown, build vs buy, cost per million tokens), 106 (trade-offs to argue), 108–109 (cost and reliability matrix, FinOps playbook), 130 (tier and feature limits); revisit 66–69 and 88.

**Concepts (50 min)**

- Cost per 1M tokens and cost per question, including idle, headroom and fallback replicas.
- Build vs buy: self-hosted SLM vs a hosted API vs a mix, at today's and 10x volume.
- FinOps levers ranked: caching, smaller model, quantization, batching, spot for batch, commitment discounts.

**Lab (90 min): make cost visible per tenant**

1. Install OpenCost; read GPU cost per namespace (per team) for the last 7 days.
2. Turn on LiteLLM spend tracking: a budget per team key, an alert at 80%, and a downgrade to the 0.8B model when the budget runs out.
3. Build a showback table: tokens, requests, GPU-hours and cost per team, and cost per question.
4. Build-vs-buy sheet: your measured cost per 1M tokens against two hosted API price lists, today and at 10x.
5. **Debate:** each team argues one trade-off from slide 106 (for example, larger batches vs ITL) with its own numbers, 3 minutes each.

**Number to record:** cost per question and cost per 1M tokens, per team; the break-even volume for self-hosting.


# Days 9–10: guardrails, regulated workloads, safe releases and the capstone

The last two days make the service trustworthy and changeable: every request passes policy and guardrails, and every model change ships through gates with automatic rollback.

## Day 9 — Guardrails and regulated workloads

**Deck:** Part 6 slides 136–154 (tenant isolation and cache scoping, data residency, retention and zero data retention, audit logs and lineage, model change control, groundedness and citations, confidential computing, compliance frameworks, playbooks); Part 5 slides 129, 133, 135 (edge policy as code, tenant identity, gateway playbook).

**Concepts (50 min)**

- Guardrails as layers: edge policy → input checks → model → output checks → audit. Each layer has a defined failure outcome (401, 429, downgrade, block).
- Tenant isolation includes the cache: one tenant must never get a prefix-cache or result-cache hit from another.
- Residency and retention: what is stored, where, and for how long. Add India's Digital Personal Data Protection (DPDP) Act to the deck's framework table.
- Groundedness: answers with citations you can check.

**Lab (90 min): build the guardrail pipeline**

1. **Edge policy as code:** an OPA policy at the gateway that checks tenant token, rate, budget, prompt size and residency, matching slide 129's order. Test each failure path.
2. **Input guardrails:** Microsoft Presidio redacts PII (names, phone numbers, Aadhaar-style IDs via a custom recognizer); LLM Guard scans for prompt injection.
3. **Safety classifier:** serve a small guard model (for example Llama Guard 3 1B) beside the main model; block or flag unsafe inputs and outputs. Measure the latency it adds to TTFT.
4. **Tenant-scoped caching:** prove one team cannot hit another team's cached prefix; fix it with a per-tenant cache salt or separate replicas.
5. **Audit and groundedness:** log metadata-only audit records (tenant, model version, prompt hash, tokens, decision); add a tiny RAG over 20 documents and reject answers without a citation.
6. **Red-team round:** teams attack each other's endpoints for 15 minutes; score blocked vs leaked.

**Number to record:** guardrail latency overhead (ms); red-team block rate; zero cross-tenant cache hits.

## Day 10 — Safe releases, leadership view and capstone (4 hours)

**Deck:** slides 117–128 (shadow deployment, canary release, progressive rollout and rollback, model registry and eval gates, DORA metrics), 145–146 (model change control), Part 7 slides 155–160 (team missions, executive ownership, scorecard, operating cadence, 30-60-90), Part 8 slides 161–169 (interview playbook, system design prompts).

**Hour 1 — Release lab**

1. Register a new model version (a new LoRA adapter or a different quantization) in a model registry (MLflow) with an eval gate: quality score on 50 golden questions plus a goodput benchmark.
2. Shadow it: mirror 100% of traffic, compare answers and latency, serve nothing from it.
3. Canary it with Argo Rollouts: 10% → 50% → 100%, with an analysis step on TTFT p95 and error rate from Prometheus.
4. Ship a deliberately bad version and watch the automatic rollback. Record lead time and time to restore (DORA).

**Hour 2 — Prepare the executive review**

Each team fills the deck's executive scorecard (slide 158) with its own numbers: SLO attainment, cost per 1M tokens, cost per question, GPU utilization, capacity runway for 10x, guardrail coverage, release safety.

**Hours 3–4 — Capstone presentations (15 min per team + 5 min Q&A)**

- Architecture drawn from memory (slide 14 pattern, their own components).
- One system-design prompt from slide 163, answered with measured numbers.
- The 10x capacity and cost plan, and the one trade-off they would take to an executive.
- Panel questions drawn from slides 162 and 164.

**Close:** every participant says the three "leave them with" lines (slide 169) in their own words; facilitator tears down the cluster on camera and shows the final bill.


