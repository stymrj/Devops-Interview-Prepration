# eBPF & Kernel-Level Observability — Hands-On Lab

Nine drills that turn eBPF answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need a Linux box with a modern kernel (5.8+ for the full toolset) — a local VM, a cloud instance, or a kind cluster node you control. Install the tools first:

```bash
# bpftrace for one-liners, bcc-tools for the ready-made scripts.
sudo apt install -y bpftrace bpfcc-tools linux-headers-$(uname -r)
bpftrace --version && execsnoop-bpfcc --help | head -3
```

---

## Exercise 1: Count syscalls by process with a bpftrace one-liner

**Goal:** See eBPF running in under a minute and prove the kernel is observable without touching any application.

**Steps:**

```bash
# Watch the top syscall-makers for 10 seconds, then stop with Ctrl-C.
sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); } interval:s:10 { exit(); }'
```

**What you should see:** A ranked list of process names and counts — `systemd`, `chrome`, or your shell at the top. No application was instrumented; the kernel reported everything.

**Why it matters:** This is the demo that makes Q1 and Q2 concrete — a program loaded, verified, JIT-compiled, and reporting from the kernel in one command.

---

## Exercise 2: Find which process is spawning what

**Goal:** Use execsnoop to catch short-lived processes that never show up in `ps`.

**Steps:**

```bash
# Terminal 1: watch every new process.
sudo execsnoop-bpfcc
# Terminal 2: trigger some churn.
for i in 1 2 3; do sleep 0.1; ls /tmp >/dev/null; curl -s https://example.com >/dev/null; done
```

**What you should see:** Every `ls`, `curl`, and `sleep` spawn listed with PID, parent PID, and return code — including processes that lived for milliseconds.

**Why it matters:** Short-lived process churn is invisible to polling tools and a classic cause of fork bombs and cron storms — Q6's tracing story starts here.

---

## Exercise 3: Trace file opens and find the noisy reader

**Goal:** Use opensnoop to find which process is hammering a file.

**Steps:**

```bash
# Terminal 1: watch opens, filtering to one noisy path.
sudo opensnoop-bpfcc | grep -E "passwd|hosts|resolv" &
# Terminal 2: generate opens.
cat /etc/passwd >/dev/null; getent hosts example.com; cat /etc/resolv.conf
```

**What you should see:** Each open with the process name, PID, file descriptor, and path — proof that every file access passes through the kernel hook you attached to.

**Why it matters:** This is the file-level version of Q6 — when a service is slow, opensnoop tells you whether it's waiting on a config file, a socket, or a log it keeps re-reading.

---

## Exercise 4: Measure TCP connect latency

**Goal:** Separate network slowness from application slowness with one tool.

**Steps:**

```bash
# Terminal 1: histogram of connect latencies.
sudo tcplat-bpfcc
# Terminal 2: make some connections.
curl -s https://example.com >/dev/null
curl -s https://github.com >/dev/null
sleep 2; ping -c 2 8.8.8.8 >/dev/null
```

**What you should see:** A latency histogram in microseconds — most connects in the low hundreds of microseconds on a healthy network, with outliers standing out clearly.

**Why it matters:** This is the first step of the Q13 walkthrough — if connects are slow, the problem is the network or the downstream, and no amount of application profiling will find it.

---

## Exercise 5: Find the disk bottleneck behind a slow service

**Goal:** Use biolatency to prove a slow write is a disk problem, not an app problem.

**Steps:**

```bash
# Terminal 1: watch block I/O latency.
sudo biolatency-bpfcc
# Terminal 2: generate disk load.
dd if=/dev/zero of=/tmp/bigfile bs=1M count=200 conv=fdatasync
sync; rm -f /tmp/bigfile
```

**What you should see:** A histogram of disk latencies — and the high-latency tail growing while `dd` runs. If the 99th percentile jumps into the tens of milliseconds, the volume is saturated.

**Why it matters:** Interviewers love the "is it the app or the disk" question — Q13's second step — and this is the tool that answers it in one command.

---

## Exercise 6: Trace DNS queries per process

**Goal:** Attribute every DNS lookup to the process and container that made it.

**Steps:**

```bash
# bpftrace: log DNS queries (UDP port 53) with the calling process.
sudo bpftrace -e 'tracepoint:net:netif_receive_skb /args->skb->protocol == 0x0800/ { @[comm] = count(); }' &
# Simpler: watch resolver syscalls directly.
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_sendto /args->fd >= 0/ { printf("%s pid=%d\n", comm, pid); }' &
getent hosts example.com; getent hosts github.com
```

**What you should see:** Each lookup attributed to a process name and PID. In a container, run it on the host and the container's process shows up by name — that's the attribution Q7 promises.

**Why it matters:** DNS is the silent latency killer in microservices — a dead resolver adds hundreds of milliseconds per call, and this is how you catch it before blaming the application.

---

## Exercise 7: Write your own eBPF program with libbpf and CO-RE

**Goal:** Move from one-liners to a real program that compiles once and runs on any modern kernel.

**Steps:**

```bash
# Scaffold a minimal CO-RE program: count opens per process, in C.
mkdir -p ebpf-lab && cd ebpf-lab
cat > count_opens.bpf.c <<'EOF'
#include "vmlinux.h"
#include <bpf/bpf_helpers.h>
char LICENSE[] SEC("license") = "GPL";
struct { __uint(type, BPF_MAP_TYPE_HASH); __uint(max_entries, 10240);
  __type(key, u32); __type(value, u64); } opens SEC(".maps");
SEC("tracepoint/syscalls/sys_enter_openat")
int count_open(struct trace_event_raw_sys_enter *ctx) {
  u32 pid = bpf_get_current_pid_tgid() >> 32;
  u64 *v = bpf_map_lookup_elem(&opens, &pid);
  u64 one = 1;
  if (v) __sync_fetch_and_add(v, 1); else bpf_map_update_elem(&opens, &pid, &one, BPF_ANY);
  return 0;
}
EOF
clang -O2 -target bpf -c count_opens.bpf.c -o count_opens.bpf.o
llvm-objdump -d count_opens.bpf.o | head -20   # inspect the verified bytecode shape
```

**What you should see:** A compiled `.o` with eBPF bytecode — the artifact the verifier checks and the JIT turns into native code. Loading it needs a loader, but the compile step is where most interview confusion lives.

**Why it matters:** Q2 and Q9 are about the verifier and the load path — writing a real program, even a tiny one, makes those answers first-hand instead of memorised.

---

## Exercise 8: Enforce a runtime security rule with Tetragon

**Goal:** See eBPF-based runtime security catch behaviour, not signatures.

**Steps:**

```bash
# On a kind cluster: install Tetragon and watch exec events.
kind create cluster --name ebpf-lab
kubectl apply -f https://raw.githubusercontent.com/cilium/tetragon/main/examples/quickstart/tetragon.yaml
kubectl rollout status -n kube-system daemonset/tetragon
# Trigger the tripwire: spawn a shell in a pod that should never have one.
kubectl run shell-test --image=busybox -- sleep 300
kubectl exec -it shell-test -- /bin/sh -c "cat /etc/shadow"
kubectl logs -n kube-system -l app.kubernetes.io/name=tetragon --tail=20
```

**What you should see:** Tetragon logging the exec and the file read with the pod, process, and parent process — the exact event Q11 describes, caught live.

**Why it matters:** This turns "runtime security" from a buzzword into a log line you generated yourself — and it's the strongest possible answer to a security follow-up.

---

## Exercise 9: Compare eBPF networking against kube-proxy on a kind cluster

**Goal:** Feel the difference Cilium's eBPF datapath makes versus iptables-based kube-proxy.

**Steps:**

```bash
# Cluster A: default kube-proxy (iptables).
kind create cluster --name kube-proxy-lab
kubectl get pods -n kube-system | grep kube-proxy
iptables -S KUBE-SERVICES 2>/dev/null | head -5   # the rule chain Cilium replaces
# Cluster B: Cilium with kube-proxy replacement.
kind create cluster --name cilium-lab --config - <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  disableDefaultCNI: true
  kubeProxyMode: none
nodes:
- role: control-plane
EOF
helm install cilium cilium/cilium --version 1.16.0 --namespace kube-system \
  --set kubeProxyReplacement=true
cilium status --wait
kubectl get pods -n kube-system | grep -E "cilium|kube-proxy"
```

**What you should see:** Cluster A has a long iptables rule chain for every Service; Cluster B has no kube-proxy at all — routing and policy live in eBPF programs you can list with `cilium bpf lb list`.

**Why it matters:** This is Q10 made visible — one iptables chain per service versus one compiled program at the packet path — and it explains why Cilium wins at scale.
