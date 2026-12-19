# SwiftGrid Viewer Privacy Policy

Last updated: December 19, 2026

snowroseworks ("Developer") establishes this Privacy Policy to explain how information is handled in the Windows desktop application **SwiftGrid Viewer** ("App").

## 1. Information Collected or Transmitted

The App operates **completely locally (offline)** on your device. It does **not** collect, transmit, or share personal information, viewing history, file contents, or usage analytics with any external server. The App contains no advertising SDKs or tracking tools.

## 2. Data Stored Locally on Your Device

To provide its features, the App stores only the following data in local storage on your device:

- **Settings data**: `%APPDATA%\SwiftViewer\settings.json` (and automatic backup `settings.json.bak`)
  - Display preferences, language selection, window position and size, per-folder resume positions and sort order, bookmarks, star ratings, and destination folder settings.
- **Thumbnail cache**: `%LOCALAPPDATA%\SwiftViewer\ThumbCache`
  - Cached thumbnail images used to speed up the thumbnail browser.
- **Error logs**: `%LOCALAPPDATA%\SwiftViewer\Logs`
  - Exception details recorded locally to help diagnose unexpected errors (never sent automatically).

You can back up or delete any of this data at any time.

## 3. File Access

The App only reads files and folders that you explicitly open via drag-and-drop or file/folder dialogs. Operations that copy, move, organize rated files, delete to the Recycle Bin, or save screenshots are performed only after your explicit action and confirmation.

## 4. Optional External Component (`libmpv`)

If you choose to place `libmpv-2.dll` in `%LOCALAPPDATA%\SwiftViewer` (or alongside the executable), the App uses that DLL for video playback. The App does not bundle or redistribute `libmpv-2.dll`; its behavior and license are governed by the source from which you obtained it.

## 5. Changes to This Policy

This Privacy Policy may be updated from time to time. Any updates will be published on this page with a revised "Last updated" date.

## 6. Contact

If you have any questions about this Privacy Policy, please contact:

- Email: snowroseworks.support@gmail.com
