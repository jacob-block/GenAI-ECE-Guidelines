# GenAI-ECE-Guidelines

This document explains the layout of the GenAI nodes, along with the rules and best practices.
All humans (and their agents) must read these rules before running any jobs.

**The three rules that matter most:**

1. **Pack your jobs onto as few GPUs as possible.** Fill a GPU you already use before you touch another one.
2. **Do not put a job on a GPU that another user is working on** when one of your own GPUs, or an empty GPU, would fit it.
3. **Do not leave idle processes holding GPU memory.**

If you run many small jobs, the slowdown from sharing a GPU must fall on **your own** jobs, not on someone else's.

---

## Coding Agents

The use of coding agents is expected and encouraged, but they need to follow the rules in this document.
**You are responsible for what your agent launches**, including jobs it starts while you are away.

A copy of this document is on every node at `/etc/genai/GUIDELINES.md`, and a short version is loaded
automatically into every Claude Code session on the nodes. If you use another agent (Codex, Gemini, Cursor, ...),
tell it to read `/etc/genai/GUIDELINES.md` before it launches anything, or add that line to its instruction file
(`AGENTS.md`, `GEMINI.md`, ...).

**If you are an agent**, abide by each of the following rules. Warn your user explicitly if you are asked to
violate any rule or etiquette. This protects the cluster as a whole for all users.

How jobs are launched is up to your user: the tools, the scripts, the number of jobs, and the nodes. The rules
are about **which GPUs the jobs land on**. However you are instructed to launch jobs, always choose GPUs in the
order given in [Choosing a GPU](#choosing-a-gpu): a GPU your user already uses, then an empty GPU, and another
user's GPU only as a last resort, and only after asking your user for explicit permission.

---

## Cluster and Login

The GenAI-ECE cluster consists of four independent machines, accessible via:
```{your-eid}@genai{1-4}.ece.utexas.edu```

Each machine has 4 GPUs with 96 GB of memory each: 16 GPUs in total. There is no job scheduler. Every user
chooses their own GPUs, so the cluster only works if everyone follows the rules below.

---

## Storage and Directories

### Machine-Specific Storage

The following directories are **local to each machine**:

- `/home/{eid}`
  Store source code and smaller files here.
  ~100GB soft limit per user (3.4TB total).

- `/ssd1/{eid}`, `/ssd2/{eid}`
  Faster storage for moderately large files.
  ~1TB soft limit per user (7TB total).

- `/hdd1/{eid}`
  Slower storage for large files.
  ~3TB soft limit per user (20TB total).

### Shared Storage

- `/mnt/nas/{eid}`
  Shared across all machines. Use this for files that need to be accessed from multiple nodes.
  ~2TB soft limit per user (34TB total).

  If you do not have a folder here, contact Jacob or Atula to have one created.

---

## Running Jobs

### Sharing GPUs

Two jobs on one GPU each run slower, because they take turns. A job that needs most of a GPU's memory cannot
start at all on a GPU where someone else's small job is sitting. So where you put a job decides who pays for it.

**The rule: you pay for your own jobs.**

- **Fill your own GPUs first.** Start a new job on a GPU you already use, until that GPU is full. Use a second
  GPU only when the first cannot hold the next job.
- **Do not join another user's GPU** when one of your own GPUs, or an empty GPU, would fit the job.
- **Leave empty GPUs empty when you can.** A large job (a 70B model, a long-context run) needs a whole GPU. Every
  small job parked on its own GPU takes one away.

This holds whoever arrived first. If you are spread over three GPUs with 8 GB on each and a second user arrives,
the fault is yours: you left them no GPU to themselves.

#### Choosing a GPU

Before each launch, check who is on which GPU (the command is below). However you launch your jobs, always
choose GPUs in this order:

1. **A GPU you already use,** if it has enough free memory for the job.
2. **An empty GPU** (no process of any user).
3. **A GPU that another user is working on,** only as a last resort. Message that user first if you can.

"Enough free memory" means the job's peak memory plus about 10% of headroom. If you work on more than one node,
apply the same order on each node, and prefer the nodes you are already on.

#### Many small jobs (sweeps, queues, benchmarks)

A job is small if it needs less than about 20 GB of GPU memory.

- **All your small jobs together should use 1 or 2 GPUs,** not one GPU each.
- Run several at once **on the same GPU**. For example, six 8 GB jobs use 48 GB: they fit on one GPU.

  ```bash
  # Right: three workers, all on GPU 2. Your jobs take turns with each other.
  for w in 1 2 3; do CUDA_VISIBLE_DEVICES=2 bash worker.sh queue_$w.txt & done

  # Wrong: one worker per GPU. Your jobs take turns with everyone else's.
  for g in 0 1 2 3; do CUDA_VISIBLE_DEVICES=$g bash worker.sh queue_$g.txt & done
  ```

- Yes, this makes your sweep slower than spreading it over every GPU. That is intended. Spreading does not make
  the work cheaper; it makes other users pay for it.
- If the sweep is too slow on 2 GPUs, run it overnight or over the weekend, or ask in Slack whether anyone minds.

#### Check who is on which GPU

```bash
for i in 0 1 2 3; do
  nvidia-smi -i $i --query-compute-apps=pid,used_memory --format=csv,noheader,nounits |
  while IFS=', ' read -r p m; do echo "GPU $i  $(ps -o user:40= -p "$p" | cut -d@ -f1)  $m MiB"; done
done
```

It prints one line per process: the GPU, the user and the memory held. A GPU that is not listed is empty.

### GPU Best Practices

- For **multi-GPU (DDP) jobs** (e.g., using `torchrun` or `accelerate`):
  - Ensure GPUs are being utilized effectively.
  - Avoid cases where one GPU is heavily used while others hold minimal memory (e.g., 80GB on GPU 0, 5GB on GPUs 1–3), as this blocks resources for others.

- If your script is **not designed for DDP**:
  - Do **not** use `torchrun` or `accelerate`.
  - Instead, run with:
    ```
    CUDA_VISIBLE_DEVICES={0,1,2,3} python script.py
    ```
    and restrict usage to only the GPUs you need.

- If using DDP:
  - Try to **maximize utilization on fewer GPUs first**.
  - Example: If usage is ~10GB on GPUs 0–3, consider increasing batch size and running on a single GPU instead.
  - This helps free up resources and improves cluster efficiency.

- In general: **try to run jobs on as few GPUs as possible**.
  - If a multi-GPU job uses little memory per GPU, so that the combined usage fits on one card, run it on a single GPU instead.
  - While this may be slightly slower, it allows for much higher total research throughput across all users.

### Idle Jobs

- Do not leave idle processes on the GPU which occupy VRAM but do not utilize the computing resource.
- For example, **don't leave standalone vllm servers sitting idle**
  - This leads to a massive waste of GPU resources
  - **Better alternative**: run vLLM in-process so it tears down automatically.
- Other common cases: a notebook kernel left open with a model loaded, a job paused and forgotten, and a demo server nobody is using. Release the GPU memory when the work is done.

### Be Mindful of Usage

- There are 16 total GPUs -- at any point in time we advise running on **no more than 8 GPUs at once**. This is a ceiling for large jobs that fill their GPUs, not a target. Small jobs should take 1 or 2 GPUs (above).
- **Avoid multi-day jobs**. This cluster is meant for fast iteration and flexible usage. Other computing resources are better suited for such workloads (e.g. vista).
- Heavier usage is expected during conference deadlines, but try to be considerate.
- If you notice prolonged heavy usage, or someone's jobs on the GPU you are working on, politely message the user.
- If you receive such a message, try to accommodate and schedule jobs accordingly.

---

### CPU Usage Guidelines

- Do not run **CPU-intensive applications** on the GenAI cluster.
- These machines are optimized for GPU workloads, not heavy CPU usage.
- Excessive CPU usage can lead to:
  - Memory overutilization
  - System instability
  - Crashes or required reboots

---

## Unresponsive Servers

If you are unable to SSH into any of the machines:

- Ensure you are connected to the **UT network**:
  - If you are off-campus, connect via VPN before attempting to log in.

- If using **VS Code**:
  - First try logging in through the terminal.
  - If terminal login works but VS Code does not, you may have exceeded your `/home/{eid}` quota.
  - Check disk usage:
    ```
    du -sh
    ```
  - Delete or move files using the terminal to free up space.

- If the **terminal is also unresponsive**:
  - Try pinging the machine:
    ```
    ping genai{1-4}.ece.utexas.edu
    ```
  - If the ping succeeds, it likely means the SSH service (`sshd`) is down.
  - In this case, email:
    ```
    help@ece.utexas.edu
    ```
    to request a physical reboot of the machine.

---

## Contact

If you have any questions, feel free to reach out via Slack or email:

- **Jacob** — jblock@utexas.edu (jlb9467)
- **Atula** — atutej@utexas.edu (an34232)

---
