# Teams and research topics

Each group becomes the class expert on its topics and teaches them in a 10-minute talk at the start of the day the topic comes up in the labs. Groups of two take two topics; the group of three takes three.

## Groups

| Group | Members | Topic 1 (day) | Topic 2 (day) | Topic 3 (day) |
| --- | --- | --- | --- | --- |
| 1 | Chaitainya, Bhanu Ranjan | Serving engines compared (Day 3) | Monitoring LLM services (Day 7) | — |
| 2 | Debarshi Chakraborty, Riju | Quantization in practice (Day 3) | Cost and FinOps for LLMs (Day 8) | — |
| 3 | Basu Chaddha, Kishan | Kubernetes tools for serving models (Day 5) | Safe model releases and evaluation (Day 10) | — |
| 4 | Asmi, Naveen Reddy Rayala, Vivek Singh | GPU buying in India (Day 4) | Autoscaling and cold starts (Day 6) | Guardrails and red-teaming (Day 9) |

## Presentation schedule

| Day | Group | Topic |
| --- | --- | --- |
| 3 | 1 | Serving engines compared |
| 3 | 2 | Quantization in practice |
| 4 | 4 | GPU buying in India |
| 5 | 3 | Kubernetes tools for serving models |
| 6 | 4 | Autoscaling and cold starts |
| 7 | 1 | Monitoring LLM services |
| 8 | 2 | Cost and FinOps for LLMs |
| 9 | 4 | Guardrails and red-teaming |
| 10 | 3 | Safe model releases and evaluation |

## What each topic asks

| Topic | The question to answer |
| --- | --- |
| Serving engines compared | vLLM vs SGLang vs TensorRT-LLM vs llama.cpp/Ollama: which to use when, and why? Run the same small benchmark on the engines that work on a T4. |
| Quantization in practice | FP16 vs INT8 vs INT4 (AWQ/GPTQ) vs FP8: how much quality do you lose for how much speed? Score each version on the same 50 questions. |
| GPU buying in India | Price survey of Indian GPU clouds vs global ones, subsidised IndiaAI Mission compute, reserved vs spot, keeping data in India. |
| Kubernetes tools for serving models | Plain Deployment vs KServe vs llm-d vs NVIDIA Dynamo; what the Gateway API Inference Extension adds. |
| Autoscaling and cold starts | KEDA vs Kubernetes' built-in autoscaler on custom metrics vs Knative scale-to-zero; every trick to make a model start faster. |
| Monitoring LLM services | OpenTelemetry conventions for AI calls, Langfuse vs alternatives, GPU metrics; the 10 numbers a dashboard must show. |
| Cost and FinOps for LLMs | Cost per question, self-host vs paid API, ways to bill internal teams, the cost levers ranked by impact. |
| Guardrails and red-teaming | Llama Guard vs NeMo Guardrails vs LLM Guard vs Presidio; the OWASP Top 10 for LLM Applications; a live prompt-injection demo. |
| Safe model releases and evaluation | How to judge a small model (lm-eval-harness, LLM-as-judge), quality gates before release, shadow and canary rollout for models. |

**Open for extra credit (volunteers):** choosing and adapting a small model (Qwen3.5 vs Gemma vs Phi vs Llama, with a tiny LoRA run); rules and compliance (India's DPDP Act 2023, EU AI Act, ISO/IEC 42001, SOC 2); where serving is heading (speculative decoding variants, disaggregated prefill/decode, mixture-of-experts).

## What every group delivers

- [ ] A 10-minute teach-back at the start of its day
- [ ] One real number or live demo (no slides-only talks)
- [ ] A one-page cheat sheet added to the shared notes
- [ ] Three quiz questions for the next day's recap
- [ ] One recommendation: "for our workshop service, we'd choose X because Y"

## Grading (10 points)

| Criterion | Points |
| --- | --- |
| Accuracy | 3 |
| A real number or demo | 3 |
| A clear recommendation | 2 |
| Teaching quality | 2 |
