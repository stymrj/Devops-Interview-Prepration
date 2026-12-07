# Mobile CI/CD & App Delivery — Cheat Sheet

## The mobile pipeline

| Stage | What happens | Gate |
|---|---|---|
| PR | Lint, unit tests, debug build | Must pass to merge |
| Build | Signed release build on platform runner (macOS for iOS) | Signing must succeed |
| Internal | TestFlight / internal track | Real testers on real phones |
| Beta | Closed beta track | Crash-free rate vs previous version |
| Store review | Apple / Google review | Guideline compliance |
| Rollout | 1% → 5% → 20% → 100% | Crashes, freezes, adoption at each step |

## iOS vs Android — the differences that matter

| | iOS | Android |
|---|---|---|
| Build runner | macOS + Xcode (mandatory) | Any Linux runner + Gradle |
| Signing | Certificate + provisioning profile + App ID | Upload keystore; Play holds the distribution key |
| Signing tool | fastlane match (certs in encrypted repo) | Keystore in CI secrets, never in git |
| Internal testing | TestFlight (up to 10k external testers) | Internal track (email list, minutes) |
| Staged rollout | Phased release over 7 days, can halt | 1% → 100%, can halt any time |
| Rollback | None — ship a new fixed version | None — ship a new fixed version |
| Store review | 1–2 days typical, strict | Hours typical, faster |

## Build variants

| | Android | iOS |
|---|---|---|
| Mechanism | Product flavors (`dev`, `staging`, `prod`) | Schemes + build configurations |
| Per-env identity | `applicationIdSuffix` (`.dev`, `.stg`) | Different bundle ID per environment |
| Config source | CI env vars / generated config file | CI env vars / xcconfig |
| Rule | Same commit, different config — never a code change | Same commit, different config — never a code change |

## The three release-health numbers

| Signal | Tool | Decision |
|---|---|---|
| Crash-free rate by version | Crashlytics / Sentry | Worse than previous version → halt |
| ANRs / hangs / watchdog kills | Play Console / Xcode Organizer | Rising freezes → halt |
| Adoption + cold start / latency | Store stats / APM | Stalled adoption or slower start → investigate |

## Versioning rules

| Rule | Detail |
|---|---|
| Marketing version (`2.4.0`) | What users see; up only on a real release |
| Build number (`214`) | Store + CI identifier; only ever goes up |
| Forced update | App checks remote `minVersion`, blocks below it |
| API enforcement | Old versions get `426 Upgrade Required` on breaking endpoints |

## Secrets — the one rule

> The binary ships to the user's phone, so anything in it is public. Secrets live on the backend; the app gets a restricted key at most, and nothing in the app is ever trusted for security.

## Store rejection — the checklist

| Check in CI | Prevents |
|---|---|
| Launch test on a clean install | Crash-on-launch rejection |
| Permissions audit (every permission has a purpose string) | Missing privacy description rejection |
| Payment flow review (no bypass of in-app purchase) | Payments-rule rejection |
| Screenshot + metadata review | Metadata rejection |

## Staged rollout — the ladder

| Step | % of users | Watch |
|---|---|---|
| 1 | 1% | Crash rate vs previous version |
| 2 | 5% | Crash rate + payment success rate |
| 3 | 20% | ANRs, adoption, support tickets |
| 4 | 100% | Full rollout, keep watching for 48h |

## Fastlane one-liners

```bash
# iOS: sync signing, build, upload to TestFlight
bundle exec fastlane match appstore --readonly
bundle exec fastlane gym --scheme MyApp --export_method app-store
bundle exec fastlane pilot upload --ipa MyApp.ipa

# Android: build bundle, sign, ship to internal track, then staged rollout
./gradlew bundleRelease
bundle exec fastlane supply --aab app-prod-release.aab --track internal
bundle exec fastlane supply --aab app-prod-release.aab --track production --rollout 0.01
```
