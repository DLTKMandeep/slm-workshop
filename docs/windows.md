# Windows guide: setup, Day 0 homework and lab differences

## How Windows users work in this workshop

On Windows you do all workshop work inside **WSL2**, a real Ubuntu Linux that runs inside Windows. Once it’s set up, every `bash` command in the [Mac participant guide](guide.md) and the [Day 0 homework](day0.md) works as written, except a handful of Mac-only commands listed in the table below. Your browser stays on Windows, and servers you start in WSL open at `http://localhost:...` in that browser as usual.

| Where | What runs there |
| --- | --- |
| Windows | Browser (Kaggle, Colab, Grafana, Argo CD), VS Code, Windows Terminal |
| WSL2 Ubuntu (in Windows Terminal) | Every command in the guides: `git`, `kubectl`, `helm`, Python, Locust, Ollama |
| Cloud (Kaggle, Modal, the shared cluster) | The model itself on NVIDIA GPUs, the same as for Mac users |

**Requirements:** Windows 11, or Windows 10 version 22H2 or later; 16 GB RAM recommended (8 GB works but use only the smallest model in the warm-up); administrator rights to install WSL. Use this guide in place of Part A of the participant guide and Tasks 1, 3 and 6 of the Day 0 homework; everything else is the same.

**Golden rule:** keep the workshop repo in your Linux home folder (`~/workshop`), never under `/mnt/c/...`. Files on the Windows drive are slow from WSL and break file permissions.

## Part A for Windows — set up WSL2 and the tools (about 75 minutes)

This replaces Part A of the participant guide. It ends with the same all-OK check.

### W1. Install WSL2 with Ubuntu

Open **PowerShell as Administrator** (Start → type PowerShell → right-click → Run as administrator):

```powershell
wsl --install -d Ubuntu-24.04
```

Restart when asked. Ubuntu then opens and asks for a Linux username and password (they can differ from your Windows login; remember the password, `sudo` asks for it). Then, in PowerShell:

```powershell
wsl --update
wsl -l -v
```

The last command must show `Ubuntu-24.04` with **VERSION 2**.

### W2. Set up Windows Terminal

Windows Terminal is built into Windows 11 (on Windows 10: `winget install Microsoft.WindowsTerminal`). Open it → Settings → **Default profile: Ubuntu-24.04** → Save. Now **Ctrl+Shift+T** opens a new Ubuntu tab; the guides’ “second tab” means this.

### W3. Install base packages (Ubuntu tab)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential curl git unzip wslu
```

`wslu` gives you `wslview`, which opens files and URLs in Windows (the Mac guides use `open`).

### W4. Install Homebrew for Linux, then the same tools as the Mac guide

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
brew install gh kubectl helm k9s kubectx jq yq uv argocd cloudflared opa
brew install argoproj/tap/kubectl-argo-rollouts
```

WSL’s shell is **bash**, so wherever the Mac guide says `~/.zshrc`, use `~/.bashrc`.

**Windows on ARM (Snapdragon laptops):** Homebrew for Linux doesn’t support ARM; install each tool from its official Linux arm64 release instead, and come to the setup clinic.

### W5. Install VS Code on Windows and connect it to WSL

In PowerShell: `winget install Microsoft.VisualStudioCode`. Open VS Code → Extensions → install **WSL** (by Microsoft). From now on, in an Ubuntu tab, `code .` opens the current folder in VS Code, running against WSL.

Stop Windows line endings breaking scripts:

```bash
git config --global core.autocrlf input
```

### W6. Accounts, repo and Python (Ubuntu tab)

Create the same accounts as the Mac guide’s step A4 (GitHub, Hugging Face, Kaggle with **phone verification**, Colab, Modal). Then:

```bash
gh auth login            # choose HTTPS; it shows a code, open the URL in your Windows browser
gh auth setup-git
mkdir -p ~/workshop && cd ~/workshop
gh repo fork <facilitator-org>/slm-workshop --clone
cd slm-workshop
uv venv --python 3.12
source .venv/bin/activate
uv pip install openai httpx locust modal "huggingface_hub[cli]" pandas matplotlib guidellm
hf auth login
modal setup              # open the printed URL in your Windows browser if none opens
```

Every new Ubuntu tab: `cd ~/workshop/slm-workshop && source .venv/bin/activate`.

### W7. Connect to the cluster (from Day 4)

Your browser saves the kubeconfig to the Windows Downloads folder, which WSL sees under `/mnt/c`:

```bash
mkdir -p ~/.kube
mv /mnt/c/Users/<your-windows-username>/Downloads/team-a.kubeconfig ~/.kube/
chmod 600 ~/.kube/team-a.kubeconfig
echo 'export KUBECONFIG=~/.kube/team-a.kubeconfig' >> ~/.bashrc
source ~/.bashrc
kubectl get pods -n team-a
```

### W8. Windows housekeeping

- **No sleep during sessions:** Settings → System → Power → Screen and sleep → when plugged in, set sleep to **Never**. (Windows has no `caffeinate`; just run the command without it.)
- **Corporate VPN or proxy:** if WSL can’t reach the internet, see Troubleshooting below.
- Port 5000 is free on Windows; the Mac AirPlay step doesn’t apply.

### W9. Check everything (Ubuntu tab)

```bash
cd ~/workshop/slm-workshop && source .venv/bin/activate
for t in git gh kubectl helm k9s uv argocd cloudflared jq opa wslview; do command -v $t >/dev/null && echo "OK  $t" || echo "MISSING  $t"; done
python -c "import openai, locust, modal; print('OK  python packages')"
gh auth status && hf auth whoami && modal profile current
pwd | grep -q '^/home/' && echo "OK  repo is in the Linux home folder" || echo "MOVE the repo out of /mnt/c"
```

- [ ] Every line prints OK; screenshot it for your Day 0 proof

## Day 0 homework on Windows

Same six tasks, same deadline and same proof as the Day 0 homework doc; only Tasks 1, 3 and 6 change.

| Task | On Windows |
| --- | --- |
| 1. Set up your machine | Part A for Windows above (W1–W9) instead of the Mac steps |
| 2. Prove GPU access | Unchanged: it’s all in the browser |
| 3. Warm-up lab | Install Ollama inside WSL (below) |
| 4. Pre-reading | Unchanged |
| 5. Maths warm-up | Unchanged |
| 6. Kubernetes refresher (optional) | Docker inside WSL, then the same kind commands (below) |

### Task 3 on Windows — Ollama inside WSL

Install Ollama in Ubuntu, not as the Windows app, so the workshop script reaches it at `localhost` with no network setup:

```bash
curl -fsSL https://ollama.com/install.sh | sh
curl -s localhost:11434 && echo   # prints "Ollama is running"; if not, run `ollama serve` in a second tab
ollama pull qwen3.5:0.8b
ollama pull qwen3.5:4b            # skip on 8 GB laptops or laptops without an NVIDIA GPU
```

- **Laptop with an NVIDIA GPU:** keep the Windows NVIDIA driver up to date and Ollama in WSL uses the GPU automatically.
- **No NVIDIA GPU:** Ollama runs on the CPU. The 0.8B model is fine; the 4B will be slow, which is itself a useful lesson in why we serve on GPUs.

Then steps 2–5 of Task 3 are exactly as written in the homework (`ollama run ... --verbose`, then `ttft.py` with `BASE_URL=http://localhost:11434`).

### Task 6 on Windows — Kubernetes refresher

You need Docker. Either install **Docker Desktop** for Windows with the WSL2 backend (check the licence terms for work laptops), or install Docker Engine inside Ubuntu, which is free:

```bash
sudo apt install -y docker.io
sudo usermod -aG docker $USER
# close and reopen the Ubuntu tab, then:
docker run --rm hello-world
brew install kind
```

Now follow Task 6 as written, with one change: replace `open http://localhost:8080` with `wslview http://localhost:8080`.

## Lab differences: Mac command → Windows (WSL) equivalent

For Days 1–10, follow the participant guide as written and swap in the right-hand column wherever you meet the left. Everything not listed is identical.

| The Mac guide says | On Windows (inside the Ubuntu tab) |
| --- | --- |
| Terminal (zsh) | Windows Terminal → Ubuntu tab (bash) |
| Cmd+T for a second tab | Ctrl+Shift+T |
| `~/.zshrc` | `~/.bashrc` |
| `open http://localhost:3000` | `wslview http://localhost:3000` |
| `open results/day02/goodput.png` | `wslview results/day02/goodput.png` |
| `open results/day08/showback.csv` (Numbers) | `wslview results/day08/showback.csv` (opens in Excel) |
| `open -a "Visual Studio Code" scorecard/team-a.md` | `code scorecard/team-a.md` |
| `caffeinate -i <command>` | `<command>` on its own; keep sleep set to Never while plugged in |
| `brew install --cask <app>` | Install the Windows app with `winget install <app>` in PowerShell |
| `~/Downloads/<file>` | `/mnt/c/Users/<your-windows-username>/Downloads/<file>` |
| Kaggle Output files downloaded to `~/Downloads` | Download them, then `cp /mnt/c/Users/<you>/Downloads/*.json results/day02/` |
| `sed -i '' '/pattern/d' file` | `sed -i '/pattern/d' file` (GNU sed takes no empty suffix) |
| AirPlay Receiver / port 5000 note | Not needed on Windows |
| Presidio forward to port 5002 | Works the same; 5000 would also be free |

**Day 10 clean-up on Windows:**

```bash
pkill -f "kubectl.*port-forward"
modal app list
sed -i '/team-a.kubeconfig/d' ~/.bashrc
rm ~/.kube/team-a.kubeconfig
```

## Troubleshooting on Windows

Most Windows problems are WSL networking or files living on the Windows drive; check those first.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `wsl --install` fails, or mentions virtualization | Virtualization off in the BIOS/UEFI | Enable Intel VT-x or AMD-V (SVM) in the BIOS, then retry; on work laptops ask IT |
| `wsl -l -v` shows VERSION 1 | Old WSL default | PowerShell: `wsl --set-version Ubuntu-24.04 2` |
| No internet inside WSL on a corporate VPN | WSL’s virtual network blocked by the VPN | Create `C:\Users\<you>\.wslconfig` with the lines below, then `wsl --shutdown` in PowerShell and reopen Ubuntu |
| `localhost:3000` won’t open in the Windows browser | Port-forward not running, or localhost forwarding off | Check the forward’s tab is still running; the `.wslconfig` mirrored mode below also fixes forwarding |
| Everything is very slow; `git` or `uv` crawl | Repo under `/mnt/c/...` | Move it: work only in `~/workshop` |
| `bad interpreter: /bin/bash^M` or odd script errors | Windows line endings | `git config --global core.autocrlf input`, then re-clone; edit files with VS Code in WSL mode |
| TLS or certificate errors after the laptop slept | WSL clock drifted | `sudo hwclock -s`, or `wsl --shutdown` and reopen |
| `permission denied` on `docker` | Not in the docker group yet | `sudo usermod -aG docker $USER`, then close and reopen the tab |
| `ollama` is very slow | No NVIDIA GPU, so it runs on CPU | Use `qwen3.5:0.8b` only; expected |
| `wslview: command not found` | `wslu` not installed | `sudo apt install -y wslu` |
| `brew: command not found` in a new tab | Homebrew line missing from `~/.bashrc` | Rerun the two `brew shellenv` lines from W4 |

The `.wslconfig` for corporate networks (Windows 11 22H2 or later):

```ini
[wsl2]
networkingMode=mirrored
dnsTunneling=true
```

Still stuck: post the exact command, the last 20 lines of output and the result of `wsl --version` (run in PowerShell) in the workshop channel.
