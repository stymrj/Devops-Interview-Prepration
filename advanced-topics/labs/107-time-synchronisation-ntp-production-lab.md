# Time Synchronisation & NTP in Production — Hands-On Lab

Nine drills that turn clock answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need a Linux machine or VM. Everything here is read-only observation except Exercise 6, which only edits a copy of a config — never step or skew a production clock to practise.

---

## Exercise 1: Is this machine synchronised at all?

**Goal:** Answer the first question of every clock incident (Q6, Q8).

**Steps:** Ask systemd and the clock directly.

```bash
timedatectl status
date -u && date
```

**You should see:** `System clock synchronized: yes` and `NTP service: active`, plus UTC and local time agreeing on the same instant.

**Why it matters:** "Synchronised: no" on a production host is drift already in progress.

---

## Exercise 2: Read chrony's report card

**Goal:** Interpret offset, stratum and dispersion (Q5, Q6).

**Steps:** If chrony is installed, read its tracking and sources.

```bash
chronyc tracking
chronyc sources -v
chronyc sourcestats
```

**You should see:** A stratum, a system time offset in milliseconds or microseconds, and a list of sources with one marked as the current best (`^*`).

**Why it matters:** Offset and jitter are the numbers you alert on; stratum alone tells you little.

---

## Exercise 3: Compare against an outside truth

**Goal:** Verify your clock against an independent source (Q4).

**Steps:** Query a public time server without changing anything.

```bash
chronyc -n sources        # or, with ntpdate installed:
ntpdate -q pool.ntp.org   # -q only queries, never sets the clock
```

**You should see:** An offset figure — ideally well under a second, usually a few milliseconds.

**Why it matters:** Query-only checks are how you verify a suspect host safely during an incident.

---

## Exercise 4: Feel wall clock vs monotonic clock

**Goal:** Prove why durations need a monotonic clock (Q3).

**Steps:** Run this and compare the two clocks' behaviour.

```bash
python3 - <<'EOF'
import time
print("wall     ", time.time())
print("monotonic", time.monotonic())
time.sleep(2)
print("wall     ", time.time())
print("monotonic", time.monotonic())
EOF
```

**You should see:** Both advance by about two seconds — but only the wall clock can ever jump backwards when NTP steps it.

**Why it matters:** Negative durations in metrics almost always mean someone timed with the wall clock.

---

## Exercise 5: Check the container inherits the host clock

**Goal:** Show pods share the node clock (Q9).

**Steps:** Compare host and container time; repeat with `kubectl exec` if you have a cluster.

```bash
date -u
docker run --rm alpine date -u
```

**You should see:** The same time to the second. The container has no clock of its own.

**Why it matters:** It settles where you fix skew — the node, never the pod.

---

## Exercise 6: Review a chrony config like a reviewer

**Goal:** Spot the production-relevant knobs (Q7, Q11).

**Steps:** Copy the config and annotate what each line protects against.

```bash
cp /etc/chrony.conf /tmp/chrony-review.conf 2>/dev/null || cp /etc/chrony/chrony.conf /tmp/chrony-review.conf
grep -E '^(pool|server|makestep|maxupdateskew|rtcsync|allow)' /tmp/chrony-review.conf
```

**You should see:** Your sources, a `makestep` policy (step only early), and ideally no `allow` line exposing your host as a public server.

**Why it matters:** `makestep` and source choice are the two settings interviewers probe.

---

## Exercise 7: Simulate a skew incident on paper

**Goal:** Rehearse the certificate-expired walkthrough (Q2, Q13).

**Steps:** Write down, in order, what you would check if one host suddenly rejected valid TLS certificates and JWTs while others were fine. Then verify each command exists on your machine (`date -u`, `chronyc tracking`, `openssl x509 -noout -dates`).

**You should see:** A checklist that reaches "compare the host clock" within the first three steps.

**Why it matters:** The interview story is the order of checks, not the commands.

---

## Exercise 8: Write the alert you wish existed

**Goal:** Turn offset into a page before users notice (Q8).

**Steps:** Draft the Prometheus rule and the runbook line that goes with it.

```yaml
- alert: ClockOffsetTooLarge
  expr: abs(node_timex_offset_seconds) > 1
  for: 5m
  annotations:
    summary: "Clock offset over 1s on {{ $labels.instance }} — check chronyc tracking"
```

**You should see:** An alert on measured offset, with the first diagnostic command in the summary.

**Why it matters:** Daemon-up alerts miss the failure that matters: running but unsynchronised.

---

## Exercise 9: Audit a fleet's time posture

**Goal:** Practise the platform-level answer (Q8, Q10, Q12).

**Steps:** For any fleet you can access — or on paper for one you design — list: the time source per environment, whether leap smearing applies, how VMs recover after migration, and where offset is graphed. Note any place two different sources are mixed.

**You should see:** One deliberate source per environment, and no silent mixture of smeared and unsmeared time.

**Why it matters:** Mixed sources are how "every clock looks fine" still produces disagreement.
