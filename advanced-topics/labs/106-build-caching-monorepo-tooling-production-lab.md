# Build Caching & Monorepo Tooling in Production — Hands-On Lab

Nine drills that turn build-cache answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Node.js 18+ and Git. Everything runs locally in a throwaway repo — never experiment with cache write access on a shared production cache.

```bash
mkdir monorepo-lab && cd monorepo-lab
git init -q
npm init -y >/dev/null
npm install -D turbo >/dev/null
mkdir -p packages/ui packages/app
```

---

## Exercise 1: Build a two-package monorepo

**Goal:** Create a shared library and an app that depends on it (Q4, Q12).

**Steps:** Give each package a `build` script that writes a file, and declare the dependency.

```bash
cat > packages/ui/package.json <<'EOF'
{"name":"@lab/ui","version":"1.0.0","scripts":{"build":"mkdir -p dist && echo ui-built > dist/ui.txt && sleep 2"}}
EOF
cat > packages/app/package.json <<'EOF'
{"name":"@lab/app","version":"1.0.0","dependencies":{"@lab/ui":"*"},"scripts":{"build":"mkdir -p dist && cat ../ui/dist/ui.txt > dist/app.txt && sleep 2"}}
EOF
cat > package.json <<'EOF'
{"name":"lab","private":true,"workspaces":["packages/*"],"scripts":{"build":"turbo run build"}}
EOF
cat > turbo.json <<'EOF'
{"$schema":"https://turbo.build/schema.json","tasks":{"build":{"dependsOn":["^build"],"outputs":["dist/**"]}}}
EOF
npm install >/dev/null && git add -A && git commit -qm init
```

**You should see:** A workspace with `@lab/ui` and `@lab/app`, and a pipeline where `build` depends on dependencies' builds first (`^build`).

**Why it matters:** The task graph starts here — `dependsOn` is the edge the tool reasons about.

---

## Exercise 2: Feel the first cache hit

**Goal:** Watch a full build become a near-instant replay (Q1, Q2).

**Steps:** Build twice and compare times.

```bash
time npx turbo run build
time npx turbo run build
```

**You should see:** The first run takes ~4 seconds (two 2-second sleeps, ordered by the graph). The second reports `FULL TURBO` and finishes almost instantly, restoring `dist/` from cache.

**Why it matters:** This is the whole pitch of task caching in one terminal.

---

## Exercise 3: Change one package, rebuild only what's affected

**Goal:** See affected detection through the graph (Q4, Q5).

**Steps:** Touch only the app, rebuild; then touch the UI library and rebuild again.

```bash
echo "// tweak" >> packages/app/index.js
npx turbo run build
echo "// tweak" >> packages/ui/index.js
npx turbo run build
```

**You should see:** After the app change, `@lab/ui` is a cache hit and only the app reruns. After the UI change, both rerun — the app is downstream of the library.

**Why it matters:** Interviewers love this exact scenario; now you've seen the graph walk happen.

---

## Exercise 4: Inspect the cache key

**Goal:** Find what actually goes into a task hash (Q3, Q8).

**Steps:** Run with a summary and read the hash inputs.

```bash
npx turbo run build --summarize
ls .turbo/runs/
cat .turbo/runs/*.json | head -50
```

**You should see:** Each task's hash, its inputs, and whether it hit or missed.

**Why it matters:** When hit rates tank, this file is where you diff two runs that should have matched.

---

## Exercise 5: Break the cache with an undeclared input

**Goal:** Reproduce the silent stale hit (Q3, Q13).

**Steps:** Make the app build read a root config file that Turborepo doesn't know about, build, change the config, build again.

```bash
echo "API=https://old.example.com" > config.env
# edit packages/app build script to: mkdir -p dist && cat ../../config.env > dist/app.txt
npx turbo run build --force
echo "API=https://new.example.com" > config.env
npx turbo run build
cat packages/app/dist/app.txt
```

**You should see:** The second build is a cache hit and `app.txt` still contains the old endpoint — green build, stale output.

**Why it matters:** This is the incident from Q13, reproduced safely. Undeclared inputs are the number-one cache correctness bug.

---

## Exercise 6: Fix it with a global input

**Goal:** Declare the config so changes invalidate correctly (Q5).

**Steps:** Add `config.env` to `globalDependencies` in `turbo.json`, then repeat Exercise 5's change.

```bash
cat > turbo.json <<'EOF'
{"$schema":"https://turbo.build/schema.json","globalDependencies":["config.env"],"tasks":{"build":{"dependsOn":["^build"],"outputs":["dist/**"]}}}
EOF
echo "API=https://newer.example.com" > config.env
npx turbo run build
cat packages/app/dist/app.txt
```

**You should see:** The tasks rerun and `app.txt` shows the new endpoint.

**Why it matters:** Global inputs are how shared files join the graph honestly.

---

## Exercise 7: Environment variables in the key

**Goal:** See declared vs undeclared env vars (Q10).

**Steps:** Add an env var to the task definition, build with two values, then try an undeclared one.

```bash
# in turbo.json build task add: "env": ["BUILD_CHANNEL"]
BUILD_CHANNEL=stable npx turbo run build
BUILD_CHANNEL=beta npx turbo run build
BUILD_CHANNEL=stable npx turbo run build
```

**You should see:** `beta` misses (different key), returning to `stable` hits the original entry. An env var not listed in `env` would not change the hash at all.

**Why it matters:** Declared env vars are hashed; undeclared ones are invisible — and secrets should never be build inputs at all.

---

## Exercise 8: Mark a task uncacheable

**Goal:** Handle tasks that must always run (Q8).

**Steps:** Add a `deploy`-style task with `"cache": false` and run it twice.

```bash
# add to turbo.json tasks: "stamp":{"cache":false}
# add a "stamp" script to packages/app that prints the date
npx turbo run stamp
npx turbo run stamp
```

**You should see:** The task executes both times — no cache read, no cache write.

**Why it matters:** Knowing what not to cache is as important as caching well; timestamped or side-effecting tasks belong here.

---

## Exercise 9: Simulate a cold CI machine

**Goal:** Understand why remote cache exists (Q2, Q11).

**Steps:** Delete the local cache and outputs, rebuild, and time it. Then discuss what a shared remote cache would change.

```bash
rm -rf node_modules/.cache .turbo packages/*/dist
time npx turbo run build
```

**You should see:** A full-price build again — exactly what every fresh CI runner pays without a remote cache.

**Why it matters:** Local cache helps one machine; remote cache is what makes CI fast, and its write access is a supply-chain decision (Q9).
