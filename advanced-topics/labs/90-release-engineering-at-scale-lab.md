# Release Engineering at Scale — Hands-On Lab

Nine drills that turn release engineering answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need a git repo you can break safely — a scratch repo or a fork — plus a CI config you can edit (GitHub Actions or GitLab CI). Nothing here touches production.

---

## Exercise 1: Build one artifact once, promote it unchanged

**Goal:** Prove that the SHA tested in staging is the SHA that ships to production — no rebuilds between environments.

**Steps:**

```bash
# Build once, tag with the commit SHA.
docker build -t release-lab:${GITHUB_SHA:-$(git rev-parse --short HEAD)} .
# "Promote" it: retag the same image, never rebuild.
docker tag release-lab:$(git rev-parse --short HEAD) release-lab:prod-2026.12.1
docker images release-lab
```

**What you should see:** Two tags pointing at the same image ID. That shared ID is the whole point — staging and production run byte-identical code.

**Why it matters:** This is Q12 made concrete — a rebuild between environments means you tested one thing and shipped another, and every release-engineering interview probes that gap.

---

## Exercise 2: Run a release train for a week

**Goal:** Feel the rhythm of a fixed train — cut-off, freeze, ship — instead of shipping whenever.

**Steps:**

```bash
# Monday: declare the train. Anything merged after Tuesday 18:00 waits.
git tag -a train-2026.12.1 -m "Train cut-off: Tuesday 18:00 IST"
# Tuesday 18:00: cut the release branch from main.
git checkout -b release/2026.12.1
git log --oneline -5   # this is the manifest: exactly what's on the train
# Thursday: ship the branch. Friday: merge the branch back to main.
```

**What you should see:** A release branch containing exactly the commits merged before the cut-off, and nothing after it. The manifest is just `git log` on that branch.

**Why it matters:** Q2 and Q13 are about the train's predictability — doing one by hand shows you why teams accept waiting for the next train instead of begging for exceptions.

---

## Exercise 3: Version a service three ways and pick the right one

**Goal:** See why SemVer, CalVer, and the git SHA answer different questions.

**Steps:**

```bash
# SemVer for a library: bump by what changed.
#   breaking API change -> 2.0.0 | new feature -> 1.4.0 | fix -> 1.3.2
# CalVer for the shipped app: the date IS the version.
VERSION="2026.12.1+$(git rev-parse --short HEAD)"
echo "library: 1.4.0 | app: ${VERSION}"
# Ask the question a release engineer asks at 2am:
git rev-parse HEAD   # which exact commit is live? The SHA answers it, the tag doesn't.
```

**What you should see:** The SemVer number tells a consumer what a bump means, the CalVer number tells support how old a build is, and only the SHA tells you the exact commit running in production.

**Why it matters:** This is Q3 in one terminal — interviewers ask "which version is live?" and the strong answer is always the SHA, not the marketing number.

---

## Exercise 4: Write a release checklist that a pipeline can enforce

**Goal:** Turn the Q4 checklist into gates the pipeline refuses to skip.

**Steps:**

```yaml
# .github/workflows/release-gates.yaml (sketch — adapt to your repo)
# Gates: tests green on the exact artifact, migration check, flag state check.
jobs:
  release-gates:
    steps:
      - run: ./scripts/check-migrations-backwards-compatible.sh
      - run: ./scripts/check-flags.sh --expected flags.yaml
      - run: ./scripts/check-dashboards.sh --release ${{ github.sha }}
```

**What you should see:** A pipeline job that fails the release when any gate fails — and a human checklist left with only the judgement calls (timing, comms, on-call owner).

**Why it matters:** Q4's rule is that a checklist nobody can skip beats a checklist nobody reads — this is how you build the unskippable version.

---

## Exercise 5: Ship a hotfix off the release tag

**Goal:** Run the Q6 hotfix lane end to end and prove main catches up the same day.

**Steps:**

```bash
# Pretend v2026.12.1 is live and has a rounding bug.
git tag v2026.12.1
git checkout -b hotfix/rounding v2026.12.1
echo "# fix: round to 2 decimals" >> fix.txt && git add fix.txt && git commit -m "fix: round payment amounts to 2 decimals"
git tag v2026.12.1-hotfix.1
# Same day: merge the fix back to main, or the next train re-ships the bug.
git checkout main && git merge hotfix/rounding
git log --oneline --graph -4
```

**What you should see:** The fix exists on both the hotfix tag and main. If you skip the merge-back step, `git log main` won't contain the fix — and that's the exact bug the next train would reintroduce.

**Why it matters:** This is the most commonly skipped step in real hotfixes, and interviewers ask about it precisely because the merge-back is where teams fail.

---

## Exercise 6: Prove a migration is backwards compatible — or catch the one that isn't

**Goal:** Learn the expand-and-contract check that decides whether a release can roll back.

**Steps:**

```sql
-- SAFE (expand): add a nullable column; old code ignores it, new code uses it.
ALTER TABLE payments ADD COLUMN currency VARCHAR(3);
-- UNSAFE (contract in the same release): dropping a column old code still reads.
-- ALTER TABLE payments DROP COLUMN legacy_amount;  -- do NOT run this yet
-- The contract step ships in a LATER release, after all old code is gone.
```

**What you should see:** The expand step deploys cleanly with either version of the code running. The drop step would break the old version instantly — which is why it waits a release.

**Why it matters:** Q9's whole argument rests on this: if the migration isn't backwards compatible, there is no rollback, only a roll-forward. This exercise is the proof.

---

## Exercise 7: Build a release manifest for five services

**Goal:** Make cross-team dependencies explicit before release day, not during it.

**Steps:**

```yaml
# release-manifest.yaml — the single source of truth for one train.
release: 2026.12.1
services:
  - name: payments-api
    version: 2026.12.1+abc1234
    owner: payments-team
    depends_on: [ledger-db, fraud-service]
  - name: fraud-service
    version: 1.9.0+def5678
    owner: risk-team
    depends_on: [ledger-db]
  - name: checkout-web
    version: 2026.12.1+ghi9012
    owner: web-team
    depends_on: [payments-api]
# Release order = reverse dependency order: ledger-db, fraud-service, payments-api, checkout-web.
```

**What you should see:** A manifest where the deploy order falls out of the dependency graph — and any missing `depends_on` is a coordination bug found before release day.

**Why it matters:** This is Q7 in practice — the manifest is the artifact that stops "we didn't know checkout depended on that" from happening mid-release.

---

## Exercise 8: Generate release notes from merged PRs

**Goal:** Automate the Q10 release note so comms never lags the deploy.

**Steps:**

```bash
# Notes from the train's merged PRs — the same source the manifest uses.
git log v2026.12.0..v2026.12.1 --pretty=format:"- %s (%an)" > RELEASE_NOTES.md
cat RELEASE_NOTES.md
# Split it for the two audiences: engineers get the full log, support gets the user-facing lines only.
grep -iE "feat|fix.*user|breaking" RELEASE_NOTES.md > RELEASE_NOTES_SUPPORT.md
```

**What you should see:** A generated note with every change attributed to an author, plus a shorter support version with only the user-visible lines.

**Why it matters:** Q10's rule is that the note is written before the release ships — generating it from the git range makes that automatic instead of aspirational.

---

## Exercise 9: Measure your own release health with the DORA four

**Goal:** Turn Q11 from theory into numbers for your own repo.

**Steps:**

```bash
# Deployment frequency: deploys per week over the last month.
git tag --sort=-creatordate --format='%(creatordate:short) %(refname:short)' | head -20
# Lead time: pick a merged PR, measure commit-to-deploy.
git log --merges --pretty=format:"%h %ad %s" --date=short -5
# Change failure rate: count hotfix tags vs release tags.
git tag | grep -c hotfix; git tag | grep -cE "^v[0-9]+\.[0-9]+\.[0-9]+$"
# Time to restore: from your last incident — how long from "it's broken" to "it's fixed"?
```

**What you should see:** Real numbers, even rough ones — a frequency, a lead time, a failure ratio. Most repos have never measured any of them, which is itself the finding.

**Why it matters:** This is the exercise that makes Q11 and Q13 credible in an interview — "I measured it on my own repo" beats "I read the DORA report" every time.
