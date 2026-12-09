# Stack research note: native Swift against Tauri

Date: 2026-12-09. Ticket: #2 "Stack facts: native Swift vs Tauri".
Purpose: facts for the grilling ticket *Choose the stack*. This note gives facts and trade-offs. It does not recommend a stack.
Shape under test: snipsnap Phase 1. That is a menu bar app, a global hotkey, a frozen-screen area selector, a floating result window, an annotation canvas, and OCR.
Context: [brief.md](../brief.md) and the "Native build notes per feature" section of [shottr.md](shottr.md). This note does not repeat the native API notes from that section. It adds the Tauri side and the facts that compare the two.

Words used in this note:

- **Native**: Swift, with SwiftUI and AppKit, and the Apple frameworks called directly.
- **Tauri**: Tauri 2.x. Rust for the app process, a web UI (HTML, CSS, JS or TS) in the system `WKWebView`.
- **Bundle**: the `.app` folder. **Download**: the compressed file a user gets (zip or dmg).
- **Footprint**: the `phys_footprint` value that the macOS `footprint` tool gives. Activity Monitor's "Memory" column shows the same value. RSS is larger, because it counts shared system libraries.

## How to read the source tags

Each claim has a tag. Each tag is one source.

| Tag | Source |
| --- | --- |
| [LOCAL] | Measured on this Mac by me on 2026-12-09. Apple M2, 16 GB, macOS 26.5.1. Command Line Tools only (no Xcode): Swift 6.3.3, macOS 26.5 SDK. Rust 1.99.1, Node 22.13.0, Tauri 2.13.0, wry 0.58.2. One run each (N=1). Method in [Local measurements](#local-measurements). |
| [SHOTTR] | [shottr.md](shottr.md), this repo |
| [T-SIZE] | https://v2.tauri.app/concept/size/ (updated 2026-12-08) |
| [T-TEST] | https://v2.tauri.app/develop/tests/ |
| [T-WD] | https://v2.tauri.app/develop/tests/webdriver/ |
| [T-SIGN] | https://v2.tauri.app/distribute/sign/macos/ |
| [T-WV] | https://v2.tauri.app/reference/webview-versions/ |
| [T-TRAY] | https://v2.tauri.app/learn/system-tray/ |
| [T-IPC] | https://v2.tauri.app/develop/calling-rust/ |
| [T-BUILDER] | https://docs.rs/tauri/2.13.0/tauri/webview/struct.WebviewWindowBuilder.html |
| [T-SRC] | https://github.com/tauri-apps/tauri (`crates/tauri/src/app.rs`: `set_activation_policy`) |
| [TAO] | https://github.com/tauri-apps/tao (`src/platform_impl/macos/window_delegate.rs` calls `setSharingType`) |
| [HK] | https://github.com/tauri-apps/global-hotkey and https://docs.rs/global-hotkey/0.11.0 (macOS code calls Carbon `RegisterEventHotKey`) |
| [NSPANEL] | https://github.com/ahkohd/tauri-nspanel (README) |
| [DRAG] | https://github.com/crabnebula-dev/drag-rs (README, and `crates/drag/src/platform_impl/macos/mod.rs` on branch `v2`) |
| [SCK-RS] | https://github.com/doom-fish/screencapturekit-rs (README) |
| [OBJC2] | https://github.com/madsmtm/objc2 |
| [OBJC2-SCK] | https://docs.rs/objc2-screen-capture-kit/0.3.2/objc2_screen_capture_kit/struct.SCScreenshotManager.html |
| [OBJC2-VN] | https://docs.rs/objc2-vision/0.3.2/objc2_vision/struct.VNRecognizeTextRequest.html |
| [OBJC2-AK] | https://docs.rs/objc2-app-kit/0.3.2/objc2_app_kit/struct.NSFilePromiseProvider.html |
| [SWIFT-RS] | https://github.com/Brendonovich/swift-rs |
| [SWIFT-BRIDGE] | https://github.com/chinedufn/swift-bridge |
| [CRATES] | https://crates.io API, read 2026-12-09 (versions, last update, downloads) |
| [A-OCR] | https://developer.apple.com/documentation/vision/recognizetextrequest |
| [A-OCR-OLD] | https://developer.apple.com/documentation/vision/vnrecognizetextrequest |
| [A-LIVE] | https://developer.apple.com/documentation/visionkit/imageanalysisoverlayview |
| [A-VKLIVE] | https://developer.apple.com/documentation/visionkit/enabling-live-text-interactions-with-images |
| [SDK-VK] | VisionKit in the macOS 26.5 SDK on this Mac: `Headers/` and `VisionKit.swiftmodule/arm64e-apple-macos.swiftinterface` |
| [A-SSM] | https://developer.apple.com/documentation/screencapturekit/scscreenshotmanager |
| [A-PROMISE] | https://developer.apple.com/documentation/appkit/nsfilepromiseprovider |
| [A-CANVAS] | https://developer.apple.com/documentation/swiftui/canvas |
| [A-MAG] | https://developer.apple.com/documentation/appkit/nsscrollview/allowsmagnification |
| [A-STROKE] | https://developer.apple.com/documentation/coregraphics/cgpath/copy(strokingwithwidth:linecap:linejoin:miterlimit:transform:) |
| [A-INTERP] | https://developer.apple.com/documentation/coregraphics/cgcontext/interpolationquality |
| [A-NOTARY] | https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution |
| [WK-BUG] | https://bugs.webkit.org/show_bug.cgi?id=227265 |
| [KONVA] | https://konvajs.org/docs/events/Custom_Hit_Region.html |
| [MDN-STROKE] | https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/isPointInStroke |
| [MDN-IR] | https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering |
| [ELANIS] | https://github.com/Elanis/web-to-desktop-framework-comparison (README tables, and `runner/runner.js` for the method) |
| [HOPP] | https://dev.to/gethopp/tauri-vs-electron-performance-bundle-size-and-the-real-trade-offs-1el4 (2025-07-07) |
| [T-5889] | https://github.com/tauri-apps/tauri/issues/5889 |
| [RUNNER] | https://github.com/actions/runner-images/blob/main/images/macos/macos-26-arm64-Readme.md (image 20261130) and the repo README |
| [GH-BILL] | https://docs.github.com/en/billing/concepts/product-billing/github-actions |
| [HALL] | Home Repo `wiki/hallmark.md` and `playbook/ci-economy.md` |
| [RUSTC-E] | https://doc.rust-lang.org/error_codes/error-index.html |
| [SWIFT-EDU] | https://github.com/swiftlang/swift/tree/main/userdocs/diagnostics |
| [SWIFT-SRC] | https://github.com/swiftlang/swift (code search for the type-check diagnostic) |

Words used for confidence:

- No mark: a primary source or a local measurement says it.
- **Unconfirmed**: I found no source, or only one weak source. Do not use the value as a fact.
- **Spike**: the facts are close, or not known, and a small spike of each stack can settle them. The [spike plan](#what-a-small-spike-would-settle) lists what to measure.

## Summary

- **Size.** A minimal native menu bar app with one window is a 54 KB binary (about 10 KB zipped). The minimal Tauri template app is a 4.0 MB bundle (1.8 MB zipped). [LOCAL] Other measurements of empty Tauri apps on macOS give 5 MB and 8.6 MiB. [ELANIS] [HOPP] Both are small. Real app code, icons and assets will add to both.
- **Memory.** With no window, the two are the same size: native 10 MB, Tauri 9 MB footprint. With one window, native is 16 MB. Tauri is about 62 MB, because the web view adds three WebKit processes. [LOCAL] A hidden, pre-loaded Tauri window costs about the same as a visible one (about 57 MB). [LOCAL]
- **Speed.** No source measures "hotkey to visible window" for either stack. **Unconfirmed.** This is the main open fact, and a spike can measure it. The one public start-time benchmark puts an empty Tauri app at about 1.4 s on a CI runner, with a weak method. [ELANIS]
- **Apple APIs from Rust.** Most APIs have a path: `objc2` crates, or a maintained crate or plugin. Two are Swift-only and have no Objective-C entry point: Vision `RecognizeTextRequest` and VisionKit Live Text. Tauri can reach them only through a Swift library that is linked into the Rust app. [A-OCR] [A-LIVE] [SDK-VK] [SWIFT-RS] The older `VNRecognizeTextRequest` works from Rust through `objc2-vision`. [OBJC2-VN]
- **Canvas.** Native draws with Core Graphics in an `NSView`, or with SwiftUI `Canvas`. Tauri draws with HTML canvas or SVG in the web view. Both need custom code for zoom, hit-testing and text edit. The web has more ready-made canvas libraries. [A-CANVAS] [KONVA]
- **Build and test.** Tauri builds and tests on this Mac today with the tools that are on it. The native path needs Xcode for normal test runs: `swift test` with Swift Testing failed here with Command Line Tools only. [LOCAL] Tauri UI tests on macOS need a WebDriver plugin in the app. [T-WD] Both stacks run on the free `macos-26` GitHub runner for a public repo. [RUNNER] [GH-BILL]
- **Signing.** Both use the same Apple path: a paid Developer ID certificate, hardened runtime, `notarytool`, stapling. Tauri's `tauri build` runs these steps from environment variables. [T-SIGN] [A-NOTARY]
- **Agent fit.** Rust and Tauri docs are plain HTML and an agent reads them directly. Apple's documentation pages need JavaScript; an agent gets only the title, unless it uses Apple's JSON endpoint. [LOCAL] No source measures how well a coding agent writes either stack. **Unconfirmed.**

## Size

| Measurement | Native | Tauri | Source |
| --- | --- | --- | --- |
| Minimal menu bar app with one window, binary | 54 KB (stripped, `swiftc -O`) | 4.1 MB (`tauri build`, template release profile) | [LOCAL] |
| Same app, bundle | about 60 KB (binary and `Info.plist`, no icon) | 4.0 MB (binary, 100 KB icons) | [LOCAL] |
| Same app, zipped (`ditto -c -k`) | 9.6 KB | 1.8 MB | [LOCAL] |
| Empty app, other benchmark (macOS arm64) | not measured | about 5 MB build size | [ELANIS] |
| React + Vite template, 6-window demo | not measured | 8.6 MiB bundle (`du -h`) | [HOPP] |
| A full native screenshot app (Shottr 1.10) | about 2.5 MB download | none | [SHOTTR] |

- The native binary is small because the Swift runtime, AppKit and SwiftUI are part of macOS. The binary links them from `/usr/lib/swift` and `/System/Library/Frameworks`. [LOCAL]
- The Tauri binary holds the Rust app, the Tauri runtime and the web assets. Tauri's size guide gives a Cargo release profile for small binaries: `codegen-units = 1`, `lto = true`, `opt-level = "s"`, `panic = "abort"`, `strip = true`. [T-SIZE] The template uses `opt-level = 3`; the other settings are the same. [LOCAL] The guide gives no size number. [T-SIZE]
- The brief's first estimate (native 2-5 MB, Tauri 5-15 MB) has no source. The measured shells are smaller for both. Real code, an app icon set and the web UI framework will make both larger. How much larger is **unconfirmed**.
- For the user, both downloads are small. The gap is about 2 MB for the shells. [LOCAL]

## Memory

Local measurement, footprint 5 s after launch. Method in [Local measurements](#local-measurements).

| State | Native | Tauri | Source |
| --- | --- | --- | --- |
| Menu bar only, no window | 10 MB | 8.9 MB | [LOCAL] |
| One hidden window, web view loaded | not needed | 23 MB app + 10 MB WebKit GPU + 5.5 MB WebKit Networking + 19 MB WebKit WebContent = about 57 MB | [LOCAL] |
| One visible window | 16 MB | 25 MB app + 11 MB GPU + 5.8 MB Networking + 20 MB WebContent = about 62 MB | [LOCAL] |
| RSS of the app process only, one visible window | 51 MB | 97 MB | [LOCAL] |

Other sources:

- ELANIS (empty app, macOS arm64, GitHub CI): Tauri "used memory" (main process and children) about 97 MB in release; free-memory delta about 83 MB. [ELANIS] It does not measure a native app.
- HOPP (one MacBook Pro, N=1): about 172 MB for a Tauri app with six windows. [HOPP]
- T-5889: the macOS web view is WebKit, so a heavy web UI uses about as much memory as the same page in Safari. In that thread, large web apps in a Tauri window used 421-429 MB. [T-5889] This is not the snipsnap case, but it shows that web UI weight decides most of Tauri's memory.

Facts that matter for the design:

- In Tauri, the memory cost comes with the web view, not with the app process. With no web view, Tauri and native are the same. [LOCAL]
- A Tauri app has two choices for the result window. It can keep a hidden web view loaded (about +48 MB at idle), or create it at each hotkey (less memory, more time to show). The time cost of a new web view is **unconfirmed**. **Spike.**
- The native result window adds about 6 MB. [LOCAL] The capture image adds to both stacks: a 5K Retina RGBA image is about 5120 × 2880 × 4 bytes = 59 MB in memory. This is arithmetic, not a measurement. Where the image is held (Rust, WebContent process, or both) changes the Tauri number. **Spike.**

## Speed

### Hotkey to a visible window with the capture

- No source measures this for either stack. **Unconfirmed.**
- A native reference point: Shottr says a capture takes 17 ms and shows in about 165 ms. [SHOTTR] That is one app, not a stack benchmark.
- The native path: hotkey event, ScreenCaptureKit capture, `CGImage` to a layer or `NSImageView` in the same process. No copy to another process. [SHOTTR] [A-SSM]
- The Tauri path has two more steps:
  1. The image must go from Rust to the web view. Ordinary command results are JSON; the docs say this "can slow down your application" for large data. `tauri::ipc::Response` returns raw bytes in an optimized way. [T-IPC] The time to move and decode a 5K image in the web view is **unconfirmed**.
  2. The WebContent process must draw it. If the web view is not loaded yet, it must start first. **Unconfirmed.**
- A Tauri app can avoid step 1 for the frozen-screen overlay: it can draw the overlay with a native `NSWindow` through `objc2` and use the web view only for the editor. This mixes two UI stacks in one app.

### Cold start

- ELANIS, empty app, macOS arm64, release: Tauri about 1392 ms, Electron about 248 ms, Wails about 1371 ms. [ELANIS] The method: time from process spawn to the first "App started and loaded !" line on stdout, on a GitHub CI runner, with the run count and hardware not stated. [ELANIS] Tauri slower than Electron is a surprising result. Treat it as weak.
- HOPP says the start-time difference between Tauri and Electron was "negligible", with no number. [HOPP]
- No source gives a cold start time for a minimal native menu bar app. **Unconfirmed.**
- For snipsnap, cold start happens once per login. Hotkey latency happens on each capture. So hotkey latency is the more important number.

## Apple API access from Rust and Tauri

Crate facts from [CRATES], read 2026-12-09. `objc2` framework crates are generated bindings to Apple's Objective-C headers. [OBJC2] Most of their methods are `unsafe fn` in Rust. [OBJC2-SCK]

| API | Native | Tauri: path | Kind | Source |
| --- | --- | --- | --- | --- |
| ScreenCaptureKit, `SCScreenshotManager` (incl. `captureImageInRect`, macOS 26 `captureScreenshotWithRect` and `SCScreenshotConfiguration`) | Direct (Swift and Objective-C API) | `objc2-screen-capture-kit` 0.3.2 has all five capture methods, all `unsafe`. Or `screencapturekit` 12.0.1, a "safe, idiomatic" crate with `macos_15_2` (screenshot in rect) and `macos_26_0` (screenshot config) features; updated 2026-12-02. Or `xcap` 0.9.11 (cross-platform capture). | Maintained crate, or `objc2` | [A-SSM] [OBJC2-SCK] [SCK-RS] [CRATES] |
| Vision `RecognizeTextRequest` (macOS 15+) | Direct | Swift-only struct. No Objective-C API, so no `objc2` binding. Possible only through a Swift library linked into the Rust binary (`swift-rs` 1.0.9 or `swift-bridge` 0.1.59). | Swift shim | [A-OCR] [SWIFT-RS] [SWIFT-BRIDGE] [CRATES] |
| Vision `VNRecognizeTextRequest` (macOS 10.15+) | Direct | `objc2-vision` 0.3.2: `recognitionLevel`, `recognitionLanguages`, `usesLanguageCorrection`, `automaticallyDetectsLanguage`, `supportedRecognitionLanguages...` (unsafe). | `objc2` | [A-OCR-OLD] [OBJC2-VN] |
| VisionKit Live Text (`ImageAnalyzer`, `ImageAnalysisOverlayView`, macOS 13+) | Direct | Swift-only. The SDK's VisionKit headers hold no Live Text API; `ImageAnalyzer` is a pure Swift class. No `objc2-vision-kit` crate exists. Possible only through a Swift shim that adds the overlay `NSView` above the content. | Swift shim | [A-LIVE] [SDK-VK] [CRATES] |
| Live Text inside `WKWebView` images | not needed | No document says that `WKWebView` gives Live Text on images to other apps. WebKit has an internal, off-by-default flag for text selection in images. **Unconfirmed.** | none known | [WK-BUG] [A-VKLIVE] |
| `NSFilePromiseProvider` drag-out | Direct | `objc2-app-kit` 0.3.2 has `NSFilePromiseProvider` and its delegate trait. The `drag` crate and `tauri-plugin-drag` 2.1.1 start a drag of existing files or of lazy pasteboard data (`NSPasteboardItemDataProvider`). They do not use file promises. | `objc2` for file promises; plugin for file or data drag | [OBJC2-AK] [DRAG] [CRATES] |
| Non-activating `NSPanel` | Direct | `tauri-nspanel` 2.1.1 converts a Tauri window to an `NSPanel`, with a panel builder, floating level and key-window options. Used by Cap, screenpipe, Handy and others. | Maintained plugin (third party) | [NSPANEL] [CRATES] |
| `NSWindow.sharingType` | Direct | Tauri window option `content_protected`: "Prevents the window contents from being captured by other apps." `tao` calls `setSharingType` on macOS. | Built in | [T-BUILDER] [TAO] |
| Carbon hotkeys | `RegisterEventHotKey` directly, or the `KeyboardShortcuts` package | `tauri-plugin-global-shortcut` 2.4.1 over `global-hotkey` 0.11.0. Its macOS code calls `RegisterEventHotKey`. The manager must live on the main thread. | Official plugin | [HK] [SHOTTR] [CRATES] |
| Menu bar item, no Dock icon | `NSStatusItem` or `MenuBarExtra`, `LSUIElement` | `TrayIconBuilder` (`tray-icon` feature). `App::set_activation_policy` for no Dock icon. | Built in | [T-TRAY] [T-SRC] |

Notes:

- The brief says Tauri "cannot use Live Text". More exactly: Tauri cannot use Live Text through `objc2` or a plugin. It can use it through a Swift shim, as a native view above the web view. To align that native view with an image that the web view draws, at each zoom and scroll, is extra work. The effort is **unconfirmed**. **Spike.**
- `objc2` framework crates 0.3.2 were last released on 2025-10-04. `objc2` itself was released on 2026-10-05. [CRATES] The 0.3.2 crates already hold the macOS 26 `SCScreenshotConfiguration` API. [OBJC2-SCK]
- A Swift shim means the Tauri app has three languages: Rust, TypeScript and Swift. The build then needs the Swift toolchain too. [SWIFT-RS]

## Canvas

| Topic | Native | Tauri | Source |
| --- | --- | --- | --- |
| Drawing surface | Custom `NSView` with Core Graphics, or SwiftUI `Canvas` (immediate mode). Apple: a `Canvas` "doesn't offer interactivity or accessibility for individual elements". | HTML `<canvas>` 2D (immediate mode), or SVG (one DOM node per shape). Libraries: Konva, Fabric.js and others. | [A-CANVAS] [KONVA] |
| Zoom | `NSScrollView` with `allowsMagnification`, or a transform. `CGContext.interpolationQuality` for pixel view. | Canvas transform or CSS transform. CSS `image-rendering: pixelated` for nearest-neighbor scale. | [A-MAG] [A-INTERP] [MDN-IR] |
| Hit-testing | `CGPath.contains`; `CGPath.copy(strokingWithWidth:...)` gives a path for hit-tests on lines and arrows. | Canvas: `isPointInPath` and `isPointInStroke` ("widely available" since January 2020). Konva draws a hidden hit canvas per layer. SVG: the browser does hit-testing per element. | [A-STROKE] [MDN-STROKE] [KONVA] |
| Text edit | An `NSTextView` above the canvas, Core Text on export. | A `<textarea>` or `contenteditable` element above the canvas, canvas text on export. | [SHOTTR] (native); web: no source read, general practice |
| Export (flatten) | Core Graphics into a bitmap context, then ImageIO. In the same process as the capture. | `canvas.toBlob()` in the web view, then bytes back to Rust for the file and the pasteboard. Or redraw in Rust. | No source read. **Unconfirmed** as a cost. |
| Blur and pixelate | Core Image filters on the region. | CSS or canvas filters in the web view, or Core Image through `objc2` in Rust. | [SHOTTR] |

Cost facts:

- In both stacks, the annotation model, handles, undo, zoom and text edit are custom code. Neither platform gives a finished annotation editor. [SHOTTR] [A-CANVAS]
- The web has more open canvas editors and libraries to reuse (Konva and others). [KONVA] Native has fewer ready-made parts, but the capture, the canvas and the export share one process and one image type.
- In Tauri, the base image lives in the web view for display and in Rust for capture, copy, drag-out and OCR. Each move between them is an IPC copy. [T-IPC] The cost for a 5K image is **unconfirmed**. **Spike.**
- The web view is the system WebKit. Its features change with the macOS version, and old macOS versions get no WebKit updates. [T-WV] For a macOS 15+ app this is a small risk.

## Build and test

### Tools

| Topic | Native | Tauri | Source |
| --- | --- | --- | --- |
| Unit tests | Swift Testing or XCTest, through `swift test` (SwiftPM) or `xcodebuild test`. | `cargo test` for Rust. A JS test runner (Vitest or similar) for the UI. Tauri's mock runtime runs Tauri code "without launching native webviews". | [T-TEST] |
| UI / end-to-end tests | XCUITest through `xcodebuild` (needs Xcode). | WebdriverIO with `@wdio/tauri-service` and the `tauri-plugin-wdio-webdriver` plugin in the app (an embedded WebDriver server). Plain `tauri-driver` does not work on macOS: "macOS has no WKWebView driver tool". CrabNebula's driver works on macOS with a paid key. | [T-WD] |
| Lint | SwiftLint (not on the runner image; install with Homebrew). | `cargo clippy`; ESLint or Biome for TS. | [RUNNER] |
| Format | `swift format` (in the toolchain, 6.3.0 here); SwiftFormat 0.64.7 is on the runner image. | `rustfmt`; Prettier or Biome. | [LOCAL] [RUNNER] |
| Headless CI path | `swift test` / `xcodebuild test` on a macOS runner. Logic in a SwiftPM package tests with no window. | `cargo test` and the JS tests need no window. WebDriver tests need a GUI session. | [T-TEST] [T-WD] |

### Local facts on this Mac (no Xcode)

- This Mac has the Command Line Tools only. `xcodebuild` is the stub; Xcode is not installed. [LOCAL]
- `swiftc` builds and runs a native AppKit + SwiftUI menu bar app. [LOCAL]
- `swift test` with Swift Testing failed: "no such module 'Testing'". With extra `-F` and `-rpath` flags it compiled, but the test runner stopped: "Library not loaded: @rpath/lib_TestingInterop.dylib". [LOCAL] So the native path needs Xcode on this Mac for normal tests.
- The Command Line Tools here have no XCTest framework. `xcodebuild` stops with "tool 'xcodebuild' requires Xcode". So XCTest and XCUITest need Xcode too. [LOCAL]
- `tauri build` made a `.app` with the Command Line Tools only. `cargo clippy` 0.1.99 and `rustfmt` 1.10.0 are installed. [LOCAL]

### Build time on this Mac

| Build | Native | Tauri | Source |
| --- | --- | --- | --- |
| Cold build of the shell | 9.9 s (`swiftc -O`, one file, cold module cache) | 88 s (`tauri build`, 443 packages in `Cargo.lock`, empty `target/`) | [LOCAL] |
| Rebuild after one source change, release | 1.1 s | 41 s (LTO and `codegen-units = 1` from the template profile) | [LOCAL] |
| Rebuild after one source change, debug | 0.8 s (`-Onone`) | 1.8 s | [LOCAL] |
| Empty app, GitHub CI (ELANIS) | not measured | about 88 s (macOS arm64) | [ELANIS] |

- These are shells with one source file. A real native app built with Xcode or SwiftPM has more files and a module cache. Its build time is **unconfirmed**.
- The Tauri release build is slow because of LTO and one codegen unit. Gates can use debug builds for tests.

### Fit with Hallmark gates

- Hallmark gates run in the daemon, with no network. [HALL] Both stacks then need their dependencies cached before the gate: SwiftPM packages for native; crates (`cargo fetch`, then `--offline`) and `node_modules` for Tauri. Tauri has two package managers to cache.
- Hallmark's fixer runs in a sandbox with `blockReadsOutsideWorkingDirectories`. A toolchain in the home folder needed a read grant for Node. [HALL] Tauri needs Rust (`/opt/homebrew` here, plus `~/.cargo`) and Node (mise). Native needs Xcode in `/Applications` and the SwiftPM cache. Which of these paths the sandbox blocks is **unconfirmed**.
- Browser tests do not run in the Hallmark sandbox (Playwright failed there). [HALL] Tauri WebDriver tests start the real app with a web view. They would likely be a gate-only check, as Playwright is in other repos. **Unconfirmed.**
- The CI economy rule: local gates decide, and GitHub CI runs once per pull request. [HALL] snipsnap is public, so standard GitHub-hosted runners are free. [GH-BILL]

### GitHub macOS runners

- `macos-26` (arm64, also `macos-latest`) has Xcode 26.6 as default, Rust 1.100.1 with Clippy and Rustfmt, Node 24, SwiftFormat 0.64.7. `macos-15` is also available. [RUNNER]
- So both stacks build on the runner with preinstalled tools. Tauri also needs `npm ci` and a crate download, unless cached.
- Tests that capture the screen need the Screen Recording grant on the runner. I found no source that says how to give it on the 2026 image. This applies to both stacks. **Unconfirmed.** Keep capture code behind an interface, so that most tests use a fixed image.

## Signing and notarization

Same Apple path for both:

- A Developer ID Application certificate. Only the Account Holder can create it. The free Apple account cannot notarize. [T-SIGN]
- Hardened runtime, a secure timestamp, no `get-task-allow` entitlement, then `notarytool` and stapling. Apple stopped `altool` uploads on 2023-11-01. [A-NOTARY]
- The Screen Recording grant belongs to one signed app copy. A rebuild with a new signature can lose it. A stable identity helps in development. This is the same in both stacks. [SHOTTR]

Native:

- Xcode's distribution workflow adds the secure timestamp by default. A custom script uses `codesign` and `xcrun notarytool`. [A-NOTARY]

Tauri:

- `tauri build` signs with `APPLE_SIGNING_IDENTITY` (or `bundle > macOS > signingIdentity`). It notarizes with either App Store Connect API keys (`APPLE_API_ISSUER`, `APPLE_API_KEY`, `APPLE_API_KEY_PATH`) or an Apple ID (`APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID`). [T-SIGN]
- In CI, `APPLE_CERTIFICATE` holds a base64 `.p12`. `tauri-apps/tauri-action` imports it into a temporary keychain. [T-SIGN]
- Ad-hoc signing (`signingIdentity: "-"`) is possible for local use. It does not remove the Gatekeeper prompt for other users. [T-SIGN]

Difference: Tauri gives one documented command for sign, notarize and staple. Native has the same steps through Xcode, or a script. Neither blocks a later public release.

## Agent fit

Facts:

- Tauri docs (v2.tauri.app), docs.rs and GitHub READMEs are plain HTML or Markdown. An agent's web fetch reads them. [LOCAL]
- Apple's developer documentation pages need JavaScript. A plain fetch returned only the page title for each Apple page in this session. Apple's JSON endpoint (`https://developer.apple.com/tutorials/data/documentation/<path>.json`) returned the full content. [LOCAL] The local SDK headers and `.swiftinterface` files are also readable. [SDK-VK]
- Rust: each compiler error has a code, and the error index explains each code. `rustc --explain` prints the explanation. [RUSTC-E]
- Swift: the compiler has "educational notes" for 87 diagnostic topics, and `swiftc -print-educational-notes` prints them. [SWIFT-EDU] [LOCAL]
- Swift has a diagnostic "the compiler is unable to type-check this expression in reasonable time". The Swift repo has a SwiftUI test case for it (`validation-test/Sema/SwiftUI`). Long SwiftUI expressions can hit it. [SWIFT-SRC]
- Tauri code that calls Apple APIs uses `objc2` `unsafe` calls, or a Swift shim. A reviewer must check each `unsafe` block, the main-thread rules and the object lifetimes. [OBJC2-SCK] [HK]
- A Tauri app has two or three languages (Rust, TypeScript, maybe Swift) and an IPC contract between them. A native app has one language and one process.
- The Tauri UI loop has hot reload in the web view during `tauri dev`. SwiftUI previews need Xcode. No source read; **unconfirmed** as a speed gain for an agent.
- No source measures how well a coding agent writes or reviews Swift + AppKit against Rust + Tauri. **Unconfirmed.**

## Side-by-side comparison

| Fact | Native Swift | Tauri 2 | Source |
| --- | --- | --- | --- |
| Shell bundle, zipped | 54 KB binary, 9.6 KB zip | 4.0 MB bundle, 1.8 MB zip | [LOCAL] |
| Idle footprint, menu bar only | 10 MB | 9 MB | [LOCAL] |
| Footprint, one window | 16 MB | about 62 MB (4 processes) | [LOCAL] |
| Hidden pre-loaded window | not needed | about 57 MB | [LOCAL] |
| Hotkey to visible capture | **Unconfirmed** | **Unconfirmed** | Spike |
| Cold start | **Unconfirmed** | about 1.4 s on CI (weak method) | [ELANIS] |
| ScreenCaptureKit | Direct | `screencapturekit` crate or `objc2` | [SCK-RS] [OBJC2-SCK] |
| `RecognizeTextRequest` (new OCR) | Direct | Swift shim only | [A-OCR] |
| `VNRecognizeTextRequest` (old OCR) | Direct | `objc2-vision` | [OBJC2-VN] |
| Live Text | Direct | Swift shim only, plus view alignment | [A-LIVE] [SDK-VK] |
| File-promise drag-out | Direct | `objc2-app-kit` (custom code); plugin drags files or data | [OBJC2-AK] [DRAG] |
| Non-activating panel | Direct | `tauri-nspanel` | [NSPANEL] |
| Hide from capture | `sharingType` | `content_protected` | [T-BUILDER] |
| Global hotkey | Carbon or `KeyboardShortcuts` | `tauri-plugin-global-shortcut` (Carbon) | [HK] |
| Canvas | Core Graphics / SwiftUI `Canvas`, custom | HTML canvas or SVG, more libraries | [A-CANVAS] [KONVA] |
| Image between capture and canvas | Same process | IPC copy Rust to web view | [T-IPC] |
| Languages | Swift | Rust, TypeScript, maybe Swift | — |
| Unit tests on this Mac today | Needs Xcode | Works | [LOCAL] |
| UI tests on macOS | XCUITest (Xcode) | WebdriverIO + plugin | [T-WD] |
| Release rebuild, one change | 1.1 s (shell) | 41 s (shell) | [LOCAL] |
| Signing and notarization | Xcode or script | `tauri build` with env vars | [A-NOTARY] [T-SIGN] |
| Docs that an agent can read | JSON endpoint or SDK files | Plain HTML | [LOCAL] |

## What a small spike would settle

The facts above are close, or not known, in these places. A spike of each stack, one to two days each, can measure them. Build the same thin slice in both: menu bar item, Cmd+Shift+2 hotkey, frozen-screen overlay on one display, area select, result window with the image, copy, drag-out, OCR to the clipboard.

| Question | What to measure | How |
| --- | --- | --- |
| Hotkey latency | Time from hotkey to the frozen overlay on screen. Time from mouse-up to the result window with the image. Median and p95 of 20 runs. | Log `mach_absolute_time` at the hotkey and at the first frame. Check with a 120 fps screen recording. |
| Tauri window strategy | Latency and footprint for: (a) a hidden, pre-loaded web view; (b) a new web view at each hotkey. | Same timer. `footprint` on the app and the WebKit processes. |
| Image transfer | Time to move a 5K capture from Rust to the web view and draw it. Footprint with one 5K capture open. | `tauri::ipc::Response` against a custom protocol URL. |
| Live Text in Tauri | Does a Swift shim with `ImageAnalysisOverlayView` work above the web view, aligned at zoom 1x and 4x? | `swift-rs` static library, one test image. |
| File-promise drag-out | Drag from the result window into Finder, Slack, Mail, a browser. Is the file written only on drop? | Native: `NSFilePromiseProvider`. Tauri: `objc2-app-kit` from a web view mouse-down. |
| Non-activating panel | Key input (Esc, Cmd+C) in a panel that does not activate the app. | Native `NSPanel`; `tauri-nspanel`. |
| Real app size | Bundle and download size with an icon set and the chosen UI framework. | `du`, `ditto -c -k`, `hdiutil`. |
| Gate fit | Do build, lint and tests run as Hallmark gates (no network) and in the fixer sandbox? Time of each gate. | One `.hallmark.toml` per spike. |
| CI time | Minutes per pull request run on `macos-26`, with caches. | One workflow run per spike. |

## Local measurements

Machine: Apple M2, 16 GB, macOS 26.5.1. Command Line Tools only. Date 2026-12-09. One run each (N=1), so treat small gaps as noise.

- **Native shell**: one `main.swift`. `NSApplication` with `.accessory` policy, one `NSStatusItem` with a menu, and on `--open` one 800 × 600 `NSWindow` with an `NSHostingView` (SwiftUI `Text`). Built with `swiftc -O`, stripped with `strip -x`, put in a `.app` with an `Info.plist` (`LSUIElement`). No icon.
- **Tauri shell**: `npm create tauri-app@latest` with the `vanilla` template (Tauri 2.13.0, `tauri-plugin-opener`). Built with `npx tauri build --bundles app --no-sign`. Hidden-window and no-window variants: the same build with `--config` that sets `"visible": false` or `"windows": []`.
- **Memory**: launch the binary, wait 5 s, run `footprint -p <pid>` on the app and on each new `com.apple.WebKit.*` process (new = not there before the launch). RSS from `ps -o rss`.
- **Size**: `ls -l` on the binary, `du -sh` on the bundle, `ditto -c -k --keepParent` for the zip.
- **Build time**: `/usr/bin/time -p`. "Rebuild after one change" = `touch` the source file, then build again.
- **Tests**: `swift package init --type library --enable-swift-testing`, `platforms: [.macOS(.v15)]`, then `swift test`.
- **Agent fit**: web fetches of Apple, Tauri, docs.rs and GitHub pages during this research.

## Sources

Local:

- [LOCAL] measurements on this Mac, method above. The spike apps were throwaway and are not in the repo.
- [SDK-VK] the macOS 26.5 SDK in the Command Line Tools.

Primary, Tauri and crates:

- Tauri 2 docs: size, tests, WebDriver, macOS signing, webview versions, system tray, calling Rust. Tauri API docs on docs.rs (2.13.0).
- Source: `tauri-apps/tauri`, `tauri-apps/tao`, `tauri-apps/global-hotkey`, `crabnebula-dev/drag-rs`.
- READMEs: `ahkohd/tauri-nspanel`, `doom-fish/screencapturekit-rs`, `madsmtm/objc2`, `Brendonovich/swift-rs`, `chinedufn/swift-bridge`.
- docs.rs: `objc2-screen-capture-kit`, `objc2-vision`, `objc2-app-kit` (all 0.3.2), `global-hotkey` 0.11.0.
- crates.io API for versions and dates.

Primary, Apple and web platform:

- Apple developer documentation pages in the tag table, read through the JSON endpoint.
- WebKit bug 227265. MDN pages for `isPointInStroke` and `image-rendering`. Konva docs.
- Swift repo `userdocs/diagnostics`. Rust error index.

Primary, CI:

- `actions/runner-images` (macOS 26 arm64 image 20261130). GitHub Actions billing docs.
- Home Repo `wiki/hallmark.md` and `playbook/ci-economy.md`.

Benchmarks (secondary, method stated):

- [ELANIS] web-to-desktop framework comparison. Runs on GitHub CI. Start time = spawn to first stdout line. No native app in the set. Run count and hardware not stated.
- [HOPP] one MacBook Pro, N=1, React template.
- [T-5889] discussion of memory measurement, closed 2024-05-17.

Not used:

- Blog comparisons with no stated method (tech-insider.org, markaicode.com, several dev.to posts). Their numbers (for example "Tauri idle 42 MB") are not in this note.
- No benchmark of a native Swift menu bar app against Tauri on macOS was found. The [LOCAL] shells are the only head-to-head numbers here.
