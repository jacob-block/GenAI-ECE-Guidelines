# GenAI-ECE-Guidelines

## Cluster and Login

The GenAI-ECE cluster consists of four independent machines, accessible via:
```{your-eid}@genai-{1-4}.ece.utexas.edu```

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

  If you do not have a folder here, contact Jacob or Atula to have one created.

---

## Running Jobs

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

- Be mindful during **conference deadlines**:
  - Heavier usage is expected, but try to be considerate.
  - If you notice prolonged heavy usage, politely message the user.
  - If you receive such a message, try to accommodate and schedule jobs accordingly.

---

### CPU Usage Guidelines

- Avoid running **CPU-intensive applications** on the GenAI cluster.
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
