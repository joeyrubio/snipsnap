# Shottr research note

Date: 2026-12-09. Subject: Shottr 1.10 (macOS screenshot app, shottr.cc).
Purpose: input for a planning session. The session defines a personal, native macOS screenshot tool.
Scope rule: use Shottr's features and flows as inspiration only. Do not copy its name, branding, icons or assets.

## How to read the source tags

Each claim has a tag. Each tag is one URL.

| Tag | URL |
| --- | --- |
| [HOME] | https://shottr.cc/ (features, tips, FAQ, release notes) |
| [NEW] | https://shottr.cc/newversion.html (full changelog) |
| [GUIDE] | https://shottr.cc/kb/startguide |
| [FAQ] | https://shottr.cc/kb/faq |
| [URL] | https://shottr.cc/kb/urlschemes |
| [UP] | https://shottr.cc/kb/upload/ |
| [S3] | https://shottr.cc/kb/s3 |
| [PRIV] | https://shottr.cc/kb/privacy |
| [BUY] | https://shottr.cc/purchase.html |
| [PREC] | https://shottr.cc/kb/precision |
| [AREA] | https://shottr.cc/kb/customareacapture |
| [EXP] | https://shottr.cc/kb/experimental |
| [INST] | https://shottr.cc/kb/instancesconflict |
| [APP] | https://shottr.cc/dl/Shottr-1.10.0b.dmg (the 1.10.0 app bundle: Info.plist, entitlements, interface labels, text in the binary. Read only, not run.) |
| [IMG-MENU] | https://shottr.cc/kb/content/files/260217-menu.png (menu bar menu, from the start guide) |
| [IMG-HK] | https://shottr.cc/kb/content/files/260212-hotkeys_3.png (Hotkeys tab, from the start guide) |
| [IMG-TH] | https://shottr.cc/kb/content/files/260212-Group.png (thumbnail and editor, from the start guide) |
| [IMG-MORE] | https://shottr.cc/kb/content/files/260212-SCR_20260212_imhg.png (overflow tool menu with keys) |
| [HN1] | https://news.ycombinator.com/item?id=31773863 (HN thread, 2022, with the author "ffitch") |
| [HN2] | https://news.ycombinator.com/item?id=40629365 (user flow comment) |
| [HN3] | https://news.ycombinator.com/item?id=45883631 (OCR hotkey comment) |
| [HN4] | https://news.ycombinator.com/item?id=41560228 (Sequoia permission prompt and Shottr) |
| [HN5] | https://news.ycombinator.com/item?id=46828759 (closed source comment) |
| [HN6] | https://news.ycombinator.com/item?id=47447633 ("nagware/freemium" comment) |
| [RAY] | https://www.raycast.com/fernando_barrios/shottr.md (Raycast extension) |
| [KS] | https://github.com/sindresorhus/KeyboardShortcuts (readme) |
| [A-KEYS] | https://support.apple.com/en-us/102650 (Mac keyboard shortcuts) |
| [A-SSM] | https://developer.apple.com/documentation/screencapturekit/scscreenshotmanager |
| [A-RECT] | https://developer.apple.com/documentation/screencapturekit/scscreenshotmanager/captureimage(in:completionhandler:) |
| [A-SHOT26] | https://developer.apple.com/documentation/screencapturekit/scscreenshotmanager/capturescreenshot(rect:configuration:completionhandler:) |
| [A-CFG26] | https://developer.apple.com/documentation/screencapturekit/scscreenshotconfiguration |
| [A-SHARE] | https://developer.apple.com/documentation/screencapturekit/scshareablecontent |
| [A-PRE] | https://developer.apple.com/documentation/coregraphics/cgpreflightscreencaptureaccess() |
| [A-REQ] | https://developer.apple.com/documentation/coregraphics/cgrequestscreencaptureaccess() |
| [A-OCR] | https://developer.apple.com/documentation/vision/recognizetextrequest |
| [A-OCR-OLD] | https://developer.apple.com/documentation/vision/vnrecognizetextrequest |
| [A-BAR] | https://developer.apple.com/documentation/vision/detectbarcodesrequest |
| [A-LIVE] | https://developer.apple.com/documentation/visionkit/imageanalysisoverlayview |
| [A-ANALYZER] | https://developer.apple.com/documentation/visionkit/imageanalyzer |
| [A-PB] | https://developer.apple.com/documentation/appkit/nspasteboard |
| [A-DRAG] | https://developer.apple.com/documentation/appkit/nsdraggingsource |
| [A-PROMISE] | https://developer.apple.com/documentation/appkit/nsfilepromiseprovider |
| [A-TRANSFER] | https://developer.apple.com/documentation/coretransferable/transferable |
| [A-PANEL] | https://developer.apple.com/documentation/appkit/nspanel |
| [A-PIX] | https://developer.apple.com/documentation/coreimage/cipixellate |
| [A-BLUR] | https://developer.apple.com/documentation/coreimage/cigaussianblur |
| [A-COLOR] | https://developer.apple.com/documentation/appkit/nscolorsampler |
| [A-LOGIN] | https://developer.apple.com/documentation/servicemanagement/smappservice |
| [A-SCALE] | https://developer.apple.com/documentation/appkit/nsscreen/backingscalefactor |
| [A-SHARETYPE] | https://developer.apple.com/documentation/appkit/nswindow/sharingtype-swift.property |
| [9TO5] | https://9to5mac.com/2024/08/14/macos-sequoia-screen-recording-prompt-monthly/ |
| [MR] | https://macrumors.com/2024/10/07/apple-screen-recording-popup-update |

Words used for confidence:

- No mark: a primary source says it.
- "Seen in [APP]": the label or text is in the app bundle. I did not run the app, so the exact behaviour is not tested.
- **Unconfirmed**: I found no source, or only one weak source.

## Summary

- Shottr is a small native Mac screenshot app. The download is about 2.5 MB. The author says a capture takes 17 ms and shows in about 165 ms. [HOME]
- It is a menu bar app with global hotkeys. It has two result surfaces: a small floating **thumbnail** and a full **editor** window. The user selects which one opens after an area capture. [GUIDE]
- A capture is not saved to disk unless the user saves it, or turns on the auto-save setting. Copy, Save, Pin, Upload, drag-out and OCR are all one key or one click from the thumbnail or the editor. [GUIDE] [HOME]
- The editor has 16 tools (arrow, text, ruler, rectangle, backdrop, freehand, magnifier, blur/erase, highlighter, spotlight, counter, oval, line, add capture, paste image, select/crop). Each one has a one-key shortcut. [NEW] [APP]
- OCR runs on the Mac. A global hotkey selects an area and copies the text. The same command reads QR codes. [HOME] [PRIV]
- The app is built around "capture full screen, then zoom and crop in the app" for pixel precision. It adds a ruler, a color picker and contrast checks. [PREC] [HOME]
- Other features: scrolling capture, pin to screen, backdrop, S3 or Shottr Cloud upload, URL scheme for automation. [HOME] [URL]
- It is free to use with a purchase reminder. Paid tiers are one-time: Basic 12 USD, Friends Club 30 USD. [BUY]
- Shottr itself uses ScreenCaptureKit, Vision, Core Image, Carbon and the KeyboardShortcuts package. A personal clone can use the same Apple APIs. [APP]
- Cmd+Shift+2 is not a macOS system shortcut in Apple's list. Shottr itself used it for area capture in v1.3. [A-KEYS] [HOME]

## Feature inventory

"Default shortcut" lists what the sources show. Shottr lets the user set all global hotkeys. [GUIDE]
Global hotkeys marked "(guide)" are in the start guide screenshots. It is **unconfirmed** that they are the factory defaults and not the author's own setup.

### Capture

| Feature | What it does | Default shortcut | Free/paid | Source |
| --- | --- | --- | --- | --- |
| Fullscreen capture | Captures the screen where the mouse cursor is. The editor opens. The author recommends this mode, then crop in the app. | F12 (guide) | Free | [NEW] [PREC] [IMG-MENU] |
| Area capture (advanced) | Freezes the screen. The user drags a rectangle. Has a lens (L), 10x zoom (hold Z), slow cursor (hold Cmd), WASD or arrow keys to nudge the cursor, Shift for a square. Default mode in 1.10. | Cmd+F12 (guide). v1.3 used Cmd+Shift+2. | Free | [NEW] [IMG-MENU] [HOME] |
| Area capture (legacy) | The older selector. Does not freeze the screen. Space changes to window pick mode. Set in Settings, General. | Same hotkey | Free | [NEW] [FAQ] [AREA] |
| Repeat area capture | Captures the same rectangle as the last area capture. | None shown. User-set. | Free | [HOME] [IMG-HK] |
| Active window capture | Captures the front window. | Ctrl+Opt+Cmd+M (guide) | Free | [HOME] [IMG-MENU] |
| Any window capture | The user picks a window. | None shown. User-set. | Free | [HOME] [IMG-HK] |
| Window background modes | Transparent with shadow, trimmed shadow, solid color, or wallpaper behind the window. | Setting | Free | [HOME] [APP] |
| Delayed capture | Capture after 3 s. A URL command sets another delay. | None. Menu or URL. | Free | [HOME] [URL] |
| Scrolling capture (down, up) | The user selects an area. Shottr scrolls the other app and joins the frames. Esc stops it. Max height 20,000 px by default, up to 200,000 px. | User-set | Free | [HOME] [APP] [URL] |
| Manual scrolling capture | The user scrolls by hand. For systems where the automatic mode fails. | Menu | Free | [FAQ] [IMG-MENU] |
| Add Capture (append) | Takes one more capture and puts it on the same canvas. | Cmd+A in the editor | Paid ("only available after the license activation") | [HOME] [IMG-MORE] [APP] |
| Open file | Opens PNG, JPEG or GIF. Also by drag onto the canvas and "Open With". | Cmd+Shift+O | Free | [HOME] [APP] |
| Load from clipboard | Opens the clipboard image in the editor. Global hotkey since 1.10. | Cmd+Shift+V in the editor. Global: user-set. | Free | [HOME] [NEW] |
| Capture cursor | Include, exclude or auto. Set with a URL command. | None | Free | [AREA] |

### Result surfaces and export

| Feature | What it does | Default shortcut | Free/paid | Source |
| --- | --- | --- | --- | --- |
| Preview thumbnail | Small floating panel near the cursor. Buttons: Edit, Copy, Save, Upload, OCR/QR, Pin, Close. | Enter opens the editor | Free | [GUIDE] [IMG-TH] [APP] |
| Editor window | Resizable window with toolbar, canvas, color box, size box and zoom box. Supports full screen. | "Show Shottr" hotkey, user-set | Free | [GUIDE] [HOME] [IMG-HK] |
| Copy image | Puts PNG image data on the clipboard, then hides the editor. With a selection, it copies only the selection and stays open. | Cmd+C, Cmd+Shift+C, or Esc (setting) | Free | [HOME] [GUIDE] [APP] |
| Save | Writes a file to the screenshots folder with an automatic name, then hides the editor. | Cmd+S | Free | [GUIDE] |
| Save As | Asks for name and location. Works in the thumbnail too. | Cmd+Shift+S | Free | [FAQ] [HOME] |
| Drag-out | A small drag icon in the toolbar gives the image as a file to other apps. Uses the save settings (PNG or JPEG, 1x downscale). | Mouse | Free | [GUIDE] [HOME] |
| Pin to screen | Makes the image a borderless window that floats on top. | Toolbar or thumbnail button. Key **unconfirmed**. | Free | [HOME] [GUIDE] |
| Upload | Uploads to Shottr Cloud or an S3 bucket and copies the link. | Cmd+E or F2 | Shottr Cloud: free token. S3: paid. | [UP] [S3] [APP] |
| Print | Prints the image. Orientation can change. | Cmd+Shift+P | Free | [NEW] |
| Auto copy / auto save | Setting: copy and/or save each capture automatically. | Setting | Free | [HOME] |
| Restore previous screenshot | Recent captures stay available with editable annotations. Menu: Restore Previous Pic, Go to Next Pic. | Menu bar menu | Free (**unconfirmed**) | [NEW] |
| Before/after GIF | Two-frame animation from an overlay and the image below it. | GIF icon | Free (**unconfirmed**) | [HOME] |

### Editor tools

| Feature | What it does | Default shortcut | Free/paid | Source |
| --- | --- | --- | --- | --- |
| Select / Crop | Default tool. Drag a marquee. Enter crops. Delete erases the content with the background color. | V. Enter = crop. Del = erase. | Free | [HOME] [GUIDE] |
| Arrow | Many styles: slim, curved, bent. Hold Cmd while you draw to reverse the direction. Hand-drawn style option. | A | Free | [APP] [HOME] [NEW] |
| Text | Text label. Has a pointer arrow by default. Tab while you edit adds the color under the cursor to the text. Hand-drawn style option. | T | Free | [APP] [HOME] |
| Ruler | Measures width or height. Click to imprint the value. Shift gives the outer size. Mouse wheel changes sensitivity. Cmd+Enter makes the ruler a double arrow. | 1 or 2, or an arrow key | Free | [APP] [HOME] [NEW] |
| Rectangle | Outline or fill, with opacity. Hand-drawn style option. | R | Free | [APP] [HOME] |
| Oval | Same options as rectangle. | O | Free | [IMG-MORE] [APP] |
| Line | Straight line. | L | Free | [IMG-MORE] [APP] |
| Freehand | Free drawing. Cmd+Enter changes stroke variation. Opt+Up/Down changes smoothness. One click draws a point. | D | Free | [APP] [HOME] |
| Highlighter | Text highlighter. Cmd+Enter changes the cap style. | H | Free | [IMG-MORE] [HOME] |
| Spotlight | Darkens everything outside an area. Keys 1 to 9 set the darkness. | S | Free | [IMG-MORE] [FAQ] |
| Counter (step number) | Numbered marker. The number goes up by one each time. Type 0 to 99 to change it. | C | Free | [IMG-MORE] [FAQ] |
| Blur / Erase | Pixelate or erase an area. "Text" mode hides only the text in the area. | B | Free | [IMG-MORE] [HOME] [APP] |
| Magnifier | A zoomed callout of part of the image. | M | Free | [APP] [NEW] |
| Backdrop | Gradient, solid, image or mesh background, with shadow, inset and corner radius. | K | Paid ("Gradient Backdrop is only available after the license activation") | [APP] [HOME] |
| Paste image (overlay) | Puts the clipboard image on top. Key 5 makes it semi-transparent. | Cmd+V | Free | [IMG-MORE] [HOME] |
| Guides | Hold Opt+S or Opt+D for a vertical or horizontal guide. Click to imprint. | Opt+S, Opt+D | Free | [HOME] |
| Object style panel | Floating panel at top right for the selected object: color, size, style. Custom colors. | Mouse | Free | [GUIDE] [HOME] |
| Duplicate / copy objects | Opt+drag duplicates. Cmd+C, Cmd+V and Cmd+D work on objects. | Opt+drag, Cmd+D | Free | [HOME] |
| Snapping | Snap to objects, snap to similar objects. In the Draw menu. | Menu | Free | [NEW] [APP] |
| Undo / Redo | Standard. | Cmd+Z, Cmd+Shift+Z | Free | [HOME] |
| Reset Crop | Edit menu. Undoes a crop. | Menu | Free | [HOME] |
| Rotate | Rotates the image. Annotations rotate too and stay editable. | Edit menu | Free | [NEW] |
| Resize image | Click the image size at top right. | Mouse | Free | [HOME] |
| Rasterize (merge) | Merges all objects into the image. Cannot be undone. | Cmd+Shift+R | Free | [NEW] |
| Expandable canvas | Annotations can extend past the image, up to 6,000 pt each way. | None | Free | [NEW] |

### Pixel tools, OCR and the rest

| Feature | What it does | Default shortcut | Free/paid | Source |
| --- | --- | --- | --- | --- |
| Instant OCR / QR | Global hotkey. Select an area. The text goes to the clipboard. Reads QR codes too. A toast confirms for 5 s. | Ctrl+Opt+Cmd+O (guide, and one user report) | Free | [HOME] [IMG-MENU] [HN3] [NEW] |
| OCR in the editor | Select an area, then copy its text. | Cmd+O, or the toolbar button | Free | [GUIDE] |
| OCR from the thumbnail | "OCR or QR" button on the thumbnail. | Button | Free | [GUIDE] [APP] |
| Remove line breaks | A button after OCR, and a setting to do it always. | Setting | Free | [HOME] [APP] |
| Smart erase (object removal) | Select, then Delete. Fills with the uniform background. | Del | Free | [GUIDE] [HOME] |
| Auto-adjust selection | Snaps the marquee to the content. Hold Opt for a preview. Click an edge to adjust one edge. A button adds padding. | A | Free | [HOME] |
| Select monotone object | Cmd+click selects a single-color object. | Cmd+click | Free | [HOME] |
| Color picker | Tab copies the pixel color under the cursor. Shift+Tab copies the darkest color in 20x20 px (text color). C copies the average color of the selection. | Tab, Shift+Tab, C | Free | [HOME] [APP] |
| Color formats | HEX, HEX without "#", CSS rgba, RGB floats, Android, UIColor, C#, OKLCH. | Click the color box | Free | [HOME] [APP] |
| Contrast check | WCAG ratio above the marquee. Opt+click changes to APCA. | Opt+click | Free | [NEW] |
| Size readout | Logical points by default. P or a click changes to physical pixels. | P | Free | [HOME] [APP] |
| Zoom | Pinch or wheel. Z+click or Z+drag zooms to a spot. | Cmd+1 fit, Cmd+0 100%, Cmd+2 selection, Cmd+plus/minus, Q/W selection corners, Space+drag pan | Free | [HOME] [PREC] |
| Pinned window controls | Scroll resizes. Menu: Edit, Copy, 50%, 100%, 200%, Semi-transparent, Close. | Mouse | Free | [HOME] [APP] |
| URL scheme | `shottr://grab/area?then=copy,save,edit,pin,thumbnail` and more. Must be enabled in Advanced settings. | None | Free | [URL] [RAY] |
| Raycast and Alfred | Third-party extension and workflow over the URL scheme. | None | Free | [HOME] [RAY] |
| Hide menu bar icon | Setting. | Setting | Paid | [HOME] |
| Hide dock icon | Experimental. | Setting | Friends Club | [FAQ] |
| Experimental features | Hidden features. The list is not published. | None | Friends Club | [EXP] |
| Screenshot library / history browser | The bundle has a "Library" view (file list, tiles, search) and a "History" menu. The public docs do not describe it. Probably experimental. | None | **Unconfirmed** | [APP] |
| Auto-update check | Checks version.json at launch. The user confirms each update. | None | Free | [PRIV] |
| Launch at startup | Menu item and setting. | None | Free | [IMG-MENU] [APP] |
| Video or GIF screen recording | Not available. The author says Shottr cannot help with video. | None | None | [HN1] |

## Core flows, step by step

### (a) Area capture, then preview, then drag-out or copy

1. The user presses the area hotkey. The user sets this hotkey in Settings, Hotkeys. [GUIDE]
2. Advanced mode freezes the screen. The user drags a rectangle. Helpers: L shows a lens, hold Z gives 10x zoom, hold Cmd slows the cursor, WASD or arrows nudge the cursor, Shift forces a square. [NEW]
3. Esc during selection cancels. No window opens. [HOME]
4. The first time, Shottr asks "Show small Preview or open the Editor?" and remembers the answer. [GUIDE] [APP]
5. With **Thumbnail**: a small panel shows near the cursor. It has a grip at the top, the image, and buttons Edit, Copy, Save, Upload, OCR/QR, Pin, plus a close button. [GUIDE] [IMG-TH]
6. With **Editor**: the editor window opens on the screen where the capture was made. [HOME]
7. Nothing is written to disk at this point, unless "After screenshot: Save" is on. [HOME] [APP]
8. To drag out: the user drags the image (thumbnail) or the drag icon (editor toolbar) to another app, Finder or the desktop. The target gets a file. The file uses the save format and the 1x downscale setting. [GUIDE] [HOME]
9. To copy: Cmd+C, or the Copy button. The clipboard gets PNG image data, not a file. The editor hides. [GUIDE] [HOME]
10. To save: Cmd+S writes to the screenshots folder. Cmd+Shift+S asks for a name. The editor hides. [GUIDE]
11. The image stays in the hidden editor. "Reopen Shottr" in the menu bar brings it back. [GUIDE]

One user describes the daily flow as: hotkey, Enter to edit, A and draw an arrow, Cmd+C to copy and close. [HN2]

### (b) Annotate

1. Open the editor: directly after capture, or with Enter or the pencil button on the thumbnail. [GUIDE] [APP]
2. Press a tool key: A arrow, T text, R rectangle, O oval, L line, D freehand, H highlighter, S spotlight, C counter, B blur/erase, M magnifier, K backdrop, 1 or 2 ruler. [APP] [IMG-MORE]
3. Draw on the canvas. Hold Space while you draw to move the object. [HOME]
4. The tool stays active after each object. The user can add many arrows or counters in a row. [HOME]
5. Click an object to select it. Move it, resize it, or change color, size and style in the floating panel at top right. [GUIDE]
6. Press V to go back to Select/Crop. Drag a marquee and press Enter to crop, Del to erase, B to blur. [HOME] [GUIDE]
7. Finish with Cmd+C, Cmd+S, drag-out, Pin or Upload. [GUIDE]

All annotations stay editable objects until the user uses Rasterize. [NEW]

### (c) OCR, copy text

Path 1, instant:

1. Press the OCR hotkey (Recognize Text/QR). [IMG-MENU]
2. Drag a rectangle over the text or the QR code. [HOME]
3. Shottr recognizes the text on the Mac and copies it to the clipboard. A toast says "Text copied to the clipboard". [PRIV] [APP]
4. A button in the toast removes line breaks. A setting does this always. [HOME]

Path 2, from a capture:

1. In the editor, drag a marquee over the text. [GUIDE]
2. Press Cmd+O, or click the Recognize Text or QR button. [GUIDE] [APP]
3. Or click the OCR/QR button on the thumbnail. [GUIDE]

Limits: Shottr copies all text in the rectangle. I found no source that shows word-level selection inside the image, as Live Text does. **Unconfirmed**.

## Preview/editor window behaviour in detail

### Thumbnail

- It is optional. Settings, General has "After screenshot: Show Editor or Thumbnail". [GUIDE] [APP]
- It shows near the cursor. [GUIDE]
- It shows on top of full screen apps and Stage Manager. [HOME]
- Hide rule is a setting: "Automatically (click outside)" or "Manually (close button)". [APP] [HOME]
- Buttons: Edit (Enter), Copy, Save, Upload, OCR or QR, Pin, Close. The tooltips show a key for each. I could read only "Enter" for Edit. The other keys are **unconfirmed**. [APP]
- The Upload button shows only after the user sets up upload. [UP]
- Cmd+Shift+S (Save As) works in the thumbnail. [HOME]
- The image area is a drag source with a file promise. [APP]
- A dropped file stays available to apps such as Yoink or Dropover after the next capture. [HOME]

### Editor

- Opens on the screen where the capture was made, in the active Space. [HOME]
- Resizable. Supports full screen. Optional "Always on top". [HOME] [APP]
- "Default zoom level: Prefer 100%" setting. [NEW] [APP]
- Toolbar, left to right: Copy, Save, Pin, Upload, drag-out icon, then the tools, then "..." for hidden tools, then color box, image size, zoom. [IMG-TH] [IMG-MORE]
- All 16 tools show when the window is wide. If not, the rest go in the "..." menu. [NEW] [GUIDE]
- The user can move the window by the logo in the toolbar. [NEW]

Key behaviour:

| Key | Result | Source |
| --- | --- | --- |
| Esc, with a selection | Resets the selection. | [APP] |
| Esc, with no selection | Hides the editor. A setting adds "Copy Image" and/or "Save Image" to this action. | [HOME] [APP] |
| Esc, during area selection | Cancels. No window. | [HOME] |
| Enter, with a selection | Crops to the selection. | [HOME] |
| Enter, on the thumbnail | Opens the editor. | [APP] |
| Cmd+C, no selection | Copies the image (PNG) and hides the editor. | [HOME] [GUIDE] |
| Cmd+C, with a marquee | Copies only the selection. The window stays open. | [HOME] |
| Cmd+C, with an object selected | Copies the annotation object. | [HOME] |
| Cmd+S | Saves and hides the editor. | [GUIDE] |
| Del, with a marquee | Erases the content (smart erase). | [GUIDE] |
| Cmd+V | Pastes an image overlay or an object. | [HOME] [IMG-MORE] |
| Cmd+Q | First time: asks "close the window or quit the app". Remembers the answer. | [HOME] [APP] |
| Ctrl+drag on the canvas | No longer starts a file drag in 1.10. It did before. | [NEW] |

- After Copy or Save the editor hides, but the image stays. "Reopen Shottr" or the "Show Shottr" hotkey brings it back. [GUIDE] [IMG-HK]
- Since 1.10, recent captures stay available with their annotations (Restore Previous Pic, Go to Next Pic). The number of kept captures is **unconfirmed**. [NEW]
- The menu bar icon shows a short animation on copy, save or upload. [NEW]
- Confirmation style is a setting: custom notification, system notification, or none. [APP] [HOME]
- Raster tools (crop, blur, erase, ruler, color pick) work only on the base screenshot. They do not work on overlays or appended captures until the user uses Rasterize. [FAQ]

### Pinned window

- Borderless, always on top. Can show above full screen apps, but macOS is not consistent here. [GUIDE]
- Has a small toolbar: drag-out, Copy, Edit (pencil), Close. [APP] [GUIDE]
- Scroll resizes it. The menu has 50%, 100%, 200% and Semi-transparent. [HOME] [APP]
- A semi-transparent pin has no shadow, for overlay comparison. [HOME]

## Settings and permissions

### Settings tabs

The guide screenshot shows five tabs: General, Hotkeys, Uploading, Advanced, License. The 1.10 bundle also has a Save tab. [IMG-HK] [APP]

| Tab | Settings | Source |
| --- | --- | --- |
| General | Launch at startup. After screenshot: show Editor or Thumbnail, Copy, Save. Hide preview thumbnail: automatically or manually. Area selector: advanced or legacy, show lens. Window screenshot background: Wallpaper, Transparent, Solid Color, Trim shadow. Scrolling screenshot max height and speed. | [APP] [NEW] |
| Save | Screenshots folder. Save format: "Auto (PNG/Jpeg)" or PNG. "Resize retina screenshots: Downscale to 1x when saving". Filename template with tokens: year, month, day, weekday, hour, minute, second, AM/PM, week, quarter, timecode, app name. | [APP] [NEW] |
| Hotkeys | Fullscreen, Area, Repeat area, Any window, Active window, Scrolling, Show Shottr, Load from clipboard, Instant Text/QR Recognition. A helper opens System Settings to free Cmd+Shift+3 and Cmd+Shift+4. | [APP] [IMG-HK] [GUIDE] |
| Uploading | Off, Shottr Cloud (token), or S3: access key, secret key, bucket, service (Amazon or Other), region, endpoint, key prefix, presigned URL (max 7 days) or public bucket URL, Test Connection. | [APP] [S3] |
| Advanced | Primary OCR language. OCR line breaks: remove. Hide menu bar icon. Don't show splash. Main window always on top. Zoom with mouse wheel. Reverse scroll direction (scrolling capture). Default zoom level: prefer 100%. Action when hiding with Esc: Copy Image, Save Image. Confirmation style. Enable deep links. Diagnostics: allow collection. | [APP] [HOME] [FAQ] |
| License | License number, Activate, Purchase, Restore License. | [APP] |

### Default hotkeys

- Shottr does not take Cmd+Shift+3 or Cmd+Shift+4 by default. macOS owns them. The user must turn off the system shortcuts first, then assign them in Shottr. [GUIDE]
- The start guide shows: Capture Screen F12, Capture Area Cmd+F12, Recognize Text/QR Ctrl+Opt+Cmd+O, Capture Active Window Ctrl+Opt+Cmd+M. Area shows empty in a second screenshot. So the true factory defaults are **unconfirmed**. [IMG-MENU] [IMG-HK]
- Shottr v1.3 (2020) "Added Cmd+Shift+2 shortcut to grab a part of the screen". [HOME]

### File formats and scale

- Clipboard: PNG since v1.5.4. It was TIFF before. [HOME]
- Save: PNG, or Auto. Auto saves text-heavy images as PNG and graphic-heavy images as JPEG. [HOME] [APP]
- "Save As" keeps a typed extension such as .jpg. [NEW]
- Opens PNG, JPEG and GIF. [APP]
- GIF output only for the two-frame before/after animation. [HOME]
- HEIC, WebP, PDF output: I found no evidence. **Unconfirmed**.
- Retina images save at 144 dpi when applicable. [HOME]
- Option to downscale Retina captures to 1x on save and on drag-out. [HOME] [APP]
- Sizes show in logical points. The user can change to physical pixels. [HOME]
- Filenames: automatic, with date and an alphabetic timecode that sorts in Finder. Example in a public link: `SCR-20220718-fna`. Template builder since 1.10. [GUIDE] [UP] [NEW]

### License tiers

| Tier | Price | What you get | Source |
| --- | --- | --- | --- |
| Free | 0 | Most features. After 30 days the app asks you to consider a purchase. | [BUY] [HOME] |
| Basic | 12 USD, one time (sale price 9 USD at times) | No reminder. Backdrop, Add Capture, S3 upload, hide menu bar icon. Required for commercial use. | [BUY] [APP] [HOME] |
| Friends Club | 30 USD, one time | Experimental features and better support. No upgrade path from Basic. | [BUY] [EXP] [FAQ] |

- One license covers one user and up to five computers. [BUY]
- Activation needs an internet connection. [HOME]

### System requirements

- macOS 12 (Monterey) and later. The bundle has `LSMinimumSystemVersion = 12`. The site text says "Catalina (12)" in one place, which is a naming error. [APP] [FAQ]
- Universal binary: x86_64 and arm64. [APP]
- Shottr 1.9.2 to 1.10 added fixes for macOS 27. [HOME]
- The app is sandboxed. Entitlements: app sandbox, user-selected files read-write, network client, print, and one exception for the service name `com.apple.screencapture.interactive`. [APP]
- Also installable with `brew install shottr`. [HOME]

### macOS permissions

| Permission | Why | Source |
| --- | --- | --- |
| Screen Recording ("Screen & System Audio Recording") | All captures and OCR. Asked at the first capture. | [GUIDE] [PRIV] [APP] |
| Accessibility | Only for scrolling capture, to scroll other apps. | [PRIV] |
| Folder access | Only when the user saves. Shottr remembers the folder. | [PRIV] [HOME] |
| Notifications | Only for the "System Notification" confirmation style. | [HOME] |
| Login item | For "Launch at startup". | [INST] |

### Network and privacy

- OCR is local. The image and the text do not leave the Mac. [PRIV]
- The app contacts shottr.cc for: license check, upload, update check, and telemetry if enabled. [PRIV]
- Telemetry is on by default and has an off switch. [HOME] [PRIV]
- Shottr Cloud uploads are public to anyone with the URL. [UP]

### Known complaints and limits

- **Purchase reminder.** Free users get a reminder window. Users call it "nagware". [BUY] [HN6]
- **Closed source and telemetry.** Users raised worry about a closed app with screen access that calls home. The author answered that telemetry can be turned off. [HN1] [HN5]
- **No video or GIF recording.** [HN1]
- **Scrolling capture is fragile.** It fails on some systems. It works badly with Terminal, VS Code, Finder column view, and scroll tools such as Mos or Scroll Reverser. [FAQ]
- **Full screen apps** give problems for the advanced area capture. [FAQ]
- **Permission tied to the app copy.** If the user runs the app from the DMG or moves it, macOS can tie the permission to the wrong copy. Captures are then empty. [FAQ] [INST]
- **macOS Sequoia permission prompts.** A user reported repeated screen recording prompts for Shottr on macOS 15. [HN4]
- **Menu bar icon hidden** behind the notch or by other tools. [GUIDE] [FAQ]
- **App menu sometimes disabled** for a background app that shows on a hotkey. The author calls it an old macOS bug. [FAQ]
- **Other apps quit Shottr** (quit-helper tools, low disk space). [FAQ]
- **Raster tools do not work on overlays** until Rasterize. [FAQ]
- **Backdrop size limit**: "Crop or resize to 15 megapixel first". [APP]
- **Discoverability.** A user found drag-out hard to find. The author agreed that the toolbar is hard for mouse users. [HN1]
- **No UI languages** other than English. [FAQ]
- **No upload targets** other than Shottr Cloud and S3. No FTP, SFTP, iCloud, Imgur. [UP]
- **Pixelation is not safe redaction.** A user warns that pixelation can be reversed. Use erase for secrets. [HN1]
- **Crash reports.** One 2022 user reported constant crashes. [HN1]

## Native build notes per feature

Target for the notes: Swift on macOS 15 and 26. This Mac runs macOS 26.5.1.
Difficulty: S = days, M = one to two weeks, L = more, or needs research.
Shottr 1.10 links ScreenCaptureKit, Vision, Core Image, Accelerate, Carbon, ServiceManagement and QuickLookThumbnailing. It includes the KeyboardShortcuts and LaunchAtLogin packages. This shows that the stack below is enough for the full feature set. [APP]

| Feature | API | Difficulty | Risk and notes | Source |
| --- | --- | --- | --- | --- |
| Global hotkeys | Carbon `RegisterEventHotKey`, directly or through the `sindresorhus/KeyboardShortcuts` package. The package has a recorder view, stores to UserDefaults, warns about system conflicts, and works in the sandbox. | S | Carbon is old, but Apple has no replacement API. Shottr uses this same package. | [KS] [APP] |
| Screen Recording permission | `CGPreflightScreenCaptureAccess()` and `CGRequestScreenCaptureAccess()`. | S | The grant belongs to one signed app copy. Keep a stable bundle ID, signature and path (/Applications). A rebuild with a new signature can lose the grant. macOS 15 shows a recurring prompt (monthly, relaxed in 15.1). | [A-PRE] [A-REQ] [FAQ] [9TO5] [MR] |
| Area capture | `SCScreenshotManager.captureImage(in: CGRect)` (macOS 15.2+). On macOS 26: `captureScreenshot(rect:configuration:)` with `SCScreenshotConfiguration` (PNG, JPEG or HEIC, `showsCursor`, optional `fileURL`). | M | The rectangle is in global display points. Test with two displays and mixed scale. | [A-RECT] [A-SHOT26] [A-CFG26] |
| Selection overlay with frozen screen | First capture each display with `SCScreenshotManager.captureImage(contentFilter:configuration:)` (macOS 14+). Then show one borderless `NSWindow` per screen at a high window level with the still image. Draw the marquee, crosshair and size label. Crop the `CGImage` on mouse up. | M | This is the main UX work. Full screen Spaces and Stage Manager need tests. Shottr reports the same trouble with full screen apps. Cursor hide and restore needs care. | [A-SSM] [FAQ] |
| Fullscreen capture | `SCShareableContent` gives displays. Build an `SCContentFilter` for the display under the cursor. | S | Set the output size to pixels: points times `NSScreen.backingScaleFactor`. | [A-SHARE] [A-SCALE] |
| Window capture | `SCShareableContent.windows` and an `SCContentFilter` for one window. On macOS 26, `ignoreShadows` controls the shadow. | M | A window picker with hover highlight is extra work. | [A-SHARE] [A-CFG26] |
| Repeat last area | Store the last rectangle and display ID. Call the area API again. | S | Check that the display still exists. | [A-RECT] |
| Delayed capture | A timer and a countdown HUD. | S | None. | none |
| Hide own windows from captures | `NSWindow.sharingType = .none` on the overlay and HUD windows, or exclude the app in the content filter. | S | Check behaviour on macOS 15 and 26. | [A-SHARETYPE] |
| Preview panel (thumbnail) | `NSPanel` with `isFloatingPanel = true`, non-activating style, `becomesKeyOnlyIfNeeded`. Host SwiftUI inside. Close on Esc or on a click outside. | M | Key handling without activating the app needs care. Shottr needs workarounds when macOS blocks activation on a hotkey. | [A-PANEL] [HOME] |
| No auto-save | Keep the capture in memory as a `CGImage`. Write only on Save or on drag-out. | S | Decide what happens to an unsaved capture when the next one arrives. | [GUIDE] |
| Copy to clipboard | `NSPasteboard.general`: `clearContents()`, then `setData(_:forType:)` with PNG data, or `writeObjects([NSImage])`. | S | Write PNG first. Shottr changed from TIFF to PNG, and fixed misses with clipboard managers. | [A-PB] [HOME] |
| Drag-out | AppKit: `NSDraggingSource` with `NSFilePromiseProvider`. The file is written only when the drop lands. SwiftUI alternative: `.draggable` with a `Transferable` type that has a file representation. | M | A file promise keeps "no auto-save" true. Some targets want image data, some want a file URL. Offer both types. Test with Slack, Mail, Finder, browsers and terminal apps. | [A-DRAG] [A-PROMISE] [A-TRANSFER] |
| Save, Save As | `CGImageDestination` (ImageIO) for PNG and JPEG. `NSSavePanel` for Save As. Set DPI to 144 for 2x images. | S | In a sandboxed app, keep a security-scoped bookmark for the folder. A personal tool can skip the sandbox. | [HOME] |
| Editor canvas | A custom `NSView` (or SwiftUI `Canvas`) with a list of annotation values (immutable structs) over a base image. Render with Core Graphics. Flatten on export. | L | This is the largest part. Hit-testing, handles, zoom, pan, undo and text edit all live here. Start with a small tool set. | none |
| Arrow, line, rectangle, oval, freehand, highlighter | `CGPath` / `NSBezierPath` drawing. Highlighter: multiply blend mode. | M (all) | Good arrowhead shapes take tuning. Freehand needs path smoothing. | none |
| Text labels | An `NSTextView` placed over the canvas for editing. Render with Core Text on export. | M | Text edit at different zoom levels had bugs in Shottr. | [HOME] |
| Step counter | A circle with a number. Keep "next number" in the editor state. | S | None. | [FAQ] |
| Spotlight | Fill the canvas with black at an alpha, with an even-odd clip hole. | S | None. | none |
| Blur and pixelate | Core Image `CIPixellate` (`scale`) and `CIGaussianBlur` (`radius`) on the cropped region. Composite back. | S | Not safe for secrets. Offer solid erase too. Shottr scrambles pixels on small areas for this reason. | [A-PIX] [A-BLUR] [HOME] [HN1] |
| Text-only blur or erase | Vision text boxes from `RecognizeTextRequest`. Apply the filter per box. | M | Depends on OCR box accuracy. | [A-OCR] |
| Smart erase | Sample the border pixels of the selection. If they are uniform, fill with that color. If not, fill with a gradient or use inpainting. | S for uniform fill. L for true inpainting. | Shottr describes a uniform background fill. | [GUIDE] |
| Crop | `CGImage.cropping(to:)`. Keep the original for "Reset Crop". | S | Translate annotation coordinates. | [HOME] |
| Auto-adjust selection, Cmd+click select | Pixel scan: move each edge inward to the first row or column that is not background. Flood fill for a monotone object. | M | Needs fast pixel access (Accelerate or a raw buffer). | [HOME] |
| OCR to clipboard | Vision `RecognizeTextRequest` (macOS 15+): `perform(on: CGImage)`, `recognitionLevel`, `recognitionLanguages`, `automaticallyDetectsLanguage`, `usesLanguageCorrection`. Join the top candidates by line. Older API: `VNRecognizeTextRequest` (macOS 10.15+). | S | Line order and line breaks need a rule. Shottr added a "remove line breaks" option and a fix for double spaces. The first run after a system update can be slow. | [A-OCR] [A-OCR-OLD] [HOME] [APP] |
| Select text inside the image (Live Text) | VisionKit `ImageAnalyzer` plus `ImageAnalysisOverlayView` over the image view (macOS 13+). Gives native text selection, `selectedText`, data detectors and QR actions. | S to M | This can be better than Shottr's flow. It can conflict with annotation mouse handling. Use a separate "text mode". | [A-LIVE] [A-ANALYZER] |
| QR and barcodes | Vision `DetectBarcodesRequest` (macOS 15+) with `symbologies`. | S | None. | [A-BAR] |
| OCR languages | Ask the request for `supportedRecognitionLanguages`. Offer a primary language setting. | S | The list depends on the macOS version. | [A-OCR] |
| Pin to screen | A borderless `NSPanel` at floating level with `collectionBehavior` for all Spaces and full screen. Scroll to resize. Alpha for semi-transparent. | S | Full screen behaviour is not consistent on macOS. | [GUIDE] [A-PANEL] |
| Color picker | In the editor: read the pixel under the cursor from the bitmap. System-wide: `NSColorSampler`. | S | Be clear about color space (sRGB or display P3). | [A-COLOR] |
| Ruler | Scan from the cursor in two directions until the color changes more than a threshold. | M | The threshold needs tuning. Shottr lets the mouse wheel change it. | [NEW] |
| Zoom and pan | A scroll view with magnification, or a custom transform. Nearest-neighbor filter at high zoom to show pixels. | M | Annotation handles must stay a fixed screen size. | [PREC] |
| Backdrop | Draw a gradient, then the image with rounded corners and a shadow, into a larger context. | S to M | Large images are slow. Shottr has a 15 MP limit. | [APP] |
| Scrolling capture | Accessibility permission. Post scroll-wheel `CGEvent`s to the target. Capture frames with ScreenCaptureKit. Find the overlap between frames and stitch. | L | The most fragile feature in Shottr. Many apps scroll in non-standard ways. Do not put it in v1. | [PRIV] [FAQ] |
| Upload to S3 | `URLSession` PUT with AWS Signature V4 (CryptoKit HMAC). Or call the `aws` CLI. | M | Keep keys in the Keychain. Low value for a personal tool. | [S3] |
| History | Keep the last N captures with their annotation model on disk (image plus JSON). | M | This conflicts with "do not auto-save". Decide where the cache lives and when it is deleted. | [NEW] |
| Launch at login | `SMAppService.mainApp.register()` (macOS 13+). | S | The login item is tied to the app path. | [A-LOGIN] [INST] |
| Menu bar item | SwiftUI `MenuBarExtra` or `NSStatusItem`. `LSUIElement` for no dock icon. | S | The icon can hide behind the notch. | [GUIDE] |
| URL scheme / Shortcuts | A custom URL scheme, or App Intents for Shortcuts. | S | Optional. | [URL] |

### Does Cmd+Shift+2 clash with a macOS default?

- Apple's shortcut list has Shift-Command-3, 4 and 5 for screenshots. It has Shift-Command-6 for Siri on macOS 27. It has no Shift-Command-2 entry. [A-KEYS]
- The System Settings "Screenshots" group in the Shottr guide shows only Shift-Cmd-3, Ctrl-Shift-Cmd-3, Shift-Cmd-4, Ctrl-Shift-Cmd-4 and Shift-Cmd-5. [IMG-HK]
- Shottr used Cmd+Shift+2 for area capture in v1.3. [HOME]
- So there is no system clash. A global hotkey takes the key before the front app sees it. Some apps can have their own Cmd+Shift+2 menu command (Xcode "Devices and Simulators" is one I remember). This is **unconfirmed**. Check the apps you use each day.
- A check of this Mac's symbolic hotkey settings gave no result that I can rely on. Verify in System Settings, Keyboard, Keyboard Shortcuts.

## Open questions a product owner must decide

1. **Result surface.** Thumbnail, editor, or both? The stated wish ("opens a preview/editor window where I decide") points to one window that is preview and editor. Shottr has two surfaces and a setting.
2. **Frozen screen or live screen** during area selection? Frozen is more exact. It costs more work and has full screen edge cases.
3. **Esc behaviour.** Does Esc discard, or copy and close as Shottr can? What does Enter do with no selection?
4. **Auto-copy.** Copy each capture to the clipboard at once, and keep the window for other actions? Or copy only on Cmd+C?
5. **Unsaved captures.** When a new capture starts, what happens to the old one? Discard, keep in memory, or keep a history of N on disk?
6. **History.** None, in-memory "previous/next", or a library on disk? Where is it stored, and when is it deleted?
7. **Hotkey set.** Cmd+Shift+2 for area is set. Which keys for fullscreen, window, repeat area and OCR? Fixed keys, or a recorder in Settings?
8. **v1 tool set.** Proposal to discuss: arrow, text, rectangle, highlighter, blur/pixelate, erase, crop, counter. Later: oval, line, freehand, spotlight, magnifier, ruler, backdrop.
9. **One-key tool shortcuts.** Use the same letters as Shottr (A, T, R, O, L, D, H, S, C, B, M, K, V), or your own set?
10. **OCR flow.** Instant hotkey (select area, text to clipboard), Live Text selection inside the editor, or both? Which languages? Remove line breaks by default?
11. **Redaction.** Pixelate, blur, solid erase, or all three? Is the default safe for secrets?
12. **Drag-out format.** PNG always, or PNG/JPEG auto? Full Retina pixels or 1x? Which filename pattern?
13. **Capture modes in v1.** Area only? Add fullscreen, window, repeat area, delayed? Scrolling capture is high cost and high risk.
14. **Pin to screen** in v1 or later?
15. **Pixel tools** (ruler, color picker, contrast, zoom shortcuts). Shottr's core audience wants them. Do you?
16. **Upload.** None, or S3/R2? This repo family already uses Cloudflare, so R2 is possible.
17. **Minimum macOS.** macOS 15.2+ gives `captureImage(in:)` and the new Vision API. macOS 26+ gives `SCScreenshotConfiguration`. A personal tool can require macOS 26.
18. **Sandbox and distribution.** Personal build with a stable signing identity, not sandboxed, not notarized? The Screen Recording grant must survive rebuilds.
19. **App shape.** Menu bar only, or also a dock icon while the editor is open (Shottr does the second)?
20. **Multi-display rules.** Which screen does the editor open on? Can a selection cross two displays?
21. **Cursor in the capture.** Include, exclude, or a setting?
22. **Name and look.** The clone needs its own name, icon and visual style.

## Sources

Primary, Shottr:

- https://shottr.cc/ — features, tips and tricks, FAQ, release notes (v0.1 to v1.10, Nov 9 2026).
- https://shottr.cc/newversion.html — full changelog.
- https://shottr.cc/kb/startguide — start guide, with screenshots of the menu, thumbnail, editor and Hotkeys tab.
- https://shottr.cc/kb/faq — FAQ and known problems.
- https://shottr.cc/kb/urlschemes — URL scheme commands.
- https://shottr.cc/kb/upload/ and https://shottr.cc/kb/s3 — upload.
- https://shottr.cc/kb/privacy — permissions, OCR, telemetry.
- https://shottr.cc/purchase.html — tiers and prices.
- https://shottr.cc/kb/precision, https://shottr.cc/kb/customareacapture, https://shottr.cc/kb/experimental, https://shottr.cc/kb/instancesconflict.
- https://shottr.cc/dl/Shottr-1.10.0b.dmg — the app bundle. I read Info.plist, the entitlements, the interface labels and the text in the binary. I did not run the app.
- Author comments ("ffitch") in https://news.ycombinator.com/item?id=31773863.

Secondary:

- Hacker News comments: items 40629365, 45883631, 41560228, 46828759, 47447633.
- https://www.raycast.com/fernando_barrios/shottr.md — Raycast extension.
- https://9to5mac.com/2024/08/14/macos-sequoia-screen-recording-prompt-monthly/ and https://macrumors.com/2024/10/07/apple-screen-recording-popup-update — macOS 15 permission prompt.

Apple and packages:

- Apple developer documentation pages in the tag table (ScreenCaptureKit, Vision, VisionKit, AppKit, Core Image, ServiceManagement, Core Graphics, Core Transferable).
- https://support.apple.com/en-us/102650 — Mac keyboard shortcuts.
- https://github.com/sindresorhus/KeyboardShortcuts — global hotkey package.

Not reached, or not used:

- https://www.podfeet.com/blog/2023/05/shottr/ returned HTTP 403.
- Reddit threads and YouTube descriptions: the searches found no usable page. Claims do not depend on them.
- https://shottr.cc/kb/manualscrolling returned an empty page.
- Rows with source "none" in the build notes are design suggestions from general macOS knowledge. They are not verified against a document in this session.
