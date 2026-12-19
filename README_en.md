# SwiftGrid Viewer

**日本語**: [README.md](https://github.com/snowroseworks/SwiftGrid-Viewer/blob/main/README.md) | **Privacy Policy**: [English](https://github.com/snowroseworks/SwiftGrid-Viewer/blob/main/PRIVACY_POLICY_en.md) / [日本語](https://github.com/snowroseworks/SwiftGrid-Viewer/blob/main/PRIVACY_POLICY.md)

SwiftGrid Viewer is a fast multi-pane media viewer for Windows designed for browsing images, manga, archives (ZIP / CBZ / RAR / CBR / 7z / CB7 / TAR), and videos in one place.

It runs **completely offline** with zero ads, zero tracking, and zero external data collection.

## Features

- **Multi-Pane Viewing (1–4 Panes)**
  - Supports side-by-side, top-bottom, 1 left + 2 right, 3/4 columns, 3/4 rows, and 2×2 grid layouts
  - Draggable splitters to adjust pane ratios freely
  - Three modes: `Linked (Step N)`, `Linked (Shift 1)`, and `Independent`
- **Manga Mode (2-Page Spread)**
  - Zero-gap center-joined spreads with right-to-left binding toggle
  - Automatic single-page display for wide images and `±1P` spread pairing shift
- **Archives & Folders**
  - Open ZIP, CBZ, RAR, CBR, 7z, CB7, and TAR archives directly without extracting
  - Automatic recursive subfolder scanning when opening a folder with no direct media files
- **Video Playback**
  - Plays videos out of the box using Windows MediaElement
  - Placing your own `libmpv-2.dll` unlocks MKV/WebM playback, fast seeking, playback speed control, frame stepping, and screenshots (`libmpv-2.dll` is not bundled)
- **Star Ratings & Safe Organization**
  - Optional translucent star-rating overlay (1–5 stars) at the top of each pane
  - Batch move rated files into separate destination folders for images and videos with confirmation and automatic rename on name collisions
- **Customization & Reliability**
  - 3-state top-left info overlay (`Always` → `Hover` → `Hidden`)
  - Instant UI language switching (`Auto` / `Japanese` / `English`)
  - Slideshow, paginated thumbnail browser, bookmarks, rotate/flip, and upscale filters
  - Automatic settings backup plus JSON export/import

## System Requirements

- OS: Windows 10 (version 2004 / Build 19041) or later
- Architecture: x64

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `←` / `→` / Wheel | Previous / Next (seeks when playing video) |
| `Space` | Start / Stop slideshow |
| `P` | Play / Pause video |
| `1` – `4` | Set pane count |
| `L` | Switch layout |
| `M` | Switch Linked / Independent mode |
| `I` | Cycle top-left info overlay (Always → Hover → Hidden) |
| `F` / `F11` | Toggle fullscreen |
| `G` | Thumbnail browser |
| `Ctrl+D` | Toggle bookmark |
| `Ctrl+1` – `5` / `Ctrl+0` | Set / Clear star rating |
| `O` / `Shift+O` | Shift spread pairing (+1P / -1P) |

## Optional `libmpv-2.dll` Setup

For broader codec support, playback speed control, frame stepping, and screenshots, place a Windows x64 `libmpv-2.dll` you obtain yourself into `%LOCALAPPDATA%\SwiftViewer\` and restart the app (you can open the folder from **Settings → libmpv Guide**).

## Privacy & Contact

- Privacy Policy: [PRIVACY\_POLICY\_en.md](https://github.com/snowroseworks/SwiftGrid-Viewer/blob/main/PRIVACY_POLICY_en.md)
- Contact: snowroseworks.support@gmail.com

© 2026 snowroseworks
