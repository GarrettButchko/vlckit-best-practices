# VLCKit 4.0 API Patterns & Examples

## 1. Anti-Patterns vs. Recommended Patterns

### Multiple `VLCLibrary` / `libvlc` Instances

```swift
// ❌ Wrong — each player allocates a separate libvlc instance (major memory impact)
let player1 = VLCMediaPlayer(options: ["--network-caching=1500"])
let player2 = VLCMediaPlayer(options: ["--network-caching=1500"])

// ✅ Correct — share VLCLibrary.shared() (or one custom VLCLibrary) and put per-media options on VLCMedia
let player1 = VLCMediaPlayer()
let player2 = VLCMediaPlayer()
let media = VLCMedia(url: url)
media.addOptions(["network-caching": 1500])
```

### UI Mutation on Default Event Thread

```swift
// ❌ Wrong — under VLCEventsDefaultConfiguration(), delegate methods fire on libVLC background threads
func mediaPlayerTimeChanged(_ aNotification: Notification) {
    self.timeLabel.text = self.player.time.stringValue // Main-thread violation / crash
}

// ✅ Correct — dispatch UI updates to the main thread (or use VLCEventsLegacyConfiguration)
func mediaPlayerTimeChanged(_ aNotification: Notification) {
    let timeText = player.time.stringValue
    DispatchQueue.main.async { [weak self] in
        self?.timeLabel.text = timeText
    }
}
```

### Assuming `stop()` Is Synchronous

```swift
// ❌ Wrong — stop() calls libvlc_media_player_stop_async; state is not immediately .stopped
player.stop()
assert(player.state == .stopped) // Flaky / false

// ✅ Correct — clear references and observe state changes via delegate
player.delegate = nil
player.drawable = nil
player.stop()
```

### Configuring `VLCMediaThumbnailer` After `fetchThumbnail()`

```swift
// ❌ Wrong — options set after fetchThumbnail() are ignored
let thumb = VLCMediaThumbnailer(media: media, andDelegate: self)
thumb.fetchThumbnail()
thumb.thumbnailWidth = 320 // Ignored!
thumb.snapshotPosition = 0.5 // Ignored!

// ✅ Correct — configure everything before calling fetchThumbnail()
let thumb = VLCMediaThumbnailer(media: media, andDelegate: self)
thumb.thumbnailWidth = 320
thumb.thumbnailHeight = 180
thumb.snapshotPosition = 0.5
thumb.fetchThumbnail()
```

---

## 2. SwiftUI + Swift 6 (`@Observable`, `@MainActor`, `UIViewRepresentable`)

```swift
import Observation
import SwiftUI
import VLCKit

@Observable
@MainActor
final class VLCPlayerModel: NSObject, @preconcurrency VLCMediaPlayerDelegate {
    var isPlaying = false
    var currentTime = "00:00"

    @ObservationIgnored
    private let player = VLCMediaPlayer()

    override init() {
        super.init()
        player.delegate = self
    }

    func attach(to view: UIView) {
        player.drawable = view
    }

    func play(url: URL) {
        let media = VLCMedia(url: url)
        player.media = media
        player.play()
    }

    func togglePlayPause() {
        if player.isPlaying {
            player.pause()
        } else {
            player.play()
        }
    }

    func teardown() {
        player.delegate = nil
        player.drawable = nil
        player.stop()
    }

    // MARK: - VLCMediaPlayerDelegate (nonisolated because libVLC calls on background thread)

    nonisolated func mediaPlayerStateChanged(_ newState: VLCMediaPlayerState) {
        Task { @MainActor [weak self] in
            guard let self else { return }
            self.isPlaying = (newState == .playing)
        }
    }

    nonisolated func mediaPlayerTimeChanged(_ aNotification: Notification) {
        Task { @MainActor [weak self] in
            guard let self else { return }
            self.currentTime = self.player.time.stringValue
        }
    }
}

struct VLCVideoSurface: UIViewRepresentable {
    let model: VLCPlayerModel

    func makeUIView(context: Context) -> UIView {
        let view = UIView()
        view.backgroundColor = .black
        model.attach(to: view)
        return view
    }

    func updateUIView(_ uiView: UIView, context: Context) {}
}

struct VideoPlayerScreen: View {
    @State private var model = VLCPlayerModel()
    let url: URL

    var body: some View {
        VStack {
            VLCVideoSurface(model: model)
                .aspectRatio(16 / 9, contentMode: .fit)
            HStack {
                Button(model.isPlaying ? "Pause" : "Play") {
                    model.togglePlayPause()
                }
                Text(model.currentTime)
                    .monospacedDigit()
            }
        }
        .onAppear { model.play(url: url) }
        .onDisappear { model.teardown() }
    }
}
```

---

## 3. Custom `VLCEventsConfiguring` Queue

```swift
final class SerialEventsConfiguration: NSObject, VLCEventsConfiguring {
    private let queue = DispatchQueue(label: "com.example.vlckit.events")

    func dispatchQueue() -> DispatchQueue? { queue }
    func isAsync() -> Bool { true }
}

// Set once before creating players:
VLCLibrary.sharedEventsConfiguration = SerialEventsConfiguration()
```

---

## 4. Media Parsing (`VLCMediaParser`)

```swift
final class MetadataLoader: NSObject, VLCMediaParserDelegate {
    private let parser = VLCMediaParser.shared()

    override init() {
        super.init()
        parser.delegate = self
    }

    func parse(url: URL) {
        guard let media = VLCMedia(url: url) else { return }
        parser.queueMedia(media, options: [.parse, .fetchLocal])
    }

    func cancel(media: VLCMedia) {
        parser.cancelParsing(for: media)
    }

    func mediaFinishedParsing(_ media: VLCMedia, with status: VLCMediaParsedStatus) {
        guard status == .done else { return }
        let title = media.metaData.title
        let durationMs = media.length.value?.int64Value
        // Dispatch to main if updating UI
        _ = (title, durationMs)
    }
}
```

---

## 5. Thumbnailing (`VLCMediaThumbnailer`)

```swift
final class ThumbnailLoader: NSObject, VLCMediaThumbnailerDelegate {
    private var thumbnailer: VLCMediaThumbnailer?

    func generateThumbnail(for url: URL) {
        guard let media = VLCMedia(url: url) else { return }
        let thumb = VLCMediaThumbnailer(media: media, andDelegate: self)
        // Configure all options BEFORE calling fetchThumbnail()
        thumb.thumbnailWidth = 320
        thumb.thumbnailHeight = 180
        thumb.snapshotPosition = 0.25
        thumb.cropsToFit = true
        thumb.hardwareDecodingEnabled = true
        self.thumbnailer = thumb
        thumb.fetchThumbnail()
    }

    func cancel() {
        thumbnailer?.cancel()
        thumbnailer = nil
    }

    func mediaThumbnailer(_ mediaThumbnailer: VLCMediaThumbnailer, didFinishThumbnail thumbnail: CGImage) {
        DispatchQueue.main.async {
            let image = UIImage(cgImage: thumbnail)
            _ = image
        }
    }

    func mediaThumbnailerDidTimeOut(_ mediaThumbnailer: VLCMediaThumbnailer) {
        // Handle fallback / placeholder
    }
}
```

---

## 6. Track Selection & Dual Subtitles (VLCKit 4.0)

```swift
// Select a single audio track exclusively
if let spanishAudio = player.audioTracks.first(where: { $0.language == "es" }) {
    spanishAudio.isSelectedExclusively = true
}

// Disable audio decoding completely when muted for a long time
player.deselectAllAudioTracks()

// Select two subtitle tracks simultaneously
let subtitles = Array(player.textTracks.prefix(2))
player.selectTextTracks(subtitles)
```

---

## 7. Console Logging

```swift
let logger = VLCConsoleLogger()
logger.level = .debug
VLCLibrary.shared().loggers = [logger]
```
