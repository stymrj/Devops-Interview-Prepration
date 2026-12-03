# CI/CD at Scale: Pipeline Engineering for Large Teams — Cheat Sheet

## Why pipelines break at scale

A pipeline built for five engineers fails at fifty for three reasons: queueing (fifty people push at the same minute, five shared runners), a bloated test suite (forty minutes is annoying for five people and a full stop for fifty), and no owner (nobody owns the shared pipeline, so it rots). The fix is treating the pipeline as a product — an owner, a budget, a speed target — before buying more runners.

## Monorepo vs polyrepo

| Shape | How it works | When to pick it |
|---|---|---|
| Monorepo | One repo, one pipeline, atomic cross-service changes, shared libs for free | Services change together; needs affected-only builds or every push rebuilds the world |
| Polyrepo | Each service has its own fast pipeline and deploy cadence | Teams ship independently |
| Either way | The pipeline template is shared | Never copy-paste the workflow into 200 repos |

Coupling decides: coupled code with affected-only builds goes monorepo; independent teams go polyrepo.

## One template, thin config

The platform team owns one versioned template — build, test, scan, publish, deploy — and each service repo calls it with a few inputs (language, test command, deploy target). A fix to the template reaches every service in one change.

```yaml
# What a service repo contains: a few lines, no copy-paste.
jobs:
  ci:
    uses: acme/platform-pipelines/.github/workflows/service-ci.yml@v3
    with:
      language: go
      test-command: go test ./...
    secrets: inherit
```

If a pipeline fix can't reach every service in one change, you don't have a template — you have two hundred pipelines.

## Speed levers

| Lever | What it does | When it matters |
|---|---|---|
| Affected-only builds | Build only services a change touches (Nx, Bazel) | Monorepos — stops every push rebuilding the world |
| Dependency / layer caching | Rebuild isn't a fresh download of the internet | Every run; cache key includes the lockfile hash |
| Parallel shards | Split the suite across runners (e.g. 20 min -> 5 min on 4 shards) | Any suite over ~10 minutes |
| Parallel stages | Lint, tests, and scans run side by side, not in sequence | Every pipeline |

Build only what changed, cache what you can, run the rest in parallel. A pipeline that rebuilds the world on every push is slow by design, not by hardware.

## Local cache vs remote cache

| Cache | Helps | Fails when |
|---|---|---|
| Local (layer cache on one runner) | The second build on the same box | Runners are ephemeral — a fresh runner's cache is always cold |
| Remote (Bazel remote cache, shared registry, cache action) | The whole team — first builder pays, everyone downloads the result | Cache key is wrong (stale hits) or the store is down |

Ephemeral runners make local caches useless. At scale the cache has to live somewhere every runner can reach.

## Flaky tests

Quarantine, don't retry. A flaking test gets marked, moved to a separate quarantine suite, and assigned an owner with a deadline to fix or delete it. The main suite stays green-or-red — red there always means something real broke.

```bash
pytest -m "not flaky"              # blocking suite — red here always means real breakage
pytest -m "flaky" --tb=line        # quarantine suite — tracked, owned, fixed or deleted
```

Auto-retry teaches the team that red is normal, and then red stops meaning anything.

## Gates that stop a bad deploy

| Gate | What it checks | Who enforces it |
|---|---|---|
| Required checks green | Tests, lint, build all passed | The platform / branch protection |
| Image scan | No critical vulnerabilities in the image | The pipeline, before deploy |
| Production approval | A human sees the diff, test results, blast radius | The environment's approval rule |
| Policy (OPA / platform rules) | The deploy follows the rules, no skipped gates | The platform — a team can't route around it |

Fast means parallel, not skipped. Shard the suite and run checks side by side, but the gate stays the gate — a one-line change can take down production too.

## Rolling out a pipeline change

Version the template, pin it per service, roll it out in waves — one canary service, watch a day, then a batch of ten, then the rest. Rollback is a one-line pin change (v4 -> v3). Never roll from main: one bad commit to an unversioned template breaks two hundred pipelines at once, with no version to roll back to. A pipeline change is a production change — it gets a canary and a rollback like one.

## Ephemeral vs static runners

| Runner | Wins on | Loses on |
|---|---|---|
| Ephemeral | Clean every job — no leftover files, stale cache, or leaked secrets; isolation between teams | Slower to start |
| Static | Faster to start, cheaper to keep warm | Accumulates state — full disk, poisoned cache, a credential a previous job left behind |

One runner serving jobs from many repos means one compromised job can read the next job's secrets. At scale, isolation matters more than startup seconds.

## Debugging a CI-only failure

Run the pipeline's container locally with its exact commands. If it fails there, you have the bug; if it passes, the difference is the environment — versions, env vars, memory, or the clock.

```bash
docker run --rm -v "$PWD:/work" -w /work node:20 \
  sh -c "npm ci && npm test"
```

Classic culprits: time-dependent tests, test-order dependence, and a test that passes on a 16-core laptop but OOMs on a 2-core runner.

## The design, in one paragraph

One versioned template, a ten-minute speed budget from push to deployable, the same gates everywhere, ephemeral runners, and failures that explain themselves. Measure the budget on a dashboard the platform team watches — a pipeline that fails mysteriously is a pipeline developers learn to ignore.
