# Compliance as Code & DevOps in Regulated Industries — Hands-On Lab

Nine drills that turn compliance-as-code answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need a scratch repo you can break safely, Terraform installed, and a CI config you can edit (GitHub Actions or GitLab CI). Nothing here touches production or real customer data — use fake PII everywhere.

---

## Exercise 1: Write a policy that blocks an unencrypted bucket

**Goal:** Turn the Q1 idea — "a control is a test" — into a policy that actually fails a build.

**Steps:**

```rego
# policy/storage.rego — deny any S3 bucket without encryption.
package storage
deny[msg] {
  r := input.resource_changes[_]
  r.type == "aws_s3_bucket"
  not r.change.after.server_side_encryption_configuration
  msg := sprintf("Bucket %s has no encryption configured", [r.address])
}
```

```bash
# Run it against a Terraform plan (conftest + terraform show -json).
terraform plan -out=tfplan.binary && terraform show -json tfplan.binary > plan.json
conftest test plan.json --policy policy/
```

**What you should see:** The run fails with your deny message when the bucket has no encryption block, and passes once you add one. That pass/fail is the control running.

**Why it matters:** This is Q1 and Q3 made concrete — interviewers love "show me a control as code", and this is the smallest honest example of one.

---

## Exercise 2: Map one framework to your pipeline

**Goal:** See what SOC 2 actually asks of a DevOps pipeline, control by control.

**Steps:**

```markdown
# compliance-map.md — one row per control. Fill it in for your own repo.
| SOC 2 control | What it asks | Where it lives in my pipeline |
|---|---|---|
| CC8.1 — change management | Only authorised changes reach prod | Branch protection + required approvals |
| CC6.1 — logical access | Least privilege, reviewed access | No standing prod access, quarterly review |
| CC7.2 — monitoring | Anomalies detected and acted on | Alerts on failed deploys + audit log export |
| CC6.6 — encryption | Data encrypted at rest and in transit | Terraform policy (see Exercise 1) |
```

**What you should see:** A short table where every row points at a real mechanism, not a document. Any row that points at "we try to remember" is a gap.

**Why it matters:** This is Q2 in practice — it proves you can translate a framework into engineering work instead of reciting its name.

---

## Exercise 3: Enforce "approved changes only" with branch protection

**Goal:** Build the Q3 control in a real repo and try to break it.

**Steps:**

```bash
# Turn on branch protection on main (GitHub CLI):
gh api repos/<owner>/<repo>/branches/main/protection -X PUT -f required_status_checks[strict]=true \
  -f required_pull_request_reviews[required_approving_review_count]=1 \
  -f required_pull_request_reviews[dismiss_stale_reviews]=true \
  -f enforce_admins=true
# Now try: push straight to main, then open a PR and approve it yourself.
git push origin main   # should be rejected
```

**What you should see:** The direct push is rejected, and your own approval doesn't count — the pipeline enforces the control even against you, the admin.

**Why it matters:** Q3 and Q4 hinge on this: a control that an admin can bypass with one click is not a control, and trying to break your own gate is exactly what an interviewer will ask you to describe.

---

## Exercise 4: Collect audit evidence with one query, not a screenshot

**Goal:** Prove the Q5 claim — evidence is a query against logs that already exist.

**Steps:**

```bash
# Who approved the last 10 production deploys, and when?
gh api repos/<owner>/<repo>/actions/runs --paginate \
  -q '.workflow_runs[] | select(.name=="deploy-prod") | [.created_at, .head_sha, .conclusion]' | head -10
# What changed in the last week, and who changed it?
git log --since="7 days ago" --pretty=format:"%h %ad %an %s" --date=short
```

**What you should see:** A list of deploys with timestamps, SHAs, and outcomes, plus a change log with authors — the same facts a screenshot would show, but queryable and timestamped.

**Why it matters:** This is the exercise that makes Q5 and Q9 credible — "I query the evidence store" beats "I take screenshots" in every compliance interview.

---

## Exercise 5: Mask PII in logs and staging data

**Goal:** Feel the Q6 rule — a developer debugging staging should never see a real customer email.

**Steps:**

```bash
# Find the leak: grep your app's logs for email-shaped strings.
grep -rE "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}" logs/ | head
# Fix it at the source: mask before logging (example — adapt to your stack).
#   logger.info("user signed in", email=mask(email))  # s***@example.com
# Seed staging with fake data only:
sed -i 's/real-customer@example.com/test-user-001@example.test/' seed-data.sql
grep -c "example.com" seed-data.sql   # should be 0 real domains left
```

**What you should see:** The grep finds the leak first, then finds nothing after the fix — and the seed data contains only obviously fake addresses.

**Why it matters:** Q6 is usually answered in theory; doing it once shows you know where PII actually leaks (logs and seed data) rather than where the policy says it does.

---

## Exercise 6: Set up just-in-time access with an expiry

**Goal:** Run the Q7 model — no standing access, access with a reason and an expiry.

**Steps:**

```bash
# Simulate the flow with a time-boxed role assumption (AWS example — adapt to your cloud):
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/debug-payments-prod \
  --role-session-name "debug-incident-42" --duration-seconds 3600
# The session expires after one hour, no matter what. Log the grant:
echo "$(date -u +%FT%TZ) incident-42 granted debug-payments-prod for 1h" >> access-grants.log
# Now check: who has standing access right now?
aws iam list-users --query 'Users[].UserName'  # then check each one's attached policies
```

**What you should see:** A session that dies after an hour on its own, a written grant record with a reason, and a short list of standing-access users — ideally an empty one for production.

**Why it matters:** This is Q7 in one terminal — and the standing-access check is the question auditors ask first, so knowing how to answer it from the CLI is the point.

---

## Exercise 7: Build a vendor register in 20 minutes

**Goal:** Do the Q8 homework — a register of every tool that can see your data.

**Steps:**

```markdown
# vendors.md — fill in every SaaS tool your team actually uses.
| Vendor | Data it can see | SOC 2 report? | DPA signed? | Regions | Report expiry |
|---|---|---|---|---|---|
| Example CI provider | Source code, secrets in env | Yes (2026-03) | Yes | US/EU | 2027-03-01 |
| Example error tracker | Stack traces, user IDs | Asked, waiting | No | US only | — |
```

**What you should see:** At least one row with a gap — a missing DPA, an expired report, or a US-only region for EU data. That gap is the finding, and it's the honest answer an interviewer wants to hear.

**Why it matters:** Q8 is about the register, not the tools — building one on your own stack shows you know the audit starts with "list every vendor" and most teams can't.

---

## Exercise 8: Catch drift — disable a gate "temporarily" and detect it

**Goal:** Prove the Q10 point: a control that fails silently is worse than no control.

**Steps:**

```bash
# 1. Break it on purpose: comment out the policy check in your CI workflow.
# 2. Run the daily self-test that should catch it:
#    - Does the workflow file still contain the policy-check job?
grep -q "conftest test" .github/workflows/deploy.yaml && echo "gate present" || echo "GATE MISSING — drift!"
#    - Is evidence still flowing into the evidence store?
ls -lt audit-evidence/ | head -3   # newest file should be from today
# 3. Put the gate back, and add the grep as a scheduled daily job.
```

**What you should see:** The self-test flags the missing gate immediately — and you realise that without the self-test, the missing gate would have looked exactly like a working one.

**Why it matters:** This is the most interview-valuable exercise in the lab: it turns "I monitor my controls" from a claim into something you have actually done.

---

## Exercise 9: Run a 30-minute mock audit on your own repo

**Goal:** Rehearse Q9 — an auditor asks, you answer from the evidence store, not from memory.

**Steps:**

```bash
# Play the auditor. Ask your repo these five questions and answer each with a command, not a claim:
# 1. Who can deploy to production?        -> gh api .../branches/main/protection
# 2. Show me the last change to prod.     -> git log -1 --pretty=fuller
# 3. Prove the change was approved.       -> gh pr view <number> --json reviews
# 4. Prove the data is encrypted.         -> terraform show -json | grep -i encrypt
# 5. Show me the last access review.      -> cat access-reviews/2026-12.md
# Score yourself: every question answered with a command in under a minute = pass.
```

**What you should see:** Most questions answer in seconds once the evidence exists — and the ones that don't are exactly the controls you need to build next.

**Why it matters:** Q9's whole argument is that an audit is sampling, not a rescue mission — this drill shows you whether your repo is actually ready, in 30 minutes, before an auditor ever asks.

---
