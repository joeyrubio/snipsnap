# Distribution research note

Date: 2026-12-09. Ticket: issue #3, "Signing, permissions and the macOS floor".
Purpose: give the facts for the grilling ticket "Distribution and the macOS floor". This note does not make the decision.
Scope: signing, the Screen Recording permission, the Apple Developer Program, notarization in CI, the App Sandbox, updates and download, and the minimum macOS version.
Stack: not decided. Where a fact is different for native Swift and for Tauri, the note gives both.
Builds on [research/shottr.md](shottr.md). That note already covers the permission list, the Screen Recording APIs and the per-feature API versions. This note does not repeat them.

Note on dates: macOS 27 is out. TelemetryDeck shows macOS 27.0 and 27.2 in November 2026, and Homebrew 6.0.0 adds macOS 27 support. [TD] [HB6] So "current" means macOS 26 and 27, with macOS 15 still in use. This Mac runs macOS 26.5.1.

## How to read the source tags

Each claim has a tag. Each tag is one URL.

| Tag | URL |
| --- | --- |
| [DR] | https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements (TN3127, Inside Code Signing: Requirements) |
| [TN2206] | https://developer.apple.com/library/archive/technotes/tn2206/_index.html (macOS Code Signing In Depth, archived) |
| [F-ADHOC] | https://developer.apple.com/forums/thread/795739 (Apple DTS answer, Aug 2025) |
| [F-BUILD] | https://developer.apple.com/forums/thread/819406 (Apple DTS reply, Mar 2026, macOS 26) |
| [F-BUNDLE] | https://developer.apple.com/forums/thread/807898 (Apple DTS reply, Nov 2025, macOS 26.1) |
| [F-RESP] | https://developer.apple.com/forums/thread/698337 (Apple DTS answer, Jan 2022, "responsible code") |
| [F-DEVID] | https://developer.apple.com/forums/thread/774924 (Apple DTS answer, Feb 2025, which identity for which build) |
| [F-CARE] | https://developer.apple.com/forums/thread/732320 (Apple DTS, "The Care and Feeding of Developer ID", revised 2026-09-29) |
| [A-PCC] | https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.persistent-content-capture |
| [A-PICK] | https://developer.apple.com/documentation/screencapturekit/sccontentsharingpicker |
| [A-PRE] | https://developer.apple.com/documentation/coregraphics/cgpreflightscreencaptureaccess() |
| [ENROLL] | https://developer.apple.com/programs/enroll/ |
| [CMP] | https://developer.apple.com/support/compare-memberships/ |
| [A-DEVID] | https://developer.apple.com/help/account/certificates/create-developer-id-certificates/ |
| [A-NOTE] | https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution |
| [A-NWF] | https://developer.apple.com/documentation/security/customizing-the-notarization-workflow |
| [A-HR] | https://developer.apple.com/documentation/security/hardened-runtime |
| [A-GK] | https://support.apple.com/en-us/102445 (Safely open apps on your Mac) |
| [NT] | `xcrun notarytool submit --help` on this Mac (Command Line Tools) |
| [A-SBX] | https://developer.apple.com/documentation/security/app-sandbox |
| [SBX-DATA] | https://developer.apple.com/documentation/security/protecting-user-data-with-app-sandbox |
| [SBX-FILES] | https://developer.apple.com/documentation/security/accessing-files-from-the-macos-app-sandbox |
| [A-BID] | https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleidentifier |
| [A-BVER] | https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleversion |
| [A-SVER] | https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleshortversionstring |
| [A-LSMIN] | https://developer.apple.com/documentation/bundleresources/information-property-list/lsminimumsystemversion |
| [A-SSM] | https://developer.apple.com/documentation/screencapturekit/scscreenshotmanager |
| [A-RECT] | https://developer.apple.com/documentation/screencapturekit/scscreenshotmanager/captureimage(in:completionhandler:) |
| [A-SHOT26] | https://developer.apple.com/documentation/screencapturekit/scscreenshotmanager/capturescreenshot(rect:configuration:completionhandler:) |
| [A-CFG26] | https://developer.apple.com/documentation/screencapturekit/scscreenshotconfiguration |
| [A-OCR] | https://developer.apple.com/documentation/vision/recognizetextrequest |
| [A-ANALYZER] | https://developer.apple.com/documentation/visionkit/imageanalyzer |
| [GH-SIGN] | https://docs.github.com/en/actions/how-tos/deploy/deploy-to-third-party-platforms/sign-xcode-applications |
| [GH-BILL] | https://docs.github.com/en/billing/concepts/product-billing/github-actions |
| [GH-26] | https://github.blog/changelog/2026-02-26-macos-26-is-now-generally-available-for-github-hosted-runners/ |
| [GH-MIG] | https://github.blog/changelog/2026-05-14-github-actions-upcoming-image-migrations |
| [TAURI-SIGN] | https://v2.tauri.app/distribute/sign/macos/ |
| [TAURI-BUNDLE] | https://v2.tauri.app/distribute/macos-application-bundle/ |
| [TAURI-UPD] | https://v2.tauri.app/plugin/updater/ |
| [SPK-DOC] | https://sparkle-project.org/documentation/ |
| [SPK-PUB] | https://sparkle-project.org/documentation/publishing/ |
| [SPK-SBX] | https://sparkle-project.org/documentation/sandboxing/ |
| [SPK-README] | https://github.com/sparkle-project/Sparkle (README; latest release 2.10.1, 2026-10-25) |
| [HB5] | https://brew.sh/2025/11/12/homebrew-5.0.0 |
| [HB6] | https://brew.sh/2026/06/11/homebrew-6.0.0/ |
| [HB-ACC] | https://docs.brew.sh/Acceptable-Casks |
| [HB-POL] | https://docs.brew.sh/Package-Acceptance-Policy |
| [HB-CASK] | https://docs.brew.sh/Cask-Cookbook |
| [HB-TAP] | https://docs.brew.sh/How-to-Create-and-Maintain-a-Tap |
| [TD] | https://telemetrydeck.com/survey/apple/macOS/versions/ (page and its CSV, data to the week of 2026-11-30) |
| [WK] | https://bugs.webkit.org/show_bug.cgi?id=277564 (build error text for `CGWindowListCreateImage` on the macOS 15 SDK) |
| [6C] | https://sixcolors.com/post/2025/06/macos-tahoe-is-the-last-release-to-support-intel/ |
| [9TO5] | https://9to5mac.com/2024/08/14/macos-sequoia-screen-recording-prompt-monthly/ |
| [MR] | https://macrumors.com/2024/10/07/apple-screen-recording-popup-update |
| [SHOTTR] | [research/shottr.md](shottr.md) (its own tags give the first source) |

Words used for confidence:

- No mark: a primary source says it.
- "Secondary": only a news site or a user report says it.
- **Unconfirmed**: I found no source, or only one weak source. Some of these are my inference from other facts. The text says so.

## Summary

- macOS remembers a Screen Recording grant by the app's **designated requirement** (DR), which the code signature holds. Ad-hoc signing gives a DR that is tied to one exact build. So every ad-hoc rebuild looks like a new app and loses the grant. [DR] [F-ADHOC] [F-BUILD]
- An **Apple Development** certificate keeps the grant from build to build. A free Apple Account can get one through Xcode. A self-signed certificate also gives a stable DR, but no Apple source says that TCC accepts it. [DR] [F-ADHOC] [CMP] [TN2206]
- A dev build (Apple Development) and a release build (Developer ID) have different DRs. The system prompts again when you change from one to the other. [DR]
- **Developer ID and notarization need the paid Apple Developer Program**: 99 USD per year. Without them, a downloaded app opens only after "Open Anyway" in System Settings. [ENROLL] [CMP] [A-NOTE] [A-GK]
- Notarization works on GitHub-hosted macOS runners with `notarytool`. Standard runners are free on a public repo. [A-NWF] [GH-BILL]
- The **App Sandbox is required only for the Mac App Store**. Notarization requires the Hardened Runtime, not the sandbox. [A-SBX] [A-NOTE] [A-HR]
- Sparkle (Swift), the Tauri updater and a Homebrew cask each need a fixed bundle ID, a clear version scheme and a signed, notarized build. The official Homebrew cask repo disables casks that fail Gatekeeper from September 2026. [SPK-DOC] [TAURI-UPD] [HB5] [HB6]
- macOS floor: 14 gives full-display capture, 15.2 gives one-call area capture and the new Vision OCR, 26 gives `SCScreenshotConfiguration`. In TelemetryDeck's sample (week of 2026-11-30), macOS 26 and 27 together are about 92.6%, and 15.6 to 15.8 are 7.4%. [A-SSM] [A-RECT] [A-OCR] [A-CFG26] [TD]

## 1. Screen Recording permission across rebuilds

### How macOS ties the grant to an app

- macOS tracks code identity with the code's designated requirement (DR). The DR says: "If you see me again, here's how you tell it's really me." [DR]
- "Ad hoc signed code does not include a stable DR, and thus macOS is unable to tell that version N+1 of your app is the 'same code' as version N." (Apple DTS, Aug 2025) [F-ADHOC]
- TN3127 gives the same example for the microphone: "If you tweak the code and run it again, macOS repeats that prompt." Unsigned code has no DR. Ad-hoc code ("Sign to Run Locally" in Xcode) has a DR that is tied to that one version. [DR]
- A developer on macOS 26 lost the ScreenCaptureKit grant after every Xcode build. `CGPreflightScreenCaptureAccess()` returned false. A change of the Debug signing identity to "Apple Development" fixed it. Apple DTS agreed with the cause (Mar 2026). [F-BUILD]
- **Bundle ID:** the DR contains the code signing identifier, which is the bundle ID for an app. The bundle ID also "validates an app's signature". [DR] [A-BID] So a change of bundle ID is a new app for TCC. This last step is my inference from the DR text. **Unconfirmed** as an Apple statement for Screen Recording.
- **Path:** I found no Apple document that says TCC uses the app path. Shottr's FAQ reports that a copy run from the DMG, or a moved copy, can get the grant in place of the real copy, and captures are then empty. [SHOTTR] Treat the path rule as **unconfirmed**. The safe rule: keep one copy, in `/Applications`.
- **Responsible process:** TCC has the idea of "responsible code". [F-RESP] On macOS 26.1, a plain executable (not in an `.app` bundle) does not show in the Screen Recording list. When Terminal or VS Code starts it, the parent app shows in the list. Apple DTS called the missing entry a bug (Nov 2025). [F-BUNDLE]

### Default DR per signing identity

| Identity | DR, short form | Stable across rebuilds? | Source |
| --- | --- | --- | --- |
| Ad-hoc ("Sign to Run Locally", `codesign -s -`) | Tied to this exact build | No | [DR] [F-ADHOC] |
| Self-signed certificate (made in Keychain Access) | Identifier and the certificate | Yes for the DR. Apple says self-signed identities "work by default" for subsystems that check only stability. No source says that TCC is one of them. **Unconfirmed** for Screen Recording. | [TN2206] |
| Apple Development | Identifier, Apple anchor, leaf common name "Apple Development: …", Apple WWDR issuer | Yes, while you use the same certificate name | [DR] [F-BUILD] |
| Developer ID Application | Identifier, Apple anchor, Developer ID issuer and leaf markers, Team ID | Yes | [DR] |
| Mac App Store (Apple re-signs) | Xcode makes it compatible with the Developer ID DR | Yes. A Mac App Store copy and a Developer ID copy share grants when Xcode signs both. | [DR] |

Notes:

- The Apple Development DR is "very different" from the Developer ID DR. If you run a dev build and then a Developer ID build, "the system will display a prompt". [DR]
- Apple DTS says: use Apple Development during development, Developer ID for direct distribution. Do not use Developer ID for at-desk builds: "The system expects Developer ID builds to be notarised", and "If a Developer ID build escapes into the real world, it's indistinguishable from one of your shipping products." [F-ADHOC] [F-DEVID]
- Design option (**unconfirmed**, no source tested it): give the dev build its own bundle ID, for example with a `.dev` suffix. Then the dev build and the installed release build each keep their own grant on the same Mac, and they do not ask again each time you change between them.

### Per stack

| Topic | Native Swift (Xcode) | Tauri |
| --- | --- | --- |
| Where to set the identity | Build Settings, Code Signing Identity, Debug: "Apple Development", with a team selected. [F-BUILD] | `bundle > macOS > signingIdentity` in `tauri.conf.json`, or `APPLE_SIGNING_IDENTITY`. `"-"` means ad-hoc. [TAURI-SIGN] |
| Dev run | Xcode runs the built `.app` bundle. | `tauri dev` runs the dev binary. I found no Tauri document that says if it is in an `.app` bundle. If it is not, the grant goes to Terminal or the editor, not to the app (see [F-BUNDLE]). **Unconfirmed**. A test is needed: build a signed bundle and run that for capture work. |
| Ad-hoc risk | Xcode's "Sign to Run Locally" is ad-hoc. Change it. [DR] | Tauri's docs present ad-hoc as the no-account option. Ad-hoc loses the grant on each build. [TAURI-SIGN] [F-ADHOC] |

### The recurring prompt on macOS 15 and later

- macOS 15 shows a repeat Screen Recording prompt, monthly. macOS 15.1 shows it less often for apps that the user uses often. These are secondary sources, and the Shottr note already lists them. [9TO5] [MR] [SHOTTR]
- The prompt also comes for apps that use only ScreenCaptureKit (secondary, developer reports). [9TO5]
- I found no Apple document that gives the current interval on macOS 26 or 27, or that says Apple removed the prompt. **Unconfirmed**.
- The `com.apple.developer.persistent-content-capture` entitlement (macOS 14.4+) "enables VNC apps to view and record the screen". You must ask Apple for it with a form. Its documentation names only VNC apps. [A-PCC] I found no Apple statement that a screenshot tool can get it, or that it stops the prompt. **Unconfirmed**.
- `SCContentSharingPicker` (macOS 14+) is a system picker for content to capture. [A-PICK] It selects windows, apps or displays, not a free rectangle. I found no Apple source that says it avoids the monthly prompt. **Unconfirmed**.
- Do not use the old CoreGraphics capture calls. `CGWindowListCreateImage` is "obsoleted in macOS 15.0" in the SDK, and the build fails (secondary: WebKit build log). [WK] Tauri: check that any Rust capture crate uses ScreenCaptureKit. Whether the old call still works at run time from Rust is **unconfirmed**.

## 2. Apple Developer Program

### Cost

- 99 USD per membership year. Prices can be in local currency. Nonprofits, schools and government bodies can ask for a fee waiver. [ENROLL]
- An individual can enroll. You need an Apple Account with two-factor authentication. You must give your personal legal name. The App Store shows it as the seller name. [ENROLL] Developer ID certificates also carry a name, but I did not find an Apple page that says which name the Gatekeeper dialog shows. **Unconfirmed**.

### What needs the paid program

| Item | Needs paid program? | Source |
| --- | --- | --- |
| Developer ID Application certificate | Yes. Only the Account Holder role can create one. Up to 5 per team. | [CMP] [A-DEVID] |
| Notarization | Yes. Notarization requires a Developer ID certificate. Apple Development, ad-hoc and local certificates are not accepted. | [A-NOTE] [TAURI-SIGN] |
| Mac App Store | Yes (App Store Connect). | [CMP] |
| Apple Development certificate through Xcode (Personal Team) | No. A free Apple Account can sign in Xcode. Free limits: 10 App IDs and 3 devices, which expire after 7 days. | [CMP] |
| Ad-hoc or self-signed signing | No. | [DR] [TN2206] |

Open point: does the free Personal Team 7-day limit affect a Mac app that needs no provisioning profile? I found no source. **Unconfirmed**.

### What works without the paid program

- Joel can build, sign with Apple Development (free Personal Team) and run the app on his own Mac. The grant stays across rebuilds. [CMP] [F-BUILD]
- Other users can download an app that is not notarized. Gatekeeper blocks the first launch. The user must open System Settings, Privacy & Security, and click "Open Anyway". [A-GK]
- Since macOS 10.15, Gatekeeper requires notarization by default for software from the internet. [A-GK] [A-NOTE]
- Tauri's docs say that Apple silicon requires code signing for apps from the internet, and that an ad-hoc signature meets this. Ad-hoc does not remove the "Open Anyway" step. [TAURI-SIGN]

### What happens if the membership ends

- "If your membership expires, users can still download, install, and run your applications that are signed with Developer ID." You need a membership to get a new certificate for updates. [A-DEVID]
- An app signed while the certificate was valid keeps running after the certificate expires. A revoked certificate stops the app. [A-DEVID]
- Apple DTS: Developer ID identities are "precious". Export a `.p12` backup each time you make one. Give CI access only to the release people. [F-CARE] [F-DEVID]

## 3. Notarization in CI (GitHub Actions)

### Steps

1. Import the Developer ID `.p12` into a temporary keychain on the runner: `security create-keychain`, `set-keychain-settings -lut 21600`, `unlock-keychain`, `import … -t cert -f pkcs12`, `set-key-partition-list -S apple-tool:,apple:`, `list-keychain -d user -s`. [GH-SIGN]
2. Sign with Developer ID, the Hardened Runtime on, and a secure timestamp. Do not include `com.apple.security.get-task-allow`. [A-NOTE]
3. Package. The notary service accepts ZIP, UDIF disk images and flat installer packages. Make a ZIP with `ditto -c -k --keepParent`. [A-NWF]
4. Submit: `xcrun notarytool submit <file> --wait`. It usually takes less than an hour. Use `notarytool log <id>` to see errors. [A-NWF] [A-NOTE]
5. Staple: `xcrun stapler staple` on the `.app`, the DMG or the package. You cannot staple a ZIP. Staple the items inside, then zip again. [A-NWF]

Authentication options for `notarytool`: [NT] [A-NWF]

- App Store Connect API key: `--key` (path to the `.p8` file), `--key-id`, `--issuer`. Good for CI, because no person's password is in the secret.
- Apple ID: `--apple-id`, `--password` (an app-specific password, because 2FA is on), `--team-id`.
- `--keychain-profile`, made once with `notarytool store-credentials`. Good for a local Mac.

### Secrets per stack

| Purpose | Native Swift (GitHub's example names) | Tauri (`tauri-action` names) |
| --- | --- | --- |
| Signing certificate | `BUILD_CERTIFICATE_BASE64`, `P12_PASSWORD` [GH-SIGN] | `APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_SIGNING_IDENTITY` [TAURI-SIGN] |
| Temporary keychain | `KEYCHAIN_PASSWORD` [GH-SIGN] | `KEYCHAIN_PASSWORD` [TAURI-SIGN] |
| Notary, API key | Your own names for the `.p8` content, key ID and issuer ID [NT] | `APPLE_API_KEY`, `APPLE_API_ISSUER`, `APPLE_API_KEY_PATH` [TAURI-SIGN] |
| Notary, Apple ID | Your own names [NT] | `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID` [TAURI-SIGN] |
| Update signing | Sparkle EdDSA private key (from `generate_keys`) [SPK-DOC] | `TAURI_SIGNING_PRIVATE_KEY`, optional `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` [TAURI-UPD] |

GitHub's example also uses a provisioning profile secret. That is for apps that need one. A Developer ID app without advanced capabilities has no Developer ID provisioning profile. [GH-SIGN] [A-DEVID]

On a public repo, GitHub does not give secrets to workflows that pull requests from forks start. I did not check this in a GitHub document in this session. **Unconfirmed**. Put the release job on tags or on pushes to `main` only.

### Runner minutes and images

- Public repo: "standard GitHub-hosted runners" are free. Larger runners "are billed for public repositories". [GH-BILL]
- For comparison, a private repo pays 0.062 USD per minute for a standard macOS runner. [GH-BILL]
- `macos-26` is a standard arm64 runner. `macos-26-intel` is a standard x64 runner. `macos-26-xlarge` and `macos-26-large` are larger runners (billed). [GH-26]
- `macos-latest` moved from macOS 15 to macOS 26, from 2026-06-15 over 30 days. `macos-15` stays as a label. [GH-MIG]
- Tauri's example uses a matrix for `aarch64-apple-darwin` and `x86_64-apple-darwin` on `macos-latest`. [TAURI-SIGN]

## 4. App Sandbox

### Is it needed outside the Mac App Store?

- No. "To distribute a macOS app through the Mac App Store, you must enable the App Sandbox capability." [A-SBX] Notarization requires the Hardened Runtime and a Developer ID signature. It does not require the sandbox. [A-NOTE] [A-HR]
- Shottr ships sandboxed outside the Mac App Store, with a `com.apple.screencapture.interactive` exception. [SHOTTR]

### What it costs a screenshot tool

| Area | Effect in the sandbox | Source |
| --- | --- | --- |
| Screen capture | Works. Shottr is sandboxed and uses ScreenCaptureKit. | [SHOTTR] |
| Global hotkeys | The KeyboardShortcuts package works in the sandbox. | [SHOTTR] |
| Save to a folder | A Save panel gives access at once. To write to that folder after a relaunch, store a security-scoped bookmark (`withSecurityScope`) and call `startAccessingSecurityScopedResource()` before each use. Recreate the bookmark when it is stale. | [SBX-FILES] |
| Drag-out with a file promise | Shottr is sandboxed and has drag-out. I found no Apple page on file promises in the sandbox. Details **unconfirmed**. | [SHOTTR] |
| Files and history cache | The app gets its own container. It has no free access to the home folder. | [SBX-DATA] |
| Scrolling capture (later) | The sandbox forbids "accessibility APIs in assistive apps". | [SBX-DATA] |
| Sparkle | A sandboxed app needs the Installer XPC Service, `SUEnableInstallerLauncherService = YES`, and mach-lookup temporary exception entitlements for `$(PRODUCT_BUNDLE_IDENTIFIER)-spks` and `-spki`. Not needed without the sandbox. | [SPK-SBX] |
| Tauri | Set `com.apple.security.app-sandbox` in an `Entitlements.plist` and point `bundle > macOS > entitlements` at it. | [TAURI-BUNDLE] |

Benefit: the sandbox limits the damage "if an app becomes compromised". [A-SBX] For a public app with screen access, this is a trust point. Users raised trust worries about Shottr's screen access. [SHOTTR]

Whether a Tauri webview app runs without problems in the sandbox is **unconfirmed**. I found no Tauri page that covers it beyond the entitlements file.

## 5. Updates and download

### Options

| Option | What it needs | Notes | Source |
| --- | --- | --- | --- |
| Plain DMG on a download page | Developer ID signature, notarization, staple to the DMG. | No update channel. The user downloads each new version. Without notarization, users must use "Open Anyway". | [A-NOTE] [A-NWF] [A-GK] |
| Sparkle 2 (native Swift) | `SUFeedURL` (appcast URL), `SUPublicEDKey`, an EdDSA key pair from `generate_keys` (once), `generate_appcast` over a folder of archives. Archive: `.dmg`, `.zip`, `.tar.*` or `.aar`. | Sparkle compares `CFBundleVersion`. `sparkle:shortVersionString` holds the human version. Only static files on a web server are needed. Runtime: macOS 12+ on 2.x. Sparkle asks for Developer ID signing and notarization "if possible". `generate_appcast` makes delta updates. | [SPK-DOC] [SPK-PUB] [SPK-README] |
| Tauri updater plugin | A key pair from `tauri signer generate`, `pubkey` in `tauri.conf.json`, `TAURI_SIGNING_PRIVATE_KEY` at build time, `createUpdaterArtifacts: true`. Endpoint: a static JSON file or a server. | macOS artifact: `myapp.app.tar.gz` and a `.sig` file. The version must be SemVer. If you lose the private key, you cannot ship updates to current users. The page does not say if Apple signing is needed. | [TAURI-UPD] |
| Homebrew cask, official `homebrew/cask` | Must pass Gatekeeper. Must work on the latest major macOS. Notability: 75 stars (or 30 forks or 30 watchers). A self-submission by the repo owner needs 225 stars (or 90 forks or 90 watchers). | Homebrew 5.0.0 deprecated casks without code signing. Casks that fail Gatekeeper checks are to be disabled in September 2026 (Homebrew 6.0.0 confirms the plan). `--no-quarantine` is deprecated. | [HB-ACC] [HB-POL] [HB5] [HB6] |
| Homebrew cask, own tap | A repo named `homebrew-<name>` with a `Casks` folder. | Users must trust a third-party tap first (`brew trust --tap`). The Gatekeeper rule above applies to `homebrew/cask`. I found no rule for own taps. | [HB-TAP] [HB6] |

Cask details: use `auto_updates true` when the app has a working "Check for Updates…" that downloads and installs. Declare the minimum macOS with `depends_on macos:`. Use a `sha256` checksum. [HB-CASK]

### What each option needs from Phase 1

| Need | DMG | Sparkle | Tauri updater | Homebrew cask |
| --- | --- | --- | --- | --- |
| Final bundle ID | Yes (TCC grant, defaults) | Yes | Yes | Yes |
| Version scheme | `CFBundleShortVersionString` = three integers [A-SVER] | Increase `CFBundleVersion` each release; Sparkle compares it [SPK-DOC] [A-BVER] | SemVer [TAURI-UPD] | Any `version` string [HB-CASK] |
| Developer ID and notarization | Yes, for users without "Open Anyway" | Asked for | Not stated | Yes for `homebrew/cask` |
| Hosted file | The DMG | Appcast XML plus archives | JSON plus `.tar.gz` and `.sig` | The DMG or ZIP URL |
| Long-lived secret | Developer ID `.p12` | Plus the EdDSA private key | Plus the Tauri updater key | None extra |

Apple's version rules: `CFBundleShortVersionString` must be three period-separated integers. `CFBundleVersion` is one to three integers. "For macOS apps, increment the build version before you distribute a build." [A-SVER] [A-BVER] A SemVer string such as `1.4.2` fits all four options. Pre-release tags such as `1.4.2-beta.1` do not fit Apple's numeric rule. This last point is my inference from the two Apple pages.

## 6. The macOS floor

### What each version gives

| API or feature | First macOS | Use in snipsnap | Source |
| --- | --- | --- | --- |
| VisionKit `ImageAnalyzer` and `ImageAnalysisOverlayView` (Live Text) | 13.0 | Select text in the image | [A-ANALYZER] |
| `SCScreenshotManager`, `captureImage(contentFilter:configuration:)` | 14.0 | Capture a full display, then crop | [A-SSM] |
| `SCContentSharingPicker` | 14.0 | System content picker (not a free rectangle) | [A-PICK] |
| Vision `RecognizeTextRequest` (Swift API) | 15.0 | OCR. The older `VNRecognizeTextRequest` works from 10.15. | [A-OCR] [SHOTTR] |
| `SCScreenshotManager.captureImage(in:)` | 15.2 | Capture a rectangle in global points, across displays, in one call | [A-RECT] |
| `SCScreenshotConfiguration`, `captureScreenshot(rect:configuration:)` | 26.0 | Output type, `fileURL`, `showsCursor`, `ignoreShadows`, `ignoreClipping`, `includeChildWindows`, dynamic range, `sourceRect`, `destinationRect` | [A-CFG26] [A-SHOT26] |
| Anything new for screenshots in macOS 27 | none found | | **Unconfirmed** |

Per stack:

- Native Swift uses all rows directly. Guard newer calls with `if #available`.
- Tauri needs Rust bindings for ScreenCaptureKit and Vision. Live Text is a native AppKit view; the brief says Tauri cannot use it. [SHOTTR] The floor question is the same for both stacks, because both call the same Apple APIs.
- Set the floor in `LSMinimumSystemVersion`. [A-LSMIN] Tauri's default is macOS 10.13. Set `bundle > macOS > minimumSystemVersion`. [TAURI-BUNDLE]

### Intel Macs

- macOS 26 is the last release for Intel Macs (secondary: Apple announced it at WWDC 2025). [6C]
- Homebrew 6.0.0: "macOS 27 (Golden Gate) drops Intel support". Homebrew moves Intel to Tier 3 in September 2026. [HB6] [HB5]
- So a floor of macOS 27 means Apple silicon only. A floor of 26 or lower keeps late Intel Macs. A universal build is then needed. GitHub has an Intel runner (`macos-26-intel`). [GH-26]

### Share of Macs per version

Source: TelemetryDeck CSV, week of 2026-11-30. The data has only the top 10 minor versions per week. So the shares below are shares of those top 10, not of all Macs. The sample is apps that use TelemetryDeck. The page links to a note on its biases. [TD]

| Major version | Share, week of 2026-11-30 | Share, week of 2026-06-01 |
| --- | --- | --- |
| macOS 26 (26.3 to 26.7) | 62.4% | 83.4% |
| macOS 27 (27.0, 27.2) | 30.2% | not out |
| macOS 15 (15.6, 15.7, 15.8) | 7.4% | 15.6% |
| macOS 14 | not in top 10 (below 1.1%) | 1.0% |
| macOS 15.0 to 15.1 | not in top 10 (below 1.1%) | not in top 10 |

Reading: a floor of 15.2 loses almost nobody in this sample. A floor of 26 loses about 7%. A floor of 27 loses about 70% today. StatCounter and others do not split macOS versions in a useful way for this. I did not use them.

## Options for the grilling ticket

These are the main choices. This note does not pick one.

| Choice | Options | Trade-off |
| --- | --- | --- |
| Membership | (a) Join now. (b) Join at the public release. (c) Never; ship un-notarized. | (a) Notarized builds from Phase 1, 99 USD per year. (b) Free until then; the CI notarize step stays off. (c) Users must use "Open Anyway"; no `homebrew/cask`. |
| Dev signing | Apple Development (free Personal Team or paid team), or a self-signed certificate. | Apple Development is the Apple-backed path. Self-signed is not confirmed for TCC. |
| Sandbox | On or off. | On: bookmarks code, Sparkle XPC set-up, no Accessibility for scrolling capture; better trust; Mac App Store stays possible. Off: simpler. |
| Update path | Sparkle (Swift) or Tauri updater; plus or minus a cask. | Both need a long-lived private key and hosting. A cask in `homebrew/cask` needs notarization and 225 stars for a self-submission. |
| Floor | 14, 15.2, 26 or 27. | Higher floor: fewer code paths, fewer users. 15.2 gives the one-call area capture and the new OCR API with almost no user loss in the sample. 27 drops Intel. |

## What Phase 1 must do now so the public release needs no rework

1. **Choose the final bundle ID now and never change it.** The TCC grant, Sparkle, the cask and user defaults all depend on it. Use reverse-DNS form with only letters, digits, hyphens and periods. [A-BID] [DR]
2. **Never use ad-hoc signing, also not for dev builds.** Sign every build with a stable identity (Apple Development). This keeps the Screen Recording grant across rebuilds. [F-ADHOC] [F-BUILD]
3. **Run capture work only from a signed `.app` bundle** in one place (`/Applications` for the installed copy). For Tauri, test early where `tauri dev` puts the grant. [F-BUNDLE] [SHOTTR]
4. **Turn on the Hardened Runtime from the first commit.** Keep `get-task-allow` out of release builds. Notarization needs both. [A-NOTE] [A-HR]
5. **Fix the version scheme:** `CFBundleShortVersionString` = `MAJOR.MINOR.PATCH`, `CFBundleVersion` = a build number that only goes up (for example, the CI run number). [A-SVER] [A-BVER] [SPK-DOC] [TAURI-UPD]
6. **Use only ScreenCaptureKit for capture.** No `CGWindowListCreateImage` or other old CoreGraphics calls, also not inside a Rust crate. [WK]
7. **Check the permission at launch with `CGPreflightScreenCaptureAccess()`** and show a clear recovery screen when capture fails. Users will see the permission break (a moved copy, a monthly prompt). [A-PRE] [SHOTTR]
8. **Set `LSMinimumSystemVersion` to the chosen floor at once,** and wrap newer APIs in availability checks. [A-LSMIN]
9. **Put all file writes behind one small save module.** Then security-scoped bookmarks can go in later if the sandbox comes on. [SBX-FILES]
10. **Build and sign in CI from Phase 1** on a GitHub-hosted macOS runner. Keep the notarize and staple steps in the workflow, gated on the secrets, so they turn on with no rewrite. Release jobs run on tags or `main`, not on fork pull requests. [GH-SIGN] [A-NWF] [GH-BILL]
11. **Make the update signing key once and back it up offline,** with the Developer ID `.p12` when it exists. A lost key blocks updates to current users. [TAURI-UPD] [SPK-DOC] [F-CARE]
12. **Pick a stable URL for the appcast or update JSON** (for example, GitHub Pages or release assets) before the first public build. The URL goes inside the app. [SPK-DOC] [TAURI-UPD]

## Unconfirmed points

- Whether TCC uses the app path (only Shottr's FAQ says copies matter).
- Whether a self-signed certificate keeps the Screen Recording grant (TN2206 says self-signed DRs are stable in general).
- Whether a separate dev bundle ID avoids prompts when you change between dev and release builds.
- The current recurring-prompt interval on macOS 26 and 27, and whether `SCContentSharingPicker` or the VNC entitlement avoids it.
- Whether `tauri dev` runs the app from an `.app` bundle, and so where the grant goes in Tauri dev.
- Whether the free Personal Team 7-day limit affects a Mac app without a provisioning profile.
- Which name the Gatekeeper dialog shows for an individual's Developer ID app.
- Whether fork pull requests get secrets on a public repo (I know of the rule but did not check the GitHub page).
- File promises (drag-out) in the sandbox, and Tauri in the sandbox.
- Any new screenshot API in macOS 27.

## Sources

Apple, primary:

- TN3127 and TN2206 (code signing requirements, self-signed identities).
- Apple Developer Forums answers by Apple DTS (Quinn "The Eskimo!"): threads 795739, 819406, 807898, 698337, 774924, 732320.
- Apple Developer Program pages: enroll, compare memberships, create Developer ID certificates.
- Apple documentation: notarizing, customizing the notarization workflow, Hardened Runtime, App Sandbox, protecting user data with App Sandbox, accessing files from the sandbox, Info.plist keys (`CFBundleIdentifier`, `CFBundleVersion`, `CFBundleShortVersionString`, `LSMinimumSystemVersion`), ScreenCaptureKit (`SCScreenshotManager`, `captureImage(in:)`, `captureScreenshot(rect:configuration:)`, `SCScreenshotConfiguration`, `SCContentSharingPicker`), Vision `RecognizeTextRequest`, VisionKit `ImageAnalyzer`, the persistent content capture entitlement, `CGPreflightScreenCaptureAccess()`.
- Apple Support 102445 (Gatekeeper, "Open Anyway").
- `notarytool` help text from this Mac's Command Line Tools.

Tools and services, primary:

- GitHub Docs: signing Xcode apps on runners; Actions billing. GitHub changelog: macOS 26 GA (2026-02-26), image migrations (2026-05-14).
- Tauri v2 docs: macOS signing, macOS bundle, updater plugin.
- Sparkle docs: setup, publishing, sandboxing; Sparkle README on GitHub.
- Homebrew: 5.0.0 and 6.0.0 release notes; Acceptable Casks; Package Acceptance Policy; Cask Cookbook; How to Create and Maintain a Tap.
- TelemetryDeck macOS versions survey page and its CSV.

Secondary:

- Six Colors (Intel support ends after macOS 26).
- WebKit bug 277564 (build error text for `CGWindowListCreateImage`).
- 9to5Mac and MacRumors (macOS 15 monthly prompt), as in the Shottr note.

Not reached, or not used:

- Forum threads 762532 and 761641 (recurring prompt, VNC entitlement): no Apple staff reply was visible.
- TelemetryDeck has no major-version page for macOS (HTTP 404). I added the minor versions from its CSV.
- `CGWindowListCreateImage` Apple page: the fetch failed. The WebKit log is the source.
- Search-result summaries that cited weak sites (for example, a site with a "macOS 26 at 86%" figure) were not used.
