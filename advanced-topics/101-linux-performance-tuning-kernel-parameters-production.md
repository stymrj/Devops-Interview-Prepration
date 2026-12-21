# Linux Performance Tuning & Kernel Parameters in Production Interview Preparation Guide

*How to Answer Linux Performance Tuning Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Measure First, Tune Second](#measure-first-tune-second)
2. [The Knobs That Actually Matter](#the-knobs-that-actually-matter)
3. [When Tuning Goes Wrong](#when-tuning-goes-wrong)

---

## Measure First, Tune Second

### Q1: A server is slow. Where do you start before touching any kernel parameter?

**How to Answer:**

"I start by proving which resource is actually saturated, because tuning the wrong layer just adds noise. I check CPU with `top` or `mpstat`, memory and swap with `free` and `vmstat`, disk wait with `iostat`, and network errors with `ss` and `ip -s link`. The USE method keeps me honest: utilisation, saturation and errors for every resource. Only when I can name the bottleneck do I change a single setting, then measure again."

```bash
vmstat 1 5        # r/b queues, swap si/so, wa = IO wait
iostat -xz 1 3    # %util and await per device
ss -s             # socket summary, TIME-WAIT count
```

**Key Point:** "No measurement, no tuning — I'd just be guessing with extra steps."

---

### Q2: What is sysctl, and how do you make a change survive a reboot?

**How to Answer:**

"`sysctl` is the interface to kernel parameters exposed under `/proc/sys`. I can change a value live with `sysctl -w`, which is perfect for testing because it disappears on reboot. Once I've proven it helps, I write it into a file under `/etc/sysctl.d/` so it is applied at boot, and I keep that file in version control or Ansible. That way the setting is reviewed, reproducible and not a mystery someone left on one box."

```bash
sysctl net.core.somaxconn                 # read current value
sudo sysctl -w net.core.somaxconn=4096    # live test only
echo 'net.core.somaxconn = 4096' | sudo tee /etc/sysctl.d/99-app.conf
sudo sysctl --system                      # apply all config files
```

**Key Point:** "Test live with `-w`, persist in `/etc/sysctl.d/`, manage it as code."

---

### Q3: How do you tell whether you have a CPU problem or an I/O problem?

**How to Answer:**

"I look at where the CPU time is going, not just how busy it looks. High user or system time with a long run queue means real CPU pressure, so I profile the process. High `iowait` with tasks stuck in uninterruptible sleep — the `D` state — means threads are waiting on disk or a hung filesystem, and adding CPU will not help. I also check steal time on virtual machines, because that tells me the hypervisor is taking CPU away from my guest."

```bash
mpstat -P ALL 1 3    # %usr %sys %iowait %steal per CPU
ps -eo pid,stat,comm | awk '$2 ~ /D/'   # tasks stuck on I/O
```

**Key Point:** "Busy CPU and waiting CPU need opposite fixes — split them first."

---

## The Knobs That Actually Matter

### Q4: Your app hits "too many open files". How do you fix it properly?

**How to Answer:**

"First I check whether it is the process limit or the system-wide limit, because they fail differently. Per-process limits come from `ulimit` and, for services, the systemd `LimitNOFILE` setting — raising only the shell limit does nothing for a daemon. I also count what the process actually holds, since a file-descriptor leak will eat any limit I set. So I raise the limit to a sane value and fix the leak; doing only one of those just delays the outage."

```bash
cat /proc/$(pgrep -o nginx)/limits | grep -i 'open files'
ls /proc/$(pgrep -o nginx)/fd | wc -l     # descriptors in use
systemctl show nginx -p LimitNOFILE
```

**Key Point:** "Raise the service limit, then find out why descriptors are piling up."

---

### Q5: What do vm.swappiness and vm.overcommit_memory actually control?

**How to Answer:**

"`vm.swappiness` controls how eagerly the kernel swaps anonymous pages versus dropping page cache — lower values, like 10, suit most database and cache servers. `vm.overcommit_memory` decides whether the kernel promises more memory than exists: mode 0 is heuristic, mode 1 always allows it, and mode 2 is strict. Strict mode sounds safe but can make Redis forks and large allocations fail, so I choose per workload, not by habit. And I watch the OOM killer either way, because overcommit means the bill arrives later."

```bash
sysctl vm.swappiness vm.overcommit_memory
dmesg -T | grep -i 'out of memory' | tail
```

**Key Point:** "Swappiness is a preference, overcommit is a promise — both are workload decisions."

---

### Q6: A high-traffic API drops connections under load. Which network parameters do you check?

**How to Answer:**

"I check the listen backlog first: `net.core.somaxconn` caps the completed-connection queue, and if the app's `listen()` backlog is bigger than that cap, the kernel silently uses the cap. Then I look at `net.ipv4.tcp_max_syn_backlog` for half-open connections during SYN bursts. I confirm with `ss -lnt` — if the accept queue is full, the numbers tell me before I change anything. Raising the cap without the app accepting fast enough just moves the queue, so both sides get fixed together."

```bash
ss -lnt 'sport = :443'     # Recv-Q vs Send-Q on the listener
sysctl net.core.somaxconn net.ipv4.tcp_max_syn_backlog
```

**Key Point:** "Backlog drops are silent — check the accept queue before blaming the network."

---

### Q7: What is conntrack, and why does it bite Kubernetes nodes and NAT gateways?

**How to Answer:**

"Conntrack is the kernel's connection-tracking table that stateful firewalling and NAT depend on. Every tracked flow takes an entry, and when the table fills up, new connections are dropped with a `nf_conntrack: table full` message in the kernel log. It bites NAT gateways and busy Kubernetes nodes because thousands of short-lived connections churn through one table. I monitor the count against `nf_conntrack_max`, raise it with memory in mind, and shorten timeouts for states like TIME-WAIT where the workload allows."

```bash
sysctl net.netfilter.nf_conntrack_max
cat /proc/sys/net/netfilter/nf_conntrack_count
dmesg -T | grep -i conntrack | tail
```

**Key Point:** "A full conntrack table drops new connections — watch count versus max."

---

### Q8: TIME-WAIT sockets are piling up. Is that a problem, and what do you do?

**How to Answer:**

"Usually not — TIME-WAIT is the side that closed first making sure late packets don't corrupt a new connection, so a busy client or proxy will naturally have many. It becomes a problem when ephemeral ports run out, which I check against `net.ipv4.ip_local_port_range`. My fixes are boring on purpose: reuse connections with keep-alive and pooling, widen the port range if needed, and avoid `tcp_tw_recycle`, which was removed from the kernel because it broke NATed clients. I never tune TIME-WAIT away just to make `ss` look clean."

```bash
ss -s | grep -i timewait
sysctl net.ipv4.ip_local_port_range
```

**Key Point:** "TIME-WAIT is protection, not a leak — fix port exhaustion, not the state."

---

### Q9: How do CPU affinity, NUMA and huge pages come up in tuning conversations?

**How to Answer:**

"They matter when latency matters more than throughput. Pinning a process to specific CPUs with `taskset` or systemd `CPUAffinity` keeps its cache warm and avoids migration jitter. On multi-socket machines, NUMA means memory attached to another socket is slower, so I keep a process and its memory on the same node. Huge pages cut page-table overhead for big-memory workloads like databases, at the cost of reserved memory nothing else can use. I reach for these only after profiling shows the simple stuff is done."

```bash
lscpu | grep -i numa
numactl --hardware
grep -i hugepages /proc/meminfo
```

**Key Point:** "Affinity, NUMA and huge pages are latency tools — profile first, pin later."

---

### Q10: What do I/O schedulers and dirty-page settings change?

**How to Answer:**

"The I/O scheduler decides how disk requests are merged and ordered; on modern NVMe, `none` or `mq-deadline` usually beats schedulers designed for spinning disks. Dirty-page settings like `vm.dirty_ratio` control how much unwritten data the kernel buffers before forcing writeback. Letting it grow too large gives great burst numbers, then a long stall when the kernel flushes everything at once. For databases I keep dirty limits modest so write latency stays predictable instead of spiky."

```bash
cat /sys/block/nvme0n1/queue/scheduler
sysctl vm.dirty_ratio vm.dirty_background_ratio
grep -i dirty /proc/meminfo
```

**Key Point:** "Buffering hides disk latency until it doesn't — keep writeback boring and steady."

---

## When Tuning Goes Wrong

### Q11: Someone copied a "performance tuning" sysctl file from a blog. What worries you?

**How to Answer:**

"Most copied files mix dead settings, cargo-cult values and a few genuinely dangerous ones. Some parameters no longer exist, some only help specific old workloads, and things like disabling SYN cookies or loosening memory protections trade safety for nothing. I audit every line: what does it do, what evidence says we need it, and how will we know if it hurt? Anything without an answer gets removed, because an unexplained knob is a future incident with a head start."

**Key Point:** "Every tuned value needs an owner, a reason and a measurement."

---

### Q12: How do you roll out a kernel parameter change safely in production?

**How to Answer:**

"I treat it like any other production change: one parameter, one canary host or node pool, with before-and-after metrics on latency, errors and the specific counter the change targets. The change goes through Ansible or the image build, never by hand, so every host converges to the same state. I also write down the rollback value before I start. If the canary doesn't clearly improve, I revert — 'probably helps' is not a reason to keep a knob forever."

**Key Point:** "One knob, one canary, metrics before and after, rollback written down."

---

### Q13: Walk me through a real tuning incident you would describe in an interview.

**How to Answer:**

"I'd describe a proxy tier dropping new connections at peak while CPU and memory looked fine. `ss` showed the listen queue pinned at its cap, and `somaxconn` was still the small default while the app asked for a much larger backlog. We raised the kernel cap and the app backlog together on one canary, watched accept-queue depth and connection errors drop, then rolled it out through Ansible. The lesson I close with is that the fix was small — finding the silent queue was the actual work."

**Key Point:** "The memorable part is the diagnosis, not the one-line fix."

---
