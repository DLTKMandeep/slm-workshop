# Production SLM inference: a 10-day live workshop

Over ten evening sessions we deploy one small language model on a GPU fleet and grow it into a governed platform: batching, quantization, Kubernetes deployment, autoscaling, monitoring, cost control, guardrails and safe releases. Every concept is learned by measuring it on our own service.

**Sessions:** 19:00–22:00 IST, live. Each day ends with a number your team records in the results sheet.

## Start here

1. **Do the [Day 0 homework](day0.md)** before kickoff. On Windows, use the [Windows guide](windows.md) for setup.
2. **Check your team and topics** on the [Teams](teams.md) page.
3. **Skim the [Agenda](agenda.md)** so you know where each day fits.
4. **Download the [workshop deck](assets/SLM-Inference-Workshop-Deck.pptx)** (PowerPoint, 146 slides): every term defined, explained and tied to a use case. Read the part that matches each day's topic.
5. **Keep the [Mac participant guide](guide.md)** (or the [Windows guide](windows.md)) open during labs: every lab is there step by step.

## What we build

| Days | Layer added to the service |
| --- | --- |
| 1–3 | One model on a free GPU: latency, batching, memory, quantization, speculative decoding, LoRA |
| 4–6 | A shared GPU cluster: sizing, GitOps deployment, autoscaling, gateway, routing |
| 7–8 | Monitoring, SLOs and error budgets; cost per question per team |
| 9–10 | Guardrails, tenant isolation, audit; canary releases with automatic rollback; capstone |

## Pages on this site

| Page | Use it for |
| --- | --- |
| [Day 0 homework](day0.md) | Getting ready before kickoff |
| [Agenda](agenda.md) | The 10-day plan, daily format and the fleet we build |
| [Daily plans](daily-plans.md) | Concepts and labs for each session |
| [Mac participant guide](guide.md) | Step-by-step commands for every lab |
| [Windows guide](windows.md) | WSL2 setup and the commands that differ on Windows |
| [Deployment runbook](runbook.md) | The 10 steps to put the model on Kubernetes, plus the go-live checklist |
| [Team checklist](checklist.md) | Tick off each day's tasks |
| [Teams](teams.md) | Groups, research topics and presentation days |
| [Cloud deployment](cloud.md) | Run the service on your own GCP, AWS or Azure account |
| [Workshop deck](assets/SLM-Inference-Workshop-Deck.pptx) | The concept slides, as a PowerPoint download |

## Getting help

Check the troubleshooting tables in the [Mac guide](guide.md#troubleshooting-on-a-mac) or the [Windows guide](windows.md#troubleshooting-on-windows) first. Still stuck: post the exact command and the last 20 lines of output in the workshop group.
