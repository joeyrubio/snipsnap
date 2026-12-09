# Existing open-source tools research note

Date: 2026-12-09. Ticket: issue #14, "Existing open-source tools".
Question: is there already a free, open-source macOS screenshot tool that does what snipsnap wants? Is it safe and reliable enough to use, fork or contribute to?
Purpose: facts and a ranking by fit. Joel decides whether to adopt, fork, contribute or build.

The three wants, from `docs/brief.md`:

1. **Want 1, capture flow.** A global hotkey (Cmd+Shift+2) selects an area. The capture is not saved to disk. It opens in a preview or editor window. From there Joel drags it out, copies it, saves it or edits it.
2. **Want 2, annotation.** Arrows, text, shapes, blur or redaction, crop.
3. **Want 3, OCR.** Copy the text from the image.

Hard rule: free and open source. The licence must be OSI-approved, and the source must be on a public repo. Closed freeware does not count. Shottr is closed source, so it is not a candidate.

Method: I read README files, docs, licence files and source code. I read metadata from the GitHub REST API and the Homebrew cask API. I did not download, install or run any app. All numbers are from 2026-12-09.

## How to read the source tags

Each claim has a tag. Each tag is one URL. "Source at `abc1234`" means the default branch at that commit, read on 2026-12-09.

| Tag | URL |
| --- | --- |
| [GH-SEARCH] | https://api.github.com/search/repositories (queries: `screenshot language:Swift`, `screenshot annotation macos`, `ocr screenshot macos`, `screenshot topic:macos`, `screenshot language:Rust`, `screenshot tauri`, `topic:screenshot-tool`, `cleanshot`, `shottr alternative`) |
| [AM] | https://github.com/jaywcjlove/awesome-mac (README, screenshot and OCR entries) |
| [ATO] | https://alternativeto.net/software/shottr/?license=opensource&platform=mac |
| [HN-ALG] | https://hn.algolia.com/api/v1/search (queries: "open source shottr", "open source cleanshot", "show hn screenshot mac", "flameshot mac") |
| [HN-SD] | https://news.ycombinator.com/item?id=48321189 (Show HN: Screendrop) |
| [OSI-FAQ] | https://opensource.org/faq (CC0 entry) |
| [CA] | https://github.com/lzhgus/Capso (README) |
| [CA-SRC] | https://github.com/lzhgus/Capso/tree/c78c73d (source) |
| [CA-API] | https://api.github.com/repos/lzhgus/Capso (repo, commits, releases, issues, security-advisories) |
| [CA-LIC] | https://github.com/lzhgus/Capso/pull/403 (relicense from BSL 1.1 to MIT) and https://github.com/lzhgus/Capso/blob/7f31192/LICENSE (old BSL 1.1 text) |
| [CA-CASK] | https://formulae.brew.sh/api/cask/capso.json |
| [MS] | https://github.com/sw33tLie/macshot (README, PRIVACY.md, SECURITY.md, CHANGELOG.md) |
| [MS-SRC] | https://github.com/sw33tLie/macshot/tree/4d48901 (source) |
| [MS-API] | https://api.github.com/repos/sw33tLie/macshot |
| [MS-CASK] | https://formulae.brew.sh/api/cask/macshot.json and https://formulae.brew.sh/api/cask/macshot-offline.json |
| [MS-539] | https://github.com/sw33tLie/macshot/issues/539 ("OCR stopped working after upgrading to macOS 27") |
| [SZ] | https://github.com/duongductrong/Snapzy (README, docs/QUICK_ACCESS.md, docs/PREFERENCES.md) |
| [SZ-SRC] | https://github.com/duongductrong/Snapzy/tree/89fef07 (source) |
| [SZ-API] | https://api.github.com/repos/duongductrong/Snapzy |
| [SZ-CASK] | https://formulae.brew.sh/api/cask/snapzy.json |
| [OM] | https://github.com/MMFoundation/OhMyShot (README) |
| [OM-SRC] | https://github.com/MMFoundation/OhMyShot/tree/ed52b60 (source) |
| [OM-API] | https://api.github.com/repos/MMFoundation/OhMyShot |
| [OM-CASK] | https://formulae.brew.sh/api/cask/ohmyshot.json |
| [CC] | https://github.com/realskyrin/capcap (README) |
| [CC-SRC] | https://github.com/realskyrin/capcap/tree/f246c2c (source, `.github/workflows/release.yml`) |
| [CC-API] | https://api.github.com/repos/realskyrin/capcap |
| [SN] | https://github.com/OMARVII/Shotnix (README) |
| [SN-SRC] | https://github.com/OMARVII/Shotnix/tree/b5f1723 (source) |
| [SN-API] | https://api.github.com/repos/OMARVII/Shotnix |
| [BS] | https://github.com/KartikLabhshetwar/better-shot (README, LICENSE, CONTRIBUTING.md) |
| [BS-SRC] | https://github.com/KartikLabhshetwar/better-shot/tree/0e005e9 (source) |
| [BS-API] | https://api.github.com/repos/KartikLabhshetwar/better-shot |
| [BS-CASK] | https://formulae.brew.sh/api/cask/bettershot.json |
| [KI] | https://github.com/yuxino/Kiri (README, docs/readme/en.md, docs/usage.md, docs/privacy/en.md, docs/releases/) |
| [KI-SRC] | https://github.com/yuxino/Kiri/tree/bc69e2e (source) |
| [KI-API] | https://api.github.com/repos/yuxino/Kiri |
| [SS] | https://github.com/mg-chao/snow-shot (README, LICENSE.md, docs-macos-build.md) |
| [SS-API] | https://api.github.com/repos/mg-chao/snow-shot |
| [FS] | https://github.com/flameshot-org/flameshot (README, `src/utils/confighandler.cpp`, `CMakeLists.txt`) |
| [FS-API] | https://api.github.com/repos/flameshot-org/flameshot |
| [FS-CASK] | https://formulae.brew.sh/api/cask/flameshot.json |
| [FS-5097] | https://github.com/flameshot-org/flameshot/issues/5097 ("macOS: capture overlay takes ~3 s to appear") |
| [KS] | https://github.com/ksnip/ksnip (README) |
| [KS-API] | https://api.github.com/repos/ksnip/ksnip |
| [KS-CASK] | https://formulae.brew.sh/api/cask/ksnip.json |
| [CAP] | https://github.com/CapSoftware/Cap (README, LICENSE) |
| [TD] | https://github.com/alejandrobujan/tendedero (README, LICENSE) |
| [SD] | https://github.com/fayazara/Screendrop (README, LICENSE) |
| [LIC-X] | Licence files of excluded projects: https://github.com/xy-tuoren/MSnip/blob/main/LICENSE, https://github.com/croc100/Reticle/blob/main/LICENSE, https://github.com/jiuwanzi-hui/Screenshot/blob/main/LICENSE |
| [MISC] | READMEs of: https://github.com/jswysnemc/mark-shot, https://github.com/Satty-org/Satty, https://github.com/greenshot/greenshot, https://github.com/ShareX/XerahS, https://github.com/SnapXL/SnapX, https://github.com/xushengfeng/eSearch, https://github.com/amebalabs/TRex, https://github.com/8tp/ScreenCap, https://github.com/atlemo/SimplShot-App |

Words used for confidence:

- No mark: a primary source says it (the project's own README, docs, licence file, source code, GitHub API or Homebrew API).
- "Seen in source": I found it in the code. I did not run the app, so the behaviour is not tested.
- **Unconfirmed**: I found no primary source, or only a third-party source.

How I measured health:

- "Open issues" counts issues only, not pull requests (GitHub search `is:issue is:open`).
- "Recent issues" are the last 30 issues opened by people who are not maintainers. I count how many are closed, and the median time to close.
- "Main author share" is the share of non-bot commits from 2026-09-10 to 2026-12-09 that come from the top author. A high share means one person carries the project (bus factor 1).

## Summary

- **Yes, several candidates exist, and three of them are close to snipsnap.** 2026 brought a wave of native Swift screenshot apps. The best fits are **Capso** (MIT), **macshot** (GPL-3.0) and **Snapzy** (BSD-3-Clause). All three are native Swift, use ScreenCaptureKit, do on-device OCR with Apple Vision, are notarized, and have a Homebrew cask. [CA] [MS] [SZ] [CA-CASK] [MS-CASK] [SZ-CASK]
- **No candidate matches want 1 exactly.** The usual result surface is a floating card ("Quick Access" or "thumbnail"), not an editor window. Each app also keeps a history copy of the capture on disk by default. Capso and macshot let you turn history off. [CA-SRC] [MS] [SZ]
- **All candidates are young.** The top seven native apps started between January and October 2026. [GH-SEARCH] [CA-API] [MS-API] [SZ-API]
- **Most candidates have one main author.** For Capso, macshot, Snapzy, OhMyShot, Shotnix, snow-shot and Kiri, one person wrote 72% to 99% of recent commits. Snapzy has the widest spread (5 authors with 3 or more commits in 90 days). [CA-API] [MS-API] [SZ-API]
- **Licences changed in 2026.** Capso was BSL 1.1 (not open source) until 2026-11-16, then MIT. macshot was MIT until 2026-03-23, then GPL-3.0. [CA-LIC] [MS-API]
- **Safety:** no telemetry SDK in Capso, macshot, Snapzy, capcap, Shotnix or Kiri (seen in source). **OhMyShot sends daily usage counts by default** (opt-out). capcap, Kiri and snow-shot releases are **not notarized**. [OM] [CC-SRC] [KI] [SS]
- **The older cross-platform tools fit less well.** Flameshot has no OCR, and its Homebrew cask is disabled because it fails the Gatekeeper check. ksnip has no OCR on macOS, and its last stable release is from 2023. [FS] [FS-CASK] [KS] [KS-API]
- **Ranked by fit:** 1. Capso, 2. macshot, 3. Snapzy, 4. OhMyShot, 5. capcap, 6. Shotnix, 7. BetterShot. The cross-platform tools and the rest come after.

## Search: how wide, and what I found

Sources searched:

- GitHub repository search with about 30 queries, sorted by stars. The tag lists the main ones. [GH-SEARCH]
- awesome-mac README, screenshot and OCR entries marked OSS. [AM]
- AlternativeTo, Shottr alternatives, filter "open source" and "Mac". [ATO]
- Hacker News stories through the Algolia API. Only one hit was a direct "open-source CleanShot alternative" post (Screendrop). [HN-ALG] [HN-SD]
- Homebrew cask API for each candidate. [CA-CASK] [MS-CASK] [SZ-CASK]
- Reddit: a web search found no r/macapps thread I could read. Claims do not depend on Reddit.

I read the LICENSE file of each project in its repo. I did not use a third-party licence list.

## Comparison table

Fit: **Good** = covers the want. **Part** = covers some of it, or needs a setting change. **No** = does not cover it. **?** = unconfirmed.

| Candidate | Licence (OSI) | Stack | Min macOS | Stars | Last commit | Last stable release | Open issues | Want 1 | Want 2 | Want 3 | Notarized | Telemetry |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Capso** | MIT (yes) | Swift 6, SwiftUI | 15 | 1,597 | 2026-12-07 | v1.2.12, 2026-12-07 | 0 | Good | Good | Good | Yes | None seen |
| **macshot** | GPL-3.0 (yes) | Swift, AppKit | 12.3 | 4,517 | 2026-11-24 | v4.4.0, 2026-11-01 | 166 | Good | Good | Good (open macOS 27 bug) | Yes | None |
| **Snapzy** | BSD-3-Clause (yes) | Swift, SwiftUI + AppKit | 13 | 3,704 | 2026-12-09 | v2.2.0, 2026-11-18 | 49 | Part | Good | Good | Yes | None |
| OhMyShot | GPL-3.0 (yes) | Swift 6, SwiftUI + AppKit | 15 (arm64 only) | 754 | 2026-12-09 | v0.9.0, 2026-12-09 | 0 | Good | Good | Good | Yes (script) | **On by default** |
| capcap | MIT (yes) | Swift, AppKit | 14 | 1,153 | 2026-12-09 | 1.7.29, 2026-12-09 | 37 | Good | Good | Good | **No** | None seen |
| Shotnix | MIT (yes) | Swift | 13 | 184 | 2026-12-07 | v0.36.0-beta, 2026-12-05 | 5 | Part | Good | Good | Yes | None seen |
| BetterShot | BSD-3-Clause + AGPL-3.0 parts | Swift, SwiftUI | 14 | 2,486 | 2026-10-24 | v0.5.9, 2026-10-11 | 12 | Part | Good | Good | Yes (README) | None seen |
| snow-shot | GPL-3.0-or-later, Apache-2.0 parts | C++, Qt, Rust | 15 | 8,485 | 2026-12-09 | v1.8.2, 2026-12-09 | 8 | ? | Good | Good | **No** | ? |
| Kiri | MIT (yes) | Tauri 2, Rust, TypeScript | 14 | 624 | 2026-12-08 | v1.7.1, 2026-12-02 | 1 | Part | Part | Good | **No** | None |
| Flameshot | GPL-3.0 (yes) | C++, Qt 6 | 15 (cask) | 31,854 | 2026-12-07 | v15.0.0, 2026-11-07 | 670 | Part | Good | **No** | **No** | Update check on |
| ksnip | GPL-3.0 (yes) | C++, Qt | ? | 3,402 | 2026-10-21 | v1.10.1, **2023-03-15** | 343 | ? | Good | **No** (not on macOS) | ? | ? |

Sources for the table: each row uses the tags of that candidate in the sections below. Stars, dates and issue counts come from the API tags ([CA-API], [MS-API], [SZ-API], [OM-API], [CC-API], [SN-API], [BS-API], [SS-API], [KI-API], [FS-API], [KS-API]).

### Seen, but excluded or out of scope

| Project | Why it is out | Source |
| --- | --- | --- |
| Cap (CapSoftware/Cap), 26,141 stars | Screen recorder first ("open source Loom alternative"). AGPL-3.0 for most code, MIT for some crates. OCR: **unconfirmed** (Capso's comparison table says "No", a third-party claim). | [CAP] [CA] |
| Tendedero, 3,550 stars | MIT for the code, but the name and icon are not licensed. It is a shelf for macOS's own screenshots, not a capture tool. It opens images in Markup. No ScreenCaptureKit code seen. | [TD] |
| Screendrop, 2,574 stars | CC0-1.0. OSI never approved CC0, so it fails the hard rule. Also needs macOS 26.4 or later. | [SD] [OSI-FAQ] |
| MSnip | PolyForm Noncommercial 1.0.0. Not OSI-approved. | [LIC-X] |
| Reticle | MIT with Commons Clause. Not OSI-approved. | [LIC-X] |
| SnapCut (jiuwanzi-hui/Screenshot) | "SnapCut Personal Non-Commercial License 1.0". Not OSI-approved. | [LIC-X] |
| mark-shot | Apache-2.0, but Linux and Windows only. | [MISC] |
| Satty | MPL-2.0, Linux and BSD packages only. | [MISC] |
| Greenshot | GPL-3.0 repo is "Greenshot for Windows". | [MISC] |
| XerahS | GPL-3.0 ShareX port. Its own status table calls macOS "usable; some packaging and colour issues remain". | [MISC] |
| SnapX | GPL-3.0, C#, ShareX fork. Last commit 2026-09-15, last release 2026-02-20. | [MISC] [GH-SEARCH] |
| eSearch | GPL-3.0, Electron. Main target is Linux. | [MISC] |
| TRex | MIT, 1,973 stars. OCR only: no capture editor. It is a possible add-on for want 3, not a full tool. | [MISC] |
| ScreenCap (8tp) | MIT, 8 stars, no releases, commits only from 2026-03-09 to 2026-03-11. | [MISC] [GH-SEARCH] |
| SimplShot | MIT, 49 stars, macOS 14. No OCR in its README. | [MISC] |
| Long tail from awesome-mac and AlternativeTo: Photon, Pinstill, Velinshot, WellSnap, Shutterbar, Sitch, Snappy, Snapora, oneshot, PwrSnap, SnapMark | Each has 0 to 26 stars and one or two contributors. Too small to assess as a base. | [AM] [ATO] [GH-SEARCH] |

## Licence: what it means for snipsnap

| Licence | Use as-is | Fork | Contribute | Candidates |
| --- | --- | --- | --- | --- |
| MIT, BSD-3-Clause | Yes | Yes. A fork can use any licence, also closed. Keep the copyright notice. BSD-3 also forbids use of the authors' names to promote the fork. | Contributions go in under the same licence. | Capso, Snapzy, capcap, Shotnix, Kiri, BetterShot (main part) |
| GPL-3.0 | Yes | Yes. A distributed fork must ship its full source under GPL-3.0. Code copied into snipsnap makes snipsnap GPL-3.0. | Contributions go in under GPL-3.0. | macshot, OhMyShot, Flameshot, ksnip, snow-shot (main part) |
| AGPL-3.0 | Yes | Like GPL-3.0, and network use also counts as distribution. | Same. | Cap; BetterShot's "Cap 3D rendering adaptations" |

Facts from the licence files:

- **Capso** used the Business Source License 1.1 from 2026-04-10. PR #403 changed it to MIT on 2026-11-16 (commit `78fb786`). Code before that commit stays under BSL 1.1. A fork must start at `78fb786` or later. [CA-LIC]
- **macshot** used MIT until commit `e865178` on 2026-03-23 ("Switch license from MIT to GPLv3"). [MS-API]
- **BetterShot** is BSD-3-Clause, plus: "Cap 3D rendering adaptations are AGPL-3.0-only." A fork must keep or remove that part. [BS]
- **snow-shot** is mixed: `snow_shot/` and the root are GPL-3.0-or-later; `snow_draw_engine_qt/`, `ant_design_qt/` and the OCR crate are Apache-2.0. [SS]

## Candidate sections

### 1. Capso (lzhgus/Capso)

Fit:

| Want | Fit | Facts |
| --- | --- | --- |
| 1. Capture flow | Good | Global shortcuts are configurable. [CA] After a capture, a floating "Quick Access" preview gives copy, save, annotate, OCR, pin, and "a dedicated drag handle for sending the fresh screenshot to other apps without saving first". [CA] Defaults: `screenshotAutoSave` = false, `screenshotAutoCopy` = false (seen in source, `AppSettings.swift`). [CA-SRC] History is on by default and keeps a full image file, a thumbnail and an annotation file for one month. A setting turns history off. [CA-SRC] I found no setting that opens the full editor at once after a capture; only `openEditorAfterRecording` exists. [CA-SRC] "Inline edit mode" annotates the area in place. [CA] |
| 2. Annotation | Good | Arrow, rectangle, ellipse, text, freehand, pixelate/blur, crop, highlighter, counter, undo/redo. [CA] |
| 3. OCR | Good | "Instant OCR": select an area, the text goes to the clipboard. "Visual OCR": click text blocks. [CA] It uses Apple Vision in `Packages/OCRKit` (seen in source). [CA-SRC] |

Platform and stack: Swift 6.0 and SwiftUI, macOS 15.0 or later. [CA] All `Package.swift` files set `.macOS(.v15)`. [CA-SRC] The app is a set of Swift packages: CaptureKit, AnnotationKit, OCRKit, EditorKit, ExportKit, HistoryKit and more. [CA-SRC] The README says these are "reusable SPM packages you can drop into your own app". [CA] About 74,000 lines of Swift. [CA-SRC] The cask has no CPU architecture limit. [CA-CASK]

Health:

- 1,597 stars. Created 2026-04-10. Last commit 2026-12-07. 68 releases; last v1.2.12 on 2026-12-07. 22 contributors. [CA-API]
- Open issues: 0. Recent issues: 13 sampled, 13 closed, median time to close 25 hours. [CA-API]
- Main author share: 88 of 107 commits in 90 days (82%). 2 authors with 3 or more commits. [CA-API]

Safety:

- Release is "signed, notarized DMG". [CA] The release workflow calls `notarytool` (seen in source, `.github/workflows/build-release.yml`). [CA-SRC]
- Install: Homebrew cask `capso` (macOS 15 or later, `auto_updates` true), or GitHub Releases. [CA-CASK]
- Network: no telemetry SDK seen. Sparkle update feed at `https://lzhgus.github.io/Capso/appcast.xml`. Optional upload to your own Cloudflare R2 bucket. Optional translation through Google, DeepL, DeepSeek or OpenRouter endpoints (seen in source). [CA-SRC]
- Permissions: Screen Recording; camera and microphone for recording. [CA] Entitlements: audio input, camera, network client; no sandbox key. [CA-SRC]
- Published security advisories: none. [CA-API]

Reliability: no open issues, so no open capture or permission bugs. [CA-API]

Speed and size: DMG 10.2 MB. [CA-API] Memory and start time: **unconfirmed**.

### 2. macshot (sw33tLie/macshot)

Fit:

| Want | Fit | Facts |
| --- | --- | --- |
| 1. Capture flow | Good | A global hotkey (default Cmd+Shift+X, configurable) freezes the screen. You select a region and annotate it in place. Cmd+C copies, Cmd+S saves, Esc cancels, E opens the editor window. [MS] A floating thumbnail gives Copy, Save, Pin, Edit, Upload. [MS] History keeps the last 10 captures in `~/Library/Application Support/com.sw33tlie.macshot/history/` by default (`historySize`, default 10; 0 turns it off). [MS] [MS-SRC] Drag-out code (`NSDraggingSource`) is in 3 files (seen in source). [MS-SRC] |
| 2. Annotation | Good | The richest set: 5 arrow styles, rectangle, ellipse, rich text, pencil, marker, numbered markers, stamps, censor (pixelate, blur, solid, smart erase), auto-redact PII, measure, loupe, spotlight, colour sampler. The editor window has crop, flip and zoom. [MS] |
| 3. OCR | Good, with an open bug | Apple Vision OCR, Quick OCR hotkey (Cmd+Shift+T), translation, QR codes. [MS] `Services/VisionOCR.swift` (seen in source). [MS-SRC] Open issue #539: "OCR stopped working after upgrading to macOS 27" (2026-11-28). [MS-539] |

Platform and stack: Swift and AppKit, "not a web browser in disguise". [MS] `MACOSX_DEPLOYMENT_TARGET = 12.3`. [MS-SRC] Cask needs macOS 12 or later, no architecture limit. [MS-CASK] About 87,000 lines of Swift. Dependencies: Sparkle, Swift-WebP, libwebp. [MS-SRC]

Health:

- 4,517 stars. Created 2026-03-11. Last commit 2026-11-24. Last stable release v4.4.0 on 2026-11-01; beta v4.5.0-beta.2 on 2026-11-14. 38 contributors. [MS-API]
- 59 commits and 13 merged pull requests from 2026-11-09 to 2026-12-09. [MS-API]
- Open issues: 166. Recent issues: 30 sampled (since 2026-11-19), 1 closed, 1 maintainer reply. Triage is slow at the moment. [MS-API]
- Main author share: 172 of 207 commits in 90 days (83%). 4 authors with 3 or more commits. [MS-API]
- SECURITY.md promises a reply "within 48 hours" and uses GitHub private vulnerability reports. [MS]

Safety:

- Notarized: the release workflow calls `notarytool` (seen in source). [MS-SRC] The 4.4.0 release changed the developer signature, so users must grant permissions again. [MS]
- The app target sets `ENABLE_APP_SANDBOX = YES`, and the entitlements file sets `app-sandbox` to true (seen in source). [MS-SRC] It is the only top candidate that is sandboxed.
- Install: Homebrew casks `macshot` and `macshot-offline`, or GitHub Releases. "macshot Offline" is a separate build with all upload and cloud code removed. [MS] [MS-CASK]
- Network: "No telemetry or analytics". Sparkle checks `raw.githubusercontent.com/sw33tLie/macshot/main/appcast.xml`. Uploads to Google Drive, imgbb or S3 only when you ask. [MS] Translation uses `translate.googleapis.com` (seen in source). [MS-SRC]
- Permissions: Screen Recording; Accessibility or Input Monitoring for some features. [MS]
- Published security advisories: none. [MS-API]

Reliability: open issues that contain "crash": 5; "permission": 8. [MS-API] Examples: #569 silent quits from macOS cache deletion; #539 OCR broken on macOS 27. [MS-API] [MS-539]

Speed and size: DMG 8.4 MB (v4.4.0). [MS-API] Memory and start time: **unconfirmed**.

### 3. Snapzy (duongductrong/Snapzy)

Fit:

| Want | Fit | Facts |
| --- | --- | --- |
| 1. Capture flow | Part | Default area hotkey is Cmd+Shift+4. Cmd+Shift+2 is the default for OCR text capture. All hotkeys are configurable. [SZ] A floating Quick Access card gives copy, save, edit, drag and upload. [SZ] The after-capture defaults are `showQuickAccess`, `copyFile` and `save` all on, so a capture goes to the save folder. [SZ] With `save` off, the capture stays in a temp file. Dismiss deletes the temp file; Save moves it to the export folder. [SZ] A drag-out writes a copy to `Captures/PinDrags/`. [SZ] |
| 2. Annotation | Good | Arrows, shapes, text, watermarks, blur, pixelation, on-device redaction of sensitive data, crop, measure, stamps. [SZ] |
| 3. OCR | Good | Apple Vision OCR, or an OpenAI-compatible endpoint that you configure. [SZ] Open bugs: #842 OCR takes about 98 s when the Vision model cache is cold; #847 lower accuracy on mixed CJK and English. [SZ-API] |

Platform and stack: SwiftUI, AppKit, ScreenCaptureKit, Vision, Sparkle; macOS 13.0 or later. [SZ] About 353,000 lines of Swift: the largest codebase here. Dependencies: Sparkle, GRDB, swift-argument-parser, Swift-WebP. [SZ-SRC] Also a CLI helper, a URL scheme and an automation engine. [SZ] Cask has no architecture limit. [SZ-CASK]

Health:

- 3,704 stars. Created 2026-01-15. Last commit 2026-12-09. Last stable v2.2.0 on 2026-11-18; betas almost every day (v2.3.0-beta.19 on 2026-12-09). 40 contributors. [SZ-API]
- Open issues: 49. Recent issues: 16 sampled, 4 closed, median time to close 60 hours. [SZ-API]
- Main author share: 101 of 140 commits in 90 days (72%). 5 authors with 3 or more commits: the widest spread of the top candidates. [SZ-API]

Safety:

- "Snapzy is signed and notarized by Apple." It uses Hardened Runtime and is not sandboxed. [SZ] The release workflow calls `notarytool` (seen in source). [SZ-SRC]
- Install: Homebrew cask `snapzy`, or GitHub Releases. The README also offers `curl ... install.sh | bash`. [SZ] [SZ-CASK]
- Network: "Snapzy collects no telemetry." Uploads only when you ask. Credentials in the Keychain. [SZ] Sparkle feed at `raw.githubusercontent.com/duongductrong/Snapzy/master/appcast.xml`. The entitlements include `network.server` (for the CLI and automation, **unconfirmed**). [SZ-SRC]
- Permissions: Screen Recording; microphone and camera only for recording. [SZ]
- Published security advisories: none. [SZ-API]

Reliability: open performance bugs #832 and #833 (area selection stutters and is not fluid); #726 (scrolling capture lag). [SZ-API]

Speed and size: DMG 60 MB (v2.3.0 betas). [SZ-API] Memory and start time: **unconfirmed**.

### 4. OhMyShot (MMFoundation/OhMyShot)

- Fit: want 1 Good: a Quick Access card to copy, save, mark up, pin, upload or drag out, and drawing "straight on the frozen selection". [OM] Want 2 Good: arrows, shapes, text, highlighter, counters, magnifier, erase, blur, pixelation, crop. [OM] Want 3 Good: Capture Text, a Recognized Text window, tables to CSV, optional on-device model packs. [OM] Vision OCR in `OMSOCR` (seen in source). [OM-SRC] What it writes to disk by default: **unconfirmed** (it has a searchable capture history). [OM]
- Licence GPL-3.0. Swift 6, SwiftUI, AppKit; macOS 15. [OM] [OM-SRC] Cask: arm64 only, macOS 15 or later. [OM-CASK] About 243,000 lines of Swift. Dependencies include `mlx-swift` and KeyboardShortcuts. [OM-SRC]
- Health: 754 stars. Created 2026-10-09 (2 months old). Last commit 2026-12-09. 13 releases; v0.9.0 on 2026-12-09. 0 open issues; recent issues 21 of 21 closed, median 8.5 hours. Main author share 388 of 460 commits (84%). [OM-API]
- Safety: **usage data is on by default since v0.3.0.** It sends one report per UTC day to `www.ohmyshot.org` with feature counts, app and macOS version, chip and settings, under a random daily ID. Opt out in Settings, General, Usage Data. [OM] Endpoint `https://www.ohmyshot.org/api/telemetry` (seen in source, `App/UsageTelemetry+Production.swift`). [OM-SRC] Notarization step in `Scripts/release.sh` (seen in source). [OM-SRC]
- Speed: the README publishes "0 wakeups and 26 MB after launch" while idle. [OM] DMG 15.6 MB. [OM-API]

### 5. capcap (realskyrin/capcap)

- Fit: want 1 Good: double-tap Cmd (or any recorded hotkey) starts a capture; a floating toolbar annotates in place; Enter copies the image to the clipboard; Esc cancels. Save is optional. [CC] Want 2 Good: rectangle, ellipse, arrow, pen, highlighter, mosaic, counter, text. Crop as a user tool: **unconfirmed**. [CC] Want 3 Good: Apple Vision OCR and on-device translation on macOS 15. [CC]
- Licence MIT. Swift and AppKit, macOS 14, "zero third-party dependencies", universal binary. [CC]
- Health: 1,153 stars. Created 2026-03-19. Last commit and release 2026-12-09. 37 open issues; recent issues 9 of 30 closed. Main author share 86 of 121 commits (71%). [CC-API]
- Safety: **not notarized.** The release uses "ONE reusable self-signed certificate". The workflow says "This is NOT a Developer ID cert". [CC-SRC] The README tells users to remove the quarantine flag with `xattr`. [CC] Homebrew only through the author's own tap. [CC] "No telemetry" [CC]; none seen in source. [CC-SRC] Needs Accessibility (for double-tap Cmd) and Screen Recording. [CC]
- Reliability: #224, 300 to 500 MB resident memory on a 5K display after a capture. [CC-API]
- Docs: Chinese first; an English README exists. [CC]

### 6. Shotnix (OMARVII/Shotnix)

- Fit: want 1 Part: a quick access overlay after each capture with copy, save, edit, pin and drag into any app. [SN] History "keeps captures forever by default". [SN] Want 2 Good: arrows, shapes, text, callouts, numbered steps, spotlight, highlighters, blur, pixelate, crop. [SN] Want 3 Good: OCR with tables and links, QR codes. [SN]
- Licence MIT. Swift; macOS 13. About 97,000 lines of Swift. [SN] [SN-SRC]
- Health: 184 stars. Last commit 2026-12-07. Releases are all "beta" (v0.36.0-beta). One author wrote 284 of 285 commits in 90 days. [SN-API]
- Safety: "Signed, notarized, and it updates itself." [SN] No Homebrew cask yet. [SN] Sparkle feed at `shotnix.com`. [SN-SRC]
- Size: "about 11 MB". [SN]

### 7. BetterShot (KartikLabhshetwar/better-shot)

- Fit: want 1 Part: "New installs save screenshots to the Desktop"; you can change it. A floating preview gives copy, save, edit, pin and share. Default hotkey Cmd+Shift+2 opens the capture and recording bar. [BS] Want 2 Good. Want 3 Good (OCR hotkey Cmd+Shift+O). [BS]
- Licence BSD-3-Clause, with AGPL-3.0 parts. [BS] Swift and SwiftUI; macOS 14. It calls `/usr/sbin/screencapture` in 3 files (seen in source). [BS-SRC]
- Health: 2,486 stars. Last commit 2026-10-24. Last release v0.5.9 on 2026-10-11. Recent issues: 18 of 30 closed, median time to close 142 hours. [BS-API]
- Safety: "Outside of sharing, BetterShot only goes online to check GitHub for updates." [BS] Signed and notarized release through `make ship` (maintainer only). [BS] Needs Screen Recording, Accessibility, Input Monitoring, microphone and camera. [BS]
- Size: DMG 36.8 MB (arm64). [BS-API]

### Cross-platform candidates

**snow-shot (mg-chao/snow-shot).** Free, open-source screenshot and recording tool for Windows and macOS: annotation, pins, local OCR, scrolling capture. [SS] macOS 15 or later, Apple silicon and Intel. [SS] Stack: C++ and Qt with Rust crates; OCR is a PaddleOCR crate. [SS] Licence GPL-3.0-or-later, some parts Apache-2.0. [SS] 8,485 stars, last release v1.8.2 on 2026-12-09; one author wrote 495 of the last 500 commits. [SS-API] **Not notarized**: "Self-signing does not provide Apple notarization." [SS] DMG 58.9 MB. [SS-API] Its default capture flow on macOS: **unconfirmed**.

**Kiri (yuxino/Kiri).** Tauri 2 with Rust and TypeScript; macOS 14. [KI-SRC] Text, arrows, mosaic, pins, offline OCR (Apple Vision on macOS through `objc2_vision`). [KI] [KI-SRC] "Finished screenshots go to your clipboard and library": every capture is stored on disk. [KI] MIT. **Not Apple-notarized**; users must click "Open Anyway". [KI] No analytics or telemetry. [KI] DMG 44.5 MB (universal). [KI-API] The Homebrew cask named `kiri` is a different app (`libracoder/kiri`). [KI-API]

**Flameshot (flameshot-org/flameshot).** C++ and Qt 6, GPL-3.0. [FS] Default macOS hotkey Cmd+Shift+X. In-app editing with arrow, text, pixelate and more; Ctrl+C copies. [FS] **No OCR** (no OCR code found by GitHub code search). [FS] `checkForUpdates` is on by default and calls the GitHub releases API. [FS] The Homebrew core cask is **disabled since 2026-09-01: "fails_gatekeeper_check"**. [FS-CASK] The README tells macOS users to run `xattr -rd com.apple.quarantine`. [FS] 670 open issues; #5097 "macOS: capture overlay takes ~3 s to appear". [FS-API] [FS-5097] Two published advisories: a high one for the Windows CLI wrapper, and a low one for a /tmp symlink race. [FS-API] DMG 37.1 MB (arm64). [FS-API]

**ksnip (ksnip/ksnip).** C++ and Qt, GPL-3.0. Annotation with pen, marker, shapes, text, stickers, crop, blur and pixelate. [KS] OCR works through a Tesseract plugin "(Window and Linux/Unix)" only: **no OCR on macOS**. [KS] Last stable release v1.10.1 on 2023-03-15; only "continuous" builds since. [KS-API] The README says "Looking for a Co-Maintainer" and "We have **only one developer**". [KS] 3 commits in 90 days. [KS-API] The cask is still on v1.10.1. [KS-CASK]

## Ranked shortlist

Rank by fit to the three wants first, then licence freedom, safety and health.

| Rank | Candidate | Licence | Stack | Last commit | Want 1 | Want 2 | Want 3 | Main risk |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Capso | MIT (since 2026-11-16) | Swift 6, SwiftUI, macOS 15+ | 2026-12-07 | Good | Good | Good | One main author; licence is 3 weeks old |
| 2 | macshot | GPL-3.0 | Swift, AppKit, macOS 12.3+ | 2026-11-24 | Good | Good | Good (macOS 27 bug open) | Slow issue triage now; GPL for a fork |
| 3 | Snapzy | BSD-3-Clause | Swift, SwiftUI + AppKit, macOS 13+ | 2026-12-09 | Part (saves by default) | Good | Good | Very large codebase; 60 MB; selection lag bugs |
| 4 | OhMyShot | GPL-3.0 | Swift 6, macOS 15+, arm64 | 2026-12-09 | Good | Good | Good | Telemetry on by default; 2 months old |
| 5 | capcap | MIT | Swift, AppKit, macOS 14+ | 2026-12-09 | Good | Good | Good | Not notarized |
| 6 | Shotnix | MIT | Swift, macOS 13+ | 2026-12-07 | Part | Good | Good | One author; no cask |
| 7 | BetterShot | BSD-3 + AGPL parts | Swift, SwiftUI, macOS 14+ | 2026-10-24 | Part | Good | Good | Saves to Desktop; slow replies; mixed licence |

Sources: the candidate sections above.

### Gap per want for the top three

**Capso**

| Want | Gap |
| --- | --- |
| 1 | The result is a Quick Access card, not an editor window. No setting seen to open the editor at once. Default hotkey is not Cmd+Shift+2, but hotkeys are configurable. History keeps a full copy on disk for one month unless you turn history off. [CA] [CA-SRC] |
| 2 | None seen against the list (arrow, text, shapes, blur/pixelate, crop). [CA] |
| 3 | None seen. Vision OCR to clipboard. [CA] [CA-SRC] |
| Other | Needs macOS 15. One main author (82% of commits). The MIT licence is from 2026-11-16 only. [CA] [CA-API] [CA-LIC] |

**macshot**

| Want | Gap |
| --- | --- |
| 1 | The default flow edits on the frozen screen, not in a separate preview window. The editor window is one key away (E). History keeps the last 10 captures on disk unless you set it to 0. [MS] [MS-SRC] |
| 2 | None. It has the most tools. [MS] |
| 3 | Open bug: OCR stopped working on macOS 27 (#539). [MS-539] |
| Other | GPL-3.0: a fork, or code copied into snipsnap, must stay GPL-3.0. 166 open issues; 1 of the last 30 outside issues closed. [MS-API] |

**Snapzy**

| Want | Gap |
| --- | --- |
| 1 | Saves to the save folder by default; turn `save` off to keep captures in a temp file. Cmd+Shift+2 is taken by OCR by default; you can change it. The result is a Quick Access card. [SZ] |
| 2 | None seen. [SZ] |
| 3 | Open OCR speed and accuracy bugs (#842, #847). [SZ-API] |
| Other | 353,000 lines of Swift and a 60 MB DMG: far from "lightest and fastest". Open lag bugs in area selection (#832, #833). [SZ-SRC] [SZ-API] |

## What I could not confirm

- Memory use and start time for every candidate except OhMyShot (its own published numbers) and capcap (one issue report). No independent measurements exist in the sources I read.
- Whether OhMyShot, Shotnix and snow-shot write a capture to disk before the user acts. Their history features suggest it, but I did not trace the code.
- Whether macshot's sandbox setting applies to the shipped release build. The build settings show `ENABLE_APP_SANDBOX = YES` twice and `NO` once; I did not map each to a target.
- Whether capcap has a crop tool for the user.
- Cap's OCR support: only Capso's comparison table says "No".
- Why Snapzy needs the `network.server` entitlement.
- Apple silicon support is confirmed for capcap (universal), Kiri (universal), OhMyShot (arm64 only), Flameshot, BetterShot and snow-shot (separate arm64 builds). For Capso, macshot and Snapzy, the casks set no architecture limit, but I did not inspect the binaries.
- Behaviour on macOS 26 and 27 for each tool, except the open issues named above. I ran no app.
- Reddit threads: none found or readable.

## Sources

Primary, per candidate:

- Capso: https://github.com/lzhgus/Capso (README, source at `c78c73d`, LICENSE history, PR #403), GitHub API, https://formulae.brew.sh/api/cask/capso.json.
- macshot: https://github.com/sw33tLie/macshot (README, PRIVACY.md, SECURITY.md, CHANGELOG.md, source at `4d48901`, issue #539), GitHub API, Homebrew casks `macshot` and `macshot-offline`.
- Snapzy: https://github.com/duongductrong/Snapzy (README, docs/QUICK_ACCESS.md, docs/PREFERENCES.md, source at `89fef07`), GitHub API, Homebrew cask `snapzy`.
- OhMyShot: https://github.com/MMFoundation/OhMyShot (README, source at `ed52b60`), GitHub API, Homebrew cask `ohmyshot`.
- capcap: https://github.com/realskyrin/capcap (README, source at `f246c2c`), GitHub API.
- Shotnix: https://github.com/OMARVII/Shotnix (README, source at `b5f1723`), GitHub API.
- BetterShot: https://github.com/KartikLabhshetwar/better-shot (README, LICENSE, CONTRIBUTING.md, source at `0e005e9`), GitHub API, Homebrew cask `bettershot`.
- Kiri: https://github.com/yuxino/Kiri (README, docs, source at `bc69e2e`), GitHub API.
- snow-shot: https://github.com/mg-chao/snow-shot (README, LICENSE.md, docs-macos-build.md), GitHub API.
- Flameshot: https://github.com/flameshot-org/flameshot (README, `src/utils/confighandler.cpp`, `CMakeLists.txt`, issue #5097, security advisories), GitHub API, Homebrew cask `flameshot`.
- ksnip: https://github.com/ksnip/ksnip (README), GitHub API, Homebrew cask `ksnip`.
- Excluded projects: README and LICENSE files listed in the tag table ([CAP], [TD], [SD], [LIC-X], [MISC]).

Discovery:

- GitHub repository search API, about 30 queries.
- https://github.com/jaywcjlove/awesome-mac
- https://alternativeto.net/software/shottr/?license=opensource&platform=mac
- https://hn.algolia.com/api/v1/search and https://news.ycombinator.com/item?id=48321189
- https://opensource.org/faq (CC0 status)

Secondary, used only to find candidates (no claim depends on them): web search results that pointed to ifun.de, Product Hunt and wearedevelopers.com articles about macshot, Snapzy and Capso.

Not reached, or not used:

- Reddit: no readable thread found.
- GitHub code search hit its rate limit for Cap and Screendrop. Claims about them come from their READMEs only.
