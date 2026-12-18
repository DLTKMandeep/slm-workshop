# Azure: GPU VM and AKS

Run the workshop service on Azure: a single GPU VM for Days 1–3, or an AKS cluster with a GPU node pool for Days 4–10. Read [the overview](cloud.md) first for credits, quota and cost rules.

## 0. Set up (once)

**Install the CLI.** Mac or Windows (WSL): `brew install azure-cli`.

```bash
az login
az account show --query "{name:name, id:id}"
export LOCATION=centralindia
az group create -n slm-rg -l $LOCATION
```

**Upgrade and request quota.** Free subscriptions can't get quota increases, so upgrade to **pay-as-you-go** (your credit still applies). Then in the portal: **Quotas** → Compute → filter by your region → request at least 4 vCPUs of **Standard NCASv3_T4 Family**, and **Total Regional Spot vCPUs** if you'll use Spot.

**Set a budget alert:** portal → **Cost Management** → Budgets → Add, $50 per month, alerts at 50% and 90%.

**Check where the T4 size is available:**

```bash
az vm list-skus --location $LOCATION --size Standard_NC4as_T4_v3 --output table
```

`Standard_NC4as_T4_v3` has one T4 GPU and 4 vCPUs.

## Path A — One GPU VM (Days 1–3)

**1. Create a Spot VM:**

```bash
az vm create -g slm-rg -n slm-t4 --image Ubuntu2204 --size Standard_NC4as_T4_v3 \
  --priority Spot --eviction-policy Deallocate --max-price -1 \
  --os-disk-size-gb 128 --admin-username azureuser --generate-ssh-keys
```

**2. Install the NVIDIA driver with Azure's extension:**

```bash
az vm extension set -g slm-rg --vm-name slm-t4 \
  --name NvidiaGpuDriverLinux --publisher Microsoft.HpcCompute
```

It runs for several minutes and may reboot the VM.

**3. Connect with a tunnel to port 8000:**

```bash
IP=$(az vm show -d -g slm-rg -n slm-t4 --query publicIps -o tsv)
ssh -L 8000:localhost:8000 azureuser@$IP
```

**4. On the VM, install and start vLLM:**

```bash
nvidia-smi
curl -LsSf https://astral.sh/uv/install.sh | sh && source ~/.local/bin/env
uv venv --python 3.12 && source .venv/bin/activate
uv pip install vllm
export VLLM_API_KEY=$(python -c "import secrets; print(secrets.token_urlsafe(16))"); echo $VLLM_API_KEY
vllm serve Qwen/Qwen3.5-4B --served-model-name workshop-4b --dtype half \
  --max-model-len 8192 --api-key $VLLM_API_KEY
```

**5. From your laptop**, in a new terminal: `export BASE_URL=http://localhost:8000 API_KEY=<the printed key>` and run the Day 1–3 labs against it.

**6. Stop or delete when done:**

```bash
az vm deallocate -g slm-rg -n slm-t4      # stops compute billing; the disk still bills
az group delete -n slm-rg --yes --no-wait # removes everything in the group
```

## Path B — AKS cluster with a GPU node pool (Days 4–10)

**1. Create a small cluster for the platform services:**

```bash
az aks create -g slm-rg -n slm-workshop --node-count 1 \
  --node-vm-size Standard_D4s_v5 --generate-ssh-keys
```

**2. Add a Spot GPU node pool that matches the labs:**

```bash
az aks nodepool add -g slm-rg --cluster-name slm-workshop -n t4serving \
  --node-vm-size Standard_NC4as_T4_v3 --node-count 1 \
  --priority Spot --eviction-policy Delete --spot-max-price -1 \
  --labels pool=t4-serving --node-taints nvidia.com/gpu=present:NoSchedule
az aks get-credentials -g slm-rg -n slm-workshop
```

**3. Install the NVIDIA device plugin.** AKS installs the NVIDIA driver on GPU nodes, but you install the device plugin. It must tolerate both the GPU taint and the taint AKS puts on every Spot node:

```bash
helm repo add nvdp https://nvidia.github.io/k8s-device-plugin && helm repo update
helm install nvdp nvdp/nvidia-device-plugin -n nvidia-device-plugin --create-namespace \
  --set-json 'tolerations=[{"key":"nvidia.com/gpu","operator":"Exists","effect":"NoSchedule"},{"key":"kubernetes.azure.com/scalesetpriority","operator":"Exists","effect":"NoSchedule"}]'
kubectl describe nodes -l pool=t4-serving | grep -A1 "nvidia.com/gpu"
```

(AKS also offers fully managed GPU node pools, in preview, that install the device plugin for you. The steps above work on every AKS version.)

**4. Add the Spot toleration to your model's values.** Because the GPU nodes are Spot, your vLLM pods need one extra toleration besides the GPU one:

```yaml
tolerations:
  - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
  - {key: kubernetes.azure.com/scalesetpriority, operator: Equal, value: spot, effect: NoSchedule}
```

**5. Follow the labs from Day 4, step 5** and the [deployment runbook](runbook.md).

**6. Delete everything after each session:**

```bash
az group delete -n slm-rg --yes --no-wait
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `QuotaExceeded` for NCASv3_T4 | Request the family quota in your region (step 0); free subscriptions must upgrade first |
| `SkuNotAvailable` | The size isn't offered in that region or zone right now: try another region from `az vm list-skus` |
| Spot VM is deallocated | It was evicted: `az vm start -g slm-rg -n slm-t4`, or recreate without `--priority Spot` for a demo |
| GPU node shows no `nvidia.com/gpu` | The device plugin isn't running on it: check its tolerations (step 3) |
| vLLM pod stays Pending on AKS | Add the Spot toleration (step 4) |

Source for the AKS GPU steps: [Use NVIDIA GPUs on AKS](https://learn.microsoft.com/azure/aks/gpu-cluster).
