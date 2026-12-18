# AWS: GPU EC2 instance and EKS

Run the workshop service on AWS: a single GPU EC2 instance for Days 1–3, or an EKS cluster with a GPU node group for Days 4–10. Read [the overview](cloud.md) first for credits, quota and cost rules.

## 0. Set up (once)

**Install the CLIs.** Mac or Windows (WSL): `brew install awscli eksctl`.

```bash
aws configure            # or: aws configure sso
export AWS_REGION=ap-south-1
aws sts get-caller-identity
```

**Use the Paid plan.** New accounts on the Free plan can't use every service; switch to the Paid plan in the console (Billing) and your Free Tier credits still apply.

**Request GPU quota.** GPU instances are counted in vCPUs, and new accounts often start at 0. A `g4dn.xlarge` (1 x T4) needs 4 vCPUs. Find the quotas and request at least 8:

```bash
aws service-quotas list-service-quotas --service-code ec2 \
  --query "Quotas[?contains(QuotaName,'G and VT')].[QuotaName,QuotaCode,Value]" --output table
aws service-quotas request-service-quota-increase --service-code ec2 \
  --quota-code <code for "Running On-Demand G and VT instances"> --desired-value 8
```

Request the **All G and VT Spot Instance Requests** quota the same way if you'll use Spot.

**Set a budget alert:** console → Billing and Cost Management → **Budgets** → Create budget → *Monthly cost budget*, $50, alerts at 50% and 90%.

**Check where GPUs are available:**

```bash
aws ec2 describe-instance-type-offerings --location-type availability-zone \
  --filters Name=instance-type,Values=g4dn.xlarge,g6.xlarge \
  --query "InstanceTypeOfferings[].[InstanceType,Location]" --output table
```

`g4dn.xlarge` has one T4; `g6.xlarge` has one L4.

## Path A — One GPU EC2 instance (Days 1–3)

**1. Key pair and a security group that allows SSH only from you:**

```bash
aws ec2 create-key-pair --key-name slm --query KeyMaterial --output text > ~/.ssh/slm.pem
chmod 400 ~/.ssh/slm.pem
MYIP=$(curl -s https://checkip.amazonaws.com)
SG=$(aws ec2 create-security-group --group-name slm-ssh --description "SSH from my IP" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 22 --cidr $MYIP/32
```

**2. Find the Deep Learning AMI** (Ubuntu with NVIDIA drivers):

```bash
AMI=$(aws ssm get-parameter \
  --name /aws/service/deeplearning/ami/x86_64/base-oss-nvidia-driver-gpu-ubuntu-22.04/latest/ami-id \
  --query Parameter.Value --output text); echo $AMI
```

If that parameter isn't found, pick *Deep Learning Base OSS Nvidia Driver GPU AMI (Ubuntu)* in the EC2 console's AMI catalog.

**3. Launch a Spot g4dn.xlarge:**

```bash
ID=$(aws ec2 run-instances --image-id $AMI --instance-type g4dn.xlarge \
  --key-name slm --security-group-ids $SG \
  --instance-market-options MarketType=spot \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=100}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=slm-gpu}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids $ID
IP=$(aws ec2 describe-instances --instance-ids $ID --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
```

**4. Connect with a tunnel to port 8000:**

```bash
ssh -i ~/.ssh/slm.pem -L 8000:localhost:8000 ubuntu@$IP
```

**5. On the instance, install and start vLLM:**

```bash
nvidia-smi
curl -LsSf https://astral.sh/uv/install.sh | sh && source ~/.local/bin/env
uv venv --python 3.12 && source .venv/bin/activate
uv pip install vllm
export VLLM_API_KEY=$(python -c "import secrets; print(secrets.token_urlsafe(16))"); echo $VLLM_API_KEY
vllm serve Qwen/Qwen3.5-4B --served-model-name workshop-4b --dtype half \
  --max-model-len 8192 --api-key $VLLM_API_KEY
```

On a `g6.xlarge` (L4), drop `--dtype half` and try `--quantization fp8`.

**6. From your laptop**, in a new terminal: `export BASE_URL=http://localhost:8000 API_KEY=<the printed key>` and run the Day 1–3 labs against it.

**7. Terminate when done** (the root disk is deleted with it):

```bash
aws ec2 terminate-instances --instance-ids $ID
```

## Path B — EKS cluster with a GPU node group (Days 4–10)

**1. Write `cluster.yaml`.** eksctl picks the GPU-ready AMI for the GPU node group and installs the NVIDIA device plugin automatically.

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: slm-workshop
  region: ap-south-1
managedNodeGroups:
  - name: system
    instanceType: t3.large
    desiredCapacity: 1
  - name: t4-serving
    instanceTypes: ["g4dn.xlarge"]
    spot: true
    desiredCapacity: 1
    minSize: 0
    maxSize: 2
    volumeSize: 100
    labels: {pool: t4-serving}
    taints:
      - {key: nvidia.com/gpu, value: present, effect: NoSchedule}
```

**2. Create the cluster** (about 15–20 minutes; eksctl also writes your kubeconfig):

```bash
eksctl create cluster -f cluster.yaml
kubectl get nodes -L pool
kubectl describe nodes -l pool=t4-serving | grep -A1 "nvidia.com/gpu"
```

**3. Follow the labs from Day 4, step 5** and the [deployment runbook](runbook.md). The chart's `nodeSelector` and toleration match this node group.

**4. Delete the cluster after each session.** The EKS control plane is billed by the hour even with no nodes.

```bash
eksctl delete cluster -f cluster.yaml
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `VcpuLimitExceeded` or `MaxSpotInstanceCountExceeded` | Request the G and VT quota (step 0) for on-demand or Spot |
| `InsufficientInstanceCapacity` | No capacity in that zone now: retry, try another zone or region, or use on-demand |
| SSH times out | Your IP changed: re-run the `authorize-security-group-ingress` line with the new IP |
| GPU node shows no `nvidia.com/gpu` | Check the device plugin pods: `kubectl get ds -A | grep nvidia` |
| Pod stays Pending | `minSize: 0` may have scaled the GPU group to zero; it scales up in a few minutes, or set `desiredCapacity: 1` |
