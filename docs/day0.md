# Day 0 homework: be ready for kickoff

Finish these six tasks and post your proof by **18:00 IST the day before kickoff**. Day 1 starts on a GPU in the first ten minutes; anyone still installing tools will miss the first lab. Budget about 4 hours in total, spread over two or three evenings.

**On a Windows laptop?** Use the [Windows guide](windows.md) for Tasks 1, 3 and 6; everything else below is the same.

| Task | What you do | Time | Must or optional |
| --- | --- | --- | --- |
| 1. Set up your Mac | Tools, Python environment, accounts | 60 min | Must |
| 2. Prove GPU access | Start a free Kaggle T4 for 5 minutes | 15 min | Must |
| 3. Warm-up lab | Run a small model on your Mac and measure its first token | 45 min | Must |
| 4. Pre-reading | Deck slides 1–24 plus three short pages | 60 min | Must |
| 5. Maths warm-up | Five small calculations you’ll use all week | 30 min | Must |
| 6. Kubernetes refresher | Deploy one app on a local cluster | 45 min | Optional, strongly advised if Kubernetes is new to you |

**Checklist (tick as you go)**

- [ ] Task 1: setup check prints all OK
- [ ] Task 2: `nvidia-smi` output from a Kaggle T4
- [ ] Task 3: local TTFT and ITL numbers written down
- [ ] Task 4: deck slides 1–24 read; three unclear terms written down
- [ ] Task 5: five answers written down
- [ ] Task 6 (optional): an nginx pod running on your laptop
- [ ] Proof posted in the workshop channel

## Task 1 — Set up your Mac (60 min)

Follow **Part A, steps A1–A8** of the [Mac participant guide](guide.md). Skip A6 (cluster access): your team’s kubeconfig arrives on Day 4.

In short:

1. `xcode-select --install`
2. Install Homebrew and add it to your PATH.
3. `brew install git gh kubectl helm k9s kubectx jq yq uv argocd cloudflared` and `brew install argoproj/tap/kubectl-argo-rollouts`
4. Create accounts: GitHub, Hugging Face (read token), Kaggle (with **phone verification**), Google Colab, Modal (free Starter plan).
5. Fork and clone the workshop repo, create the Python environment, run `hf auth login` and `modal setup`.
6. Turn off **AirPlay Receiver** (System Settings → General → AirDrop & Handoff); it holds port 5000.
7. Run the A8 check script.

**Done when:** every line of the A8 check prints `OK`. Screenshot it.

## Task 2 — Prove you can get a GPU (15 min)

This catches the most common Day 1 blocker: no GPU because the Kaggle phone check isn’t done.

1. kaggle.com → **Create → New Notebook**.
2. Right panel → **Settings**: Accelerator **GPU T4 x2**, Internet **On**. If GPU is greyed out, finish phone verification first.
3. In the first cell, run:

```bash
!nvidia-smi
```

4. You should see two **Tesla T4** GPUs with about 15 GB of memory each. Screenshot it.
5. **Stop the session** straight away (power icon in the top bar). Free GPU hours are limited each week; save them for the labs.

If Kaggle won’t give you a GPU, try Colab (Runtime → Change runtime type → T4 GPU) and tell the facilitator.

## Task 3 — Warm-up lab: a small model on your own Mac (45 min)

You will see prefill and decode with your own eyes before touching a cloud GPU. Ollama runs small models on the Mac’s own chip and speaks the same OpenAI-style API that vLLM does, so the Day 1 measuring script works against it unchanged. This is practice only: production serving in the workshop is vLLM on NVIDIA GPUs.

**1. Install Ollama and pull two models**

```bash
brew install ollama
ollama serve                     # leave this running in a second Terminal tab (Cmd+T)
```

In your first tab:

```bash
ollama pull qwen3.5:0.8b
ollama pull qwen3.5:4b           # about 3.4 GB; skip it on an 8 GB Mac
```

**2. See prefill vs decode speed**

```bash
ollama run qwen3.5:0.8b --verbose "Explain a KV cache in two sentences."
```

At the end, Ollama prints timing lines. **Prompt eval rate** is prefill speed (reading the prompt); **eval rate** is decode speed (writing tokens). Write both down. Repeat with `qwen3.5:4b`.

**3. Measure TTFT and ITL with the workshop script**

In `labs/day01/ttft.py`, change the model line to `model=os.environ.get("MODEL", "workshop-4b"),`. Then:

```bash
cd ~/workshop/slm-workshop && source .venv/bin/activate
export BASE_URL=http://localhost:11434 API_KEY=ollama MODEL=qwen3.5:0.8b
python labs/day01/ttft.py short
python labs/day01/ttft.py workshop
```

Repeat with `MODEL=qwen3.5:4b`.

**4. Try two requests at once**

```bash
for i in 1 2; do python labs/day01/ttft.py workshop & done; wait
```

**5. Fill in this table and bring it to Day 1**

| Model | Prompt eval rate (tok/s) | Eval rate (tok/s) | TTFT p50, short (ms) | TTFT p50, workshop (ms) | ITL p50 (ms) |
| --- | --- | --- | --- | --- | --- |
| qwen3.5:0.8b |  |  |  |  |  |
| qwen3.5:4b |  |  |  |  |  |

**Think about (one line each):**

- Why does the long “workshop” prompt hurt TTFT much more than ITL?
- Why did running two requests at once roughly double the wait? (Day 2’s continuous batching is the answer we’ll see on a GPU.)
- These Qwen3.5 models can “think” before answering. How would hidden thinking tokens change the TTFT a user feels?

## Task 4 — Pre-reading (60 min)

Read with one goal: on Day 1, explain prefill vs decode and TTFT vs ITL to a colleague in one minute each.

- [ ] **Deck slides 1–16:** the role, the serving stack at a glance (slide 14), the reference workload. Redraw slide 14 from memory on paper.
- [ ] **Deck slides 17–24:** prefill vs decode, TTFT, ITL, throughput vs goodput. For each, say the “Say it” line out loud.
- [ ] [vLLM: easy, fast and cheap LLM serving with PagedAttention](https://blog.vllm.ai/2023/06/20/vllm.html) — the original blog post; read the first half.
- [ ] [vLLM documentation](https://docs.vllm.ai) — skim the Quickstart page on the OpenAI-compatible server.
- [ ] [Kubernetes: Pods](https://kubernetes.io/docs/concepts/workloads/pods/) — the concept page; enough to know what a pod, a Deployment and a Service are.

Write down **three terms you still can’t explain**. We start Day 1 with them.

## Task 5 — Maths warm-up (30 min)

You will do these calculations every day of the workshop. Show your working; bring the answers to Day 1, where we go through them.

1. **Weights.** How much GPU memory do the weights of a 4-billion-parameter model need in float16 (2 bytes per parameter)? And in INT4 (half a byte)?
2. **KV cache.** A model has 36 layers, 8 KV heads and a head dimension of 128. In float16, KV cache per token = 2 × layers × KV heads × head dimension × 2 bytes. How many KB is that per token? How many GB for one request using 8,192 tokens? If 6 GB of the T4 is left after the weights, how many such full-length requests fit at once?
3. **Load shape.** At peak the workshop assistant gets 10 requests per second, each with 2,000 prompt tokens and 150 output tokens. What are the prefill and decode loads in tokens per second, and what is their ratio?
4. **What the user feels.** TTFT is 0.4 s and ITL is 40 ms. How long until a 150-token answer has finished streaming?
5. **Cost.** A T4 costs ₹30 per hour and serves 3 requests per second within the SLO, each with 150 output tokens. What is the cost per 1 million output tokens at 100% utilization? And at a more honest 60%?

## Task 6 (optional) — Kubernetes refresher on your laptop (45 min)

Do this if you have never deployed anything to Kubernetes; from Day 5 the labs assume you know pods, Deployments, Services and port-forwards. It needs a container runtime on the Mac: Docker Desktop or OrbStack (check the licence terms if it’s a work laptop).

```bash
brew install --cask orbstack        # or install Docker Desktop instead, then open it once
brew install kind
kind create cluster --name warmup
kubectl get nodes
```

Deploy, expose and open a web server:

```bash
kubectl create deployment hello --image=nginx
kubectl expose deployment hello --port 80
kubectl get pods -w                                  # Ctrl+C once it is Running
kubectl port-forward svc/hello 8080:80               # leave running, then in another tab:
open http://localhost:8080
```

See Kubernetes heal itself:

```bash
kubectl scale deployment hello --replicas 3
kubectl delete pod -l app=hello --wait=false
kubectl get pods -w                                  # new pods replace the deleted ones
```

Clean up: `kind delete cluster --name warmup`.

## Submit your proof

Post one message in the workshop channel by **18:00 IST the day before kickoff**, with your name and:

1. Screenshot of the Task 1 check (all `OK`)
2. Screenshot of `nvidia-smi` from Kaggle (Task 2)
3. Your Task 3 table
4. Your five Task 5 answers
5. Your three unclear terms
6. Whether you did Task 6

## Getting help

Stuck for more than 20 minutes on one step? Check the **Troubleshooting on a Mac** table in the [Mac participant guide](guide.md) first. Still stuck: post the exact command and the last 20 lines of its output in the workshop channel. The facilitator runs an optional 30-minute setup clinic the evening before kickoff for anyone not yet green.
