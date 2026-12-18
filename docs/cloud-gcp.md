# Google Cloud: GPU VM and GKE

Run the workshop service on Google Cloud: a single GPU VM for Days 1–3, or a GKE cluster with a GPU node pool for Days 4–10. Read [the overview](cloud.md) first for credits, quota and cost rules.

## 0. Set up (once)

**Install the CLI.** Mac: `brew install --cask google-cloud-sdk`. Windows (WSL): follow Google's "Install the gcloud CLI" instructions for Debian/Ubuntu.

```bash
gcloud init                                   # sign in, create or pick a project
gcloud components install gke-gcloud-auth-plugin
export PROJECT=$(gcloud config get-value project)
gcloud services enable compute.googleapis.com container.googleapis.com
```

**Upgrade billing and request quota.** In the console: Billing → **Upgrade** to a paid account (free-trial accounts can't use GPUs; unused credit carries over). Then IAM & Admin → **Quotas**: request at least 1 for **GPUs (all regions)** and for the GPU you'll use in your region (for example *NVIDIA T4 GPUs* or *Preemptible NVIDIA T4 GPUs* in `asia-south1`).

**Set a budget alert:**

```bash
gcloud billing budgets create --billing-account=<BILLING_ACCOUNT_ID> \
  --display-name="slm-workshop" --budget-amount=50USD \
  --threshold-rule=percent=0.5 --threshold-rule=percent=0.9
```

**Check where GPUs are available:**

```bash
gcloud compute accelerator-types list --filter="zone~asia-south1" --format="table(name,zone)"
export ZONE=asia-south1-a      # pick a zone from the list that has the GPU you want
```

## Path A — One GPU VM (Days 1–3)

**1. Pick a Deep Learning VM image** (comes with NVIDIA drivers and CUDA):

```bash
gcloud compute images list --project deeplearning-platform-release \
  --filter="family~cu12 AND family~ubuntu" --format="value(family)" | sort -u
export IMAGE_FAMILY=<a family from the list>
```

**2. Create a Spot VM with one T4** (for an L4 use `--machine-type=g2-standard-4 --accelerator=type=nvidia-l4,count=1`):

```bash
gcloud compute instances create slm-gpu --zone=$ZONE \
  --machine-type=n1-standard-4 --accelerator=type=nvidia-tesla-t4,count=1 \
  --image-project=deeplearning-platform-release --image-family=$IMAGE_FAMILY \
  --boot-disk-size=100GB --maintenance-policy=TERMINATE \
  --provisioning-model=SPOT --instance-termination-action=STOP \
  --metadata=install-nvidia-driver=True
```

**3. Connect with a tunnel to port 8000:**

```bash
gcloud compute ssh slm-gpu --zone=$ZONE -- -L 8000:localhost:8000
```

**4. On the VM, install and start vLLM:**

```bash
nvidia-smi                                    # wait a minute after first boot if the driver is still installing
curl -LsSf https://astral.sh/uv/install.sh | sh && source ~/.local/bin/env
uv venv --python 3.12 && source .venv/bin/activate
uv pip install vllm
export VLLM_API_KEY=$(python -c "import secrets; print(secrets.token_urlsafe(16))"); echo $VLLM_API_KEY
vllm serve Qwen/Qwen3.5-4B --served-model-name workshop-4b --dtype half \
  --max-model-len 8192 --api-key $VLLM_API_KEY
```

On an L4, drop `--dtype half` (bfloat16 works) and try `--quantization fp8`.

**5. From your laptop**, in a new terminal: `export BASE_URL=http://localhost:8000 API_KEY=<the printed key>` and run the Day 1 lab script (`python labs/day01/ttft.py workshop`). Everything in Days 1–3 works the same, with `localhost:8000` as the server.

**6. Stop or delete when done:**

```bash
gcloud compute instances stop slm-gpu --zone=$ZONE      # keeps the disk (small charge)
gcloud compute instances delete slm-gpu --zone=$ZONE    # removes everything
```

## Path B — GKE cluster with a GPU node pool (Days 4–10)

**1. Create a small zonal cluster for the platform services:**

```bash
gcloud container clusters create slm-workshop --zone=$ZONE \
  --machine-type=e2-standard-4 --num-nodes=1 --release-channel=regular
```

**2. Add a Spot GPU node pool that matches the labs** (GKE installs the driver and device plugin, and taints GPU nodes with `nvidia.com/gpu`):

```bash
gcloud container node-pools create t4-serving --cluster=slm-workshop --zone=$ZONE \
  --machine-type=n1-standard-4 \
  --accelerator=type=nvidia-tesla-t4,count=1,gpu-driver-version=latest \
  --spot --num-nodes=1 --enable-autoscaling --min-nodes=0 --max-nodes=2 \
  --node-labels=pool=t4-serving --disk-size=100
```

**3. Connect kubectl and check the GPU:**

```bash
gcloud container clusters get-credentials slm-workshop --zone=$ZONE
kubectl get nodes -L pool
kubectl describe nodes -l pool=t4-serving | grep -A1 "nvidia.com/gpu"
```

**4. Follow the labs from Day 4, step 5** (the GPU test pod) and the [deployment runbook](runbook.md). The chart's `nodeSelector` and toleration already match this node pool.

**5. Delete the cluster after each session:**

```bash
gcloud container clusters delete slm-workshop --zone=$ZONE --quiet
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `Quota 'GPUS_ALL_REGIONS' exceeded` | Request the global GPU quota (Overview, step 0) |
| `ZONE_RESOURCE_POOL_EXHAUSTED` | No GPU free in that zone right now: try another zone from the list, or retry later |
| Spot VM stops by itself | It was reclaimed: start it again (`gcloud compute instances start`), or use on-demand for a demo |
| `nvidia-smi` not found right after boot | The driver is still installing; wait 2–3 minutes and reconnect |
| Pod stays Pending on GKE | `kubectl describe pod`: check the GPU node exists (`--min-nodes=0` may have scaled it to zero; it scales up in a few minutes) |
