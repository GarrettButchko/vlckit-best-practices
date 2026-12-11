---
name: vlckit-best-practices
description: >-
  Best practices, architecture patterns, and pitfall avoidance for integrating
  VLCKit (libVLC for Apple platforms: iOS, macOS, tvOS, watchOS, visionOS).
  Use when implementing, reviewing, or debugging VLCKit media playback,
  VLCLibrary configuration, event/threading handling, drawable/Picture-in-Picture
  setup, media parsing, thumbnailing, track selection, or SPM/CocoaPods integration.
---

# VLCKit Best Practices

Guidelines derived from the VLCKit 4.0 (`videolan/vlckit`) codebase for building reliable, performant media players on iOS, macOS, tvOS, watchOS, and visionOS.

For concrete Swift code snippets, SwiftUI + Swift 6 wrappers, and ❌/✅ anti-pattern pairs, see [API Patterns & Examples](./references/api-patterns.md).

## Decision Tree

```text
Single item vs. playlist / multi-item queue?
├─ Single item        → VLCMediaPlayer
└─ Playlist / queue   → VLCMediaListPlayer (or rootMedia for .m3u / subitems)

Event threading strategy?
├─ High-frequency updates / custom queue → Keep VLCEventsDefaultConfiguration(),
│   dispatch UI work to DispatchQueue.main.async (or @MainActor)
├─ Simple UI-driven app                → Set VLCLibrary.sharedEventsConfiguration = VLCEventsLegacyConfiguration()
└─ Dedicated serial processing         → Custom VLCEventsConfiguring conformance

Adding subtitles or secondary audio?
├─ Before play() / parse               → media.addSlave(...)
└─ While already playing               → player.addPlaybackSlave(_:type:enforce:)

Silencing audio?
├─ Temporary mute                      → player.audio.isMuted = true
└─ Extended silence (save CPU/battery) → player.deselectAllAudioTracks()
```

## Review Checklist

When reviewing or debugging VLCKit code, check in this order:

1. **Library Reuse**: Confirm `VLCLibrary.shared()` (or one shared custom `VLCLibrary`) is reused—flag `VLCMediaPlayer(options:)`, `VLCMediaListPlayer(options:)`, or repeated `VLCLibrary(options:)` calls.
2. **Event Threading**: Check `VLCLibrary.sharedEventsConfiguration`. Under the default configuration, flag any direct UI/state mutation inside `VLCMediaPlayerDelegate` or `VLCMediaDelegate` without `DispatchQueue.main.async` or `@MainActor`.
3. **Lifecycle & Teardown**: Verify `delegate = nil`, `drawable = nil`, and `stop()` on teardown, and ensure nothing assumes `play()`/`pause()`/`stop()` take effect synchronously.
4. **Pre-Playback Ordering**: Confirm `VLCMedia.addOption`/`addSlave`/`storeCookie` and `VLCMediaThumbnailer` options are set *before* `play()` or `fetchThumbnail()`.
5. **Playback Guards**: Verify `isSeekable`/`canPause` checks before seeking/pausing, `minimalTimePeriod` is not `0`, and `deselectAllAudioTracks()` is used for long-term silence.
6. **Modern 4.0 APIs**: Flag deprecated filter properties (`contrast`, `brightness`, `hue`, `saturation`, `gamma`, `adjustFilterEnabled`) in favor of `adjustFilter`.

## 1. Library & Memory Management

- **Share `VLCLibrary.shared()`**: Creating custom `VLCLibrary(options:)`, `VLCMediaPlayer(options:)`, or `VLCMediaListPlayer(options:)` allocates a separate `libvlc` instance with a **major memory impact**. Reuse `VLCLibrary.shared()` or pass one shared custom `VLCLibrary` via `init(library:)`.
- **Configure app identity & auth on `VLCLibrary`**: Set `setHumanReadableName(_:withHTTPUserAgent:)`, `setApplicationIdentifier(_:withVersion:andApplicationIconName:)`, and `addHTTPAuthToken(_:forOrigin:realm:scopes:)` on the library instance.
- **Note platform limits**: `VLCMedia.storeCookie(_:forHost:path:)` and `clearStoredCookies()` only work on iOS and tvOS (they never succeed on macOS) and must be called before `play()`.

## 2. Threading & Event Delivery (`VLCEventsConfiguration`)

- **Default event delivery is off-main-thread and synchronous**: By default (`VLCEventsDefaultConfiguration`), `VLCMediaPlayerDelegate` and `VLCMediaDelegate` callbacks fire **synchronously on libVLC's internal background threads** (`dispatchQueue == nil`, `isAsync == false`).
  - **Never** mutate UIKit/AppKit/SwiftUI state directly inside delegate callbacks without dispatching to `DispatchQueue.main.async` (or `@MainActor`).
  - **Never** block inside delegate callbacks under `VLCEventsDefaultConfiguration`, as it stalls libVLC's event thread.
- **Playback commands are asynchronous**: `play()`, `pause()`, and `stop()` dispatch asynchronously to libVLC (`stop()` calls `libvlc_media_player_stop_async`). Never assume `isPlaying` or `state == .stopped` immediately after calling them; observe `mediaPlayerStateChanged:` instead.
- **Clean teardown**: Before releasing a `VLCMediaPlayer` or `VLCMediaListPlayer`, set `delegate = nil`, clear `drawable = nil`, and call `stop()`. In XCTest `tearDown`, wait for `player.state == .stopped` before nil-ing the player.

## 3. Media, Options, & Parsing

- **Set per-media options and slaves before playback**: Call `VLCMedia.addOption(_:)`, `addOptions(_:)`, and `addSlave(_:)` **before** calling `play()` or parsing. To add subtitles or audio tracks to an already-playing item, use `VLCMediaPlayer.addPlaybackSlave(_:type:enforce:)`.
- **Reuse `VLCMediaParser`**: Use `VLCMediaParser.shared()` (or reuse a single `VLCMediaParser(library:timeout:)` instance) for performance. Queue items with `queueMedia(_:options:)` and cancel stale work with `cancelParsing(for:)` or `cancelAllParsing()`.
- **Distinguish unknown duration**: Before parsing or for live/raw streams, `media.length.value` may be `nil` or `<= 0`; treat both `nil` and `<= 0` as unknown duration.
- **`NSInputStream` media**: When using `VLCMedia(stream:)`, pass an open or unopened (never already-closed) `NSInputStream`. Non-file streams are non-seekable unless subclassed to support `NSStreamFileCurrentOffsetKey`.

## 4. Video Rendering, Drawables, & Picture-in-Picture

- **Use `drawable` appropriately**:
  - iOS / tvOS / visionOS: assign a `UIView` or a custom `VLCDrawable`.
  - macOS: assign `VLCVideoView`, `VLCVideoLayer`, `NSView`, or `VLCDrawable`.
- **Use `videoFitMode` and `adjustFilter`**:
  - Prefer `player.videoFitMode` (`VLCVideoFitMode`: `.none`, `.smaller`, `.larger`, `.width`, `.height`) over manual frame math.
  - Prefer `player.adjustFilter` (`VLCAdjustFilter`) over the deprecated direct properties (`contrast`, `brightness`, `hue`, `saturation`, `gamma`, `adjustFilterEnabled`).
- **Picture-in-Picture (iOS & macOS)**: Implement `VLCPictureInPictureDrawable`, `VLCPictureInPictureMediaControlling`, and `VLCPictureInPictureWindowControlling`. Always call `windowController.invalidatePlaybackState()` whenever playback state or media duration/time metadata changes.

## 5. Time, Seeking, Audio, & Track Selection

- **Guard seeking and pausing**: Always check `player.isSeekable` and `player.canPause` before seeking or pausing; live/non-seekable streams ignore position/time changes silently.
- **Avoid flooding time updates**: `minimalTimePeriod` defaults to `500_000` microseconds (0.5s). Do not set it to `0` unless strictly required, as it carries a major performance impact. `timeChangeUpdateInterval` defaults to `1.0s` and only takes effect when `play()` is called.
- **Use VLCKit 4.0 `VLCMediaPlayer.Track` API**:
  - Inspect `player.audioTracks`, `player.videoTracks`, `player.textTracks`.
  - Use `track.isSelected` / `track.isSelectedExclusively` or `selectTrack(at:type:)`.
  - Multiple simultaneous subtitle tracks are supported via `selectTextTracks(_:)`.
- **Disable unused audio tracks instead of only muting**: `player.audio.isMuted = true` still decodes audio; if audio is not needed for an extended period, call `player.deselectAllAudioTracks()`.

## 6. Thumbnailing (`VLCMediaThumbnailer`)

- **Configure before fetching**: Set `thumbnailWidth`, `thumbnailHeight`, `snapshotPosition` (default `0.3`) or `snapshotTime`, `hardwareDecodingEnabled`, `preciseSeek`, and `cropsToFit` **before** calling `fetchThumbnail()`. Changes after `fetchThumbnail()` are ignored.
- **Handle timeouts and cancellation**: Always implement both `mediaThumbnailer(_:didFinishThumbnail:)` and `mediaThumbnailerDidTimeOut(_:)`, and call `cancel()` when a cell/view is reused or dismissed.
- **No pre-parsing required**: `VLCMediaThumbnailer` opens and parses the media itself.

## 7. Diagnostics, Packaging, & Licensing

- **Logging**: Attach `VLCConsoleLogger` or `VLCFileLogger` to `library.loggers` with the desired log level instead of hooking raw libVLC logging APIs.
- **Packaging**: VLCKit 4.0 is distributed via Swift Package Manager (`Package.swift`, `swift-tools-version: 5.9`) as a unified dynamic XCFramework supporting iOS 15+, macOS 12+, tvOS 15+, watchOS 8+, and visionOS 1+. Static framework builds are no longer supported in 4.0.
- **LGPLv2.1 Compliance**: VLCKit is licensed under LGPLv2.1+. Apps embedding it must inform end users that VLCKit is used, grant them the rights under LGPLv2.1, and publish any modifications made to VLCKit itself.
