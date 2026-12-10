# Compliance as Code & DevOps in Regulated Industries — Cheat Sheet

## Compliance as code vs spreadsheet checklist

| | Spreadsheet checklist | Compliance as code |
|---|---|---|
| Form | A promise someone made once | A test the pipeline runs on every change |
| Enforcement | Human memory | Pipeline gates that refuse bad changes |
| Evidence | Screenshots assembled by hand | Passing run history, queryable |
| Drift | Found at the next audit | Found the week it happens |

## The frameworks — what each asks of DevOps

| Framework | Applies when | DevOps consequence |
|---|---|---|
| SOC 2 | SaaS, the default | Change control, access reviews, production monitoring |
| PCI DSS | You touch card data | Scope: keep card data in as few systems as possible |
| HIPAA | You touch health data | Encryption + access logging non-negotiable; breach notification clock |
| ISO 27001 | Management-system wrapper | Risk register, policies, audit cycle — sits above the others |
| GDPR | You touch EU personal data | 72-hour breach notification; data residency matters |

## "Only approved changes reach production" — as gates

| Checkable fact | Mechanism |
|---|---|
| Deploy comes from a merged PR | Pipeline refuses direct branch pushes to prod |
| Approver is not the author | Branch protection: required approving review, count ≥ 1 |
| No secrets in the diff | Policy check (Conftest / OPA) on the plan |
| No unapproved image / unencrypted resource | Policy check on the Terraform plan |
| Evidence exists | The run history itself — timestamps, SHAs, approvers |

## Segregation of duties in a small team

| Principle | How |
|---|---|
| Split roles by process, not headcount | Peer review on every change, even in a 5-person team |
| Nobody deploys by hand | No standing production access |
| The trail proves it | Immutable log of who approved what |
| Rotation | The same two people rotate author/approver — the log shows it |

## Audit evidence — where it actually lives

| Claim | Evidence (query, not screenshot) |
|---|---|
| Tests and policy checks ran | Passing pipeline run history |
| What changed, when | Terraform plan + git log with timestamps |
| Who approved it | GitHub audit log / PR reviews |
| Who had access | Access-grant log + quarterly review record |
| Data stayed in region | Cloud audit log showing resource region |

## PII, encryption & residency defaults

| Rule | Enforced by |
|---|---|
| Encryption at rest and in transit | Terraform policy fails the plan without it |
| Keys in a KMS, never in the repo | Secret scanning + policy check |
| PII masked in logs and staging | Masking at the logging call; fake seed data only |
| EU data stays in EU | Deployment constraint + policy check on resource region |

## Production access model

| | Standing access | Just-in-time access | Break-glass |
|---|---|---|---|
| Default | Nobody has it | Request via ticket, 1-hour expiry | Pre-provisioned emergency account |
| Audit trail | — | Grant logged with reason | Use pages someone immediately |
| Review | — | Expires on its own | Session reviewed next morning |
| Trap | Quiet, permanent access | — | Unmonitored break-glass = a backdoor |

## Third-party risk — the vendor check

| Check | Why |
|---|---|
| SOC 2 report, read it | A vendor without one is an audit finding waiting to happen |
| Data processing agreement signed | Required wherever personal data is involved |
| Regions match your customers | A US-only vendor breaks EU residency |
| Report expiry tracked | Vendors let reports lapse quietly — the register must not |
| Register kept current | Auditors ask for it first; "we adopted it on a credit card" is the bad answer |

## Preparing for an audit

| When | What |
|---|---|
| Monthly, all year | Access reviews, gate health, evidence freshness (last 90 days) |
| When the auditor arrives | Read-only access to the evidence store + a walkthrough of each control |
| Never | A month of stopped engineering to assemble PDFs |
| Warning sign | If audit prep stops engineering, the controls aren't part of daily work |

## Catching compliance drift

| Drift | How you catch it |
|---|---|
| Policy check disabled "temporarily" | Daily self-test: gate still present in the workflow |
| Log export broken | Daily self-test: evidence store has today's files |
| Exception that never expired | Every exception has an expiry date, enforced |
| Standing access creeping back | Regular query of who has standing production access |

## Incident response under regulation

| Step | Difference from a normal incident |
|---|---|
| Scope the data first | Confirm whether personal / card data was involved |
| Start the notification clock | GDPR: 72 hours to notify the regulator |
| Keep the timeline | It becomes evidence afterwards |
| Add legal + comms to the runbook | Engineering alone can't close a regulated incident |

## Compliance theatre — the traps

| Trap | What it looks like | Real version |
|---|---|---|
| Checkbox compliance | Policy on paper, nothing enforced | Gate in the pipeline that refuses bad changes |
| Over-scoping | Everything in PCI scope | Segment card data; scope stays small |
| Evidence theatre | Screenshots assembled last week | Logs collected continuously, queried on demand |
| Silent drift | Disabled gate nobody noticed | Controls that test themselves daily |

## Production rules

- **If the pipeline doesn't enforce it, it isn't a control — it's a hope.**
- **Evidence is the log the system already produced — collect it continuously, query it on demand.**
- **No standing production access — just-in-time with a reason and an expiry.**
- **Every vendor that touches your data is part of your audit.**
- **Segment regulated data to shrink the scope — scope is a design decision.**
- **Controls must test themselves daily, and every exception must expire.**
- **Run the controls all year — the audit is sampling, not a rescue mission.**
