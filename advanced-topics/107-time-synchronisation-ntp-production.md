# Time Synchronisation & NTP in Production Interview Preparation Guide

*How to Answer Time Synchronisation and NTP Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. Why clocks drift and what breaks when they do
2. How NTP, chrony and systemd-timesyncd actually work
3. Operating it: monitoring, containers, VMs and security
4. The failure stories interviewers love

---

## Why clocks drift and what breaks when they do

### Q1: Why do server clocks drift at all?

**How to Answer:**

"A computer clock is just a crystal oscillator counting ticks, and no two crystals tick at exactly the same rate. Temperature, ageing and even the motherboard change that rate, so a server can gain or lose seconds over days or weeks. Virtual machines make it worse, because the guest may be paused or migrated while its idea of time stands still. That's why time is not a setting you configure once — it's a service you run continuously."

**Key Point:** "Every clock drifts; synchronisation is continuous correction, not a one-time fix."

---

### Q2: What actually breaks when clocks are out of sync?

**How to Answer:**

"First, security checks: TLS certificates, JWT expiry and Kerberos tickets all compare against local time, so a skewed host rejects valid credentials or accepts expired ones. Second, debugging: logs from five services can't be stitched into one timeline if each clock disagrees. Third, correctness: cache expiry, rate limits, scheduled jobs and database ordering all quietly go wrong. The nasty part is that none of it looks like a clock problem at first glance."

**Key Point:** "Clock skew disguises itself as auth failures, broken logs and weird data."

---

### Q3: What's the difference between wall-clock time and monotonic time?

**How to Answer:**

"Wall-clock time is the human time — the date and hour you'd read off a clock — and NTP can jump it forwards or backwards. Monotonic time only ever moves forwards at a steady rate, so it's what you use to measure durations and timeouts. If I measure a request with wall-clock time and NTP steps the clock mid-request, I can get a negative duration. So my rule is simple: wall clock for timestamps, monotonic clock for intervals."

```python
import time
start = time.monotonic()      # durations and timeouts
stamp = time.time()           # human-readable timestamps
elapsed = time.monotonic() - start
```

**Key Point:** "Timestamps use the wall clock; durations use the monotonic clock."

---

## How NTP, chrony and systemd-timesyncd actually work

### Q4: How does NTP work, in plain words?

**How to Answer:**

"My machine asks a time server what time it is, and the reply carries timestamps for when the request arrived and when the answer left. From those, plus when I sent and received, I can estimate both the offset and the network delay. I poll several servers, throw out the ones that disagree with the majority, and nudge my clock towards the consensus. It's a voting system with statistics, not blind trust in one server."

**Key Point:** "NTP estimates offset and delay from four timestamps, then trusts the consensus."

---

### Q5: What is stratum, and should I care?

**How to Answer:**

"Stratum is distance from a reference clock: stratum 0 is the atomic or GPS clock itself, stratum 1 is a server directly attached to it, and each hop adds one. Lower is generally closer to truth, but a well-run stratum 2 or 3 server near me usually beats a distant stratum 1 over a congested network. In practice I use my cloud provider's time service or a small pool of known servers. What I actually watch is offset and jitter, not the stratum number."

**Key Point:** "Stratum is hop distance from truth; offset and jitter tell you the real quality."

---

### Q6: chrony, systemd-timesyncd or ntpd — how do you choose?

**How to Answer:**

"systemd-timesyncd is the simple default on many distros — it's an SNTP client, fine for a laptop or a basic server. chrony is what I reach for in production: it syncs faster after boot, handles intermittent networks and VMs well, and gives me proper diagnostics. Classic ntpd still runs a lot of infrastructure, but for new Linux fleets chrony is the standard answer. On AWS, the link-local Amazon Time Sync Service is the obvious source."

```bash
timedatectl status          # is NTP on, is the clock synchronised?
chronyc tracking            # offset, stratum, root dispersion
chronyc sources -v          # which servers, and are they reachable?
```

**Key Point:** "timesyncd for simple hosts, chrony for production, cloud time service in the cloud."

---

### Q7: What's the difference between stepping and slewing the clock?

**How to Answer:**

"Stepping jumps the clock instantly to the correct time; slewing speeds it up or slows it down slightly until it catches up. Slewing is gentler — time never goes backwards, so logs and leases stay sane — but it takes a while to fix a big offset. So the usual policy is: step once at boot if the offset is large, then only slew afterwards. chrony's `makestep` setting is exactly that knob."

```ini
# /etc/chrony.conf — step only in the first 3 updates if off by >1s
makestep 1.0 3
```

**Key Point:** "Step big errors once at boot; slew everything after that."

---

## Operating it: monitoring, containers, VMs and security

### Q8: How do you monitor time sync across a fleet?

**How to Answer:**

"I alert on offset, not on the daemon merely running — a running chrony with no reachable sources still drifts. The node exporter exposes the offset and sync status, so I can graph every host and page when one crosses, say, a second. I also watch for hosts reporting unsynchronised, because that's drift waiting to happen. And I include it in image and provisioning checks, so a new machine never joins the fleet with a broken clock."

```promql
# hosts whose clock offset is dangerously large
abs(node_timex_offset_seconds) > 1
```

**Key Point:** "Alert on measured offset and unsynchronised hosts, not just daemon uptime."

---

### Q9: How does time work inside containers and Kubernetes?

**How to Answer:**

"Containers don't have their own clock — they share the host kernel's clock, so a skewed node means every pod on it is skewed. That means I fix time at the node level and never run NTP inside a container; pods usually can't even set the clock without extra privileges. The trap is debugging a pod's TLS failures for an hour before checking the node. First question on any weird expiry error: what does `date -u` say on the host?"

```bash
kubectl exec deploy/api -- date -u   # the pod's view
date -u                             # the node's view — they should match
```

**Key Point:** "Pods inherit the node's clock; fix time on the node, never in the container."

---

### Q10: Why are virtual machines special for timekeeping?

**How to Answer:**

"A VM can be paused, snapshotted or live-migrated, and when it resumes its clock may be seconds or minutes behind. The hypervisor offers a paravirtual clock to help, but the guest still needs a sync daemon to discipline it. chrony is popular here precisely because it recovers quickly after these jumps. If I see offset spikes that line up with migrations, that's the story."

**Key Point:** "VMs get paused and moved; their clocks need a daemon that recovers fast."

---

### Q11: Can NTP itself be attacked, and what's NTS?

**How to Answer:**

"Classic NTP is unauthenticated UDP, so a man-in-the-middle can feed a host false time and break certificate checks or log forensics. The defences are using several diverse sources, sanity limits on how far the clock may jump, and monitoring offset. NTS — Network Time Security — adds TLS-based authentication to NTP, so the client knows the time really came from the server it asked. Support is growing; where it's available, I prefer it."

**Key Point:** "Unauthenticated time is an attack surface; NTS authenticates the source."

---

### Q12: What is a leap second, and what is leap smearing?

**How to Answer:**

"Occasionally the world's timekeepers insert an extra second to keep atomic time aligned with Earth's rotation. Software hates that: clocks repeat a second, timers misbehave, and big outages have followed leap events. Leap smearing spreads that extra second over hours as a tiny rate change, so no single jump ever happens — Google and AWS do this. The catch is that smeared and unsmeared clocks disagree slightly during the window, which matters if you mix sources."

**Key Point:** "Smearing trades a dangerous one-second jump for hours of tiny disagreement."

---

## The failure stories interviewers love

### Q13: Walk me through debugging "certificate expired" on a healthy service.

**How to Answer:**

"I check the boring things first: the certificate's actual dates, the chain, and then the clock on both ends. If the cert is valid and other clients are fine, I compare `date -u` on the failing host against a known-good source and look at chrony tracking. A host minutes out explains valid certs looking expired, and also JWTs failing at the same time. Fix the sync source, let it slew or step in a maintenance-safe way, and add offset alerting so it pages before users notice."

```bash
openssl s_client -connect api.example.com:443 -servername api.example.com </dev/null 2>/dev/null | openssl x509 -noout -dates
date -u && chronyc tracking
```

**Key Point:** "Valid cert plus failing client equals check the clock before the PKI."

---

### Q14: Why can't distributed systems just trust timestamps for ordering?

**How to Answer:**

"Because two machines' clocks are never perfectly equal, a later event can carry an earlier timestamp. If I order payments or database writes by wall-clock time across nodes, I will eventually replay history in the wrong order. Systems that need true ordering use logical clocks, sequence numbers or consensus instead. Timestamps are for humans and approximate correlation; ordering needs something stronger."

**Key Point:** "Timestamps correlate; they do not order. Use logical clocks or consensus."

---

### Q15: When is NTP not accurate enough, and what do you use then?

**How to Answer:**

"NTP over a normal network gets me to within a few milliseconds, which is plenty for logs, auth and scheduling. Financial trading, telecoms and some databases want microseconds, and that's PTP — Precision Time Protocol — with hardware timestamping on the network card and switches that cooperate. It's a different cost class: specialised hardware and network design. My answer is to measure what the workload actually needs before buying that complexity."

**Key Point:** "Milliseconds: NTP. Microseconds: PTP and hardware. Measure before you buy."
