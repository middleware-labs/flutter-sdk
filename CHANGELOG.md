# Changelog

All notable changes to the Middleware Flutter SDK (`middleware_flutter_opentelemetry`) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Maintaining this file:
- Every PR that changes SDK behavior adds a bullet under [Unreleased], in the
  right category (Added, Changed, Deprecated, Removed, Fixed, Security).
  Write it for app developers: what changes for them, not how it was done.
- To release: python3 scripts/changelog.py release <version>
  (moves [Unreleased] into a dated section; CI fails while the pubspec.yaml
  version has no section, and pub.dev shows this file as the release notes).
-->

## [Unreleased]

### Changed

- iOS now requires `MiddlewareRum` 2.3.3 or a newer 2.x version, which no
  longer pulls in the unused `Reachability` pod. Run
  `pod update MiddlewareRum` in `ios/`.

### Fixed

- Bumped Android `io.github.middleware-labs:android-sdk` 3.2.2 → 3.2.3.
  Android crashes now report the thrown exception's class in `exception.type`
  and `error.type` (before, every crash reported the SDK's internal wrapper
  class), and a crash whose exception has no message is reported and reaches
  the app's previous crash handler.

## [2.2.3] - 2026-11-03

- iOS now requires `MiddlewareRum` 2.3.1 or a newer 2.x version. Add the Middleware
  specs repo as a source in `ios/Podfile`, as described in the README, then run
  `pod update MiddlewareRum` in `ios/`. Plain `pod install` fails against a
  `Podfile.lock` that pins an older version, with an error that wrongly mentions the
  deployment target. Until 2.3.1 is on CocoaPods trunk, it can't be found without
  that source.
- iOS: a hot restart no longer doubles native `slowRenders` and `frozenRenders`
  spans, or starts native instrumentation again. Native settings now apply once per
  process, so relaunch the app to change them.
- iOS: a native frame now has to miss a vsync to count as slow, and native spans
  report the screen that was showing when the frame was slow. Slow-render totals may
  drop after upgrading.

## [2.2.2] - 2026-10-28

- Bumped Android `io.github.middleware-labs:android-sdk` to 3.2.2 (was
  3.2.0). Every Android launch used to produce a second session next to the
  real one, holding only a native `AppStart` and a `Paused` when the app was
  backgrounded, with no replay. 3.2.2 no longer installs otel-android's
  activity lifecycle instrumentation when the plugin disables lifecycle
  monitoring, so that session is gone.

## [2.2.1] - 2026-10-21

- Dialogs, bottom sheets and popup menus (any `PopupRoute`) no longer count as
  screen changes. They used to emit a `screen_view` named `unknown` and move
  `screen.name` to `unknown` for taps and the session replay, so the RUM
  pathway showed a `Home → unknown → Home` detour for every dialog. The screen
  underneath now stays current. Unnamed full-screen routes still report
  `unknown`: give them a `RouteSettings(name:)` to see them by name.

## [2.2.0] - 2026-10-13

- Requires the native SDKs with the same capture options: Android
  `io.github.middleware-labs:android-sdk` 3.2.0 (was 3.1.8) and iOS
  `MiddlewareRum` 2.3.0 (was 2.2.6).
- Opt-in header and response-body capture on network spans, split like the
  Middleware browser SDK: `FlutterOTel.initialize(captureNetworkHeaders:,
  captureResponseBodies:, ignoreHeaders:)`, all off by default.
  - `captureNetworkHeaders` records request and response headers as
    `http.request.header.<name>` / `http.response.header.<name>` (lowercase,
    `-` → `_`, `x-access-token` masked as `********`, `ignoreHeaders` skipped).
  - `captureResponseBodies` records `http.response.body` for
    `application/json`, `*+json` and `text/plain` responses.
  - Android/iOS/desktop: the automatic `dart:io` instrumentation now honours
    both. Response bodies are teed off the stream the app reads (first 64
    KiB, UTF-8) without changing what the app receives. With
    `captureNetworkHeaders` every header is recorded unless
    `HttpInstrumentationConfig.capturedHeaders` was changed from its default;
    the config's existing `captureRequestHeaders` / `captureResponseHeaders`
    keep working as before. Captured header keys now use `_` instead of `-`
    (`http.request.header.content_type`), matching the browser SDK, and the
    SDK's own trace headers are no longer recorded as request headers.
  - Web: `WebInstrumentationOptions` gains `captureNetworkHeaders` and
    `captureResponseBodies` (they default to the `initialize` values).
    `advanceNetworkCapture` is deprecated; when the new flags are unset it
    turns both on, as before. `Server-Timing` trace links are read only with
    header capture on. `text/x-component` bodies are no longer captured, and
    the `x-access-token` mask is now `********`.
  - Request bodies are no longer captured (`http.request.body` was recorded
    by the web fetch/XHR instrumentation under `advanceNetworkCapture`).
  - Android/iOS: the same three options are passed to the native SDKs, so
    requests they trace themselves (iOS `URLSession` traffic from native
    plugins; Android requests made through Middleware's OkHttp call factory)
    follow them too.

## [2.1.3] - 2026-10-05

Covers 2.1.1 (2026-10-01), 2.1.2 (2026-10-02) and 2.1.3, published in quick
succession.

- HTTP requests are traced automatically on Android, iOS and desktop. Before
  this, only clients wrapped with `instrument()` / `addOTelInstrumentation()`
  produced network spans, so a plain `Dio()` or `http.get()` was invisible.
  `initialize` now installs an `HttpOverrides` that wraps every `dart:io`
  `HttpClient` (`package:http`, `dio`, `NetworkImage`, ...): each request gets
  `OTelHttpClient`'s span (`{METHOD} {host}{path}`, `event.type=xhr`, status,
  sizes, errors) from connection open to the last body byte, plus `traceparent`
  / `b3` headers. Requests a manual wrapper already traces are skipped, so they
  are still recorded once. An app's own `HttpOverrides`, if installed before
  `initialize`, is kept and chained. Configure with
  `networkInstrumentationConfig` (`HttpInstrumentationConfig`); turn off with
  `enableAutomaticNetworkInstrumentation: false`.
- Flutter web browser instrumentation, matching the Middleware browser SDK:
  document load and resource timings, `fetch` / `XMLHttpRequest` spans with
  trace-header propagation, Core Web Vitals (LCP, FCP, CLS, INP, TTFB), long
  tasks, page views / page leave, JS errors and console capture, WebSocket
  spans, rage clicks, tap-to-request attribution, and bot-traffic blocking.
  Configure with `FlutterOTel.initialize(webInstrumentation: ...)`; on by
  default on the web, no effect on other platforms.
- Everything is on by default, so `initialize` with an endpoint and account
  key is the whole setup:
  - `autoCaptureErrors` now defaults to `true`. `reportError` records an error
    object once even when both the SDK handler and an app handler (chained)
    report it.
  - `enableAutomaticUserInteractions` now defaults to `true`.
  - `WebInstrumentationOptions.websocket` now defaults to `true`.
  - The Dart session recorder (web, desktop) starts by itself after the first
    frame, and captures the whole root view when the app has no
    `RepaintBoundary(key: FlutterOTel.repaintBoundaryKey)`. Calling
    `startSessionRecording()` or wrapping the app is no longer needed;
    `stopSessionRecording()` before the first frame keeps it off.
- Taps now appear on the RUM heatmap. Bifrost shows Flutter apps (web
  included) with the mobile heatmap, which reads `event.type=tap` spans with
  `screen.name`; Flutter sent `click` and no screen name, so no tap ever
  showed. Auto-captured taps now carry the native SDKs' tap shape on every
  platform (`event.type=tap`, `component=ui`, `screen.name`, logical-pixel
  coordinates and viewport, `target.class` / `target.text`) and a
  `target_xpath` unique per control (widget position path + string key),
  since the heatmap draws one point per xpath. Span names are
  `tap on 'Label'`. Rage clicks are detected on every platform.
- Routes without `settings.name` (common with GoRouter pages) are named after
  the router location (or web page path) instead of the Navigator's
  `toString()`, which is minified in release web builds
  (`Widget-[<optimized out>…]`) and named replay and heatmap screens.
- `enableMetrics` now defaults to `false`: the Flutter metrics exporter,
  reader and collectors are only created when you opt in.
- Session replay on web and desktop uses the native SDKs' standard quality:
  JPEG quality 50 (was 10), a 640 px short edge (was 320) captured at up to
  the device pixel ratio instead of 1x logical pixels, one frame a second
  (was two). Replays were visibly blurry.
- On the web the `os` resource attribute is the real OS (`Mac OS`,
  `Windows`, ...), as the browser SDK reports it, instead of `web`.
- Fixed a feedback loop on the web: Dart `print` / `debugPrint` writes to
  `console.log`, so console capture recorded the SDK's own diagnostics (e.g.
  `OTelLog.spanLogFunction = debugPrint` dumping every exported span) as new
  spans and logs, which the next export printed again, continuously. Dart
  output now goes to the original `console.log` through the `dartPrint` hook
  every web compiler honours, so only JavaScript console calls are captured.
- Performance:
  - Tap handling no longer walks the whole widget tree on every pointer down
    and up (quadratic in release builds). Targets are found with a pruned
    lookup along the path under the pointer, and swipe detection runs only
    when a pan actually happens.
  - Tapped controls are matched by type, so detection and `target_element`
    work in release web builds, where class names are minified.
  - The Dart recorder skips capture, GPU readback and JPEG encoding when
    Flutter rendered no frame since the last capture.
  - Per-frame recorder diagnostics print only with `OTelLog` debug logging.
  - `flutter run` debug artifacts (`*.dart.lib.js`, `dart_sdk.js`, dwds) are
    not reported as resources.
- Fixed `UISpan.end` ignoring `endTime` and `spanStatus`: spans ended with an
  explicit end time (`recordUserInteraction` with a `responseTime`,
  `recordPerformanceMetric`, navigation durations) were recorded as ending
  when `end` was called.
- Fixed `UITracer.createSpan` throwing a cast error.
- `UITracer.recordUserInteraction` now returns the recorded span.

## [2.1.0] - 2026-09-24

- Fixed web session replay: web sessions had no playable recording. The Dart
  recorder (web and desktop) still uploaded JPEG tarballs to `/v1/rum`, which
  the backend turns into a video event that the Middleware session player
  ignores. It now emits the same rrweb stream as the native SDKs and the
  browser SDK (`rum_event` metrics to `/v1/metrics`): a full snapshot per
  session / viewport size / return to foreground, an image mutation per
  changed frame (identical frames are skipped), taps, and route names on the
  replay timeline.
- Deprecated `RecordingOptions.archiveChunkSize`, `staleArchiveMaxAge`,
  `staleScreenshotMaxAge` and `uploadStaleFilesOnStart`; they have no effect.
- Removed the unused `archive` and `path_provider` dependencies.

## [2.0.2] - 2026-09-23

- Fixed Android session replay: Android sessions recorded nothing. Two causes:
  - Flutter draws its UI into a `SurfaceView`, which the native recorder
    neither captured nor noticed changing, so it gave up after the first
    frame. Fixed in the native SDK; bumped to
    `io.github.middleware-labs:android-sdk:3.1.6`.
  - The native SDK was initialized with the `Application` context after
    `FlutterActivity` had already resumed, so the recorder had no activity to
    capture until the app was backgrounded and reopened. The plugin is now
    `ActivityAware` and initializes the native SDK with the attached activity.
- No more extra one-span "Anonymous" session per app launch on Android (the
  native SDK's `record init` sampling probe, fixed in android-sdk 3.1.6).

## [2.0.1] - 2026-09-23

- Bumped the native SDKs to `io.github.middleware-labs:android-sdk:3.1.5` and
  `MiddlewareRum` >= 2.2.4.

## [2.0.0] - 2026-09-23

- **Breaking:** removed the `disableSessionRecordingV3` option from
  `FlutterOTel.initialize`. On Android/iOS the native recorder is now the only
  recorder; the Dart screenshot recorder is used on web only.
- Removed the `recordingV3` resource attribute. The backend no longer reads
  it; `recording` still signals that a session has a replay.

## [1.2.0] - 2026-07-31

- `FlutterOTel.startSessionRecording()` / `stopSessionRecording()` now work on
  the **native v3** path (Android/iOS), where they were previously no-ops — they
  only drove the Dart recorder used for web and the v3 opt-out.
- Added `FlutterOTel.isSessionRecording()`.
- Recording control is sticky: it survives session rotation and sampler
  re-evaluation, and `startSessionRecording()` overrides both
  `enableSessionRecording: false` and the sampler, so a session can be recorded
  on demand for a single flow.
- The `recording` / `recordingV3` resource attributes now follow the live
  recording state instead of being frozen at init.
- Fixed `UIMeterProvider.resource` being a no-op setter, which stranded metrics
  on the init-time `session.id` and recording attributes across session
  rotations.
- Removed the unused public `FlutterOTel.isRecording` field (it was always
  `false` and never updated); use `isSessionRecording()`.
- Bumped native SDKs to `MiddlewareRum ~> 2.2` and
  `io.github.middleware-labs:android-sdk:3.1.0`, which add the underlying
  start/stop recording APIs.

## [1.1.1] - 2026-07-28

Includes 1.1.0, published the same day.

- Converted the package from a pure-Dart package to a Flutter plugin with
  native Android (`io.github.middleware-labs:android-sdk`) and iOS
  (`MiddlewareRum`) bridges.
- Session recording v3: rrweb-based native recording (`recordingV3` resource
  attribute) replaces the Dart screenshot recorder on Android/iOS; the Dart
  recorder is still used on web or when `disableSessionRecordingV3` is set.
- Native session linking: the Dart-owned session id (and rotations) now drive
  native crash reports, ANR detection, and session replay; screen names from
  the navigator observer flow into native telemetry and the replay timeline.
- Session policy: inactivity timeout is now 15 minutes (was 5); maximum
  session duration remains 4 hours — aligned across all Middleware RUM SDKs.
- New `FlutterOTel.initialize` options: `deploymentEnvironment`,
  `enableSessionRecording`, `disableSessionRecordingV3`,
  `sessionSamplingRatio`, `autoCaptureErrors`, and native `RecordingOptions`
  (frequency, quality, `maskAllTextInputs`, `maskAllImages`).
- Fixed session rotation not updating the OTLP resource: spans, logs, and
  metrics emitted after a rotation now carry the new `session.id`.
- Fixed the navigator observer reporting a stale route after GoRouter `go()`
  navigations (the removed route overwrote the pushed one), and navigation
  events now report the correct `fromRoute`.
- Fixed logs export on mobile by switching from the gRPC exporter (which
  dialed the wrong port for https endpoints) to OTLP-HTTP.
- Resource attribute parity with the native SDKs: `recordingV3`, `os`
  reported as `Android`/`iOS`, plus native-provided app version, OS version,
  and device model.

## [1.0.16] - 2026-06-23

- Previous pub.dev release (pure-Dart package).
