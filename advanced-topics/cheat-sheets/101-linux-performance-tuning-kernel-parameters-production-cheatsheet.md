# Linux Performance Tuning & Kernel Parameters in Production — Cheat Sheet

## The one-liner

Prove which resource is saturated, change **one** knob on a canary, measure again — and keep every value in code with a reason.

## Diagnose first (USE method)

| Resource | Utilisation | Saturation | Errors |
|---|---|---|---|
| CPU | `mpstat` %usr+%sys | run queue `vmstat` r | — |
| Memory | `free -h`, MemAvailable | swap si/so, OOM kills | `dmesg` OOM |
| Disk | `iostat -xz` %util | await, queue depth | device errors |
| Network | throughput, `ss -s` | listen Recv-Q at cap | drops, retransmits |

## sysctl workflow

```bash
sysctl net.core.somaxconn              # read
sudo sysctl -w net.core.somaxconn=4096 # live test (gone on reboot)
echo 'net.core.somaxconn = 4096' | sudo tee /etc/sysctl.d/99-app.conf
sudo sysctl --system                   # apply persisted files
```

## Knobs worth knowing

| Parameter | Controls | Watch out |
|---|---|---|
| `net.core.somaxconn` | Completed-connection queue cap | App `listen()` backlog is capped by it, silently |
| `net.ipv4.tcp_max_syn_backlog` | Half-open (SYN) queue | SYN bursts and SYN floods |
| `net.netfilter.nf_conntrack_max` | Tracked-flow table size | Full table = new connections dropped (NAT, K8s nodes) |
| `net.ipv4.ip_local_port_range` | Ephemeral ports | Exhaustion looks like random connect failures |
| `vm.swappiness` | Swap vs page-cache preference | Lower (10) for DB/cache hosts |
| `vm.overcommit_memory` | Memory promise policy | 2 = strict, can break Redis fork; 1 = OOM risk |
| `vm.dirty_ratio` | Buffered unwritten data | Too high = flush stalls, spiky latency |
| `fs.file-max` | System-wide file handles | Per-process limit is `LimitNOFILE` in systemd |

## File descriptors

```bash
ulimit -n                                   # shell only — not your daemon
systemctl show <svc> -p LimitNOFILE         # the limit that matters
ls /proc/<pid>/fd | wc -l                   # actual usage — check for leaks
cat /proc/sys/fs/file-nr                    # system-wide allocated
```

## Socket states

- **TIME-WAIT** — normal for whoever closed first; only a problem when ephemeral ports run out. Fix with keep-alive/pooling, not `tcp_tw_recycle` (removed, broke NAT).
- **Listen Recv-Q = Send-Q** — accept queue full; connections dropping silently.
- **`D` state processes** — stuck on I/O; more CPU will not help.
- **%steal** — hypervisor taking CPU from your VM; not your code's fault.

## Latency tools (after profiling)

| Tool | Use |
|---|---|
| `taskset` / `CPUAffinity` | Pin process to CPUs, keep cache warm |
| `numactl --hardware` | Keep process + memory on one NUMA node |
| Huge pages | Cut page-table overhead for big-memory DBs; memory is reserved |
| I/O scheduler `none`/`mq-deadline` | Right default for NVMe; avoid spinning-disk schedulers |

## Safe rollout

1. One parameter, written reason, rollback value recorded first.
2. Canary host/pool; before-and-after latency, errors, target counter.
3. Applied via Ansible/image — never by hand.
4. No clear improvement = revert. "Probably helps" is not a keeper.

## Red flags

- Copied blog sysctl files: dead settings, cargo cult, disabled SYN cookies.
- Tuning without a named bottleneck.
- Raising limits to hide a descriptor or connection leak.
- Values on one host that exist nowhere in code.
