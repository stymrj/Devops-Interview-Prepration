# Time Synchronisation & NTP in Production — Cheat Sheet

## The one-liner

Every clock drifts, so run a sync daemon everywhere, alert on measured offset, and never trust timestamps to order events across machines.

## What skew breaks

- TLS certs and JWTs look expired (or not yet valid); Kerberos rejects tickets.
- Logs from different hosts can't be stitched into one timeline.
- Cache expiry, rate limits, cron and DB ordering go quietly wrong.

## Two clocks

| Clock | Behaviour | Use for |
|---|---|---|
| Wall clock | Human time; NTP can jump it | Timestamps |
| Monotonic | Only moves forwards, steady rate | Durations, timeouts |

## NTP in one breath

Four timestamps → estimate offset + network delay → poll several servers → trust the consensus, discard outliers. Stratum = hops from a reference clock; offset and jitter are the real quality signal.

## Daemon choice

| Tool | Fit |
|---|---|
| systemd-timesyncd | Simple hosts, SNTP client |
| chrony | Production Linux, VMs, fast recovery |
| ntpd | Legacy fleets |
| Cloud time service | In-cloud hosts (e.g. Amazon Time Sync) |

## Step vs slew

- Step: jump instantly — boot only, big offsets (`makestep 1.0 3`).
- Slew: speed up/slow down — everything after boot; time never goes backwards.

## First commands

```bash
timedatectl status     # synchronised? NTP active?
chronyc tracking       # offset, stratum, dispersion
chronyc sources -v     # sources and reachability
date -u                # the host's idea of now
ntpdate -q pool.ntp.org  # query-only outside check
```

## Containers & VMs

- Pods share the node kernel clock — fix time on the node, never in a container.
- VMs pause/migrate and wake up behind; chrony recovers fast.
- Weird expiry error in a pod → check `date -u` on the node first.

## Monitoring

- Alert on offset (`abs(node_timex_offset_seconds) > 1`) and unsynchronised hosts.
- Daemon running ≠ synchronised: unreachable sources still drift.
- Gate new machines on a healthy clock before they join the fleet.

## Security & accuracy

- Classic NTP is unauthenticated UDP; NTS adds TLS-based authentication.
- Defences: diverse sources, jump sanity limits, offset alerting.
- Leap second: smearing spreads it over hours; don't mix smeared/unsmeared sources.
- Milliseconds → NTP. Microseconds → PTP with hardware timestamping.

## The incident to quote

One host rejects valid certs and JWTs, others fine → cert dates OK → `date -u` minutes out → chrony source unreachable → fix source, controlled correction, add offset alerting. Valid cert + failing client = check the clock before the PKI.
