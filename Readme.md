
# Tessel Browser

![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B%20(API%2026%E2%80%9334)-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.3.1-4F8CFF)
![APK Size](https://img.shields.io/badge/APK%20Size-~84%20KB-34D399)
![Audit Score](https://img.shields.io/badge/Audit-98%2F100%20(4.9%E2%98%85)-FBBF24)
![License](https://img.shields.io/badge/License-MIT-A78BFA)

**Tessel** is an ultra-lightweight, native Android Java browser engineered specifically for **low-RAM Android tablets and phones** (optimized for **Android 13 / 3 GB RAM**). Instead of bundling a heavy multi-process engine like Chromium or Gecko, Tessel uses the system's built-in `Android System WebView` with aggressive RAM management, ad/popup blocking, GPU-accelerated scrolling, and a zero-bloat dark UI.

---

## Features

| Category | What Tessel Does |
| :--- | :--- |
| **Ultra-Light Footprint** | Pure native Android Java (`~84 KB` APK), zero external libraries, zero splash screen, instant launch. |
| **1-Active-Tab RAM Saver** | Only **1 `WebView`** stays active in RAM at a time. Background tabs hibernate (storing only URL, title, and scroll state), and the Home screen pauses the WebView to free CPU and memory. |
| **Ad, Tracker & Popup Shield** | Zero-allocation `AdBlocker` blocks major ad networks, trackers, crypto-miners, popup windows, and suspicious `intent://` redirects via `shouldInterceptRequest` and `onCreateWindow`. |
| **Modern Bottom-Sheet UI** | Clean dark bottom sheets for the **3-dot Menu**, **2-column Tab Switcher**, **History** (with live search & per-item delete), **Bookmarks**, **Tessel Shield**, **Link/Image Long-Press**, and **About & Updates**. |
| **In-App Download Manager** | Live progress bars, bytes downloaded, completion status, direct file open, and real device deletion (`Delete` / `Delete All`) synced with Android `DownloadManager`. |
| **Spotify Web & Media Ready** | Strips WebView `; wv)` / `Version/4.0` UA markers, auto-applies Chrome 131 Desktop UA on `open.spotify.com`, whitelists Spotify/DRM domains, supports fullscreen HTML5 video (auto landscape) and `RESOURCE_PROTECTED_MEDIA_ID` DRM. |
| **Lite & Privacy Controls** | One-tap toggles for **AdBlock**, **JavaScript**, **Images**, **Desktop Site**, **Web Dark Mode**, and **Incognito Mode**, plus **Free RAM / Clear Cache**. |
| **GitHub Auto-Update Checker** | Built-in `UpdateChecker` queries GitHub Releases so users can check and download newer APKs directly from **Menu → About & Check Updates**. |

---

## Download

Get the latest signed APK from [**Releases**](https://github.com/jdhurwe2409-ctrl/Tessel-Browser-/releases/latest).

1. Download **`Tessel.apk`** (~84 KB).
2. Open the APK on your Android device and allow *Install from unknown sources* if prompted.
3. For future updates, tap **Menu (`⋮`) → About & Check Updates** inside Tessel.

---
