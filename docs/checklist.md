# To-do list

Tick each box as your team finishes it.

**Before the workshop**

- [ ] Finish Day 0 pre-work: accounts, tools, deck slides 1–16

**Day 1 — First token**

- [ ] Serve Qwen3.5-4B with vLLM on a Kaggle or Colab T4 (float16)
- [ ] Stream from a Python client and log TTFT and ITL
- [ ] Run the short and workshop-shaped prompt mixes
- [ ] Record p50/p95 TTFT and ITL
- [ ] Homework: redo slide 18's prefill/decode maths at 10 calls/s

**Day 2 — Batching and memory**

- [ ] Sweep concurrency 1 → 64 with the vLLM benchmark
- [ ] Mark the goodput point at the SLO
- [ ] Compare prefix caching on, off and broken
- [ ] Compare chunked prefill on and off with long prompts
- [ ] Record goodput per GPU

**Day 3 — Smaller and faster**

- [ ] Rotate through the four stations: quantization, TP=2, speculative decoding, multi-LoRA
- [ ] Record goodput for float16, INT4 and FP8
- [ ] Record speculative-decoding acceptance rate and ITL
- [ ] Homework: choose and justify the configuration to deploy

**Day 4 — Fleet sizing**

- [ ] Fill the GPU price sheet
- [ ] Compute cost per 1M output tokens
- [ ] Size the fleet for 10x traffic

**Day 5 — Deploy the LLM to the fleet (runbook steps 1–10)**

- [ ] Deploy your configuration through a pull request
- [ ] Measure and cut cold start
- [ ] Survive the node-failure drill and record requests lost
- [ ] Submit an eval job to the Kueue batch queue

**Day 6 — Scaling and routing**

- [ ] Add KEDA autoscaling on queue depth
- [ ] Put the LiteLLM gateway in front with a team key and limits
- [ ] Configure the 0.8B → 4B cascade
- [ ] Compare round-robin and prefix-aware routing
- [ ] Run the spike test and record scale-up time and p95 TTFT

**Day 7 — Observability and SLOs**

- [ ] Build the team Grafana dashboard
- [ ] Turn on OpenTelemetry traces and Langfuse
- [ ] Write SLOs and burn-rate alerts as code
- [ ] Find the three injected faults and write an incident note
- [ ] Record error budget left

**Day 8 — Cost and FinOps**

- [ ] Read GPU cost per namespace in OpenCost
- [ ] Set a team budget with an 80% alert and downgrade
- [ ] Build the showback table and cost per question
- [ ] Finish the build-vs-buy sheet
- [ ] Argue one trade-off in the debate

**Day 9 — Guardrails**

- [ ] Write and test the OPA edge policy
- [ ] Add Presidio PII redaction and the LLM Guard injection scan
- [ ] Put the guard model in the path and measure its latency
- [ ] Prove no cross-tenant cache hits
- [ ] Log metadata-only audit records and enforce citations
- [ ] Take part in the red-team round

**Day 10 — Releases and capstone**

- [ ] Register a new version behind an eval gate
- [ ] Shadow it, then canary it with Argo Rollouts
- [ ] Watch a bad version roll back automatically
- [ ] Fill the executive scorecard with your team's numbers
- [ ] Present the capstone

