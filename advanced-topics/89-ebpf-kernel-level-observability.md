# eBPF & Kernel-Level Observability Interview Preparation Guide

*How to Answer eBPF Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [What eBPF Is & How It Works](#what-ebpf-is--how-it-works)
2. [Observability & Debugging with eBPF](#observability--debugging-with-ebpf)
3. [Networking, Security & Production Reality](#networking-security--production-reality)

---

## What eBPF Is & How It Works

### Q1: What is eBPF, in plain terms?

**How to Answer:**

"I'd say eBPF is a way to run small programs inside the Linux kernel without changing the kernel or loading a module. You write a program, the kernel checks it for safety, and then it hooks onto events — a syscall, a network packet, a function call — and runs your code every time that event fires. The classic line is it lets you ask the kernel questions you couldn't ask before, like which process is making this DNS call or why this request is slow, without restarting anything. My line: eBPF is a safe sandbox inside the kernel that runs your code on kernel events, so you can observe and control the system in real time without rebuilding or rebooting anything."

**Key Point:** "eBPF is a safe sandbox inside the kernel that runs your code on kernel events, so you can observe and control the system in real time without rebuilding or rebooting anything."

---

### Q2: How does an eBPF program actually run, end to end?

**How to Answer:**

"I'd say there are four steps and the order matters. First you write the program, usually in C, and compile it to eBPF bytecode. Then you load it and the kernel verifier checks every path — no loops that never end, no out-of-bounds memory, no crashing the kernel — and rejects anything unsafe. Then the JIT compiler turns the bytecode into native machine code, and the program attaches to a hook like a tracepoint or a kprobe. From then on, every time that event fires, your program runs in kernel context and pushes results into a map or a ring buffer your userspace tool reads. My line: compile to bytecode, the verifier proves it's safe, the JIT makes it fast, and it runs on every event the hook fires — the verifier is the reason you can run untrusted code in the kernel."

```bash
# Load a bpftrace one-liner: count syscalls by process, live.
bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'
```

**Key Point:** "Compile to bytecode, the verifier proves it's safe, the JIT makes it fast, and it runs on every event the hook fires — the verifier is the reason you can run untrusted code in the kernel."

---

### Q3: Why is eBPF a big deal compared to traditional monitoring agents?

**How to Answer:**

"I'd say traditional agents sit in userspace and guess — they poll /proc, scrape logs, or need you to instrument every app. eBPF sees the truth at the kernel boundary, where every syscall, packet, and file open passes through, and it sees it for every process with zero code changes. It also sees things userspace can't, like which process opened which socket or how long a disk read actually took. And the overhead is tiny because the program runs in the kernel and only sends summaries up, not raw events. My line: old agents guess from outside the system, eBPF watches from inside the kernel with no code changes and near-zero overhead — that's why every serious observability tool is rebuilding on it."

**Key Point:** "Old agents guess from outside the system, eBPF watches from inside the kernel with no code changes and near-zero overhead."

---

### Q4: What are eBPF maps, and why do they matter?

**How to Answer:**

"I'd say maps are how eBPF programs store state and talk to userspace — they're key-value stores the kernel manages, shared between your eBPF program and the tool reading it. Your program writes a counter or a latency histogram into a map on every event, and userspace reads it out on a timer instead of getting flooded with one event per syscall. The map types matter in interviews: hash maps for lookups, arrays for counters, ring buffers for streaming events, and per-CPU variants so cores don't fight over one lock. My line: maps are the eBPF program's memory and its phone line to userspace — without them you'd have a program that can see everything and tell you nothing."

**Key Point:** "Maps are the eBPF program's memory and its phone line to userspace — without them you'd have a program that can see everything and tell you nothing."

---

### Q5: What's the verifier, and why do eBPF programs get rejected?

**How to Answer:**

"I'd say the verifier is the kernel's bouncer — it simulates every path your program could take before it ever runs, and it rejects anything that could crash or hang the kernel. The classic rejections are unbounded loops, reading memory the program hasn't proven is valid, and programs that are too complex or too large. In interviews the honest answer is that the verifier is the whole reason eBPF is safe to run in production: you can load a random tool's program into a production kernel and trust it won't take the machine down. My line: the verifier proves the program terminates, stays in bounds, and can't crash the kernel — if it rejects your program, it's telling you exactly which guarantee you broke."

**Key Point:** "The verifier proves the program terminates, stays in bounds, and can't crash the kernel — if it rejects your program, it's telling you exactly which guarantee you broke."

---

## Observability & Debugging with eBPF

### Q6: How do you trace a slow request with eBPF?

**How to Answer:**

"I'd say I start at the syscall layer because that's where the time actually goes. I'd run execsnoop to see what's spawning, opensnoop to see file opens, and a TCP latency tracer to see connect times — usually one of those shows the bottleneck in a minute. For a slow HTTP request I'd trace the socket: when did the connect happen, how long to first byte, how long did the kernel wait on the disk or the network. The point I make in interviews is that eBPF answers the question logs can't: is the app slow, or is the kernel, the disk, or the network slow. My line: trace the syscalls and the socket, find where the milliseconds actually live, and only then look at the application code."

```bash
# Watch every new process as it spawns — the fastest way to spot a runaway.
execsnoop-bpfcc
# Watch file opens by process — finds the config or log file a service is hammering.
opensnoop-bpfcc
```

**Key Point:** "Trace the syscalls and the socket, find where the milliseconds actually live, and only then look at the application code."

---

### Q7: How do you debug a DNS problem with eBPF?

**How to Answer:**

"I'd say DNS is the classic eBPF debug because the failure is invisible to the app — it just sees a slow request or a timeout. I'd attach to the DNS query path and record which process asked for which name, how long the resolver took, and whether it timed out or got NXDOMAIN. The killer detail is attribution: eBPF tells you the process and the container that made the query, so you can tell a bad CoreDNS replica from an app hammering a dead domain. My line: don't guess at DNS, trace the query — who asked, what name, how long, and what came back — and the culprit is usually obvious in thirty seconds."

**Key Point:** "Don't guess at DNS, trace the query — who asked, what name, how long, and what came back."

---

### Q8: eBPF vs OpenTelemetry — do they compete?

**How to Answer:**

"I'd say they answer different questions, and the strong teams use both. OpenTelemetry tells you what the application did — spans, traces, business context — but it only sees what the code was instrumented to report. eBPF tells you what the system did — syscalls, packets, disk I/O — with no instrumentation at all, but it has no idea what a checkout or a payment means. The real answer is they're complementary: eBPF catches the infrastructure-level cause, OpenTelemetry gives you the request-level story, and together you go from 'checkout is slow' to 'this pod's disk reads are queuing'. My line: OpenTelemetry explains the application, eBPF explains the system — one without the other leaves half the outage unexplained."

**Key Point:** "OpenTelemetry explains the application, eBPF explains the system — one without the other leaves half the outage unexplained."

---

### Q9: What tools do you actually use — bcc, bpftrace, libbpf?

**How to Answer:**

"I'd say it depends on the job. bpftrace is my one-liner tool — quick debugging on a live box, like a tcpdump for syscalls, and I reach for it first in an incident. bcc is the toolbox of ready-made scripts — execsnoop, opensnoop, tcplife — great when I want an answer without writing C. And libbpf with CO-RE is what I'd use to build a real production tool, because it compiles once and runs on any modern kernel without shipping kernel headers. The interview point is knowing the trade-off: bpftrace for speed, bcc for convenience, libbpf for anything that has to ship. My line: bpftrace to debug, bcc to explore, libbpf to build — and CO-RE is what makes the built thing portable across kernels."

**Key Point:** "bpftrace to debug, bcc to explore, libbpf to build — and CO-RE is what makes the built thing portable across kernels."

---

## Networking, Security & Production Reality

### Q10: How does eBPF power Kubernetes networking — what's Cilium doing?

**How to Answer:**

"I'd say Cilium replaces kube-proxy's iptables rules with eBPF programs attached right where packets enter and leave. Instead of a chain of iptables rules that gets slower as you add services, an eBPF program makes the routing and load-balancing decision in one pass, with the service map looked up in a kernel map. It also gives you identity-based policy — a pod is identified by its labels and its identity, not its IP, so NetworkPolicy enforcement survives pod restarts and IP churn. My line: Cilium moves service routing and policy enforcement from a pile of iptables rules into a compiled program at the packet path — faster at scale, and policy that follows the workload instead of its IP."

**Key Point:** "Cilium moves service routing and policy enforcement from a pile of iptables rules into a compiled program at the packet path."

---

### Q11: How is eBPF used for runtime security?

**How to Answer:**

"I'd say the kernel already sees every security-relevant event — exec, file open, network connect — so eBPF is the natural place to enforce policy. Tools like Falco and Tetragon attach to those events and flag behaviour, not signatures: a shell spawning inside a container that should never have one, a process reading /etc/shadow, a binary making an outbound connection it never made before. The interview point is the difference from a scanner: this catches the attack while it's happening, in the exact process, with the full context of what it did. My line: scanners find known-bad files, eBPF watches live behaviour — a shell in a container that should never have one is the alert, no signature needed."

```bash
# Tetragon: alert on any shell spawned inside a container — the classic runtime tripwire.
kubectl apply -f https://raw.githubusercontent.com/cilium/tetragon/main/examples/quickstart/tetragon.yaml
kubectl exec -it <pod> -- /bin/sh   # watch Tetragon flag the exec in real time
```

**Key Point:** "Scanners find known-bad files, eBPF watches live behaviour — a shell in a container that should never have one is the alert, no signature needed."

---

### Q12: What's the overhead, and is eBPF safe to run in production?

**How to Answer:**

"I'd say the overhead is small if you do it right, and the verifier is why it's safe. A well-written program does its work in the kernel and only pushes summaries up through maps, so the cost is usually under one percent of CPU — the danger is a chatty program that sends every event to userspace. The honest caveat is kernel version: you need a modern kernel, and CO-RE is what keeps your program portable across versions without rebuilding for every node. My line: the verifier guarantees it can't crash the kernel, the cost stays tiny as long as you aggregate in the kernel and stream summaries, not raw events — and pin the kernel version before you promise anything."

**Key Point:** "The verifier guarantees it can't crash the kernel, the cost stays tiny as long as you aggregate in the kernel and stream summaries, not raw events."

---

### Q13: Walk me through debugging a latency spike in a payments service with eBPF.

**How to Answer:**

"I'd say I start wide and narrow fast. First I'd check the socket layer — a TCP latency trace shows whether connects are slow, which points at the network or the downstream, not my code. If connects are fine, I'd look at disk and file I/O with a block-device tracer, because a slow payment often means a slow database write or a saturated disk. Then I'd check DNS — one bad resolver replica can add hundreds of milliseconds to every downstream call, and eBPF shows me the query times per process. The whole point I'd make in the interview is that I never start by reading application logs; I let the kernel tell me where the time goes, and the application is the last place I look. My line: socket first, then disk, then DNS — let the kernel point at the layer, then go read the code for that layer only."

```bash
# TCP connect latency histogram — separates network slowness from app slowness.
tcplat-bpfcc
# Block I/O latency by disk — catches the saturated volume behind a slow write.
biolatency-bpfcc
```

**Key Point:** "Socket first, then disk, then DNS — let the kernel point at the layer, then go read the code for that layer only."

---
