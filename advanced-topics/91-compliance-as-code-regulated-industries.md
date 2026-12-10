# Compliance as Code & DevOps in Regulated Industries Interview Preparation Guide

*How to Answer Compliance as Code Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Compliance Foundations](#compliance-foundations)
2. [Evidence, Data & Access](#evidence-data--access)
3. [Audits, Drift & the Real World](#audits-drift--the-real-world)

---

## Compliance Foundations

### Q1: What does "compliance as code" actually mean, and how is it different from a checklist in a spreadsheet?

**How to Answer:**

"I'd say a spreadsheet checklist is a promise someone made once, and compliance as code is a test the pipeline runs on every change. Instead of a document saying 'we encrypt data at rest', you write a policy that fails the build if a Terraform plan creates an unencrypted bucket, and you keep the evidence as the passing pipeline run. The controls stop being paperwork you fill in before an audit and become gates that run every day, so drift gets caught the week it happens instead of the month the auditor arrives. My line: a spreadsheet is a promise, compliance as code is a test — if the pipeline doesn't enforce it, it isn't a control, it's a hope."

**Key Point:** "A spreadsheet is a promise, compliance as code is a test — if the pipeline doesn't enforce it, it isn't a control, it's a hope."

---

### Q2: SOC 2, PCI DSS, HIPAA, ISO 27001 — what does a DevOps engineer actually need to know about each?

**How to Answer:**

"I'd say you don't need to memorise the frameworks, you need to know which one is asking you for what. SOC 2 is the one most SaaS companies live under — it's about the five trust principles, and for DevOps that mostly means change control, access reviews, and proving you monitor production. PCI DSS only matters if you touch card data, and its big DevOps consequence is scope: keep card data in as few systems as possible, because everything in scope gets audited. HIPAA is the same idea for health data — encryption and access logging are non-negotiable, and a breach has a notification clock. ISO 27001 is the management-system wrapper — risk registers, policies, and an audit cycle — and it usually sits above the others. My line: SOC 2 is the SaaS default, PCI DSS is the card-data tax, HIPAA is the health-data tax, ISO 27001 is the management wrapper — learn the one your company is audited against, and know what it asks of the pipeline."

**Key Point:** "SOC 2 is the SaaS default, PCI DSS is the card-data tax, HIPAA is the health-data tax, ISO 27001 is the management wrapper — learn the one your company is audited against."

---

### Q3: How do you turn a control like "only approved changes reach production" into something a pipeline enforces?

**How to Answer:**

"I'd say you translate the English sentence into three machine-checkable facts and wire each one into the pipeline. First, every production deploy must come from a merged pull request — the pipeline refuses to deploy from a bare branch push. Second, the PR needs an approval from someone who isn't the author, which is a branch protection rule, not a team norm. Third, the deploy job runs policy checks — no secrets in the diff, no unapproved image, no missing ticket link — and fails the run if any of them break. The control is then the pipeline config itself, and the evidence is the run history. My line: turn the sentence into checkable facts — merged PR, non-author approval, policy gates — and let the pipeline refuse anything that fails them, so the control runs itself."

```yaml
# The control "only approved changes reach production", as pipeline gates.
deploy-prod:
  needs: [policy-checks]
  if: github.event.pull_request.merged == true
  steps:
    - run: conftest test plan.json --policy policy/   # no secrets, no public buckets
    - run: ./scripts/check-approvals.sh               # approver != author
```

**Key Point:** "Turn the sentence into checkable facts — merged PR, non-author approval, policy gates — and let the pipeline refuse anything that fails them."

---

### Q4: Segregation of duties sounds impossible in a five-person team — how do you do it without grinding to a halt?

**How to Answer:**

"I'd say the auditor's real worry isn't that one person does everything, it's that one person does everything with nobody able to see it. In a small team you get segregation by splitting the roles across the process, not across people: the person who writes the change can't be the only approver, so you require one peer review even when the team is tiny. You remove standing production access so nobody can quietly deploy by hand, and you keep an immutable log of who approved what, so even if the same two people rotate the roles, the trail shows it. My line: small teams segregate by process, not headcount — peer review on every change, no standing production access, and a log that shows who did what, so one person can never silently do everything."

**Key Point:** "Small teams segregate by process, not headcount — peer review on every change, no standing production access, and a log that shows who did what."

---

## Evidence, Data & Access

### Q5: What is audit evidence, and how do you collect it without spending a week taking screenshots?

**How to Answer:**

"I'd say evidence is just proof that a control ran, and the best evidence is the log the system already produced. A passing pipeline run is evidence that tests and policy checks ran; a Terraform plan with a timestamp is evidence of what changed; a GitHub audit log entry is evidence of who approved the PR. The trick is collecting it continuously — export pipeline runs, cloud audit logs, and access reviews into one store as they happen — instead of scrambling for screenshots the week the auditor arrives. If collecting evidence takes a week, the control isn't automated enough yet. My line: evidence is the log the system already produced — collect it continuously into one place, and if it takes a week to gather, the control isn't automated enough."

```bash
# Evidence is a query, not a screenshot: who approved prod deploys this quarter?
gh api repos/org/payments-api/actions/runs --paginate \
  -q '.workflow_runs[] | select(.conclusion=="success") | [.created_at, .head_sha]'
```

**Key Point:** "Evidence is the log the system already produced — collect it continuously into one place."

---

### Q6: How do you handle PII, encryption, and data residency in a regulated pipeline?

**How to Answer:**

"I'd say the rule is to treat data protection as defaults in the pipeline, not as things people remember to do. Encryption at rest and in transit is enforced by policy — a Terraform check fails the plan if a database or bucket is created without it — and keys live in a KMS, never in the repo. PII gets classified and masked in logs and non-production environments, so a developer debugging staging never sees a real customer email. And residency is a deployment constraint: the pipeline deploys EU customer data only to EU regions, and a policy check blocks anything that would copy it elsewhere. My line: encryption, masking, and residency are pipeline defaults enforced by policy — if a human has to remember them, one of them will be forgotten."

```hcl
# Residency and encryption as defaults, not reminders.
resource "aws_db_instance" "payments" {
  storage_encrypted = true
  kms_key_id        = aws_kms_key.eu.arn   # EU key, EU region — data never leaves
}
```

**Key Point:** "Encryption, masking, and residency are pipeline defaults enforced by policy — if a human has to remember them, one will be forgotten."

---

### Q7: How do you keep production access compliant — and what is break-glass access?

**How to Answer:**

"I'd say the compliant default is that nobody has standing production access, and access is granted just in time, for a reason, with an expiry. An engineer who needs to debug production requests access through a ticket, gets it for an hour, and everything they do is logged. Break-glass is the emergency exception — a pre-provisioned account that can get in when the normal path is down — but it only works if using it pages someone immediately and the session is reviewed the next morning. The trap is a break-glass account that nobody monitors, because then it's just standing access with a dramatic name. My line: no standing access, just-in-time access with a reason and an expiry — and break-glass that pages someone the moment it's used, or it's just a backdoor with better branding."

**Key Point:** "No standing access, just-in-time access with a reason and an expiry — and break-glass that pages someone the moment it's used."

---

### Q8: What about third-party risk — SaaS tools, vendors, and sub-processors?

**How to Answer:**

"I'd say your compliance scope doesn't stop at your own code — every vendor that touches your data is part of your audit. Before adopting a tool I check three things: does it have a SOC 2 report I can actually read, does the contract include a data processing agreement, and does it keep my data in the regions my customers require. Then I keep a register of every vendor, what data they can see, and when their report expires, because auditors always ask for it and vendors always let it lapse quietly. The classic mistake is a team adopting a handy SaaS tool on a credit card and the auditor discovering it months later. My line: every vendor that touches your data is part of your audit — check the SOC 2 report, the DPA, and the regions before adopting, and keep a register that never goes stale."

**Key Point:** "Every vendor that touches your data is part of your audit — check the report, the DPA, and the regions before adopting."

---

## Audits, Drift & the Real World

### Q9: How do you actually prepare for an audit without stopping all engineering work?

**How to Answer:**

"I'd say you don't prepare for an audit, you run the controls all year and the audit is just a sampling exercise. The work is monthly, not annual: review access lists, check that policy gates are still green, confirm the evidence store has the last 90 days, and fix the one or two controls that drifted. When the auditor arrives, you give them read-only access to the evidence store and walk them through how each control works, instead of handing over a pile of PDFs someone assembled last week. If preparing for an audit stops engineering for a month, the controls aren't part of daily work yet. My line: run the controls all year and the audit is just sampling — if audit prep stops engineering for a month, the controls aren't part of daily work yet."

**Key Point:** "Run the controls all year and the audit is just sampling — if audit prep stops engineering for a month, the controls aren't part of daily work yet."

---

### Q10: Compliance drift — how do you catch a control that silently stopped working?

**How to Answer:**

"I'd say drift is the quiet killer, because a control that fails silently looks exactly like a control that's working. The classic case is someone disabling a policy check 'temporarily' to unblock a release and never re-enabling it, or a log export breaking so the evidence store goes stale. I catch it two ways: the controls test themselves — a daily job verifies the gates are still enforced and the evidence is still flowing — and every exception has an expiry, so a bypass granted for a day can't become permanent by accident. My line: controls must test themselves daily, and every exception must expire — a control that fails silently is worse than no control, because it gives you false confidence."

```bash
# A daily self-test: is the evidence still flowing, and are the gates still on?
aws s3 ls s3://audit-evidence/$(date -u +%Y/%m/%d)/ | head -3
gh api repos/org/payments-api/branches/main/protection -q '.required_status_checks.enforcement_level'
```

**Key Point:** "Controls must test themselves daily, and every exception must expire — a control that fails silently is worse than no control."

---

### Q11: What changes in incident response when you're in a regulated industry?

**How to Answer:**

"I'd say the incident itself is handled the same way, but the clock starts ticking on notification the moment you confirm personal data was involved. Under GDPR you have 72 hours to notify the regulator, and PCI DSS has its own notification duties to the card brands, so the first hour isn't just about fixing the problem — it's about scoping what data was exposed. That means the incident runbook needs a legal and comms step, not just an engineering one, and the timeline you keep during the incident becomes evidence later. My line: fix it the same way, but start the notification clock the moment personal data is confirmed involved — the timeline you keep during the incident is evidence afterwards."

**Key Point:** "Fix it the same way, but start the notification clock the moment personal data is confirmed involved."

---

### Q12: What are the classic traps — how do teams do "compliance theatre"?

**How to Answer:**

"I'd say the biggest trap is checkbox compliance — passing the audit while the actual risk is unchanged, like a policy that exists on paper but nobody enforces in the pipeline. The second is over-scoping: putting every system in PCI scope because nobody did the work to segment the card data, which makes the audit three times bigger than it needs to be. And the third is evidence theatre — screenshots and PDFs assembled by hand the week before, which prove someone was busy, not that the control worked. My line: if the control only exists in a document, if the scope is everything because nobody segmented it, or if the evidence was assembled by hand last week, that's theatre — real compliance is a gate that runs and a log that proves it."

**Key Point:** "If the control only exists in a document, or the evidence was assembled by hand last week, that's theatre — real compliance is a gate that runs and a log that proves it."

---

### Q13: Walk me through designing a compliant delivery pipeline for a fintech payments app.

**How to Answer:**

"I'd say I start with scope: card data lives in exactly one service and one database, segmented from everything else, so PCI scope stays small. Then the pipeline: every change goes through a PR with a non-author approval, policy checks block secrets and unencrypted resources, and the build produces a signed, immutable artifact that gets promoted unchanged. Access is just-in-time with no standing production rights, break-glass pages someone, and every deploy, approval, and access grant lands in an immutable evidence store. Finally I'd measure it monthly — access reviews, gate health, evidence freshness — so the audit is sampling, not a rescue mission. My line: segment the card data to shrink the scope, enforce every control in the pipeline, give nobody standing access, and collect the evidence continuously — the audit then checks a system that's already running, not a story someone wrote."

**Key Point:** "Segment the card data to shrink the scope, enforce every control in the pipeline, give nobody standing access, and collect the evidence continuously."

---
