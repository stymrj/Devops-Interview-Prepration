# eBPF & Kernel-Level Observability — Cheat Sheet

## The eBPF pipeline

| Step | What happens | Why it matters |
|---|---|---|
| Write | C program, compiled to eBPF bytecode | Portable source, kernel runs the bytecode |
| Verify | Kernel verifier simulates every path | Proves it terminates, stays in bounds, can't crash the kernel |
| JIT | Bytecode compiled to native machine code | Near-native speed, no interpreter overhead |
| Attach | Program hooks a tracepoint, kprobe, XDP, or socket | Runs on every event that hook fires |
| Report | Results go to maps / ring buffer, userspace reads them | Aggregate in-kernel, stream summaries — not raw events |

## Hook types — where a program attaches

| Hook | Fires on | Typical use |
|---|---|---|
| Tracepoint | Static kernel instrumentation points | Syscalls, scheduling, block I/O |
| kprobe / uprobe | Any kernel / userspace function entry | Function-level tracing, debugging |
| XDP | Packet arrival at the NIC, before the stack | DDoS mitigation, load balancing |
| TC | Packet at the traffic-control layer | Egress shaping, policy enforcement |
| LSM | Security decisions (file open, exec, socket) | Runtime security (Tetragon, Falco) |
| Socket filter | Packets on a socket | Per-connection filtering, observability |

## Maps — the program's memory

| Map type | Best for |
|---|---|
| `BPF_MAP_TYPE_HASH` | Key-value lookups (per-PID counters, per-IP state) |
| `BPF_MAP_TYPE_ARRAY` | Fixed counters and histograms |
| `BPF_MAP_TYPE_PERCPU_HASH` / `PERCPU_ARRAY` | Lock-free per-CPU counters, no contention |
| `BPF_MAP_TYPE_RINGBUF` | Streaming events to userspace, low overhead |
| `BPF_MAP_TYPE_PERF_EVENT_ARRAY` | Older streaming path, superseded by ring buffer |

## The debugging toolbox

| Tool | One-liner | Finds |
|---|---|---|
| `execsnoop-bpfcc` | `execsnoop-bpfcc` | Short-lived processes, fork storms |
| `opensnoop-bpfcc` | `opensnoop-bpfcc` | Which process opens which file |
| `tcplat-bpfcc` | `tcplat-bpfcc` | TCP connect latency histogram |
| `biolatency-bpfcc` | `biolatency-bpfcc` | Disk I/O latency by device |
| `tcplife-bpfcc` | `tcplife-bpfcc` | TCP session lifetimes and throughput |
| `bpftrace` | `bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'` | Ad-hoc syscall counting |
| `tcpconnect-bpfcc` | `tcpconnect-bpfcc` | Who connects where, per process |

## Tool choice — bpftrace vs bcc vs libbpf

| | bpftrace | bcc | libbpf + CO-RE |
|---|---|---|---|
| Use for | One-liner debugging | Ready-made scripts | Production tools you ship |
| Language | bpftrace DSL | Python + C | C |
| Kernel headers needed | No | Yes (or BTF) | No — CO-RE reads BTF |
| Portable across kernels | Mostly | Fragile | Yes, compile once |
| Learning curve | Lowest | Medium | Highest |

## eBPF vs OpenTelemetry

| | eBPF | OpenTelemetry |
|---|---|---|
| Sees | Syscalls, packets, disk I/O — everything at the kernel boundary | Spans and traces the code was instrumented to emit |
| Instrumentation | None — works on any binary | Required in the application |
| Knows | What the system did | What the application meant |
| Blind spot | Business context (what is a checkout?) | Anything the code didn't instrument |
| Use together | eBPF finds the layer, OTel tells the request's story | |

## Cilium / kube-proxy replacement

| | kube-proxy (iptables) | Cilium (eBPF) |
|---|---|---|
| Routing decision | Chain of iptables rules, O(n) with services | One eBPF program, map lookup |
| Policy identity | Pod IP — breaks on restart | Pod identity (labels) — survives IP churn |
| Observability | None built in | Per-flow Hubble visibility |
| Scale behaviour | Rule chain grows with every Service | Flat lookup cost |

## Production rules

- **Aggregate in the kernel, stream summaries** — a program that sends every event to userspace will drown the box.
- **Pin the kernel version** — eBPF needs a modern kernel (5.8+ for the full toolset); CO-RE keeps programs portable across it.
- **Watch the verifier** — a rejection names the guarantee you broke; shrink the program, bound the loops, prove the memory access.
- **Overhead is usually <1% CPU** when done right — measure it, don't assume it.
- **Never run untested eBPF on a production node first** — test in staging; the verifier guarantees safety, not correctness.
