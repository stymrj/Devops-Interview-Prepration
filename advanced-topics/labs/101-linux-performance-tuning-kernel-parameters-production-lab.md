# Linux Performance Tuning & Kernel Parameters in Production — Hands-On Lab

Nine drills that turn tuning answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need any Linux machine or VM where you have `sudo`. Everything here is read-only or easily reverted — do not run the live-change exercises on a production host.

```bash
uname -r
cat /etc/os-release | head -2
```

---

## Exercise 1: Take a USE-method baseline

**Goal:** Name utilisation, saturation and errors for CPU, memory and disk before changing anything (Q1, Q3).

**Steps:** Run each sampler for a few seconds and write down one number per resource.

```bash
mpstat 1 3
vmstat 1 5
iostat -xz 1 3
free -h
```

**You should see:** `%iowait` and `%steal` separated from `%usr`/`%sys`, swap `si`/`so` columns, and per-device `%util` with `await`.

**Why it matters:** Interviewers want the diagnosis order, not a list of knobs.

---

## Exercise 2: Read, test and persist a sysctl value

**Goal:** Prove the live-test versus persist workflow (Q2).

**Steps:** Read `somaxconn`, change it live, then persist it in a drop-in file and re-apply.

```bash
sysctl net.core.somaxconn
sudo sysctl -w net.core.somaxconn=4096
echo 'net.core.somaxconn = 4096' | sudo tee /etc/sysctl.d/99-lab.conf
sudo sysctl --system | grep somaxconn
```

**You should see:** The value change immediately, then survive `sysctl --system`. Remove the lab file afterwards: `sudo rm /etc/sysctl.d/99-lab.conf`.

**Why it matters:** "Test live, persist as code" is the answer that separates careful engineers.

---

## Exercise 3: Audit every non-default sysctl on the box

**Goal:** Find unexplained tuning someone left behind (Q11).

**Steps:** List drop-in files and diff live values against them.

```bash
ls /etc/sysctl.d/ /run/sysctl.d/ 2>/dev/null
cat /etc/sysctl.d/*.conf 2>/dev/null
sysctl -a 2>/dev/null | wc -l
```

**You should see:** How many parameters exist in total, and how few are deliberately set.

**Why it matters:** Auditing inherited knobs is a real production task, not theory.

---

## Exercise 4: Chase file-descriptor limits

**Goal:** Compare shell, service and actual descriptor usage (Q4).

**Steps:** Check your shell limit, a running service's limit, and its live count.

```bash
ulimit -n
systemctl show systemd-journald -p LimitNOFILE
ls /proc/$(pgrep -o systemd-journald)/fd 2>/dev/null | wc -l
cat /proc/sys/fs/file-nr
```

**You should see:** Three different numbers — shell, service and system-wide allocated file handles.

**Why it matters:** Raising the wrong limit is the classic failed fix for "too many open files".

---

## Exercise 5: Inspect memory policy

**Goal:** Read swappiness, overcommit and OOM history (Q5).

**Steps:**

```bash
sysctl vm.swappiness vm.overcommit_memory vm.overcommit_ratio
grep -E 'MemAvailable|SwapTotal|Dirty' /proc/meminfo
dmesg -T 2>/dev/null | grep -i 'out of memory' | tail -3
```

**You should see:** Your current policy values and whether the OOM killer has ever fired.

**Why it matters:** You should be able to say which mode your own machine runs and why.

---

## Exercise 6: Look at listen queues and socket states

**Goal:** Read accept-queue depth and TIME-WAIT counts like an on-call engineer (Q6, Q8).

**Steps:**

```bash
ss -s
ss -lnt | head -15
sysctl net.core.somaxconn net.ipv4.ip_local_port_range
```

**You should see:** `Recv-Q` (current queue) versus `Send-Q` (cap) on each listener, plus the TIME-WAIT total.

**Why it matters:** Silent backlog drops are found here, not in application logs.

---

## Exercise 7: Check conntrack headroom

**Goal:** See whether the connection-tracking table could ever fill (Q7).

**Steps:**

```bash
sysctl net.netfilter.nf_conntrack_max 2>/dev/null || echo "conntrack module not loaded"
cat /proc/sys/net/netfilter/nf_conntrack_count 2>/dev/null
sudo dmesg -T | grep -i conntrack | tail -3
```

**You should see:** Either a count-versus-max pair, or proof the module is not loaded on this host — both are valid findings.

**Why it matters:** NAT and Kubernetes nodes fail exactly here, with drops and no app error.

---

## Exercise 8: Map NUMA, affinity and huge pages

**Goal:** Know your machine's topology before anyone mentions pinning (Q9).

**Steps:**

```bash
lscpu | grep -iE 'numa|socket|core'
grep -i hugepages /proc/meminfo
taskset -pc $$
```

**You should see:** NUMA node count, huge-page reservation (often zero), and your shell's CPU affinity mask.

**Why it matters:** Latency tuning starts with topology, not flags.

---

## Exercise 9: Write a safe change plan

**Goal:** Turn one knob into a canary rollout with rollback (Q12).

**Steps:** Pick `net.core.somaxconn`. On paper or in a notes file, write: current value, proposed value, the metric that proves it helped (accept-queue depth, connection errors), the canary scope, and the exact rollback command. Then apply it live on this lab box, re-check `ss -lnt`, and revert.

```bash
sysctl net.core.somaxconn
sudo sysctl -w net.core.somaxconn=4096
ss -lnt | head -5
sudo sysctl -w net.core.somaxconn=4096 >/dev/null  # replace with your recorded original
```

**You should see:** A complete change record where rollback was written before the change.

**Why it matters:** This is the story shape interviewers score: measure, canary, verify, revert path.

---
