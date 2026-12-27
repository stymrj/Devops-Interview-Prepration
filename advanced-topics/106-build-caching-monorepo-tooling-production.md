# Build Caching & Monorepo Tooling in Production Interview Preparation Guide

*How to Answer Build Caching and Monorepo Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. Why builds get slow and what caching actually fixes
2. Task graphs, affected detection and remote cache
3. Operating it: hit rates, poisoning, secrets and cost
4. Choosing tools and the failure stories

---

## Why builds get slow and what caching actually fixes

### Q1: What problem does a build cache solve, in plain words?

**How to Answer:**

"Most builds redo work that hasn't changed — recompiling the same files, re-running the same tests, on every pull request. A build cache stores the output of a task against a hash of its inputs, so if the inputs are identical, you download the result instead of recomputing it. The win is bigger in CI, because CI machines start cold every time. Locally it helps too, but CI is where the queue time really hurts."

**Key Point:** "Same inputs, same output — so don't pay to compute it twice."

---

### Q2: What's the difference between a local cache, a remote cache and a CI cache like actions/cache?

**How to Answer:**

"A local cache lives on one machine, so only that machine benefits. A remote cache is shared — my laptop, your laptop and every CI runner read and write the same store, which is where the big hit rates come from. The generic CI cache, like actions/cache, just saves and restores a folder by key; it has no idea what a task is. Task-aware tools like Turborepo, Nx or Bazel hash each task's inputs separately, so one changed package doesn't invalidate everything."

**Key Point:** "Folder caching is blunt; task caching knows exactly what changed."

---

### Q3: What goes into a cache key, and why does it matter so much?

**How to Answer:**

"Everything that can change the output: source files, dependency versions, the task command, relevant environment variables, and the outputs of tasks it depends on. If you forget an input, you get the worst bug in this area — a stale hit, where the cache confidently returns yesterday's artifact. If you include too much, like timestamps or absolute paths, you never hit at all. Getting the key right is basically the whole job."

**Key Point:** "A cache is only as correct as its key."

---

## Task graphs, affected detection and remote cache

### Q4: What is a task graph, and why do monorepo tools care about it?

**How to Answer:**

"It's the map of which packages depend on which, and which tasks depend on other tasks — build before test, library before app. With that graph, the tool can run independent tasks in parallel and, more importantly, work out what's affected by a change. Change a shared UI library and only its dependents rebuild; change a leaf app and nothing else moves. Without the graph you're building the world on every commit."

```bash
npx turbo run build --filter=...[origin/main]
# builds only packages changed since main, plus their dependents
```

**Key Point:** "The graph turns 'build everything' into 'build what changed'."

---

### Q5: How does affected detection work, and where does it bite?

**How to Answer:**

"The tool diffs against a base commit, finds the packages whose files changed, then walks the graph to add everything downstream. The bite is anything outside the graph — a shared config file, a Dockerfile, a lockfile — that affects packages without belonging to any of them. Good setups declare those as global inputs so touching them invalidates the right things. When in doubt I run the full pipeline on main, so a missed affected edge gets caught before release."

**Key Point:** "Affected is only safe if global inputs are declared honestly."

---

### Q6: Turborepo, Nx or Bazel — how do you choose?

**How to Answer:**

"I match the tool to the repo I actually have. Turborepo is the lightest start for a JavaScript or TypeScript monorepo — task pipeline, remote cache, done. Nx gives more: generators, richer graph tooling, and it handles mixed stacks better. Bazel is the heavyweight — hermetic, language-agnostic, amazing at huge scale, but you pay for it in BUILD files and a real learning curve. Choosing Bazel for a five-package repo is résumé-driven engineering."

**Key Point:** "Lightest tool that fits the repo wins; Bazel is for genuine scale."

---

### Q7: What does hermetic mean, and why do Bazel people insist on it?

**How to Answer:**

"A hermetic build only sees its declared inputs — no reading random files from the machine, no network calls mid-build, no depending on whatever tool version happens to be installed. That sounds strict, but it's what makes caching and remote execution trustworthy: if the inputs are the same, the output genuinely is the same, on any machine. Most JS tooling isn't hermetic by default, which is why cache keys there need more care."

**Key Point:** "Hermetic means the declared inputs are the only inputs."

---

## Operating it: hit rates, poisoning, secrets and cost

### Q8: Your cache hit rate is 20%. How do you debug it?

**How to Answer:**

"First I check whether tasks are even cacheable — a task that writes timestamps or random IDs into its output will never hit, and some tasks should honestly be marked uncached. Then I compare cache keys between two runs that should have matched and diff the inputs; usually something volatile sneaked in, like an environment variable that changes per run. I also check the obvious: is CI actually writing to the remote cache, or only reading? A read-only token quietly kills your hit rate."

```bash
npx turbo run build --summarize
# writes a summary showing each task's hash and cache status
```

**Key Point:** "Diff the keys of two runs that should have matched — the culprit shows itself."

---

### Q9: What is cache poisoning, and how do you prevent it?

**How to Answer:**

"Poisoning is when a bad or malicious artifact gets written to the shared cache and then served to everyone as if it were legitimate. The classic route is a pull request from a fork writing to the same cache main reads from. My rules: only trusted branches write, pull requests read; cache credentials are scoped and rotated; and artifacts that ship still get signed and verified downstream. A cache is a supply-chain surface, so I treat write access like deploy access."

**Key Point:** "Whoever can write your cache can ship your code — guard it like that."

---

### Q10: How do secrets and environment variables interact with caching?

**How to Answer:**

"Two failure modes. If a secret affects the output but isn't in the key, you can serve an artifact built with the wrong value. If the secret value itself goes into the key or the cached output, you've just stored it in a shared system. The clean answer is keeping secrets out of build outputs entirely — inject them at runtime, not build time. For non-secret env vars that do affect output, I declare them explicitly so they're hashed by name and value."

**Key Point:** "Secrets belong at runtime; build-time secrets and shared caches don't mix."

---

### Q11: Remote cache storage keeps growing. How do you control cost?

**How to Answer:**

"Caches grow forever if you let them, so I set a retention policy — expire entries not read in, say, 30 days, and cap total size with least-recently-used eviction. I also watch what's actually being stored; one team caching a two-gigabyte test fixture will quietly eat the budget. Self-hosting the cache on object storage like S3 is usually cheaper than a vendor's per-seat pricing once the team is large, but then eviction and uptime are my problem."

**Key Point:** "A cache without eviction is just an ever-growing storage bill."

---

## Choosing tools and the failure stories

### Q12: When is a monorepo the wrong choice?

**How to Answer:**

"When the teams genuinely don't share code and release on completely independent cycles, a monorepo just couples them — one repo's permissions, one CI queue, one noisy history. It also struggles when you need strict access control between parts of the codebase, since repo-level permissions are coarse. I like monorepos when shared libraries change together with their consumers, because atomic commits across packages are the real prize. Without that, separate repos with versioned packages are simpler."

**Key Point:** "Monorepo pays off when code changes together; otherwise it's coupling without benefit."

---

### Q13: Tell me about a build-cache incident you'd actually learn from.

**How to Answer:**

"The classic one is the stale-hit deploy: a config file wasn't declared as an input, so CI served a cached build with the old API endpoint, and every check went green because the tests were cached too. Nothing failed — that's what makes it scary. The fix was declaring the config as a global input, adding a cache-busting version bump to the pipeline, and making main always run uncached before a release build. My rule since then: if a green build surprises you, suspect the cache before you celebrate."

**Key Point:** "The dangerous cache failure is silent success with stale output."
