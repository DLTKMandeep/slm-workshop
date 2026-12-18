# LLM deployment runbook: from model card to production endpoint

Every team deploys the same model three times, each closer to production: a notebook on Day 1, a serverless function as homework, and a GitOps-managed Kubernetes service on Day 5. The ten steps below are the Day 5 deployment and the checklist each team must pass before its endpoint takes shared traffic.

| Stage | Where | Day | What it teaches |
| --- | --- | --- | --- |
| Notebook | Kaggle or Colab T4 | 1 | The serving engine, its flags and its metrics |
| Serverless | Modal (free credits) | Homework after Day 3 | Scale to zero, cold start, per-second billing |
| Kubernetes, GitOps | Shared GPU cluster | 5, then every day after | Production deployment: probes, GPU scheduling, rollout, rollback |

### Step 1 — Choose the model and check it fits

- Confirm the licence allows your use (Qwen3.5 small models are Apache 2.0).
- Weights memory = parameters × bytes per parameter: 4B in float16 is about 8 GB; INT4 about 2.5 GB.
- KV cache per token = 2 × layers × KV heads × head dimension × bytes. Read those values from the model's `config.json`.
- What is left of the 16 GB T4 after weights decides max context length and concurrent requests. Write the numbers down; they set the flags in step 4.

### Step 2 — Pin and stage the model artifacts

- Download once, pinned to a commit, never "latest". Confirm the exact repository name on the model card.
- Copy the weights to object storage; nodes pull from there, never from Hugging Face at start-up.
- Record model name, revision and checksum in the model registry (MLflow from Day 10; a YAML file until then).

```bash
export MODEL=Qwen/Qwen3.5-4B   # confirm on the model card
huggingface-cli download $MODEL --revision <commit-sha> --local-dir /models/qwen35-4b
```

### Step 3 — Pick and harden the container image

- Use the official `vllm/vllm-openai` image at a pinned version tag; record it beside the model revision.
- Keep weights out of the image (mounted in step 6) so model and runtime upgrade independently.
- Scan the image (Trivy) and sign it (cosign); Kyverno admits only signed images on Day 9.

### Step 4 — Set the serving configuration

Every flag comes from a Day 1–3 measurement, not a default.

```bash
vllm serve /models/qwen35-4b \
  --served-model-name workshop-4b \
  --dtype half \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.90 \
  --max-num-seqs 64 \
  --enable-prefix-caching \
  --enable-chunked-prefill \
  --enable-lora --lora-modules tax=/models/lora/tax legal=/models/lora/legal \
  --port 8000
```

- `--dtype half`: T4 has no bfloat16.
- `--max-model-len` and `--max-num-seqs`: from the step 1 memory maths and the Day 2 goodput point.
- `--gpu-memory-utilization`: leave headroom; 0.90 on a dedicated GPU, lower if the guard model shares it.

### Step 5 — Smoke-test before Kubernetes

```bash
curl -s localhost:8000/health
curl -s localhost:8000/v1/models
curl -s localhost:8000/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"workshop-4b","messages":[{"role":"user","content":"Say hello"}],"max_tokens":20}'
curl -s localhost:8000/metrics | grep vllm:
```

### Step 6 — Write the Kubernetes manifests

The paved-road chart renders this per team; every field below is one a production deployment needs.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: workshop-4b
  namespace: team-a
spec:
  replicas: 1
  selector: {matchLabels: {app: workshop-4b}}
  template:
    metadata: {labels: {app: workshop-4b}}
    spec:
      nodeSelector: {pool: t4-serving}
      tolerations:
        - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
      terminationGracePeriodSeconds: 120      # let in-flight streams finish
      containers:
        - name: vllm
          image: vllm/vllm-openai:<pinned-tag>
          args: ["--model", "/models/qwen35-4b", "--served-model-name", "workshop-4b",
                 "--dtype", "half", "--max-model-len", "8192",
                 "--enable-prefix-caching", "--enable-chunked-prefill"]
          ports: [{containerPort: 8000, name: http}]
          resources:
            limits: {nvidia.com/gpu: 1, memory: 24Gi}
            requests: {cpu: "4", memory: 16Gi}
          startupProbe:                         # model load can take minutes
            httpGet: {path: /health, port: 8000}
            periodSeconds: 10
            failureThreshold: 60
          readinessProbe:
            httpGet: {path: /health, port: 8000}
            periodSeconds: 5
          volumeMounts:
            - {name: models, mountPath: /models, readOnly: true}
            - {name: shm, mountPath: /dev/shm}
      volumes:
        - name: models
          persistentVolumeClaim: {claimName: model-weights}   # pre-staged from object storage
        - name: shm
          emptyDir: {medium: Memory, sizeLimit: 2Gi}
---
apiVersion: v1
kind: Service
metadata: {name: workshop-4b, namespace: team-a}
spec:
  selector: {app: workshop-4b}
  ports: [{port: 80, targetPort: 8000}]
```

Alternative on the same cluster: a KServe `InferenceService` with its Hugging Face/vLLM runtime, which adds standard rollout and autoscaling APIs. Teams compare the two on Day 5.

### Step 7 — Deploy through GitOps

- Commit the rendered values to `gitops/teams/<team>/` and open a pull request; a teammate reviews it.
- Argo CD syncs the change; nobody runs `kubectl apply` by hand.
- Rollback = revert the commit. Practise it once on Day 5.

### Step 8 — Expose it safely

- No public Service. Traffic enters through the gateway (TLS, team key, rate limits) and the router, as in the fleet diagram.
- The model's own API key and the Hugging Face token live in a Kubernetes Secret, synced from a secrets manager.
- NetworkPolicy: only the gateway and router may reach the model pods.

### Step 9 — Verify before it takes traffic

- Smoke test through the gateway (step 5's calls, with the team key).
- Quality gate: 50 golden questions, score at or above the previous version.
- Load gate: goodput at the SLO within 10% of the Day 2–3 number.
- Dashboard shows TTFT, ITL, queue and GPU metrics for the new pods.

### Step 10 — Operate it

| Symptom | First check | Usual fix |
| --- | --- | --- |
| Pod stuck in Pending | GPU free in the pool? Taint/toleration match? | Free a GPU, fix the toleration, or queue it |
| CrashLoop at start | Logs: CUDA out of memory? | Lower `--max-model-len` or `--gpu-memory-utilization`; use the INT4 build |
| Ready after many minutes | Weights pulled at start-up? | Pre-stage weights on the node; pre-pull the image |
| TTFT climbs, GPU busy | Queue depth, KV-cache use | Scale out (KEDA), cap batch, route long prompts elsewhere |
| Streams cut on rollout | Grace period, readiness | Longer `terminationGracePeriodSeconds`; drain before stop |

**Go-live checklist (every team, Day 5)**

- [ ] Model revision and image tag pinned and recorded
- [ ] Flags justified by measured numbers
- [ ] Startup and readiness probes pass; cold start measured
- [ ] Deployed by Argo CD from a reviewed pull request
- [ ] Reachable only through the gateway with a team key
- [ ] Quality and load gates passed
- [ ] Rollback by git revert rehearsed
- [ ] Dashboard and alerts showing the new pods

