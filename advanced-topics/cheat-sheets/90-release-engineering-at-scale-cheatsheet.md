# Release Engineering at Scale — Cheat Sheet

## CI/CD vs release engineering

| | CI/CD | Release engineering |
|---|---|---|
| Answers | Can we ship this commit safely? | Should we ship it today, with what, to whom? |
| Owns | Build, test, deploy machinery | Versioning, trains, freezes, hotfixes, coordination, sign-offs |
| Fails when | Pipeline is red | Wrong bundle ships at the wrong time with no rollback |

## Release trains vs on-demand

| | Release train | Release-on-demand |
|---|---|---|
| Rhythm | Fixed schedule (e.g. weekly) | Ships the moment a change is ready |
| Best for | Many teams sharing one product | Independent services behind flags |
| Cost of missing it | Wait for the next train | None — but coordination cost lands on teams |
| Real orgs | Both — trains for the app/monolith, on-demand for backend services | |

## Versioning — which scheme, when

| Scheme | Use for | Example | Tells you |
|---|---|---|---|
| SemVer `MAJOR.MINOR.PATCH` | Libraries, APIs — things other code depends on | `1.4.0` | What a bump means (breaking / feature / fix) |
| CalVer `YYYY.MM.N` | Shipped products, mobile apps | `2026.12.1` | How old a build is |
| Git SHA (build metadata) | Every artifact, always | `2026.12.1+abc1234` | The exact commit running in production |

## Release readiness checklist (short, mostly automated)

- [ ] Tests green on the **exact artifact** shipping — no rebuild between envs
- [ ] Migrations tested forwards **and** backwards
- [ ] Feature flags in their intended state
- [ ] Dashboards and alerts verified for the new version
- [ ] Rollback tested, not just documented
- [ ] Named owner on call for the release window

## Freeze windows

| Rule | Why |
|---|---|
| Freeze the risky surface, not the whole company | A total freeze pushes teams to risky workarounds |
| Hard start date + hard end date | A freeze without an end date becomes permanent |
| Keep a hotfix lane open | Security fixes and critical bugs still flow |
| Named exception path | "Who can approve an exception" must be one name, not a meeting |

## Hotfix lane

| Step | Rule |
|---|---|
| Branch from | The live release tag — never from main |
| Tests | Shortened but non-negotiable suite; critical path minimum |
| Deploy | Same canary and rollback as a normal release |
| After | Merge back to main **the same day**, or the next train re-ships the bug |
| Follow-up | Ask why it needed a hotfix — what gate should have caught it? |

## Expand-and-contract (the only safe way to change a contract)

| Phase | What ships | Old code |
|---|---|---|
| Expand | New column / field / endpoint added, backwards compatible | Ignores it, keeps working |
| Migrate | Consumers move to the new path at their own pace | Still works |
| Contract | Old column / field / endpoint removed — **a later release** | Gone by now |

## Change approvals that don't bottleneck

| Change | Approval |
|---|---|
| Low-risk, gates green | Auto-approved by the pipeline |
| High-risk (migrations, payments, auth) | Named approver + second pair of eyes |
| Judgement calls (timing, comms, on-call) | Human go/no-go, short and synchronous |
| Never | A weekly CAB rubber-stamping a spreadsheet nobody read |

## Rollback: deploy vs release

| | Deploy rollback | Release rollback |
|---|---|---|
| Mechanism | Point traffic at the old version | Undo everything the release changed |
| Hard part | Nothing — it's a traffic switch | DB migration, config change, API contract |
| Requirement | Old artifact still available | Every migration backwards compatible |
| If not possible | — | Roll forward with a fix instead |

## Release notes — three audiences

| Audience | Gets | When |
|---|---|---|
| Engineers | Technical notes: changes, migrations, what to watch | In the release PR / deploy log |
| Support & product | User-facing story: what's new, what to tell customers | **Before** the release ships |
| Customers | Changelog | Only when something visible changed |

## DORA four — release health

| Metric | Healthy sign | Warning sign |
|---|---|---|
| Deployment frequency | Frequent, small releases | Big-bang batches |
| Lead time for changes | Hours to days | Weeks from commit to users |
| Change failure rate | Flat or falling as frequency rises | Rising with frequency — faster but sloppier |
| Time to restore | Minutes to an hour | Hours, or "we don't measure it" |

## Automate first vs keep manual

| Automate first | Keep manual |
|---|---|
| Versioning and tagging | Go/no-go on a risky release |
| Building once, promoting unchanged | Comms timing |
| Test suite + checklist gates | The call to roll back |
| Release notes from merged PRs | Anything needing context the pipeline lacks |

## Production rules

- **One artifact, promoted unchanged** — a rebuild between staging and production means you tested one thing and shipped another.
- **Decide the rollback before you ship** — during the incident is too late.
- **A checklist nobody can skip beats a checklist nobody reads** — put the gates in the pipeline.
- **Never ship a breaking change and its removal in the same release** — expand, migrate, contract, across releases.
- **Measure the DORA four from day one** — a release process nobody measures quietly rots.
