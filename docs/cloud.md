# Deploying on GCP, AWS or Azure

The labs run on free notebooks (Days 1–3) and a shared GPU cluster (Days 4–10). These guides show how to run the same service on your own cloud account instead: useful if you want your own copy after the workshop, your company standardises on one cloud, or the shared cluster is full.

Every guide has the same two paths:

| Path | What you get | Replaces in the labs |
| --- | --- | --- |
| **A. One GPU VM** | vLLM on a single T4 or L4 machine, reached from your laptop over SSH | The Kaggle/Colab notebook, Days 1–3 |
| **B. Managed Kubernetes** | Your own cluster with a GPU node pool, set up to match the shared cluster | The shared cluster, Days 4–10 |

Pick your cloud: [Google Cloud (GKE)](cloud-gcp.md) · [AWS (EKS)](cloud-aws.md) · [Azure (AKS)](cloud-azure.md)

## Free credits and the GPU catch

Every cloud gives new accounts free credit, but none lets a pure free-trial account start GPUs. You must switch to a paid ("pay-as-you-go") account first; your remaining credit still applies. Then request GPU quota, which starts at zero on new accounts.

| Cloud | New-account credit | GPU rule on the free trial | Quota to request |
| --- | --- | --- | --- |
| Google Cloud | $300, valid 90 days | No GPUs and no quota increases until you upgrade to a paid billing account | GPUs (all regions), plus the T4 or L4 quota in your region |
| AWS | Up to $200 ($100 at sign-up, up to $100 more for trying services) | Free plan accounts are limited; choose or upgrade to the Paid plan | Running On-Demand (and Spot) **G and VT** instances, in vCPUs |
| Azure | $200, valid 30 days | Free subscriptions can't get quota increases; upgrade to pay-as-you-go | **Standard NCASv3_T4 Family** vCPUs (and Spot vCPUs) |

!!! warning "Request quota a week before you need it"
    GPU quota requests on new accounts can take from minutes to several days, and some are reviewed by a person. Request it during Day 0, not on the morning of a lab.

Sources: [Google Cloud free trial](https://docs.cloud.google.com/free/docs/free-cloud-features), [AWS Free Tier FAQs](https://aws.amazon.com/free/faqs/), [Azure free account terms](https://azure.microsoft.com/offers/ms-azr-0044p/). Offers change; check them before you sign up.

## Rules that keep the bill near zero

1. **Set a budget alert first** (each guide shows how). Alert at 50% and 90% of a small amount, such as $50.
2. **Use Spot (preemptible) GPUs.** They cost a fraction of on-demand. Losing one now and then is a free lesson in failure handling (Day 5).
3. **Choose an Indian region** for latency and data residency, if the GPU is offered there: `asia-south1` (Mumbai) on Google Cloud, `ap-south-1` (Mumbai) on AWS, `centralindia` on Azure. Each guide shows how to check availability; fall back to a US region if needed.
4. **Tear everything down after each session.** A stopped VM still bills for its disk, and a Kubernetes cluster bills for its control plane and nodes until deleted. Every guide ends with the clean-up commands.
5. **Never expose the model to the internet.** Path A reaches the VM through an SSH tunnel; path B through `kubectl port-forward` or the workshop gateway.

## Which GPU

| GPU | Memory | Good for | Note |
| --- | --- | --- | --- |
| NVIDIA T4 | 16 GB | Qwen3.5-4B in float16 or INT4; everything in the labs | No bfloat16 or FP8: use `--dtype half` |
| NVIDIA L4 | 24 GB | The same, faster, with FP8 | Use `--quantization fp8` for the Day 3 FP8 station |

## How cloud clusters match the labs

The paved-road chart expects GPU nodes labelled `pool=t4-serving` and tainted `nvidia.com/gpu`. Each guide creates the GPU node pool with exactly that label and taint, so the Day 5 runbook works unchanged. The only extra step is on Azure, where Spot nodes carry one more taint (covered in the Azure guide).
