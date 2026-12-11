# VLCKit Best Practices Skill

An agent skill for building, reviewing, and debugging Apple-platform media playback with **VLCKit 4.0** (`libVLC` for iOS, macOS, tvOS, watchOS, and visionOS), derived directly from [`videolan/vlckit`](https://github.com/videolan/vlckit).

## What's Included

- **`SKILL.md`** — Decision tree, 6-step review checklist, and core rules covering:
  - `VLCLibrary` singleton reuse & memory management
  - `VLCEventsConfiguration` & off-main-thread delegate safety
  - Asynchronous `play()` / `pause()` / `stop()` lifecycle & clean teardown
  - `VLCMedia` options, external slaves, `VLCMediaParser`, and `VLCMediaThumbnailer` ordering
  - `VLCDrawable`, `videoFitMode`, `adjustFilter`, and Picture-in-Picture (`VLCPictureInPictureDrawable`)
  - VLCKit 4.0 `VLCMediaPlayer.Track` API & simultaneous subtitle tracks
  - SPM XCFramework packaging & LGPLv2.1 compliance notes
- **`references/api-patterns.md`** — Concrete Swift snippets, **❌ / ✅ anti-pattern pairs**, and a **SwiftUI + Swift 6** (`@Observable`, `@MainActor`, `UIViewRepresentable`) player wrapper.

## Installation

### Antigravity / `~/.gemini/config/skills`

```bash
git clone https://github.com/garrettbutchko/vlckit-best-practices.git ~/.gemini/config/skills/vlckit-best-practices
```

### Shared Agent Skills (`~/.agents/skills` or project `.agents/skills`)

```bash
git clone https://github.com/garrettbutchko/vlckit-best-practices.git ~/.agents/skills/vlckit-best-practices
```

## License

MIT — see [LICENSE](./LICENSE). Note that VLCKit itself is licensed under LGPLv2.1+.
