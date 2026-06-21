---
name: system-compatibility
description: Assess and migrate Android apps for platform release compatibility,
  including behavior changes that affect all apps, targetSdk-gated changes, SDK
  setup, compatibility toggles, restricted non-SDK API use, permissions, privacy,
  security, media, connectivity, and release readiness. Use this skill when asked
  to evaluate Android OS version compatibility, prepare for a new Android release,
  upgrade targetSdk or compileSdk, or assess Android 17/API 37 compatibility.
license: Complete terms in LICENSE.txt
metadata:
  author: qkmaosjtu
  last-updated: '2026-06-21'
  keywords:
  - android
  - compatibility
  - targetSdk
  - compileSdk
  - Android 17
  - API 37
  - behavior changes
---

## Workflow

Use this skill to produce an evidence-backed compatibility assessment before
changing an Android app for a platform release.

### Step 1: Establish the current baseline

Inspect the project before recommending changes:

- `compileSdk`, `targetSdk`, `minSdk`, AGP, Gradle, Kotlin, JDK, NDK, and Android Studio requirements.
- App modules, dynamic features, native code, WebView, background services, alarms, notifications, media, Bluetooth, SMS, contacts, local network, authentication, and embedded SDKs.
- Manifest declarations for permissions, components, exported components, foreground service types, cleartext traffic, URI sharing, orientation, resizability, and feature filters.
- Existing unit, integration, instrumented, screenshot, and end-to-end test coverage.

Do not assume a `targetSdk` upgrade is required for basic runtime
compatibility. Distinguish:

- Compatibility on the new OS while keeping the current target.
- Full release support after raising `compileSdk` and `targetSdk`.

### Step 2: Select the release pack

- For Android 17/API 37, read
  [references/android-17-compatibility.md](references/android-17-compatibility.md).
- For other Android releases, fetch the current official Android Developers
  release, migration, setup, behavior changes, and compatibility framework
  documentation before making recommendations.

### Step 3: Build an impact matrix

For every relevant behavior change, record:

- Change name and source.
- Whether it affects all apps or only apps targeting the new API level.
- Project evidence: code paths, manifest entries, dependencies, SDKs, logs, or tests.
- User-visible risk: crash, silent failure, privacy prompt, degraded UX, Play rejection, or performance regression.
- Required remediation and owner.
- Verification command, device/emulator, and pass/fail status.

### Step 4: Test in two phases

1. Install the current app on the new Android release without changing
   `targetSdk`. Run smoke, regression, privacy, media, connectivity, background,
   and critical business flows.
2. Raise `compileSdk` and then `targetSdk` only when the team is ready to test
   target-gated behavior. Use compatibility toggles for debuggable builds when
   available so individual behavior changes can be isolated.

Watch logcat for restricted non-SDK API warnings and use StrictMode detection
when the release documentation recommends it.

### Step 5: Change only what is necessary

Keep release compatibility changes narrow. Do not refactor unrelated code while
fixing compatibility issues. Update dependencies only when required by the SDK,
behavior change, embedded SDK compatibility, or failing verification.

### Step 6: Report readiness

Produce a Markdown report with:

- Current SDK/tooling baseline.
- All-app compatibility risks.
- TargetSdk upgrade risks.
- Required code, manifest, dependency, and test changes.
- Commands and devices used for verification.
- Known blockers, untested areas, and recommended rollout sequence.
