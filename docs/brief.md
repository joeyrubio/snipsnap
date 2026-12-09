# snipsnap brief

The start point for the Wayfinder map. Decisions here come from Joel on 2026-12-09.

## The idea

A personal macOS screenshot tool, inspired by the feature set of Shottr. The macOS default screenshot flow is the problem it fixes.

What Joel likes most, in order:

1. **Cmd+Shift+2** selects an area. The capture is **not saved to disk**. It opens in a preview/editor window, and Joel decides what to do: drag it into another app, copy it, save it, or edit it.
2. **Edit**: arrows, text, shapes, blur, crop and the other annotation tools.
3. **Text from the image** (OCR): read the text in a capture and copy it.

## Decided

- **Name:** snipsnap. Its own name, icon and look. Shottr is inspiration only: no name, branding, icons or assets.
- **Repo:** `joeyrubio/snipsnap`, **public** on GitHub. Public repos get free GitHub Actions minutes, macOS runners included.
- **Users:** Joel first. Later, a public download that other people can use. So the plan must not block signing, notarization and a download page later.
- **Method:** the Home Repo method (`~/proj/home/AGENTS.md`): plan first (Wayfinder map, then roadmap and Phase 1 spec, then tickets), then the Hallmark loop.

## Not decided

- **Stack.** Joel asked for the lightest and fastest app, and is interested in Rust and Tauri. The first answer in this session was: native Swift (SwiftUI + AppKit) is smaller (2-5 MB against 5-15 MB), uses less memory, and opens the editor faster. Tauri still needs Rust bindings to the same Apple APIs (ScreenCaptureKit, Vision, file-promise drag-out, NSPanel), and it cannot use Live Text. Joel chose to **decide the stack in Wayfinder**, if needed with a small spike of each. Make it an early grilling ticket.
- The 22 open questions at the end of [research/shottr.md](research/shottr.md). Use them as input for the map's tickets and its fog.

## Input

- [research/shottr.md](research/shottr.md): full feature inventory with sources, core flows, native build notes, open questions. Claims tagged `[APP]` come from a read of the Shottr 1.10 app bundle (labels, linked frameworks). The app was not run.
