## Unreleased

- Update Android Core to 2.7.0 and the Android adapter examples to BOM
  2026.12.01. Android Core 2.6.0 was never published, so this is the next
  version after 2.5.1.
- Android: **apps that use `admixer-admanager` must update it to 2.2.2 (BOM
  2026.12.01) together with this plugin.** With 2.2.1 or earlier and Core
  2.7.0, a Google Ad Manager custom native tap sends two click logs. With
  2.2.2 it reports one click.
- Android: a click log is now sent for every click, not only the first click
  on an ad. Click counts can go up. A tap on the "more" button of a native
  video reports `clicked` on every tap, and the button appears only when the
  ad has a landing page.
- Android: a banner or native impression is confirmed once, by 50% visibility
  or the ad network's impression signal, whichever comes first. The shown
  event and the next refresh follow that moment. Impression and request counts
  can go up. Naver Ad Manager banners use the NAM impression signal from
  `admixer-naveradmanager` 2.2.2.
- Android: while a banner, native ad, or inline video refreshes, events from
  the ad still on screen are no longer reported as events of the ad being
  loaded.
- Update iOS Mediation to 2.7.0 and iOS Core to 1.6.1 for Swift Package
  Manager. The iOS SDK is published only through Swift Package Manager from
  Mediation 2.7.0, so CocoaPods hosts stay on Mediation 2.6.1, the last
  CocoaPods version, with Core pinned at 1.5.1. Use Swift Package Manager to
  get the changes below.
- Deprecation: CocoaPods support will be removed in 0.2.0. Hosts that build
  with CocoaPods should move to Swift Package Manager
  (`flutter config --enable-swift-package-manager`) and replace the nap mx
  adapter pods with the matching Swift packages. Follow the "SPM으로 전환하기"
  steps in the [iOS guide](https://napmx.github.io/#/ios/native/getting-started):
  the Swift packages can need newer versions than the pods (AdFit needs iOS 15,
  Naver Ad Manager needs NAMSDK 8.20.0 or later).
- iOS (SPM): a click log is now sent for every click, not only the first click
  on an ad. Click counts can go up.
- iOS (SPM): a house interstitial click is no longer reported as a click of
  the network that failed before it.
- iOS (SPM): a stopped view no longer requests an ad from a leftover schedule.
- iOS (SPM), nap mx ads with Core 1.6.1: a web banner tap that navigates is
  reported as one click and opens outside the app; a tap outside an
  interstitial web banner is no longer a click; a web banner response without
  a creative is reported as a load failure; a tap on the "more" button of a
  native video is reported as a click; a video follows view size changes such
  as rotation.
- iOS (SPM): adapter fixes need the matching adapter packages: NAM 1.3.6
  (banner impression by 50% visibility or the SDK signal, interstitial show
  failure reported), Teads 1.1.3 (inline video `shown` at the SDK impression),
  AdFit 2.0.2 (a tap outside an interstitial is not a click).

## 0.1.11

- Update Android Core to 2.5.1 and the Android adapter examples to BOM
  2026.11.02.
- Android: Unity Ads rewarded and interstitial, Naver Ad Manager rewarded and
  interstitial, and Google Ad Manager interstitial ads now load. They used to
  fail at once with an "Activity context required" error because the plugin
  loads full-screen ads with the application context. To get this fix, update
  your app's adapters to BOM 2026.11.02 (`admixer-unity` 2.1.1,
  `admixer-naveradmanager` 2.2.1, `admixer-admanager` 2.2.1).
- Android: a Naver Ad Manager native carousel slot tap now reports one click
  instead of two.
- Android: a native video taller than a fixed media area is letterboxed
  instead of stretched.

## 0.1.10

- Update iOS Mediation to 2.6.1 (iOS Core stays at 1.5.1). Android behavior
  is unchanged until its SDK update.
- iOS: native ads from GAM, Pangle, NAM, and nap mx now report `shown` as soon
  as they are at least 50% visible, or earlier if the network's impression
  callback arrives first, so a missed callback no longer stops auto refresh.
- iOS: banner and native auto refresh no longer replaces an ad that was
  attached hidden or off screen before its impression.
- iOS: when a displayed banner or native ad fails (for example a render
  failure), the SDK removes it and immediately loads a new one, so the view
  may be briefly empty.

## 0.1.9

- Update Android Core to 2.5.0 and the Android adapter examples to BOM
  2026.11.01. A rewarded video served by nap mx now plays to the end before
  its close button appears, and the reward arrives on completion.
- Android: Core 2.5.0 changes the native error code values (no-fill `-20`,
  timeout `-22`, invalid ad unit `-1`, show failure `-23`). `isNoFill` and
  `isTimeout` read the codes per platform, so an Android invalid ad unit is not
  reported as no-fill. Apps that store or compare `nativeCode` numbers must use
  the new values.

## 0.1.8

- iOS: report plugin-raised load failures (an SDK result without an ad, an
  unsupported format) without a native code, so `isNoFill` is no longer set
  for them.
- iOS: reject a non-empty `testDeviceIds` with `test_mode_unsupported` and a
  non-empty `usPrivacyString` with `unsupported_privacy` instead of silently
  ignoring them; the iOS SDK has neither API. Document that iOS ignores
  `muted` and has only a debug log switch.
- Android and iOS: release a full-screen ad as soon as it fails to show before
  reaching the screen, instead of holding it until the app disposes the
  controller. A failure after presentation still waits for the close callback.
- Update iOS Mediation to 2.6.0 and iOS Core to 1.5.1 (Mediation 2.6.0 needs
  Core 1.4.1 or later). Banner and native `shown` now arrive when the ad is at
  least 50% visible, and an nap mx inline video reports `shown` when playback
  actually starts.
- Report `showFailed` for inline views: the iOS SDK's new inline video show
  failure callback and the Android SDK's inline show failure callback were
  previously dropped.

## 0.1.7

- Correct the Android and iOS plugin version returned by `getSdkInfo` to match
  the package version, and check native/CocoaPods release metadata in tests.
- Refresh the example lockfile and Android test dependencies (Mockito 5.24.0,
  Mockito-Kotlin 6.4.0).
- Keep the CocoaPods privacy manifest in its resource bundle instead of treating
  it as a source file, and fix public guide links to use the Docsify route.

## 0.1.6

- Update Android Core to 2.4.0 and iOS Mediation to 2.5.1; keep iOS Core at
  1.3.0 and align its CocoaPods pin with Swift Package Manager.
- Remove the direct Google Advertising ID 18.2.0 dependency so the Android
  core's API 21-compatible 18.0.0 dependency is used. API 23+ hosts can select
  18.3.0, which fixes the Java Duration crash on older Android versions.
- Update the Android adapter examples to BOM 2026.10.04.

## 0.1.5

- Start inline auto-load after controller event subscriptions are ready.
- Ignore cancelled inline loads and release late iOS ad responses.
- Preserve disposed full-screen state, reject reuse after show, and prevent
  delayed or duplicate load callbacks from disrupting the active ad.
- Add Android, iOS, and Dart regression coverage for placement lists and callbacks.
- Report `not_initialized` through `loadFailed` instead of throwing from
  `NapMxAdView.build` when auto-load runs before initialization.
- Skip auto-load when `onViewCreated` already calls `load()`, and keep a
  full-screen ad retryable after a `no_activity`/`no_view_controller` show
  rejection.
- Make repeated `dispose()` calls complete after a native dispose failure.

## 0.1.4

- Add `additionalAdUnitIds: List<String>` for multiple placements of any format,
  preserving the existing `adUnitIds` map and default-ID lookup. List-only
  initialization is supported.
- Forward combined, deduplicated IDs to Android and iOS initialization;
  include additional placements in Dart initialization equivalence checks.
- Fix iOS validation rejecting duplicate IDs registered across formats.
- Update the Korean README, publisher integration guide, sample documentation,
  and API comments with registration, explicit placement selection, and
  reinitialization constraints.

## 0.1.3

- Fix Android Kotlin compilation on AGP 8 and AGP 9 hosts with built-in
  Kotlin disabled. Use the host's AGP/Kotlin plugin versions instead of pinning
  a separate buildscript classpath; retain AGP 9 built-in Kotlin support.
- Move the example to AGP 8.10.1 / Kotlin 2.2.10 / Gradle 8.11.1.
- Add Android unit tests covering the 0.1.2 ad lifecycle fixes: host
  Activity lifecycle observation and its scoping to the attached Activity, the
  ad view registry, the banner listener being held in a field, and exactly-once
  reward delivery that survives the ad closing first. CI now runs them.
- Extract the reward gate and the host lifecycle contract behind internal seams
  so the above can be tested without a device. No behaviour change.

## 0.1.2

- Keep a closed full-screen ad alive briefly so a reward the network reports
  after the close callback still reaches the app, and stop gating reward
  delivery on teardown state. Reward delivery stays exactly-once.
- Hold the Android inline ad listener in a field. `AMMBannerView` keeps it in a
  `WeakReference`, so the previous request-scoped listener could be collected
  and the banner would silently stop reporting events.
- Forward the host Activity's `onResume`/`onPause` to Android banner, native,
  and inline-video views, which the native SDK requires.
- Document that `customParams` reach iOS on the rewarded format, correcting the
  previous claim that iOS ignores them.
- Document the `play-services-ads` 25.2.0 ceiling required by the Android SDK.

## 0.1.1

- Add a commented, publisher-oriented Android and iOS integration guide.
- Clarify platform-specific initialization, privacy, lifecycle, event, error, and reward handling.
- Normalize PlatformView channel failures to `NapMxError` and preserve no-fill/timeout flags.

## 0.1.0

- Add typed initialization, privacy, event, error, and request APIs.
- Add native banner, native-ad, and inline-video PlatformViews.
- Add interstitial, outstream-video, and rewarded controllers.
- Add Android SDK 2.3.0 and iOS SDK 2.5.0 integrations.
- Add a Material 3 example, tests, CI, and public integration guide.
