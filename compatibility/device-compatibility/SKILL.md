---
name: device-compatibility
description: Assess Android device and hardware compatibility across phones,
  tablets, foldables, ChromeOS, Wear OS, TV, Auto, XR, Bluetooth peripherals,
  cameras, sensors, input devices, ABIs, low-memory devices, and Play device
  filtering. Use this skill when asked whether an Android app works across
  device classes, hardware capabilities, OEM variants, connected devices, or
  form-factor-specific runtime environments.
license: Complete terms in LICENSE.txt
metadata:
  author: qkmaosjtu
  last-updated: '2026-06-21'
  keywords:
  - android
  - device compatibility
  - hardware
  - form factors
  - Play filtering
  - sensors
  - Bluetooth
---

## Workflow

Use this skill to determine which Android devices an app can safely support and
where feature fallbacks or Play filtering are required.

### Step 1: Define the supported device set

List the intended device classes and explicitly mark out-of-scope classes:

- Phones and tablets.
- Foldables and large screens.
- ChromeOS and desktop-style windowing.
- Wear OS, TV, Auto, XR, or embedded devices.
- External peripherals such as Bluetooth, USB, cameras, microphones, gamepads,
  keyboards, touchpads, styluses, hearing aids, and casting targets.

### Step 2: Inspect filtering and hard requirements

Review:

- `uses-feature` declarations and whether each feature is required or optional.
- Permissions that imply hardware access, such as camera, microphone, location,
  Bluetooth, UWB, NFC, body sensors, and local network access.
- ABI splits, NDK libraries, renderers, codecs, ML acceleration, and native
  dynamic loading.
- Play Console or bundle device targeting assumptions.
- Runtime checks using `PackageManager.hasSystemFeature`, SDK checks, permission
  checks, and graceful fallback paths.

Treat required manifest features as distribution filters. If the feature is not
essential to the whole app, make it optional and gate only the affected workflow
at runtime.

### Step 3: Audit device-sensitive code paths

Search for direct assumptions about:

- Camera count, lens facing, flash, autofocus, supported sizes, and rotation.
- Bluetooth profiles, socket behavior, pairing and re-pairing, permissions, and
  companion-device flows.
- Sensor availability, sampling rate, and background access.
- Low RAM, memory pressure, storage limits, battery saver, thermal throttling,
  and process death.
- Keyboard, touchpad, mouse, stylus, gamepad, DPAD, rotary, and accessibility
  input.
- Multiple users, work profiles, cross-profile traffic, and enterprise policy.

### Step 4: Connect platform-release risks

When the device behavior depends on a new Android release, use the
`system-compatibility` skill for release-specific behavior changes. For Android
17, include memory limits, cross-profile loopback blocking, Bluetooth
autonomous re-pairing, Bluetooth RFCOMM read-loop behavior, local network
permission, and background audio hardening in the matrix when relevant.

Use `screen-size-compatibility` for large-screen, foldable, orientation,
resizability, and aspect-ratio issues.

### Step 5: Build the test matrix

Include only devices or emulators that prove the claim:

- A baseline phone.
- A low-memory or memory-constrained configuration when memory risk exists.
- A tablet or large-screen device if the app supports large screens.
- Required specialized hardware or a documented hardware fallback.
- External input/peripheral combinations used by core flows.

Prefer real hardware for camera, Bluetooth, sensors, audio routing, and XR
validation. Emulators are acceptable for manifest filtering, installability,
basic flow testing, and screen-size coverage.

### Step 6: Report compatibility

For each device class, report: support status, required hardware, fallback
behavior, Play filtering impact, tests performed, and remaining unsupported
cases.
