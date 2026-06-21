# Android 17 Compatibility Reference

Use this reference when assessing Android 17/API 37 compatibility. Official
Android Developers pages used for this pack were last checked on 2026-06-21.

## Source links

- Android 17: https://developer.android.com/about/versions/17
- Set up the Android 17 SDK: https://developer.android.com/about/versions/17/setup-sdk
- Migrate apps to Android 17: https://developer.android.com/about/versions/17/migration
- Behavior changes for all apps: https://developer.android.com/about/versions/17/behavior-changes-all
- Behavior changes for apps targeting Android 17: https://developer.android.com/about/versions/17/behavior-changes-17
- Android 17 release notes: https://developer.android.com/about/versions/17/release-notes

## Compatibility strategy

Assess Android 17 in two tracks:

1. Runtime compatibility on Android 17 with the app's current `targetSdk`.
2. Full Android 17 support after moving to `compileSdk = 37` and
   `targetSdk = 37`.

Do not force both tracks into one change. A current-target compatibility update
can usually be published without changing `compileSdk` or `targetSdk`.

## SDK and tooling prerequisites

- Use Android Studio Meerkat | 2024.3.1 or higher for Android 17 SDK work.
- Use Android Gradle Plugin 8.9.0-rc01 or higher before compiling with Android
  17 APIs.
- Use `compileSdk = 37` to access Android 17 APIs.
- Use `targetSdk = 37` only when the app is ready to opt in to Android 17
  target-gated behavior.
- Install Android SDK Platform 37 and the latest Android SDK Build-Tools 37.x.x.

## All-app behavior changes

These can affect apps running on Android 17 regardless of `targetSdk`.

### App memory limits

Risk indicators:

- Known leaks, large caches, heavy bitmaps, large ML models, WebView-heavy flows,
  or background processes.
- Crash reports or `ApplicationExitInfo` entries with `REASON_OTHER` and
  `MemoryLimiter:AnonSwap` in the description.

Assessment steps:

- Establish a memory baseline for critical flows.
- Check app-exit history on Android 17 devices.
- Use trigger-based profiling or heap dumps when memory-limit exits appear.
- Use `adb shell am memory-limiter status` on devices that support the limiter.

### SMS OTP protection

Risk indicators:

- The app reads OTP messages from `SMS_RECEIVED_ACTION` or the SMS provider.
- Authentication flows depend on direct SMS database access.

Assessment steps:

- Prefer SMS Retriever or SMS User Consent APIs.
- Test OTP flows on Android 17 before and after `targetSdk = 37`.
- Verify third-party auth SDK behavior.

### Cleartext traffic deprecation plan

Risk indicators:

- App-level `android:usesCleartextTraffic="true"`.
- HTTP domains not represented in network security config.
- `minSdk < 24`, where network security config alone is not enough.

Assessment steps:

- Move domain-specific HTTP exceptions into network security config.
- Keep `usesCleartextTraffic=true` only when required for devices below API 24.

### Implicit URI grant hardening

Risk indicators:

- `ACTION_SEND`, `ACTION_SEND_MULTIPLE`, or `ACTION_IMAGE_CAPTURE` with content
  URIs and no explicit URI grant flags.

Assessment steps:

- Enable `StrictMode.VmPolicy.Builder().detectImplicitUriPermissionGrant()` in a
  debug build when available.
- Watch logcat for messages that ask the app to set grants explicitly.
- Add `FLAG_GRANT_READ_URI_PERMISSION` and, for image capture write targets,
  `FLAG_GRANT_WRITE_URI_PERMISSION`.

### Per-app keystore limits

Risk indicators:

- Per-user, per-session, or per-device key creation without cleanup.
- Custom crypto wrappers that can create unbounded Android Keystore aliases.

Assessment steps:

- Count and lifecycle-test keystore aliases.
- Handle `KeyStoreException` for too many keys. Apps targeting Android 17 can
  receive the `ERROR_TOO_MANY_KEYS` numeric error code.

### Cross-profile loopback traffic

Risk indicators:

- Work-profile or enterprise flows that call loopback addresses across profiles.
- Local development servers, proxy components, or IPC-over-localhost patterns.

Assessment steps:

- Test personal/work profile flows on Android 17.
- Replace cross-profile loopback assumptions with supported cross-profile APIs.

### IME visibility after rotation

Risk indicators:

- Forms, chat, search, OTP, or login screens that require the soft keyboard to
  remain visible after rotation.

Assessment steps:

- Rotate during text entry on Android 17.
- If needed, set `android:windowSoftInputMode="stateAlwaysVisible"` or request
  keyboard visibility in `onCreate()` or `onConfigurationChanged()`.

### Touchpad pointer capture

Risk indicators:

- Games, remote desktop, drawing, CAD, or streaming apps that request pointer
  capture.
- Code that assumes touchpad events remain absolute during pointer capture.

Assessment steps:

- Test captured mouse and touchpad input.
- Use absolute pointer capture mode only when absolute touchpad coordinates are
  required.

### Background audio hardening

Risk indicators:

- Background audio playback, audio focus requests, volume changes, alarms,
  reminders, VoIP, navigation, companion device, or media SDKs.

Assessment steps:

- Test audio operations from foreground, background, foreground service, and
  alarm flows.
- Treat silent playback/volume failure and `AUDIOFOCUS_REQUEST_FAILED` as
  compatibility failures.
- For targetSdk 37, verify foreground-service while-in-use capability or exact
  alarm plus `USAGE_ALARM` cases where applicable.

### Bluetooth autonomous re-pairing

Risk indicators:

- Companion apps, Bluetooth peripherals, medical devices, hearing aids, audio
  accessories, or code that reacts to `ACTION_KEY_MISSING`.

Assessment steps:

- Test bond loss and recovery on real hardware.
- Handle `ACTION_PAIRING_REQUEST` with pairing context when relevant.
- Verify the app is not dependent on the old immediate key-missing broadcast
  timing.

## TargetSdk 37 behavior changes

These apply when the app targets Android 17/API 37 or higher.

### MessageQueue implementation

Risk indicators:

- Reflection on `android.os.MessageQueue` private fields or methods.
- Libraries that hook loopers, handlers, dispatch, or frame scheduling.

Assessment steps:

- Search app and SDK bytecode/source for `MessageQueue` reflection.
- Replace private API dependencies with public APIs.
- Run animation, rendering, input, and scheduling tests with target-gated
  behavior enabled.

### Static final fields are unmodifiable

Risk indicators:

- Reflection or JNI writes to `static final` fields.
- Test frameworks, mocking libraries, feature flag systems, or runtime patching.

Assessment steps:

- Search for reflective field mutation and JNI `SetStatic*Field` calls.
- Replace with dependency injection, mutable holders, build-time config, or
  supported test hooks.

### Accessibility for complex IME input

Risk indicators:

- Custom text editors, custom `InputConnection`, IMEs, CJKV input, or
  accessibility services.

Assessment steps:

- Test composition, candidate selection, committed text, and spoken feedback.
- Use the new text change metadata APIs when maintaining custom input code.

### Encrypted Client Hello

Risk indicators:

- Apps with strict network security config, custom TLS stacks, enterprise
  inspection, pinned domains, or network observability requirements.

Assessment steps:

- Confirm the network stack's ECH support and server support.
- Use `<domainEncryption>` in network security config when domain-specific ECH
  behavior must be controlled.

### Local network permission

Risk indicators:

- LAN discovery or connections for casting, smart home, printers, companion
  devices, local media servers, sockets, mDNS, SSDP, or custom UDP/TCP discovery.

Assessment steps:

- Prefer system-mediated device pickers when they fit the product flow.
- Otherwise declare and request `ACCESS_LOCAL_NETWORK` at runtime.
- Test first-run, denied, granted, and previously granted `NEARBY_DEVICES`
  states.

### Password display with physical input

Risk indicators:

- Custom password fields or custom input handling.
- Desktop, tablet, Chromebook, or external-keyboard-heavy UX.

Assessment steps:

- Test passwords with touchscreen and physical keyboard input.
- Ensure custom password widgets match the platform privacy behavior.

### Standard SMS OTP protection

Risk indicators:

- OTP parsing from ordinary SMS messages that do not use WebOTP or SMS Retriever
  formats.

Assessment steps:

- Move to SMS Retriever or SMS User Consent APIs.
- Test targetSdk 37 auth flows with normal, delayed, and exempt app states.

### Activity security

Risk indicators:

- Background activity launch flows, `IntentSender` use, notifications, bubbles,
  overlays, auth handoff, deep links, and third-party SDK launches.

Assessment steps:

- Replace legacy broad background activity start modes with granular visibility
  based modes.
- Enable relevant strict mode and lint checks.
- Verify every background-to-foreground transition is user-initiated or covered
  by an allowed path.

### Certificate Transparency by default

Risk indicators:

- Private CAs, enterprise TLS interception, regional endpoints, certificate
  pinning, or custom trust managers.

Assessment steps:

- Test production and staging endpoints under targetSdk 37.
- Add explicit network security configuration only when the app has a justified
  CT exception or domain-specific policy.

### Native dynamic code loading

Risk indicators:

- `System.load()` of native libraries copied or generated at runtime.
- Plugin, game engine, anti-cheat, hotfix, or SDK-managed native loading.

Assessment steps:

- Ensure native files loaded dynamically are read-only before loading.
- Avoid dynamic code loading where possible.
- Treat `UnsatisfiedLinkError` on Android 17 target builds as a compatibility
  failure until proven unrelated.

### Contacts Provider 2 restrictions

Risk indicators:

- Queries against `ContactsContract.Data`.
- Use of `ACCOUNT_NAME`, `ACCOUNT_TYPE`, or `ACCOUNT_TYPE_AND_DATA_SET`.
- Queries without `READ_CONTACTS`.

Assessment steps:

- Move restricted account fields to `ContactsContract.RawContacts` joined by
  `RAW_CONTACT_ID`.
- Validate SQL projection, selection, and sort order under strict checks.

### Large-screen orientation, resizability, and aspect ratio

Risk indicators:

- Reliance on `screenOrientation`, non-resizable activities, min/max aspect
  ratio, or Android 16 large-screen opt-out behavior.

Assessment steps:

- For targetSdk 37, assume restrictions are ignored on large screens
  (`sw >= 600dp`).
- Use the `screen-size-compatibility` skill for the UI audit and test matrix.

### Bluetooth RFCOMM read behavior

Risk indicators:

- Bluetooth RFCOMM loops that only exit on `IOException`.

Assessment steps:

- Treat `InputStream.read()` returning `-1` as remote close/end-of-stream.
- Test disconnects, socket close, peripheral power loss, and reconnect.

## Minimum readiness checklist

- Current app installed and smoke-tested on Android 17.
- All-app behavior changes reviewed against project evidence.
- Restricted non-SDK API usage checked through logcat and/or StrictMode.
- Embedded SDKs updated or vendor-verified for Android 17.
- `compileSdk = 37` build verified when new APIs are needed.
- `targetSdk = 37` build verified before opt-in release.
- Compatibility toggles used for target-gated changes where available.
- Report includes pass/fail evidence, untested flows, and rollout risk.
