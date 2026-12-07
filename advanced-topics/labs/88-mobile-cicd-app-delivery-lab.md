# Mobile CI/CD & App Delivery — Hands-On Lab

Nine drills that turn mobile CI/CD answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need a sample app to work on — any small Flutter, React Native, or native app works, or create one:

```bash
# A tiny Flutter app is the fastest way to get a real mobile pipeline.
flutter create mobile-lab
cd mobile-lab
flutter test   # confirm the starter tests pass before you touch CI
```

---

## Exercise 1: Build a PR pipeline that lints, tests, and builds

**Goal:** Get a green pipeline on every pull request — the foundation everything else hangs off.

**Steps:**

```bash
mkdir -p .github/workflows
cat > .github/workflows/pr.yml <<'EOF'
name: PR checks
on: [pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: {flutter-version: '3.24.0'}
      - run: flutter analyze
      - run: flutter test
      - run: flutter build apk --debug
EOF
git add .github/workflows/pr.yml && git commit -m "Add mobile PR pipeline"
git push
```

**Expected output:** The workflow runs on the PR — `flutter analyze` passes, tests pass, and a debug APK is built. A failing test turns the PR red before anyone reviews it.

**Why it matters:** This is Q2 made concrete — lint and tests on every PR is the first gate, and if the pipeline is slow or flaky here, nobody trusts the later gates.

---

## Exercise 2: Make the same commit build three environments

**Goal:** Prove one codebase builds dev, staging, and prod from config alone.

**Steps:**

```bash
# Android: add product flavors to android/app/build.gradle
# flavorDimensions "env"
# productFlavors {
#   dev     { dimension "env"; applicationIdSuffix ".dev";  versionNameSuffix "-dev" }
#   staging { dimension "env"; applicationIdSuffix ".stg";  versionNameSuffix "-stg" }
#   prod    { dimension "env" }
# }
./gradlew assembleDevDebug assembleStagingDebug assembleProdDebug
ls app/build/outputs/apk/dev/debug/ app/build/outputs/apk/prod/debug/
```

**Expected output:** Three APKs, each with its own application ID — `com.example.app.dev`, `.stg`, and the plain prod ID. All three install side by side on one phone.

**Why it matters:** This is Q6 made concrete — variants, not code changes, decide the environment, and the pipeline injects the config.

---

## Exercise 3: Sign a release build from CI secrets

**Goal:** Sign a release bundle without the keystore ever touching the repo.

**Steps:**

```bash
# 1. Create the keystore once, locally — never commit it.
keytool -genkey -v -keystore upload-keystore.jks -alias upload \
  -keyalg RSA -keysize 2048 -validity 10000
# 2. Base64 it into a CI secret (GitHub: Settings > Secrets > Actions).
base64 -w 0 upload-keystore.jks   # paste the output as ANDROID_KEYSTORE_B64
# 3. In CI, decode it and sign:
# echo "$ANDROID_KEYSTORE_B64" | base64 -d > upload-keystore.jks
# ./gradlew bundleRelease -Pandroid.injected.signing.store.file=upload-keystore.jks \
#   -Pandroid.injected.signing.store.password=$STORE_PASSWORD \
#   -Pandroid.injected.signing.key.alias=upload \
#   -Pandroid.injected.signing.key.password=$KEY_PASSWORD
```

**Expected output:** A signed `.aab` in `app/build/outputs/bundle/prodRelease/`. `git status` shows no keystore file — the repo stays clean.

**Why it matters:** This is Q5 made concrete — the keystore lives in CI secrets, and losing it is a days-long key-reset, so the pipeline is where signing belongs.

---

## Exercise 4: Cut build time with caching — measure it

**Goal:** See the build-time difference caching makes, in minutes, not theory.

**Steps:**

```bash
# Add Gradle caching to the workflow, then time two identical runs:
# - uses: actions/cache@v4
#   with:
#     path: |
#       ~/.gradle/caches
#       ~/.gradle/wrapper
#     key: gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
# Run 1 (cold cache): note the build minutes. Run 2 (warm cache): note them again.
# Compare the two run durations in the Actions tab.
```

**Expected output:** The warm-cache build is minutes faster than the cold one. The cache key changes only when a Gradle file changes, so a normal PR reuses it.

**Why it matters:** This is Q3 made concrete — caching is the cheapest build-time win, and the numbers from your own two runs are the interview answer.

---

## Exercise 5: Run UI tests on a device farm matrix

**Goal:** Catch a device-specific bug that an emulator would miss.

**Steps:**

```bash
# Firebase Test Lab: run the instrumentation suite on 3 real device models.
gcloud firebase test android run \
  --type instrumentation \
  --app app/build/outputs/apk/prod/debug/app-prod-debug.apk \
  --test app/build/outputs/apk/androidTest/prod/debug/app-prod-debug-androidTest.apk \
  --device model=Pixel7,version=34 \
  --device model=redfin,version=30 \
  --device model=panther,version=33
# Read the per-device results in the Firebase console.
```

**Expected output:** Results per device — a layout or timing failure that passes on one model and fails on another. That split is exactly why the farm exists.

**Why it matters:** This is Q7 made concrete — emulators catch logic bugs, real hardware catches the rest, and the matrix is the proof.

---

## Exercise 6: Ship a build to internal testers

**Goal:** Get a build onto a tester's phone without touching the store.

**Steps:**

```bash
# Android internal track via fastlane:
bundle exec fastlane supply --aab app-prod-release.aab --track internal
# iOS TestFlight via fastlane:
bundle exec fastlane pilot upload --ipa MyApp.ipa --skip_waiting_for_build_processing
# Add yourself as an internal tester and install the build from the link.
```

**Expected output:** The build appears in Play Console's internal track (or TestFlight) within minutes, and a tester installs it from a link — no store review involved.

**Why it matters:** This is Q8 made concrete — internal testers find the bugs that cost a rebuild, not a review cycle.

---

## Exercise 7: Simulate a staged rollout and a halt

**Goal:** Practice the rollout decision with real numbers, before a real release.

**Steps:**

```bash
# 1. Release the build to the internal track, then promote to production at 1%:
bundle exec fastlane supply --aab app-prod-release.aab --track production --rollout 0.01
# 2. In Crashlytics, compare the crash-free rate of the new version vs the old one.
# 3. Pretend the crash rate spiked: halt the rollout.
bundle exec fastlane supply --aab app-prod-release.aab --track production --rollout 0.01 --halt
# (In the console: Release > Production > Halt rollout.)
```

**Expected output:** The rollout sits at 1% — the 1% who got it keep it, nobody new gets it. The halt takes effect in minutes, not days.

**Why it matters:** This is Q9 made concrete — halting is the only safety net once the build is in the store, and you practice it before you need it.

---

## Exercise 8: Find a secret hidden in an app binary

**Goal:** Prove to yourself why secrets never go in the app.

**Steps:**

```bash
# Build a release APK, then treat it like an attacker would:
unzip -o app-prod-release.apk -d extracted-apk
grep -r "api_key\|AKIA\|sk-" extracted-apk/ | head
strings extracted-apk/lib/arm64-v8a/*.so | grep -i "key" | head
# Now move the key to the backend and rebuild — the same grep finds nothing.
```

**Expected output:** Any key baked into the code or native library shows up in plain text. After moving it server-side, the binary is clean.

**Why it matters:** This is Q12 made concrete — the binary ships to the user's phone, so anything in it is public, and this grep is the proof you quote in interviews.

---

## Exercise 9: Add a forced-update gate and test it

**Goal:** Ship an app that can block old versions when the API changes.

**Steps:**

```bash
# 1. Add a /app-config endpoint to a tiny backend returning {"minVersion": "2.4.0"}.
# 2. On app start, compare the running version against minVersion.
#    If below it, show a blocking screen with a store link.
# 3. Test it: set minVersion above your installed version, launch the app,
#    and confirm the blocking screen appears. Lower it again and confirm
#    the app opens normally.
```

**Expected output:** With the minimum above the installed version, the app blocks with a store link. With it below, the app opens normally — no rebuild, just a config change.

**Why it matters:** This is Q13 made concrete — you can't push an upgrade, so the minimum-version check is how old clients get retired safely.
