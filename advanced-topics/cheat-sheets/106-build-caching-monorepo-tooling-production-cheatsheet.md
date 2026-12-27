# Build Caching & Monorepo Tooling in Production — Cheat Sheet

## The one-liner

Hash every task's inputs, restore outputs on a match, build only what's affected — and guard cache write access like deploy access.

## Cache types

| Type | Scope | Knows tasks? |
|---|---|---|
| Local cache | One machine | Yes (Turborepo/Nx/Bazel) |
| Remote cache | Team + CI shared | Yes |
| CI folder cache (actions/cache) | Per repo/branch key | No — blunt folder restore |

## The cache key

- In: source files, dependency versions, task command, declared env vars, dependency task outputs.
- Forgotten input → stale hit (silent wrong artifact).
- Volatile input (timestamps, absolute paths) → never hits.
- Secrets: never build inputs; inject at runtime.

## Task graph & affected

- Graph = packages + task dependencies (`build` after `^build`).
- Affected = changed packages + everything downstream.
- Shared files (lockfile, root config, Dockerfile) must be declared global inputs.
- Safety net: full uncached run on main before release.

## Tool choice

| Tool | Fit |
|---|---|
| Turborepo | Lightest JS/TS monorepo start |
| Nx | Generators, richer graph, mixed stacks |
| Bazel | Hermetic, any language, huge scale — heavy setup |

- Hermetic = only declared inputs exist; same inputs ⇒ same output anywhere.

## Debugging a low hit rate

1. Are tasks cacheable at all? (timestamps/random IDs in output → mark uncached)
2. Diff keys of two runs that should match (`--summarize`).
3. Volatile env var sneaking into the key?
4. Is CI writing to remote cache, or read-only token?

## Security rules

- Only trusted branches write; PRs/forks read only.
- Cache poisoning = malicious artifact served to everyone.
- Scope and rotate cache credentials; sign shipped artifacts downstream.

## Cost control

- Retention: expire entries unread for ~30 days; LRU size cap.
- Watch for giant cached fixtures eating the budget.
- Self-host on object storage at scale; eviction/uptime become yours.

## Monorepo or not?

- Yes: shared libraries change together with consumers; atomic commits matter.
- No: independent release cycles, strict per-team access control, no shared code.

## The incident to quote

Undeclared config input → cached build with old endpoint → tests cached too → all green, wrong artifact shipped. Fix: global input + uncached release build on main. Surprising green build? Suspect the cache.
