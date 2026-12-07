# Mobile CI/CD & App Delivery Interview Preparation Guide

*How to Answer Mobile CI/CD Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [How Mobile CI/CD Is Different](#how-mobile-cicd-is-different)
2. [Signing, Provisioning & Store Gates](#signing-provisioning--store-gates)
3. [Testing, Rollouts & Release Safety](#testing-rollouts--release-safety)
4. [Monitoring & Versioning in Production](#monitoring--versioning-in-production)

---

## How Mobile CI/CD Is Different

### Q1: How is mobile CI/CD different from web or backend CI/CD?

**How to Answer:**

"I'd say the big difference is you don't control the deploy target — Apple and Google do. With a backend I push and it's live in minutes, but a mobile build goes through signing, store review, and a staged rollout, so a bad release can take days to fix instead of minutes. Builds are also heavier — an iOS build needs a Mac runner and Xcode, an Android build needs the SDK and Gradle, and both chew through CI minutes fast. And the user owns the upgrade — you can ship version 2.4 today and still have users on 2.1 next month, so the backend has to support old clients. My line: with a backend I deploy when I want, with mobile Apple and Google decide when it goes out — so the pipeline has to be slower, safer, and built around the fact that users upgrade on their own schedule."

**Key Point:** "With a backend I deploy when I want, with mobile Apple and Google decide when it goes out — so the pipeline has to be slower, safer, and built around the fact that users upgrade on their own schedule."

---

### Q2: What does a good mobile pipeline look like end to end?

**How to Answer:**

"I'd say it starts the same as any pipeline — a PR triggers lint, unit tests, and a build — but then it branches for the two platforms. iOS builds on a Mac runner with Xcode, Android builds with Gradle, and both produce a signed artifact. That artifact goes to internal testers first, then to a closed beta track, then to the store for review, then to a staged rollout. The key detail is every step after the build is a gate, not an automatic push — a human or a check decides whether it moves forward. My line: lint and tests on every PR, signed builds on platform runners, internal testers, then beta, then store review, then a staged rollout — and every step after the build is a gate, not an automatic push."

```yaml
# One workflow, two platform jobs, gated promotion after the build.
jobs:
  ios:
    runs-on: macos-14
    steps: [checkout, install, test, build, sign, upload]
  android:
    runs-on: ubuntu-latest
    steps: [checkout, install, test, build, sign, upload]
  promote:
    needs: [ios, android]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps: [upload-to-beta-track]
```

**Key Point:** "Lint and tests on every PR, signed builds on platform runners, internal testers, then beta, then store review, then a staged rollout — and every step after the build is a gate, not an automatic push."

---

### Q3: How do you keep mobile build times down?

**How to Answer:**

"I'd say build time is the mobile pipeline's biggest tax, so I attack it in three places. First, caching — Gradle caches, CocoaPods or SPM caches, and the derived-data folder, all keyed properly so a PR build reuses the last good state. Second, modularisation — splitting the app into feature modules means a change to one screen rebuilds one module, not the whole app. Third, the runner itself — a self-hosted Mac mini or a bigger CI runner beats a shared small one, and keeping Xcode and the SDK warm matters more than people think. My line: cache everything that is deterministic, split the app into modules so one screen doesn't rebuild the world, and give the build a runner that isn't fighting for CPU — build time is a pipeline metric, not a fact of life."

**Key Point:** "Cache everything that is deterministic, split the app into modules so one screen doesn't rebuild the world, and give the build a runner that isn't fighting for CPU — build time is a pipeline metric, not a fact of life."

---

## Signing, Provisioning & Store Gates

### Q4: How do you handle iOS code signing and provisioning profiles in CI?

**How to Answer:**

"I'd say iOS signing is the part that breaks mobile pipelines most, because it's three things that have to agree — a certificate, a provisioning profile, and an App ID. The modern answer is to stop passing files around by hand and use something like fastlane match, which stores the certs and profiles encrypted in a private repo and syncs them to every runner. The CI job then pulls the right profile for the build type — development for PRs, App Store distribution for release — and the build signs itself. The classic failure is an expired certificate or a profile that doesn't include a new device, and the fix is always the same: regenerate in match, don't hand-edit anything in the portal. My line: certificate, profile, and App ID have to agree — I keep them in fastlane match so every runner signs the same way, and when signing breaks I regenerate in match instead of hand-fixing the portal."

```bash
# One command syncs certs + profiles to the runner; CI never touches the portal.
bundle exec fastlane match appstore --readonly
bundle exec fastlane gym --scheme MyApp --export_method app-store
```

**Key Point:** "Certificate, profile, and App ID have to agree — I keep them in fastlane match so every runner signs the same way, and when signing breaks I regenerate in match instead of hand-fixing the portal."

---

### Q5: How does Android signing work, and what's the keystore gotcha?

**How to Answer:**

"I'd say Android signing is simpler than iOS but the failure mode is worse. You sign the release bundle with an upload key, and Google Play App Signing re-signs it with the real distribution key that Google holds — so you never lose the app by losing a key the way you used to. But the upload keystore is still critical: lose it and you have to go through Google's key-reset process, which takes days and needs proof you own the app. So the keystore lives in CI secrets, never in the repo, and the build signs from it in one step. My line: Google holds the distribution key, I hold the upload key — the keystore lives in CI secrets, never in git, because losing it means days of key-reset paperwork before you can ship again."

```bash
# Gradle signs the release bundle from the keystore in CI secrets.
./gradlew bundleRelease \
  -Pandroid.injected.signing.store.file=$KEYSTORE_PATH \
  -Pandroid.injected.signing.store.password=$STORE_PASSWORD \
  -Pandroid.injected.signing.key.alias=$KEY_ALIAS \
  -Pandroid.injected.signing.key.password=$KEY_PASSWORD
```

**Key Point:** "Google holds the distribution key, I hold the upload key — the keystore lives in CI secrets, never in git, because losing it means days of key-reset paperwork before you can ship again."

---

### Q6: How do you manage environments, flavors, and config per build?

**How to Answer:**

"I'd say the rule is one codebase, many build variants, and the variant decides the config — never a code change. Android uses product flavors — dev, staging, prod — each with its own application ID suffix, API base URL, and signing config. iOS does the same with schemes and build configurations, plus a different bundle ID per environment so all three can sit on one phone. The values come from CI environment variables or a config file the pipeline generates at build time, so the same commit produces a dev build and a prod build that only differ in config. My line: one codebase, many variants — flavors on Android, schemes on iOS — and the pipeline injects the config, so the same commit builds dev, staging, and prod without a single code change."

**Key Point:** "One codebase, many variants — flavors on Android, schemes on iOS — and the pipeline injects the config, so the same commit builds dev, staging, and prod without a single code change."

---

## Testing, Rollouts & Release Safety

### Q7: How do you test a mobile app in CI?

**How to Answer:**

"I'd say it's the same pyramid as backend, but the top of the pyramid is harder. Unit tests run fast on every PR, integration tests cover the API layer and local storage, and UI tests drive the real app — XCUITest on iOS, Espresso on Android. The expensive part is real devices: emulators catch logic bugs, but layout, camera, and performance bugs only show up on hardware, so a device farm like Firebase Test Lab runs the UI suite across a matrix of devices and OS versions on release builds. The trick is keeping the UI suite small and fast — if it takes forty minutes, people stop running it. My line: unit tests on every PR, UI tests on emulators for logic, and a device farm on release builds for the bugs only real hardware shows — and keep the UI suite small enough that nobody skips it."

**Key Point:** "Unit tests on every PR, UI tests on emulators for logic, and a device farm on release builds for the bugs only real hardware shows — and keep the UI suite small enough that nobody skips it."

---

### Q8: How do you ship to internal testers before the store?

**How to Answer:**

"I'd say the store is the last step, not the first — internal testers get the build days earlier. On iOS that's TestFlight: the signed build uploads, Apple does a light automated check, and testers get a link — up to ten thousand external testers, no full review needed. On Android it's the internal track in Play Console, which pushes to a list of emails within minutes. The point is the same: real people on real phones catch what emulators miss, and a bug found here costs a rebuild, not a store review cycle. My line: internal testers get the build days before the store — TestFlight on iOS, the internal track on Android — because a bug found here costs a rebuild, and a bug found in the store costs a review cycle."

**Key Point:** "Internal testers get the build days before the store — TestFlight on iOS, the internal track on Android — because a bug found here costs a rebuild, and a bug found in the store costs a review cycle."

---

### Q9: How do staged rollouts work, and how do you roll back a mobile release?

**How to Answer:**

"I'd say a staged rollout is the mobile version of a canary, and it's the only safety net you have once the build is in the store. Google Play lets you release to 1%, then 5%, then 20%, then 100%, and you can halt the rollout at any point — the users who already got it keep it, but nobody new does. Apple's phased release does the same over seven days, but you can't pause it mid-way the way Play lets you, you can only halt it. And the hard truth is you can't roll back — you can't push the old version to users who already upgraded, you can only ship a new fixed version and wait for review. My line: release to 1%, watch crashes, then 5%, then 20%, then everyone — halt the rollout if it spikes, because there is no rollback on mobile, only a fixed version and another review."

**Key Point:** "Release to 1%, watch crashes, then 5%, then 20%, then everyone — halt the rollout if it spikes, because there is no rollback on mobile, only a fixed version and another review."

---

### Q10: What happens when the store rejects your build?

**How to Answer:**

"I'd say a rejection is a process failure, not a surprise — the guidelines are public, so most rejections are avoidable. The common ones are a crash on launch on the reviewer's device, a missing privacy description for a permission, or a payment flow that bypasses the store's in-app purchase rules. When it happens, the review note tells you the exact guideline number, so you fix that one thing, bump the build number, and resubmit — never argue in the first reply, and never resubmit the same binary hoping for a different reviewer. The real fix is prevention: run the same checks in CI, like a launch test on a clean install and a permissions audit, so the rejection happens on your runner, not Apple's. My line: the review note names the exact guideline — fix that one thing, bump the build, resubmit — and prevent the next one in CI, because a rejection is a check I should have run myself."

**Key Point:** "The review note names the exact guideline — fix that one thing, bump the build, resubmit — and prevent the next one in CI, because a rejection is a check I should have run myself."

---

## Monitoring & Versioning in Production

### Q11: How do you monitor a mobile release once it's live?

**How to Answer:**

"I'd say I watch three things, and crash rate is the first. A crash reporter like Crashlytics or Sentry groups crashes by stack trace and version, so I can see within an hour whether the new release crashes more than the last one. Second is ANRs and hangs on Android and watchdog terminations on iOS — the app didn't crash, it just froze, and users delete frozen apps. Third is adoption and performance — what percentage of users are on the new version, and whether cold start or API latency got worse. The release decision at each rollout step is just these three numbers: crashes, freezes, and adoption, compared against the previous version. My line: crashes by version, freezes and ANRs, then adoption and cold start — if the new release is worse than the old one on any of the three, the rollout halts and the fix ships first."

**Key Point:** "Crashes by version, freezes and ANRs, then adoption and cold start — if the new release is worse than the old one on any of the three, the rollout halts and the fix ships first."

---

### Q12: Why can't you hide API keys and secrets in a mobile app?

**How to Answer:**

"I'd say because the binary ships to the user's phone, and anything in the binary is public. Anyone can download the app, unzip it, and run strings on it — an API key, a secret, or a signing credential baked into the code is readable in minutes. So secrets never go in the app: the app talks to my backend, and the backend holds the keys. For the keys the app genuinely needs, like a maps key, I restrict it by bundle ID and API, and I rotate it knowing it can leak. The same logic applies to feature flags and config — the app can read them, but it must never trust them for security. My line: the binary ships to the user's phone, so anything in it is public — secrets live on the backend, the app only gets a restricted key, and nothing in the app is ever trusted for security."

**Key Point:** "The binary ships to the user's phone, so anything in it is public — secrets live on the backend, the app only gets a restricted key, and nothing in the app is ever trusted for security."

---

### Q13: How do you version mobile apps, and how do you force users to update?

**How to Answer:**

"I'd say mobile versioning has two numbers, and they do different jobs. The marketing version — 2.4.0 — is what users see, and the build number — 214 — is what the store and CI use to tell builds apart. The rule is the build number only ever goes up, and the version only goes up on a real release, never on a rebuild. For forcing updates, you can't push one — the user controls the upgrade — so the app checks a remote config for a minimum supported version, and if the user is below it, the app shows a blocking screen with a store link. The backend also enforces it: old versions get a 426 Upgrade Required on breaking endpoints. My line: the version is what users see, the build number only ever goes up — and since I can't force an upgrade, the app blocks on a minimum version and the API returns 426 for anything older."

```bash
# Bump the build number in CI; the version only changes on a real release.
# iOS: agvtool new-version -all $BUILD_NUMBER
# Android: versionCode in build.gradle, from the same CI counter.
```

**Key Point:** "The version is what users see, the build number only ever goes up — and since I can't force an upgrade, the app blocks on a minimum version and the API returns 426 for anything older."

---

### Q14: Design walkthrough — ship a payments app update to 2 million users safely

**How to Answer:**

"I'd say I start from the one thing I can't undo: once a user upgrades, I can't roll them back. So the release is layered. First, the backend ships first and stays backwards compatible — the old app keeps working, and the new endpoints are versioned. Second, the app build goes through the full pipeline — unit tests, UI tests on a device farm, internal testers on TestFlight and the internal track for two days. Third, the store review, then a staged rollout: 1% for a day while I watch crash rate and payment success rate against the previous version, then 5%, then 20%, then 100% over a week. Fourth, the risky feature — say a new checkout flow — ships behind a remote flag, off by default, and I enable it for 5% of the new version's users, so I can kill it instantly without a store release. And the kill switch is the whole point: the store takes days, a flag takes seconds. My line: backend first and backwards compatible, device-farm tests, internal testers, store review, then 1% to 100% over a week with crashes and payment success watched at every step — and the new feature behind a flag, because the store takes days and a flag takes seconds."

**Key Point:** "Backend first and backwards compatible, device-farm tests, internal testers, store review, then 1% to 100% over a week with crashes and payment success watched at every step — and the new feature behind a flag, because the store takes days and a flag takes seconds."
